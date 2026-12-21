# Misk::HTTP::SSE (Server-Sent Events) User Guide

`Misk::HTTP::SSE` provides unidirectional (server-to-client) real-time event streaming compatible with browsers' native `EventSource` API. No separate `http_mode` or `app.sse` entry point is needed; the same `$http->sse` interface is used for persistent non-blocking streams on `app.psgi` and short-lived progress streams on `app.cgi`.

---

## 1. WebSocket or SSE?

| Criterion | WebSocket (`$http->websocket`) | SSE (`$http->sse`) |
|---|---|---|
| Direction | Bidirectional (client <-> server) | Unidirectional (server -> client) |
| Transport | `101 Switching Protocols` + binary/text frames | Standard HTTP `200 OK` (`text/event-stream`) |
| Auto Reconnect | Application implements it | Browser `EventSource` (`retry:` + `Last-Event-ID`) handles it automatically |
| CGI (`app.cgi`) Support | No | Yes, for short-lived progress streams |
| Ideal Use Cases | Chat, live games/editors, bidirectional RPC | Order/job status, live notifications, bulk transfer progress |

---

## 2. PSGI (`app.psgi`) Usage

```perl
if ( $path_info eq '/sse' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $sse  = $http->sse;

    if ( !$sse->is_sse_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('Accept: text/event-stream required');
        return $http->finalize(400);
    }

    my $user = authenticate_user($env);
    return $http->finalize(401) unless $user;

    $sse->accept(
        context  => { user_id => $user->{id} },
        channels => [ "orders:$user->{id}" ],
        retry    => 3000,
        on_open  => sub {
            my ($conn) = @_;
            $conn->send_json(
                { status => 'connected', last_id => $conn->last_event_id },
                event => 'hello',
            );

            # Optional periodic status poller (runs in PSGI mode)
            $conn->every( 2.0, sub {
                my ($c) = @_;
                my $uid = $c->context->{user_id};
                # Heavy work is done in Queue/worker, not here; only status is read here
                my @row = $c->adb->read_id( 'job_status', $uid );
                $c->send_json({ progress => $row[1] // 100 }, event => 'progress') if @row;
            });
        },
    );

    return $http->finalize();
}
```

### Publishing Events from Another Request (`publish`)

```perl
# From any HTTP/API/Queue request within the same worker:
$http->sse->publish( "orders:$user_id", 'updated', $order_id );
```

> **Thin Event Principle:** `EventHub` event records intentionally carry only `channel`, `type`, and `ref_id` fields; large or sensitive data is never written to the event log. When the client receives a notification, it fetches details from an authorized API.

---

## 3. Short-Lived CGI (`app.cgi`) SSE Usage

Holding persistent connections in shared hosting or Apache CGI environments is not suitable (`Misk::Core->boot` is expensive per process). However, for **short-lived** streams such as exports or batch operations, the same API under `http_mode => 'cgi'` automatically operates in `STDOUT` autoflush mode (`Misk::HTTP::SSE::CGIConnection`):

```perl
# Inside app.cgi:
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    require Misk::HTTP;
    my $http = Misk::HTTP->new( http_mode => 'cgi' );
    my $sse  = $http->sse;
    exit 0 unless $sse->is_sse_request;

    $sse->accept(
        context => { mode => 'cgi' },
        retry   => 3000,
        on_open => sub {
            my ($conn) = @_;
            $conn->send_json( { step => 1, msg => 'Started' }, event => 'progress' );
            # ... short step ...
            $conn->send_json( { status => 'ok' }, event => 'done' );
            $conn->close();
        },
    );
    exit 0;
}
```

- When a CGI SSE stream starts, `alarm(0)` clears the site role's 15-second timeout.
- The persistent `$conn->every(...)` timer is not supported in CGI mode (calling it throws a clear error pointing to `Misk::Server` PSGI mode).

---

## 4. `EventHub`, `Last-Event-ID`, and `Prefork` Boundary

- **`Misk::Server::EventHub`:** Reads new events using **one `Loop` timer per worker** (`event_poll_interval`, default `0.5s`) rather than per connection, and dispatches only to local subscribers of the relevant channel.
- **`Last-Event-ID` Replay & `resync`:**
  - When a client disconnects and reconnects with the `Last-Event-ID` header, missed events (even over 500, as long as they are within the retention window) are delivered in order.
  - If `Last-Event-ID` is outside the retention window or ahead of/from an older generation of the log due to a server restart, the server explicitly sends **`event: resync\ndata: {}\n\n`** instead of silently skipping.
- **`Daemon` vs `Prefork` Boundary and `AmberDB` Tiers (`R3` / `R2` / `R4`):**
  - The default event log (`Misk::Server::EventHub::Memory`) is an in-process ring buffer (`ring_size = 1000`). On a single-process `Daemon` (or dedicated `-p 5001` service), it reaches all subscribers directly.
  - Under multi-worker (`Prefork`), to broadcast from Worker A to Worker B without installing an external program like Redis, **`Misk::DB::AmberDB::Server`** (`Misk::DB->new(...)->server`) is used (`event_log => { dbase_dir => "$APP_DIR/.amberdb", tier => 'R3' }`):
    - **`R3` (`tier => 'R3'`, recommended default):** Pure RAM-disk (`/dev/shm` / `R:`), requires no additional sync daemon. Ideal for volatile Redis-style events such as *"currently typing"*, *"live session count"*, or *"instant notification signal"*.
    - **`R2` (`tier => 'R2'`):** RAM + disk mirrored tier; preserves `Last-Event-ID` replay continuity even across server restarts.
    - **`R4` (`tier => 'R4'`, optional - very high traffic):** Transfers writes from RAM to disk in the background (`write_behind`). **Mandatory condition:** If `R4` is used, the AmberDB sync daemon must be configured as a continuously running system service (`systemd`, etc.); otherwise buffered events will not be flushed to disk.
  - *(Note: `EventHub` carries only `channel + type + ref_id` signals; transactional data such as orders, payments, and accounting is always written to a transactional DB.)*

---

## 5. API Reference and Security Rules

### `accept(%opts)` Parameters
- `on_open => sub { my ($conn) = @_; ... }` *(required)*
- `context => \%plain_hash` *(same `reset_request()` isolation as WebSocket; `blessed` and circular refs `croak`)*
- `channels => \@channels` *(list of channels to subscribe to; `[A-Za-z0-9_:./-]{1,128}`)*
- `retry => $ms` *(`100..600000` ms)*
- `headers => [ ... ]` *(additional headers; `Content-Type`, `Cache-Control`, `Connection`, `Transfer-Encoding` cannot be modified)*
- `expires_at => $epoch` *(cleanly closes the stream upon expiration)*

### `Misk::HTTP::SSE::Connection` Methods

| Method | Description |
|---|---|
| `send($data, event => $e, id => $id, retry => $ms)` | Splits multiline data on `\r\n|\r|\n` into `data:` lines; `croak`s if `event`/`id` contains `CR`/`LF`/`NUL` |
| `send_json($ref, %opts)` | Serializes data to JSON and sends via `send()` |
| `comment($text)` | Sends a `: $text\n\n` keepalive/comment line |
| `retry($ms)` | Updates the client reconnection interval |
| `every($sec, $cb)` / `cancel_every($tid)` | Adds/cancels a stream-bound periodic timer (PSGI) |
| `publish($channel, $type, $ref_id)` | Publishes a thin event via the Hub |
| `adb` / `context` / `last_event_id` / `channels` | Message-scoped `AmberDB` (auto rollback/close) and read-only context |
| `on_close($cb)` / `on_error($cb)` / `close()` | Lifecycle callbacks and chunked termination (`0\r\n\r\n`) |

### Automatic Headers, Keepalive, and Graceful Shutdown
- The server automatically adds `Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache, no-transform`, and `X-Accel-Buffering: no`.
- `sse_keepalive_interval` (`15s`) is kept below the default `write_idle_timeout` (`30s`), and `write_min_rate` is disabled.
- Socket read watching (`watch_read`) remains enabled so that when a client closes the connection (`FIN`), the slot is freed immediately without waiting for the next write.
- During `graceful_stop()`, a jittered `retry:` between `3000..5000 ms` is written to all open SSE streams to prevent a reconnection storm, and the streams are cleanly closed.
- Quotas (`max_realtime_connections`, `max_realtime_per_ip`, `max_realtime_per_user`) are shared with WebSocket.
