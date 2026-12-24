# Misk Framework v4.2.0 - Mimari ve Tam Bileşen Kullanım Haritası

**Sürüm:** 4.2.0  
**Tarih:** 2026-12-11  
**Yazar:** Maruf Çetin <marufcetin@gmail.com>  
**Lisans:** Artistic License 2.0  

---

## İçindekiler

1. [Genel Bakış, Katman Ayrımı ve Dizin Yapısı](#1-genel-bakış-katman-ayrımı-ve-dizin-yapısı)
2. [Giriş Noktaları, Başlatma (`Boot Flow`) ve Kullanım Sözleşmesi](#2-giriş-noktaları-başlatma-boot-flow-ve-kullanım-sözleşmesi)
3. [Çekirdek Sistemler (`Misk::Core`, `Misk::Apps` ve Alt Bileşenleri)](#3-çekirdek-sistemler-miskcore-miskapps-ve-alt-bileşenleri)
4. [Uygulama Koşucuları (`Misk::Apps::*`), Kimlik (`Misk::Auth`) ve Oturum (`Misk::Session`)](#4-uygulama-koşucuları-miskapps-kimlik-miskauth-ve-oturum-misksession)
5. [HTTP, Web, Uygulama Sunucusu ve Gerçek Zamanlı Katman](#5-http-web-uygulama-sunucusu-ve-gerçek-zamanlı-katman)
6. [Şablon ve Grafik Arayüz (`Misk::Template` ve `GUI`)](#6-şablon-ve-grafik-arayüz-misktemplate-ve-gui)
7. [Servisler (`Misk::Service::*`)](#7-servisler-miskservice)
8. [Yardımcı Araçlar (`Misk::Util::*`)](#8-yardımcı-araçlar-miskutil)
9. [Veri Katmanı (`Misk::DB`), AmberDB Entegrasyonu ve RAM-Disk Mimarisi](#9-veri-katmanı-miskdb-amberdb-entegrasyonu-ve-ram-disk-mimarisi)
10. [Hızlı Başvuru ve Metot Tablosu (Cheat Sheet)](#10-hızlı-başvuru-ve-metot-tablosu-cheat-sheet)

---

## 1. Genel Bakış, Katman Ayrımı ve Dizin Yapısı

**Misk**, hem geleneksel **CGI** hem de kalıcı **PSGI** (yerleşik sıfır bağımlılıklı `Misk::Server` dahil) ve **CLI** ortamlarında çalışan, düşük bağımlılıklı, iki katmanlı bağlam mimarisine sahip bir Perl uygulama çatısıdır.

v4.x mimarisiyle sistem üç ana bağımsız katmana ayrılmıştır:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                Uygulama Etki Alanları (Application Domains)             │
│  (Örn: Catalog, Member, Sales, Accounting - Controller, API, Manifest)  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│                        Misk Framework (v4.2.0)                          │
│  • Giriş & Çekirdek : Misk, Misk::Core ($msk), Misk::Apps ($ctx)        │
│  • Koşucular        : Site, Admin, API, CLI, Static, Test               │
│  • HTTP & Gerçek Zm.: Misk::HTTP (CGI/PSGI), Wire, WebSocket, SSE       │
│  • Uygulama Sunucusu: Misk::Server (Daemon, Prefork, Watcher, EventHub) │
│  • Kimlik & Oturum  : Misk::Auth (JWT/Lockout), Misk::Session (CSRF)    │
│  • Yönlendirme & Arayüz: Router, Template/Slot, Web::GUI, CLI::GUI, SEO │
│  • Servisler & Araç.: Crypt, File, Email, Image, Captcha, Token, Util   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│               Misk::DB & AmberDB (Bağımsız Veri Katmanı)                │
│  • Misk::DB::AmberDB (Auth / Server / Web rol adaptörleri)              │
│  • Flat-file NoSQL, B-Tree İndeksleme ve RAM-Disk katmanları (R0–R4)    │
│  • Çok Dilli Yerelleştirme (AmberDB::Locale) ve Para Birimi Sözlüğü     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Proje Dizin Yapısı

```
misk/
├── bin/
│   └── misk                        # CLI kontrol ve Misk::Server başlatma aracı
├── lib/
│   ├── Misk.pm                     # Ana OOP sarmalayıcı (new / boot / dispatch)
│   └── Misk/
│       ├── Pragma.pm               # Ortak pragma (strict, warnings, utf8 veya -bytes)
│       ├── Core.pm                 # Kalıcı çekirdek motoru ($msk) singleton'ı
│       ├── Core/                   # Config, Cron, Daemon, Domain, Event, Instance, Job, Log, Queue, Router, Runtime, Worker
│       ├── Apps.pm                 # İstek bazlı bağlam ($ctx) ve rol dağıtıcısı
│       ├── Apps/                   # Admin, API, CLI, Runtime, Site, Static, Test
│       ├── Auth.pm                 # Birleşik kimlik doğrulama, HS256 JWT ve brute-force kilidi
│       ├── Session.pm              # Rol bazlı oturum, CSRF koruması ve işlem kilidi (Web/CLI)
│       ├── DB.pm                   # Veritabanı sürücü cephesi (Facade)
│       ├── DB/                     # AmberDB.pm ve AmberDB/{Auth,Server}.pm adaptörleri
│       ├── HTTP.pm                 # Birleşik CGI/PSGI ağ geçidi
│       ├── HTTP/                   # CGI, PSGI/*, Env, Exit, Cookie, Client,
│       │                           # WebSocket (+ Frame), SSE, Wire (+ HTMX/Unpoly/Standard), Util
│       ├── Server.pm               # Sıfır bağımlılıklı HTTP/1.1 PSGI uygulama sunucusu
│       ├── Server/                 # Buffer, Loop, HTTP1, Connection, Daemon, Prefork, Watcher,
│       │                           # EventHub, Room, Driver/{PSGI,SSE,WebSocket}, Util/Proxy
│       ├── Template.pm             # Etiket tabanlı şablon derleyici (.htm)
│       ├── Template/               # Slot.pm (manifest + slot.conf widget yöneticisi)
│       ├── Web.pm                  # Web ortamı, parametre beyaz listesi, tema, mobil ve page_head/foot
│       ├── Web/                    # API, GUI, Image, SEO
│       ├── CLI.pm                  # Komut satırı cephe yöneticisi
│       ├── CLI/                    # Args, Console, GUI
│       ├── Service.pm              # Servis fabrika yöneticisi
│       ├── Service/                # Captcha, Crypt, Email, Image, Token
│       ├── Util.pm                 # Yardımcı araçlar yöneticisi
│       └── Util/                   # Excel, File, Hash, HTML, JSON, Markdown, Math, OS, Random, Storage, String, Validator, XML
├── docs/                           # Türkçe (docs/misk-docs/TR/) ve İngilizce kullanım rehberleri
└── t/                              # Birim ve entegrasyon testleri (core, apps, http, server, db, ...)
```

---

## 2. Giriş Noktaları, Başlatma (`Boot Flow`) ve Kullanım Sözleşmesi

Misk mimarisi iki net yaşam döngüsü katmanı sözleşmesine dayanır:

- **Süreç Katmanı (`$msk` - `Misk::Core`):** Süreç ömrü boyunca tekil (`singleton`) olarak yaşar. Yapılandırmaları (`cfg`), yolları (`path`), ana `AmberDB` kökünü, `service` ve `util` fabrikalarını ve domain `manifest` kayıtlarını tutar.
- **İstek Katmanı (`$ctx` - `Misk::Apps`):** Her HTTP veya CLI isteği için izole olarak üretilir. İstek başına `http`, `web`, `tpl`, `gui`, `rtr`, `adb`, `sess`, `auth`, `log`, `event`, `error` ve rol kimlik (`admin`/`member`/`user`) verilerini taşır. Kalıcı PSGI çalışanlarında her istek sonunda **`$ctx->reset_request()`** çağrılması zorunludur.

### Yöntem A: Modern OOP / PSGI Akışı (`app.psgi`)

PSGI sunucularında (`Misk::Server`, Starman, Plack) `$msk` boot sırasında bir kez başlatılır; her istekte rol çözülüp `$ctx` izole edilir:

```perl
use Misk;

# 1. Kalıcı süreç motorunu ($msk) bir kez başlatın (otomatik boot edilir)
my $msk = Misk->msk(
    http_mode => 'psgi',          # psgi | cgi | cli
    root_dir  => '/srv/myapp',    # İsteğe bağlı kök dizin
    dbase_dir => '/srv/myapp/.amberdb',
);

# 2. Her HTTP isteği için PSGI uygulama kapanışı
my $app = sub {
    my ($env) = @_;

    my $ctx = Misk->ctx( http_mode => 'psgi', role => 'site', env => $env );
    my $module = $web->param('module');
    $ctx->dispatch();

    my $res = $ctx->http->finalize();
    $ctx->reset_request();
    return $res;
};
```

> [!NOTE]
> `Misk->new(%args)` varsayılan olarak `layer => 'ctx'` kabul eder ve yeni bir `Misk::Apps` istek bağlamı döndürür. Kalıcı `Misk::Core` motoru için `Misk->new( layer => 'msk', %args )` (veya doğrudan `Misk->msk(%args)`) kullanılır.
> `'gb'` dil fallback değeri yalnızca `AmberDB` nesnesi oluşturulurken uygulanır; `language` değeri `.misk` yapılandırmasından okunur.

#### Global `$msk` ve `$ctx` Erişimi

```perl
use Misk::Core;
my $msk = Misk::Core->instance();   # Süreç seviyesi kalıcı çekirdek motoru ($msk)
my $cfg = $msk->cfg;                # Kalıcı motor yapılandırması

use Misk::Apps;
my $ctx = Misk::Apps->instance();   # Aktif istek bağlamı ($ctx) - eşdeğeri: Misk::Apps->ctx()
my $adb = $ctx->adb;                # İstek bazlı AmberDB oturumu
```

Hafif domain yardımcıları (ör. view/menü bileşenleri) oturum veya router yan etkileri tetiklemeden yalnızca `$msk` ve `$ctx` referanslarını almak için `use Misk::Core::Instance;` kullanabilir.

### Yöntem B: Tekil CGI Ön Denetleyici (`app.cgi`)

Tüm web rolleri (`site`, `admin`, `api`, `static`) tek bir `app.cgi` girişinden çalıştırılır; ayrı `.pl` betikleri kullanılmaz:

```perl
#!/usr/bin/perl
use FindBin;
use lib "$FindBin::Bin/lib";
use Misk::Apps;

# Rolü çözer (MISK_ROLE -> ?role= -> PATH_INFO -> 'site'),
# rol bazlı CGI zaman aşımını (static: 5s, site: 15s) uygular ve dağıtır.
Misk::Apps->dispatch( http_mode => 'cgi' );
```

### Yöntem C: Komut Satırı (`Misk::Apps::CLI`) ve Tek Satır Dispatch

```perl
# CLI betiği
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title   => 'Günlük Rapor',
    options => [ 'date=s' => 'Hedef tarih', 'dry-run|n' => 'Simülasyon' ],
);
$ctx->header( chcp => 'utf8' );
$ctx->dispatch( dom => 'report', mod => 'daily', op => 'run' );

# Misk facade üzerinden hızlı kullanım
use Misk;
Misk->ctx( role => 'cli' )->dispatch( dom => 'catalog', op => 'list_product' );
```

### Controller Kullanım Sözleşmesi

- Eski `Exporter` tabanlı sembol dışa aktarımı yerine OOP `$ctx` sözleşmesi esastır (`use Misk::Pragma; use Misk::Apps;`).
- `Misk::Apps::Runtime::call_action($module, $action)` hedef modülü `use_module($module, $ctx)` ile örnekler (`$module->new($ctx)` varsa çağırır) ve `$obje->$action()` metodunu yürütür.
- **Controller aksiyonları URL'den pozisyonel parametre almaz**; tüm girdiler `$ctx->web->param(...)`, `$ctx->http->param(...)` veya `$ctx->http->content()` üzerinden okunur. Ayrıntılar için [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)'ne bakın.

---

## 3. Çekirdek Sistemler (`Misk::Core`, `Misk::Apps` ve Alt Bileşenleri)

### `$msk` (`Misk::Core`) ve `$ctx` (`Misk::Apps`) Erişimcileri

`Misk::Core` (`$msk`), proses genelindeki kaynakları (`adb` master, `rtr`, `run`, `service`, `util`, `log`, `event`, `cfg`, `path`, `manifest`) taşırken; `Misk::Apps` (`$ctx`) her istekte bağımsız örnekler oluşturur ve `$ctx->msk` ile çekirdeğe bağlanır:

| Erişimci | Tür / Modül | Kapsam | Açıklama |
|---|---|---|---|
| `$ctx->msk` | `Misk::Core` | Süreç | Kalıcı çekirdek motoru |
| `$ctx->adb` | `AmberDB` | İstek (master `srv` bağlı) | Veritabanı ve yerelleştirme motoru |
| `$ctx->http` | `Misk::HTTP` | İstek | CGI / PSGI HTTP ağ geçidi |
| `$ctx->web` | `Misk::Web` | İstek | Parametre doğrulama, tema, URL ve web yardımcıları |
| `$ctx->tpl` | `Misk::Template` | İstek | `.htm` şablon motoru (`static` ve `cli` dışında) |
| `$ctx->gui` | `Misk::Web::GUI` / `Misk::CLI::GUI` | İstek | Web'de HTML arayüz, CLI'da terminal arayüz bileşenleri |
| `$ctx->run` | `Misk::Apps::Runtime` | İstek | `Misk::Core::Runtime` alt sınıfı (`no_write` & HTTP exit korumalı) |
| `$ctx->rtr` | `Misk::Core::Router` | İstek | URL çözümleme ve link üretimi |
| `$ctx->sess` | `Misk::Session` | İstek | Rol bazlı oturum, CSRF doğrulama ve kilit yönetimi |
| `$ctx->auth` | `Misk::Auth` | İstek | Kimlik doğrulama, token/JWT ve brute-force kilidi |
| `$ctx->log` | `Misk::Core::Log` | İstek | Yapılandırılmış loglayıcı (`$ctx->log_write(...)`) |
| `$ctx->event` | `Misk::Core::Event` | İstek | Pub/Sub olay ve filtre veri yolu |
| `$ctx->service` | `Misk::Service` | Paylaşılan (`$msk`) | Servis erişimci (`crypt`, `token`, `email`, `image`, `captcha`) |
| `$ctx->util` | `Misk::Util` | Paylaşılan (`$msk`) | Araç erişimci (`math`, `hash`, `json`, `string`, `markdown`, `file`, `os`, `storage`, ...) |
| `$ctx->{cfg}` / `$ctx->msk->cfg(...)` | Hashref / `Misk::Core::Config` | Paylaşılan (`$msk`) | Konfigürasyon erişimi (`$ctx->msk->cfg('section', 'key')`) |
| `$ctx->path` | Hashref | Paylaşılan (`$msk`) | Çözümlenmiş dizin ve URL yolları |

#### Yol Haritası (`$ctx->path` / `$ctx->{path}`)

```perl
$ctx->{path}{root_dir}       # Uygulama kök dizini
$ctx->{path}{base_dir}       # Web yayın dizini (public_html / public / htdocs)
$ctx->{path}{dbase_dir}      # Veritabanı dizini (.amberdb)
$ctx->{path}{queue_dir}      # Kuyruk dizini (.amberdb/queue)
$ctx->{path}{journal_dir}    # Günlük dizini (.amberdb/journal)
$ctx->{path}{daemon_dir}     # Daemon/Worker kayıt dizini (.amberdb/daemon)
$ctx->{path}{lib_dir}        # Uygulama modül dizini (lib)
$ctx->{path}{config_dir}     # Konfigürasyon dizini (config)
$ctx->{path}{ramdisk_dir}    # RAM-disk dizini (bağlıysa aktif yol, değilse "")
$ctx->{path}{lock_dir}       # Kilit dizini (.amberdb/lock veya RAM-disk lock)
$ctx->{path}{session_dir}    # Oturum dizini (.amberdb/session veya RAM-disk session)
$ctx->{path}{token_dir}      # Dosya tabanlı token dizini (.amberdb/token)
$ctx->{path}{log_dir}        # Log dosyaları dizini (.amberdb/logs)
$ctx->{path}{tpl_dir}        # Aktif rol/tema şablon dizini (template/<role>/<theme>)
$ctx->{path}{img_dir}        # Görsel dizini (images)
$ctx->{path}{base_url}       # Kanonik web taban URL'i (kök kurulumda "")
$ctx->{path}{tpl_url}        # Aktif tema URL öneki
$ctx->{path}{img_url}        # Görsel URL öneki
```

### `Misk::Core::Runtime` ve `Misk::Apps::Runtime`

Modüllerin dinamik yüklenmesini, istek içi önbelleklenmesini (`use_module`), sonsuz döngüye girmeden aksiyon çağrılmasını (`call_action`), zaman ölçümünü (`benchmark` / `benchmark_finalize`) ve güvenli çıkışı (`do_exit`) yönetir. `$ctx->run` (`Misk::Apps::Runtime`), `no_write` bayrağı aktifken yazma/silme işlemlerini (`open_file`, `do_unlink`) durdurur ve PSGI kipinde `exit()` yerine `Misk::HTTP::Exit` fırlatır:

```perl
my $run = $ctx->run;

# Modülü güvenli şekilde yükle ve örneğini al
my $model = $run->use_module( 'MyApp::Model::User', $ctx );

# Modülün sistemde var olup olmadığını kontrol et ve aksiyonu çalıştır
if ( $run->is_module('MyApp::Controller::Custom') ) {
    $run->call_action( 'MyApp::Controller::Custom', 'execute' );
}
```

### `Misk::Core::Router`

Gelen URL veya sorgu parametrelerini çözümler ve 13 elemanlı standart rota listesini döner; temiz link üretimi (`link`, `link_full`) yürütür. Salt okuyucudur (`.htaccess` üretimi uygulamanın `Manage` domainindedir):

```perl
# Örnekler: ?mod=catalog&op=view&id=105 veya /urun/laptop-a1-model.html
my ( $role, $dom, $mod, $op, $op2, $id, $start, $limit, $ref, $by, $find, $back, $sort )
    = $ctx->rtr->router();

# Temiz URL üretimi
my $url = $ctx->rtr->link( 'catalog/product/show', $id );
```

Ayrıntılar için [Yönlendirme ve Rota Sistemi](TR.Misk-Core-Routing_Sistem.md) rehberine bakın.

### `Misk::Core::Log`

Tarih bazlı günlük dönen (`{domain}_YYYY-MM-DD.log`), bellek tamponlu ve seviyelendirilmiş yapılandırılmış hata/işlem günlüğüdür:

```perl
my $log = $ctx->log;
$log->log_write( 'error', 'FATAL', 'Veritabanı bağlantısı koptu!' );
$log->log_write( 'site',  'INFO',  'Kullanıcı giriş yaptı: user_42' );

# Kısa metotlar ('error', 'warn', 'info', 'debug')
$log->warn('Geçersiz parametre denemesi');
```

### `Misk::Core::Event`

Öncelik (`priority`), tek seferlik dinleyici (`once`), lazy modül bağlama (`defer`), wildcard (`sales.order.*`), değer dönüştürme hattı (`filter`) ve durdurma (`halt`) destekli olay veri yoludur. Domain `Manifest.pm` içindeki `events => [...]` bildirimleri `register_manifest_events` ile otomatik bağlanır:

```perl
my $ev = $ctx->event;

# Olay dinleyicisi tanımla
$ev->on( 'user.registered' => sub {
    my ($user_data) = @_;
    # Hoş geldin e-postası gönder
}, priority => 10 );

# Olayı tetikle (notify)
$ev->trigger( 'user.registered', { email => 'ali@example.com', name => 'Ali' } );

# Değer dönüştürme hattı (pipeline)
my $price = $ev->filter( 'sales.price.calc', $base_price, $product );
```

### `Misk::Core::Config`, `Misk::Core::Queue`, `Job`, `Cron`, `Worker` ve `Daemon`

- **`Misk::Core::Config`:** Sıfır bağımlılıklı tekil yapılandırma deposudur (`core.conf`, `server.conf` ve RAM-disk config önbelleği). `$msk->load_config($name)` / `$ctx->load_config($name)` ve `$msk->cfg('section', 'key')` üzerinden erişilir.
- **`Misk::Core::Queue` & `Misk::Core::Job`:** Ağır işleri (`queue_dir/<ad>/{tmp,pending,processing,failed,done}` Maildir + Base64-TSV spool) asenkron işler. İşleyici kayıtları `Misk::Core::Job->register(...)` veya lazy `Misk::Core::Job->defer(...)` ile yapılır; `$ctx->queue($name)->push($event, \%payload)` ile eklenir.
- **`Misk::Core::Worker`, `Misk::Core::Cron` & `Misk::Core::Daemon`:** `queue`, `interval`, `cron` (5 alanlı takvim + makrolar) ve `command` worker'larını izole alt süreçler olarak çalıştırır (`$ctx->daemon->ensure_worker(...)`, `ensure_running()`, `bin/misk daemon|worker`). Ayrıntılar için bkz. [Arka Plan İşleme Rehberi](TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md).

---

## 4. Uygulama Koşucuları (`Misk::Apps::*`), Kimlik (`Misk::Auth`) ve Oturum (`Misk::Session`)

`Misk::Apps`, gelen isteğin rolünü (`MISK_ROLE` → `?role=` → `PATH_INFO` → `'site'`) çözerek ilgili alt sınıfa yönlendirir. Ortak yaşam döngüsü için [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)'ne bakın.

| Koşucu | Rol | Giriş / Tespit | Açıklama | Rehber |
|---|---|---|---|---|
| `Misk::Apps::Site` | `site` | Varsayılan (`app.cgi` / `app.psgi`) | Vitrin, `site_sess_id`, üye çerezi, slot/widget, `maintenance.flag` (503) | [Site](TR.Misk-Apps-Site_Kullanim-Rehberi.md) |
| `Misk::Apps::Admin` | `admin` | `/admin` veya `?role=admin` | Yönetici paneli, token/`privatekey`, `no_write` koruması, şube/yıl | [Admin](TR.Misk-Apps-Admin_Kullanim-Rehberi.md) |
| `Misk::Apps::API` | `api` | `/api` veya `?role=api` | JSON REST servisi, HS256 JWT (`authenticate`), `api_public`, `api_ok`/`api_error` | [API](TR.Misk-Apps-API_Kullanim-Rehberi.md) |
| `Misk::Apps::CLI` | `cli` | Komut satırı betikleri | Argüman ayrıştırma, UTF-8/chcp konsol, terminal GUI, cron | [CLI](TR.Misk-CLI_Kullanim-Rehberi.md) |
| `Misk::Apps::Static` | `static` | `/img/*`, `/image/*` veya `?role=static` | Router, Manifest ve `Misk::Web::Photo` tabanlı hafif görsel sunumu (ETag/304) | [Apps](TR.Misk-Apps_Kullanim-Rehberi.md) |
| `Misk::Apps::Test` | `test` | `t/*.t` | Admin ve Üye oturumlarını taklit eden izole test ortamı | - |

### Controller ve API Sınıf Çözümleme Kuralı

1. **Site (`role => 'site'`):** `{Domain}::Controller::Site{Mod}` → `{Domain}::Controller::Site{Domain}` → Manifest `controller->{site}->{$mod}`
2. **Admin (`role => 'admin'`):** `{Domain}::Controller::Admin{Mod}` → `{Domain}::Controller::Admin{Domain}` → Manifest `controller->{admin}->{$mod}`
3. **API (`role => 'api'`):** Manifest `controller->{api}->{$mod}` → `{Domain}::Controller::API{Mod}` → `{Domain}::Controller::API{Domain}`

### Örnek REST API Modülü (`{Domain}::Controller::API{Mod}`)

Bu kısım uygulama domain katmanına aittir (`$ctx->{path}{lib_dir}` altında). Varsayılan olarak `dispatch('api')` Bearer JWT doğrulamasını otomatik çalıştırır (manifest `api_public` ile işaretlenmedikçe):

```perl
package Catalog::Controller::APIProduct;

use Misk::Pragma;
use Misk::Apps;

sub new { bless { ctx => $_[1] }, $_[0] }

sub show {
    my $ctx  = Misk::Apps->instance();
    my $id   = $ctx->web->param('id');
    my $data = $ctx->adb->read_id( 'products', $id, { deflate => 1 } );

    return $data
        ? Misk::Apps::API::api_ok($data)
        : Misk::Apps::API::api_error( 404, 'Ürün bulunamadı' );
}

1;
```

### Birleşik Kimlik (`Misk::Auth`) ve Oturum (`Misk::Session`)

- **`Misk::Auth` (`$ctx->auth`):** `Misk::DB::AmberDB::Auth`, `Misk::Service::Token`, HS256 JWT (`issue_jwt` / `verify_jwt`), kullanıcı doğrulama (`authenticate_user`), sabit zamanlı karşılaştırma (`ct_eq`) ve brute-force kilit altyapısını (`login_lock_*`) tek noktada toplar; uygulama katmanında giriş kilitleri `$ctx->sess` üzerinden çağrılır.
- **`Misk::Session` (`$ctx->sess` veya `$ctx->web->session`):** Web (`site_sess_id`, `admin_sess_id`) ve CLI oturumlarını `AmberDB` RAM-disk (`R3`) üzerinde yönetir; `client_class` (`api`/`auth`/`session`/`anon`) sınıflandırması, mevcut oturumlarda otomatik **CSRF token** doğrulaması (`csrf_token`, `is_csrf_exempt`, `validate_csrf`), işlem kilitleri (`lock_start`, `lock_end`), iki aşamalı hız sınırı (`check_rate_limit`), 4 kademeli bot tespiti (`bot_tier`) ve `.amberdb/session/<ip>.ban` + `logs/banned_YYYY-MM-DD.ban` IP banlama sağlar.

---

## 5. HTTP, Web, Uygulama Sunucusu ve Gerçek Zamanlı Katman

### `Misk::HTTP` (`$ctx->http`)

CGI (`Misk::HTTP::CGI`) ve PSGI (`Misk::HTTP::PSGI`) protokollerini tek bir arabirimde birleştirir. Detaylar için [HTTP Kullanım Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md)'ne bakın:

```perl
my $http = $ctx->http;

# Parametre & ham gövde okuma
my $email = $http->param('email');
my @tags  = $http->multi_param('tags');
my $raw   = $http->content();        # Ham POST/PUT gövdesi
my $json  = $http->json();           # application/json ise çözümlenmiş hashref/arrayref

# Çerez okuma ve yazma
my $sid = $http->cookie('site_sess_id');
$http->cookie(
    -name     => 'site_sess_id',
    -value    => $sess_id,
    -expires  => '+30d',
    -httponly => 1,
    -secure   => 1,
    -samesite => 'Lax',
);

# JSON yanıtı ve gövde çıktısı
use Misk::Util::JSON qw(encode_json);
$http->header( -type => 'application/json', -charset => 'utf-8' );
$http->print( encode_json({ status => 'ok', count => 5 }) );

# HTTP yönlendirme
$http->redirect('/admin/login?error=expired');
```

### Girdi Doğrulama (`Misk::Util::Validator`)

`Validator`, tekil değerleri `{ type => ..., min => ..., max => ..., action => 'autocorrect'|'reject' }` kurallarına göre temizler/doğrular ve **`($clean_val, $is_valid)`** ikilisini döndürür:

```perl
my $val = $ctx->util->validator;   # veya $ctx->web->validator

my ( $email, $email_ok ) = $val->validate(
    $ctx->http->param('email'),
    { type => 'email', action => 'reject' }
);
my ( $age, $age_ok ) = $val->validate(
    $ctx->http->param('age'),
    { type => 'int', min => 18, max => 99, action => 'reject' }
);

# Kısayol: $web->param üzerinden kurallı okuma ve önbellekleme ($http->param saf ham girdi döndürür)
my $slug = $ctx->web->param( 'title', 'slug' );
my $id   = $ctx->web->param( 'id', { type => 'int', default => 0 } );
```

### `Misk::Web` (`$ctx->web`)

Web isteği yaşam döngüsünü yönetir: izinli router parametreleri (`$web->param`), mobil cihaz tespiti (`$web->is_mobile`), tema yükleme (`$web->init_theme`), sayfa yerleşimi (`$web->page_head`, `$web->page_foot`) ve alt modüller (`$web->gui`, `$web->seo`, `$web->photo`, `$web->api`, `$web->session`).

### `Misk::Server` ve Gerçek Zamanlı Alt Sistemler

- **`Misk::Server`** ([Server Rehberi](TR.Misk-Server_Kullanim-Rehberi.md)): Sıfır CPAN bağımlılıklı HTTP/1.1 PSGI sunucusudur. `Daemon` (tek süreç, Windows/MSYS2 varsayılanı), `Prefork` (Linux çoklu worker, `SIGHUP`/`--epoch-file` kesintisiz reload) ve `Watcher` (`-w` geliştirme izleyici) kipinde `bin/misk server` ile çalışır. `Proxy` doğrulayıcısı ve `EventHub` (`AmberDB` R2/R3/R4 paylaşımı) / `Room` soyutlamasını içerir.
- **`Misk::HTTP::WebSocket`** ([WebSocket Rehberi](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md)): PSGI üzerinde ertelenmiş `$http->websocket->accept(...)`, değişmez plain `$ws->context`, mesaj kapsamlı `$ws->adb` ve Origin CSWSH koruması sunar.
- **`Misk::HTTP::SSE`** ([SSE Rehberi](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md)): `$http->sse->accept(...)` ile PSGI üzerinde kalıcı, CGI üzerinde kısa ömürlü `text/event-stream` akışı, `EventHub` üzerinden `publish()` ve `Last-Event-ID` / `resync` akışı sağlar.
- **`Misk::HTTP::Wire`** ([Wire Rehberi](TR.Misk-HTTP-Wire_Kullanim-Rehberi.md)): HTMX ve Unpoly fragment isteklerini `$http->wire` altında algılar; `is_partial`, `oob()` ve `redirect()` ile tek controller kodundan hem tam sayfa hem fragment yanıtı üretir.

---

## 6. Şablon ve Grafik Arayüz (`Misk::Template` ve `GUI`)

### `Misk::Template` (`$ctx->tpl`)

`template/<role>/<theme>/*.htm` dosyalarını işleyen yüksek hızlı etiket tabanlı şablon derleyicisidir (`eval` kullanmaz). Slot widget yönetimi `Misk::Template::Slot` üzerinden yürütülür. Ayrıntılar için [Şablon Motoru Rehberi](TR.Misk-Template_Kullanim-Rehberi.md)'ne bakın:

```html
<!-- template/site/default/header.htm -->
<!DOCTYPE html>
<html>
<head><title>$view->{title}</title></head>
<body>
```

```perl
my $tpl = $ctx->tpl;
$tpl->{view}->{title} = 'Ana Sayfa';
my $html = $tpl->load_template('header');
$ctx->http->print($html);
```

### `Misk::Web::GUI` (`$ctx->gui`) ve `Misk::CLI::GUI`

- **Web GUI (`Misk::Web::GUI`):** `template/{role}/{theme}/gui/*.htm` şablonlarını kullanarak CSS çatısından bağımsız deklaratif HTML bileşenleri üretir ([GUI Rehberi](TR.Misk-Web-GUI_Interface.md)):

```perl
my $gui = $ctx->gui;

# 1. Tablo Görünümü (table_view): head + lines (+ opsiyonel menu)
my $table_html = $gui->table_view({
    head  => [ 'ID', 'Ürün Adı', 'Fiyat' ],
    lines => [
        [ 1, 'Laptop', '₺25.000' ],
        [ 2, 'Mouse',  '₺450' ],
    ],
});

# 2. Sayfalama (pagenation): pozisyonel ($start, $limit, $count, $link, $js)
my $nav_html = $gui->pagenation( 0, 20, 250, '/catalog/category_list/computer' );
```

- **CLI GUI (`Misk::CLI::GUI`):** `cli` rolünde `$ctx->gui` üzerinden terminal başlıkları (`page_head`, `page_foot`), anahtar-değer listeleri (`kv`), ASCII tablolar (`table`), durum rozetleri (`status_ok`..`status_fail`) ve ilerleme çubuğu (`progress`) sunar.

---

## 7. Servisler (`Misk::Service::*`)

Tüm servisler `$ctx->service` (veya `$ctx->crypt`, `$ctx->token`, `$ctx->file` kestirmeleri) üzerinden lazy-load edilip önbelleklenir. Ayrıntılar için [Misk::Service Rehberi](TR.Misk-Service_Kullanim-Rehberi.md)'ne bakın.

### 1. Kriptografi (`Misk::Service::Crypt`)

Argon2id parola hashleme, AES-256-GCM simetrik şifreleme, CSPRNG rastgele token ve HMAC-SHA256 imzalama:

```perl
my $crypt = $ctx->crypt;

my $hash = $crypt->hash_password('GizliSifre!123');
if ( $crypt->verify_password( 'GizliSifre!123', $hash ) ) {
    # Doğrulandı
}

my $encrypted = $crypt->encrypt( 'APIAnahtari', $key );
my $decrypted = $crypt->decrypt( $encrypted, $key );
```

### 2. Süreli Token ve Bilet Yönetimi (`Misk::Service::Token`)

`.amberdb/token/` altında JSON tabanlı, TTL ve tek kullanımlık (`one_time`) destekli token yönetimi:

```perl
my $token = $ctx->token;

my $tok  = $token->create( type => 'cli', user => 'admin', authority => 9, ttl => 3600 );
my $info = $token->verify( $tok, 'cli' );
$token->revoke($tok);
$token->sweep();
```

### 3. E-Posta (`Misk::Service::Email`)

```perl
my $mailer = $ctx->service->email;
$mailer->send_email(
    'noreply@domain.com',
    'alici@domain.com',
    'Siparişiniz Onaylandı',
    '<p>Merhaba, siparişiniz kargoya verildi.</p>',
);
```

### 4. Görsel İşleme (`Misk::Service::Image`)

ImageMagick / `Imager` ile boyutlandırma, format dönüştürme ve Pure-Perl binary header boyut okuma (`image_size`):

```perl
my $img = $ctx->service->image;

my ( $w, $h ) = $img->image_size('orijinal.png');
$img->geometry( 300, 'orijinal.png', 'thumbnail.webp', 85 );
```

### 5. CAPTCHA (`Misk::Service::Captcha`)

Şifreli matematiksel doğrulama sorusu üretimi ve form doğrulaması:

```perl
my $captcha = $ctx->service->captcha;

# Form içinde hidden + soru input HTML'i üretir
my $html = $captcha->print_captcha('iamhuman');

# Form gönderiminde doğrular
my $ok = $captcha->read_captcha('iamhuman');
```

---

## 8. Yardımcı Araçlar (`Misk::Util::*`)

### `Misk::Util::String`

Metin kırpma, ASCII dönüştürme, boşluk temizleme, HTML↔Metin dönüştürme ve içerik sınıflandırma araçları:

```perl
my $str = $ctx->util->string;

my $ascii = $str->to_ascii('Işık Şampiyon');       # "Isik Sampiyon"
my $kisa  = $str->short_title( $baslik, 32 );
my $ozet  = $str->truncate_text( $html_aciklama, 120 );
my $tip   = $str->what_isthis('user@example.com'); # "email" | "gsm" | "tcno" | ...
my $html  = $str->text2html($duz_metin);
```

> [!NOTE]
> Yerelleştirilmiş büyük/küçük harf dönüşümleri (`uc`, `lc`, `ucfirst`) `AmberDB::Locale` / `$ctx->adb` üzerinden; URL uyumlu `slug` üretimi ise `$ctx->util->validator->validate($metin, 'slug')` üzerinden yapılır.

### `Misk::Util::Math`

Finansal ve sayısal hesaplamalar (KDV, indirim, kâr marjı, kuruş kayıpsız bölme, sayfalama matematiği):

```perl
my $math = $ctx->math;

my $yuvarli = $math->round_number( 12500.556, 2 ); # "12500.56"
my $kdvli   = $math->tax_add( 100, 20 );           # 120
my $kdv     = $math->tax_amount( 120, 20 );        # 20
my $parca   = $math->split_amount( 100, 3 );       # [ 33.34, 33.33, 33.33 ]
```

### `Misk::Util::JSON`, `Hash`, `Markdown`, `HTML`, `Random`, `Excel`, `File`, `XML`, `OS`, `Storage`

- **`Misk::Util::JSON` (`$ctx->util->json`):** `JSON::XS` varsa otomatik hızlandırılmış, yoksa çekirdek `JSON::PP` kullanan `encode_json`, `decode_json`, `read_json`, `write_json`.
- **`Misk::Util::Hash` (`$ctx->util->hash`):** `hash_diff`, `hash_reverse`, `hash2array`.
- **`Misk::Util::Markdown` (`$ctx->util->markdown`):** Sıfır bağımlılıklı `markdown2html`.
- **`Misk::Util::HTML` (`$ctx->util->html`):** Pure-Perl tokenizer, allowlist tabanlı XSS sanitizer (`sanitize`) ve düz metin dönüştürücü (`to_text`).
- **`Misk::Util::Random` (`$ctx->util->random`):** `Crypt::PRNG` (kuruluysa) → OS native CSPRNG (`/dev/urandom` / `RtlGenRandom`) fallback zinciri (`random_bytes`, `random_int`, `random_hex`, `random_token`).
- **`Misk::Util::File` (`$ctx->util->file` / `$ctx->file`):** `no_write` kipine duyarlı dosya I/O, dizin işlemleri, tar/zip arşiv ve yükleme yardımcısı.
- **`Misk::Util::Excel` (`$ctx->util->excel`) & `Misk::Util::XML` (`$ctx->util->xml`):** Kuruluysa `Spreadsheet::XLSX`/`Excel::Writer::XLSX` ve `XML::Parser`, yoksa yerleşik Pure-Perl motorları kullanır (`Misk::Util::File` tarafından da kullanılır).
- **`Misk::Util::OS` (`$ctx->util->os`) & `Misk::Util::Storage` (`$ctx->util->storage`):** Çapraz platform süreç/PID kilidi/IPC yardımcıları (`OS`) ve atomik dosya + Base64-TSV dayanıklı akış katmanı (`Storage`).

---

## 9. Veri Katmanı (`Misk::DB`), AmberDB Entegrasyonu ve RAM-Disk Mimarisi

Misk, veritabanı ve yerelleştirme işlevlerini bağımsız **`AmberDB`** motoruna ve ince **`Misk::DB`** sürücü cephesine devreder.

### `Misk::DB` Sürücü Cephesi

Özellikle sunucu ve kimlik katmanları rol bazlı adaptörlere `Misk::DB` üzerinden erişir:

```perl
use Misk::DB;

my $db = Misk::DB->new(
    driver    => 'AmberDB',
    dbase_dir => '/srv/myapp/.amberdb',
    tier      => 'r3',
);

my $auth_adapter   = $db->auth;     # Misk::DB::AmberDB::Auth (user_account CRUD + Argon2id)
my $server_adapter = $db->server;   # Misk::DB::AmberDB::Server (EventHub + Room presence)
```

### RAM-Disk Hızlandırma Katmanları (`use_ramdisk` / `tier`)

| Seviye | Takma Ad (`Misk::DB`) | Çalışma Şekli | Kullanım Amacı |
|---|---|---|---|
| `0` | `r0` / `disk` | Doğrudan fiziksel disk dosyası (`.db`, `.inx`) | Güvenli, standart kalıcı depolama |
| `1` | `index` | İndeksler RAM'den okunur, diske çift yazılır | Arama ve filtreleme hızlandırma |
| `2` | `r2` / `mirror` / `dual` | Çift taraflı senkron aynalama (RAM + Disk) | Kalıcı yüksek okuma performansı |
| `3` | `r3` / `temp` / `volatile` | Salt uçucu RAM-disk (kalıcı disk kaydı yok) | Oturumlar, kilitler, sepetler, geçici tokenlar |
| `4` | `r4` / `async` | Yazma arkada asenkron işlenir (Write-behind) | Yoğun veri girişleri (sistem servisi olarak AmberDB sync daemon gerektirir) |

### Para Birimi Yönetimi (Domain + `AmberDB::Locale::Currency`)

Para birimi varsayımı Misk çekirdeğine gömülmez; ihtiyaç duyan domain (ör. `Catalog`/`Sales`, `shop` konfigürasyonu) `web.config.loaded` olayında veya model katmanında `AmberDB::Locale::Currency` üzerinden çözümler:

```perl
my $curr_code = $ctx->msk->cfg( 'shop', 'para_birimi' ) || 'TRY';
my $sembol    = AmberDB::Locale::Currency->cur_symbol($curr_code);
my @options   = AmberDB::Locale::Currency->cur_all();
```

---

## 10. Hızlı Başvuru ve Metot Tablosu (Cheat Sheet)

| İhtiyaç | Çözüm Yolu |
|---|---|
| Süreç çekirdeği / İstek bağlamı al | `Misk::Core->instance()` (`$msk`) / `Misk::Apps->instance()` (`$ctx`) |
| İstek parametresini oku | `$ctx->web->param('id')`, `$ctx->web->{param}{id}` veya `$ctx->http->param('id')` |
| Ham JSON gövdesi oku | `$ctx->http->content()` veya `$ctx->http->json()` |
| Parametre doğrula / slug üret | `$ctx->util->validator->validate($val, { type => 'email', action => 'reject' })` / `$ctx->web->param('title', 'slug')` |
| Çerez oku / yaz | `$ctx->http->cookie('ad')` / `$ctx->http->cookie(-name => 'ad', -value => $v, -httponly => 1)` |
| Veritabanından kayıt getir / yaz | `$ctx->adb->read_id('tablo', $id)` / `$ctx->adb->insert_record('tablo', \%veri)` |
| Oturumu yükle ve CSRF al | `$ctx->sess->load_session('site')`; `$ctx->sess->csrf_token()` |
| Kimlik doğrula / JWT üret | `$ctx->auth->authenticate_user($u, $p)` / `$ctx->auth->issue_jwt($u, $yetki)` |
| Dinamik aksiyon çağır | `$ctx->run->call_action('Paket::Adı', 'metot')` |
| Olay tetikle | `$ctx->event->trigger('olay.adi', \%veri)` |
| Şablon render et | `$ctx->tpl->load_template('yol/sablon_adi')` |
| Tablo / Sayfalama HTML üret | `$ctx->gui->table_view(\%spec)` / `$ctx->gui->pagenation($start, $limit, $count, $link)` |
| Parola hashle / doğrula | `$ctx->crypt->hash_password($plain)` / `$ctx->crypt->verify_password($plain, $hash)` |
| Süreli token oluştur / doğrula | `$ctx->token->create(type => 'cli', ...)` / `$ctx->token->verify($tok, 'cli')` |
| Görsel boyutlandır | `$ctx->service->image->geometry(300, $src, $dst, 85)` |
| JSON API yanıtı ver | `Misk::Apps::API::api_ok(\%veri)` / `api_error(404, $msg)` veya `$ctx->web->api->json_ok($data)` |
| Hata logu kaydet | `$ctx->log->log_write('error', 'FATAL', $mesaj)` veya `$ctx->log->error($mesaj)` |

---

## Modül Rehberleri Dizini

* Çekirdek, Oturum & DB: [Misk::Core](TR.Misk-Core_Kullanim-Rehberi.md) · [Daemon/Worker/Cron](TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md) · [Runtime](TR.Misk-Core-Runtime_Kullanim-Rehberi.md) · [Router](TR.Misk-Core-Routing_Sistem.md) · [Session](TR.Misk-Session_Kullanim-Rehberi.md) · [Misk::Auth](TR.Misk-Auth_Kullanim-Rehberi.md) · [Misk::DB](TR.Misk-DB_Kullanim-Rehberi.md)
* Uygulamalar & Mimari: [Örnek Uygulama](TR.Misk-Ornek-Uygulama_Rehberi.md) · [Modüler Monolit](TR.Misk-Moduler-Monolit_Rehberi.md) · [Misk::Apps](TR.Misk-Apps_Kullanim-Rehberi.md) · [Site](TR.Misk-Apps-Site_Kullanim-Rehberi.md) · [Admin](TR.Misk-Apps-Admin_Kullanim-Rehberi.md) · [API](TR.Misk-Apps-API_Kullanim-Rehberi.md) · [CLI](TR.Misk-CLI_Kullanim-Rehberi.md)
* HTTP & Sunucu: [Misk::HTTP](TR.Misk-HTTP_Kullanım-Rehberi.md) · [CGI & PSGI](TR.Misk-HTTP-CGI-PSGI_Kullanim-Rehberi.md) · [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) · [Wire](TR.Misk-HTTP-Wire_Kullanim-Rehberi.md) · [SSE](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md) · [WebSocket](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md) · [Misk::Server](TR.Misk-Server_Kullanim-Rehberi.md)
* Web, Şablon & Araçlar: [Misk::Web](TR.Misk-Web_Kullanim-Rehberi.md) · [GUI](TR.Misk-Web-GUI_Interface.md) · [Image](TR.Misk-Web-Image_Kullanim-Rehberi.md) · [SEO](TR.Misk-Web-SEO_Kullanim-Rehberi.md) · [Template](TR.Misk-Template_Kullanim-Rehberi.md) · [Service](TR.Misk-Service_Kullanim-Rehberi.md) · [SMTP](TR.Misk-Service-Email-SMTP.md) · [Util](TR.Misk-Util_Kullanim-Rehberi.md) · [Validator](TR.Misk-Util-Validator_Kullanim-Rehberi.md)
