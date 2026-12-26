# Misk Uygulama Katmanı (`Misk::Apps`) Kullanım ve Mimari Rehberi

**İlgili Modül:** `Misk::Apps` (`lib/Misk/Apps.pm`)  
**Rol Alt Sınıfları:** [Site](TR.Misk-Apps-Site_Kullanim-Rehberi.md) | [Admin](TR.Misk-Apps-Admin_Kullanim-Rehberi.md) | [API](TR.Misk-Apps-API_Kullanim-Rehberi.md) | [CLI](TR.Misk-CLI_Kullanim-Rehberi.md)  
**Tarih:** 2026-11-24

---

## İçindekiler
1. [Soyut Mimari: `$msk` (`Misk::Core`) vs `$ctx` (`Misk::Apps`)](#1-soyut-mimari-msk-miskcore-vs-ctx-miskapps)
2. [Tekil Ön Denetleyici (Front Controller): `app.cgi` ve `app.psgi`](#2-tekil-ön-denetleyici-front-controller-appcgi-ve-apppsgi)
3. [`.htaccess`, Temiz URL ve `base_url` Sözleşmesi](#3-htaccess-temiz-url-ve-base_url-sözleşmesi)
4. [Rol Kayıt Defteri (`%ROLES`) ve Rol Çözümleme (`resolve_role`)](#4-rol-kayıt-defteri-roles-ve-rol-çözümleme-resolve_role)
5. [İstek Dağıtımı (`dispatch`) ve CGI Çalıştırıcısı (`run`)](#5-istek-dağıtımı-dispatch-ve-cgi-çalıştırıcısı-run)
6. [İstek Yaşam Döngüsü ve Bellek İzolasyonu (`end_request`)](#6-istek-yaşam-döngüsü-ve-bellek-izolasyonu-end_request)
7. [Ortak Bağlam Erişimcileri (`$ctx` Accessors)](#7-ortak-bağlam-erişimcileri-ctx-accessors)
8. [Domain ve Manifest Entegrasyonu (`package_domains`)](#8-domain-ve-manifest-entegrasyonu-package_domains)
9. [OOP Controller Mimarisi (`$ctx`)](#9-oop-controller-mimarisi-ctx)
10. [Rol Bazlı Rehberler](#10-rol-bazlı-rehberler)
11. [Hızlı Başvuru Tablosu (Cheat Sheet)](#11-hızlı-başvuru-tablosu-cheat-sheet)

---

## 1. Soyut Mimari: `$msk` (`Misk::Core`) vs `$ctx` (`Misk::Apps`)

`Misk::Apps`, Misk çerçevesinin **istek (request) bazlı uygulama orkestratörüdür**. Çerçeve iki net katmana ayrılır:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ SÜREÇ KATMANI (Process-Scoped) : $msk = Misk::Core                      │
│   • Konfigürasyonlar, AmberDB veri kökü, loglama, servis fabrikaları    │
│   • PSGI altında worker süreci boyunca bellekte sabit kalır       │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ her HTTP / CLI isteğinde izole
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ İSTEK KATMANI (Request-Scoped) : $ctx = Misk::Apps::<Role>->new(...)    │
│   • HTTP bağlamı ($ctx->http), Web/Tema ($ctx->web), Router ($ctx->rtr) │
│   • Oturum ($ctx->sess / $ctx->session), kullanıcı/yetki, rol yardımcıları│
│   • İstek sonunda $ctx->end_request() ile temizlenir                  │
└─────────────────────────────────────────────────────────────────────────┘
```

Bu ayrım sayesinde hem geleneksel CGI sürecinde hem de kalıcı (persistent) PSGI sunucularında aynı iş mantığı ve controller modülleri sıfır durum sızıntısı (state leakage) ile çalışır.

---

## 2. Tekil Ön Denetleyici (Front Controller): `app.cgi` ve `app.psgi`

Misk uygulamalarında eski çoklu CGI betikleri (`index.pl`, `admin.pl`, `api.pl`, `image.pl`) kaldırılmıştır. Tüm web rolleri **tek bir giriş noktası** üzerinden sunulur:

- **CGI ortamı:** `app.cgi` -> `my $ctx = Misk::Apps->new( http_mode => 'cgi', env => \%ENV ); $ctx->dispatch();`
- **PSGI ortamı:** `app.psgi` -> `my $role = Misk::Apps->resolve_role($env);` + `$ctx->start_request($env); $ctx->dispatch();`

### Standart `app.cgi` Örneği

```perl
#!/usr/bin/perl
use strict;
use warnings;
use FindBin;
use lib "$FindBin::Bin/lib";
use Misk::Apps;

my $ctx = Misk::Apps->new( http_mode => 'cgi', env => \%ENV );
$ctx->dispatch();
```

### Standart `app.psgi` Örneği

```perl
use strict;
use warnings;
use FindBin;
use lib "$FindBin::Bin/lib";
use Misk::Core;
use Misk::Apps;

# Kalıcı süreç çekirdeğini bir kez başlat
my $msk = Misk::Core->boot( http_mode => 'psgi' );
my %WORKER_CTX;

my $app = sub {
    my ($env) = @_;
    my $role  = Misk::Apps->resolve_role($env);
    my $ctx   = $WORKER_CTX{$role} //= Misk::Apps->new(
        role      => $role,
        http_mode => 'psgi',
        env       => $env,
        msk       => $msk,
    );
    $ctx->start_request($env);
    $ctx->dispatch();
    my $res = $ctx->http->finalize();
    $ctx->end_request();
    return $res;
};
```

> [!NOTE]
> `app.cgi` ile `app.psgi` arasındaki tek fark taşıyıcı adaptördür (`http_mode => 'cgi'` vs `'psgi'`). Rol tespiti, rota çözümleme, yetki kontrolü ve modül çağrısı tamamen ortak `Misk::Apps` sözleşmesini izler.

---

## 3. `.htaccess`, Temiz URL ve `base_url` Sözleşmesi

Apache CGI kurulumlarında gelen tüm temiz URL'ler (statik dosyalar hariç) `.htaccess` kurallarıyla `app.cgi`'ye yönlendirilir.

### `.htaccess` Üretimi
`Misk::Core::Router`, proje ayarlarına göre uyumlu `.htaccess` içeriğini doğrudan üretebilir:

```perl
perl bin/misk exec --dom=manage --op=set_htaccess --root=.
```

Standart davranış:
- Mevcut fiziksel dosya (`-f`) ve dizinler (`-d`) doğrudan sunulur (`css`, `js`, `images` vb.).
- `app.cgi` dışı tüm istekler `RewriteRule ^(.*)$ app.cgi/$1 [QSA,L]` (veya kurulum köküne göre `app.cgi`) üzerinden `PATH_INFO` korunarak `app.cgi`'ye yönlendirilir.
- Eski `.pl` uzantılı giriş betiklerine özel fallback kuralları üretilmez.

### Kanonik URL Temizliği (`Misk::HTTP::Env`)
`$http->env->base_url()` ve `$http->env->host_url()` metotları URL tabanını tek noktadan normalleştirir:
- `/cgi-bin/` önekini temizler.
- Sonundaki `index`, `app` veya diğer betik adlarının `.(pl|cgi|psgi)` uzantılarını sıyırır.
- Böylece hem `https://site.com/app.cgi?...` hem de rewrite edilmiş `https://site.com/...` çağrılarında link üretimi (`$rtr->link`, `$rtr->link_full`) tutarlı kalır.

---

## 4. Rol Kayıt Defteri (`%ROLES`) ve Rol Çözümleme (`resolve_role`)

`Misk::Apps` bünyesinde tanımlı tüm roller `%Misk::Apps::ROLES` tablosunda tutulur (`%Misk::Apps::URL_MAP` geriye dönük uyumluluk takma adıdır; uygulama paket profilleri ise `%Misk::Apps::PACKAGES` içinde yer alır):

| Rol (`role`) | Hedef Sınıf | `auth` | `format` | Açıklama |
|---|---|---|---|---|
| `site` | `Misk::Apps::Site` | - | HTML | Halka açık vitrin / web sitesi |
| `admin` | `Misk::Apps::Admin` | `1` | HTML | Yönetici paneli (oturum + yetki zorunlu) |
| `api` | `Misk::Apps::API` | - | `json` | JSON REST & Core API servisi |
| `cli` | `Misk::Apps::CLI` | - | - | Komut satırı ve cron betikleri |
| `static` | `Misk::Apps::Static` | - | Binary | ETag/304 destekli medya/görsel sunumu |
| `test` | `Misk::Apps::Test` | - | - | İzole birim ve entegrasyon test bağlamı |

### `resolve_role($env)` Öncelik Sırası

`Misk::Apps->resolve_role($env)` gelen isteğin hangi role ait olduğunu şu **kesin öncelik sırasıyla** belirler:

1. **Ortam Değişkeni (`MISK_ROLE`):** `$env->{MISK_ROLE}` veya `$ENV{MISK_ROLE}` tanımlıysa doğrudan kullanılır.
2. **Sorgu Parametresi (`?role=`):** URL sorgu dizesinde `role=...` parametresi varsa okunur (`app.cgi?role=api&mod=...`).
   - Not: `role=image` değeri dahili olarak `'static'` rolüne normalleştirilir.
3. **`PATH_INFO` Öneki:**
   - `/admin` veya `/admin/...` → `'admin'`
   - `/api` veya `/api/...` → `'api'`
   - `/img`, `/img/...`, `/image`, `/image/...` → `'static'`
4. **Varsayılan Rol:** Yukarıdakilerin hiçbiri eşleşmezse `'site'` döner.

> [!IMPORTANT]
> Rewrite kullanmayan doğrudan `app.cgi?mod=...&op=...` çağrılarında varsayılan rol **`site`** olur. Eğer doğrudan `app.cgi` üzerinden bir **API** veya **Admin** uç noktası çağrılacaksa `role=api` veya `role=admin` parametresi açıkça verilmelidir:  
> `https://siteniz.com/app.cgi?role=api&mod=software&op=license_activate`

---

## 5. İstek Dağıtımı (`dispatch`)

`$ctx->dispatch(...)` her zaman oluşturulmuş bir `$ctx` örneği üzerinde çağrılır. `role` bilgisini `$ctx->role` üzerinden, `http_mode` bilgisini `$ctx->http->http_mode` üzerinden okur; `role`, `http_mode`, `env` veya `msk` argümanlarını kabul etmez.

Desteklenen imzalar:
- **`$ctx->dispatch()`** - Web rollerinde `dom`/`mod`/`op` bilgisini Router'dan, CLI'de `$ctx->{cli}->{opts}` içinden alır ve `$ctx->run->call_action()` metoduna delege eder.
- **`$ctx->dispatch( $controller_mod, $op )`** - Verilen controller modülünü ve aksiyonu doğrudan çalıştırır (`Catalog::Controller::SiteCatalog` veya `lib_dir` altındaki `Catalog_Site` gibi doğrudan modüller desteklenir).
- **`$ctx->dispatch( dom => $dom, mod => $mod, op => $op )`** - Aktif role göre domain controller'ını çözer (web rollerinde açık override değerlerini `$web->set_param()` ile yazar, `op` büyük/küçük harf duyarlılığını korur) ve `$ctx->run->call_action()` metoduna delege eder.

Rol bazlı davranış:
- **`static`:** `Misk::Apps::Static->handle_image($ctx, http_mode => $http_mode, env => $ctx->{env})` (oturum ve şablon yükü olmadan dosya/ETag/304 sunar).
- **`cli`:** Router çağırılmaz; `dom`/`mod`/`op` bilgisi `%opts` veya `$ctx->{cli}->{opts}` içinden çözülüp `{Domain}::Controller::CLI*` aksiyonuna gönderilir.
- **`admin`:** `login` dışı isteklerde `Misk::Apps::Admin::authenticate()` zorunludur; ardından `{Domain}::Controller::Admin{Mod}` veya `Misk::Apps::Admin` aksiyonuna gider.
- **`api`:** `/api/core/api/<servis>`, `/api/login` (`!$dom`) veya `{Domain}::Controller::API{Mod}` hedefine yönlendirir; manifest `api_public` izni yoksa Bearer JWT doğrulaması (`Misk::Apps::API::authenticate()`) uygular.
- **`site`:** Bakım bayrağı (`maintenance.flag` -> HTTP `503`) kontrolü sonrası `{Domain}::Controller::Site{Mod}` veya `Misk::Apps::Site` aksiyonuna gider.

Rol bazlı başlangıç işlemleri (`init_theme`, `HEADER_PRINTED`, `router()`, üye çerez oturumu) ilgili rolün `_init_loading()` kancasında tutulur.

---

## 6. İstek Yaşam Döngüsü ve Bellek İzolasyonu (`start_request` / `end_request`)

Kalıcı sunucularda (Misk::Server) her isteğin bağımsız kalması kritik öneme sahiptir:

- `Misk::Apps->instance()` o an çalışan aktif `$ctx` tekil örneğini döndürür (`Misk::Apps->ctx()` eşdeğeridir).
- Yeni bir `Misk::Apps->new(...)` çağrısı aktif örnek kaydını güncel isteğe bağlar, `role` verilmemişse `resolve_role($env)` çağırır (`http_mode => 'cli'` ise `role => 'cli'` olarak normalize edilir) ve alt sınıfın `_init_loading()` kancasını otomatik çalıştırır.
- Kalıcı Misk::Server worker'da yeniden kullanılan `$ctx` için istek başında `$ctx->start_request($env)` çağrılarak `$env` değeri `$ctx` ve `$ctx->http`'ye yeniden bağlanır, şablon/oturum/yetki/log/mesaj tamponları ve Router sıfırlanır, `_init_loading()` yeniden çalışır.
- İstek bitiminde `$ctx->end_request()` çağrılarak:
  - DB bağlantıları (`adb`, `cdb`, `sdb`) kapatılır; L1 cache, tamponlar, tekil (`$ctx`) kaydı ve istek bazlı durum temizlenir.
  - Önceki isteğin durumunun sonraki isteğe sızması engellenir.
- `DESTROY` yıkıcısı nesne kapsam dışına çıktığında kalan kaynakları güvenli şekilde serbest bırakır.

---

## 7. Ortak Bağlam Erişimcileri (`$ctx` Accessors)

Tüm `Misk::Apps::*` alt sınıfları (`Site`, `Admin`, `API`, `CLI`, `Static`, `Test`) `Misk::Apps` sınıfından miras aldığı aşağıdaki OOP erişimcilerini paylaşır:

| Erişimci | Döndürdüğü Nesne / Değer | Açıklama |
|---|---|---|
| `$ctx->msk` | `Misk::Core` | Süreç seviyesi çekirdek nesnesi |
| `$ctx->role` | Str (`site`\|`admin`\|`api`...) | Aktif uygulama rolü |
| `$ctx->opt` | Hashref | Başlatma seçenekleri |
| `$ctx->cfg` | Hashref | Birleştirilmiş sistem ve site konfigürasyonu |
| `$ctx->http` | `Misk::HTTP` | CGI/PSGI soyutlama katmanı (parametre, header, raw `content()`, cookie) |
| `$ctx->web` | `Misk::Web` | Web parametre doğrulama, tema, slot, API köprüsü |
| `$ctx->run` | `Misk::Apps::Runtime` | İstek düzeyi runtime (`call_action`, `use_module`, `do_exit`) |
| `$ctx->tpl` | `Misk::Template` | Şablon motoru |
| `$ctx->gui` | `Misk::Web::GUI` | Tablo, form ve sayfalama bileşenleri (CLI'da `Misk::CLI::GUI`) |
| `$ctx->rtr` | `Misk::Core::Router` | Rota çözümleme ve link üretimi (`link`, `link_full`) |
| `$ctx->adb` | `AmberDB` | Veritabanı motoru erişimi |
| `$ctx->sess` | `Misk::Session` | Oturum, CSRF ve işlem kilidi yöneticisi |
| `$ctx->session` | Hashref | Yüklenen aktif oturum veri hashref'i (`$ctx->sess->get_session` delegasyonu) |
| `$ctx->auth` | `Misk::Auth` | Kullanıcı parola doğrulama, login lock ve JWT/token servisi |
| `$ctx->msg` | `Misk::Core::Message` | İstek bazlı tipli mesaj tamponu (`error`, `warn`, `info`, `success`, `has_error`, `text`, `clear`) |
| `$ctx->log` / `$ctx->log_write(...)` | `Misk::Core::Log` | Sistem/hata günlüğü |
| `$ctx->event` | `Misk::Core::Event` | Olay (event/hook) tetikleyici |
| `$ctx->path` | Hashref | Proje dizin yolları (`root`, `base`, `data`, `theme` vb.) |
| `$ctx->domain` | `Misk::Core::Domain` | Domain listesi ve manifest yönetimi |
| `$ctx->manifest` | Hashref | Yüklü tüm domain `Manifest.pm` haritaları |
| `$ctx->service` / `util` / `math` / `crypt` / `token` / `file` | Servis / Araç nesneleri | `Misk::Service::*` ve `Misk::Util::*` kestirme erişimcileri |
| `$ctx->queue($name)` / `daemon()` | `Misk::Core::Queue` / `Daemon` | Önbellekli kuyruk ve arka plan supervisor erişimcileri |
| `$ctx->admin` / `member` / `user` | Hashref | Aktif yönetici/üye kimlik ve yetki kayıtları |
| `$ctx->load_config($name)` | Hashref | `config/$name.conf` dosyasını yükler |

---

## 8. Domain ve Manifest Entegrasyonu (`package_domains`)

Misk, uygulamaları monolitik dosya yığınları yerine **Domain-Driven (Etki Alanı Odaklı)** modüller halinde örgütler.

`$ctx->package_domains()` (veya `Misk::Apps->package_domains()`), `lib/` altındaki domain paketlerini ve her domainin `Manifest.pm` bildirimini tarar. Bir `Manifest.pm` dosyası şunları tanımlayabilir:
- `controller => { site => {...}, admin => {...}, api => {...} }`: Rota `(dom, mod)` ikilisini hedef controller sınıfı sonekine (`Site<Suffix>`, `Admin<Suffix>`, `API::<Suffix>`) bağlar.
- `api_public => { 'license/activate' => 1, ... }`: Bearer JWT gerektirmeyen açık API uç noktalarını bildirir.
- `url => { site => ..., admin => ... }`: Domain genelinde şablonlara enjekte edilen URL haritaları.
- `routes`, `select`, `image`: Router, Core API (`select`) ve `Misk::Web::Photo` çözümleme kuralları.

Eğer `Manifest.pm` içinde açık bir `controller` eşlemesi yoksa `Misk::Apps`, konvansiyon (convention-over-configuration) kuralını uygular:
- `site` rolü için → `{Domain}::Controller::Site{Mod}` (yoksa `{Domain}::Controller::Site{Domain}`)
- `admin` rolü için → `{Domain}::Controller::Admin{Mod}` (yoksa `{Domain}::Controller::Admin{Domain}`)
- `api` rolü için → `{Domain}::Controller::API{Mod}` (yoksa `{Domain}::Controller::API{Domain}`)

---

## 9. OOP Controller Mimarisi (`$ctx`)

Misk'te controller ve uygulama katmanı **OOP (`$ctx`)** yaklaşımına dayanır. Eski Exporter tabanlı sembol dışa aktarımı (`use Misk::Apps::Site qw(...)`) yerine doğrudan `$ctx` bağlamı kullanılır:

```perl
package Catalog::Controller::SiteProduct;
use Misk::Pragma;
use Misk::Apps;

my $ctx = Misk::Apps->new( role => 'site' );   # veya aksiyon içinde Misk::Apps->instance()

# Controller aksiyonları dışarıdan parametre almaz; girdiler $ctx->web->param ile okunur
sub show {
    my $id = $ctx->web->param('id');
    ...
}
```

- `Misk::Apps::Runtime::call_action` controller'ı `$ctx` argümanıyla `new($ctx)` üzerinden örnekler; istek içinde ayrıca `Misk::Apps->instance()` ile aktif `$ctx` her yerden alınabilir (paket üst seviyesinde `Misk::Apps->new(...)` önbelleklemesi PSGI'de tercih edilmemelidir).
- Controller metotlarına doğrudan parametre geçirilmez; rota ve URL girdileri `$ctx->web->param(...)`, dinamik form/JSON verileri ise `$ctx->http->param(...)` / `$ctx->http->content()` üzerinden alınır.

---

## 10. Rol Bazlı Rehberler

Her uygulamanın kendi güvenlik, oturum, yönlendirme ve yardımcı API ayrıntıları aşağıdaki özel rehberlerde anlatılmıştır:

| Rol | Rehber | Kapsam |
|---|---|---|
| **Site** | [TR.Misk-Apps-Site_Kullanim-Rehberi.md](TR.Misk-Apps-Site_Kullanim-Rehberi.md) | Ziyaretçi oturumu, tema/mobil, widget/slot, `maintenance.flag`, `site_error`/`form_error`, SEO |
| **Admin** | [TR.Misk-Apps-Admin_Kullanim-Rehberi.md](TR.Misk-Apps-Admin_Kullanim-Rehberi.md) | Çerez/token kimlik doğrulama, `privatekey`, IP ve brute-force koruması, `no_write`, şube/yıl yönetimi |
| **API** | [TR.Misk-Apps-API_Kullanim-Rehberi.md](TR.Misk-Apps-API_Kullanim-Rehberi.md) | Domain API (`{Domain}::Controller::API{Mod}`), HS256 JWT, `api_public`, Core API, `content()`, `api_ok`/`json_ok` |
| **CLI** | [TR.Misk-CLI_Kullanim-Rehberi.md](TR.Misk-CLI_Kullanim-Rehberi.md) | Konsol I/O, UTF-8/chcp, argüman ayrıştırma, terminal GUI ve cron görevleri |
| **Static** | `Misk::Apps::Static` (Aşağıda §10.1) | Oturum/şablon yükü olmadan ETag/304 görsel sunumu (`handle_image`) |
| **Test** | `Misk::Apps::Test` (Aşağıda §10.2) | Sahte kimlikli (`testadmin`/`testmember`), `no_exit`/`no_write` izole test bağlamı |

İlgili temel çerçeve rehberleri: [Kimlik Doğrulama (`Misk::Auth`)](TR.Misk-Auth_Kullanim-Rehberi.md) · [Veritabanı (`Misk::DB`)](TR.Misk-DB_Kullanim-Rehberi.md)

### 10.1 `Misk::Apps::Static` (Statik ve Rota Görseli Sunumu)

Oturum veya şablon motoru yüklemeden yüksek hızlı medya/görsel dağıtımı sağlar (`role=static`, eski `role=image` takma adıyla uyumlu):
- `_init_loading($c)` yalnızca `web->init_vars`, `web->init_paths` ve `$adb->set_datadir($ctx->{path}->{dbase_dir})` kurulumunu yapar.
- `handle_image($self, $ctx, %opts)` girdiyi (`type`, `path`) `$web->param` veya `PATH_INFO` / `QUERY_STRING` / `REQUEST_URI` üzerinden okur; `type` için `[a-z0-9\-]+` ve `..` dizin aşımı denetimi (`400 Bad Request`) uygular.
- Dosya adını `{slug}_{variant}.{ext}` biçiminde (`thumbnail` veya sayısal slot; `jpg|jpeg|png|gif|webp`) ayrıştırır, `$adb->get_slug($route_info->{table}, 1, $slug)` ve `$WebPhoto->resolve_route_image(...)` ile gerçek dosyayı bulur.
- Hem PSGI hem CGI modlarında `ETag` (`md5_hex`) ve `Cache-Control: public, max-age=2592000, immutable` başlıkları döner; `If-None-Match` eşleşmesinde `304 Not Modified`, dosya yoksa `404` üretir.

### 10.2 `Misk::Apps::Test` (Birim ve Entegrasyon Test Bağlamı)

Otomatik testler için güvenli, yan etkisiz bir `$ctx` ortamı kurar (`Misk::Apps::Test->new(%args)` varsayılanı: `role => 'test'`, `http_mode => 'cgi'`):
- `_init_loading($self)` otomatik olarak `no_exit => 1`, `no_write => 1`, `cfg->{use_year} = 0` ve `cfg->{use_section} = 0` bayraklarını ayarlar.
- Testlerde hazır kimlik doğrulama simülasyonu için sahte `$ctx->{admin}` (`user => 'testadmin'`, `authority => 10`, `statu => 1`) ve `$ctx->{member}` (`uid => 'testmember'`, `statu => 1`) kayıtlarını bağlar, `$adb->set_datadir($path->{dbase_dir})` atamasını yapar.

### 10.3 `Misk::Pragma` (Ortak Perl Pragma Standardı)

Tüm Misk ve domain modülleri başlangıçta tutarlı derleme kuralları için `Misk::Pragma` kullanır:

```perl
use Misk::Pragma;            # v5.16 + strict + warnings + utf8 içe aktarır
use Misk::Pragma qw(-bytes); # İkili/octet modüllerde (Misk::Server::*, Misk::DB::*) utf8, unicode_strings ve (varsa) bitwise pragma'yı kapatır
```

---

## 11. Hızlı Başvuru Tablosu (Cheat Sheet)

| Çağrı | Rol / Katman | Açıklama |
|---|---|---|
| `Misk::Apps->new( http_mode => 'cgi', env => \%ENV )` | Kurucu | `$ctx` oluşturur, `role` verilmezse `resolve_role($env)` çağırır ve `_init_loading()` çalıştırır |
| `Misk::Apps->resolve_role($env)` | Yönlendirme | `MISK_ROLE` -> `?role=` -> `PATH_INFO` -> `'site'` |
| `$ctx->dispatch()` | Orkestrasyon | `dom`/`mod`/`op` değerlerini Router'dan (veya CLI opts) alıp `$ctx->run->call_action()` çağırır |
| `$ctx->dispatch( $controller_mod, $op )` | Doğrudan Çağrı | Belirtilen controller modülü ve aksiyonu doğrudan çalıştırır (`Catalog::Controller::SiteCatalog` veya `Catalog_Site`) |
| `$ctx->dispatch( dom => $dom, mod => $mod, op => $op )` | Domain Çağrısı | `dom`/`mod`/`op` override eder (`op` büyük/küçük harf korunur) ve `call_action()` çağırır |
| `$ctx->start_request($env)` | Worker Tekrarı | Tekrar kullanılan PSGI `$ctx` için yeni `$env` bağlar, tamponları/Router'ı sıfırlar ve `_init_loading()` çalıştırır |
| `$ctx->run` | Runtime Erişimi | İstek kapsamlı `Misk::Apps::Runtime` nesnesini döner |
| `Misk::Apps->new( role => $role, %opts )` | Kurucu | İstek bağlamı `$ctx` oluşturur ve `_init_loading()` çalıştırır |
| `Misk::Apps->instance()` / `ctx()` | Tekil Erişim | Aktif isteğin `$ctx` nesnesini döner |
| `$ctx->end_request()` | Temizlik | İstek sonu bellek ve bağlam sıfırlaması (PSGI için zorunlu) |
| `$ctx->package_domains()` | Keşif | Yüklü domain listesi ve manifest haritasını döner |
| `misk exec --dom=manage --op=set_htaccess` | Apache / CGI | Uygulamanın `Manage` domaini üzerinden `app.cgi` tabanlı `.htaccess` dosyasını üretir/günceller (`Router` salt okuyucudur) |
