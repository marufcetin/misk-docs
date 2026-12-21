# Misk::Server User Guide

`Misk::Server` is a **zero-CPAN-dependency** (running on `Perl 5.016000+` core modules), cross-platform (Windows development + Linux production) HTTP/1.1, PSGI 1.1, WebSocket, and Server-Sent Events (SSE) application server for the Misk Framework.

---

## 1. Architecture and Module Map

| Module | Responsibility |
|---|---|
| `Misk::Server` | Top-level launcher and `misk server` CLI interface |
| `Misk::Util::OS` | 3-tier OS detection (`win32`, `msys`, `unix`), `CLOCK_MONOTONIC`, non-blocking socket setup, `socketpair`/dual-pipe IPC, and shared `flock` PID locking |
| `Misk::Server::Buffer` | `256 KB` RAM -> `File::Temp` disk-spillover, quota-tracked, seekable buffer for `psgi.input` |
| `Misk::Server::Loop` | `IO::Select` + `fileno`/`refaddr` FD-reuse-safe reactor and monotonic timer loop (`EBADF`-safe) |
| `Misk::Server::Util::Proxy` | Right-to-left binary `inet_pton` CIDR `X-Forwarded-For` resolver, `X-Forwarded-Proto/Host/Port`, and `allowed_hosts` validator |
| `Misk::Server::HTTP1` | Socketless RFC 9110/9112 HTTP/1.1 parser and response framer (`CL+TE`, `obs-fold`, chunked, `%XX` security rules) |
| `Misk::Server::Connection` | Connection state machine, separate header/body/keepalive/write timers, backpressure, and post-flush `101` upgrade handoff |
| `Misk::Server::Driver::PSGI` | PSGI 1.1 driver (`ARRAY`, blessed `getline`/`read` object, native `GLOB`, delayed/streaming `$writer`) |
| `Misk::Server::Driver::WebSocket` | RFC 6455 upgrade, Origin CSWSH policy, Ping/Pong, and session driver |
| `Misk::Server::Driver::SSE` | `text/event-stream` chunked streaming driver |
| `Misk::Server::EventHub` | Single-timer-per-worker narrow-event (`channel/type/ref_id`) dispatcher and `Last-Event-ID` replay engine |
| `Misk::Server::Room` | Thin `EventHub`-backed room abstraction (`join`/`leave`/`broadcast`/presence) for WebSocket and SSE connections |
| `Misk::DB::AmberDB::Server` | `AmberDB` (`R2`/`R3`/`R4`) adapter for cross-worker event sharing in `Prefork` and `Room` presence (`Misk::DB->new(...)->server`) |
| `Misk::Server::Daemon` | Single-process non-blocking server (default on Windows/MSYS2 and for dedicated Linux `-p 5001` services) |
| `Misk::Server::Watcher` | Cross-platform development auto-reloader (`--watch` / `-w`) |
| `Misk::Server::Prefork` | Linux production multi-worker supervisor (`flock` PID lock, `idle`/`busy` heartbeat, `SIGHUP`/`server.epoch` zero-downtime reload) |

> **Raw Octet Safety (`Misk::Pragma qw(-bytes)`):** All `Misk::Server::*` modules run in `-bytes` mode, which disables `unicode_strings` and `bitwise` features as well as the `utf8` source flag. This prevents bytes like `\xA0` (NBSP) or `\x85` (NEL) from matching `\s` and causing proxy/server header parsing desynchronization.

---

## 2. Command-Line (`misk server`) Usage

```bash
# Development (with auto-reload)
perl bin/misk server app.psgi -p 5000 -w

# Production (Linux Prefork + PID & Epoch file)
perl bin/misk server start -m prefork -n 4 -d \
    --pid-file /run/misk.pid \
    --epoch-file /run/misk.epoch \
    -E production \
    --allowed-host eticaretim.com --allowed-host .eticaretim.com \
    --trusted-proxy 127.0.0.1 \
    --access-log /var/log/misk/access.log \
    --error-log  /var/log/misk/error.log \
    app.psgi

# Status, zero-downtime reload, and graceful stop
perl bin/misk server status --pid-file /run/misk.pid
perl bin/misk server reload --pid-file /run/misk.pid
perl bin/misk server reload --epoch-file /run/misk.epoch
perl bin/misk server stop   --pid-file /run/misk.pid
```

### CLI Options

| Option | Description | Default |
|---|---|---|
| `-a, --app <file>` | PSGI application file | `app.psgi` |
| `-h, --host <addr>` | IP address to bind | `127.0.0.1` |
| `-p, --port <port>` | TCP port to listen on | `5000` |
| `-l, --listen <target>` | Shorthand for `port`, `host:port`, or `[ipv6]:port` | - |
| `-m, --mode <mode>` | `daemon` (single process) or `prefork` (Linux multi-worker) | `daemon` |
| `-n, --workers <count>` | Number of workers in `prefork` mode | `4` |
| `--preload-app` | Load the application in the master before forking | Off (`0`) |
| `-d, --daemonize` | Daemonize in background on POSIX (`--pid-file` required) | Off |
| `--pid-file <path>` | `flock`-locked PID file (`daemon` and `prefork`) | - |
| `--epoch-file <path>` | File whose modification triggers a rolling reload | - |
| `-E, --env <env>` | `development` or `production` | `development` |
| `-w, --watch` | Restart when code/config files change | Off |
| `--watch-dir <path>` | Additional directory/file to watch (repeatable) | - |
| `--allowed-host <host>` | Allowed `Host` (`.domain.com` includes subdomains) | `[]` |
| `--allow-any-host` | Disables the mandatory `allowed_hosts` check in `production` mode | Off |
| `--trusted-proxy <cidr>` | Trusted reverse proxy IP/CIDR | `[]` |
| `--max-connections <n>` | Max concurrent connections per worker | Win/MSYS: `60`, POSIX: `512`, Prefork: `32` |
| `--max-realtime-connections <n>` | Max WS + SSE connections per worker | `int(max_connections / 2)` |
| `--max-body-size <bytes>` | Maximum request body size | `10_485_760` (10 MB) |
| `--ws-origin-policy <pol>` | WebSocket `Origin` policy: `same_origin`, `allowlist`, `any` | `same_origin` |
| `--ws-allowed-origin <url>` | Allowed Origin for `allowlist` (repeatable) | `[]` |
| `--ws-allow-missing-origin` | Allow CLI/machine WS clients without an `Origin` header | Off (`0`) |
| `--access-log <path>` | Access log file or `stderr` | Off |
| `--error-log <path>` | Error log file | `stderr` |
| `-q, --quiet` | Suppress startup banner line | Off |

---

## 3. Programmatic Usage

```perl
use Misk::Server;

my $server = Misk::Server->new(
    app                      => 'app.psgi',
    host                     => '127.0.0.1',
    port                     => 5000,
    env                      => 'production',
    mode                     => 'prefork',
    workers                  => 4,
    pid_file                 => '/run/misk.pid',
    allowed_hosts            => [ 'eticaretim.com', '.eticaretim.com' ],
    trusted_proxies          => [ '127.0.0.1', '10.0.0.0/8' ],
    max_realtime_connections => 128,
    max_realtime_per_ip      => 32,
    max_realtime_per_user    => 6,
    websocket => {
        origin_policy        => 'same_origin',
        allow_missing_origin => 0,
        ping_interval        => 25,
        idle_timeout         => 60,
    },
);

$server->run();
```

---

## 4. `Daemon` vs `Prefork` and Lifecycle

1. **Single Process (`Daemon`):**
   - Default and recommended mode on Windows (`MSWin32`) and `MSYS2`/`Cygwin` (defaults to `max_connections = 60` to stay within Windows' `FD_SETSIZE=64` limit).
   - Also used on Linux for dedicated single-process WebSocket/SSE services (`-p 5001`); the in-memory `EventHub` broadcasts directly to all subscribers.
2. **Multi-Process (`Prefork` - Linux Production):**
   - The master process binds the socket once and forks `workers` `Daemon` workers.
   - When `preload_app => 0` (default), each worker loads `app.psgi` itself. On `SIGHUP` or `--epoch-file` update, the master spawns a new generation of workers; if the new code fails to compile, it aborts the reload and keeps the old generation running.
   - Workers send `R` (ready), `B` (busy), and `I` (idle) heartbeats to the master over `socketpair`/dual-pipe; `sync_request_timeout` (120 sec) is enforced on long synchronous requests. If the master dies, `lifeline` EOF is detected and workers exit cleanly without leaving orphans.
   - **Signals:** `SIGQUIT` (graceful drain), `SIGTERM`/`SIGINT` (fast stop), `SIGUSR1` (atomic log file reopen), `SIGTTIN`/`SIGTTOU` (live worker scale up/down).

---

## 5. Security and Reverse Proxy Configuration

- **Host Header Protection:** When `env => 'production'`, `allowed_hosts` is mandatory (otherwise the server refuses to start; `allow_any_host => 1` is required to explicitly disable it).
- **TLS Termination:** `Misk::Server` does not terminate TLS (`https://` / `wss://`) directly; Nginx or Apache should sit in front of it in production.
- **Realtime Service Separation:** In `Prefork` mode, the default `EventHub` is in-memory. To share events across multiple workers, either isolate realtime traffic to a single-process `Daemon` (`-p 5001`) or attach `Misk::DB::AmberDB::Server` via `event_log => { dbase_dir => '...', tier => 'r3' }`. **R4** (`write_behind`) should only be used under very heavy traffic and **when the AmberDB sync daemon is running as a system service**.
- **Proxy Header Sanitization:** `X-Forwarded-*` and `Forwarded` headers arriving from an IP not in `trusted_proxies` are unconditionally stripped. `X-Forwarded-For` from a trusted proxy is walked right-to-left; `X-Forwarded-Proto` and `X-Forwarded-Port` (or `443`/`80` based on scheme) are applied to `$env->{'psgi.url_scheme'}` and `SERVER_PORT`.
- **Apache 2.4 Reverse Proxy Example:**

```apache
ProxyPreserveHost On
ProxyTimeout 75

# Prevent mod_deflate from buffering SSE streams
SetEnvIf Accept "text/event-stream" no-gzip=1

# HTTP + WebSocket + SSE forwarding
ProxyPass        / http://127.0.0.1:5000/ upgrade=websocket flushpackets=on
ProxyPassReverse / http://127.0.0.1:5000/
```

- **Nginx Reverse Proxy Example:**

```nginx
# WebSocket Connection header mapping (defined in http {} block)
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl http2;
    server_name eticaretim.com www.eticaretim.com;

    # Standard HTTP / PSGI traffic
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;

        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $http_host;
        proxy_set_header X-Forwarded-Port  $server_port;
        proxy_set_header Connection        "";
    }

    # WebSocket (/ws) - 101 Upgrade + long-lived socket
    location /ws {
        proxy_pass http://127.0.0.1:5000; # 127.0.0.1:5001 if using a separate service
        proxy_http_version 1.1;

        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port  $server_port;

        # Must be kept above ws_ping_interval (25s) and ws_idle_timeout (60s)
        proxy_read_timeout 75s;
        proxy_send_timeout 75s;
    }

    # Server-Sent Events (/sse) - unbuffered streaming
    location /sse {
        proxy_pass http://127.0.0.1:5000; # 127.0.0.1:5001 if using a separate service
        proxy_http_version 1.1;

        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port  $server_port;
        proxy_set_header Connection        "";

        proxy_buffering         off;
        proxy_cache             off;
        chunked_transfer_encoding on;
        gzip                    off;
        proxy_read_timeout      75s;
    }
}
```

---

## 5.3 Room Management and Presence Tracking (`Misk::Server::Room`)

`Misk::Server::Room` is used to group WebSocket and SSE connections into logical channels (`room`), working alongside `Misk::Server::EventHub`:

```perl
use Misk::Server::Room;

my $room = Misk::Server::Room->new(
    hub            => $hub,
    presence       => 1,          # Optional: track online member list (0|1)
    presence_store => $store,     # Optional persistent/shared presence store
    adb            => $adb,       # Optional AmberDB object
    dbase_dir      => $dbase_dir, # Optional data directory
    presence_table => 'room_presence',
);

$room->join( 'order:42', $conn, $auth_cb ); # $auth_cb is an optional authorization hook
$room->broadcast( 'order:42', 'order.updated', 42 ); # publishes via $hub->publish
my $members = $room->members('order:42');  # unique member IDs (arrayref) if presence => 1
$room->leave( 'order:42', $conn );
$room->leave_all($conn);                   # removes from all rooms on connection close
```

- **Room name rule:** Room names not matching `[A-Za-z0-9_:./\-]{1,128}` are rejected.
- **Transport compatibility:** Uses `deliver_event` for SSE connections and `send_text` via the internal `Room::WSAdapter` for WebSocket connections.

---

## 6. Test Suite (`t/server/`)

The Server, WebSocket, SSE, and Room layers are verified by **13** test files under `t/server/`:

- `01-os.t`, `02-buffer.t`, `03-loop.t`, `04-proxy.t`, `05-http1.t` (core, buffer, reactor, proxy CIDR, HTTP/1.1 smuggling)
- `06-psgi-daemon.t`, `07-watcher.t`, `08-prefork.t` (Daemon, `--watch`, Prefork rolling reload & signals)
- `09-websocket-frame.t`, `10-websocket-server.t`, `11-sse.t`, `12-eventhub-amberdb.t`, `13-room.t` (RFC 6455 codec, ASCII lint, Origin CSWSH, `$ws->context`/`$ws->adb` isolation, `Last-Event-ID`/`resync`, `AmberDB` R2/R3 worker sharing, `Misk::Server::Room`, quotas, drain)
