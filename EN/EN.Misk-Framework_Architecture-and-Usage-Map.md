# Misk Framework v4.2.0 - Architecture and Full Component Usage Map

**Version:** 4.2.0  
**Date:** 2026-12-11  
**Author:** Maruf Çetin <marufcetin@gmail.com>  
**License:** Artistic License 2.0  

---

## Table of Contents

1. [Overview, Layer Separation, and Directory Structure](#1-overview-layer-separation-and-directory-structure)
2. [Entry Points, Boot Flow, and Usage Contract](#2-entry-points-boot-flow-and-usage-contract)
3. [Core Systems (`Misk::Core`, `Misk::Apps`, and Subcomponents)](#3-core-systems-miskcore-miskapps-and-subcomponents)
4. [Application Runners (`Misk::Apps::*`), Authentication (`Misk::Auth`), and Session (`Misk::Session`)](#4-application-runners-miskapps-authentication-miskauth-and-session-miksession)
5. [HTTP, Web, Application Server, and Real-Time Layer](#5-http-web-application-server-and-real-time-layer)
6. [Templates and Graphical Interface (`Misk::Template` and `GUI`)](#6-templates-and-graphical-interface-misktemplate-and-gui)
7. [Services (`Misk::Service::*`)](#7-services-miskservice)
8. [Utilities (`Misk::Util::*`)](#8-utilities-miskutil)
9. [Data Layer (`Misk::DB`), AmberDB Integration, and RAM-Disk Architecture](#9-data-layer-miskdb-amberdb-integration-and-ram-disk-architecture)
10. [Quick Reference and Method Cheat Sheet](#10-quick-reference-and-method-cheat-sheet)

---

## 1. Overview, Layer Separation, and Directory Structure

**Misk** is a low-dependency Perl application framework with a two-layer context architecture that runs across traditional **CGI**, persistent **PSGI** (including the built-in zero-dependency `Misk::Server`), and **CLI** environments.

With the v4.x architecture, the system is split into three independent main layers:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       Application Domains                               │
│  (e.g., Catalog, Member, Sales, Accounting - Controller, API, Manifest) │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│                        Misk Framework (v4.2.0)                          │
│  • Entry & Core     : Misk, Misk::Core ($msk), Misk::Apps ($ctx)        │
│  • Runners          : Site, Admin, API, CLI, Static, Test               │
│  • HTTP & Real-Time : Misk::HTTP (CGI/PSGI), Wire, WebSocket, SSE       │
│  • App Server       : Misk::Server (Daemon, Prefork, Watcher, EventHub) │
│  • Auth & Session   : Misk::Auth (JWT/Lockout), Misk::Session (CSRF)    │
│  • Routing & UI     : Router, Template/Slot, Web::GUI, CLI::GUI, SEO    │
│  • Services & Utils : Crypt, File, Email, Image, Captcha, Token, Util   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│               Misk::DB & AmberDB (Independent Data Layer)               │
│  • Misk::DB::AmberDB (Auth / Server / Web role adapters)                │
│  • Flat-file NoSQL, B-Tree Indexing, and RAM-Disk tiers (R0–R4)         │
│  • Multilingual Localization (AmberDB::Locale) and Currency Dictionary   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Project Directory Structure

```
misk/
├── bin/
│   └── misk                        # CLI control and Misk::Server launcher
├── lib/
│   ├── Misk.pm                     # Main OOP wrapper (new / boot / dispatch)
│   └── Misk/
│       ├── Pragma.pm               # Shared pragma (strict, warnings, utf8 or -bytes)
│       ├── Core.pm                 # Persistent core engine ($msk) singleton
│       ├── Core/                   # Config, Cron, Daemon, Domain, Event, Instance, Job, Log, Queue, Router, Runtime, Worker
│       ├── Apps.pm                 # Per-request context ($ctx) and role dispatcher
│       ├── Apps/                   # Admin, API, CLI, Runtime, Site, Static, Test
│       ├── Auth.pm                 # Unified authentication, HS256 JWT, and brute-force lockout
│       ├── Session.pm              # Role-based session, CSRF protection, and operation lock (Web/CLI)
│       ├── DB.pm                   # Database driver facade
│       ├── DB/                     # AmberDB.pm and AmberDB/{Auth,Server}.pm adapters
│       ├── HTTP.pm                 # Unified CGI/PSGI gateway
│       ├── HTTP/                   # CGI, PSGI/*, Env, Exit, Cookie, Client,
│       │                           # WebSocket (+ Frame), SSE, Wire (+ HTMX/Unpoly/Standard), Util
│       ├── Server.pm               # Zero-dependency HTTP/1.1 PSGI application server
│       ├── Server/                 # Buffer, Loop, HTTP1, Connection, Daemon, Prefork, Watcher,
│       │                           # EventHub, Room, Driver/{PSGI,SSE,WebSocket}, Util/Proxy
│       ├── Template.pm             # Tag-based template compiler (.htm)
│       ├── Template/               # Slot.pm (manifest + slot.conf widget manager)
│       ├── Web.pm                  # Web environment, parameter whitelist, theme, mobile, and page_head/foot
│       ├── Web/                    # API, GUI, Image, SEO
│       ├── CLI.pm                  # Command-line facade manager
│       ├── CLI/                    # Args, Console, GUI
│       ├── Service.pm              # Service factory manager
│       ├── Service/                # Captcha, Crypt, Email, Image, Token
│       ├── Util.pm                 # Utilities manager
│       └── Util/                   # Excel, File, Hash, HTML, JSON, Markdown, Math, OS, Random, Storage, String, Validator, XML
├── docs/                           # Turkish (docs/misk-docs/TR/) and English user guides
└── t/                              # Unit and integration tests (core, apps, http, server, db, ...)
```

---

## 2. Entry Points, Boot Flow, and Usage Contract

The Misk architecture is built on two clear lifecycle layer contracts:

- **Process Layer (`$msk` - `Misk::Core`):** Lives as a `singleton` for the lifetime of the process. Holds configurations (`cfg`), paths (`path`), the master `AmberDB` root, `service` and `util` factories, and domain `manifest` registries.
- **Request Layer (`$ctx` - `Misk::Apps`):** Created in isolation for each HTTP or CLI request. Carries per-request `http`, `web`, `tpl`, `gui`, `rtr`, `adb`, `sess`, `auth`, `log`, `event`, `error`, and role identity (`admin`/`member`/`user`) data. In persistent PSGI workers, **`$ctx->reset_request()`** must be called at the end of every request.

### Method A: Modern OOP / PSGI Flow (`app.psgi`)

On PSGI servers (`Misk::Server`, Starman, Plack), `$msk` is initialized once at boot; on each request, the role is resolved and `$ctx` is isolated:

```perl
use Misk;

# 1. Initialize the persistent process engine ($msk) once (auto-boots)
my $msk = Misk->msk(
    http_mode => 'psgi',          # psgi | cgi | cli
    root_dir  => '/srv/myapp',    # Optional root directory
    dbase_dir => '/srv/myapp/.amberdb',
);

# 2. PSGI application closure for each HTTP request
my $app = sub {
    my ($env) = @_;

    my $ctx = Misk->ctx( http_mode => 'psgi', role => 'site', env => $env );

    my $module = $web->param('module');
    my $action = $web->param('action');
    $ctx->dispatch($module, $action);

    my $res = $ctx->http->finalize();
    $ctx->reset_request();
    return $res;
};
```

> [!NOTE]
> `Misk->new(%args)` defaults to `layer => 'ctx'` and returns a fresh `Misk::Apps` request context. Use `Misk->new( layer => 'msk', %args )` (or `Misk->msk(%args)`) to get the persistent `Misk::Core` engine.
> The `'gb'` language fallback is applied only when constructing `AmberDB` instances; `language` is read from `.misk` configuration.

#### Global `$msk` and `$ctx` Access

```perl
use Misk::Core;
my $msk = Misk::Core->instance();   # Process-level persistent core engine ($msk)
my $cfg = $msk->cfg;                # Persistent engine configuration

use Misk::Apps;
my $ctx = Misk::Apps->instance();   # Active request context ($ctx) - equivalent: Misk::Apps->ctx()
my $adb = $ctx->adb;                # Per-request AmberDB session
```

Lightweight domain helpers (such as view/menu components) can `use Misk::Core::Instance;` to obtain only the `$msk` and `$ctx` references without triggering session or router side effects.

### Method B: Single CGI Front Controller (`app.cgi`)

All web roles (`site`, `admin`, `api`, `static`) are served from a single `app.cgi` entry point; separate `.pl` scripts are not used:

```perl
#!/usr/bin/perl
use FindBin;
use lib "$FindBin::Bin/lib";
use Misk::Apps;

# Resolves the role (MISK_ROLE -> ?role= -> PATH_INFO -> 'site'),
# enforces per-role CGI timeout (static: 5s, site: 15s), and dispatches.
Misk::Apps->dispatch( http_mode => 'cgi' );
```

### Method C: Command Line (`Misk::Apps::CLI`) and One-Line Dispatch

```perl
# CLI script
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title   => 'Daily Report',
    options => [ 'date=s' => 'Target date', 'dry-run|n' => 'Simulation' ],
);
$ctx->header( chcp => 'utf8' );
$ctx->dispatch( dom => 'report', mod => 'daily', op => 'run' );

# Quick launch via Misk facade
use Misk;
Misk->ctx( role => 'cli' )->dispatch( dom => 'catalog', op => 'list_product' );
```

### Controller Usage Contract

- The OOP `$ctx` contract replaces legacy `Exporter`-based symbol exporting (`use Misk::Pragma; use Misk::Apps;`).
- `Misk::Apps::Runtime::call_action($module, $action)` instantiates the target module via `use_module($module, $ctx)` (calling `$module->new($ctx)` if defined) and invokes `$obj->$action()`.
- **Controller actions do not receive positional parameters from the URL**; all inputs are read via `$ctx->web->param(...)`, `$ctx->http->param(...)`, or `$ctx->http->content()`. See the [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md) for details.

---

## 3. Core Systems (`Misk::Core`, `Misk::Apps`, and Subcomponents)

### `$msk` (`Misk::Core`) and `$ctx` (`Misk::Apps`) Accessors

`Misk::Core` (`$msk`) holds process-wide resources (`adb` master, `rtr`, `run`, `service`, `util`, `log`, `event`, `cfg`, `path`, `manifest`), while `Misk::Apps` (`$ctx`) creates independent instances per request and links back to the core via `$ctx->msk`:

| Accessor | Type / Module | Scope | Description |
|---|---|---|---|
| `$ctx->msk` | `Misk::Core` | Process | Persistent core engine |
| `$ctx->adb` | `AmberDB` | Request (bound to master `srv`) | Database and localization engine |
| `$ctx->http` | `Misk::HTTP` | Request | CGI / PSGI HTTP gateway |
| `$ctx->web` | `Misk::Web` | Request | Parameter validation, theme, URL, and web helpers |
| `$ctx->tpl` | `Misk::Template` | Request | `.htm` template engine (except `static` and `cli`) |
| `$ctx->gui` | `Misk::Web::GUI` / `Misk::CLI::GUI` | Request | HTML UI components on Web, terminal UI components on CLI |
| `$ctx->run` | `Misk::Apps::Runtime` | Request | `Misk::Core::Runtime` subclass (with `no_write` & HTTP exit guard) |
| `$ctx->rtr` | `Misk::Core::Router` | Request | URL resolution and link generation |
| `$ctx->sess` | `Misk::Session` | Request | Role-based session, CSRF verification, and lock management |
| `$ctx->auth` | `Misk::Auth` | Request | Authentication, token/JWT, and brute-force lockout |
| `$ctx->log` | `Misk::Core::Log` | Request | Structured logger (`$ctx->log_write(...)`) |
| `$ctx->event` | `Misk::Core::Event` | Request | Pub/Sub event and filter bus |
| `$ctx->service` | `Misk::Service` | Shared (`$msk`) | Service accessor (`crypt`, `token`, `email`, `image`, `captcha`) |
| `$ctx->util` | `Misk::Util` | Shared (`$msk`) | Utility accessor (`math`, `hash`, `json`, `string`, `markdown`, `file`, `os`, `storage`, ...) |
| `$ctx->{cfg}` / `$ctx->msk->cfg(...)` | Hashref / `Misk::Core::Config` | Shared (`$msk`) | Configuration access (`$ctx->msk->cfg('section', 'key')`) |
| `$ctx->path` | Hashref | Shared (`$msk`) | Resolved directory and URL paths |

#### Path Map (`$ctx->path` / `$ctx->{path}`)

```perl
$ctx->{path}{root_dir}       # Application root directory
$ctx->{path}{base_dir}       # Web document root (public_html / public / htdocs)
$ctx->{path}{dbase_dir}      # Database directory (.amberdb)
$ctx->{path}{queue_dir}      # Queue directory (.amberdb/queue)
$ctx->{path}{journal_dir}    # Journal directory (.amberdb/journal)
$ctx->{path}{daemon_dir}     # Daemon/Worker registry directory (.amberdb/daemon)
$ctx->{path}{lib_dir}        # Application module directory (lib)
$ctx->{path}{config_dir}     # Configuration directory (config)
$ctx->{path}{ramdisk_dir}    # RAM-disk directory (active path if mounted, otherwise "")
$ctx->{path}{lock_dir}       # Lock directory (.amberdb/lock or RAM-disk lock)
$ctx->{path}{session_dir}    # Session directory (.amberdb/session or RAM-disk session)
$ctx->{path}{token_dir}      # File-based token directory (.amberdb/token)
$ctx->{path}{log_dir}        # Log files directory (.amberdb/logs)
$ctx->{path}{tpl_dir}        # Active role/theme template directory (template/<role>/<theme>)
$ctx->{path}{img_dir}        # Image directory (images)
$ctx->{path}{base_url}       # Canonical web base URL ("" for root installation)
$ctx->{path}{tpl_url}        # Active theme URL prefix
$ctx->{path}{img_url}        # Image URL prefix
```

### `Misk::Core::Runtime` and `Misk::Apps::Runtime`

Manages dynamic module loading, per-request caching (`use_module`), loop-free action invocation (`call_action`), timing (`benchmark` / `benchmark_finalize`), and safe exit (`do_exit`). `$ctx->run` (`Misk::Apps::Runtime`) blocks write/delete operations (`open_file`, `do_unlink`) when the `no_write` flag is active and throws `Misk::HTTP::Exit` instead of calling `exit()` in PSGI mode:

```perl
my $run = $ctx->run;

# Safely load a module and get its instance
my $model = $run->use_module( 'MyApp::Model::User', $ctx );

# Check whether a module exists in the system and run an action
if ( $run->is_module('MyApp::Controller::Custom') ) {
    $run->call_action( 'MyApp::Controller::Custom', 'execute' );
}
```

### `Misk::Core::Router`

Parses incoming URLs or query parameters and returns the standard 13-element route list; also handles clean link generation (`link`, `link_full`). Strictly read-only (`.htaccess` generation lives in the application's `Manage` domain):

```perl
# Examples: ?mod=catalog&op=view&id=105 or /urun/laptop-a1-model.html
my ( $role, $dom, $mod, $op, $op2, $id, $start, $limit, $ref, $by, $find, $back, $sort )
    = $ctx->rtr->router();

# Clean URL generation
my $url = $ctx->rtr->link( 'catalog/product/show', $id );
```

See the [Routing and Route System](EN.Misk-Core-Routing_System.md) guide for details.

### `Misk::Core::Log`

Date-rotated (`{domain}_YYYY-MM-DD.log`), memory-buffered, leveled structured error/activity logger:

```perl
my $log = $ctx->log;
$log->log_write( 'error', 'FATAL', 'Database connection lost!' );
$log->log_write( 'site',  'INFO',  'User logged in: user_42' );

# Shorthand methods ('error', 'warn', 'info', 'debug')
$log->warn('Invalid parameter attempt');
```

### `Misk::Core::Event`

An event bus supporting priorities (`priority`), one-time listeners (`once`), lazy module binding (`defer`), wildcards (`sales.order.*`), value transformation pipelines (`filter`), and halting (`halt`). `events => [...]` declarations in domain `Manifest.pm` files are automatically bound via `register_manifest_events`:

```perl
my $ev = $ctx->event;

# Register an event listener
$ev->on( 'user.registered' => sub {
    my ($user_data) = @_;
    # Send welcome email
}, priority => 10 );

# Trigger an event (notify)
$ev->trigger( 'user.registered', { email => 'ali@example.com', name => 'Ali' } );

# Value transformation pipeline
my $price = $ev->filter( 'sales.price.calc', $base_price, $product );
```

### `Misk::Core::Config`, `Misk::Core::Queue`, `Job`, `Cron`, `Worker`, and `Daemon`

- **`Misk::Core::Config`:** Zero-dependency singleton configuration store (`core.conf`, `server.conf`, and RAM-disk config cache). Accessed via `$msk->load_config($name)` / `$ctx->load_config($name)` and `$msk->cfg('section', 'key')`.
- **`Misk::Core::Queue` & `Misk::Core::Job`:** Processes heavy tasks asynchronously (`queue_dir/<name>/{tmp,pending,processing,failed,done}` Maildir + Base64-TSV spool). Handlers are registered with `Misk::Core::Job->register(...)` or lazily with `Misk::Core::Job->defer(...)`, and jobs are enqueued via `$ctx->queue($name)->push($event, \%payload)`.
- **`Misk::Core::Worker`, `Misk::Core::Cron` & `Misk::Core::Daemon`:** Runs `queue`, `interval`, `cron` (5-field schedule + macros), and `command` workers as isolated child processes (`$ctx->daemon->ensure_worker(...)`, `ensure_running()`, `bin/misk daemon|worker`). See the [Background Processing Guide](EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md) for details.

---

## 4. Application Runners (`Misk::Apps::*`), Authentication (`Misk::Auth`), and Session (`Misk::Session`)

`Misk::Apps` resolves the incoming request's role (`MISK_ROLE` → `?role=` → `PATH_INFO` → `'site'`) and dispatches to the corresponding subclass. See the [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md) for the shared lifecycle.

| Runner | Role | Entry / Detection | Description | Guide |
|---|---|---|---|---|
| `Misk::Apps::Site` | `site` | Default (`app.cgi` / `app.psgi`) | Storefront, `site_sess_id`, member cookie, slot/widget, `maintenance.flag` (503) | [Site](EN.Misk-Apps-Site_User-Guide.md) |
| `Misk::Apps::Admin` | `admin` | `/admin` or `?role=admin` | Admin panel, token/`privatekey`, `no_write` guard, branch/year | [Admin](EN.Misk-Apps-Admin_User-Guide.md) |
| `Misk::Apps::API` | `api` | `/api` or `?role=api` | JSON REST service, HS256 JWT (`authenticate`), `api_public`, `api_ok`/`api_error` | [API](EN.Misk-Apps-API_User-Guide.md) |
| `Misk::Apps::CLI` | `cli` | Command-line scripts | Argument parsing, UTF-8/chcp console, terminal GUI, cron | [CLI](EN.Misk-CLI_User-Guide.md) |
| `Misk::Apps::Static` | `static` | `/img/*`, `/image/*` or `?role=static` | Lightweight image serving based on Router, Manifest, and `Misk::Web::Photo` (ETag/304) | [Apps](EN.Misk-Apps_User-Guide.md) |
| `Misk::Apps::Test` | `test` | `t/*.t` | Isolated test environment simulating Admin and Member sessions | - |

### Controller and API Class Resolution Order

1. **Site (`role => 'site'`):** `{Domain}::Controller::Site{Mod}` → `{Domain}::Controller::Site{Domain}` → Manifest `controller->{site}->{$mod}`
2. **Admin (`role => 'admin'`):** `{Domain}::Controller::Admin{Mod}` → `{Domain}::Controller::Admin{Domain}` → Manifest `controller->{admin}->{$mod}`
3. **API (`role => 'api'`):** Manifest `controller->{api}->{$mod}` → `{Domain}::Controller::API{Mod}` → `{Domain}::Controller::API{Domain}`

### Example REST API Module (`{Domain}::Controller::API{Mod}`)

This belongs to the application domain layer (under `$ctx->{path}{lib_dir}`). By default, `dispatch('api')` automatically runs Bearer JWT verification (unless marked with `api_public` in the manifest):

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
        : Misk::Apps::API::api_error( 404, 'Product not found' );
}

1;
```

### Unified Authentication (`Misk::Auth`) and Session (`Misk::Session`)

- **`Misk::Auth` (`$ctx->auth`):** Centralizes `Misk::DB::AmberDB::Auth`, `Misk::Service::Token`, HS256 JWT (`issue_jwt` / `verify_jwt`), user authentication (`authenticate_user`), constant-time comparison (`ct_eq`), and brute-force lockout infrastructure (`login_lock_*`); in the application layer, login locks are invoked via `$ctx->sess`.
- **`Misk::Session` (`$ctx->sess` or `$ctx->web->session`):** Manages Web (`site_sess_id`, `admin_sess_id`) and CLI sessions on `AmberDB` RAM-disk (`R3`); provides `client_class` (`api`/`auth`/`session`/`anon`) classification, automatic **CSRF token** verification on existing sessions (`csrf_token`, `is_csrf_exempt`, `validate_csrf`), operation locks (`lock_start`, `lock_end`), two-tier rate limiting (`check_rate_limit`), 4-tier bot detection (`bot_tier`), and IP banning via `.amberdb/session/<ip>.ban` + `logs/banned_YYYY-MM-DD.ban`.

---

## 5. HTTP, Web, Application Server, and Real-Time Layer

### `Misk::HTTP` (`$ctx->http`)

Unifies CGI (`Misk::HTTP::CGI`) and PSGI (`Misk::HTTP::PSGI`) protocols behind a single interface. See the [HTTP User Guide](EN.Misk-HTTP_User-Guide.md) for details:

```perl
my $http = $ctx->http;

# Reading parameters & raw body
my $email = $http->param('email');
my @tags  = $http->multi_param('tags');
my $raw   = $http->content();        # Raw POST/PUT body
my $json  = $http->json();           # Decoded hashref/arrayref if application/json

# Reading and writing cookies
my $sid = $http->cookie('site_sess_id');
$http->cookie(
    -name     => 'site_sess_id',
    -value    => $sess_id,
    -expires  => '+30d',
    -httponly => 1,
    -secure   => 1,
    -samesite => 'Lax',
);

# JSON response and body output
use Misk::Util::JSON qw(encode_json);
$http->header( -type => 'application/json', -charset => 'utf-8' );
$http->print( encode_json({ status => 'ok', count => 5 }) );

# HTTP redirect
$http->redirect('/admin/login?error=expired');
```

### Input Validation (`Misk::Util::Validator`)

`Validator` sanitizes/validates scalar values against `{ type => ..., min => ..., max => ..., action => 'autocorrect'|'reject' }` rules and returns the **`($clean_val, $is_valid)`** pair:

```perl
my $val = $ctx->util->validator;   # or $ctx->web->validator

my ( $email, $email_ok ) = $val->validate(
    $ctx->http->param('email'),
    { type => 'email', action => 'reject' }
);
my ( $age, $age_ok ) = $val->validate(
    $ctx->http->param('age'),
    { type => 'int', min => 18, max => 99, action => 'reject' }
);

# Shortcut: rule-based reading and caching via $web->param ($http->param returns raw unvalidated input)
my $slug = $ctx->web->param( 'title', 'slug' );
my $id   = $ctx->web->param( 'id', { type => 'int', default => 0 } );
```

### `Misk::Web` (`$ctx->web`)

Manages the web request lifecycle: allowed router parameters (`$web->param`), mobile device detection (`$web->is_mobile`), theme loading (`$web->init_theme`), page layout (`$web->page_head`, `$web->page_foot`), and submodules (`$web->gui`, `$web->seo`, `$web->photo`, `$web->api`, `$web->session`).

### `Misk::Server` and Real-Time Subsystems

- **`Misk::Server`** ([Server Guide](EN.Misk-Server_User-Guide.md)): Zero-CPAN-dependency HTTP/1.1 PSGI server. Runs via `bin/misk server` in `Daemon` (single process, Windows/MSYS2 default), `Prefork` (Linux multi-worker, `SIGHUP`/`--epoch-file` graceful reload), and `Watcher` (`-w` dev watcher) modes. Includes `Proxy` validation and `EventHub` (`AmberDB` R2/R3/R4 sharing) / `Room` abstractions.
- **`Misk::HTTP::WebSocket`** ([WebSocket Guide](EN.Misk-HTTP-WebSocket_User-Guide.md)): Provides deferred `$http->websocket->accept(...)` on PSGI, immutable plain `$ws->context`, message-scoped `$ws->adb`, and Origin CSWSH protection.
- **`Misk::HTTP::SSE`** ([SSE Guide](EN.Misk-HTTP-SSE_User-Guide.md)): Provides persistent `text/event-stream` streaming on PSGI and short-lived streaming on CGI via `$http->sse->accept(...)`, `publish()` through `EventHub`, and `Last-Event-ID` / `resync` support.
- **`Misk::HTTP::Wire`** ([Wire Guide](EN.Misk-HTTP-Wire_User-Guide.md)): Detects HTMX and Unpoly fragment requests under `$http->wire`; produces both full-page and fragment responses from a single controller using `is_partial`, `oob()`, and `redirect()`.

---

## 6. Templates and Graphical Interface (`Misk::Template` and `GUI`)

### `Misk::Template` (`$ctx->tpl`)

A high-speed tag-based template compiler for `template/<role>/<theme>/*.htm` files (does not use `eval`). Slot widget management is handled via `Misk::Template::Slot`. See the [Template Engine Guide](EN.Misk-Template_User-Guide.md) for details:

```html
<!-- template/site/default/header.htm -->
<!DOCTYPE html>
<html>
<head><title>$view->{title}</title></head>
<body>
```

```perl
my $tpl = $ctx->tpl;
$tpl->{view}->{title} = 'Home Page';
my $html = $tpl->load_template('header');
$ctx->http->print($html);
```

### `Misk::Web::GUI` (`$ctx->gui`) and `Misk::CLI::GUI`

- **Web GUI (`Misk::Web::GUI`):** Generates CSS-framework-agnostic declarative HTML components using `template/{role}/{theme}/gui/*.htm` templates ([GUI Guide](EN.Misk-Web-GUI_Interface.md)):

```perl
my $gui = $ctx->gui;

# 1. Table View (table_view): head + lines (+ optional menu)
my $table_html = $gui->table_view({
    head  => [ 'ID', 'Product Name', 'Price' ],
    lines => [
        [ 1, 'Laptop', '₺25.000' ],
        [ 2, 'Mouse',  '₺450' ],
    ],
});

# 2. Pagination (pagenation): positional ($start, $limit, $count, $link, $js)
my $nav_html = $gui->pagenation( 0, 20, 250, '/catalog/category_list/computer' );
```

- **CLI GUI (`Misk::CLI::GUI`):** In the `cli` role, `$ctx->gui` provides terminal headers (`page_head`, `page_foot`), key-value lists (`kv`), ASCII tables (`table`), status badges (`status_ok`..`status_fail`), and progress bars (`progress`).

---

## 7. Services (`Misk::Service::*`)

All services are lazy-loaded and cached via `$ctx->service` (or shortcuts `$ctx->crypt`, `$ctx->token`, `$ctx->file`). See the [Misk::Service Guide](EN.Misk-Service_User-Guide.md) for details.

### 1. Cryptography (`Misk::Service::Crypt`)

Argon2id password hashing, AES-256-GCM symmetric encryption, CSPRNG random tokens, and HMAC-SHA256 signing:

```perl
my $crypt = $ctx->crypt;

my $hash = $crypt->hash_password('SecretPass!123');
if ( $crypt->verify_password( 'SecretPass!123', $hash ) ) {
    # Verified
}

my $encrypted = $crypt->encrypt( 'APIKey', $key );
my $decrypted = $crypt->decrypt( $encrypted, $key );
```

### 2. Timed Token and Ticket Management (`Misk::Service::Token`)

JSON-based token management under `.amberdb/token/` with TTL and `one_time` support:

```perl
my $token = $ctx->token;

my $tok  = $token->create( type => 'cli', user => 'admin', authority => 9, ttl => 3600 );
my $info = $token->verify( $tok, 'cli' );
$token->revoke($tok);
$token->sweep();
```

### 3. Email (`Misk::Service::Email`)

```perl
my $mailer = $ctx->service->email;
$mailer->send_email(
    'noreply@domain.com',
    'recipient@domain.com',
    'Your Order Is Confirmed',
    '<p>Hello, your order has been shipped.</p>',
);
```

### 4. Image Processing (`Misk::Service::Image`)

Resizing, format conversion via ImageMagick / `Imager`, and Pure-Perl binary header dimension reading (`image_size`):

```perl
my $img = $ctx->service->image;

my ( $w, $h ) = $img->image_size('original.png');
$img->geometry( 300, 'original.png', 'thumbnail.webp', 85 );
```

### 5. CAPTCHA (`Misk::Service::Captcha`)

Encrypted math challenge generation and form verification:

```perl
my $captcha = $ctx->service->captcha;

# Generates hidden + question input HTML inside a form
my $html = $captcha->print_captcha('iamhuman');

# Verifies on form submission
my $ok = $captcha->read_captcha('iamhuman');
```

---

## 8. Utilities (`Misk::Util::*`)

### `Misk::Util::String`

Text truncation, ASCII transliteration, whitespace cleanup, HTML↔Text conversion, and content classification tools:

```perl
my $str = $ctx->util->string;

my $ascii = $str->to_ascii('Işık Şampiyon');       # "Isik Sampiyon"
my $short = $str->short_title( $title, 32 );
my $sum   = $str->truncate_text( $html_desc, 120 );
my $type  = $str->what_isthis('user@example.com'); # "email" | "gsm" | "tcno" | ...
my $html  = $str->text2html($plain_text);
```

> [!NOTE]
> Localized case conversions (`uc`, `lc`, `ucfirst`) are handled via `AmberDB::Locale` / `$ctx->adb`, and URL-friendly `slug` generation is performed via `$ctx->util->validator->validate($text, 'slug')`.

### `Misk::Util::Math`

Financial and numeric calculations (VAT/tax, discounts, profit margins, cent-accurate splitting, pagination math):

```perl
my $math = $ctx->math;

my $rounded = $math->round_number( 12500.556, 2 ); # "12500.56"
my $with_tax = $math->tax_add( 100, 20 );          # 120
my $tax     = $math->tax_amount( 120, 20 );        # 20
my $parts   = $math->split_amount( 100, 3 );       # [ 33.34, 33.33, 33.33 ]
```

### `Misk::Util::JSON`, `Hash`, `Markdown`, `HTML`, `Random`, `Excel`, `File`, `XML`, `OS`, `Storage`

- **`Misk::Util::JSON` (`$ctx->util->json`):** `encode_json`, `decode_json`, `read_json`, `write_json` - automatically accelerated with `JSON::XS` when available, falling back to core `JSON::PP`.
- **`Misk::Util::Hash` (`$ctx->util->hash`):** `hash_diff`, `hash_reverse`, `hash2array`.
- **`Misk::Util::Markdown` (`$ctx->util->markdown`):** Zero-dependency `markdown2html`.
- **`Misk::Util::HTML` (`$ctx->util->html`):** Pure-Perl tokenizer, allowlist-based XSS sanitizer (`sanitize`), and plain-text converter (`to_text`).
- **`Misk::Util::Random` (`$ctx->util->random`):** `Crypt::PRNG` (if installed) → OS native CSPRNG (`/dev/urandom` / `RtlGenRandom`) fallback chain (`random_bytes`, `random_int`, `random_hex`, `random_token`).
- **`Misk::Util::File` (`$ctx->util->file` / `$ctx->file`):** `no_write`-aware file I/O, directory operations, tar/zip archiving, and upload helper.
- **`Misk::Util::Excel` (`$ctx->util->excel`) & `Misk::Util::XML` (`$ctx->util->xml`):** Uses `Spreadsheet::XLSX`/`Excel::Writer::XLSX` and `XML::Parser` when installed, or built-in Pure-Perl engines otherwise (also used by `Misk::Util::File`).
- **`Misk::Util::OS` (`$ctx->util->os`) & `Misk::Util::Storage` (`$ctx->util->storage`):** Cross-platform process/PID lock/IPC helpers (`OS`) and atomic file + Base64-TSV durable stream layer (`Storage`).

---

## 9. Data Layer (`Misk::DB`), AmberDB Integration, and RAM-Disk Architecture

Misk delegates database and localization functionality to the standalone **`AmberDB`** engine and the thin **`Misk::DB`** driver facade.

### `Misk::DB` Driver Facade

Server and authentication layers in particular access role-based adapters through `Misk::DB`:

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

### RAM-Disk Acceleration Tiers (`use_ramdisk` / `tier`)

| Tier | Alias (`Misk::DB`) | Operating Mode | Intended Use |
|---|---|---|---|
| `0` | `r0` / `disk` | Direct physical disk file (`.db`, `.inx`) | Safe, standard persistent storage |
| `1` | `index` | Indexes read from RAM, dual-written to disk | Search and filtering acceleration |
| `2` | `r2` / `mirror` / `dual` | Bidirectional synchronous mirroring (RAM + Disk) | Persistent high read performance |
| `3` | `r3` / `temp` / `volatile` | Volatile RAM-disk only (no persistent disk writes) | Sessions, locks, carts, temporary tokens |
| `4` | `r4` / `async` | Writes processed asynchronously in the background (Write-behind) | High-volume data ingestion (requires AmberDB sync daemon as a system service) |

### Currency Management (Domain + `AmberDB::Locale::Currency`)

Currency assumptions are not hardcoded into the Misk core; domains that need them (such as `Catalog`/`Sales` with `shop` config) resolve currencies via `AmberDB::Locale::Currency` on the `web.config.loaded` event or in the model layer:

```perl
my $curr_code = $ctx->msk->cfg( 'shop', 'para_birimi' ) || 'TRY';
my $symbol    = AmberDB::Locale::Currency->cur_symbol($curr_code);
my @options   = AmberDB::Locale::Currency->cur_all();
```

---

## 10. Quick Reference and Method Cheat Sheet

| Need | Solution |
|---|---|
| Get process core / request context | `Misk::Core->instance()` (`$msk`) / `Misk::Apps->instance()` (`$ctx`) |
| Read request parameter | `$ctx->web->param('id')`, `$ctx->web->{param}{id}`, or `$ctx->http->param('id')` |
| Read raw JSON body | `$ctx->http->content()` or `$ctx->http->json()` |
| Validate parameter / generate slug | `$ctx->util->validator->validate($val, { type => 'email', action => 'reject' })` / `$ctx->web->param('title', 'slug')` |
| Read / write cookie | `$ctx->http->cookie('name')` / `$ctx->http->cookie(-name => 'name', -value => $v, -httponly => 1)` |
| Fetch / insert database record | `$ctx->adb->read_id('table', $id)` / `$ctx->adb->insert_record('table', \%data)` |
| Load session and get CSRF token | `$ctx->sess->load_session('site')`; `$ctx->sess->csrf_token()` |
| Authenticate / issue JWT | `$ctx->auth->authenticate_user($u, $p)` / `$ctx->auth->issue_jwt($u, $auth)` |
| Call dynamic action | `$ctx->run->call_action('Package::Name', 'method')` |
| Trigger event | `$ctx->event->trigger('event.name', \%data)` |
| Render template | `$ctx->tpl->load_template('path/template_name')` |
| Generate table / pagination HTML | `$ctx->gui->table_view(\%spec)` / `$ctx->gui->pagenation($start, $limit, $count, $link)` |
| Hash / verify password | `$ctx->crypt->hash_password($plain)` / `$ctx->crypt->verify_password($plain, $hash)` |
| Create / verify timed token | `$ctx->token->create(type => 'cli', ...)` / `$ctx->token->verify($tok, 'cli')` |
| Resize image | `$ctx->service->image->geometry(300, $src, $dst, 85)` |
| Send JSON API response | `Misk::Apps::API::api_ok(\%data)` / `api_error(404, $msg)` or `$ctx->web->api->json_ok($data)` |
| Write error log | `$ctx->log->log_write('error', 'FATAL', $msg)` or `$ctx->log->error($msg)` |

---

## Module Guides Index

* Core, Session & DB: [Misk::Core](EN.Misk-Core_User-Guide.md) · [Daemon/Worker/Cron](EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md) · [Runtime](EN.Misk-Core-Runtime_User-Guide.md) · [Router](EN.Misk-Core-Routing_System.md) · [Session](EN.Misk-Session_User-Guide.md) · [Misk::Auth](EN.Misk-Auth_User-Guide.md) · [Misk::DB](EN.Misk-DB_User-Guide.md)
* Apps & Architecture: [Example App](EN.Misk-Example-App_Guide.md) · [Modular Monolith](EN.Misk-Modular-Monolith_Guide.md) · [Misk::Apps](EN.Misk-Apps_User-Guide.md) · [Site](EN.Misk-Apps-Site_User-Guide.md) · [Admin](EN.Misk-Apps-Admin_User-Guide.md) · [API](EN.Misk-Apps-API_User-Guide.md) · [CLI](EN.Misk-CLI_User-Guide.md)
* HTTP & Server: [Misk::HTTP](EN.Misk-HTTP_User-Guide.md) · [CGI & PSGI](EN.Misk-HTTP-CGI-PSGI_User-Guide.md) · [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md) · [Wire](EN.Misk-HTTP-Wire_User-Guide.md) · [SSE](EN.Misk-HTTP-SSE_User-Guide.md) · [WebSocket](EN.Misk-HTTP-WebSocket_User-Guide.md) · [Misk::Server](EN.Misk-Server_User-Guide.md)
* Web, Templates & Tools: [Misk::Web](EN.Misk-Web_User-Guide.md) · [GUI](EN.Misk-Web-GUI_Interface.md) · [Image](EN.Misk-Web-Image_User-Guide.md) · [SEO](EN.Misk-Web-SEO_User-Guide.md) · [Template](EN.Misk-Template_User-Guide.md) · [Service](EN.Misk-Service_User-Guide.md) · [SMTP](EN.Misk-Service-Email-SMTP.md) · [Util](EN.Misk-Util_User-Guide.md) · [Validator](EN.Misk-Util-Validator_User-Guide.md)
