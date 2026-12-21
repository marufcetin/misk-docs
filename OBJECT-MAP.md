# Misk Framework - Object Tree & Documentation Map

Quick reference mapping every Misk class (`lib/Misk/*.pm`) to its lazy-load object path (`$ctx->...` / `$msk->...`) and its English & Turkish guides.

> In controllers, services, and domain modules, prefer the **Object Path** (`$ctx->...`) instead of instantiating classes manually.

---

## 1. Core & Application Context (`$msk` & `$ctx`)

| Object Path | Backing Class | EN Guide | TR Guide |
|---|---|---|---|
| `$msk` (`Misk::Core->instance`) | `Misk::Core` | [EN](EN/EN.Misk-Core_User-Guide.md) | [TR](TR/TR.Misk-Core_Kullanim-Rehberi.md) |
| `$ctx` (`Misk::Apps->new(...)`) | `Misk::Apps` | [EN](EN/EN.Misk-Apps_User-Guide.md) | [TR](TR/TR.Misk-Apps_Kullanim-Rehberi.md) |
| `$ctx->run` / `$msk->run` | `Misk::Core::Runtime` / `Misk::Apps::Runtime` | [EN](EN/EN.Misk-Core-Runtime_User-Guide.md) | [TR](TR/TR.Misk-Core-Runtime_Kullanim-Rehberi.md) |
| `$ctx->rtr` / `$msk->rtr` | `Misk::Core::Router` | [EN](EN/EN.Misk-Core-Routing_System.md) | [TR](TR/TR.Misk-Core-Routing_Sistem.md) |
| `$ctx->domain` / `$msk->domain` | `Misk::Core::Domain` | [EN](EN/EN.Misk-Modular-Monolith_Guide.md) | [TR](TR/TR.Misk-Moduler-Monolit_Rehberi.md) |
| `$ctx->log` / `$msk->log` | `Misk::Core::Log` | [EN](EN/EN.Misk-Core-Message-Log_User-Guide.md) | [TR](TR/TR.Misk-Core-Message-Log_Kullanim-Rehberi.md) |
| `$ctx->msg` | `Misk::Core::Message` | [EN](EN/EN.Misk-Core-Message-Log_User-Guide.md) | [TR](TR/TR.Misk-Core-Message-Log_Kullanim-Rehberi.md) |
| `$ctx->event` / `$msk->event` | `Misk::Core::Event` | [EN](EN/EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md) | [TR](TR/TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md) |
| `$msk->queue` / `$msk->daemon` | `Misk::Core::Queue` / `Daemon` / `Worker` / `Cron` | [EN](EN/EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md) | [TR](TR/TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md) |

---

## 2. Web, HTTP, Template & CLI

| Object Path | Backing Class | EN Guide | TR Guide |
|---|---|---|---|
| `$ctx->web` | `Misk::Web` | [EN](EN/EN.Misk-Web_User-Guide.md) | [TR](TR/TR.Misk-Web_Kullanim-Rehberi.md) |
| `$ctx->web->api` | `Misk::Web::API` | [EN](EN/EN.Misk-Web_User-Guide.md) | [TR](TR/TR.Misk-Web_Kullanim-Rehberi.md) |
| `$ctx->web->gui` / `$ctx->gui` | `Misk::Web::GUI` | [EN](EN/EN.Misk-Web-GUI_Interface.md) | [TR](TR/TR.Misk-Web-GUI_Interface.md) |
| `$ctx->web->image` | `Misk::Web::Image` | [EN](EN/EN.Misk-Web-Image_User-Guide.md) | [TR](TR/TR.Misk-Web-Image_Kullanim-Rehberi.md) |
| `$ctx->web->seo` | `Misk::Web::SEO` | [EN](EN/EN.Misk-Web-SEO_User-Guide.md) | [TR](TR/TR.Misk-Web-SEO_Kullanim-Rehberi.md) |
| `$ctx->http` / `$ctx->web->http` | `Misk::HTTP` | [EN](EN/EN.Misk-HTTP_User-Guide.md) | [TR](TR/TR.Misk-HTTP_Kullanım-Rehberi.md) |
| `$ctx->http->wire` | `Misk::HTTP::Wire` | [EN](EN/EN.Misk-HTTP-Wire_User-Guide.md) | [TR](TR/TR.Misk-HTTP-Wire_Kullanim-Rehberi.md) |
| `$ctx->http->websocket` | `Misk::HTTP::WebSocket` | [EN](EN/EN.Misk-HTTP-WebSocket_User-Guide.md) | [TR](TR/TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md) |
| `$ctx->http->sse` | `Misk::HTTP::SSE` | [EN](EN/EN.Misk-HTTP-SSE_User-Guide.md) | [TR](TR/TR.Misk-HTTP-SSE_Kullanim-Rehberi.md) |
| `$ctx->http->client` / `$ctx->http->util` | `Misk::HTTP::Client` / `Util` / `Cookie` / `Env` | [EN](EN/EN.Misk-HTTP-Helper-Modules_User-Guide.md) | [TR](TR/TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) |
| `$ctx->tpl` | `Misk::Template` (+ `Slot`) | [EN](EN/EN.Misk-Template_User-Guide.md) | [TR](TR/TR.Misk-Template_Kullanim-Rehberi.md) |
| `$ctx->cli` | `Misk::CLI` (`Args`, `Console`, `GUI`) | [EN](EN/EN.Misk-CLI_User-Guide.md) | [TR](TR/TR.Misk-CLI_Kullanim-Rehberi.md) |

---

## 3. Auth, Session & Database

| Object Path | Backing Class | EN Guide | TR Guide |
|---|---|---|---|
| `$ctx->auth` | `Misk::Auth` | [EN](EN/EN.Misk-Auth_User-Guide.md) | [TR](TR/TR.Misk-Auth_Kullanim-Rehberi.md) |
| `$ctx->auth->db($role)` | `Misk::DB::AmberDB::Auth` | [EN](EN/EN.Misk-DB_User-Guide.md) | [TR](TR/TR.Misk-DB_Kullanim-Rehberi.md) |
| `$ctx->sess` / `$ctx->web->sess` | `Misk::Session` | [EN](EN/EN.Misk-Session_User-Guide.md) | [TR](TR/TR.Misk-Session_Kullanim-Rehberi.md) |
| `$ctx->adb` / `$msk->adb` | `AmberDB` | [EN](EN/EN.Misk-DB_User-Guide.md) | [TR](TR/TR.Misk-DB_Kullanim-Rehberi.md) |

---

## 4. Services (`$ctx->service->...` / `$msk->service->...`)

| Object Path | Shortcut | Backing Class | EN Guide | TR Guide |
|---|---|---|---|---|
| `$ctx->service->crypt` | `$ctx->crypt` | `Misk::Service::Crypt` | [EN](EN/EN.Misk-Service_User-Guide.md) | [TR](TR/TR.Misk-Service_Kullanim-Rehberi.md) |
| `$ctx->service->token` | `$ctx->token` | `Misk::Service::Token` | [EN](EN/EN.Misk-Service_User-Guide.md) | [TR](TR/TR.Misk-Service_Kullanim-Rehberi.md) |
| `$ctx->service->email` | - | `Misk::Service::Email` | [EN](EN/EN.Misk-Service-Email-SMTP.md) | [TR](TR/TR.Misk-Service-Email-SMTP.md) |
| `$ctx->service->image` | - | `Misk::Service::Image` | [EN](EN/EN.Misk-Service_User-Guide.md) | [TR](TR/TR.Misk-Service_Kullanim-Rehberi.md) |
| `$ctx->service->captcha` | - | `Misk::Service::Captcha` | [EN](EN/EN.Misk-Service_User-Guide.md) | [TR](TR/TR.Misk-Service_Kullanim-Rehberi.md) |

---

## 5. Utilities (`$ctx->util->...` / `$msk->util->...`)

| Object Path | Shortcut | Backing Class | EN Guide | TR Guide |
|---|---|---|---|---|
| `$ctx->util->validator` / `$ctx->web->validator` | - | `Misk::Util::Validator` | [EN](EN/EN.Misk-Util-Validator_User-Guide.md) | [TR](TR/TR.Misk-Util-Validator_Kullanim-Rehberi.md) |
| `$ctx->util->math` | `$ctx->math` | `Misk::Util::Math` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->json` | - | `Misk::Util::JSON` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->hash` | - | `Misk::Util::Hash` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->string` | - | `Misk::Util::String` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->html` | - | `Misk::Util::HTML` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->markdown` | - | `Misk::Util::Markdown` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->random` | - | `Misk::Util::Random` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->file` | - | `Misk::Util::File` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->excel` | - | `Misk::Util::Excel` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->xml` | - | `Misk::Util::XML` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->os` | - | `Misk::Util::OS` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->storage` | - | `Misk::Util::Storage` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
| `$ctx->util->barcode` | - | `Misk::Util::Barcode` | [EN](EN/EN.Misk-Util_User-Guide.md) | [TR](TR/TR.Misk-Util_Kullanim-Rehberi.md) |
