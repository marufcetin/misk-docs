# Misk::HTTP::CGI and Misk::HTTP::PSGI - Unified Contract and Runtime Guide

**Modules:** `Misk::HTTP::CGI`, `Misk::HTTP::PSGI` (`Request`, `Response`, `Upload`, `Static`), `Misk::Server`  
**Framework Interface:** `$web` (`Misk::Web` → `$ctx->web`) | **Lower Layer:** `$http` (`Misk::HTTP` → `$ctx->http`)  
**See Also:** [Web Guide](EN.Misk-Web_User-Guide.md) | [HTTP Guide](EN.Misk-HTTP_User-Guide.md) | [Server Guide](EN.Misk-Server_User-Guide.md) | [WebSocket](EN.Misk-HTTP-WebSocket_User-Guide.md) | [SSE](EN.Misk-HTTP-SSE_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Architecture: One Contract, Two Runtime Modes

In Misk, application and controller code never uses `Misk::HTTP::CGI` or `Misk::HTTP::PSGI` directly, and usually does not touch `$http` either. The framework-level interface is **`$web`** (`Misk::Web`), which delegates to the `Misk::HTTP` bridge, which in turn routes to `Misk::HTTP::CGI` or `Misk::HTTP::PSGI` depending on the active mode.

```text
  Controller / Application Code ($web)
  • $web->param / $web->upload / $web->cookie
  • $web->header / $web->redirect / $web->print / $web->say / $web->echo
  • $web->page_head / $web->page_foot / $web->api->json_ok
                     │
                     ▼
          ┌─────────────────────┐
          │      Misk::Web      │  (Controller facade & validation)
          └──────────┬──────────┘
                     ▼
          ┌─────────────────────┐
          │     Misk::HTTP      │  (Unified contract & mode dispatcher)
          └──────────┬──────────┘
            ┌────────┴────────┐
            ▼                 ▼
     Misk::HTTP::CGI    Misk::HTTP::PSGI
     (app.cgi / CGI)    (app.psgi / Misk::Server / Plack)
```

* Misk ships with its **own zero-CPAN-dependency application server**: **`Misk::Server`** (`HTTP/1.1`, `PSGI 1.1`, `WebSocket`, `SSE`). It runs in `daemon` mode (`--watch`) for development and `prefork` mode for Linux production; external PSGI servers such as Plack/Starman also work.
* **Static file serving and file uploads** are managed directly by Misk under both CGI and PSGI (`Misk::HTTP::PSGI::Static` + the `Misk::HTTP` upload contract), not by Apache. `.ban` IP blocking, `ETag`/`304`, `gzip`, `Range`/`If-Range`, and `robots.txt` rules behave identically in both modes.

---

## 2. Entrypoints: `app.cgi` and `app.psgi`

The examples below reflect the real entrypoint structure, simplified for clarity.

### 2.1 `app.cgi` (Classic CGI Mode)

```perl
#!/usr/bin/perl
$| = 1;
use strict;
use warnings;
use utf8;
use File::Basename ();
use Cwd qw(abs_path);

my $APP_DIR;
BEGIN {
    $APP_DIR = File::Basename::dirname(abs_path(__FILE__));
    $APP_DIR =~ tr{\\}{/};
    require "$APP_DIR/lib/init.pl";
}

# 1. Fast-path static handler (served inside CGI without booting Core/DB/Session)
if ( ( $ENV{PATH_INFO} // '' ) =~ m{^/(?:assets|css|js|template|images|media|cdn|favicon\.ico|robots\.txt)(?:/|$)}i ) {
    require Misk::HTTP::PSGI::Static;
    my $static = Misk::HTTP::PSGI::Static->new(
        root        => $APP_DIR,
        config_file => "$APP_DIR/config/static.conf",
    );
    exit 0 if $static->serve_cgi(\%ENV);
}

require Misk::Apps;

# 2. Short-lived SSE endpoint (optional - see Section 6)
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    # ... short-lived stream via $http->sse ...
    exit 0;
}

# 3. Application dispatch (Core boot + Router + Controller)
Misk::Apps->dispatch( http_mode => 'cgi' );
```

### 2.2 `app.psgi` (Persistent PSGI Mode - `Misk::Server` / Plack)

```perl
use strict;
use warnings;
use File::Basename ();
use Cwd ();

my $APP_DIR;
BEGIN {
    $ENV{MISK_MODE} = 'psgi';
    $APP_DIR = Cwd::abs_path(File::Basename::dirname(__FILE__));
    $APP_DIR =~ tr{\\}{/};
    require "$APP_DIR/lib/init.pl";
    require Misk::Core;

    my $ctx = Misk::Core->boot(
        root_dir   => $APP_DIR,
        base_dir   => $APP_DIR,
        dbase_dir  => "$APP_DIR/.amberdb",
        http_mode  => 'psgi',
        clean_urls => 1,
    );
    $ctx->{cfg}->{no_exit} = 1;
}

use Misk::Pragma;
use Misk::Apps;
use Misk::HTTP::PSGI::Static;

my $msk = Misk::Core->instance();

# Static file handler (shared contract with app.cgi: config/static.conf, .ban, ETag/304, gzip, Range)
my $static = Misk::HTTP::PSGI::Static->new(
    root        => $APP_DIR,
    session_dir => $msk->{path}{session_dir},
    config_file => "$APP_DIR/config/static.conf",
);

# Per-role reusable worker contexts
my %WORKER_CTX;

my $app = sub {
    my $env = shift;

    # 1. Fast-path static bypass
    if ( my $static_res = $static->handle($env) ) {
        return $static_res;
    }

    my $path_info = $env->{PATH_INFO} // '';

    # 2. Realtime WebSocket (/ws) and SSE (/sse) endpoints (Section 6)
    # ...

    # 3. Resolve role and bind worker context to the incoming request
    my $role = Misk::Apps->resolve_role( $env, $msk );
    my $ctx  = $WORKER_CTX{$role} //= Misk::Apps->new(
        role      => $role,
        http_mode => 'psgi',
        env       => $env,
        msk       => $msk,
        no_exit   => 1,
    );

    eval { $ctx->dispatch( $role, http_mode => 'psgi', env => $env ) };
    my $err = $@;
    # Handle Misk::HTTP::Exit / exceptions here...

    # 4. Finalize PSGI [status, headers, body] and reset worker context
    my $response = $ctx->http->finalize();
    $ctx->reset_request();
    return $response;
};

return $app;
```

**Running with `Misk::Server`:**

```bash
# Development (with auto-reload)
perl bin/misk server app.psgi -p 5000 -w

# Linux production (Prefork multi-worker)
perl bin/misk server start -m prefork -n 4 -d \
    --pid-file /run/misk.pid \
    --epoch-file /run/misk.epoch \
    -E production \
    app.psgi
```

---

## 3. Framework-Level Usage (`$web`)

Use **`$web`** in controllers and business logic. It combines validation and template helpers with HTTP facade methods so application code stays unaware of whether CGI or PSGI is running underneath:

```perl
sub save_profile {
    my ($ctx) = @_;
    my $web   = $ctx->web;

    # 1. Read parameters and cookies ($web->param supports Validator rules)
    my $name = $web->param('name', { type => 'str', max_len => 100 });
    my $sid  = $web->cookie('site_sess_id');

    # 2. File upload (managed by Misk under both CGI and PSGI)
    if ( my $fh = $web->upload('avatar') ) {
        my $orig = $web->upload_filename('avatar');
        my $mime = $web->upload_info('avatar', 'mime');
        my $size = $web->upload_info('avatar', 'size');
        # ... validate and save to disk ...
    }

    # 3. Response: cookie, header, page body
    $web->cookie( -name => 'last_seen', -value => time(), -httponly => 1 );
    $web->header( -type => 'text/html', -charset => 'UTF-8', -status => 200 );
    $web->page_head();
    $web->print("<h1>Hello $name</h1>");
    $web->page_foot();    # renders footer template and calls finalize()
}
```

Redirects and JSON API responses:

```perl
# Redirect (clears the body buffer in both modes)
$web->redirect('/login');

# Standard JSON API responses
$web->api->json_ok( \@items, { total => scalar @items } );
$web->api->json_error( 'Record not found', 404 );
```

> Note: For custom responses that do not call `page_foot()` (e.g., plain text or raw fragments), finish the response with `$web->http->finalize()`.

---

## 4. Unified Contract Mapping Table

| Framework (`$web`) / Bridge (`$http`) | CGI Engine (`Misk::HTTP::CGI`) | PSGI Engine (`Misk::HTTP::PSGI`) | Unification Note |
|---|---|---|---|
| `$web->param(...)` / `$http->param(...)` | `cgi->param(...)` | `psgi->req->param(...)` | `$web->param` adds allowlist + `Validator`; `$http->param` also merges JSON body keys. |
| `$http->url_param($name)` | `cgi->url_param($name)` | `psgi->req->url_param($name)` | Reads only `QUERY_STRING` parameters. |
| `$http->multi_param([$name])` | `cgi->param($name)` (list context) | `psgi->req->param($name)` | Returns multi-valued fields as a list. |
| `$web->upload(...)` / `upload_filename` / `upload_info` | `cgi->upload*` (inside Misk) | `psgi->req->upload*` (`Upload` object) | Uploads are handled inside Misk in both modes, independent of Apache (`post_max` defaults to 32 MB). |
| `Misk::HTTP::PSGI::Static` | `$static->serve_cgi(\%ENV)` | `$static->handle($env)` | Static assets share the same `config/static.conf`, `.ban`, `ETag`/`304`, `gzip`, and `Range` rules in both modes. |
| `$web->cookie(...)` | `cgi->cookie(...)` | `req->cookie` / `res->cookie` | Cookies matching `m_tok\|m_usr\|m_stt\|m_adm\|session_id\|sid\|token\|auth\|csrf` automatically receive `HttpOnly` + `SameSite=Lax`. |
| `$web->header(%opts)` | Sends header to `STDOUT` | Sets `Response` headers | Consecutive calls merge the header buffer. |
| `$web->redirect($url, @args)` | Redirect header to `STDOUT` | `psgi->redirect(...)` | Clears the body buffer. |
| `$web->print` / `say` / `echo` | Sends header if needed and prints to `STDOUT` | Appends to `_body_buffer` | Maintains UTF-8 consistency. |
| `$http->finalize([$status])` | Prints and returns `1` | Returns `[ $status, \@headers, \@body ]` | Performs conflict checks for active WebSocket (`101`) and SSE (`200`) streams. |
| Environment accessors (`method`, `path_info`, `remote_addr`, `secure`, ...) | `Misk::HTTP::Env` (`%ENV`) | `Misk::HTTP::Env` (`$env`) | Single environment abstraction. |

---

## 5. Mode Selection and CGI / PSGI Differences

When `Misk::HTTP` starts, the active mode is chosen automatically:
1. An explicit `http_mode => 'cgi'` or `'psgi'` wins.
2. Presence of an `env` hashref, `MISK_MODE=psgi`, or `PLACK_ENV` selects **`psgi`**.
3. Otherwise it defaults to **`cgi`**.

Three runtime differences matter:
* **Output timing:** Under CGI, `$web->print()` sends headers if needed and writes straight to `STDOUT`; under PSGI, output accumulates in `_body_buffer` until `finalize()`.
* **Persistent worker reset:** CGI spawns a fresh process per request. Under PSGI, reused `$ctx` / `$http` objects must be cleaned up at the end of every request via `$ctx->reset_request()` (which calls `$http->reset(env => $env)` underneath).
* **Early exits (do not call `exit`):** Perl `exit` terminates a persistent PSGI worker. Always use `Misk::HTTP::Exit` (`$ctx->run->do_exit(...)`).

---

## 6. Realtime Support: WebSocket and SSE

`Misk::Server` and the Misk framework support **WebSocket** and **Server-Sent Events (SSE)** natively with zero external CPAN dependencies.

| Feature | `app.psgi` (`Misk::Server`) | `app.cgi` (CGI) |
|---|---|---|
| **WebSocket** (`$http->websocket`) | Full support (`101 Switching Protocols`, RFC 6455, Ping/Pong, `Room`) | Not supported |
| **SSE** (`$http->sse`) | Persistent non-blocking stream + `EventHub` / `Last-Event-ID` | Supported for short-lived progress streams |

### 6.1 WebSocket (inside `app.psgi`)

```perl
if ( $path_info eq '/ws' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $ws   = $http->websocket;

    if ( !$ws->is_upgrade_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('WebSocket upgrade required');
        return $http->finalize(400);
    }

    $ws->accept(
        context    => { remote_addr => $env->{REMOTE_ADDR} // '127.0.0.1' },
        on_upgrade => sub {
            my ($conn) = @_;
            $conn->send_json({ event => 'connected', mode => 'psgi' });
            $conn->on_json(sub {
                my ( $c, $msg ) = @_;
                $c->send_json({ event => 'pong', ts => time() }) if ( $msg->{op} // '' ) eq 'ping';
            });
        },
    );

    return $http->finalize(); # [ 101, \@headers, [] ]
}
```

### 6.2 SSE (`app.psgi` and `app.cgi`)

Persistent stream inside `app.psgi`:

```perl
if ( $path_info eq '/sse' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $sse  = $http->sse;

    if ( !$sse->is_sse_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('Accept: text/event-stream required');
        return $http->finalize(400);
    }

    $sse->accept(
        context  => { mode => 'psgi', channel => 'system' },
        channels => ['system'],
        retry    => 3000,
        on_open  => sub {
            my ($conn) = @_;
            $conn->send_json(
                { event => 'connected', last_event_id => $conn->last_event_id },
                event => 'connected',
            );
        },
    );

    return $http->finalize();
}
```

Short-lived stream inside `app.cgi` uses the exact same `$http->sse` contract, calling `$conn->close()` at the end of `on_open`:

```perl
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    require Misk::HTTP;
    my $http = Misk::HTTP->new( http_mode => 'cgi' );
    my $sse  = $http->sse;
    $sse->accept(
        context => { mode => 'cgi' },
        retry   => 3000,
        on_open => sub {
            my ($conn) = @_;
            $conn->send_json({ event => 'done', status => 'ok' }, event => 'done');
            $conn->close();
        },
    );
    exit 0;
}
```

See the [WebSocket](EN.Misk-HTTP-WebSocket_User-Guide.md), [SSE](EN.Misk-HTTP-SSE_User-Guide.md), and [Server](EN.Misk-Server_User-Guide.md) guides for handshake details, `Origin` CSWSH checks, `EventHub`, and `Room`.
