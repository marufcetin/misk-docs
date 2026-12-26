# Misk API Application (`Misk::Apps::API`) User Guide

**Related Modules:** `Misk::Apps::API` (`lib/Misk/Apps/API.pm`), `Misk::Web::API` (`lib/Misk/Web/API.pm`)  
**Common Application Lifecycle:** [Misk Application Layer (`Misk::Apps`) Guide](EN.Misk-Apps_User-Guide.md)
**Date:** 2026-11-24

---

## Table of Contents
1. [Overview and Differences from the Common Architecture](#1-overview-and-differences-from-the-common-architecture)
2. [API Entry Points and URL Patterns](#2-api-entry-points-and-url-patterns)
3. [API Request Dispatch Flow (`dispatch('api')`)](#3-api-request-dispatch-flow-dispatchapi)
4. [Authentication: HS256 JWT and `api_login`](#4-authentication-hs256-jwt-and-api_login)
5. [Open Endpoints: Manifest `api_public` Declaration](#5-open-endpoints-manifest-api_public-declaration)
6. [Writing a Domain-Based API Module (`{Domain}::Controller::API{Mod}`)](#6-writing-a-domain-based-api-module-domaincontrollerapimod)
7. [Reading Input: Query/Form Parameters vs Raw JSON (`$http->content()`)](#7-reading-input-queryform-parameters-vs-raw-json-http-content)
8. [JSON Response Generation: `Misk::Apps::API` vs `Misk::Web::API`](#8-json-response-generation-miskappsapi-vs-miskwebapi)
9. [Core API Service (`/api/core/api/select`)](#9-core-api-service-apicoreapiselect)
10. [Client and Test Examples (CGI & PSGI)](#10-client-and-test-examples-cgi--psgi)
11. [Quick Reference (Cheat Sheet)](#11-quick-reference-cheat-sheet)

---

## 1. Overview and Differences from the Common Architecture

`Misk::Apps::API` is the JSON-based REST and microservice layer for Misk applications. It uses the common `Misk::Apps` infrastructure for front-controller initialization (`app.cgi` / `app.psgi`), role resolution (`resolve_role`), and request cleanup (`end_request`) (see [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md)).

Key differences from other roles:
- **No HTML Templates or Visitor Sessions:** Requests are treated as stateless; neither the template engine nor visitor cookies are required.
- **Secure by Default:** Bearer JWT verification is automatically enforced on all API actions unless explicitly marked as `api_public` in the manifest.
- **No CGI Timeout Restriction:** While `app.cgi` sets short CGI alarm timeouts for `site`/`static`, no automatic CGI `alarm()` is applied to the `api` role.

---

## 2. API Entry Points and URL Patterns

An API request is routed to the `api` role by `resolve_role()` in one of two ways:

1. **Clean URL (Apache `.htaccess` Rewrite or PSGI `PATH_INFO`):**
   - `/api/login` → Obtain a Bearer token (login with username + password)
   - `/api/{dom}/{mod}/{op}` → Domain API module action (e.g. `/api/software/license/activate`)
   - `/api/{dom}/{mod}/{op}/{id}` → API action with an ID parameter
   - `/api/core/api/{service}` → Core JSON service (e.g. `/api/core/api/select`)

2. **Direct Front-Controller Query Parameter (Raw Link):**
   In environments without rewrite rules or for direct `app.cgi` calls, **`role=api` must be explicitly specified**:
   ```
   https://yoursite.com/app.cgi?role=api&dom=software&mod=license&op=activate
   https://yoursite.com/app.cgi?role=api&mod=software&op=license_activate
   ```
   > [!WARNING]
   > Calling `app.cgi?mod=software&op=license_activate` without `?role=api` falls back to the `site` role and looks for a Site controller instead of an API module.

---

## 3. API Request Dispatch Flow (`dispatch('api')`)

`$ctx->dispatch()` (in the `api` role) executes the following decision tree in order:

```
Request (role = 'api')
  │
  ├─► 1. /api/core/api/<service> (is_core && subsystem eq 'api')
  │        └─► authenticate() [Mandatory JWT]
  │        └─► $ctx->web->api->$service($ctx->role, $ctx->web->param)
  │            (If not found, 404: "Core API service not found")
  │
  ├─► 2. /api/login (mod eq 'login')
  │        └─► Misk::Apps::API::api_login() [Issues JWT token]
  │
  └─► 3. Domain API Module
           ├─► Domain is resolved (dom or mod match; 404 if not found)
           ├─► Target class is determined:
           │     1) $manifest->{$dom}{controller}{api}{$mod}
           │     2) {Domain}::Controller::API{UcFirstMod} convention
           │     3) {Domain}::Controller::API{UcFirstDom} main class
           ├─► api_public check:
           │     $manifest->{$dom}{api_public}{"$mod/$op"} || $manifest->{$dom}{api_public}{$op}
           │     └─► If not public, Misk::Apps::API::authenticate() runs mandatorily
           └─► $ctx->run->call_action($apply_mod, $op)
               (If method does not exist, 404: "API action not found")
```

---

## 4. Authentication: HS256 JWT and `api_login`

### Secret Key (`api_secret.conf`)
`Misk::Apps::API` obtains the HS256 HMAC signing key in this priority order:
1. `config/api_secret.conf` (if missing, generated with a 64-character random hex CSPRNG key and written to disk with `0600` permissions).
2. If `config/` is read-only, a temporary SHA-256-based key is generated for that process (a persistent `api_secret.conf` file is recommended in production).

### Token Login: `/api/login` (`api_login`)
- **Accepted fields:** `user` (or `username`), `pass` (or `password`) - can be read from HTTP parameters or the JSON body.
- **Brute-Force Protection:** Enforces **5 failed attempts / 300-second lock** with the `api_login` prefix (`$ctx->sess->login_lock_check` / `login_lock_fail` / `login_lock_clear`); exceeding the threshold also adds the IP to the `.amberdb/session/<ip>.ban` blocklist.
- **Password Verification:** Verifies against the `user_account` table via `Misk::Auth` / `Misk::DB::AmberDB::Auth` using `Misk::Service::Crypt` (`verify_password` - Argon2id and legacy hash fallbacks); upon success, generates a JWT valid for `$ctx->{cfg}->{api_token_ttl} // 86400` seconds.
- **Success Response:**
  ```json
  {
    "status": "ok",
    "token": "<HS256_JWT>",
    "user": "admin",
    "name": "Full Name",
    "expires": 86400
  }
  ```

### Token Verification (`authenticate`)
`Misk::Apps::API::authenticate()`:
1. Reads `Authorization: Bearer <token>` from the request header; falls back to `$web->param('token')` if absent.
2. Verifies the HMAC-SHA256 signature and `exp` (expiration) field via `token_verify($token)` (`$ctx->auth->verify_jwt($token)`).
3. Returns an HTTP `401` JSON error and terminates the request (`api_error(401, ...)`) for invalid or expired tokens.
4. On valid token, populates `$ctx->{api}` with the `user` and `auth` fields from the JWT payload:
   ```perl
   $ctx->{api} = {
       statu     => 1,
       user      => $data->{user},
       authority => $data->{auth},
   };
   ```

---

## 5. Open Endpoints: Manifest `api_public` Declaration

By default, every API action requires a JWT. Endpoints that **do not require a token**-such as license verification, webhook ingestion, or public catalog queries-are declared under `api_public` in the domain's `Manifest.pm` file. Example manifest:

```perl
package Software::Manifest;
use Misk::Pragma;

sub manifest {
    return {
        controller => {
            api => {
                license => 'License',   # Suffix: resolves to Software::Controller::APILicense
            },
        },
        api_public => {
            'license/activate'   => 1,   # only /api/software/license/activate
            'license/verify'     => 1,   # only /api/software/license/verify
            # or action name globally: 'status' => 1
        },
    };
}
```

> [!CAUTION]
> `api_public` should only be used for genuinely public endpoints or endpoints that perform their own signature/license key verification. Management, write, and sensitive read endpoints must never be added to `api_public`.

---

## 6. Writing a Domain-Based API Module (`{Domain}::Controller::API{Mod}`)

API controller/service actions also expect no external arguments; inputs are read via `$ctx->http->content()` (raw JSON), `$ctx->web->param(...)`, and `$ctx->http->param(...)`, and responses are returned via `$ctx->api_ok(...)` / `$ctx->api_error(...)`:

```perl
package Software::Controller::APILicense;

use Misk::Pragma;
use Misk::Apps;
use Misk::Util::JSON qw(decode_json);

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

sub activate {
    my ($self) = @_;
    my $ctx = $self->{ctx} // Misk::Apps->instance();

    my $raw  = $ctx->http->content();
    my $body = ( $raw && $raw =~ /^\s*\{/ ) ? eval { decode_json($raw) } : {};
    return $ctx->api_error( 400, 'Invalid JSON body' ) if $@;

    my $license_key = $body->{license_key} // $ctx->http->param('license_key') // '';
    return $ctx->api_error( 400, 'license_key is required' ) unless $license_key;

    # Business logic and AmberDB record ...
    return $ctx->api_ok({
        status      => 'ok',
        activated   => 1,
        license_key => $license_key,
    });
}
```

---

## 7. Reading Input: Query/Form Parameters vs Raw JSON (`$http->content()`)

In Misk API actions, clients may send either form/query parameters or a raw `application/json` body:

| Data Source | Access Method | Notes |
|---|---|---|
| Core route parameters | `$ctx->web->param('id')` or `$ctx->web->{param}->{id}` | Passes allowlist and type validation |
| Dynamic query / form fields | `$ctx->http->param('license_key')` | Returns POST form and query string fields |
| Raw JSON / XML body | `$ctx->http->content()` | Compatible with CGI STDIN and PSGI (`psgi.input` / `POSTDATA` / `PUTDATA`) |
| HTTP request headers | `$ctx->http->header_in('Authorization')` or `$ctx->http->env->header('Authorization')` | For reading Bearer tokens or webhook signatures |

> [!TIP]
> For endpoints accepting both JSON (`Content-Type: application/json`) and `application/x-www-form-urlencoded`, parsing JSON first via `$ctx->http->content()` and falling back to `$ctx->http->param(...)` for missing fields is the most flexible pattern.

---

## 8. JSON Response Generation: `Misk::Apps::API` vs `Misk::Web::API`

Misk has two layers that produce JSON responses; their names differ and should not be confused:

### A. Application Level (`Misk::Apps::API`)
Called as exported functions or methods; writes the response and terminates the request (`do_exit()`):
- `api_ok(\%data)`: Outputs `%data` as JSON with HTTP `200`, `Content-Type: application/json; charset=utf-8`, and exits.
- `api_error($code, $message)`: Outputs `{ status => 'error', code => $code, message => $message }` with the given HTTP status code (`400`, `401`, `403`, `404`, `500`, etc.) and exits.

### B. Web Service Helpers (`Misk::Web::API` → `$ctx->web->api`)
An OOP helper object; used especially by `/core/api/*` services and Site/Admin AJAX endpoints:
- `$ctx->web->api->json_ok($data, $extra)`: Produces a standard enveloped JSON success output.
- `$ctx->web->api->json_error($message, $status)`: Produces a standard enveloped JSON error output.
- `$ctx->web->api->select($role, $params)`: Returns automatic search/listing results based on `select` definitions in the domain manifest.

> [!NOTE]
> `Misk::Apps::API` does **not** have global functions named `authenticate_api()`, `json_ok()`, or `json_error()`. The API authentication function is `authenticate()`, and the API output functions are `api_ok()` and `api_error()`.

---

## 9. Core API Service (`/api/core/api/select`)

The `/api/core/api/select` endpoint connects directly to the `Misk::Web::API->select($role, $params)` service:
- `dispatch('api')` first performs Bearer JWT verification via `Misk::Apps::API::authenticate()`.
- Then `$ctx->web->api->select('api', $ctx->web->param)` executes.
- Safely queries data sources under `select => { ... }` in the domain `Manifest.pm` that grant permission to `'api'` in `roles => ['api', ...]` (`by=find` or `by=list`).

---

## 10. Client and Test Examples (CGI & PSGI)

### Login and Protected Request with `curl`

```bash
# 1. Obtain Bearer Token
curl -s -X POST "https://yoursite.com/api/login" \
  -d "user=admin&pass=Password123"

# 2. Protected API Request with Bearer Token (with Rewrite)
curl -s -X POST "https://yoursite.com/api/software/license/check" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}'

# 3. Public (api_public) API Request - Directly via app.cgi
curl -s -X POST "https://yoursite.com/app.cgi?role=api&dom=software&mod=license&op=activate" \
  -H "Content-Type: application/json" \
  -d '{"license_key":"XXXX-YYYY-ZZZZ"}'
```

### Unit / Integration Test (PSGI Mock Environment)

```perl
use Misk::Apps;

my $env = {
    REQUEST_METHOD => 'POST',
    PATH_INFO      => '/api/software/license/activate',
    CONTENT_TYPE   => 'application/json',
    POSTDATA       => '{"license_key":"TEST-123"}',
};

my $role = Misk::Apps->resolve_role($env);   # 'api'
my $ctx  = Misk::Apps->new( role => $role, env => $env, http_mode => 'psgi' );
$ctx->dispatch();
my $res  = $ctx->http->finalize();           # [200, [...], [...]]
$ctx->end_request();
```

---

## 11. Quick Reference (Cheat Sheet)

| Symbol / Method | Module | Description |
|---|---|---|
| `Misk::Apps::API::authenticate()` | `Misk::Apps::API` | Verifies Bearer JWT / `token` parameter; `401` on failure |
| `Misk::Apps::API::api_login()` | `Misk::Apps::API` | Validates username + password (with `api_login` rate-limit) and returns JWT |
| `token_create($user, $auth)` | `Misk::Apps::API` | Generates an HS256-signed JWT (`$cfg->{api_token_ttl} // 86400`) |
| `token_verify($token)` | `Misk::Apps::API` | Verifies JWT signature and expiration; returns payload hashref |
| `api_ok(\%data)` | `Misk::Apps::API` | Outputs HTTP 200 JSON response and exits |
| `api_error($code, $msg)` | `Misk::Apps::API` | Outputs JSON error with the given HTTP status code and exits |
| `$ctx->http->content()` | `Misk::HTTP` | Reads the raw request body (JSON/XML) |
| `$ctx->web->api->json_ok(...)` | `Misk::Web::API` | OOP JSON success output |
| `$ctx->web->api->json_error(...)` | `Misk::Web::API` | OOP JSON error output |
| `$ctx->web->api->select(...)` | `Misk::Web::API` | Manifest-based search/select service (`/api/core/api/select`) |
