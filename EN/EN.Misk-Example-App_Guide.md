# Misk Framework - Domain-Based Modular Monolith Example Application Guide

**Purpose:** Demonstrate how to set up a domain-based modular monolith application from scratch with the Misk Framework (using the `eticaretim` reference structure), how the layers connect, and how the `Site`, `Admin`, and `API` roles work together through a `Catalog` example.  
**See Also:** [Modular Monolith Guide](EN.Misk-Modular-Monolith_Guide.md) | [Architecture Map](EN.Misk-Framework_Architecture-and-Usage-Map.md) | [Apps Guide](EN.Misk-Apps_User-Guide.md) | [Router Guide](EN.Misk-Core-Routing_System.md) | [Session Guide](EN.Misk-Session_User-Guide.md)

---

## 1. What Is a Domain-Based Modular Monolith?

In applications built with Misk, business areas (**domains**) are grouped by business scope (`Catalog/`, `Member/`, `Sales/`, `Website/`) rather than technical layers (`all_controllers/`, `all_models/`):

* **Single Process, Isolated Domains:** All domains run inside a single PSGI/CGI application (monolith), while each domain carries its own `Manifest.pm`, `Controller/`, `API/`, `Model/`, `Action/`, `Config/`, and `View/` files.
* **Automatic Discovery (`lib/init.pl` and `Manifest.pm`):** `lib/init.pl` sets `$lib_dir` at startup. During `Misk::Core->boot`, only active domains containing a `Manifest.pm` are discovered; controller mappings, URL maps, schema/configuration dependencies, widgets, and event subscriptions are registered with the core.
* **Role Separation (`site`, `admin`, `api`):** Under the same domain, the visitor storefront (`SiteCatalog.pm`), the administration panel (`AdminCatalog.pm`), and the JSON REST API (`API/Admin.pm`) run together yet remain isolated from one another.

---

## 2. Example Project Directory Layout (`myapp/`)

```text
myapp/
├── .amberdb/                           # Database data, schemas, and working directory
│   ├── schema/                         # Table schema definitions (loaded at boot/preload)
│   │   └── catalog_product.table       # Product table schema
│   ├── table/                          # Persistent table data
│   ├── session/                        # Session files
│   ├── logs/                           # Daily error and activity logs (error_YYYY-MM-DD.log)
│   ├── journal/                        # Transaction journal
│   └── lock/                           # File locks
├── config/                             # Application and domain configurations
│   ├── core.conf                       # Core application settings
│   ├── theme.conf                      # Active themes per role
│   └── shop.conf                       # Store / catalog settings
├── app.psgi                            # PSGI entry point (production and persistent server)
├── app.cgi                             # CGI entry point
├── lib/                                # Application libraries and domain modules
│   ├── init.pl                         # Library paths (@INC), UTF-8 I/O
│   └── Catalog/                        # Example domain: Catalog
│       ├── Manifest.pm                 # Domain declaration read at core startup
│       ├── Controller/                 # Web Controller modules
│       │   ├── SiteCatalog.pm          # Site role (storefront) controller
│       │   └── AdminCatalog.pm         # Admin role (control panel) controller
│       ├── API/                        # JSON REST API endpoints
│       │   └── Admin.pm                # Admin/catalog API module
│       ├── Model/                      # Data and business rules (AmberDB access)
│       │   └── Product.pm              # Product model
│       └── View/                       # Presentation and widget helpers
│           ├── Site.pm                 # Site view helper
│           └── Widget.pm               # Widget controller
└── template/                           # Root template directory
    ├── site/                           # Site role templates
    │   └── bookish/                    # Active theme (theme_site = bookish)
    │       ├── header.htm              # Shared header template
    │       ├── footer.htm              # Shared footer template
    │       └── catalog/                # Catalog domain templates
    │           ├── action/             # Controller action templates
    │           │   ├── main_index.htm
    │           │   ├── widget_toplist.htm
    │           │   └── print_catalog.htm
    │           └── widget/             # Widget templates
    ├── admin/                          # Admin role templates
    │   └── default/                    # Active admin theme (theme_admin = default)
    │       ├── header.htm
    │       ├── footer.htm
    │       └── catalog/
    └── api/                            # API templates (if any)
        └── default/
```

---

## 3. Database, Library Initialization, and Configuration

### 3.1 `config/core.conf` and `config/theme.conf`

Defines the application's core identity, URL behavior, and role themes (tab-delimited):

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

All entry points (`app.psgi`, `app.cgi`, `cli.pl`) load `lib/init.pl` first. It prepends the local `lib/` path to `@INC`, configures `STDOUT`/`STDERR` for UTF-8, and sets up the active domain path:

```perl
use strict;
use warnings;
use Time::HiRes ();
use File::Basename ();
use Cwd ();

BEGIN {
    our $lib_dir = Cwd::abs_path( File::Basename::dirname(__FILE__) );
    $lib_dir =~ tr{\\}{/};

    # Local CPAN repositories in the development environment (if any)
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

Loaded onto the persistent engine via `$adb->load_schemas()`. Schemas are written using Perl hashref syntax; column indices correspond to their position in the `blocks` array:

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

## 4. Entry Points (`app.psgi` and `app.cgi`)

The application runs the exact same domain code on both a persistent PSGI server (`Misk::Server` / Plack) and classic CGI.

### 4.1 `app.psgi` (PSGI / Recommended for Production)

In PSGI mode, `lib/init.pl` and `Misk::Core->boot` run once in a `BEGIN` block, `*CORE::GLOBAL::exit` protection is installed, and schemas and core modules are preloaded. On each request, static files and `/ws` / `/sse` endpoints are handled on a fast path; other requests are dispatched via `%WORKER_CTX{$role}` using a reusable `$ctx` object, and `$ctx->end_request()` is called at the end of the request:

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

# One-time preloads at server startup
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

# Reusable per-role worker contexts
my %WORKER_CTX;

my $app = sub {
    my $env = shift;

    # 1. Static file fast path
    if ( my $static_res = $static->handle($env) ) {
        return $static_res;
    }

    my $path_info = $env->{PATH_INFO} // '';
    if ( $path_info =~ m{^/(?:assets|css|js|template|images|cdn)/}i
        || $path_info =~ m{\.(?:css|js|png|jpg|jpeg|gif|ico|woff2?|ttf|svg|map)$}i )
    {
        return [ 404, [ 'Content-Type' => 'text/plain' ], ['404 Not Found'] ];
    }

    # 1b. Real-time WebSocket (/ws) and SSE (/sse) endpoints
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

    # 2. Role resolution and acquiring the worker context
    my $role = Misk::Apps->resolve_role($env);
    my $ctx  = $WORKER_CTX{$role} //= Misk::Apps->new(
        role      => $role,
        http_mode => 'psgi',
        env       => $env,
        msk       => $msk,
        no_exit   => 1,
    );

    # 3. Dispatch by role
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

    # 4. Finalize response and reset per-request resources
    my $response = $ctx->http->finalize();
    $ctx->end_request();
    return $response;
};

return $app;
```

### 4.2 `app.cgi` (CGI Alternative)

In CGI mode, `lib/init.pl` is also loaded first, followed by either short-lived `/sse` requests or the standard `Misk::Apps->new` + `$ctx->dispatch()` flow:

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

# Short-lived CGI Server-Sent Events (/sse) endpoint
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

# If not /sse, run standard CGI
my $ctx = Misk::Apps->new( http_mode => 'cgi', env => \%ENV );
$ctx->dispatch();
```

---

## 5. Domain Declaration (`lib/Catalog/Manifest.pm`)

`Misk::Core::Domain` loads the `Manifest.pm` file of active domains (a directory must contain `Manifest.pm` to be recognized as a domain). Loaded manifests are accessed inside the application via `$ctx->manifest('<domain>')`; in the `controller` section, `$role` and `$mod` map to the controller name (such as `"AdminCatalog"` or `"SiteCatalog"`):

```perl
package Catalog::Manifest;

use Misk::Core::Instance;

$ctx->{manifest}->{catalog} = {
    name        => "Product Catalog",
    main_module => "catalog",
    depends_on  => {},
    controller  => {
        admin => {
            catalog => "Catalog",   # Full class: Catalog::Controller::AdminCatalog
        },
        site  => {
            catalog => "Catalog",   # Full class: Catalog::Controller::SiteCatalog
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

> **Note (`api_public`):** Public API endpoints that do not require JWT authentication are declared in the manifest under the `api_public` key (for example, `'license/activate' => 1` and `'license/verify' => 1` in `Software::Manifest`).

### Manifest Entries Explained

| Entry | Type | Description |
| :--- | :--- | :--- |
| `name` | String | Display title of the domain in panels and UIs (e.g., `"Product Catalog"`). |
| `main_module` | String | Core module/URL identifier of the domain (e.g., `"catalog"`). |
| `depends_on` | HashRef | Other domains required by this domain (`{ sales => 1, catalog => 1 }`). |
| `controller` | HashRef | Per-role (`site`, `admin`, `api`) short controller class mappings. For example, `site => { catalog => "Catalog" }` resolves to `Catalog::Controller::SiteCatalog`, and `api => { catalog => "Catalog" }` resolves to `Catalog::Controller::APICatalog`. |
| `url` | HashRef | Named URL shortcuts for `$rtr->link(...)` and templates. When an arrayref is given (`[ "catalog/toplist", "latest" ]`), it binds with an extra sub-parameter (`op2`). |
| `routes` | HashRef | Optional positional parameter map (`params => [...]`). `Router` maps incoming URL segments sequentially to `$web->{param}` keys. |
| `schema` | HashRef | AmberDB schema groups used by the domain (`{ catalog => 1, shop => 1 }`). |
| `config` / `main_config` | HashRef / String | Configuration files loaded under `config/*.conf` and the default main config file (`'shop'`). |
| `select` | HashRef | Table name (`table`), display name column (`name_col`), parent record column (`parent_col`), allowed roles (`roles`), and modes (`find`, `list`) for the central select/search component (`core/api/select`, `selectbutton`). |
| `image` | HashRef | Image directories, size variants (`layout => 'sized'`, `sizes`, `gallery`), and default image definitions. |
| `widget_controller` / `widgets` | String / ArrayRef | Controller class and compatible slot list for widgets that can be placed into page slots (`content_left`, `content_hero`, etc.). |
| `events` | ArrayRef | Declarative event subscriptions (`on`, `module`, `method`, `priority`). Registered with the event system during boot. |
| `api_public` | HashRef | Public API actions that do not require JWT verification (`'license/activate' => 1`). |

---

## 6. Model, Controller, API, and View Layers

### 6.1 Model (`lib/Catalog/Model/Product.pm`)

Business rules and `AmberDB` queries live in the Model layer. In `new($ctx)`, `adb`, `run`, and helper services are obtained via `$ctx`:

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

In site controllers, `use Misk::Apps::Site;` and `Misk::Apps::Site->new()` prepare `$ctx`, `$adb`, `$tpl`, `$run`, `$rtr`, `$http`, `$web`, and `$gui`. Output is written via `$http->print(...)` instead of raw `print`, and templates are loaded from `template/site/<theme>/catalog/action/*.htm`. Because controllers are dispatched directly (`call_action`), action subs take no positional parameters; parameters are read from `$web->{param}` (populated from POST/GET form inputs).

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
    # Use `$run->use_module` to load your own modules and inject `$ctx`.
    # Use the `$ctx` object to access Misk modules.
    my $view_catalog = $run->use_module( 'Catalog::View::Site',     $ctx );
    my $Product      = $run->use_module( 'Catalog::Model::Product', $ctx );
    my $seo          = $ctx->web->seo;

    # If the template uses slots, you can assign widgets inside the controller.
    $tpl->set_slot( 'content_hero', 'core/content_hero' );
    
    # Generate SEO metatags.
    $seo->set_robots('index,follow');
    $seo->set_metatag();

    my $list_limit = 20;
    my ( undef, @records ) = $Product->list_products( 0, $list_limit );
    @records = $view_catalog->format_katalog( 'all', [ '', '', '' ], $list_limit, @records );

    # Template assignments
    $tpl->{view}->{title} = 'Product Catalog';    # Use as `$view->{title}` in the template.
    $tpl->{loop}->{product_list}  = \@records;    # Bind to the `product_list` loop in the template.

    # Render page: prints immediately in CGI, buffers and finalizes later in PSGI.
    $web->header();
    $web->page_head();
    $web->print( $tpl->load_template('catalog/action/main_index') );
    $web->page_foot();
}

1;
```

### 6.3 Admin Controller (`lib/Catalog/Controller/AdminCatalog.pm`)

Admin panel controllers are initialized with `Misk::Apps::Admin->new()` and typically use `$gui` components (`form_search`, `table_view`, `form_input`). You can also create dynamic templates for Admin if needed, though GUI components are usually sufficient and very convenient.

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
    # Assign variables for the template
    $tpl->{view}->{title} = 'Product Catalog';
    $tpl->{view}->{searchbox} =
    $gui->form_search( 'prod_search', 'catalog', 'main_index', 'Search products...' );
    # In the template: $view->{title} and $view->{searchbox}

    my $Search = $run->use_module( 'Catalog::Model::Search', $ctx );
    # Validate with param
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

API modules can be invoked both over HTTP (`/api/catalog/...`) and directly from other modules via `$run->use_module("Catalog::Controller::APICatalog", $ctx)`:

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
        return $self->_respond( 400, 'Search term must be at least 2 characters (find)' );
    }

    my ( $total, @recs ) = $adb->search_table( 'catalog_category', $find, $offset, $limit );
    my @data = map { { id => $_->[0], name => $_->[2], parent_id => $_->[1] } } @recs;

    return $self->_respond( 200, undef, { data => \@data, count => scalar @data } );
}

1;
```

### 6.5 View Helper (`lib/Catalog/View/Site.pm`)

The presentation layer that formats data for templates and combines data from other models:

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

### 6.6 Intra-Domain and Cross-Domain Access (`inside` / `outside`)

To preserve modular monolith boundaries, `Misk::Core::Domain` gates are preferred over direct class paths when accessing across layers (see [Modular Monolith Guide](EN.Misk-Modular-Monolith_Guide.md) for details):

```perl
# Intra-domain (e.g., inside Catalog::Controller::SiteCatalog):
my $product_model = $ctx->domain->inside('model/product');  # Catalog::Model::Product
my $product_data  = $product_model->get_product($product_id);
my $site_view     = $ctx->domain->inside('view/site');       # Catalog::View::Site

# Cross-domain (e.g., from Sales::Action::Cart to Catalog's contract):
my $catalog_api   = $ctx->domain->outside('catalog/product');   # Catalog::Action::Product
my $catalog_mf    = $ctx->manifest('catalog');                         # Catalog manifest (copy scoped to this request)
```

---

## 7. How Does a Request Flow? (Summary Lifecycle)

When a user requests `/catalog/product/tolstoy-war-and-peace`, the following sequence executes under PSGI:

1. **Startup (`BEGIN` and server boot):** `lib/init.pl` loads `$lib_dir`; `Misk::Core->boot` reads `config/core.conf` and domain `Manifest.pm` files; `$msk->adb->load_schemas()` loads `.amberdb/schema/*.table` definitions into memory. This is the persistent layer and is only loaded on initial startup.
2. **Static / Real-Time Separation (`app.psgi`):** `Misk::HTTP::PSGI::Static` serves static files directly; `/ws` and `/sse` requests are handled separately.
3. **Role and Context (`Misk::Apps->resolve_role` & `%WORKER_CTX`):** The request role (`site`, `admin`, `api`) is resolved and the worker context (`$ctx`) is retrieved.
4. **Dispatch (`$ctx->dispatch($role, ...)`):** `init_web()` resolves parameters and the route, and `load_session()` enforces session and CSRF checks.
5. **Controller / API Execution:** The target domain controller (e.g., `Catalog::Controller::SiteCatalog`) runs, the Model (`Catalog::Model::Product`) fetches data, the View (`Catalog::View::Site`) formats it, and the response is built via `$http->print($tpl->load_template(...))`.
6. **Finalization (`$ctx->http->finalize()` & `$ctx->end_request()`):** The PSGI response is returned and request-scoped resources are reset for the next request.

### Pre-Resolved Variables via Router and `init_vars`

`Misk::Web->init_vars()` sanitizes incoming HTTP parameters against a whitelist (`chr`, `num`, `str`) into `$web->{param}`; then `Misk::Core::Router` (`resolve_route()`) resolves the URL path and prepares these core routing variables (also directly accessible in `Misk::Apps::Site` and `Misk::Apps::Admin` controllers as `$dom`, `$mod`, `$op`, `$op2`, `$id`, `$start`, `$limit`):

| Variable | Source / Default | Description |
| :--- | :--- | :--- |
| `role` | URL prefix (`admin`, `api`) or `site` | Execution role of the request (`site`, `admin`, `api`, `static`). |
| `dom` | 1st URL segment or `main_module` | Target domain name (e.g., `catalog`, `sales`). Same as `mod` if there is no submodule. |
| `mod` | URL `[dom]/mod` segment | Target controller/module key within the domain (e.g., `catalog`, `wizard`). |
| `op` | URL action segment or `main_index` | Subroutine to execute inside the controller (e.g., `product`, `list`, `main_index`). |
| `op2` | Trailing URL segment / parameter | Secondary sub-operation or list subtype within the action (e.g., `edit`, `latest`). |
| `id` | Numeric ID or slug lookup result | Target record identifier. On slugged URLs, becomes the actual record ID after `_lookup_slug`. |
| `start` / `limit` / `page` | Numeric (`0` / `page_items` / `1`) | Pagination starting offset (`start`), records per page (`limit`), and page number (`page`). |
| `find` / `by` / `sort` | Query parameters | Search term, filter field (`auth`, `cat`, etc.), and sort criterion. |
| `back` | Return URL for intermediate flows | For example, the URL to return to after login when an action requires authentication. |

> **Note:** For security, `init_vars()` performs full validation of whitelisted variables and copies all param inputs into `$web->{param}`. Using form parameters via the `$web->{param}` hash is generally safe, though you can use `$web->param('field', {...})` if you want stricter validation.

### Router Slug Resolution Flow

`Misk::Core::Router->resolve_route()` resolves an incoming `PATH_INFO` (e.g., `/catalog/product/tolstoy-war-and-peace.html` or `/catalog/product/tolstoy-war-and-peace/2`) in the following steps:

1. **Role and `[dom]/mod/op` Parsing:** If the first segment is `admin` or `api`, the role is set accordingly; otherwise `site` is assumed. Next, domain (`catalog`), module (`catalog`), and action (`product`) are parsed; if a non-existent domain, module, or action is requested, `404` is returned.
2. **Reading the Route Definition (`get_route_def`):** The `[ $table, $has_slug ]` pair is read from the domain's `Web/Router.pm` (`routes()`) map (e.g., `product => [ 'catalog_product', 1 ]`).
3. **Pagination and `.html` Stripping:** On routes with `has_slug == 1`, if multiple trailing segments remain and the last segment is numeric, it is extracted as the page number (`$page`). Any trailing `.html` extension on the remaining slug part is stripped (`$raw_id`).
4. **Slug → ID Mapping (`_lookup_slug`):** If `$raw_id` is non-numeric and `$table` is present in the route definition, `$adb->get_slug( $table, 1, $raw_id )` looks up the real record `id` from the table's `.slg` index and assigns it to `$web->{param}->{id}`. On list routes with `has_slug == 0` (e.g., `brands`, `categories`), the remaining segment is interpreted as a page number (`$page`) or sub-operation (`$op2`).
