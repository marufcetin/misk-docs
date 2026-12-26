# Misk Application Layer (`Misk::Apps`) Usage and Architecture Guide 

**Related Module:** `Misk::Apps` (`lib/Misk/Apps.pm`)  
**Role Subclasses:** [Site](EN.Misk-Apps-Site_User-Guide.md) | [Admin](EN.Misk-Apps-Admin_User-Guide.md) | [API](EN.Misk-Apps-API_User-Guide.md) | [CLI](EN.Misk-CLI_User-Guide.md)  
**Date:** 2026-11-24

---

## Table of Contents
1. [Abstract Architecture: `$msk` (`Misk::Core`) vs `$ctx` (`Misk::Apps`)](#1-abstract-architecture-msk-miskcore-vs-ctx-miskapps)
2. [Single Front Controller: `app.cgi` and `app.psgi`](#2-single-front-controller-appcgi-and-apppsgi)
3. [`.htaccess`, Clean URLs, and the `base_url` Contract](#3-htaccess-clean-urls-and-the-base_url-contract)
4. [Role Registry (`%ROLES`) and Role Resolution (`resolve_role`)](#4-role-registry-roles-and-role-resolution-resolve_role)
5. [Request Dispatch (`dispatch`) and CGI Runner (`run`)](#5-request-dispatch-dispatch-and-cgi-runner-run)
6. [Request Lifecycle and Memory Isolation (`end_request`)](#6-request-lifecycle-and-memory-isolation-end_request)
7. [Common Context Accessors (`$ctx` Accessors)](#7-common-context-accessors-ctx-accessors)
8. [Domain and Manifest Integration (`package_domains`)](#8-domain-and-manifest-integration-package_domains)
9. [OOP Controller Architecture (`$ctx`)](#9-oop-controller-architecture-ctx)
10. [Role-Based Guides](#10-role-based-guides)
11. [Quick Reference (Cheat Sheet)](#11-quick-reference-cheat-sheet)

---

## 1. Abstract Architecture: `$msk` (`Misk::Core`) vs `$ctx` (`Misk::Apps`)

`Misk::Apps` is the **request-scoped application orchestrator** of the Misk framework. The framework is separated into two clear layers:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ PROCESS LAYER (Process-Scoped) : $msk = Misk::Core                      │
│   • Configurations, AmberDB data root, logging, service factories       │
│   • Remains resident in memory across the worker process under PSGI/Plack│
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ isolated per HTTP / CLI request
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ REQUEST LAYER (Request-Scoped) : $ctx = Misk::Apps::<Role>->new(...)    │
│   • HTTP context ($ctx->http), Web/Theme ($ctx->web), Router ($ctx->rtr)│
│   • Session ($ctx->sess / $ctx->session), user/permissions, role helpers│
│   • Cleaned up at the end of the request via $ctx->end_request()      │
└─────────────────────────────────────────────────────────────────────────┘
```

Thanks to this separation, the same business logic and controller modules run with zero state leakage in both traditional CGI processes and persistent PSGI/Plack servers.

---

## 2. Single Front Controller: `app.cgi` and `app.psgi`

In Misk applications, legacy multi-CGI scripts (`index.pl`, `admin.pl`, `api.pl`, `image.pl`) have been removed. All web roles are served through **a single entry point**:

- **CGI environment:** `app.cgi` -> `my $ctx = Misk::Apps->new( http_mode => 'cgi', env => \%ENV ); $ctx->dispatch();`
- **PSGI/Plack environment:** `app.psgi` -> `my $role = Misk::Apps->resolve_role($env);` + `$ctx->start_request($env); $ctx->dispatch();`

### Standard `app.cgi` Example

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

### Standard `app.psgi` Example

```perl
use strict;
use warnings;
use FindBin;
use lib "$FindBin::Bin/lib";
use Misk::Core;
use Misk::Apps;

# Boot the persistent process core once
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
> The only difference between `app.cgi` and `app.psgi` is the transport adapter (`http_mode => 'cgi'` vs `'psgi'`). Role detection, route resolution, authorization checks, and module invocation follow the exact same `Misk::Apps` contract.

---

## 3. `.htaccess`, Clean URLs, and the `base_url` Contract

In Apache CGI setups, all incoming clean URLs (except static files) are routed to `app.cgi` via `.htaccess` rules.

### `.htaccess` Generation
`Misk::Core::Router` can directly generate compatible `.htaccess` content based on project settings:

```perl
perl bin/misk exec --dom=manage --op=set_htaccess --root=.
```

Standard behavior:
- Existing physical files (`-f`) and directories (`-d`) are served directly (`css`, `js`, `images`, etc.).
- All requests other than `app.cgi` are routed to `app.cgi` via `RewriteRule ^(.*)$ app.cgi/$1 [QSA,L]` (or `app.cgi` depending on the installation root) while preserving `PATH_INFO`.
- Legacy fallback rules specific to `.pl`-extension entry scripts are not generated.

### Canonical URL Normalization (`Misk::HTTP::Env`)
The `$http->env->base_url()` and `$http->env->host_url()` methods normalize the URL base from a single point:
- Strips the `/cgi-bin/` prefix.
- Strips trailing `.(pl|cgi|psgi)` extensions from `index`, `app`, or other script names.
- This ensures link generation (`$rtr->link`, `$rtr->link_full`) remains consistent for both `https://site.com/app.cgi?...` and rewritten `https://site.com/...` calls.

---

## 4. Role Registry (`%ROLES`) and Role Resolution (`resolve_role`)

All roles defined in `Misk::Apps` are stored in `%Misk::Apps::ROLES` (`%Misk::Apps::URL_MAP` is a backward-compatibility alias; application package profiles are located in `%Misk::Apps::PACKAGES`):

| Role (`role`) | Target Class | `auth` | `format` | Description |
|---|---|---|---|---|
| `site` | `Misk::Apps::Site` | - | HTML | Public storefront / website |
| `admin` | `Misk::Apps::Admin` | `1` | HTML | Admin panel (session + permission required) |
| `api` | `Misk::Apps::API` | - | `json` | JSON REST & Core API service |
| `cli` | `Misk::Apps::CLI` | - | - | Command-line and cron scripts |
| `static` | `Misk::Apps::Static` | - | Binary | Media/image serving with ETag/304 support |
| `test` | `Misk::Apps::Test` | - | - | Isolated unit and integration test context |

### `resolve_role($env)` Priority Order

`Misk::Apps->resolve_role($env)` determines which role an incoming request belongs to in this **strict priority order**:

1. **Environment Variable (`MISK_ROLE`):** Used directly if `$env->{MISK_ROLE}` or `$ENV{MISK_ROLE}` is defined.
2. **Query Parameter (`?role=`):** Read if the `role=...` parameter is present in the URL query string (`app.cgi?role=api&mod=...`).
   - Note: `role=image` is normalized internally to `'static'`.
3. **`PATH_INFO` Prefix:**
   - `/admin` or `/admin/...` → `'admin'`
   - `/api` or `/api/...` → `'api'`
   - `/img`, `/img/...`, `/image`, `/image/...` → `'static'`
4. **Default Role:** Returns `'site'` if none of the above match.

> [!IMPORTANT]
> For direct `app.cgi?mod=...&op=...` calls without rewrite rules, the default role is **`site`**. If an **API** or **Admin** endpoint is called directly via `app.cgi`, the `role=api` or `role=admin` parameter must be explicitly provided:  
> `https://yoursite.com/app.cgi?role=api&mod=software&op=license_activate`

---

## 5. Request Dispatch (`dispatch`)

`$ctx->dispatch(...)` must always be called on an initialized `$ctx` instance. It reads `role` from `$ctx->role` and `http_mode` from `$ctx->http->http_mode`, and does not accept `role`, `http_mode`, `env`, or `msk` arguments.

Supported signatures:
- **`$ctx->dispatch()`** - Resolves `dom`/`mod`/`op` from Router (web roles) or CLI options (`$ctx->{cli}->{opts}`) and delegates to `$ctx->run->call_action()`.
- **`$ctx->dispatch( $controller_mod, $op )`** - Directly invokes the given controller module and action (supports both `Catalog::Controller::SiteCatalog` and top-level `Catalog_Site` modules in `lib_dir`).
- **`$ctx->dispatch( dom => $dom, mod => $mod, op => $op )`** - Resolves the domain controller for the active role (writing explicit overrides via `$web->set_param()` for web roles, preserving `op` casing) and delegates to `$ctx->run->call_action()`.

Role-specific behavior:
- **`static`:** `Misk::Apps::Static->handle_image($ctx, http_mode => $http_mode, env => $ctx->{env})` (serves files/ETag/304 without session or template overhead).
- **`cli`:** Does not call Router; resolves `dom`/`mod`/`op` from `%opts` or `$ctx->{cli}->{opts}` and dispatches to `{Domain}::Controller::CLI*`.
- **`admin`:** Runs `Misk::Apps::Admin::authenticate()` for non-`login` requests; then dispatches to `{Domain}::Controller::Admin{Mod}` or `Misk::Apps::Admin`.
- **`api`:** Routes to `/api/core/api/<service>`, `/api/login` (`!$dom`), or `{Domain}::Controller::API{Mod}`; enforces Bearer JWT authentication (`Misk::Apps::API::authenticate()`) unless permitted by manifest `api_public`.
- **`site`:** After checking the maintenance flag (`maintenance.flag` -> HTTP `503`), dispatches to `{Domain}::Controller::Site{Mod}` or `Misk::Apps::Site`.

Role-specific initialization (`init_theme`, `HEADER_PRINTED`, `router()`, member cookie restoration) is owned by each role's `_init_loading()` hook.

---

## 6. Request Lifecycle and Memory Isolation (`start_request` / `end_request`)

In persistent servers (Misk::Server), keeping each request independent is critical:

- `Misk::Apps->instance()` returns the currently active `$ctx` singleton instance (equivalent to `Misk::Apps->ctx()`).
- A new `Misk::Apps->new(...)` call binds the active instance registry to the current request, calls `resolve_role($env)` when `role` is omitted (mapping `http_mode => 'cli'` to `role => 'cli'`), and automatically runs the subclass's `_init_loading()` hook.
- Calling `$ctx->start_request($env)` at the start of a reused PSGI worker request rebinds `$env` on `$ctx` and `$ctx->http`, clears per-request template/session/auth/log/message buffers, resets Router, and re-runs `_init_loading()`.
- Calling `$ctx->end_request()` at the end of the request:
  - Closes DB handles (`adb`, `cdb`, `sdb`), clears L1 caches, request buffers, the singleton (`$ctx`) registry, and per-request state.
  - Prevents temporary state from leaking into subsequent requests.
- The `DESTROY` destructor safely releases any remaining resources when the object goes out of scope.

---

## 7. Common Context Accessors (`$ctx` Accessors)

All `Misk::Apps::*` subclasses (`Site`, `Admin`, `API`, `CLI`, `Static`, `Test`) share the following OOP accessors inherited from `Misk::Apps`:

| Accessor | Returned Object / Value | Description |
|---|---|---|
| `$ctx->msk` | `Misk::Core` | Process-level core object |
| `$ctx->role` | Str (`site`\|`admin`\|`api`...) | Active application role |
| `$ctx->opt` | Hashref | Initialization options |
| `$ctx->cfg` | Hashref | Merged system and site configuration |
| `$ctx->http` | `Misk::HTTP` | CGI/PSGI abstraction layer (params, headers, raw `content()`, cookies) |
| `$ctx->web` | `Misk::Web` | Web parameter validation, theme, slot, API bridge |
| `$ctx->run` | `Misk::Apps::Runtime` | Request-level runtime (`call_action`, `use_module`, `do_exit`) |
| `$ctx->tpl` | `Misk::Template` | Template engine |
| `$ctx->gui` | `Misk::Web::GUI` | Table, form, and pagination components (`Misk::CLI::GUI` in CLI) |
| `$ctx->rtr` | `Misk::Core::Router` | Route resolution and link generation (`link`, `link_full`) |
| `$ctx->adb` | `AmberDB` | Database engine access |
| `$ctx->sess` | `Misk::Session` | Session, CSRF, and action lock manager |
| `$ctx->session` | Hashref | Loaded active session data hashref (delegates to `$ctx->sess->get_session`) |
| `$ctx->auth` | `Misk::Auth` | User password verification, login lock, and JWT/token service |
| `$ctx->msg` | `Misk::Core::Message` | Request-scoped typed message buffer (`error`, `warn`, `info`, `success`, `has_error`, `text`, `clear`) |
| `$ctx->log` / `$ctx->log_write(...)` | `Misk::Core::Log` | System/error logging |
| `$ctx->event` | `Misk::Core::Event` | Event/hook dispatcher |
| `$ctx->path` | Hashref | Project directory paths (`root`, `base`, `data`, `theme`, etc.) |
| `$ctx->domain` | `Misk::Core::Domain` | Domain list and manifest management |
| `$ctx->manifest` | Hashref | Loaded `Manifest.pm` maps for all domains |
| `$ctx->service` / `util` / `math` / `crypt` / `token` / `file` | Service / Utility objects | Shortcut accessors for `Misk::Service::*` and `Misk::Util::*` |
| `$ctx->queue($name)` / `daemon()` | `Misk::Core::Queue` / `Daemon` | Cached queue and background supervisor accessors |
| `$ctx->admin` / `member` / `user` | Hashref | Active admin/member identity and permission records |
| `$ctx->load_config($name)` | Hashref | Loads `config/$name.conf` |

---

## 8. Domain and Manifest Integration (`package_domains`)

Misk organizes applications into **Domain-Driven** modules rather than monolithic file piles.

`$ctx->package_domains()` (or `Misk::Apps->package_domains()`) scans domain packages under `lib/` and each domain's `Manifest.pm` declaration. A `Manifest.pm` file can define:
- `controller => { site => {...}, admin => {...}, api => {...} }`: Maps the `(dom, mod)` route pair to a target controller class suffix (`Site<Suffix>`, `Admin<Suffix>`, `API::<Suffix>`).
- `api_public => { 'license/activate' => 1, ... }`: Declares open API endpoints that do not require a Bearer JWT.
- `url => { site => ..., admin => ... }`: Domain-wide URL maps injected into templates.
- `routes`, `select`, `image`: Router, Core API (`select`), and `Misk::Web::Photo` resolution rules.

If no explicit `controller` mapping exists in `Manifest.pm`, `Misk::Apps` applies convention-over-configuration:
- For `site` role → `{Domain}::Controller::Site{Mod}` (fallback `{Domain}::Controller::Site{Domain}`)
- For `admin` role → `{Domain}::Controller::Admin{Mod}` (fallback `{Domain}::Controller::Admin{Domain}`)
- For `api` role → `{Domain}::Controller::API{Mod}` (fallback `{Domain}::Controller::API{Domain}`)

---

## 9. OOP Controller Architecture (`$ctx`)

The controller and application layer in Misk is based on the **OOP (`$ctx`)** approach. Instead of legacy Exporter-based symbol exports (`use Misk::Apps::Site qw(...)`), the `$ctx` context is used directly:

```perl
package Catalog::Controller::SiteProduct;
use Misk::Pragma;
use Misk::Apps;

my $ctx = Misk::Apps->new( role => 'site' );   # or Misk::Apps->instance() inside an action

# Controller actions do not take external arguments; inputs are read via $ctx->web->param
sub show {
    my $id = $ctx->web->param('id');
    ...
}
```

- `Misk::Apps::Runtime::call_action` instantiates the controller via `new($ctx)` with the `$ctx` argument; inside a request, the active `$ctx` can also be retrieved anywhere via `Misk::Apps->instance()` (caching `Misk::Apps->new(...)` at package top level should be avoided under PSGI).
- Arguments are not passed directly to controller methods; route and URL inputs are read via `$ctx->web->param(...)`, while dynamic form/JSON data is read via `$ctx->http->param(...)` / `$ctx->http->content()`.

---

## 10. Role-Based Guides

Security, session, routing, and helper API details for each application role are covered in the dedicated guides below:

| Role | Guide | Scope |
|---|---|---|
| **Site** | [EN.Misk-Apps-Site_User-Guide.md](EN.Misk-Apps-Site_User-Guide.md) | Visitor sessions, theme/mobile, widgets/slots, `maintenance.flag`, `site_error`/`form_error`, SEO |
| **Admin** | [EN.Misk-Apps-Admin_User-Guide.md](EN.Misk-Apps-Admin_User-Guide.md) | Cookie/token authentication, `privatekey`, IP and brute-force protection, `no_write`, section/year management |
| **API** | [EN.Misk-Apps-API_User-Guide.md](EN.Misk-Apps-API_User-Guide.md) | Domain API (`{Domain}::Controller::API{Mod}`), HS256 JWT, `api_public`, Core API, `content()`, `api_ok`/`json_ok` |
| **CLI** | [EN.Misk-CLI_User-Guide.md](EN.Misk-CLI_User-Guide.md) | Console I/O, UTF-8/chcp, argument parsing, terminal GUI, and cron jobs |
| **Static** | `Misk::Apps::Static` (Below §10.1) | ETag/304 image serving without session/template overhead (`handle_image`) |
| **Test** | `Misk::Apps::Test` (Below §10.2) | Isolated test context with mock identities (`testadmin`/`testmember`) and `no_exit`/`no_write` |

Related core framework guides: [Authentication (`Misk::Auth`)](EN.Misk-Auth_User-Guide.md) · [Database (`Misk::DB`)](EN.Misk-DB_User-Guide.md)

### 10.1 `Misk::Apps::Static` (Static and Route Image Serving)

Provides high-speed media/image delivery without loading the session or template engine (`role=static`, compatible with the legacy `role=image` alias):
- `_init_loading($c)` only initializes `web->init_vars`, `web->init_paths`, and `$adb->set_datadir($ctx->{path}->{dbase_dir})`.
- `handle_image($self, $ctx, %opts)` reads input (`type`, `path`) from `$web->param` or `PATH_INFO` / `QUERY_STRING` / `REQUEST_URI`; validates `type` against `[a-z0-9\-]+` and checks for `..` directory traversal (`400 Bad Request`).
- Parses the filename as `{slug}_{variant}.{ext}` (`thumbnail` or numeric slot; `jpg|jpeg|png|gif|webp`), and locates the actual file via `$adb->get_slug($route_info->{table}, 1, $slug)` and `$WebPhoto->resolve_route_image(...)`.
- Returns `ETag` (`md5_hex`) and `Cache-Control: public, max-age=2592000, immutable` headers in both PSGI and CGI modes; returns `304 Not Modified` on `If-None-Match` match, or `404` if the file does not exist.

### 10.2 `Misk::Apps::Test` (Unit and Integration Test Context)

Sets up a safe, side-effect-free `$ctx` environment for automated tests (`Misk::Apps::Test->new(%args)` defaults: `role => 'test'`, `http_mode => 'cgi'`):
- `_init_loading($self)` automatically sets `no_exit => 1`, `no_write => 1`, `cfg->{use_year} = 0`, and `cfg->{use_section} = 0`.
- Binds mock `$ctx->{admin}` (`user => 'testadmin'`, `authority => 10`, `statu => 1`) and `$ctx->{member}` (`uid => 'testmember'`, `statu => 1`) records for ready authentication simulation in tests, and assigns `$adb->set_datadir($path->{dbase_dir})`.

### 10.3 `Misk::Pragma` (Common Perl Pragma Standard)

All Misk and domain modules use `Misk::Pragma` at the top for consistent compilation rules:

```perl
use Misk::Pragma;            # Imports v5.16 + strict + warnings + utf8
use Misk::Pragma qw(-bytes); # Disables utf8, unicode_strings, and (if present) bitwise pragma in binary/octet modules (Misk::Server::*, Misk::DB::*)
```

---

## 11. Quick Reference (Cheat Sheet)

| Call | Role / Layer | Description |
|---|---|---|
| `Misk::Apps->new( http_mode => 'cgi', env => \%ENV )` | Constructor | Creates `$ctx`, resolves role via `resolve_role($env)` when omitted, and runs `_init_loading()` |
| `Misk::Apps->resolve_role($env)` | Routing | `MISK_ROLE` -> `?role=` -> `PATH_INFO` -> `'site'` |
| `$ctx->dispatch()` | Orchestration | Resolves `dom`/`mod`/`op` via Router (or CLI opts) and delegates to `$ctx->run->call_action()` |
| `$ctx->dispatch( $controller_mod, $op )` | Direct Dispatch | Invokes a specific controller module and action (`Catalog::Controller::SiteCatalog` or `Catalog_Site`) |
| `$ctx->dispatch( dom => $dom, mod => $mod, op => $op )` | Domain Dispatch | Overrides `dom`/`mod`/`op` (preserving `op` case) and delegates to `call_action()` |
| `$ctx->start_request($env)` | Worker Reuse | Rebinds `$env`, resets buffers/Router, and re-runs `_init_loading()` for reused PSGI `$ctx` |
| `$ctx->run` | Runtime Accessor | Returns the request-scoped `Misk::Apps::Runtime` instance |
| `Misk::Apps->new( role => $role, %opts )` | Constructor | Creates request context `$ctx` and runs `_init_loading()` |
| `Misk::Apps->instance()` / `ctx()` | Singleton Access | Returns the active request's `$ctx` object |
| `$ctx->end_request()` | Cleanup | End-of-request memory and context reset (mandatory for PSGI) |
| `$ctx->package_domains()` | Discovery | Returns the loaded domain list and manifest map |
| `misk exec --dom=manage --op=set_htaccess` | Apache / CGI | Generates/updates the `app.cgi`-based `.htaccess` via the app's `Manage` domain (`Router` stays read-only) |
