# Misk Framework Documentation (`misk-docs`)

Official documentation repository for **Misk Framework (v4.2.0)** - a modern, low-dependency, domain-driven modular monolith Perl framework for Web, REST API, and CLI applications.

> **Language / Dil:**
> - 🇬🇧 **English:** [Documentation Index (`EN/EN.README.md`)](EN/EN.README.md) (also listed below)
> - 🇹🇷 **Türkçe:** [Türkçe Dokümantasyon Dizini (`TR/TR.README.md`)](TR/TR.README.md)

---

## What Is Misk Framework?

**Misk** is a Perl application framework built to eliminate deployment friction and external service sprawl while keeping large codebases clean and maintainable. Instead of forcing you into heavy infrastructure stacks or rewriting legacy apps from scratch, Misk gives you a unified, self-reliant foundation that runs equally well on inexpensive shared CGI hosting and persistent PSGI servers.

### Core Highlights

- **CGI & PSGI Under One Contract:** Write your application once and run it via classic CGI (`app.cgi`) or persistent PSGI (`app.psgi`) without changing a single line of controller or domain code.
- **Domain-Driven Modular Monolith:** Cleanly separates the persistent core (`Misk::Core` / `$msk`) from the per-request application context (`Misk::Apps` / `$ctx`). Organize features into isolated business domains (`Catalog`, `Sales`, etc.) and share the same domain logic across `Site`, `Admin`, `API`, and `CLI`.
- **MVC-Faithful Templating:** `Misk::Template` executes zero Perl code inside template files, keeping HTML clean for designers while supporting nested loops, conditionals, slots, and recursive layouts.
- **Built-in Server, Realtime & Background Jobs:** Ships with a zero-dependency HTTP/1.1 PSGI server (`Misk::Server`), `WebSocket`, `SSE`, and `Room` support, plus Maildir-backed `Event`, `Queue`, `Job`, `Cron`, and `Daemon` workers.
- **Security by Default & Minimal Dependencies:** Built-in CSRF/form-lock/rate-limit protection (`Misk::Session`), login locks and JWT (`Misk::Auth`), one-line rule-based input/XSS sanitization (`Misk::Util::Validator`), and Pure-Perl fallbacks across utilities-requiring only `AmberDB` and `CryptX`.

### Where to Start

1. **Big Picture:** Read the [Architecture & Complete Component Usage Map](EN/EN.Misk-Framework_Architecture-and-Usage-Map.md) to see how all layers fit together.
2. **Object Tree & Doc Map:** Use the [Object Tree & Documentation Map](OBJECT-MAP.md) to look up any `$ctx->...` lazy-load path and its guide.
3. **Hands-On Tutorial:** Build a working modular monolith step by step with the [Example Application Guide](EN/EN.Misk-Example-App_Guide.md).
4. **Deep Dive:** Pick any component guide from the index below.

---

## English Documentation Guides

| Guide | Topic & Scope |
|---|---|
| **[Architecture & Complete Component Usage Map](EN/EN.Misk-Framework_Architecture-and-Usage-Map.md)** | **Main Reference Guide:** Boot flow, `Misk::Core`, `Misk::Apps`, HTTP, Web/GUI, Services, Util, AmberDB RAM-Disk architecture, and Cheat Sheet. |
| **[Questions & Answers (FAQ)](EN/EN.Misk-Questions-and-Answers.md)** | Target use cases, design trade-offs, CGI/PSGI portability, `AmberDB` vs SQL, `inside`/`outside` domain boundaries, security, and community Q&A. |
| **[Example Application (Domain-Based Modular Monolith)](EN/EN.Misk-Example-App_Guide.md)** | **Getting Started / Hands-On Guide:** `myapp/` project layout, `Catalog` domain (`Manifest`, `Controller`, `API`, `Model`, `View`), `.amberdb/schema`, `app.psgi`/`app.cgi`, and `template/` setup. |
| **[Modular Monolith Guide](EN/EN.Misk-Modular-Monolith_Guide.md)** | Domain-based modular monolith architecture, `Manifest`, and domain discovery. |
| **[Application Layer (`Misk::Apps`) Guide](EN/EN.Misk-Apps_User-Guide.md)** | Shared application lifecycle (`$msk` vs `$ctx`), unified `app.cgi` / `app.psgi` front controller, `.htaccess`, `resolve_role`, `dispatch`, `run`, and `reset_request`. |
| **[Site Application (`Misk::Apps::Site`) Guide](EN/EN.Misk-Apps-Site_User-Guide.md)** | Public website role, `site_sess_id` session, theme/mobile detection, slot/widget, `maintenance.flag` (503), and SEO integration. |
| **[Admin Panel (`Misk::Apps::Admin`) Guide](EN/EN.Misk-Apps-Admin_User-Guide.md)** | Admin panel role, token/cookie authentication, `privatekey`, IP/brute-force lock, `no_write`, `$auth->permission`, and branch/year management. |
| **[API Application (`Misk::Apps::API`) Guide](EN/EN.Misk-Apps-API_User-Guide.md)** | JSON REST & Core API, HS256 JWT (`api_login`/`authenticate`), `api_public`, `{Domain}::Controller::API{Mod}`, `$http->content()`, and `api_ok`/`json_ok`. |
| **[Core Layer (`Misk::Core`) Guide](EN/EN.Misk-Core_User-Guide.md)** | Persistent core engine (`Misk::Core`), `Config`, `Log`, `Event`, `Job`, `Queue`, `Worker`, `Cron`, `Daemon`, and `Instance` API reference. |
| **[Messages & Logging (`Misk::Core::Message` & `Log`) Guide](EN/EN.Misk-Core-Message-Log_User-Guide.md)** | Request-scoped typed messages (`$ctx->msg`), persistent logging (`$ctx->log`), PSGI buffer resets, `$web->error`, and `$gui->print_say`. |
| **[Background Processing (`Daemon`, `Worker`, `Queue`, `Job`, `Cron`, `Event`) Guide](EN/EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md)** | Maildir + Base64-TSV queues, 5-field `Cron` scheduler, isolated `Worker` types, `Daemon` supervisor, `Event -> Queue` bridge, and `bin/misk daemon|worker`. |
| **[Runtime (`Misk::Core::Runtime` & `Apps::Runtime`) Guide](EN/EN.Misk-Core-Runtime_User-Guide.md)** | Dynamic module loading (`use_module`, `call_action`), timing (`run_time`, `benchmark`), file operations, and `do_exit`. |
| **[Routing & Route System](EN/EN.Misk-Core-Routing_System.md)** | URL routing (`Misk::Core::Router`), mod/op/id resolution, parameter rules, and SEO route configuration. |
| **[Session & Lock Management (`Misk::Session`) Guide](EN/EN.Misk-Session_User-Guide.md)** | Role-based session lifecycle (`load_session`), CSRF protection, form/state locks, IP rate-limiting, and bot detection. |
| **[Authentication (`Misk::Auth`) Guide](EN/EN.Misk-Auth_User-Guide.md)** | Centralized password verification, login lock (brute-force protection), bearer JWT, and short-lived token management (`authenticate`). |
| **[Security Architecture Guide](EN/EN.Misk-Security-Architecture_Guide.md)** | Defense-in-depth overview: zero-core static bans, bot tiers & honeypot traps, two-phase rate limiting, CSPRNG, Argon2id/AES-256-GCM, CSRF, JWT, `safe` validation, and production checklist. |
| **[Database Bridge (`Misk::DB` & `Misk::DB::AmberDB`) Guide](EN/EN.Misk-DB_User-Guide.md)** | Process/request-scoped `AmberDB` lifecycle, role adapters (`Auth`, `Server`), CRUD, lock, and asset tables. |
| **[HTTP & Gateway (`Misk::HTTP`) Guide](EN/EN.Misk-HTTP_User-Guide.md)** | Unified CGI and PSGI bridge (`Misk::HTTP`), request/response lifecycle, and submodule reference map. |
| **[HTTP CGI & PSGI Adapters Guide](EN/EN.Misk-HTTP-CGI-PSGI_User-Guide.md)** | `Misk::HTTP::CGI` and `Misk::HTTP::PSGI` (`Request`, `Response`, `Static`, `Upload`) engines. |
| **[HTTP Helper Modules Guide](EN/EN.Misk-HTTP-Helper-Modules_User-Guide.md)** | `Misk::HTTP::Client`, `Cookie`, `Env`, `Exit`, and `Util` API reference. |
| **[Web Layer (`Misk::Web` & `Misk::Web::API`) Guide](EN/EN.Misk-Web_User-Guide.md)** | Parameter allowlist (`init_vars`), theme/mobile detection, `page_head`/`page_foot`, `json_ok`/`json_error`, and `select` data selector. |
| **[Web Image Standard (`Misk::Web::Image`) Guide](EN/EN.Misk-Web-Image_User-Guide.md)** | Canonical WebP, fallback chain, gallery/slot management (`1..7`), `resolve_route_image`, and `convert`. |
| **[Web SEO Helpers (`Misk::Web::SEO`) Guide](EN/EN.Misk-Web-SEO_User-Guide.md)** | `set_metatag(%args)`, canonical, robots, OpenGraph (`set_og`), and product schema (`set_product`). |
| **[GUI Interface Components (`Misk::Web::GUI`) Guide](EN/EN.Misk-Web-GUI_Interface.md)** | Table builder (`table_view`), form elements, and pagination (`pagenation`) components. |
| **[Application Server (`Misk::Server`) Guide](EN/EN.Misk-Server_User-Guide.md)** | Zero-dependency HTTP/1.1 PSGI server (`Daemon`, `Prefork`, `Watcher`), `misk server` CLI, `Proxy` security rules, and Apache/Nginx configs. |
| **[WebSocket (`Misk::HTTP::WebSocket`) Guide](EN/EN.Misk-HTTP-WebSocket_User-Guide.md)** | Deferred `accept()`, `$ws->context` and `$ws->adb` isolation, Origin CSWSH policies, RFC 6455 codec, and quotas. |
| **[Server-Sent Events (`Misk::HTTP::SSE`) Guide](EN/EN.Misk-HTTP-SSE_User-Guide.md)** | PSGI and short-lived CGI SSE streams, `EventHub`, `Last-Event-ID` / `resync`, `every()` timer, and keepalive/drain rules. |
| **[HTTP Wire Protocol & Fragment Guide](EN/EN.Misk-HTTP-Wire_User-Guide.md)** | HTMX, Unpoly, Datastar fragment response adapter (`Misk::HTTP::Wire`), OOB swap, and hypermedia routing. |
| **[Template Engine (`Misk::Template`) Guide](EN/EN.Misk-Template_User-Guide.md)** | Template parser (`Misk::Template`), variable tags, block structures, layout management, and widget integration. |
| **[`Misk::Service` User Guide](EN/EN.Misk-Service_User-Guide.md)** | Shared services (`Crypt`, `Image`, `Token`, `Captcha`, `Email`) API and usage guide. |
| **[SMTP & Email Configuration Guide](EN/EN.Misk-Service-Email-SMTP.md)** | Email delivery configuration, SMTP settings, and Gmail/Outlook app password setup. |
| **[Utility Tools (`Misk::Util`) Guide](EN/EN.Misk-Util_User-Guide.md)** | `Misk::Util` manager with `JSON`, `Math`, `Markdown`, `String`, `Hash`, `HTML`, `Random`, `Excel`, `File`, `XML`, `OS`, `Storage`, and `Validator` submodules (automatic XS/Pure-Perl fallback). |
| **[Input Validator (`Misk::Util::Validator`) Guide](EN/EN.Misk-Util-Validator_User-Guide.md)** | Rule-based input/parameter and file upload validation (`text`, `safe`, `ascii`, `slug`, `int`, `float`, `email`, `validate_file`). |
| **[CLI Command-Line Guide](EN/EN.Misk-CLI_User-Guide.md)** | Command-line infrastructure (`Misk::CLI`, `Misk::Apps::CLI`), console I/O, UTF-8/chcp, argument parsing, terminal GUI, and cron jobs. |
| **[Static Assets (`Static`) Guide](EN/EN.Misk-Apps-Static_User-Guide.md)** | Unified zero-Core CGI/PSGI static engine (`Misk::HTTP::PSGI::Static`, `Misk::Apps::Static`), `config/static.conf`, shared `.ban` check, `ETag`/`304`, selective `gzip`, and dynamic `/robots.txt` + `robots_trap`. |
| **[Testing (`Misk::Apps::Test`) Guide](EN/EN.Misk-Apps-Test_User-Guide.md)** | Standardized test environment (`sandbox` vs `live`), `.sandbox/` isolation, `.amberdb` vs `amberdb`, `role` alignment, `norm_path`/`safe_subpath`, and `00-compile.t` timeout isolation. |
