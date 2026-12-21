# Misk Framework - Güvenlik Mimarisi Rehberi

**Amaç:** Misk Framework'ün düşük bağımlılıklı **derinlemesine savunma (defense in depth)** güvenlik mimarisini; bir HTTP isteğinin sunucuya ulaştığı ilk andan yanıtın döndüğü ana kadar geçtiği katmanları, tasarım kararlarını, pratik kod örneklerini ve üretim ortamı kontrol listesini açıklamak.  
**İlgili Modüller:** `Misk::HTTP::PSGI::Static`, `Misk::Session`, `Misk::HTTP::Env`, `Misk::Server::Util::Proxy`, `Misk::Util::Random`, `Misk::Service::Crypt`, `Misk::Auth`, `Misk::DB::AmberDB::Auth`, `Misk::Service::Token`, `Misk::Util::Validator`, `Misk::Util::HTML`, `Misk::Service::Captcha`  
**Ayrıca Bkz.:** [Mimari Harita](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md) | [Kimlik Doğrulama (`Misk::Auth`)](TR.Misk-Auth_Kullanim-Rehberi.md) | [Oturum (`Misk::Session`)](TR.Misk-Session_Kullanim-Rehberi.md) | [Servisler (`Misk::Service`)](TR.Misk-Service_Kullanim-Rehberi.md) | [Girdi Doğrulayıcı (`Misk::Util::Validator`)](TR.Misk-Util-Validator_Kullanim-Rehberi.md) | [Statik Dosyalar (`Static`)](TR.Misk-Apps-Static_Kullanim-Rehberi.md) | [Uygulama Sunucusu (`Misk::Server`)](TR.Misk-Server_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. Genel Bakış ve Temel İlkeler

> **Bir framework'ün hafif olması, güvenlik mimarisinin de hafif olması gerektiği anlamına gelmez.**

Misk'te güvenlik sonradan eklenen bir ara katman (middleware) ya da üçüncü parti bir kütüphane paketi değil, çatının **çekirdek tasarımının doğal bir parçasıdır**. Ağır bağımlılık zincirlerine ihtiyaç duymadan hem geleneksel **CGI** hem de kalıcı **PSGI** (Persistent Worker) çalışma modlarında tutarlı bir şekilde uygulanır.

Misk'in güvenlik modeli **derinlemesine savunma (defense in depth)** ilkesine dayanır. Tek bir mekanizmanın aşılması sistemin ele geçirilmesi anlamına gelmez; her katman kendi sınırından sorumludur:

```mermaid
flowchart TD
    A["Gelen HTTP İsteği"] --> B["1. Statik Katman (Misk::HTTP::PSGI::Static)"]
    B -->|"Banlı IP"| X1["403 Forbidden (Zero-Core Boot)"]
    B -->|"Dinamik / Güvenli Dosya"| C["2. İstek Öncesi Bot & Rate Limit (Misk::Session)"]
    C -->|"Honeypot Tuzak Yolu"| X2["403 Forbidden + Kalıcı Yasak"]
    C -->|"min_interval / Pre-Limit Aşımı"| X3["429 Too Many Requests"]
    C --> D["3. Rota & Oturum (load_session)"]
    D -->|"Eksik/Hatalı CSRF Token"| X4["403 Forbidden"]
    D -->|"Post-Session Limit Aşımı"| X6["429 Too Many Requests"]
    D --> E["4. Kimlik & Yetki (Misk::Auth)"]
    E -->|"Brute-Force Kilidi / Hatalı Parola / JWT"| X5["401 / 403 / 429"]
    E --> F["5. Girdi Doğrulama & Uygulama Güvenliği"]
    F --> G["Validator (text/safe/reject/file) • Captcha (svg/math/honeypot) • HTML Escape/Sanitize • Argon2id & AES-256-GCM"]
```

Bu mimariyi öne çıkaran üç temel ilke vardır:

1. **Fail-Closed (Kapalı Başarısızlık):** Güvenli rastgelelik kaynağı (CSPRNG) bulunamazsa, anahtar geçersizse veya şifrelenmiş veri kurcalandıysa sistem sessizce güvensiz bir varsayılana düşmez; işlemi reddeder veya hata fırlatır.
2. **Erken Çıkışsız Karşılaştırma (`Misk::Auth::ct_eq`):** Token, CSRF, imza ve CAPTCHA karşılaştırmalarında standart `eq` yerine karakter bazlı erken çıkış yapmayan `Misk::Auth::ct_eq` kullanılır. *(Not: Uzunluklar farklıysa erken döner; sabit uzunluklu hex/HMAC çıktılarında bu pratikte sorun oluşturmaz. Ayrıca Perl yorumlayıcı seviyesinde `substr` döngüsü için donanımsal mutlak sabit-zaman garantisi yoktur; bu nedenle bu katman "erken çıkışsız karşılaştırma" olarak değerlendirilmelidir.)*
3. **İstekler Arası Güvenlik İzolasyonu (PSGI Isolation):** Kalıcı PSGI işçilerinde (worker) her istek sonunda `Misk::Auth::reset()` ve `Misk::Session::reset()` çağrıları çalışarak önbelleğe alınmış veritabanı adaptörlerini, oturum verilerini, bot sınıflandırmasını ve kilit durumlarını sıfırlar. Böylece bir isteğin güvenlik bağlamı (ör. üye veya yönetici hesabı bağlantısı) sonraki isteğe miras kalmaz.

---

## 2. Çevre Savunması: Zero-Core Boot ve Statik Dosya Katmanı

Saldırganların veya agresif tarayıcıların uygulamanın çekirdeğini, oturum motorunu ve veritabanını meşgul etmesini önlemenin en etkili yolu, onları **uygulama yüklenmeden** durdurmaktır.

**`zero-core boot`** yaklaşımında `Misk::HTTP::PSGI::Static`, Core/AmberDB/Template katmanlarını hiç başlatmadan çalışır. Buna rağmen `Misk::Session` ile ortak kalıcı yasaklama kayıtlarını salt-okunur olarak kontrol eder. Böylece dinamik tarafta yasaklanan bir IP, statik kaynaklara (`/assets/...`, `/images/...`) yaptığı isteklerde de minimum CPU/RAM maliyetiyle anında reddedilir.

Ayrıca aynı katman `config/static.conf` üzerinden dinamik `/robots.txt` üreterek kötü niyetli tarayıcılar için **honeypot tuzak yolları** tanımlar. Ayrıntılar için bkz. [Statik Dosyalar (`Static`) Rehberi](TR.Misk-Apps-Static_Kullanim-Rehberi.md).

---

## 3. Akıllı Bot Sınıflandırma, Tuzak Yollar ve İki Aşamalı Hız Sınırlama

Her bot kötü değildir. Arama motorlarının ve kullanıcı adına canlı arama yapan yapay zeka asistanlarının siteyi sağlıklı taraması gerekirken, agresif kazıyıcılar (scraper) ve zaafiyet tarayıcıları sınırlandırılmalıdır.

`Misk::Session`, her istemciyi dört katmandan (`bot_tier()`) birine ayırır:

| Katman (`tier`) | Risk (`bot_risk`) | Kapsam | Uygulanan Politika |
| :--- | :---: | :--- | :--- |
| `human` | `0` | Normal tarayıcılar | Standart hız limitleri |
| `clean` | `0` | Arama motorları (`googlebot`, `bingbot`, `yandex`, vb.) ve canlı AI arama botları (`chatgpt-user`, `claude-user`, `perplexity-user` vb.) | `crawler` limiti uygulanır (varsayılan 60/dk) |
| `gray` | `1`–`2` | HTTP istemcileri (`curl`, `python-requests`, `headlesschrome`), SEO/AI toplu tarayıcıları, çok kısa/boş User-Agent | Düşürülmüş limit (`0.5x`–`0.75x`) ve bloklamayan `min_interval` |
| `black` | `3` | Tuzak yola düşen veya `min_interval` ihlalini tekrarlayan IP'ler | Kalıcı yasaklama kaydı ile anında `403 Forbidden` |

> [!NOTE]
> **User-Agent Bir Kimlik Doğrulaması Değildir:** `clean` sınıfı User-Agent eşleşmesine dayanır ve bir **trafik politikası** olarak tasarlanmıştır. Herhangi bir saldırgan `User-Agent: Googlebot` göndererek bu sınıfa girebilir; gerçek bot doğrulaması gereken yüksek güvenlikli senaryolarda sağlayıcının yayımladığı IP aralıkları veya ters DNS (rDNS) doğrulaması ayrıca kullanılmalıdır.

### 3.1 Honeypot Tuzak Yolları ve Üstel Ban (Exponential Backoff)

Varsayılan tuzak yolları `robots_trap` ayarıyla özelleştirilebilir. Bu yollardan birine istek atan IP anında `black` bot olarak işaretlenir:

- Kalıcı yasaklama kaydı IPv4 ve IPv6 uyumlu olarak diskte saklanır.
- Olay, günlük tarih damgalı denetim günlüğüne (audit log) eklenir.
- Tekrarlayan ihlallerde yasaklama süresi **üstel olarak büyür** (varsayılan 30 dakikadan başlayıp 24 saate kadar).
- Sel (flood) altında disk I/O darboğazını önlemek için `touch_black_bot()` güncellemeleri en az 5 saniyede bir olacak şekilde kısıtlanır.

### 3.2 Bloklamayan (Non-Blocking) `min_interval` ve İki Aşamalı Limit

Misk, şüpheli botları yavaşlatmak için worker süreçlerini kilitleyen `sleep()` yerine `Time::HiRes::time()` ile alt-saniye hassasiyetinde zaman damgası karşılaştırması yapar. Erken gelen istek hiç beklenmeden `429 Too Many Requests` ve `Retry-After` başlığıyla geri çevrilir. İhlal eşiği (`black_violation_threshold`, varsayılan 5) aşıldığında IP otomatik olarak `black` listeye alınır.

Hız sınırlama iki fazda çalışır:

- **`pre_session`**: IP + `route_group` (`scan`, `bot`, `auth`, `heavy`, `crawler`, `write`, `api`, `admin`, `public`) bazlı.
- **`post_session`**: İstemci sınıfı (`api`, `auth`, `session`, `anon`) ve gerçek kimlik (API anahtarı, kullanıcı adı veya oturum ID) + `route_group` bazlı.

Uzun ömürlü PSGI worker'larında bellek şişmesini (memory DoS) önlemek için bellek içi depolar üst sınırla (varsayılan 4.096 kayıt) korunur; eşik aşıldığında önce süresi dolan, gerekirse en eski kayıtlar otomatik temizlenir.

> [!WARNING]
> **CGI ve Çoklu PSGI Worker Farkı:** `%RATE_STORE` bellek içi ve süreç başına tutulduğu için:
> - **Çoklu PSGI worker** modunda (ör. 4 worker) bir istemci teorik olarak yapılandırılan limitin **yaklaşık N katına** kadar istek gönderebilir.
> - **CGI modunda** her istek yeni bir Perl süreci olduğundan `%RATE_STORE` önceki isteğin sayacını taşıyamaz; yani bellek içi `pre_session` ve `post_session` kova limitleri kalıcı bir sayaç oluşturmaz.
> - Buna karşılık **kalıcı ban, ihlal, giriş kilidi ve Argon2 eşzamanlılık kilitleri** disk üzerinde **tüm CGI ve PSGI worker'ları arasında ortaktır**. (Gelecekte ortak dosya/AmberDB tabanlı bir rate-limit deposu bu boşluğu tamamen kapatabilir.)

### 3.3 IP Güveni: `remote_addr` ve `X-Forwarded-For`

Tüm ban, hız sınırlama ve brute-force kilitleri istemci IP'sine dayanır; dolayısıyla IP çözümlemesinin güvenliği kritiktir:

- **`Misk::HTTP::Env::remote_addr()`** doğrudan `$env->{REMOTE_ADDR}` değerini okur; `X-Forwarded-For` başlığına **körü körüne güvenmez**.
- Ters vekil (Nginx/Caddy/HAProxy vb.) arkasında çalışırken **`Misk::Server::Util::Proxy::sanitize_and_resolve()`**, yalnızca fiziksel bağlantı IP'si (`peer_ip`) CIDR doğrulamalı **`trusted_proxies`** listesindeyse `X-Forwarded-For` başlığını **sağdan sola (right-to-left)** çözer ve güvenilir olmayan ilk hop'ta durur.
- Güvenilir olmayan istemcilerden gelen `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Port` ve `X-Forwarded-Host` başlıkları **yoksayılır**; `allowed_hosts` ayarı ile de Host Header Poisoning engellenir.
- `trusted_proxies` boş bırakılırsa reverse proxy arkasındaki tüm kullanıcılar tek bir proxy IP'si olarak görünür; aşırı geniş (`0.0.0.0/0` gibi) tanımlanırsa IP sahteciliğine (spoofing) açılır.

```perl
# Manuel kontrol veya kuru çalışma (dry_run) örneği
my $res = $ctx->sess->check_rate_limit(
    route_group => 'auth',
    phase       => 'pre_session',
    limit       => 10,
    window      => 60,
    dry_run     => 1,    # Yanıtı kesmez, sadece sonucu döndürür
);

if (!$res->{allowed}) {
    # $res->{remaining}, $res->{reset_in}, $res->{reason}
    $ctx->log->warn("Limit aşıldı: $res->{key}");
}
```

---

## 4. Kriptografi ve Güvenli Rastgelelik (`Misk::Service::Crypt` & `Misk::Util::Random`)

Bir güvenlik mimarisi, kullandığı kriptografik temeller kadar güçlüdür.

### 4.1 Çapraz Platform CSPRNG (`Misk::Util::Random`)

Misk, parola tuzlarından (salt) oturum ve CSRF token'larına kadar her yerde kriptografik olarak güvenli rastgele sayı üreteci (CSPRNG) kullanır. Kaynak sırası şu şekildedir:

1. `Crypt::PRNG` (kuruluysa XS hızlandırmalı),
2. Yerel Windows (`MSWin32`) üzerinde `advapi32` / `RtlGenRandom` (`SystemFunction036`),
3. Linux, macOS, BSD ve MSYS2 üzerinde `/dev/urandom` (veya `/dev/arandom`).

> [!IMPORTANT]
> Bu kaynakların hiçbiri çalışmazsa `Misk::Util::Random` **asla** güvensiz `rand()` fonksiyonuna düşmez; doğrudan `croak` ile durur. Ayrıca `random_int($max)` fonksiyonu modulo yanlılığını (modulo bias) önlemek için **rejection sampling** (reddetme örneklemesi) uygular.

### 4.2 Argon2id Parola Özetleme ve DoS Koruması

`Misk::Service::Crypt`, parolaları **RFC 9106 / PHC** standart formatında **Argon2id** (`CryptX >= 0.088`) ile özetler:

- **Bellek (`m`):** `65_536` KiB (64 MiB)
- **Zaman/İterasyon (`t`):** `3`
- **Paralellik (`p`):** `1`
- **Tuz (salt):** 16 bayt CSPRNG
- **Çıktı:** 32 bayt (`$argon2id$v=19$...` PHC formatı)

Eski sistemlerden gelen PBKDF2-HMAC-SHA256 özetleri de `verify_password()` tarafından doğrulanabilir. Ayrıca `needs_rehash($hash)` metodu ile eski algoritmalı veya düşük maliyetli parolalar başarılı giriş anında şeffaf biçimde Argon2id'ye yükseltilebilir.

Yabancı veya kurcalanmış bir hash değeri üzerinden bellek/CPU DoS saldırısı yapılmasını önlemek için doğrulama sırasında bellek, iterasyon ve paralellik parametrelerine üst sınırlar uygulanır (ör. Argon2 için en fazla 256 MiB bellek).

> [!NOTE]
> **Performans, Bellek Takası ve Eşzamanlılık Sınırı:** `64 MiB / t=3 / p=1` profili OWASP'ın 19 MiB / t=2 profilinin üzerindedir; RFC 9106'daki `64 MiB / t=3` profilinden ise tek iş parçacıklı (`p=1`, RFC'de `p=4`) olmasıyla ayrılır ve çok kullanıcılı web sunucularında CPU çekişmesini azaltır. Tek IP'li saldırılarda `login_lock_check($ip)` parola doğrulamasından **önce** çalıştığı için kilitli IP Argon2'yi hiç tetiklemez. Dağıtık (çok IP'li) ani sıçramalara karşı ise `Misk::Auth::authenticate_user()`, süreçler arası (CGI ve PSGI arasında ortak) bloklamayan bir slot semaforu (`argon2_max_concurrent`, varsayılan `8` slot ≈ `512 MiB` tavan; `0` ile kapatılabilir) kullanır: normal zamana yayılan girişler hiç takılmazken, aynı anda gelen aşırı yükte ek istekler Argon2 çalıştırmadan `last_error eq 'busy'` ile hızlıca reddedilir ve `Admin`/`API` bu durumu başarısız deneme sayıp IP'yi cezalandırmaz.

### 4.3 AES-256-GCM ve HMAC-SHA256

Simetrik şifreleme ihtiyacı için (örneğin CAPTCHA yükleri veya hassas token verileri) **HKDF-SHA256** anahtar türetmeli **AES-256-GCM** kullanılır. Çıktı formatı URL-güvenli Base64 olarak `nonce[12] + tag[16] + ciphertext` şeklindedir. Şifreli metinde tek bir bit bile değişirse `decrypt()` doğrulama etiketinde (tag) başarısız olur ve `undef` döner.

```perl
my $crypt = $ctx->service->crypt;

# Parola özetleme ve doğrulama
my $hash = $crypt->hash_password($plain_password);
if ($crypt->verify_password($plain_password, $hash)) {
    if ($crypt->needs_rehash($hash)) {
        # Yeni Argon2id parametreleriyle yeniden özetle
        my $new_hash = $crypt->hash_password($plain_password);
    }
}

# Kimlik doğrulamalı simetrik şifreleme (AES-256-GCM)
my $cipher = $crypt->encrypt('gizli-veri', $secret_key);
my $plain  = $crypt->decrypt($cipher, $secret_key);    # Kurcalandıysa undef

# HMAC-SHA256 imza ve sabit zamanlı doğrulama
my $sig = $crypt->sign($payload, $hmac_key);
my $ok  = $crypt->verify($payload, $hmac_key, $sig);
```

---

## 5. Birleşik Kimlik Doğrulama, JWT, Token ve Brute-Force Koruması

Misk'te kimlik doğrulama üç modülün iş birliğiyle yürütülür:

- **`Misk::Auth`**: Roller arası merkezi koordinasyon, HS256 JWT üretimi/doğrulaması, brute-force kilitleme, `permission()` yetki kontrolü ve `ct_eq()`.
- **`Misk::DB::AmberDB::Auth`**: Salt-okunur kimlik doğrulama adaptörü. Kullanıcı oluşturma/güncelleme (CRUD) iş mantığını uygulama katmanına bırakır, yalnızca doğrulama yapar.
- **`Misk::Service::Token`**: Dosya tabanlı, ön ek etiketli token/bilet yöneticisi.

### 5.1 Role Göre Tablo İzolasyonu ve Hesap Kontrolleri

`Misk::Auth`, yönetici ve üye hesaplarını aynı tabloda karıştırmaz; `admin`, `api`, `cli` rolleri yönetici hesap tablosunu, `site` ve `member` rolleri ise ayrı üye hesap tablosunu kullanır.

Doğrulama sırasında `Misk::DB::AmberDB::Auth`:

1. Kullanıcı adını denetler (kontrol karakterleri, uzunluk sınırı ve rezerve sistem anahtarına doğrudan giriş engeli).
2. Pasif hesapları reddeder.
3. Parolayı `Misk::Service::Crypt::verify_password()` ile doğrular.
4. Başarılı sonuç döndürmeden önce parola alanlarını yanıt nesnesinden temizler.

Yönetici paneli gibi yüksek güvenlikli kurumsal senaryolar için aynı adaptör iki ek şirket içi koruma daha sunar:

- **Sabit IP Kısıtlaması (`iptrue`):** Şirketin sabit IP adresi varsa `is_ip_allowed($ip)` ile yönetici bağlantısı dış dünyaya kapatılabilir; yalnızca izin verilen ofis/VPN IP'lerinden erişime izin verilir.
- **Şirket İçi İkinci Parola (`privatekey`):** Aktif edildiğinde, bir kullanıcının kişisel şifresini ele geçiren birinin giriş yapabilmesi için şirket içinde paylaşılan günlük/haftalık `privatekey` parolasının da sorulan belirli karakterlerini (`verify_private_key()`) bilmesi gerekir.

### 5.2 Sabit Zamanlı Yaklaşım (`Misk::Auth::ct_eq`)

Standart string karşılaştırması ilk farklı baytta durduğu için saldırganlar yanıt süresi farklarından (timing side-channel) yola çıkarak karakter karakter tahmin yapabilir. Misk'te bu karşılaştırmalar şu fonksiyonla yapılır:

```perl
# Webhook imzası veya özel bir token karşılaştırırken
my $provided = $ctx->http->header_in('X-Webhook-Signature') // '';
my $expected = $ctx->service->crypt->sign($raw_body, $webhook_secret);

if (!Misk::Auth::ct_eq($provided, $expected)) {
    $ctx->web->error('Geçersiz imza.', status => 403);
}
```

> [!NOTE]
> `ct_eq`, uzunluklar farklıysa erken döner (yani uzunluk sızabilir; ancak token/HMAC/CSRF gibi sabit uzunluklu değerlerde bu risk düşüktür). Ayrıca Perl yorumlayıcı seviyesinde `substr` döngüsü kesin donanımsal sabit-zaman garantisi vermez; pratikte karakter-bazlı erken çıkışı önler.

### 5.3 Dosya Tabanlı Token'lar (`Misk::Service::Token`)

Web oturumu, CLI otomasyonu veya kısa ömürlü biletler için ön ek etiketli ve kısıtlı izinli token dosyaları tutulur. Özellikleri:

- Dosya ve dizin izinleri yalnızca sahibi okuyabilecek şekilde (`0600` / `0700`) oluşturulur.
- Path traversal saldırılarına karşı katı karakter ve uzunluk filtresi uygulanır.
- `type` kontrolü ile bir CLI token'ının Admin oturumunda kullanılması engellenir.
- `one_time => 1` desteğiyle doğrulama anında dosya otomatik silinir.
- Süresi dolan token'lar `verify()` sırasında veya toplu olarak `sweep()` ile temizlenir.

```perl
my $auth = $ctx->auth;

# 2 saat geçerli, tek kullanımlık bir CLI token'ı üret
my $tok = $auth->issue_token(
    type      => 'cli',
    user      => 'deploy_bot',
    authority => 9,
    ttl       => 7200,
    one_time  => 1,
);

# Yalnızca 'cli' tipinde kabul et (ilk doğrulamada tüketilir)
my $info = $auth->verify_token($tok, 'cli');
```

### 5.4 HS256 JWT ve Atomik Gizli Anahtar Üretimi

REST API (`Misk::Apps::API`) tarafında durumsuz (stateless) **HS256 JWT** kullanılır. İmza anahtarı sunucuya özel gizli bir yapılandırma dosyasından okunur; dosya yoksa yarış durumunu (race condition) önlemek için kısıtlı izinle (`0600`) atomik olarak oluşturulur (en az 32 bayt CSPRNG).

Doğrulamada `verify_jwt($token, %opts)`:
- Token biçimini üç parçalı katı URL-güvenli yapıyla doğrular.
- İmza anahtarıyla **koşulsuz olarak `HMAC-SHA256`** hesaplar ve `ct_eq()` ile doğrular.
- Header'daki **`alg`** değerinin açıkça **`HS256`** olduğunu zorlar (`alg: none` ve `RS256 → HS256` karışıklığına karşı çift kilit).
- Varsayılan **60 saniye saat kayması (`clock_skew`)** toleransıyla `exp`, varsa `nbf` ve `iat` claim'lerini doğrular.

### 5.5 Brute-Force Koruması ve Yetki Seviyesi (`permission`)

Hem yönetici panelinde hem API girişinde IP/anahtar bazlı deneme kilitleme **parola doğrulamasından (Argon2) önce** çalışır. Katmanlara göre kilit süreleri ve eşikler farklıdır:

- **Admin Paneli (`Misk::Apps::Admin`):** Varsayılan `Misk::Auth::login_lock_check($ip)` ile **3 hatalı denemede 5 dakika (300 sn)** kilit; **5 hatalı denemede** (`login_black_threshold => 5`) `Misk::Session::login_lock_fail()` üzerinden IP **30 dakika (`1800 sn`)** kalıcı `black` bot olarak yasaklanır.
- **REST API (`Misk::Apps::API`):** Ayrı `api_login` ön ekiyle **5 hatalı denemede 5 dakika (300 sn)** API kilidi ve aynı eşikte **30 dakika (`1800 sn`)** `black` bot terfisi uygulanır.

```perl
my $auth = $ctx->auth;
my $ip   = $ctx->http->remote_addr;

# 5 başarısız denemede 300 saniye kilit (API için ayrı 'api_login' ön eki)
if (my $wait = $auth->login_lock_check($ip, max => 5, timeout => 300, prefix => 'api_login')) {
    Misk::Apps::API::api_error(429, "Çok fazla hatalı deneme. Lütfen $wait saniye bekleyin.");
}

my $user_info = $auth->authenticate_user($user, $pass, role => 'api');
if ($user_info) {
    $auth->login_lock_clear($ip, prefix => 'api_login');
    my $jwt = $auth->issue_jwt($user_info->{user}, $user_info->{auth});
    Misk::Apps::API::api_ok({ token => $jwt, user => $user_info->{user} });
}
else {
    $auth->login_lock_fail($ip, prefix => 'api_login');
    Misk::Apps::API::api_error(401, "Geçersiz kullanıcı adı veya parola.");
}
```

### Yetkilendirme Katmanı: `permission($min_level, $role)`

Bir kullanıcının sisteme giriş yapmış olması (kimlik doğrulama / *authentication*), uygulamanın her katmanına erişebileceği anlamına gelmez (*authorization*). Misk'te her kullanıcı veya oturum kimliği sayısal bir **yetki seviyesi** (`authority` / `auth`; yönetici hesaplarında tipik olarak `1–9` arası) taşır. Kritik modüller ve işlemler, çalışmadan önce asgari bir yetki seviyesini zorunlu kılar.

`$ctx->auth->permission($min_level, $role)` metodu şu adımları izler:

- `$min_level` verilmezse varsayılan olarak **`1`** kabul edilir; `$role` verilmezse aktif istek rolü (`$ctx->opt('role')`, yoksa `'site'`) kullanılır.
- Yetki değeri rol izoleli kaynaklardan okunur: `admin` için `$ctx->{admin}{authority}` (veya `$ctx->{admin_session}{auth}`), `api` için `$ctx->{api}{authority}` (veya `$ctx->{api_session}{auth}`), diğer roller için `$ctx->{"${role}_session"}` / `$ctx->{user}` / `$ctx->{member}`. Kayıt yoksa değer `0` kabul edilir.
- `$authority >= $min_level` koşulu sağlanıyorsa `1` döner ve işlem devam eder.
- Yetersizse `$ctx->msg->error(..., code => 'FORBIDDEN')` kaydedilir ve web bağlamında `$ctx->web->error(..., status => 403, role => $role)` ile yanıt kesilir (web dışı/CLI bağlamda `$ctx->run->error()` veya `croak` çağrılır).

```perl
# Aktif rolde asgari yetki seviyesi 7 gerektirir; yetersizse 403 Forbidden döner
$ctx->auth->permission(7);

# İstenirse rol açıkça belirtilebilir
$ctx->auth->permission(9, 'admin');
```

---

## 6. Oturum Güvenliği ve Otomatik CSRF Koruması

Oturum yönetimi `Misk::Session` tarafından rol izoleli şekilde yürütülür:

- **Çerez İzolasyonu:** Admin oturumu `admin_sess_id`, ziyaretçi/üye oturumu `site_sess_id` çerezinde taşınır. Böylece bir oturumun diğerini ezmesi veya çakışması engellenir.
- **Güvenli Çerez Bayrakları:** `Misk::HTTP::Cookie` üzerinden varsayılan olarak `HttpOnly => 1`, `SameSite => 'Lax'` (yapılandırılabilir) ve HTTPS bağlantılarında otomatik `Secure => 1` ayarlanır.
- **Oturum ID Üretimi ve Formatı:** `session_id()` metodu CSPRNG (`random_hex(16)`) ile **32 karakterlik hex (128 bit entropi)** üretir; zaman damgası sızdırmaz. `load_session()` içinde gelen çerez değeri baştan sona katı olarak doğrulanır (sona eklenen herhangi bir karakter reddedilir; eski 24 haneli oturumlar geçiş sürecinde kesilmeden çalışmaya devam eder).

### 6.1 Otomatik CSRF Doğrulaması

Her yeni oturumda CSPRNG (`random_hex(16)`) ile **32 karakterlik hex** (16 bayt = **128 bit entropi**) `csrf_token` üretilir ve şablon katmanına (`$tpl->{view}->{csrf_token}`) otomatik aktarılır. `load_session()` sırasında:

- `GET`, `HEAD`, `OPTIONS` dışındaki durum değiştiren tüm isteklerde (`POST`, `PUT`, `DELETE` vb.) otomatik olarak `validate_csrf()` çalışır.
- Token; `csrf_token`, `_csrf_token` form parametrelerinden veya `X-CSRF-Token` HTTP başlığından (HTMX/Fetch/AJAX uyumlu) okunur.
- `Misk::Auth::ct_eq()` ile doğrulanamazsa istek loglanır ve `403 Forbidden` ile durdurulur.
- `api`, `cli`, `static` rolleri ve yapılandırılabilir `csrf_exempt_ops` / `csrf_exempt_groups` rotaları muaf tutulur.

> [!TIP]
> `Misk::Apps::Admin`, rotayı `load_session()` çağrısından **önce** çözer. Böylece `csrf_exempt_ops` ve `csrf_exempt_groups` kuralları aktif `mod`/`op`/`route_group` değerlerini tam zamanında görür.

---

## 7. Girdi Doğrulama, `safe` Modu ve Uygulama Güvenliği

Güvenlik yalnızca kimlik doğrulama ve şifrelemeden ibaret değildir; **uygulamanın dış dünyadan aldığı her girdi güvenilmezdir**. Bu nedenle `Misk::Util::Validator` doğrudan Misk'in güvenlik mimarisinin önemli bir parçasıdır ve `$web->param($name, $rule)` üzerinden istek katmanına doğal biçimde entegre edilmiştir.

### 7.1 Kural Tabanlı Doğrulama ve `safe` Modu (`Misk::Util::Validator`)

Validator, hem geleneksel **temizleme (`autocorrect`, varsayılan)** hem de katı **reddetme (`action => 'reject'`)** stratejilerini destekler. Güvenlik açısından en kritik modlar şunlardır:

| Kural Tipi | Güvenlik Davranışı | Kullanım Alanı |
| :--- | :--- | :--- |
| `safe` | `Misk::Util::HTML->sanitize()` ile **izin listesi (whitelist)** tabanlı HTML temizleme yapar; tehlikeli etiketleri, olay dinleyicilerini (`onerror`, `onclick`) ve güvensiz URL'leri temizler | Yorumlar, ürün açıklamaları, kullanıcı kaynaklı zengin metin |
| `text` / `string` | Null ve kontrol karakterlerini (`\t\n\r` hariç), `<script>`/`<style>` bloklarını gövdeleriyle birlikte, HTML etiketlerini ve başıboş `<>"'` karakterlerini siler; baştaki `javascript:`, `vbscript:`, `data:` şemalarını engeller *(özellikle değer sonradan `href`/`src` özniteliğine konacaksa savunma katmanı sağlar)* | Başlık, ad-soyad, arama sorgusu gibi düz metin alanları |
| `word` / `chr` | Null baytları ve `\W` karakterlerini temizler (yalnızca `[A-Za-z0-9_]`) | Modül adı, kısa kod, güvenli anahtar değerler |
| `html` | Null baytları temizler ama HTML etiketlerini korur | **Yalnızca güvenilir yönetici editörleri** (kullanıcı girdisi için `safe` kullanılmalıdır) |
| `int` / `float` | `min`/`max` sınır kontrolü; `action => 'reject'` ile geçersiz veya sınır dışı değerleri reddeder | Sayfa ID, fiyat, miktar, yetki seviyesi |
| `slug` / `ascii` | Null bayt temizliği, Türkçe karakter dönüşümü ve Unicode NFD normalizasyonu | SEO dostu URL ve güvenli dosya/tanımlayıcı adları |
| `email` | Maksimum 254 karakter ve biçim kontrolü (küçük harfe normalize eder) | Kayıt, giriş ve iletişim formları |

> [!WARNING]
> `html` kuralı **etiketleri olduğu gibi korur**; bu nedenle dış kullanıcıdan gelen hiçbir alanda `html` kullanılmamalı, zengin metin gerektiren her yerde **`safe`** modu tercih edilmelidir.

```perl
# Controller içinde doğrudan $web->param() ile doğrulama
my $id      = $web->param('id', { type => 'int', min => 1, action => 'reject' });
my $title   = $web->param('title', { type => 'text', max_len => 120 });
my $comment = $web->param('comment', { type => 'safe' }); # XSS temizlenmiş HTML

# Doğrudan Validator ile dosya yükleme (upload) doğrulaması
my $validator = $ctx->util->validator;
my ($ok, $err) = $validator->validate_file(
    {
        filename => $upload->{filename},
        size     => $upload->{size},
        type     => $upload->{type},
    },
    {
        ext      => [qw(jpg jpeg png webp pdf)],
        max_size => '2MB',
        mime     => [qw(image/jpeg image/png image/webp application/pdf)],
    },
);

if (!$ok) {
    $ctx->web->error("Geçersiz dosya: $err", status => 400);
}
```

> [!TIP]
> **Dosya Yükleme Güvenliği Notu:** İstemcinin gönderdiği `MIME` (`Content-Type`) başlığı tek başına güvenilir değildir. Kritik yüklemelerde gerçek dosya içeriğinin **magic byte / imza kontrolüyle** doğrulanması, dosyaların **web root dışında** saklanması ve web sunucusu tarafından çalıştırılmasının engellenmesi önerilir.

### 7.2 Üç Sürücülü, Sıfır Bağımlılıklı CAPTCHA (`Misk::Service::Captcha`)

Harici bir servise veri göndermeden veya ağır görüntü kütüphaneleri kurmadan botları engellemek için Misk üç sürücü sunar:

1. **`svg`** *(varsayılan)*: Döndürülmüş karakterler ve gürültü çizgileri içeren satır içi SVG.
2. **`math`**: Yerelleştirilmiş matematik sorusu (yerleşik `tr`/`en` ve `config/captcha_<lang>.json` desteği).
3. **`honeypot`**: Kullanıcı için görünmez, yalnızca form doldurma süresi ve gizli alan tuzağı kullanan sürtünmesiz koruma.

Tüm doğrulama verisi (yanıt, zaman damgası, `ttl`, `min_sec` ve tek kullanımlık `nonce`) JSON olarak paketlenir ve **AES-256-GCM** ile şifrelenerek gizli form alanında taşınır. Doğrulamada:

- Görünmez `hp_<isim>` honeypot alanı doluysa oturum anında `black` bot olarak işaretlenir.
- Form `min_seconds` süresinden hızlı gönderildiyse bot sayılır.
- Aynı `nonce` ikinci kez kullanılmaya çalışılırsa **replay saldırısı** olarak reddedilir. *(Önemli sınır: kullanılan nonce listesi şu an Captcha nesnesi üzerinde **bellek içi** tutulduğu için aynı süreç/nesne ömrü boyunca geçerlidir; CGI modunda veya çoklu PSGI worker'lar arasında paylaşılmadığından tek başına tam kapsamlı değildir.)*
- Yanıt `ct_eq()` ile karşılaştırılır.

```perl
my $captcha = $ctx->service->captcha;

# Form oluştururken
my $html = $captcha->render('iamhuman', driver => 'math', lang => 'tr', min_seconds => 2);

# Form gönderildiğinde
if (!$captcha->verify('iamhuman')) {
    $ctx->web->error('Güvenlik doğrulaması başarısız.', status => 400);
}
```

### 7.3 XSS Koruması: `safe` (Sanitization) vs. `escape` (Output Escaping)

Bu iki kavram birbirinin yerine geçmez ve Misk ikisini bilinçli olarak ayırır:

- **`safe` (HTML Sanitization):** Kullanıcı kaynaklı zengin metin HTML'ini izin listesine göre temizler (tehlikeli etiket/nitelikleri ayıklar).
- **`escape` (Output Escaping):** Düz metnin HTML bağlamında güvenli gösterilmesini sağlar (`&`, `<`, `>`, `"`, `'` karakterlerini entity'ye dönüştürür). JavaScript, CSS ve URL parametre bağlamları ise kendi bağlamına uygun kodlama gerektirir.

Zengin metin kabul edilen alanlarda saf Perl tabanlı tokenizer kullanan `Misk::Util::HTML` sanitizer devreye girer:

- `script`, `style`, `iframe`, `object`, `embed`, `applet`, `svg` ve `math` etiketleri **içerikleriyle birlikte** tamamen silinir.
- Yalnızca izin listesindeki etiket ve niteliklere izin verilir.
- `href` ve `src` değerleri tehlikeli şemalara (`javascript:`, `data:` vb.) karşı denetlenir.
- `target="_blank"` içeren bağlantılara ters sekme kaçırma (reverse tabnabbing) saldırılarına karşı otomatik `rel="noopener noreferrer"` eklenir.

---

## 8. Üretim Ortamı (Production) Güvenlik Kontrol Listesi

Misk tabanlı bir uygulamayı canlıya alırken gözden geçirilmesi gereken temel noktalar:

- [ ] `CryptX` (`>= 0.088`) ve `Crypt::PRNG` kurulu olduğundan emin olun (Argon2id ve AES-256-GCM için zorunlu).
- [ ] Gizli anahtar ve token dizinlerinin yalnızca sunucu kullanıcısı tarafından okunabildiğini (`0600`/`0700`) doğrulayın.
- [ ] Uygulamayı HTTPS arkasında çalıştırın; Misk çerezlerde `Secure` bayrağını otomatik etkinleştirir.
- [ ] Reverse proxy arkasında **`trusted_proxies`** listesini yalnızca kendi proxy IP/CIDR'larınızla sınırlayın ve wildcard bind kullanıyorsanız **`allowed_hosts`** tanımlayın (IP spoofing ve Host Header Poisoning'e karşı).
- [ ] PSGI worker sayısını hesaba katarak bellek içi **rate limit** değerlerini ayarlayın (N worker ≈ N× efektif limit); kritik eşiklerde disk tabanlı kalıcı ban ve giriş kilidi mekanizmalarına güvenin.
- [ ] CGI modunda Argon2id (`64 MiB`) bellek kapasitenize göre **`argon2_max_concurrent`** değerini gözden geçirin (varsayılan `8` slot ≈ `512 MiB` tavan).
- [ ] Yönetici paneli için **`iptrue`** IP izin listesini ve gerekirse şirket içi ikinci parola (**`privatekey`**) doğrulamasını aktif edin.
- [ ] `config/static.conf` içinde `robots_trap` yollarını uygulamanızın gerçek rotalarıyla çakışmayacak şekilde kontrol edin.
- [ ] Süresi dolmuş oturum ve token dosyaları için periyodik cron görevlerinde `sess->sweep()` ve `token->sweep()` çağırın.

---

## 9. Yol Haritası: İki Adımlı Doğrulama (2FA)

Misk'in mevcut kriptografi, tek kullanımlık token, e-posta ve brute-force kilitleme bileşenleri iki adımlı doğrulama (2FA) için hazır bir zemin sunar. Planlanan sonraki adımlar:

- **TOTP (RFC 6238):** Ek bağımlılık gerektirmeden (çekirdek `Digest::SHA` ile) Authenticator uygulamaları desteği, AES-256-GCM ile şifreli gizli anahtar saklama, son kullanılan zaman adımıyla replay koruması ve Argon2id ile özetlenmiş tek kullanımlık kurtarma kodları.
- **E-posta / SMS OTP:** Parola doğrulamasından sonra `Misk::Service::Token` (`one_time => 1`) ile kısa ömürlü doğrulama bileti ve CSPRNG üretimi tek kullanımlık kod gönderimi.
- **Ortak Güvenlik Akışı:** Parola adımı geçildiğinde tam oturum yerine kısa ömürlü bir `2fa_pending` durumu açılması ve `login_lock_check` kilidinin 2FA doğrulama adımında da zorunlu tutulması.

---

## 10. Özet

Misk'in güvenlik mimarisi, tek bir ağır kütüphaneye yaslanmak yerine **her katmanda küçük, denetlenebilir, standartlara uygun ve birbirini tamamlayan kontroller** üzerine kuruludur. En dıştaki statik dosya kontrolünden çekirdekteki Argon2id/AES-256-GCM ilkellerine, otomatik CSRF ve erken çıkışsız karşılaştırmadan honeypot tuzaklı rate limiting motoruna kadar tüm parçalar aynı sade felsefeyle çalışır: **güvenli varsayılanlar, açık başarısızlık ve minimum bağımlılık.**

---

> **English:** [Security Architecture Guide (EN)](../EN/EN.Misk-Security-Architecture_Guide.md) | **Türkçe Dizin:** [TR.README.md](TR.README.md)
