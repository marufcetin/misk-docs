# Misk Framework - Questions & Answers (FAQ)

> *Build complete applications, not just web endpoints.*

This document gathers the most common questions asked by developers and the community evaluating Misk Framework, along with the practical reasons behind its architecture and honest answers.

> **Türkçe:** [Sorular ve Cevaplar (`TR.Misk-Sorular-Cevaplar.md`)](../TR/TR.Misk-Sorular-Cevaplar.md)

---

## Table of Contents

- [Overview & Positioning](#overview--positioning)
- [Architecture, Modular Monolith & Lifecycle](#architecture-modular-monolith--lifecycle)
- [Server, Async & Scaling](#server-async--scaling)
- [Dependencies, AmberDB & Databases](#dependencies-amberdb--databases)
- [Security & Template Engine](#security--template-engine)
- [Migration, Testing, Development & Community](#migration-testing-development--community)

---

## Overview & Positioning

### 1. What type of websites and businesses is Misk targeting?

Misk is not a single-vertical product (like a blog engine or an e-commerce script); it is a **general-purpose, low-dependency, modular monolith Perl application framework**.

It fits best for:

- **E-commerce & Business Sites:** Public storefront (`Site`), admin panel (`Admin`), SEO, image/email pipelines, and session/CSRF security in one stack.
- **Warehousing, Inventory, ERP & Internal Tools:** Table/form builders (`GUI`), barcode, Excel/XML/JSON helpers, and background queues/cron jobs.
- **APIs & Data Collection Services:** REST API, JWT/token auth, HTTP client, and input validation.
- **Real-time Apps:** Built-in PSGI server with WebSocket, SSE, `EventHub`, and `Room`.
- **Content Sites & CLI Tools:** Pure HTML templates, Markdown, multilingual support (`AmberDB`), and CLI tools sharing the same domain layer.

In short, Misk is for **developers and teams who want to run their site, admin panel, API, background workers, and CLI tools under one cohesive architecture.**

### 2. Why use Misk when other frameworks exist?

Misk was not designed all at once on a whiteboard; it emerged as solutions from roughly 20-25 years of real-world production needs converged into a single shared architecture. Its only required dependencies are `CryptX` and `AmberDB`, and the core application layers are ready out of the box.

Key highlights:

- **Platform & Runtime Model:** Runs on Linux, macOS, and Windows; supports both CGI and PSGI under one contract. Moving from CGI to PSGI requires no controller changes.
- **Incremental Migration:** You can introduce Misk into legacy projects and migrate piece by piece without rewriting everything at once.
- **Layered Architecture:** Keeps public sites, admin panels, APIs, and CLI tools cleanly organized as a modular monolith.
- **Pure HTML Templates:** Executes no Perl code inside template files, keeping markup clean and respecting MVC boundaries.
- **Security by Default:** Validates inputs through `param()`, manages authentication workflows, distinguishes humans, bots, and mobile clients in the session layer, and enforces CSRF protection.
- **Built-in Server & Realtime Support:** `Misk::Server` runs single-process on Windows and prefork multi-process on Linux, with WebSocket, SSE, and EventHub/Room support.

### 3. What does Misk have that Mojolicious doesn't?

Modern web frameworks come with their own servers, routers, HTTP handlers, WebSocket support, and many other powerful features. Therefore, Misk's distinction is not simply having these tools, but in the problems it focuses on and how it addresses them.

Misk's key differentiators include:

- **Dual deployment environments:** Running the same application, without code changes, in both CGI and PSGI environments through a unified application contract.
- **Data and security integrity:** Data management integrated with AmberDB
- **Security approach:** Multi-layered security architecture: Auth, Crypt, Permission, Session, CSRF, bot/ban management and speed limits, Validator.
- **Secure templating:** A pure HTML-based template system that does not execute Perl code.
- **Built-in application types:** Defined structures for different application roles, including Site, Admin, API, Static, and CLI.
- **Centralized identity and access management:** Going beyond session management to centrally handle Authentication and Authorization.
- **Traffic management:** Detecting and classifying bots, throttling traffic when necessary, and mitigating DDoS attacks through rotation-based mechanisms.
- **Domain architecture:** Making `inside` / `outside` domain boundaries a built-in part of the architecture for developing modular monoliths.
- **Built-in application services:** Providing a wide range of ready-to-use components, including Wire, Validator, GUI, SEO, smart slug generation, Queue, Job, Cron, persistent queues, and job processing systems.

### 4. When will Misk be released?

There is no fixed date yet, though a release is planned in the near future.

### 5. There is already another framework called Misk. Are you aware?

Yes, Square develops a Kotlin framework named Misk. We originally chose "Misk & Amber" years ago as two complementary scents. Before the public open-source release, we plan to gather community feedback and finalize the naming to avoid confusion.

### 6. Can I use a single component (AmberDB, Template, etc.) standalone?

Most Misk components work together as a cohesive organism, though several lower-level engines have minimal coupling and can be used independently: `AmberDB`, `Misk::Util`, `Misk::Template`, `Misk::HTTP`, and `Misk::Server`.

### 7. Is Misk suitable for small projects?

Yes. Modules are lazy-loaded only when used, and inactive domains are never loaded. You can start a small site, API, or CLI tool with a single `app.cgi` or `app.psgi` entry point and add domains only as the project grows.

### 8. Why Perl in 2026?

Misk was not built to chase language trends; it builds on Perl's text-processing strength, decades of proven production stability, cross-platform reliability, and long-running existing systems. The goal is not to reinvent Perl, but to pair those strengths with a clean, low-dependency application architecture.

---

## Architecture, Modular Monolith & Lifecycle

### 9. How are monolith boundaries enforced?

Under Misk, you organize features into business domains (for example `Catalog`, `Member`, `Sales`, `Accounting`, `Supply`). One domain cannot reach directly into another domain's internals; it communicates through a defined boundary using two helpers: `inside` and `outside`.

```perl
$ctx->domain->inside("model/product");    # Inside a domain: accesses all internal layers (no domain prefix).
$ctx->domain->outside("catalog/product"); # Across domains: accesses only Action::* (public domain API) modules.
```

This keeps internal domain models private while allowing clean inter-domain calls.

### 10. How are request state and persistent state separated?

Misk separates the core into two layers:

- **`Misk::Core` (`$msk`):** The persistent process-level layer (site configuration and shared infrastructure).
- **`Misk::Apps` (`$ctx`):** The isolated per-request context.

`Core` boots once when the server starts; `Apps` is created per request and links to `Core`. At the end of each request, `reset_request()` clears `Apps`, while `Core` stays alive across requests in worker processes.

### 11. How do you prevent memory leaks and state bleeding in long-lived PSGI workers?

In addition to separating `Core ($msk)` from `Apps ($ctx)`, `reset_request()` runs automatically at the end of every request. It clears accumulated error/message objects, loaded module caches, and `Router`, `Session`, `Auth`, and `Domain` caches; closes open `AmberDB` file handles; and clears the active request pointer. Nothing from one request leaks into the next.

### 12. What happens to startup time and memory with dozens of domains?

Misk uses lazy-loading and profile filtering. At startup, only the small `Manifest` files of domains enabled in the active profile are read; inactive domains are ignored. `Model`, `Action`, and `View` classes are never bulk-loaded at boot. A class is loaded only when `inside()` or `outside()` actually calls it during a request, cached for that request, and cleared afterward. Even with 50 domains, a request only pays for the handful of classes it touches.

### 13. Why is CGI still supported?

For two practical reasons: **zero-friction setup** and **backward compatibility**. On shared hosting, older servers, or Apache on Windows, CGI is still the simplest deployment path. More importantly, if you maintain a 20-25 year old CGI application, you can migrate it incrementally into Misk without a risky rewrite. Because CGI and PSGI share the same contract, you can start on CGI today and switch to PSGI or `Misk::Server` tomorrow without changing application code.

### 14. Why not use Plack as the foundation?

Misk is compatible with the PSGI contract, so you can run your app behind Plack or Starman if you want. However, we chose not to require Plack and its middleware chain as a hard dependency, keeping the base install lighter and enabling `Misk::Server` to run out of the box across platforms including Windows.

---

## Server, Async & Scaling

### 15. Why did you build a custom server (`Misk::Server`)?

Relying on external PSGI servers conflicted with Misk's low-dependency philosophy and did not always work reliably on Windows development machines. `Misk::Server`'s OS abstraction layer was written to solve those issues and natively supports PSGI, WebSocket, and SSE. For CGI, Apache works well on Windows.

### 16. What async and realtime capabilities are built in?

WebSocket and SSE support does not mean the entire application runtime is asynchronous. Misk separates three distinct layers:

- **Non-blocking I/O loop:** `Misk::Server` manages persistent connections with its own non-blocking I/O loop.
- **Real-time messaging:** `WebSocket`, `SSE`, `EventHub`, and `Room` sit on top of that loop for live notifications, chat, and room-based pub/sub without external brokers.
- **Background job queue:** Long-running work uses a persistent disk- and lock-backed `Queue`/`Job`/`Worker`/`Cron` system and cross-domain async event triggers.

### 17. How is state shared across async workers?

In Linux production deployments, `Misk::Server` runs in prefork multi-process mode. Because worker processes are isolated, shared state is not kept in worker RAM; it is stored in `AmberDB` with file locking. `EventHub` event logs and active `Room` subscriber lists live in `AmberDB`, so a WebSocket or SSE message published on one worker reaches subscribers on every other worker. Sessions, bot/ban records, and job queues stay consistent the same way.

### 18. What are the scaling limits? Can it run across multiple servers?

Because `AmberDB` is an embedded engine, it is naturally single-node oriented. Every table and index lives in separate files, avoiding monolithic single-file limits and achieving high read speeds with RAM-disk layering. Its file- and object-based layout allows intra-server distribution, though there is no built-in multi-server network orchestration layer.

---

## Dependencies, AmberDB & Databases

### 19. What are Misk's dependencies?

Only two CPAN modules are required: `AmberDB` and `CryptX`. Beyond that, `Perl 5.16+` and the standard library are enough. Optional modules such as `Imager` (or `Image::Magick`) for image processing, `JSON::XS` for faster JSON, `XML::Parser` for XML, and `Spreadsheet::XLSX` / `Excel::Writer::XLSX` for Excel are supported when installed, without blocking core installation or runtime.

### 20. Why write your own core instead of assembling CPAN modules?

We are not dogmatic about zero dependencies: we already rely on mature CPAN modules like `CryptX`, `Imager`, `JSON::XS`, and Excel libraries where they excel. We deliberately kept the dependency chain short only in the core web stack (routing, templating, sessions, and HTTP), because deep dependency trees break easily across Perl upgrades and Windows/Linux environments. Keeping the core under our control ensures predictable, single-command installs years later.

### 21. Why does Misk depend on AmberDB?

`AmberDB` is what makes Misk's "install and run with zero external services" philosophy possible. Sessions, authentication/permission checks, server `EventHub`/`Room` state, and logs run directly on `AmberDB`. You get locked, persistent data access across both CGI and multi-process PSGI without deploying Redis, Memcached, or a separate database server.

### 22. Can I use Misk with my own SQL database instead of AmberDB?

Yes. Your application data (catalogs, orders, user tables, etc.) can live in MySQL, PostgreSQL, or SQLite via `DBI` inside your `Model` layer; Misk does not restrict that. Only Misk's internal mechanisms (sessions, bot/CSRF state, and server `EventHub` state) continue running quietly on `AmberDB`.

---

## Security & Template Engine

### 23. What security layers does Misk provide?

Instead of relying on a single gate, Misk uses defense in depth:

- Input validation: form and query parameters are filtered and validated through `param()`, with safe defaults for cookies and uploads.
- Session classification: incoming requests are automatically categorized as human, good bot, scraping gray bot, or bad bot; bad bots are blocked, gray bots throttled, and abusive IPs banned.
- Form and API protection: CSRF token generation/verification and POST rate limits (API, session, and anonymous tiers) run automatically.
- Cryptography: password hashing and token signing are handled by `CryptX`.

### 24. If the core manages security, can I add custom rules?

Yes. The core ships with safe defaults but is not a closed box. You can tune rate limits, session timeouts, CSRF exemptions, and bot thresholds via configuration. In code, you can inspect a request's bot classification from `Session`, ban an IP programmatically, or handle CSRF verification manually. You can also insert custom checks before `Router` or `Action` execution.

### 25. What are the advantages of `Misk::Template`? What about XSS and performance?

The biggest difference is that templates cannot contain Perl code or complex logic. Designers work strictly with pure HTML and comment directives, which preserves MVC discipline naturally.

- **Performance:** Instead of compiling templates into Perl code, Misk runs a lightweight text pass. Templates marked with `cache_this` stay in memory instead of being re-read from disk, and variables are cached for the render cycle.
- **XSS:** To allow slots and widgets to carry HTML blocks, the template engine does not auto-escape by default. Untrusted user input is sanitized and escaped in `param()` and the controller layer.

### 26. How is UTF-8 / Unicode handled?

All Misk modules run under `Misk::Pragma` with `utf8` and Perl 5.16 semantics. Lower-level modules that handle raw bytes (such as network sockets or file watchers) explicitly opt into `-bytes` mode. Text stays UTF-8 internally while preventing double-encoding at I/O and storage boundaries. On the `AmberDB` side, the Full-Text Search engine is designed to recognize accents and apostrophe suffixes across languages.

---

## Migration, Testing, Development & Community

### 27. What should I watch out for when migrating an existing CGI app to Misk?

Start by replacing direct `print()` and `exit()` calls with `$http->print()` and `$run->do_exit()`.

### 28. Are debugging, logging, and hot-reload supported?

During development, `Misk::Server`'s built-in file watcher (`Watcher`) automatically reloads the server when `.pm`, `.psgi`, or config files change. For logging, `Core` and `Apps` write errors and system events to daily-stamped files in a central log directory. You can also inspect and test both Misk apps and `AmberDB` records from the CLI.

### 29. Can I deploy Misk on cheap shared hosting (without root access)? Can it run behind Nginx or Apache?

Yes. Thanks to CGI support, Misk runs directly on shared hosting via `app.cgi` and `.htaccess` without root access or persistent daemon processes. On a VPS or dedicated server, you can run `Misk::Server` (PSGI) behind an Nginx or Apache reverse proxy.

### 30. What is the license model?

Misk is licensed under the **Artistic License 2.0**, the same license as Perl.

### 31. How do you maintain such a large project as a solo developer?

Maintenance cost is kept manageable through four principles: minimal external dependencies (`Perl 5.16+`, `CryptX`, `AmberDB`), clear architectural boundaries (`Core` / `Apps` / `inside` / `outside`), independently testable modules (66+ automated test files), and up-to-date Turkish/English documentation.

### 32. Has it been used in production? What about test coverage and Perl version support?

Yes, it is not just a concept. Misk and AmberDB evolved over roughly 20-25 years of production use, from e-commerce sites and news portals to B2B/B2C applications and accounting systems. It supports Perl 5.16+ on Linux, macOS, and Windows, and ships with 66+ test files covering the core, server, queues, and template engine.

### 33. What kind of community contributions are welcome?

First, feedback on naming and the modular monolith design is very valuable. After release, we welcome test coverage on diverse environments, documentation improvements, code reviews, and suggestions for adapters or plugins the community needs.

### 34. Does Misk support file uploads and media processing?

Yes. `Misk::HTTP::PSGI::Upload` and `Misk::Util::Validator` (`validate_file`) handle and validate uploads. `Misk::Service::Image` and `Misk::Web::Photo` provide resizing, thumbnails, watermarking, WebP conversion, and gallery/slot management (using `Image::Magick` or `Imager` when installed).

### 35. How does Misk handle email delivery?

`Misk::Service::Email` provides built-in SMTP and email dispatch, working in Pure-Perl or optionally via `MIME::Lite`.

### 36. Does Misk support internationalization and localization (i18n/l10n)?

Yes. Multilingual localization is powered by `AmberDB`'s built-in locale engine, complemented by locale-aware case folding, slugging, and search normalization helpers in `Misk::Util::String`.

### 37. How does Misk handle scheduled and recurring jobs?

`Misk::Core::Cron` (5-field cron syntax), Maildir-backed `Queue`/`Job`, isolated `Worker` types, and the `Daemon` supervisor handle background and recurring jobs directly inside `Misk::Core`.

---

## Responsibility Split: Misk, AmberDB, and CryptX

| Capability | Source |
| --- | --- |
| Domain boundaries (`inside`/`outside`), MVC | Misk |
| Shared CGI / PSGI application contract | Misk |
| `WebSocket` / `SSE` / `EventHub` / `Room` | Misk (`Misk::Server`) |
| Templating, SEO, GUI, `HTTP::Wire` | Misk |
| Storage, indexing, FTS, and Locale | AmberDB |
| Persistent job queue (`Queue`/`Job`/`Cron`) | Misk (Maildir) |
| Sessions, bot/ban state, and `EventHub` state | Misk + AmberDB |
| Cryptography (Argon2id, AES-256-GCM, HMAC) | Misk (powered by `CryptX`) |

---

## Where Should I Start?

1. Big picture: [Architecture & Complete Component Usage Map](EN.Misk-Framework_Architecture-and-Usage-Map.md)
2. Hands-on tutorial: [Example Application (Domain-Based Modular Monolith)](EN.Misk-Example-App_Guide.md)
3. Domain layout: [Modular Monolith Guide](EN.Misk-Modular-Monolith_Guide.md)
4. Quick lookup for `$ctx->...` paths: [OBJECT-MAP.md](../OBJECT-MAP.md)
5. Security model: [Security Architecture Guide](EN.Misk-Security-Architecture_Guide.md)
