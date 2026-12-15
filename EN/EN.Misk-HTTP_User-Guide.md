# Misk::HTTP User Guide

**Module:** `Misk::HTTP` (`lib/Misk/HTTP.pm`)  
**Access:** `$ctx->http`  
**Submodule Guides:** [CGI & PSGI Adapters](EN.Misk-HTTP-CGI-PSGI_User-Guide.md) | [Helper Modules (Client, Cookie, Env, Exit, Util)](EN.Misk-HTTP-Helper-Modules_User-Guide.md) | [Wire](EN.Misk-HTTP-Wire_User-Guide.md) | [SSE](EN.Misk-HTTP-SSE_User-Guide.md) | [WebSocket](EN.Misk-HTTP-WebSocket_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Overview and Architectural Role

`Misk::HTTP` is the low-level **HTTP Gateway & Bridge** layer of the Misk framework. It completely decouples application controllers from the underlying transport protocol (Apache/CGI or Starman/Plack/PSGI).

* Instead of calling Perl `print` or reading `%ENV` directly, controllers use the `$http->header()`, `$http->print()`, `$http->param()`, `$http->cookie()`, and `$http->finalize()` interface.
* Depending on the request mode (`http_mode`: `'cgi'` or `'psgi'`), `Misk::HTTP` runs `Misk::HTTP::CGI` or `Misk::HTTP::PSGI` under the hood and provides single-point access to subsystems (`wire`, `sse`, `websocket`, `client`, `cookie`, `env`, `util`).

```text
                        ┌──────────────┐
                        │  Misk::HTTP  │
                        └──────┬───────┘
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
  Transport Engines     Protocol & Fragments   Request / Exit / Tools
  • Misk::HTTP::CGI     • Wire (HTMX/Unpoly)   • Misk::HTTP::Env
  • Misk::HTTP::PSGI    • SSE                  • Misk::HTTP::Cookie
    ├─ Request          • WebSocket            • Misk::HTTP::Client
    ├─ Response                                • Misk::HTTP::Exit
    ├─ Static                                  • Misk::HTTP::Util
    └─ Upload
```

---

## 2. Initialization and Transport Modes

```perl
use Misk::HTTP;

# 1. CGI mode
my $http = Misk::HTTP->new( http_mode => 'cgi' );
# or short form:
my $http = Misk::HTTP->new('cgi');

# 2. PSGI mode (http_mode automatically becomes 'psgi' when env is provided)
my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
```

### Constructor Options (`new`)

| Option | Default | Description |
|---|---|---|
| `http_mode` | `'cgi'` (or `'psgi'` if `env` / `MISK_MODE=psgi` / `PLACK_ENV` is present) | Runtime mode (`'cgi'` \| `'psgi'`) |
| `env` | `\%ENV` | PSGI `$env` or test environment hashref |
| `disable_uploads` | `0` | Flag to disable CGI/PSGI file uploads |
| `post_max` | `32 * 1024 * 1024` (32 MB) | Maximum allowed POST body size |
| `param_utf8` | `1` | Parameter UTF-8 decoding in CGI mode |
| `cfg` | - | External config hashref |

### Mode and Engine Access

| Method | Return Value | Description |
|---|---|---|
| `http_mode()` | `'cgi'` \| `'psgi'` \| `'cli'` | Returns the active HTTP runtime mode *(note: there is no `mode` method)* |
| `engine()` | `CGI` or `PSGI` object | Returns the active underlying protocol engine |
| `cgi()` | `Misk::HTTP::CGI` \| `undef` | Returns the active engine only in CGI mode |
| `psgi()` | `Misk::HTTP::PSGI` \| `undef` | Returns the active engine only in PSGI mode |
| `reset(%opts)` | `$self` | Resets request buffers and sub-driver caches in persistent PSGI workers |
| `to_app()` | Coderef | Converts the underlying PSGI response into a PSGI application |

---

## 3. Reading Input: Parameters, JSON, and File Uploads

`Misk::HTTP` can read both URL query string / form bodies and `application/json` (or bodies starting with `{`/`[`) through a single `param()` interface.

| Method | Signature | Description |
|---|---|---|
| `param` | `$http->param([$name])` | Returns all raw keys (form + JSON body) if no name is given. If a name is given, returns the raw value (or `''` if absent) |
| `multi_param` | `$http->multi_param([$name])` | Returns all values as a list for multi-select fields |
| `url_param` | `$http->url_param($name)` | Reads only `QUERY_STRING` parameters |
| `delete_param` | `$http->delete_param($name)` | Deletes the specified parameter from the underlying engine |
| `delete_all` | `$http->delete_all()` | Clears parameters and HTTP response buffers |
| `content` | `$http->content()` | Returns the raw HTTP request body |
| `json` | `$http->json()` | Parses the JSON request body and returns a hashref/arrayref (or `undef`) |
| `upload` | `$http->upload($field, [$save_path, ...])` | Returns the uploaded file handle or saves it to `$save_path` |
| `upload_filename` | `$http->upload_filename($field)` | Returns the original uploaded filename |
| `upload_info` | `$http->upload_info($field, 'mime'\|'size')` | Returns the MIME type or file size |

> **Validation Rules:** Parameter and uploaded file validation is performed through the [Web Layer](EN.Misk-Web_User-Guide.md) (`$web->param($name, \%rule)`) and the [Validator Guide](EN.Misk-Util-Validator_User-Guide.md) (`Misk::Util::Validator`) rather than the raw HTTP transport.

---

## 4. Generating Output: Headers, Buffers, and Finalization

| Method | Signature | Description |
|---|---|---|
| `header` | `$http->header( -type => 'text/html', -charset => 'UTF-8', -status => 200 )` | Merges the header buffer across consecutive calls (`-status`, `-type`, `-cookie`, `-attachment`, etc.); sends immediately in CGI or sets response headers in PSGI |
| `redirect` | `$http->redirect($url, [@args])` | Resets the body buffer and applies a 302 redirect |
| `print` / `say` / `echo` | `$http->print(@content)` | In CGI, sends headers if not yet sent and prints to `STDOUT`; in PSGI, appends to the UTF-8-compatible `_body_buffer` |
| `finalize` | `$http->finalize([$status])` | Returns `1` in `cli` mode, prints the body and returns `1` in `cgi` mode, and returns `[ $status, \@headers, \@body ]` in `psgi` mode. Performs conflict checks on active `WebSocket` (`101`) and `SSE` (`200`) streams |
| `get_body` / `clear_body` | `$http->get_body()` | Reads or resets the PSGI body buffer |
| `get_head` / `clear_head` | `$http->get_head()` | Reads or resets the header buffer |

---

## 5. Environment Info, Request Headers, and Cookies

* **Environment Proxy Methods (`Misk::HTTP::Env`):** `env([$key])`, `method()`, `script_name()`, `path_info()`, `protocol()`, `query_string()`, `request_uri()`, `server_name()`, `server_port()`, `user_agent()`, `referer()`, `content_type()`, `content_length()`, `remote_user()`, `remote_addr()`, `remote_host()`, `secure()`, `document_root()`, `auth_type()`.
* **Request Header and Format Detection:**
  * `header_in($name)` / `http_header($name)` — Reads an incoming HTTP header (`$http->env->header($name)`).
  * `is_json()` — Returns `1` if `Accept` or `Content-Type` contains `json`.
  * `is_partial()` — Returns `1` if `wire->is_partial` is true or `X-Requested-With: XMLHttpRequest` is present.
* **Cookies (`cookie`):**
  * Read: `my $sid = $http->cookie('site_sess_id');`
  * Write: `$http->cookie( -name => 'token', -value => $val, -httponly => 1, -samesite => 'Lax' );`
* **URL Encoding:** `url_encode($str)` (`escape`) and `url_decode($str)` (`unescape`).

---

## 6. Submodule Map and References

Subcomponents are accessed via `$http->get($name, @args)` or direct shortcut methods:

| Submodule | Access Shortcut | Scope and Guide |
|---|---|---|
| `Misk::HTTP::CGI` & `Misk::HTTP::PSGI` | `$http->cgi` / `$http->psgi` | CGI & PSGI engines, `Request`, `Response`, `Static`, `Upload` → [CGI & PSGI Guide](EN.Misk-HTTP-CGI-PSGI_User-Guide.md) |
| `Misk::HTTP::Client` | `$http->client(%opts)` | Cookie-jar-enabled HTTP client → [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md) |
| `Misk::HTTP::Cookie` | `$http->get('cookie', ...)` | RFC-compliant cookie parser/generator → [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md) |
| `Misk::HTTP::Env` | `$http->env` | CGI/PSGI environment abstraction → [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md) |
| `Misk::HTTP::Exit` | `$ctx->run->do_exit(...)` | PSGI-safe early exit carrier → [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md) |
| `Misk::HTTP::Util` | `$http->util` | `escape`, `unescape`, `expires`, `rearrange`, `unescapeHTML` → [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md) |
| `Misk::HTTP::Wire` | `$http->wire` | HTMX / Unpoly / Standard partial responses → [Wire Guide](EN.Misk-HTTP-Wire_User-Guide.md) |
| `Misk::HTTP::SSE` | `$http->sse` | Server-Sent Events streaming → [SSE Guide](EN.Misk-HTTP-SSE_User-Guide.md) |
| `Misk::HTTP::WebSocket` | `$http->websocket` | RFC 6455 WebSocket handshake/framing → [WebSocket Guide](EN.Misk-HTTP-WebSocket_User-Guide.md) |
