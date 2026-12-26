# Misk Framework - Domain Bazlı Modüler Monolit Örnek Uygulama Rehberi

**Amaç:** Misk Framework ile sıfırdan domain bazlı bir modüler monolit uygulamanın (`eticaretim` referans yapısıyla) nasıl kurulduğunu, katmanların nasıl bağlandığını ve `Catalog` örneği üzerinden `Site`, `Admin` ve `API` rollerinin nasıl çalıştığını göstermek.  
**Ayrıca Bkz.:** [Modüler Monolit Rehberi](TR.Misk-Moduler-Monolit_Rehberi.md) | [Mimari Harita](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md) | [Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) | [Router Rehberi](TR.Misk-Core-Routing_Sistem.md) | [Session Rehberi](TR.Misk-Session_Kullanim-Rehberi.md)

---

## 1. Domain Bazlı Modüler Monolit Nedir?

Misk ile geliştirilen uygulamalarda iş alanları (**domain**) teknik katmanlara (`all_controllers/`, `all_models/`) değil, doğrudan iş kapsamına (`Catalog/`, `Member/`, `Sales/`, `Website/`) göre gruplanır:

* **Tek Süreç, İzole Alanlar:** Tüm domainler tek bir PSGI/CGI uygulamasında (monolit) çalışır; ancak her domain kendi `Manifest.pm`, `Controller/`, `API/`, `Model/`, `Action/`, `Config/` ve `View/` dosyalarını taşır.
* **Otomatik Keşif (`lib/init.pl` ve `Manifest.pm`):** `lib/init.pl` başta `lib_dir`i belirler. `Misk::Core->boot` sırasında yalnızca `Manifest.pm` içeren aktif domainler keşfedilir; controller eşlemeleri, URL haritaları, şema/konfigürasyon bağımlılıkları, widget'lar ve event abonelikleri çekirdeğe kaydolur.
* **Rol Ayrımı (`site`, `admin`, `api`):** Aynı domain altında ziyaretçi vitrini (`SiteCatalog.pm`), yönetim paneli (`AdminCatalog.pm`) ve JSON REST API (`API/Admin.pm`) bir arada ama birbirinden izole çalışır.

---

## 2. Örnek Proje Dizin Şeması (`myapp/`)

```text
myapp/
├── .amberdb/                           # Veritabanı veri, şema ve çalışma dizini
│   ├── schema/                         # Tablo şema tanımları (boot/preload'da yüklenir)
│   │   └── catalog_product.table       # Ürün tablosu şeması
│   ├── table/                          # Kalıcı tablo verileri
│   ├── session/                        # Oturum dosyaları
│   ├── logs/                           # Günlük hata ve işlem logları (error_YYYY-AA-GG.log)
│   ├── journal/                        # İşlem günlüğü
│   └── lock/                           # Dosya kilitleri
├── config/                             # Uygulama ve domain konfigürasyonları
│   ├── core.conf                       # Temel uygulama ayarları
│   ├── theme.conf                      # Rol bazlı aktif temalar
│   └── shop.conf                       # Mağaza / katalog ayarları
├── app.psgi                            # PSGI giriş noktası (üretim ve kalıcı sunucu)
├── app.cgi                             # CGI giriş noktası
├── lib/                                # Uygulama kütüphaneleri ve domain modülleri
│   ├── init.pl                         # Kütüphane yolları (@INC), UTF-8 I/O
│   └── Catalog/                        # Örnek domain: Catalog
│       ├── Manifest.pm                 # Çekirdek başlangıcında okunan domain bildirimi
│       ├── Controller/                 # Web Controller modülleri
│       │   ├── SiteCatalog.pm          # Site rolü (vitrin) controller'ı
│       │   └── AdminCatalog.pm         # Admin rolü (yönetim paneli) controller'ı
│       ├── API/                        # JSON REST API uç noktaları
│       │   └── Admin.pm                # Yönetim/katalog API modülü
│       ├── Model/                      # Veri ve iş kuralları (AmberDB erişimi)
│       │   └── Product.pm              # Ürün modeli
│       └── View/                       # Sunum ve widget yardımcıları
│           ├── Site.pm                 # Site görünüm yardımcısı
│           └── Widget.pm               # Widget denetleyicisi
└── template/                           # Şablon ana dizini
    ├── site/                           # Site rolü şablonları
    │   └── bookish/                    # Aktif tema (theme_site = bookish)
    │       ├── header.htm              # Ortak üst şablon
    │       ├── footer.htm              # Ortak alt şablon
    │       └── catalog/                # Catalog domain şablonları
    │           ├── action/             # Controller aksiyon şablonları
    │           │   ├── main_index.htm
    │           │   ├── widget_toplist.htm
    │           │   └── print_catalog.htm
    │           └── widget/             # Widget şablonları
    ├── admin/                          # Admin rolü şablonları
    │   └── default/                    # Aktif admin teması (theme_admin = default)
    │       ├── header.htm
    │       ├── footer.htm
    │       └── catalog/
    └── api/                            # API şablonları (varsa)
        └── default/
```

---

## 3. Veritabanı, Kütüphane Başlatma ve Konfigürasyon

### 3.1 `config/core.conf` ve `config/theme.conf`

Uygulamanın temel kimliğini, URL davranışını ve rol temalarını tanımlar (`tab` ayracıyla):

`config/core.conf`:
```text
developer_email	dev@example.com
time_offset	0
language	tr
main_module	catalog
use_alphabet	0
site_id	myapp
currency_icon	₺
gateway	cgi
page_items	24
top10_count	10
clean_urls	1
rewrite_url	1
use_ramdisk	0
```

`config/theme.conf`:
```text
theme_site	bookish
theme_mobile	mobile
theme_admin	default
theme_api	default
theme_cli	default
```

### 3.2 `lib/init.pl`

Tüm giriş noktaları (`app.psgi`, `app.cgi`, `cli.pl`) ilk olarak `lib/init.pl` dosyasını yükler. Burada yerel `lib/` yolu `@INC` başına eklenir, `STDOUT`/`STDERR` UTF-8 olarak ayarlanır ve aktif domaini tanımlanır:

```perl
use strict;
use warnings;
use Time::HiRes ();
use File::Basename ();
use Cwd ();

BEGIN {
    our $lib_dir = Cwd::abs_path( File::Basename::dirname(__FILE__) );
    $lib_dir =~ tr{\\}{/};

    # Geliştirme ortamındaki yerel CPAN depoları (varsa)
    my @external_libs = (
        '/home/foobar/lib',
    );
    my @valid_libs = grep { -d $_ } @external_libs;

    unshift @INC, $lib_dir, @valid_libs;
}

binmode( STDOUT, ":raw:utf8" );
binmode( STDERR, ":raw:utf8" );

1;
```

### 3.3 `.amberdb/schema/catalog_product.table`

`$adb->load_schemas()` ile kalıcı motor üzerine yüklenir. Şemalar Perl hashref sözdizimiyle yazılır; sütun indeksleri `blocks` dizisindeki sıraya karşılık gelir:

```perl
{
    name         => "Product",
    record_index => 1,
    use_junk     => 1,
    junk_rules   => [
        [ 6, "ne", 1 ],
    ],
    search_block => [ 2,3,4 ],
    match_block  => [ 1,2,3,6 ],
    keep_deleted => 1,
    log_owner    => 1,
    slug_block   => [ 3,4 ],
    use_ramdisk  => 1,
    blocks       => [
        { id => "id",           name => "ID",            type => "auto_id", input => "hidden",       valid => "auto_num", rdbm => "",                   option => "" }, # 0
        { id => "cat",          name => "Category",          type => "text",    input => "selectbutton", valid => "",         rdbm => "catalog_category;2", option => "" }, # 1
        { id => "firm",         name => "Publisher",         type => "text",    input => "selectbutton", valid => "",         rdbm => "catalog_producer;2", option => "" }, # 2
        { id => "auth",         name => "Author",         type => "text",    input => "selectbutton", valid => "",         rdbm => "catalog_contributor;2", option => "" }, # 3
        { id => "name",         name => "Name",          type => "text",    input => "text",         valid => "not_null", rdbm => "",                   option => "" }, # 4
        { id => "price",        name => "Price",         type => "num",     input => "num",          valid => "",         rdbm => "",                   option => "" }, # 5
        { id => "sales_status", name => "Sales Status", type => "option",  input => "select",       valid => "",         rdbm => "",                   option => "1:Sales,0:Not for Sale" }, # 6
    ],
}
```

---

## 4. Giriş Noktası (`app.psgi` ve `app.cgi`)

Uygulama hem kalıcı PSGI sunucusunda (`Misk::Server` / Plack) hem de klasik CGI altında aynı domain kodunu çalıştırır.

### 4.1 `app.psgi` (PSGI / Üretim Önerilen)

PSGI modunda `BEGIN` bloğunda `lib/init.pl` ve `Misk::Core->boot` bir kez çalışır, `*CORE::GLOBAL::exit` koruması eklenir, şemalar ve çekirdek modüller önceden yüklenir. Her istekte statik dosyalar ve `/ws` / `/sse` uç noktaları hızlı yoldan ayrılır; diğer istekler `%WORKER_CTX{$role}` üzerinden yeniden kullanılabilir `$ctx` nesnesiyle `dispatch` edilir ve istek sonunda `$ctx->end_request()` çağrılır:

```perl
use File::Basename ();
use Cwd ();

my $APP_DIR;
BEGIN {
    $ENV{MISK_MODE} = 'psgi';
    $APP_DIR = Cwd::abs_path( File::Basename::dirname(__FILE__) );
    $APP_DIR =~ tr{\\}{/};
    $APP_DIR =~ s{^/([a-zA-Z])/}{uc($1) . ":/"}e;
    require "$APP_DIR/lib/init.pl";
    require Misk::Core;
    my $ctx = Misk::Core->boot(
        root_dir   => $APP_DIR,
        base_dir   => $APP_DIR,
        dbase_dir  => "$APP_DIR/.amberdb",
        http_mode  => 'psgi',
        clean_urls => 1,
    );
    $ctx->{cfg}->{no_exit} = 1;
    *CORE::GLOBAL::exit = sub {
        my $code = shift // 0;
        warn "[PSGI] Worker prevented exit($code) from " . join( ":", caller ) . "\n"
          if $ENV{MISK_DEBUG};
    };
}

use Misk::Pragma;
use Misk::Core;
use Misk::Apps;
use Misk::HTTP::PSGI::Static;

my $msk = Misk::Core->instance();

# Sunucu başlangıcında bir kez yapılan ön yüklemeler
$msk->{cfg}->{no_exit}     = 1;
$msk->{cfg}->{use_year}    = 0;
$msk->{cfg}->{use_section} = 0;
$msk->adb->load_schemas();

for my $mod (
    'Misk::HTTP',
    'Misk::Web',
    'Misk::Service',
    'Misk::Util::File',
    'Misk::Service::Image',
    'Misk::Core::Router',
    'Misk::Apps::Site',
    'Misk::Apps::Admin',
    'Misk::Apps::API',
) {
    eval { $msk->{run}->use_module($mod) };
}

my $static = Misk::HTTP::PSGI::Static->new(
    root => $APP_DIR,
    path => qr{^/(?:assets|css|js|template|images|cdn|favicon\.ico|robots\.txt)}i,
);

# Rol bazlı yeniden kullanılabilir worker bağlamları
my %WORKER_CTX;

my $app = sub {
    my $env = shift;

    # 1. Statik dosya hızlı yolu
    if ( my $static_res = $static->handle($env) ) {
        return $static_res;
    }

    my $path_info = $env->{PATH_INFO} // '';
    if ( $path_info =~ m{^/(?:assets|css|js|template|images|cdn)/}i
        || $path_info =~ m{\.(?:css|js|png|jpg|jpeg|gif|ico|woff2?|ttf|svg|map)$}i )
    {
        return [ 404, [ 'Content-Type' => 'text/plain' ], ['404 Not Found'] ];
    }

    # 1b. Gerçek zamanlı WebSocket (/ws) ve SSE (/sse) uç noktaları
    if ( $path_info eq '/ws' ) {
        my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
        my $ws   = $http->websocket;
        if ( !$ws->is_upgrade_request ) {
            $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
            $http->print('WebSocket upgrade required');
            return $http->finalize(400);
        }
        $ws->accept(
            context    => { remote_addr => $env->{REMOTE_ADDR} // '127.0.0.1' },
            on_upgrade => sub {
                my ($conn) = @_;
                $conn->send_json( { event => 'connected', server => 'Misk', mode => 'psgi' } );
            },
        );
        return $http->finalize();
    }

    if ( $path_info eq '/sse' ) {
        my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
        my $sse  = $http->sse;
        if ( !$sse->is_sse_request ) {
            $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
            $http->print('Accept: text/event-stream required');
            return $http->finalize(400);
        }
        $sse->accept(
            context  => { channel => 'system', mode => 'psgi' },
            channels => ['system'],
            retry    => 3000,
        );
        return $http->finalize();
    }

    # 2. Rol çözümü ve worker bağlamının alınması
    my $role = Misk::Apps->resolve_role($env);
    my $ctx  = $WORKER_CTX{$role} //= Misk::Apps->new(
        role      => $role,
        http_mode => 'psgi',
        env       => $env,
        msk       => $msk,
        no_exit   => 1,
    );

    # 3. Role göre dispatch
    if ( $role eq 'image' || $role eq 'static' ) {
        my $res = $ctx->dispatch( 'static', http_mode => 'psgi', env => $env );
        $ctx->end_request();
        return $res;
    }

    my $stdout_buf = '';
    open my $capture_fh, '>', \$stdout_buf;
    my $prev_fh = select($capture_fh);

    eval {
        $ctx->dispatch( $role, http_mode => 'psgi', env => $env );
    };
    my $err = $@;

    select($prev_fh);
    close $capture_fh;

    if ($err) {
        if ( ref($err) && eval { $err->isa('Misk::HTTP::Exit') } ) {
            if ( $err->is_fatal ) {
                $ctx->http->header( -status => 500, -type => 'text/html', -charset => 'utf-8' );
                $ctx->http->say("<h1>500 Internal Server Error</h1>");
            }
            elsif ( length($stdout_buf) ) {
                $ctx->http->say($stdout_buf);
            }
        }
        elsif ( $err eq "MISK_EXIT\n" || $err =~ /^MISK_EXIT/ ) {
            $ctx->http->say($stdout_buf) if length($stdout_buf);
        }
        else {
            $ctx->http->header( -status => 500, -type => 'text/html', -charset => 'utf-8' );
            $ctx->http->say("<h1>500 Internal Server Error</h1>");
        }
    }
    elsif ( length($stdout_buf) ) {
        $ctx->http->say($stdout_buf);
    }

    # 4. Yanıtı sonlandır ve istek kapsamlı kaynakları sıfırla
    my $response = $ctx->http->finalize();
    $ctx->end_request();
    return $response;
};

return $app;
```

### 4.2 `app.cgi` (CGI Alternatifi)

CGI modunda da önce `lib/init.pl` yüklenir; ardından kısa ömürlü `/sse` istekleri veya normal `Misk::Apps->new` + `$ctx->dispatch()` akışı çalıştırılır:

```perl
#!/usr/bin/env perl

$| = 1;

use File::Basename ();
use Cwd qw(abs_path);

BEGIN {
    my $dir = File::Basename::dirname( abs_path(__FILE__) );
    $dir =~ tr{\\}{/};
    require "$dir/lib/init.pl";
}

use Misk::Pragma;
use Misk::Core;
use Misk::Apps;

# Kısa ömürlü CGI Server-Sent Events (/sse) uç noktası
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    require Misk::HTTP;
    my $http = Misk::HTTP->new( http_mode => 'cgi' );
    my $sse  = $http->sse;
    if ( !$sse->is_sse_request ) {
        print "Status: 400 Bad Request\r\nContent-Type: text/plain; charset=utf-8\r\n\r\nAccept: text/event-stream required\n";
        exit 0;
    }
    $sse->accept(
        context => { mode => 'cgi' },
        retry   => 3000,
        on_open => sub {
            my ($conn) = @_;
            $conn->send_json( { event => 'connected', mode => 'cgi' }, event => 'connected' );
            $conn->close();
        },
    );
    exit 0;
}

# /sse yoksa doğrudan cgi
my $ctx = Misk::Apps->new( http_mode => 'cgi', env => \%ENV );
$ctx->dispatch();
```

---

## 5. Domain Bildirimi (`lib/Catalog/Manifest.pm`)

`Misk::Core::Domain`, aktif domainlerin `Manifest.pm` dosyasını yükler (bir klasörün domain sayılabilmesi için `Manifest.pm` içermesi gerekir). Okunan manifestlere uygulama içinden `$ctx->manifest('<domain>')` ile erişilir; `controller` bölümünde ise $role ve $mod adı controller adı olarak (`"AdminCatalog"`, `"SiteCatalog"`) verilir:

```perl
package Catalog::Manifest;

use Misk::Core::Instance;

$ctx->{manifest}->{catalog} = {
    name        => "Product Catalog",
    main_module => "catalog",
    depends_on  => {},
    controller  => {
        admin => {
            catalog => "Catalog",   # Tam adresi: Catalog::Controller::AdminCatalog
        },
        site  => {
            catalog => "Catalog",   # Tam adresi: Catalog::Controller::SiteCatalog
        },
        api   => {
            catalog => "Catalog",     # Catalog::Controller::APICatalog
        },
    },
    url => {
        site => {
            latest     => [ "catalog/toplist",  "latest"   ],
            campaign   => [ "catalog/campaign", "campaign" ],
            categories => "catalog/categories",
            authors    => "catalog/authors",
            publishers => "catalog/brands",
        },
    },
    schema      => { catalog => 1, shop => 1 },
    config      => { barcode => 1, shop => 1 },
    main_config => 'shop',
    select      => { 
        category => {
            table      => 'catalog_category',
            name_col   => 2,
            parent_col => 1,
            roles      => [qw(site admin api)],
            modes      => [qw(find list)],
        },
        product => {
            table    => 'catalog_product',
            name_col => 4,
            roles    => [qw(admin api)],
            modes    => [qw(find)],
        },
    },
    widget_controller => 'Catalog::View::Widget',
    widgets           => [
        {
            id               => 'catalog/widget/side_tree_menu',
            name             => 'Category Tree',
            description      => 'Lists product categories in a tree structure',
            compatible_slots => ['content_left'],
        },
    ],
    events => [
        {
            on       => 'web.config.loaded',
            module   => 'Catalog::Model::Currency',
            method   => 'init_currency',
            priority => 50,
        },
    ],
};

1;
```

> **Not (`api_public`):** JWT doğrulaması istemeyen açık API uç noktaları manifest içinde `api_public` anahtarıyla tanımlanır (örneğin `Software::Manifest` içinde `'license/activate' => 1`, `'license/verify' => 1`).

### Manifest Girdileri Açıklaması

| Girdi | Tür | Açıklama |
| :--- | :--- | :--- |
| `name` | String | Domainin panel ve arayüzlerde görünen başlığı (ör. `"Product Catalog"`). |
| `main_module` | String | Domainin çekirdek modül/URL kimliği (ör. `"catalog"`). |
| `depends_on` | HashRef | Bu domainin ihtiyaç duyduğu diğer domainler (`{ sales => 1, catalog => 1 }`). |
| `controller` | HashRef | Rol bazlı (`site`, `admin`, `api`) kısa controller sınıfı eşlemeleri. Örneğin `site => { catalog => "Catalog" }` ifadesi `Catalog::Controller::SiteCatalog`, `api => { catalog => "Catalog" }` ise `Catalog::Controller::APICatalog` sınıfına çözülür. |
| `url` | HashRef | `$rtr->link(...)` ve şablonlar için adlandırılmış URL kısayolları. Dizi verildiğinde (`[ "catalog/toplist", "latest" ]`) ek alt parametre (`op2`) ile birlikte bağlanır. |
| `routes` | HashRef | İsteğe bağlı pozisyonel parametre haritası (`params => [...]`). `Router`, gelen URL segmentlerini sırayla `$web->{param}` anahtarlarına eşler. |
| `schema` | HashRef | Domainin kullandığı AmberDB şema grupları (`{ catalog => 1, shop => 1 }`). |
| `config` / `main_config` | HashRef / String | `config/*.conf` altında yüklenecek ayar dosyaları ve varsayılan ana ayar dosyası (`'shop'`). |
| `select` | HashRef | Merkezi seçim/arama bileşeni (`core/api/select`, `selectbutton`) için tablo adı (`table`), görünen ad sütunu (`name_col`), üst kayıt sütunu (`parent_col`), izinli roller (`roles`) ve modlar (`find`, `list`). |
| `image` | HashRef | Görsel dizinleri, boyut varyantları (`layout => 'sized'`, `sizes`, `gallery`) ve varsayılan görsel tanımları. |
| `widget_controller` / `widgets` | String / ArrayRef | Sayfa slotlarına (`content_left`, `content_hero` vb.) yerleştirilebilen widget'ların denetleyici sınıfı ve uyumlu slot listesi. |
| `events` | ArrayRef | Deklaratif event abonelikleri (`on`, `module`, `method`, `priority`). Boot sırasında event sistemine kaydedilir. |
| `api_public` | HashRef | JWT doğrulaması gerektirmeyen herkese açık API aksiyonları (`'license/activate' => 1`). |

---

## 6. Model, Controller, API ve View Katmanları

### 6.1 Model (`lib/Catalog/Model/Product.pm`)

İş kuralları ve `AmberDB` sorguları Model katmanında toplanır. `new($ctx)` çağrısında `$ctx` üzerinden `adb`, `run` ve yardımcı servisler alınır:

```perl
package Catalog::Model::Product;

use Misk::Pragma;

our $VERSION = '1.0.0';

# my $product = Catalog::Model::Product->new($ctx);
sub new {
    my ( $class, $ctx ) = @_;
    my $self = { 
        ctx => $ctx,
        _discount => {} 
    };
    bless $self, $class;
    return $self;
}

# my @product = $product->get_product(5);
sub get_product {
    my ( $self, $id ) = @_;
    my $adb = $self->{ctx}->adb;
    return $adb->read_id( 'catalog_product', $id );
}

# my ($total, @products) = $product->list_products(48);
sub list_products {
    my ( $self, $offset, $limit ) = @_;
    my $adb = $self->{ctx}->adb;
    $offset ||= 0;
    $limit  ||= 24;
    return $adb->read_all( 'catalog_product', $offset, $limit );
}

1;
```

### 6.2 Site Controller (`lib/Catalog/Controller/SiteCatalog.pm`)

Site controller'larında `use Misk::Apps::Site;` ve `Misk::Apps::Site->new()` ile `$ctx`, `$adb`, `$tpl`, `$run`, `$rtr`, `$http`, `$web`, `$gui` hazırlanır. Çıktı doğrudan `print` yerine `$http->print(...)` ile, şablonlar ise `template/site/<theme>/catalog/action/*.htm` altından yüklenir. Controller doğrudan dispatch (call_action) edildiği için parametre girişi yoktur. Parametreler $web->{param}'dan yani POST/GET form yoluyla alınır.

```perl
package Catalog::Controller::SiteCatalog;

use Misk::Pragma;
use Misk::Apps::Site;

my $ctx  = Misk::Apps::Site->new();
my $adb  = $ctx->adb;
my $tpl  = $ctx->tpl;
my $run  = $ctx->run;
my $rtr  = $ctx->rtr;
my $http = $ctx->http;
my $web  = $ctx->web;

sub main_index {
    # kendi modüllerinizi yüklemek için `$run->use_module` kullanın ve içine `$ctx` enjekte edin.
    # Misk modüllerini kullanmak için ise `$ctx` nesnesini kullanın.
    my $view_catalog = $run->use_module( 'Catalog::View::Site',     $ctx );
    my $Product      = $run->use_module( 'Catalog::Model::Product', $ctx );
    my $seo          = $ctx->web->seo;

    # şablonda slot kullandıysanız controller içinde widget ataması yapabilirsiniz.
    $tpl->set_slot( 'content_hero', 'core/content_hero' );
    
    # seo metatag üretimi.
    $seo->set_robots('index,follow');
    $seo->set_metatag();

    my $list_limit = 20;
    my ( undef, @records ) = $Product->list_products( 0, $list_limit );
    @records = $view_catalog->format_katalog( 'all', [ '', '', '' ], $list_limit, @records );

    # şablon atamaları
    $tpl->{view}->{title} = 'Ürün Kataloğu';    # şablonda `$view->{title}` olarak kullanın.
    $tpl->{loop}->{product_list}  = \@records;  # şablondaki `product_list` döngüsüne ekleyin.

    # sayfa yazdırma. CGI de hemen yazdırır, PSGI de bufferde toplar ve sonra finalize eder.
    $web->header();
    $web->page_head();
    $web->print( $tpl->load_template('catalog/action/main_index') );
    $web->page_foot();
}

1;
```

### 6.3 Admin Controller (`lib/Catalog/Controller/AdminCatalog.pm`)

Yönetici paneli controller'ı `Misk::Apps::Admin->new()` ile başlatılır ve genellikle `$gui` (`form_search`, `table_view`, `form_input`) bileşenlerini kullanır. Admin için de isterseniz dinamik şablonlar oluşturabilirsiniz. Ancak GUI genellikle yeterlidir ve kullanımı çok pratiktir.

```perl
package Catalog::Controller::AdminCatalog;

use Misk::Pragma;
use Misk::Apps::Admin;

my $ctx  = Misk::Apps::Admin->new();
my $adb  = $ctx->adb;
my $tpl  = $ctx->tpl;
my $run  = $ctx->run;
my $rtr  = $ctx->rtr;
my $http = $ctx->http;
my $web  = $ctx->web;
my $gui  = $web->gui;


sub main_index {
    # Şablondaki değişkenler için atama yapın
    $tpl->{view}->{title} = 'Ürün Katalogu';
    $tpl->{view}->{searchbox} =
    $gui->form_search( 'prod_search', 'catalog', 'main_index', 'Ürün ara...' );
    # Şablon içinde $view->{title} ve $view->{searchbox}

    my $Search = $run->use_module( 'Catalog::Model::Search', $ctx );
    # param ile doğrulama
    my $start  = $web->param('start', { type => 'int', min => 0, default => 0 } );
    my $find   = $web->param('find');
    my $limit  = 24;

    my ( $count, @allprod );
    if ($find) {
        my $lucky;
        ( $count, $lucky, @allprod ) = $Search->search_product($find);
        @allprod = ( $lucky, @allprod ) if $lucky;
    }
    else {
        ( $count, @allprod ) = $adb->read_all( 'catalog_product', $start, $limit );
    }

    $web->header();
    $web->page_head();
    $web->print( $gui->table_view(...) );
    $web->page_foot()
}

1;
```

### 6.4 JSON REST API (`lib/Catalog/API/Admin.pm`)

API modülleri hem HTTP üzerinden (`/api/catalog/...`) hem de diğer modüllerden `$run->use_module("Catalog::Controller::APICatalog", $ctx)` ile doğrudan çağrılabilir:

```perl
package Catalog::Controller::APICatalog;

use Misk::Pragma;

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

sub _respond {
    my ( $self, $code, $error, $payload ) = @_;
    my $ctx  = $self->{ctx};
    my $http = $ctx->http;
    my $json = $ctx->util->json;

    my $body = $error ? { error => $error } : ( $payload // {} );

    $http->header( -type => 'application/json', -charset => 'utf-8', -status => $code );
    $http->print( $json->encode_json($body) );

    return $body;
}

sub category_search {
    my ( $self, $opts ) = @_;
    my $ctx = $self->{ctx};
    my $web = $ctx->web;
    my $adb = $ctx->adb;

    my $find   = $opts->{find}   || $web->param('find');
    my $offset = $opts->{offset} || $web->param('offset') || 0;
    my $limit  = $opts->{limit}  || $web->param('limit')  || 20;

    if ( length($find) < 2 ) {
        return $self->_respond( 400, 'Arama terimi en az 2 karakter olmali (find)' );
    }

    my ( $total, @recs ) = $adb->search_table( 'catalog_category', $find, $offset, $limit );
    my @data = map { { id => $_->[0], name => $_->[2], parent_id => $_->[1] } } @recs;

    return $self->_respond( 200, undef, { data => \@data, count => scalar @data } );
}

1;
```

### 6.5 View Yardımcısı (`lib/Catalog/View/Site.pm`)

Şablonlara gidecek veriyi biçimlendiren ve diğer modellerden gelen veriyi birleştiren sunum katmanıdır:

```perl
package Catalog::View::Site;

use Misk::Pragma;

sub new {
    my $class = shift;
    my $ctx = shift || eval { require Misk::Apps; Misk::Apps->instance() };
    my $self = { ctx => $ctx };
    return bless $self, $class;
}

sub format_katalog {
    my ( $self, $type, $fields, $count, @records ) = @_;
    scalar @records or return;
    my $ctx = $self->{ctx};
    my $tpl = $ctx->{tpl};
    my $run = $ctx->{run};
    my $product = $run->use_module('Catalog::Model::Product', $ctx);

    $tpl->{view}->{catalog_title} = $fields->[2];
    $tpl->{view}->{count}         = $count;

    @records = $product->prod_expand(@records);
    return @records;
}

1;
```

### 6.6 Domain İçi ve Domain Dışı Erişim (`inside` / `outside`)

Modüler monolit sınırını korumak için katmanlar arası erişimde doğrudan sınıf yolu yerine `Misk::Core::Domain` kapıları tercih edilir (ayrıntılar için bkz. [Modüler Monolit Rehberi](TR.Misk-Moduler-Monolit_Rehberi.md)):

```perl
# Domain içi (ör. Catalog::Controller::SiteCatalog içinde):
my $product_model = $ctx->domain->inside('model/product');  # Catalog::Model::Product
my $product_data  = $product_model->get_product($product_id);
my $site_view     = $ctx->domain->inside('view/site');       # Catalog::View::Site

# Domain dışı (ör. Sales::Action::Cart içinden Catalog sözleşmesine):
my $catalog_api   = $ctx->domain->outside('catalog/product');   # Catalog::Action::Product
my $catalog_mf    = $ctx->manifest('catalog');                         # Catalog manifesti (bu isteğe özel kopya)
```

---

## 7. İstek Nasıl Akar? (Özet Yaşam Döngüsü)

Bir kullanıcı `/catalog/product/tolstoy-war-and-peace` adresine istek attığında PSGI altında şu sıra çalışır:

1. **Başlangıç (`BEGIN` ve sunucu açılışı):** `lib/init.pl` `lib_dir`i yükler; `Misk::Core->boot` `config/core.conf` ve domain `Manifest.pm` dosyalarını okur; `$msk->adb->load_schemas()` `.amberdb/schema/*.table` tanımlarını belleğe alır. Bu kalıcı katmandadır ve sadece ilk kez çalıştırıldığında yüklenir.
2. **Statik / Gerçek Zamanlı Ayrımı (`app.psgi`):** `Misk::HTTP::PSGI::Static` statik dosyaları doğrudan döner; `/ws` ve `/sse` istekleri ayrı işlenir.
3. **Rol ve Bağlam (`Misk::Apps->resolve_role` & `%WORKER_CTX`):** İstek rolü (`site`, `admin`, `api`) çözülür ve worker bağlamı (`$ctx`) alınır.
4. **Dispatch (`$ctx->dispatch($role, ...)`):** `init_web()` parametreleri ve rotayı çözer, `load_session()` oturum ve CSRF kontrollerini uygular.
5. **Controller / API Çalıştırma:** İlgili domain controller'ı (ör. `Catalog::Controller::SiteCatalog`) çalışır, Model (`Catalog::Model::Product`) veriyi çeker, View (`Catalog::View::Site`) biçimlendirir ve `$http->print($tpl->load_template(...))` ile yanıt hazırlanır.
6. **Sonlandırma (`$ctx->http->finalize()` & `$ctx->end_request()`):** PSGI yanıtı döndürülür ve istek kapsamlı kaynaklar bir sonraki istek için sıfırlanır.

### Router ve `init_vars` ile Çözülen Hazır Değişkenler

`Misk::Web->init_vars()` gelen HTTP parametrelerini beyaz liste (`chr`, `num`, `str`) ile temizleyip `$web->{param}` içine yazar; ardından `Misk::Core::Router` (`resolve_route()`) URL yolunu çözerek şu temel yönlendirme değişkenlerini hazırlar (`Misk::Apps::Site` ve `Misk::Apps::Admin` controller'larında doğrudan `$dom`, `$mod`, `$op`, `$op2`, `$id`, `$start`, `$limit` olarak da erişilebilir):

| Değişken | Kaynak / Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `role` | URL öneki (`admin`, `api`) veya `site` | İsteğin çalışma rolü (`site`, `admin`, `api`, `static`). |
| `dom` | URL 1. segmenti veya `main_module` | Hedef domain adı (ör. `catalog`, `sales`). Alt modül yoksa `mod` ile aynıdır. |
| `mod` | URL `[dom]/mod` segmenti | Domain içindeki hedef controller/modül anahtarı (ör. `catalog`, `wizard`). |
| `op` | URL aksiyon segmenti veya `main_index` | Controller içinde çalıştırılacak alt yordam (ör. `product`, `list`, `main_index`). |
| `op2` | URL kuyruk segmenti / parametre | Aksiyon içi ikincil alt işlem veya liste alt tipi (ör. `edit`, `latest`). |
| `id` | Sayısal ID veya slug lookup sonucu | Hedef kayıt kimliği. Slug'lı URL'lerde `_lookup_slug` sonrası gerçek kayıt ID'si olur. |
| `start` / `limit` / `page` | Sayısal (`0` / `page_items` / `1`) | Sayfalama başlangıç ofseti (`start`), sayfa başına kayıt adedi (`limit`) ve sayfa numarası (`page`). |
| `find` / `by` / `sort` | Sorgu parametreleri | Arama terimi, filtreleme alanı (`auth`, `cat` vb.) ve sıralama ölçütü. |
| `back` | Ara işlemler için dönülecek adres | Örneğin bir işlem login gerektiriyorsa loginden sonra dönülecek adres |

> **Not:** Güvenlik gereği `init_vars()` beyaz listedeki değişkenlerin tam doğrulamasını yaparak tüm param inputlarını `$web->{param}`'a aktarır. Genel olarak form parametrelerini `$web->{param}` hashı üzerinden kullanmak güvenlidir ancak daha fazla güvenlik ve doğrulama istiyorsanız `$web->param('alan', {...})`'yı kullanabilirsiniz.

### Router Slug Çözümleme Akışı

`Misk::Core::Router->resolve_route()` gelen `PATH_INFO` yolunu (ör. `/catalog/product/tolstoy-war-and-peace.html` veya `/catalog/product/tolstoy-war-and-peace/2`) şu adımlarla çözer:

1. **Rol ve `[dom]/mod/op` Ayrıştırması:** İlk segment `admin` veya `api` ise rol ona göre belirlenir; aksi halde `site` kabul edilir. Ardından domain (`catalog`), modül (`catalog`) ve aksiyon (`product`) ayrıştırılır; olmayan bir domain, modül veya aksion istenirse `404` döner.
2. **Rota Tanımının Alınması (`get_route_def`):** Domainin `Web/Router.pm` (`routes()`) haritasından `[ $table, $has_slug ]` ikilisi okunur (ör. `product => [ 'catalog_product', 1 ]`).
3. **Sayfalama ve `.html` Temizliği:** `has_slug == 1` olan rotalarda birden fazla kalan segment varsa ve son segment sayısal ise sayfa numarası (`$page`) olarak ayrılır. Kalan slug parçasının sonundaki `.html` uzantısı temizlenir (`$raw_id`).
4. **Slug → ID Eşlemesi (`_lookup_slug`):** `$raw_id` sayısal değilse ve rota tanımında `$table` mevcutsa `$adb->get_slug( $table, 1, $raw_id )` çağrısıyla tablonun `.slg` indeksinden gerçek kayıt `id`'si bulunur ve `$web->{param}->{id}` olarak atanır. `has_slug == 0` olan liste rotalarında (ör. `brands`, `categories`) ise kalan segment sayfa numarası (`$page`) veya alt işlem (`$op2`) olarak yorumlanır.
