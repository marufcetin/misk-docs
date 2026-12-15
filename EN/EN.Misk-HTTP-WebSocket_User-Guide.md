# Misk::HTTP::WebSocket User Guide

`Misk::HTTP::WebSocket` is a **zero-CPAN-dependency**, RFC 6455-compliant bidirectional WebSocket layer on the Misk Framework. No separate `http_mode` or `app.ws` file is needed; all requests are handled through standard `app.psgi` via the `$http->websocket` accessor.

---

## 1. Architectural Boundaries and Modules

| Module | Responsibility |
|---|---|
| `Misk::HTTP::WebSocket` | Application-side upgrade negotiator (`$http->websocket`) and live connection object (`Misk::HTTP::WebSocket::Connection`) |
| `Misk::HTTP::WebSocket::Frame` | Socketless, 32-bit-safe (`unpack('NN')`) RFC 6455 frame codec, `Sec-WebSocket-Key` math, `-bytes` XOR masking, and UTF-8 validator |
| `Misk::Server::Driver::WebSocket` | Server-side pre-handshake validation, `Origin` CSWSH check, quota management, `101` handoff, and Ping/Pong/Timeout loop |

> **Scope Note:** `WebSocket` is only supported in `PSGI` (`Misk::Server`) mode; it is not supported in classic CGI (`app.cgi`) mode. For room-based multicasting and membership (`join`, `leave`, `leave_all`, `broadcast`, `members`), `Misk::Server::Room` can be used on top of `EventHub` (`t/server/13-room.t`).

---

## 2. Deferred `accept()` Lifecycle

While the PSGI application is running, the server has not yet sent the `101 Switching Protocols` response. This allows the application to perform authentication, session/JWT, and authorization checks first and return a normal `401`/`403` if needed.

```perl
# Inside app.psgi (or a controller action):
if ( $path_info eq '/ws' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $ws   = $http->websocket;

    if ( !$ws->is_upgrade_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('WebSocket upgrade required');
        return $http->finalize(400);
    }

    # If authentication fails, a normal HTTP 401 can be returned
    my $user = authenticate_user($env);
    if ( !$user ) {
        $http->header( -status => 401, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('Unauthorized');
        return $http->finalize(401);
    }

    # Optional: if the client proposed Sec-WebSocket-Protocol, select an app-specific subprotocol
    my $proto = $ws->has_protocol('example.v1') ? 'example.v1' : undef;

    $ws->accept(
        subprotocol => $proto,
        context     => {
            user_id   => $user->{id},
            tenant_id => $user->{tenant_id},
        },
        expires_at  => $user->{session_exp},
        on_reauth   => sub {
            my ($conn) = @_;
            # Returning 0 causes the server to close the connection with 1008 Policy Violation
            return 1;
        },
        on_upgrade  => sub {
            my ($conn) = @_;
            $conn->send_json({ event => 'connected', uid => $conn->context->{user_id} });

            $conn->on_json(sub {
                my ( $c, $msg ) = @_;
                # Message-scoped isolated AmberDB session ($c->adb)
                my @row = $c->adb->read_id( 'orders', $msg->{id} );
                $c->send_json({ ok => 1, found => scalar(@row) ? 1 : 0 });
            });
        },
    );

    return $http->finalize();
}
```

### Conflict Rule and Cookie Preservation
- `accept()` does not write directly to the socket; it records the intent and returns `[ 101, \@headers, [] ]` (`$http->finalize()` produces this automatically).
- `accept()` can be called at most **once** (a second call `croak`s).
- If `$http->print(...)`, `$http->redirect(...)`, or a non-`101` status code is produced after `accept()` is called, the conflict is caught and **`500 Internal Server Error`** is returned to the client.
- `Set-Cookie` headers added via `$http->cookie(...)` before `accept()` are preserved in the `101` response.
- Once the entire `101` response is written to the socket (`out_buf == 0`), the connection transitions to `UPGRADED`, `on_upgrade` is invoked, and any `leftover` WebSocket bytes attached to the handshake are processed immediately.

---

## 3. Critical Security: `reset_request()` Isolation and `$ws->adb`

In `app.psgi`, `%WORKER_CTX` reuses `$ctx`, `$http`, `$web`, and `$session` objects for each role across requests by resetting them with `reset_request()`. If long-lived WebSocket callbacks capture these objects, subsequent users' data could leak.

1. **Immutable Context (`$ws->context`):**
   - `accept( context => \%plain_data )` deep-copies only plain `SCALAR`, `ARRAY`, and `HASH` structures (and rejects circular references).
   - Passing blessed `$ctx`, `$http`, `$web`, `$session`, or `CODE`/`GLOB` into `context` causes `accept()` to **immediately `croak`**.
   - **Rule:** Inside `on_upgrade`, `on_json`, `on_text`, `on_binary`, and `on_close`, use only `$ws->context` and the stateless singleton `Misk::Core->instance()`. Long-running work should be offloaded to `Misk::Core::Queue` so it does not block the event loop or other connections' ping/keepalive flows; callbacks must remain short and non-blocking.
2. **Message-Scoped Database (`$ws->adb`):**
   - When `$conn->adb` is requested inside a callback, an isolated session is opened via `AmberDB->new( srv => $msk->adb )`.
   - When the callback completes or throws `die`, if there is an open transaction, **`transact_rollback()`** and **`close_all()`** are automatically executed so no file lock or unfinished transaction leaks into the next HTTP request.
   - On uncaught callback errors, `on_error` is triggered, **`1011 Internal Server Error`** is sent to the client, and the connection is closed.

---

## 4. `accept()` Options and Connection API

### `accept(%opts)` Parameters
- `on_upgrade => sub { my ($conn) = @_; ... }` *(required)*
- `context => \%plain_hash` *(recommended, plain data)*
- `subprotocol => $str` *(must be one of the tokens proposed by the client in `Sec-WebSocket-Protocol`; otherwise `500`)*
- `headers => [ ... ]` *(additional `101` headers; `Upgrade`, `Connection`, `Sec-WebSocket-*`, `Content-Length` cannot be overridden)*
- `expires_at => $epoch` *(automatically sends `1008 Policy Violation` upon expiration)*
- `on_reauth => sub { my ($conn) = @_; ... }` *(periodic authorization check; returning `0` closes with `1008`. Runs within message scope so `$conn->adb` and `$conn->context` are available)*
- `reauth_interval => $sec` *(default `60` s)*

### `Misk::HTTP::WebSocket::Connection` Methods

| Method | Description |
|---|---|
| `id`, `remote_addr`, `subprotocol`, `context`, `adb` | Connection ID, client IP, selected subprotocol, cloned context, and message-scoped `AmberDB` |
| `on_json($cb)` | `sub { my ($conn, $data) = @_; }` — Closes with `1007` on invalid JSON if `on_error` is not set |
| `on_text($cb)` | `sub { my ($conn, $text) = @_; }` — Decoded UTF-8 text message |
| `on_binary($cb)` | `sub { my ($conn, $bytes) = @_; }` — Raw octet binary message |
| `on_message($cb)` | `sub { my ($conn, $payload, $is_binary) = @_; }` — Invoked for both text and binary messages |
| `on_ping($cb)`, `on_pong($cb)` | Control frame notifications (the server automatically replies `PONG` to incoming `PING`) |
| `on_drain($cb)` | Triggered when `out_buf` drops below `write_low_water` |
| `on_error($cb)` | `sub { my ($conn, $err) = @_; }` |
| `on_close($cb)` | `sub { my ($conn, $code, $reason) = @_; }` — Guaranteed to be called exactly once in the connection lifetime |
| `send_text($str)` | Sends a UTF-8 text frame *(note: there is no `send()` method)* |
| `send_binary($bytes)` | Sends a raw binary frame |
| `send_json($ref)` | Serializes to JSON and sends as a text frame |
| `ping($payload)`, `pong($payload)` | Sends a control frame (`<= 125` bytes) |
| `close($code, $reason)` | Initiates close handshake (allowed codes: `1000..1003`, `1007..1014`, `3000..4999`; otherwise `croak`s) |
| `buffered_amount`, `is_writable` | Output buffer fullness and backpressure check |
| `is_open`, `is_closing`, `is_closed` | Session state helpers |

---

## 5. Protocol Hardening, CSWSH, and Quotas

- **Pre-Handshake Validation:** `GET` + `HTTP/1.1` is required; an upgrade request with `Content-Length > 0` or `Transfer-Encoding` returns `400`, missing `13` in `Sec-WebSocket-Version` returns `426` (`Sec-WebSocket-Version: 13`), and missing or invalid single 16-byte Base64 `Sec-WebSocket-Key` returns `400`. `Sec-WebSocket-Extensions` (`permessage-deflate`) is intentionally ignored and not echoed to prevent CRIME / memory attack surfaces.
- **Origin CSWSH Policy:**
  - `origin_policy => 'same_origin'` *(default)*: `Origin` is lowercased and `:80`/`:443` normalized, then must match `psgi.url_scheme` + `HTTP_HOST` (`403`). **Important:** When using `same_origin` behind a reverse proxy (Nginx/Apache), `trusted_proxies` + `X-Forwarded-Proto`/`Host` must be properly configured; otherwise an `https://` client will appear as `http://` to the backend and receive `403`.
  - `origin_policy => 'allowlist'`: Must match the `allowed_origins` list (`403`).
  - `Origin: null`: Rejected with `403` unless `any` is set. Missing `Origin` returns `403` by default (can be enabled with `ws_allow_missing_origin => 1`).
- **32-Bit-Safe Codec (`Frame.pm`):** Non-minimal `126`/`127` length encodings and 64-bit MSB=1 (`unpack('NN')`) are rejected with `1002`, exceeding `ws_max_message_size` (`1 MB`) or `ws_max_fragments` (`128`) is rejected with `1009` without waiting for the body, and malformed UTF-8 in multi-fragment messages is rejected **after reassembly** with `1007`.
- **Timeouts and Drain:** After upgrade, HTTP timers and `write_min_rate` are disabled; `ws_ping_interval` (`25s`), `ws_idle_timeout` (`60s`), `ws_close_timeout` (`5s`), and **`1001 Going Away`** during `graceful_stop()` take over.
- **Quotas:** `max_realtime_connections` (`max_connections / 2` -> `503`), `max_realtime_per_ip` (`32` -> `429`), and `max_realtime_per_user` (`6` -> `429`) prevent normal HTTP traffic from being starved (`max_realtime_per_user` is enforced only when `context->{user_id}` is provided; anonymous connections are governed only by `max_realtime_per_ip`).
- **Verification Tests:** `t/server/09-websocket-frame.t` (codec, `-bytes` lint, XOR, split UTF-8) and `t/server/10-websocket-server.t` (Origin, `426`, `context`/`adb` isolation, quotas, `1008`, `1001` drain).
