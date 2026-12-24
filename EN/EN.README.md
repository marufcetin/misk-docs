# Misk Framework - Documentation Index

This directory contains detailed architectural guides, API references, and user manuals for **Misk Framework (v4.2.0)** components.

> 🌐 **[Türkçe Dokümantasyon (TR)](../TR/TR.README.md)**

---

## About Misk Framework

**Misk** is a modern, low-dependency Perl application framework for Web, REST API, and CLI environments. It is designed to eliminate deployment friction and external service sprawl while keeping large codebases clean and modular.

- **CGI & PSGI Under One Contract:** Run the exact same application code on classic CGI (`app.cgi`) and persistent PSGI (`app.psgi` / `Misk::Server`) without modification.
- **Domain-Driven Modular Monolith:** Separates the persistent core (`Misk::Core` / `$msk`) from the per-request context (`Misk::Apps` / `$ctx`), allowing isolated business domains to serve `Site`, `Admin`, `API`, and `CLI`.
- **MVC-Faithful Templating:** `Misk::Template` executes zero Perl code inside templates while supporting nested loops, conditionals, slots, and recursive layouts.
- **Built-in Runtime & Background Services:** Includes `Misk::Server` (zero-dependency HTTP/1.1 PSGI), `WebSocket`, `SSE`, `Room`, and Maildir-backed `Event`, `Queue`, `Job`, `Cron`, and `Daemon` processing.
- **Security by Default & Minimal Dependencies:** Built-in CSRF/rate-limit protection, JWT/login locks, rule-based input/XSS validation, and Pure-Perl fallbacks-requiring only `AmberDB` and `CryptX`.

**Recommended starting points:** [Architecture & Usage Map](EN.Misk-Framework_Architecture-and-Usage-Map.md) · [Example Application Guide](EN.Misk-Example-App_Guide.md)

---

## English Documentation Guides

| Guide | Topic & Scope |
|---|---|
| **[Example Application (Domain-Based Modular Monolith)](EN.Misk-Example-App_Guide.md)** | **Getting Started / Hands-On Guide:** `myapp/` project layout, `Catalog` domain (`Manifest`, `Controller`, `API`, `Model`, `View`), `.amberdb/schema`, `app.psgi`/`app.cgi`, and `template/` setup. |
| **[Modular Monolith Guide](EN.Misk-Modular-Monolith_Guide.md)** | Domain-based modular monolith architecture, `Manifest`, and domain discovery. |
| **[Architecture & Complete Component Usage Map](EN.Misk-Framework_Architecture-and-Usage-Map.md)** | **Main Reference Guide:** Boot flow, `Misk::Core`, `Misk::Apps`, HTTP, Web/GUI, Services, Util, AmberDB RAM-Disk architecture, and Cheat Sheet. |
| **[Questions & Answers (FAQ)](EN.Misk-Questions-and-Answers.md)** | Target use cases, design trade-offs, CGI/PSGI portability, `AmberDB` vs SQL, `inside`/`outside` domain boundaries, security, and community Q&A. |
| **[Application Layer (`Misk::Apps`) Guide](EN.Misk-Apps_User-Guide.md)** | Shared application lifecycle (`$msk` vs `$ctx`), unified `app.cgi` / `app.psgi` front controller, `.htaccess`, `resolve_role`, `dispatch`, `run`, and `reset_request`. |
| **[Site Application (`Misk::Apps::Site`) Guide](EN.Misk-Apps-Site_User-Guide.md)** | Public website role, `site_sess_id` session, theme/mobile detection, slot/widget, `maintenance.flag` (503), and SEO integration. |
| **[Admin Panel (`Misk::Apps::Admin`) Guide](EN.Misk-Apps-Admin_User-Guide.md)** | Admin panel role, token/cookie authentication, `privatekey`, IP/brute-force lock, `no_write`, $auth->permission, and branch/year management. |
| **[API Application (`Misk::Apps::API`) Guide](EN.Misk-Apps-API_User-Guide.md)** | JSON REST & Core API, HS256 JWT (`api_login`/`authenticate`), `api_public`, `{Domain}::Controller::API{Mod}`, `$http->content()`, and `api_ok`/`json_ok`. |
| **[Core Layer (`Misk::Core`) Guide](EN.Misk-Core_User-Guide.md)** | Persistent core engine (`Misk::Core`), `Config`, `Log`, `Event`, `Job`, `Queue`, `Worker`, `Cron`, `Daemon`, and `Instance` API reference. |
| **[Messages & Logging (`Misk::Core::Message` & `Log`) Guide](EN.Misk-Core-Message-Log_User-Guide.md)** | Request-scoped typed messages (`$ctx->msg`), persistent logging (`$ctx->log`), PSGI buffer resets, `$web->error`, and `$gui->print_say`. |
| **[Background Processing (`Daemon`, `Worker`, `Queue`, `Job`, `Cron`, `Event`) Guide](EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md)** | Maildir + Base64-TSV queues, 5-field `Cron` scheduler, isolated `Worker` types, `Daemon` supervisor, `Event -> Queue` bridge, and `bin/misk daemon|worker`. |
| **[Runtime (`Misk::Core::Runtime` & `Apps::Runtime`) Guide](EN.Misk-Core-Runtime_User-Guide.md)** | Dynamic module loading (`use_module`, `call_action`), timing (`run_time`, `benchmark`), file operations, and `do_exit`. |
| **[Routing & Route System](EN.Misk-Core-Routing_System.md)** | URL routing (`Misk::Core::Router`), mod/op/id resolution, parameter rules, and SEO route configuration. |
| **[Session & Lock Management (`Misk::Session`) Guide](EN.Misk-Session_User-Guide.md)** | Role-based session lifecycle (`load_session`), CSRF protection, form/state locks, IP rate-limiting, and bot detection. |
| **[Authentication (`Misk::Auth`) Guide](EN.Misk-Auth_User-Guide.md)** | Centralized password verification, login lock (brute-force protection), bearer JWT, and short-lived token management (`authenticate`). |
| **[Security Architecture Guide](EN.Misk-Security-Architecture_Guide.md)** | Defense-in-depth overview: zero-core static bans, bot tiers & honeypot traps, two-phase rate limiting, CSPRNG, Argon2id/AES-256-GCM, CSRF, JWT, `safe` validation, and production checklist. |
| **[Database Bridge (`Misk::DB` & `Misk::DB::AmberDB`) Guide](EN.Misk-DB_User-Guide.md)** | Process/request-scoped `AmberDB` lifecycle, role adapters (`Auth`, `Server`), CRUD, lock, and asset tables. |
| **[HTTP & Gateway (`Misk::HTTP`) Guide](EN.Misk-HTTP_User-Guide.md)** | Unified CGI and PSGI bridge (`Misk::HTTP`), request/response lifecycle, and submodule reference map. |
| **[HTTP CGI & PSGI Adapters Guide](EN.Misk-HTTP-CGI-PSGI_User-Guide.md)** | `Misk::HTTP::CGI` and `Misk::HTTP::PSGI` (`Request`, `Response`, `Static`, `Upload`) engines. |
| **[HTTP Helper Modules Guide](EN.Misk-HTTP-Helper-Modules_User-Guide.md)** | `Misk::HTTP::Client`, `Cookie`, `Env`, `Exit`, and `Util` API reference. |
| **[Web Layer (`Misk::Web` & `Misk::Web::API`) Guide](EN.Misk-Web_User-Guide.md)** | Parameter allowlist (`init_vars`), theme/mobile detection, `page_head`/`page_foot`, `json_ok`/`json_error`, and `select` data selector. |
| **[Web Image Standard (`Misk::Web::Photo`) Guide](EN.Misk-Web-Image_User-Guide.md)** | Canonical WebP, fallback chain, gallery/slot management (`1..7`), `resolve_route_image`, and `convert`. |
| **[Web SEO Helpers (`Misk::Web::SEO`) Guide](EN.Misk-Web-SEO_User-Guide.md)** | `set_metatag(%args)`, canonical, robots, OpenGraph (`set_og`), and product schema (`set_product`). |
| **[GUI Interface Components (`Misk::Web::GUI`) Guide](EN.Misk-Web-GUI_Interface.md)** | Table builder (`table_view`), form elements, and pagination (`pagenation`) components. |
| **[Application Server (`Misk::Server`) Guide](EN.Misk-Server_User-Guide.md)** | Zero-dependency HTTP/1.1 PSGI server (`Daemon`, `Prefork`, `Watcher`), `misk server` CLI, `Proxy` security rules, and Apache/Nginx configs. |
| **[WebSocket (`Misk::HTTP::WebSocket`) Guide](EN.Misk-HTTP-WebSocket_User-Guide.md)** | Deferred `accept()`, `$ws->context` and `$ws->adb` isolation, Origin CSWSH policies, RFC 6455 codec, and quotas. |
| **[Server-Sent Events (`Misk::HTTP::SSE`) Guide](EN.Misk-HTTP-SSE_User-Guide.md)** | PSGI and short-lived CGI SSE streams, `EventHub`, `Last-Event-ID` / `resync`, `every()` timer, and keepalive/drain rules. |
| **[HTTP Wire Protocol & Fragment Guide](EN.Misk-HTTP-Wire_User-Guide.md)** | HTMX, Unpoly, Datastar fragment response adapter (`Misk::HTTP::Wire`), OOB swap, and hypermedia routing. |
| **[Template Engine (`Misk::Template`) Guide](EN.Misk-Template_User-Guide.md)** | Template parser (`Misk::Template`), variable tags, block structures, layout management, and widget integration. |
| **[`Misk::Service` User Guide](EN.Misk-Service_User-Guide.md)** | Shared services (`Crypt`, `Image`, `Token`, `Captcha`, `Email`) API and usage guide. |
| **[SMTP & Email Configuration Guide](EN.Misk-Service-Email-SMTP.md)** | Email delivery configuration, SMTP settings, and Gmail/Outlook app password setup. |
| **[Utility Tools (`Misk::Util`) Guide](EN.Misk-Util_User-Guide.md)** | `Misk::Util` manager with `JSON`, `Math`, `Markdown`, `String`, `Hash`, `HTML`, `Random`, `Excel`, `File`, `XML`, `OS`, `Storage`, and `Validator` submodules (automatic XS/Pure-Perl fallback). |
| **[Input Validator (`Misk::Util::Validator`) Guide](EN.Misk-Util-Validator_User-Guide.md)** | Rule-based input/parameter and file upload validation (`text`, `safe`, `ascii`, `slug`, `int`, `float`, `email`, `validate_file`). |
| **[CLI Command-Line Guide](EN.Misk-CLI_User-Guide.md)** | Command-line infrastructure (`Misk::CLI`, `Misk::Apps::CLI`), console I/O, UTF-8/chcp, argument parsing, terminal GUI, and cron jobs. |
| **[Static Assets (`Misk::HTTP::PSGI::Static` & `Misk::Apps::Static`) Guide](EN.Misk-Apps-Static_User-Guide.md)** | Shared zero-`Core` CGI/PSGI static handler, `config/static.conf`, `Website::Config::Static`, read-only `.ban` (`429`), `ETag`/`304`, selective `gzip`, and dynamic `/robots.txt` + `robots_trap`. |
| **[Testing (`Misk::Apps::Test`) Guide](EN.Misk-Apps-Test_User-Guide.md)** | Standardized test environment (`sandbox` vs `live`), `.sandbox/` isolation, `.amberdb` vs `amberdb`, `role`/`package` alignment, synchronized `no_write`, and `00-compile.t` timeout isolation. |
