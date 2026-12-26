# Misk API Uygulaması (`Misk::Apps::API`) Kullanım Rehberi

**İlgili Modüller:** `Misk::Apps::API` (`lib/Misk/Apps/API.pm`), `Misk::Web::API` (`lib/Misk/Web/API.pm`)  
**Ortak Uygulama Yaşam Döngüsü:** [Misk Uygulama Katmanı (`Misk::Apps`) Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)  
**Tarih:** 2026-11-24

---

## İçindekiler
1. [Genel Bakış ve Ortak Mimariden Farkları](#1-genel-bakış-ve-ortak-mimariden-farkları)
2. [API Giriş Noktaları ve URL Desenleri](#2-api-giriş-noktaları-ve-url-desenleri)
3. [API İstek Dağıtım Akışı (`dispatch('api')`)](#3-api-i̇stek-dağıtım-akışı-dispatchapi)
4. [Kimlik Doğrulama: HS256 JWT ve `api_login`](#4-kimlik-doğrulama-hs256-jwt-ve-api_login)
5. [Açık Uç Noktalar: Manifest `api_public` Bildirimi](#5-açık-uç-noktalar-manifest-api_public-bildirimi)
6. [Domain Tabanlı API Modülü Yazma (`{Domain}::Controller::API{Mod}`)](#6-domain-tabanlı-api-modülü-yazma-domaincontrollerapimod)
7. [Girdi Okuma: Query/Form Parametreleri vs Raw JSON (`$http->content()`)](#7-girdi-okuma-queryform-parametreleri-vs-raw-json-http-content)
8. [JSON Yanıt Üretimi: `Misk::Apps::API` vs `Misk::Web::API`](#8-json-yanıt-üretimi-miskappsapi-vs-miskwebapi)
9. [Çekirdek API Servisi (`/api/core/api/select`)](#9-çekirdek-api-servisi-apicoreapiselect)
10. [İstemci ve Test Örnekleri (CGI & PSGI)](#10-i̇stemci-ve-test-örnekleri-cgi--psgi)
11. [Hızlı Başvuru Tablosu (Cheat Sheet)](#11-hızlı-başvuru-tablosu-cheat-sheet)

---

## 1. Genel Bakış ve Ortak Mimariden Farkları

`Misk::Apps::API`, Misk uygulamaları için JSON tabanlı REST ve mikro servis katmanıdır. Ön denetleyici başlatması (`app.cgi` / `app.psgi`), rol çözümleme (`resolve_role`) ve istek temizliği (`end_request`) için ortak `Misk::Apps` altyapısını kullanır (bkz. [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)).

Diğer rollerden ayrıldığı temel noktalar:
- **HTML Şablon ve Ziyaretçi Oturumu Yoktur:** İstekler durumsuz (stateless) kabul edilir; şablon motoru veya ziyaretçi çerezi zorunlu tutulmaz.
- **Varsayılan Güvenlik (Secure by Default):** Manifest içinde açıkça `api_public` olarak işaretlenmeyen tüm API aksiyonlarında Bearer JWT doğrulaması otomatik zorunludur.
- **CGI Zaman Aşımı Kısıtı Yoktur:** `app.cgi` `site`/`static` için kısa CGI alarm süreleri koyarken, `api` rolünde otomatik CGI `alarm()` uygulanmaz.

---

## 2. API Giriş Noktaları ve URL Desenleri

Bir API isteği `resolve_role()` tarafından şu iki yoldan biriyle `api` rolüne yönlendirilir:

1. **Temiz URL (Apache `.htaccess` Rewrite veya PSGI `PATH_INFO`):**
   - `/api/login` → Bearer token alma (kullanıcı adı + parola ile giriş)
   - `/api/{dom}/{mod}/{op}` → Domain API modülü aksiyonu (örn. `/api/software/license/activate`)
   - `/api/{dom}/{mod}/{op}/{id}` → ID parametreli API aksiyonu
   - `/api/core/api/{servis}` → Çekirdek JSON servisi (örn. `/api/core/api/select`)

2. **Doğrudan Ön Denetleyici Sorgu Parametresi (Saf Link):**
   Rewrite bulunmayan ortamlarda veya doğrudan `app.cgi` çağrılarında **`role=api` açıkça belirtilmelidir**:
   ```
   https://siteniz.com/app.cgi?role=api&dom=software&mod=license&op=activate
   https://siteniz.com/app.cgi?role=api&mod=software&op=license_activate
   ```
   > [!WARNING]
   > `?role=api` verilmeden yapılan `app.cgi?mod=software&op=license_activate` isteği `site` rolüne düşer ve API modülü yerine Site controller arar.

---

## 3. API İstek Dağıtım Akışı (`dispatch('api')`)

`api` rolünde `$ctx->dispatch()` aşağıdaki karar ağacını sırayla işletir:

```
İstek (role = 'api')
  │
  ├─► 1. /api/core/api/<servis> (is_core && subsystem eq 'api')
  │        └─► authenticate() [Zorunlu JWT]
  │        └─► $ctx->web->api->$servis($ctx->role, $ctx->web->param)
  │            (Bulunamazsa 404: "Core API servisi bulunamadi")
  │
  ├─► 2. /api/login (mod eq 'login')
  │        └─► Misk::Apps::API::api_login() [JWT token üretir]
  │
  └─► 3. Domain API Modülü
           ├─► Domain çözümlenir (dom veya mod eşleşmesi; bulunamazsa 404)
           ├─► Hedef sınıf belirlenir:
           │     1) $manifest->{$dom}{controller}{api}{$mod}
           │     2) {Domain}::Controller::API{UcFirstMod} konvansiyonu
           │     3) {Domain}::Controller::API{UcFirstDom} ana sınıfı
           ├─► api_public kontrolü:
           │     $manifest->{$dom}{api_public}{"$mod/$op"} || $manifest->{$dom}{api_public}{$op}
           │     └─► Açık değilse Misk::Apps::API::authenticate() zorunlu çalışır
           └─► $ctx->run->call_action($apply_mod, $op)
               (Metot yoksa 404: "API aksiyonu bulunamadi")
```

---

## 4. Kimlik Doğrulama: HS256 JWT ve `api_login`

### Gizli Anahtar (`api_secret.conf`)
`Misk::Apps::API`, HS256 HMAC imzalama anahtarını şu öncelikle alır:
1. `config/api_secret.conf` (yoksa 64 karakterlik rastgele hex CSPRNG anahtar ile oluşturulup `0600` izinle diske yazılır).
2. `config/` dizini salt-okunursa o süreç için geçici SHA-256 tabanlı bir anahtar üretilir (üretim ortamında kalıcı `api_secret.conf` dosyası önerilir).

### Token Girişi: `/api/login` (`api_login`)
- **Kabul edilen alanlar:** `user` (veya `username`), `pass` (veya `password`) - HTTP parametresinden veya JSON gövdesinden okunabilir.
- **Brute-Force Koruması:** `api_login` önekiyle **5 hatalı deneme / 300 saniye kilit** uygulanır (`$ctx->sess->login_lock_check` / `login_lock_fail` / `login_lock_clear`); eşik aşımında IP `.amberdb/session/<ip>.ban` kara listesine de alınır.
- **Parola Doğrulama:** `Misk::Auth` / `Misk::DB::AmberDB::Auth` üzerinden `user_account` tablosunda `Misk::Service::Crypt` (`verify_password` - Argon2id ve eski hash geri dönüşleri) ile doğrulama yapılır; doğrulama geçerse `$ctx->{cfg}->{api_token_ttl} // 86400` saniye geçerli JWT üretilir.
- **Başarılı Yanıt:**
  ```json
  {
    "status": "ok",
    "token": "<HS256_JWT>",
    "user": "admin",
    "name": "Ad Soyad",
    "expires": 86400
  }
  ```

### Token Doğrulama (`authenticate`)
`Misk::Apps::API::authenticate()`:
1. İstek başlığından `Authorization: Bearer <token>` değerini okur; yoksa `$web->param('token')` parametresine bakar.
2. `token_verify($token)` (`$ctx->auth->verify_jwt($token)`) ile HMAC-SHA256 imzasını ve `exp` (süre sonu) alanını doğrular.
3. Geçersiz veya süresi dolmuş token için HTTP `401` JSON hatası döndürüp isteği sonlandırır (`api_error(401, ...)`).
4. Geçerli token durumunda (JWT payload içindeki `user` ve `auth` alanlarıyla) `$ctx->{api}` kaydını doldurur:
   ```perl
   $ctx->{api} = {
       statu     => 1,
       user      => $data->{user},
       authority => $data->{auth},
   };
   ```

---

## 5. Açık Uç Noktalar: Manifest `api_public` Bildirimi

Varsayılan olarak her API aksiyonu JWT ister. Lisans doğrulama, webhook alımı veya halka açık katalog sorgusu gibi **token gerektirmeyen** uç noktalar domain `Manifest.pm` dosyasında `api_public` altında tanımlanır. Örnek bir manifest dosyası:

```perl
package Software::Manifest;
use Misk::Pragma;

sub manifest {
    return {
        controller => {
            api => {
                license => 'License',   # Sonek: Software::Controller::APILicense olarak çözümlenir
            },
        },
        api_public => {
            'license/activate'   => 1,   # sadece /api/software/license/activate
            'license/verify'     => 1,   # sadece /api/software/license/verify
            # veya aksiyon adı genel olarak: 'status' => 1
        },
    };
}
```

> [!CAUTION]
> `api_public` yalnızca gerçekten halka açık veya kendi imza/lisans anahtarı doğrulamasını yapan uç noktalar için kullanılmalıdır. Yönetim, yazma ve hassas okuma uç noktaları asla `api_public` içine eklenmemelidir.

---

## 6. Domain Tabanlı API Modülü Yazma (`{Domain}::Controller::API{Mod}`)

API controller/servis aksiyonlarında da dışarıdan argüman beklenmez; girdiler `$ctx->http->content()` (ham JSON), `$ctx->web->param(...)` ve `$ctx->http->param(...)` üzerinden okunur, yanıt ise `$ctx->api_ok(...)` / `$ctx->api_error(...)` ile dönülür:

```perl
package Software::Controller::APILicense;

use Misk::Pragma;
use Misk::Apps;
use Misk::Util::JSON qw(decode_json);

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

sub activate {
    my ($self) = @_;
    my $ctx = $self->{ctx} // Misk::Apps->instance();

    my $raw  = $ctx->http->content();
    my $body = ( $raw && $raw =~ /^\s*\{/ ) ? eval { decode_json($raw) } : {};
    return $ctx->api_error( 400, 'Gecersiz JSON govdesi' ) if $@;

    my $license_key = $body->{license_key} // $ctx->http->param('license_key') // '';
    return $ctx->api_error( 400, 'license_key zorunludur' ) unless $license_key;

    # İş mantığı ve AmberDB kaydı ...
    return $ctx->api_ok({
        status      => 'ok',
        activated   => 1,
        license_key => $license_key,
    });
}
```

---

## 7. Girdi Okuma: Query/Form Parametreleri vs Raw JSON (`$http->content()`)

Misk API aksiyonlarında istemciler hem form/query parametresi hem de ham `application/json` gövde gönderebilir:

| Veri Kaynağı | Erişim Yöntemi | Notlar |
|---|---|---|
| Çekirdek rota parametreleri | `$ctx->web->param('id')` veya `$ctx->web->{param}->{id}` | Beyaz liste ve tip doğrulamasından geçer |
| Dinamik query / form alanları | `$ctx->http->param('license_key')` | POST form ve query string alanlarını döner |
| Ham JSON / XML gövdesi | `$ctx->http->content()` | CGI STDIN ve PSGI (`psgi.input` / `POSTDATA` / `PUTDATA`) uyumludur |
| HTTP istek başlıkları | `$ctx->http->header_in('Authorization')` veya `$ctx->http->env->header('Authorization')` | Bearer token veya webhook imzası okumak için |

> [!TIP]
> Hem JSON (`Content-Type: application/json`) hem de `application/x-www-form-urlencoded` kabul eden uç noktalarda önce `$ctx->http->content()` ile JSON çözümleyip eksik alanlar için `$ctx->http->param(...)` değerini kullanmak en esnek desendir.

---

## 8. JSON Yanıt Üretimi: `Misk::Apps::API` vs `Misk::Web::API`

Misk'te JSON yanıt üreten iki katman bulunur; isimleri farklıdır ve karıştırılmamalıdır:

### A. Uygulama Seviyesi (`Misk::Apps::API`)
Dışa aktarılan fonksiyon veya metot olarak çağrılır ve yanıtı yazıp isteği sonlandırır (`do_exit()`):
- `api_ok(\%data)`: HTTP `200`, `Content-Type: application/json; charset=utf-8` ile `%data` JSON çıktısı verir ve çıkar.
- `api_error($code, $message)`: Verilen HTTP durum koduyla (`400`, `401`, `403`, `404`, `500` vb.) `{ status => 'error', code => $code, message => $message }` çıktısı verip çıkar.

### B. Web Servis Yardımcıları (`Misk::Web::API` → `$ctx->web->api`)
OOP yardımcı nesnesidir; özellikle `/core/api/*` servisleri ve Site/Admin içi AJAX uç noktaları tarafından kullanılır:
- `$ctx->web->api->json_ok($data, $extra)`: Standart zarflı JSON başarı çıktısı üretir.
- `$ctx->web->api->json_error($message, $status)`: Standart zarflı JSON hata çıktısı üretir.
- `$ctx->web->api->select($role, $params)`: Domain manifestindeki `select` tanımlarına göre otomatik arama/listeleme sonucu döner.

> [!NOTE]
> `Misk::Apps::API` modülünde `authenticate_api()`, `json_ok()` veya `json_error()` isimli global fonksiyonlar **yoktur**. API doğrulama fonksiyonu `authenticate()`, API çıkış fonksiyonları ise `api_ok()` ve `api_error()` şeklindedir.

---

## 9. Çekirdek API Servisi (`/api/core/api/select`)

`/api/core/api/select` uç noktası doğrudan `Misk::Web::API->select($role, $params)` servisine bağlanır:
- `dispatch('api')` çağrısı önce `Misk::Apps::API::authenticate()` ile Bearer JWT doğrulaması yapar.
- Ardından `$ctx->web->api->select('api', $ctx->web->param)` çalışır.
- Domain `Manifest.pm` içinde `select => { ... }` altında `roles => ['api', ...]` rol iznine sahip veri kaynaklarını güvenli şekilde arar (`by=find` veya `by=list`).

---

## 10. İstemci ve Test Örnekleri (CGI & PSGI)

### `curl` ile Giriş ve Korumalı İstek

```bash
# 1. Bearer Token Alma
curl -s -X POST "https://siteniz.com/api/login" \
  -d "user=admin&pass=Sifre123"

# 2. Bearer Token ile Korumalı API İsteği (Rewrite ile)
curl -s -X POST "https://siteniz.com/api/software/license/check" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}'

# 3. Açık (api_public) API İsteği - Doğrudan app.cgi Üzerinden
curl -s -X POST "https://siteniz.com/app.cgi?role=api&dom=software&mod=license&op=activate" \
  -H "Content-Type: application/json" \
  -d '{"license_key":"XXXX-YYYY-ZZZZ"}'
```

### Birim / Entegrasyon Testi (PSGI Mock Ortamı)

```perl
use Misk::Apps;

my $env = {
    REQUEST_METHOD => 'POST',
    PATH_INFO      => '/api/software/license/activate',
    CONTENT_TYPE   => 'application/json',
    POSTDATA       => '{"license_key":"TEST-123"}',
};

my $role = Misk::Apps->resolve_role($env);   # 'api'
my $ctx  = Misk::Apps->new( role => $role, env => $env, http_mode => 'psgi' );
$ctx->dispatch();
my $res  = $ctx->http->finalize();           # [200, [...], [...]]
$ctx->end_request();
```

---

## 11. Hızlı Başvuru Tablosu (Cheat Sheet)

| Sembol / Yöntem | Modül | Açıklama |
|---|---|---|
| `Misk::Apps::API::authenticate()` | `Misk::Apps::API` | Bearer JWT / `token` parametresini doğrular; başarısızsa `401` |
| `Misk::Apps::API::api_login()` | `Misk::Apps::API` | Kullanıcı adı + parola (`api_login` rate-limit ile) doğrular ve JWT döner |
| `token_create($user, $auth)` | `Misk::Apps::API` | HS256 imzalı JWT üretir (`$cfg->{api_token_ttl} // 86400`) |
| `token_verify($token)` | `Misk::Apps::API` | JWT imzasını ve süresini doğrular; payload hashref döner |
| `api_ok(\%data)` | `Misk::Apps::API` | HTTP 200 JSON yanıtı basar ve çıkar |
| `api_error($code, $msg)` | `Misk::Apps::API` | Verilen HTTP koduyla JSON hata basar ve çıkar |
| `$ctx->http->content()` | `Misk::HTTP` | Ham istek gövdesini (JSON/XML) okur |
| `$ctx->web->api->json_ok(...)` | `Misk::Web::API` | OOP JSON başarı çıktısı |
| `$ctx->web->api->json_error(...)` | `Misk::Web::API` | OOP JSON hata çıktısı |
| `$ctx->web->api->select(...)` | `Misk::Web::API` | Manifest tabanlı arama/seçim servisi (`/api/core/api/select`) |
