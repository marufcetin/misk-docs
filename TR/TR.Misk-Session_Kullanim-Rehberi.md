# Misk::Session Kullanım Rehberi

**İlgili Modül:** `Misk::Session` (`lib/Misk/Session.pm`)  
**Erişim:** `$ctx->sess` veya `$ctx->web->session` (oturum verileri: `$ctx->{session}` / `$ctx->{"${role}_session"}`)  
**Ayrıca Bkz.:** [Core Rehberi](TR.Misk-Core_Kullanim-Rehberi.md) | [Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) | [Web Rehberi](TR.Misk-Web_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. Genel Bakış

`Misk::Session`, Web (`site`, `admin`, `api`, `test`) ve CLI (`cli`) uygulamalarında kullanıcı/istemci oturumlarını ve güvenliğini tek noktadan yönetir.

Başlıca yaptığı işlemler:
* **Oturum yönetimi:** Ziyaretçi, üye, yönetici ve API istemcileri için rol bazlı oturum açar ve yönetir.
* **CSRF koruması:** Form ve durum değiştiren `POST` isteklerini sahte isteklere karşı korur.
* **İstek hız sınırı (Rate Limit):** Aşırı veya otomatik trafiği route grubuna ve istemci sınıfına göre sınırlar.
* **Bot tespiti ve IP banlama:** Arama motorlarını, kazıyıcıları ve saldırgan IP'leri ayırır; kötüye kullanımda IP'yi geçici olarak yasaklar ve analiz için kaydeder.
* **Giriş kilidi:** Admin ve API girişlerindeki ardışık hatalı denemeleri sınırlar.
* **Durum kilidi (State Lock):** Aynı kaydın aynı anda iki kişi veya işlem tarafından düzenlenmesini önler.

---

## 2. Temel Kullanım

* **Oturum Depolama ve Yaşam Döngüsü:** Oturum verileri, aktif IP yasakları (`<ip>.ban`) ve `min_interval` ihlal sayaçları (`<ip>.incorr`) RAM-disk destekli `AmberDB` (`use_simple => 1, use_ramdisk => 3, no_backup => 1`) dizini `$sess_dir` (`.amberdb/session/`) içinde tutulur; kalıcı ban analiz logları (`banned_YYYY-MM-DD.ban`) ise `log_dir` altında saklanır.
* **PSGI İşçi Sıfırlama (`$sess->reset()`):** Kalıcı PSGI işçilerinde istek sonunda `_bot`, `_bot_risk`, `_bot_tier`, `_client_ip`, `session` ve `lock` önbellekleri temizlenir, `sess_db->close_all()` çağrılır ve `$ctx->{session}` / `$ctx->{lock}` sıfırlanır.

```perl
my $sess = $ctx->sess;

# Rol için oturumu yükle veya oluştur
$sess->load_session('site');

# Oturum verilerine erişim
my $sid   = $ctx->{session}->{id};
my $token = $sess->csrf_token();
my $class = $sess->client_class();   # api | auth | session | anon
```

> **Not:** Kalıcı PSGI işçilerinde istek sonunda `$sess->reset()` çağrılarak istek bazlı oturum durumu temizlenir.

---

## 3. Oturum, İstemci Sınıfı ve CSRF Koruma Metotları

| Metot | Ne İşe Yarar? | Örnek Kullanım |
|---|---|---|
| `load_session($role, [%opts])` | Rol için oturumu yükler veya yenisini açar (`skip_csrf => 1` ile CSRF atlanabilir) | `$sess->load_session('site')` |
| `session_id([$role])` | Yeni bir oturum kimliği üretir | `my $id = $sess->session_id('site')` |
| `client_class()` | İstemciyi sınıflandırır: `api`, `auth`, `session` veya `anon` | `my $cc = $sess->client_class()` |
| `csrf_token()` | Aktif oturumun CSRF token'ını döndürür (şablonlarda `$tpl->{view}->{csrf_token}` olarak da hazırdır) | `my $tok = $sess->csrf_token()` |
| `is_csrf_exempt()` | İstek CSRF kontrolünden muafsa `1`, değilse `0` döner (`csrf_exempt_ops`, `csrf_exempt_groups`, `api`) | `return if $sess->is_csrf_exempt()` |
| `validate_csrf()` | `POST`/değiştirici isteklerde form/header CSRF token'ını doğrular; geçersizse `403` döner | `$sess->validate_csrf()` |
| `sweep([$max_age])` | Belirtilen süreden (varsayılan `86400s`) eski oturum dosyalarını temizler | `$sess->sweep(86400)` |

---

## 4. Hız Sınırı, Bot Yönetimi ve Kalıcı IP Yasaklama

### 4.1 Hız Sınırı (`check_rate_limit`)

Router gelen ziyaretçileri yaptıkları isteğe göre sınıflandırır. Buna route grubu veya rota grubu denir.

`check_rate_limit` metodu route grubuna (`scan`, `auth`, `heavy`, `write`, `api`, `admin`, `public`) ve istemci sınıfına göre istek limitlerini sınırlar; aşım durumunda `429 Too Many Requests` (`Retry-After` ile) döner.

**Amaç ve Teknik Çalışma Mantığı:**
* **İki Aşamalı Kota:** `pre_session` oturum dosyasına dokunmadan IP + `route_group` üzerinden taşkınlığı erkenden keser; `post_session` ise oturum açıldıktan sonra `api`, `auth` ve `session` sınıflarına kendi kimlik anahtarlarıyla ayrı kota uygular.
* **Sınırlı Bellek Depolama (`%RATE_STORE`):** Sayaçlar `expires_at` alanıyla pencere boyutundan bağımsız olarak süpürülür; store boyutu `$MAX_STORE_KEYS` (`4096`) sınırını aşarsa süresi dolmuş veya en eski kayıtlar `%75` seviyesine kadar temizlenir.
* **Non-blocking `min_interval` (`1s`):** Harici `gray` botlar ve `scan` (`404`) trafiği için `Time::HiRes::time()` hassasiyetiyle aralık ölçülür; worker'ı `sleep` ile bekletmek yerine anında `429 Too Many Requests` (`-Retry-After`) döner. Normal kullanıcıların paralel sayfa/XHR istekleri kesilmez.

```perl
# Manuel kontrol veya eşik testi (dry_run => 1 engellemeden sonuç döner)
my $res = $sess->check_rate_limit(
    route_group => 'auth',
    limit       => 30,
    window      => 60,
    dry_run     => 1,
);
```

| Metot | Ne İşe Yarar? |
|---|---|
| `check_rate_limit(%opts)` | İstek hız sınırını denetler (`phase => 'pre_session' \| 'post_session'`, `limit`, `window`, `dry_run`) |
| `limit_byip(%opts)` | Eski çağrılar için `check_rate_limit` üzerinden IP bazlı hız sınırı uygular |
| `reset_rate_store()` | Bellek içi hız sınırı sayaçlarını sıfırlar |

### 4.2 Bot Sınıflandırması ve IP Yasaklama (`.amberdb/session/` & `logs/`)

İstekler davranışa ve `User-Agent` bilgisine göre 4 seviyede değerlendirilir:
* **`human`:** Normal tarayıcı kullanıcıları.
* **`clean`:** Arama motorları ve canlı AI arama botları (`Googlebot`, `Bingbot`, `ChatGPT-User`, `OAI-SearchBot`, `Claude-User`, `Perplexity-User`, `GrokBot`, `Qwen` vb.).
* **`gray`:** Otomasyon araçları, kazıyıcılar ve toplu eğitim tarayıcıları (`curl`, `wget`, `GPTBot`, `ClaudeBot` vb.) — daha düşük kota ve kısa bekleme aralığı uygulanır.
* **`black`:** Tuzak yollara (`/usage`, `/all-maps`, `/stars`) giren, giriş kilidini aşan veya sürekli limit ihlali yapan yasaklı IP'ler — doğrudan `403 Forbidden` ile engellenir.

Yasaklı IP'ler RAM-disk destekli `.amberdb/session/<ip>.ban` dosyasında, ardışık `min_interval` ihlalleri ise `.amberdb/session/<ip>.incorr` dosyasında tutulur; böylece CGI süreçleri ve tüm PSGI işçileri aynı sayacı ve yasağı görür. IPv4 ve IPv6 adresleri kanonikleştirilir (IPv6 dosya adında `:` yerine `_` kullanılır). Süre bitince `<ip>.ban` silinip erişim açılır; günlük `.amberdb/logs/banned_YYYY-MM-DD.ban` kayıtları (`ip \t epoch \t sebep`) ise kalıcı analiz için `log_dir` altında saklanır.

> **Performans Koruması:** `is_black_bot()` tamamen salt-okunurdur (`bot_tier`, `bot_risk`, `is_bot` ve `login_lock_check` çağrılarında diske yazmaz). Cooldown yenileme ve süre artırma işlemi yalnızca engelleme anında `touch_black_bot()` ile yapılır ve flood altında en fazla 5 saniyede bir diske yazılır.

| Metot | Ne İşe Yarar? | Örnek Kullanım |
|---|---|---|
| `bot_tier()` | İstemci seviyesini döner: `human`, `clean`, `gray`, `black` | `my $tier = $sess->bot_tier()` |
| `bot_risk()` | Sayısal risk skoru döner (`0`..`3`) | `my $risk = $sess->bot_risk()` |
| `is_bot()` | Bot veya yasaklı istemciyse `1`, değilse `0` döner | `if ($sess->is_bot) { ... }` |
| `mark_black_bot($ip, $ttl, $reason)` | IP'yi belirtilen süre boyunca yasaklar ve günlük banda kaydeder | `$sess->mark_black_bot($ip, 1800, 'spam')` |
| `is_black_bot([$ip])` | IP halen yasaklıysa `1`, değilse `0` döner | `if ($sess->is_black_bot($ip)) { ... }` |
| `clear_black_bot([$ip])` | IP'nin aktif yasağını kaldırır | `$sess->clear_black_bot($ip)` |

---

## 5. Giriş Kilidi (Login Lock)

Admin ve API girişlerindeki hatalı denemeler `$ctx->sess` üzerinden yönetilir; eşik aşılırsa IP kalıcı ban listesine de işlenir.

| Metot | Ne İşe Yarar? | Örnek Kullanım |
|---|---|---|
| `login_lock_check($ip, [%opts])` | IP kilitli veya yasaklıysa `1`, değilse `0` döner | `if ($sess->login_lock_check($ip)) { ... }` |
| `login_lock_fail($ip, [%opts])` | Hatalı giriş sayacını artırır; eşik aşılınca kilitler/banlar | `$sess->login_lock_fail($ip)` |
| `login_lock_clear($ip, [%opts])` | Başarılı giriş sonrası IP kilidini temizler | `$sess->login_lock_clear($ip)` |
| `login_lock_reset_all()` | Tüm IP giriş kilitlerini sıfırlar | `$sess->login_lock_reset_all()` |

---

## 6. Durum Kilidi (State Locking) ve Zamanlayıcılar

Aynı kayıt üzerinde eşzamanlı düzenleme çakışmalarını önlemek için kullanılır; istek sonunda geçici kilitler otomatik temizlenir.

| Metot | Ne İşe Yarar? | Örnek Kullanım |
|---|---|---|
| `lock_start(@keys, [ttl => 600])` | Kaynak için kilit başlatır | `$sess->lock_start('fatura', $id, ttl => 600)` |
| `lock_touch(@keys)` | Aktif kilidin süresini yeniler | `$sess->lock_touch('fatura', $id)` |
| `lock_exists(@keys)` | Kilit aktifse `1`, değilse `0` döner | `if ($sess->lock_exists('fatura', $id)) { ... }` |
| `lock_time(@keys)` | Kilidin kaç saniyedir açık olduğunu döner | `my $sn = $sess->lock_time('fatura', $id)` |
| `lock_info(@keys)` | Kilit detaylarını (`user`, `elapsed`, `remaining`, `ttl`) döner | `my $info = $sess->lock_info('fatura', $id)` |
| `lock_end(@keys)` | Kilidi sonlandırır | `$sess->lock_end('fatura', $id)` |
| `scoped_name(@keys)` | Aktif `section`/`year` önekli kilit adı üretir | `$sess->scoped_name('fatura', $id)` |
| `set_alarm($timeout, [$add])` | `site` rolünde çalışma zaman aşımı kurar | `$sess->set_alarm(15)` |
| `set_proctime($name, [$start])` | Adım çalışma süresini oturum içine kaydeder | `$sess->set_proctime('db_query')` |

---

## 7. İstek Yaşam Döngüsü ve Konfigürasyon Seçenekleri

### 7.1 Uçtan Uca İstek Akışı

Bir web isteği `Misk::Session` katmanından şu sırayla geçer:

```text
Misk::HTTP (ham istek + IP normalizasyonu)
  -> Misk::Core::Router (route_group tayini: auth, heavy, write, api, admin, public, scan)
  -> check_rate_limit(phase => 'pre_session')
       1. Kalıcı IP yasağı (is_black_bot) -> varsa 403
       2. Tuzak yol kontrolü (trap_paths)  -> eşleşirse ban + 403
       3. min_interval (gray bot / scan)   -> sıkışırsa 429
       4. IP + route_group pencere kotası  -> aşılırsa 429
  -> load_session($role)
       1. Oturumu yükle veya oluştur, client_class belirle (api | auth | session | anon)
       2. Mevcut oturumlu değiştirici istekte validate_csrf() (muaf değilse)
       3. _post_session_rate_check() (api / auth / session için kimlik bazlı kota)
  -> Controller (iş mantığı & AmberDB)
  -> reset() (PSGI istek sonu bellek temizliği)
```

### 7.2 Konfigürasyon Şeması (`$cfg`)

Tüm hız sınırı, bot, ban ve CSRF muafiyet ayarları `$cfg` üzerinden özelleştirilebilir (belirtilmeyen alanlarda modül varsayılanları geçerlidir):

```perl
$cfg->{timeout}         = 600;   # site rolü set_alarm varsayılanı (sn)
$cfg->{lock_ttl}        = 600;   # State lock varsayılan süresi (sn)
$cfg->{cookie_samesite} = 'Lax'; # Oturum çerezi SameSite politikası

# CSRF muafiyetleri (webhook / ödeme dönüşü vb.)
$cfg->{csrf_exempt}        = 0;
$cfg->{csrf_exempt_ops}    = [ 'site:payment:callback', 'webhook' ]; # "role:mod:op", "mod:op" veya "op"
$cfg->{csrf_exempt_groups} = { api => 1 };

# Hız sınırı, bot ve kalıcı ban ayarları
$cfg->{rate_limit} = {
    enabled                   => 1,
    window                    => 60,     # Pencere süresi (sn)
    exempt_ips                => [ '127.0.0.1', '::1' ],
    traps_enabled             => 1,
    trap_paths                => [ '/usage', '/all-maps', '/stars' ], # robots.txt'e Disallow olarak ekleyin. Böylece robots'a uymayan botları yakalar.
    bot_min_interval          => 1,      # gray/scan için minimum istek aralığı (sn)
    black_violation_threshold => 5,      # Ardışık min_interval ihlalinde ban eşiği
    login_black_threshold     => 5,      # Ardışık hatalı girişte ban eşiği
    black_ttl                 => 1800,   # İlk ban süresi: 30 dk
    max_ban_ttl               => 86400,  # Kademeli artış üst sınırı: 24 saat
    bot_multiplier            => 0.5,    # risk >= 2 kota çarpanı
    soft_bot_multiplier       => 0.75,   # risk == 1 kota çarpanı

    pre_limits => {
        scan    => 20,
        bot     => 30,
        auth    => 30,
        heavy   => 40,
        crawler => 60,
        write   => 60,
        api     => 120,
        admin   => 120,
        public  => 180,
    },
    post_limits => {
        api     => 240,
        auth    => 180,
        session => 120,
        anon    => 60,
    },
};
```

### 7.3 `check_rate_limit` Dönüş Değerleri (`dry_run => 1` veya İzin Verilen İstek)

`check_rate_limit()` her zaman bir hash referansı döndürür:

| Alan | Açıklama |
|---|---|
| `allowed` | İstek geçebilirse `1`, sınır aşıldıysa veya yasaklıysa `0` |
| `limit` | Hesaplanan pencere limiti (bot çarpanı uygulanmış hali) |
| `count` | Aktif penceredeki mevcut istek sayısı |
| `remaining` | Kalan istek hakkı (`0` veya pozitif) |
| `reset_in` | Pencerenin sıfırlanmasına kalan süre (sn) |
| `key` | Kullanılan sayaç anahtarı (`pre:...`, `post:...`, `int:...`, `black:...`) |
| `reason` | Reddetme nedeni (`min_interval`, `trap:/usage`, `login_abuse`, `blacklisted`) |
| `tier` | İstemci bot seviyesi (`human`, `clean`, `gray`, `black`) |
| `skipped` / `exempt` | Kontrol atlandıysa (`cli`/`static`/`enabled => 0`) veya IP muafsa `1` |

---

## 8. Pratik Senaryolar (Reçeteler)

### 8.1 HTML Form ve AJAX/HTMX İsteklerinde CSRF Kullanımı

`load_session()` çağrıldığında `$tpl->{view}->{csrf_token}` otomatik olarak doldurulur.

**HTML Form:**

```html
<form method="post" action="/sales/order">
    <input type="hidden" name="csrf_token" value="$view->{csrf_token}">
    <!-- diğer alanlar -->
    <button type="submit">Kaydet</button>
</form>
```

**Fetch / HTMX (Header ile):**

```html
<button hx-post="/basket/add"
        hx-headers='{"X-CSRF-Token": "$view->{csrf_token}"}'>
    Sepete Ekle
</button>
```

### 8.2 Webhook ve Harici POST Uçlarını CSRF'den Muaf Tutma

Ödeme sağlayıcı callback'leri veya dış servis webhook'ları tarayıcı oturumu taşımadığı için iki yoldan biriyle muaf tutulur:

```perl
# Yöntem 1 (Önerilen): Konfigürasyon üzerinden rota bazlı muafiyet
# -> role:mod:op 
$cfg->{csrf_exempt_ops} = [ 'site:payment:callback' ];

# Yöntem 2: İlgili giriş noktasında oturumu CSRF doğrulamadan yükleme
$ctx->sess->load_session( 'site', skip_csrf => 1 );
```

### 8.3 Giriş (Login) Akışında Kilit ve Otomatik Ban

```perl
my $sess = $ctx->sess;
my $http = $ctx->http;
my $ip   = $http->remote_addr;

if ( $sess->login_lock_check($ip) ) {
    die "429 Too Many Requests: Çok fazla hatalı deneme\n";
}

if ( $auth_ok ) {
    $sess->login_lock_clear($ip);
}
else {
    # Eşik (login_black_threshold) aşılırsa IP otomatik .amberdb/session/<ip>.ban (ve logs/banned_*.ban) altına işlenir
    $sess->login_lock_fail($ip);
}
```

### 8.4 Eşzamanlı Kayıt Düzenleme Kilidi (State Lock)

Aynı fatura veya içeriğin iki yönetici tarafından aynı anda ezilmesini önlemek için:

```perl
my $sess = $ctx->sess;

# 1. Düzenleme ekranı açılırken kontrol et
if ( $sess->lock_exists( 'fatura', $id ) ) {
    my $info = $sess->lock_info( 'fatura', $id );
    if ( $info->{session_id} ne ( $ctx->{session}->{id} // '' ) ) {
        return "Bu kayıt şu an $info->{user} tarafından düzenleniyor (kalan: $info->{remaining} sn).";
    }
    $sess->lock_touch( 'fatura', $id ); # Kendi kilidinin süresini yenile
}
else {
    $sess->lock_start( 'fatura', $id, ttl => 600 );
}

# 2. Kayıt tamamlandığında veya vazgeçildiğinde kilidi bırak
$sess->lock_end( 'fatura', $id );
```

### 8.5 Shadow Mode (`dry_run => 1`) ile Yeni Eşik Kalibrasyonu

Üretim trafiğini kesmeden belirli bir rota grubunun gerçek yükünü gözlemlemek için:

```perl
my $res = $ctx->sess->check_rate_limit(
    route_group => 'heavy',
    limit       => 25,
    window      => 60,
    dry_run     => 1,
);

if ( !$res->{allowed} ) {
    $ctx->{log}->warn(
        "SHADOW RATE LIMIT: key=$res->{key} count=$res->{count}/$res->{limit} reset=$res->{reset_in}s"
    );
}
```
