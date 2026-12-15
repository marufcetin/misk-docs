# Misk HTTP Helper Modules Guide (`Client`, `Cookie`, `Env`, `Exit`, `Util`)

**Modules:** `Misk::HTTP::Client`, `Misk::HTTP::Cookie`, `Misk::HTTP::Env`, `Misk::HTTP::Exit`, `Misk::HTTP::Util`  
**See Also:** [HTTP Guide](EN.Misk-HTTP_User-Guide.md) | [CGI & PSGI Guide](EN.Misk-HTTP-CGI-PSGI_User-Guide.md) | [Runtime Guide](EN.Misk-Core-Runtime_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. `Misk::HTTP::Client` (`lib/Misk/HTTP/Client.pm`)

An outbound HTTP client built on Perl core `HTTP::Tiny`, providing an automatic **Cookie Jar** and session tracking.

### Usage

```perl
# Initialize via Misk::HTTP or directly:
my $client = $ctx->http->client( timeout => 15 );
# or:
use Misk::HTTP::Client;
my $client = Misk::HTTP::Client->new(
    timeout => 15,
    agent   => 'Misk-Framework/4.2.0',
);

# GET request
my $res = $client->get('https://api.example.com/status');
if ( $res->{success} ) {
    my $body = $res->{content};
}

# Form POST (the cookie jar automatically stores Set-Cookie headers and injects them into subsequent requests)
$res = $client->post_form('https://api.example.com/login', {
    username => 'admin',
    password => 'secret',
});
```

### API

| Method | Signature | Description |
|---|---|---|
| `new` | `Misk::HTTP::Client->new(%opts)` | Accepts `timeout` (default `30`), `agent`, and other `HTTP::Tiny` options |
| `get` | `$client->get($url, \%options)` | Sends a `GET` request; returns an `HTTP::Tiny` response hashref |
| `post` | `$client->post($url, \%options)` | Sends a `POST` request |
| `post_form` | `$client->post_form($url, \%form_data, \%options)` | Encodes data as `application/x-www-form-urlencoded` and sends a `POST` request |
| `request` | `$client->request($method, $url, \%options)` | Attaches domain/path-matching cookies to the `Cookie` header and stores response `Set-Cookie` headers into the jar |
| `cookies` | `$client->cookies()` | Returns the internal cookie jar hashref (`{ $name => Misk::HTTP::Cookie }`) |

---

## 2. `Misk::HTTP::Cookie` (`lib/Misk/HTTP/Cookie.pm`)

A shared class for CGI and PSGI environments that handles `Set-Cookie` generation and incoming `HTTP_COOKIE` parsing (overloaded on `""` stringification via `as_string`).

### Methods

| Method | Usage | Description |
|---|---|---|
| `new` | `Misk::HTTP::Cookie->new(-name => 'sid', -value => 'abc', -expires => '+7d', -path => '/', -secure => 1, -httponly => 1, -samesite => 'Lax')` | Supported parameters: `NAME`, `VALUE`/`VALUES`, `PATH` (default `'/'`), `DOMAIN`, `SECURE`, `EXPIRES`, `MAX-AGE`, `HTTPONLY`, `SAMESITE` (`Strict`/`Lax`/`None`), `PRIORITY` (`Low`/`Medium`/`High`), `PARTITIONED` |
| `fetch` | `Misk::HTTP::Cookie->fetch($env)` | Parses the `HTTP_COOKIE` / `COOKIE` header from `$env` (or `\%ENV`) |
| `parse` | `Misk::HTTP::Cookie->parse($raw_cookie)` | Produces `{ name => Misk::HTTP::Cookie }` from a raw cookie string |
| `raw_fetch` | `Misk::HTTP::Cookie->raw_fetch($env)` | Returns raw `key => value` pairs without unescaping |
| `as_string` / `bake` | `$cookie->as_string` | Generates an RFC-compliant `Set-Cookie` value string |
| Field accessors | `name`, `value`, `domain`, `path`, `secure`, `expires`, `max_age`, `httponly`, `samesite`, `priority`, `partitioned` | Getter/setter methods |

---

## 3. `Misk::HTTP::Env` (`lib/Misk/HTTP/Env.pm`)

Unifies CGI (`\%ENV`) and PSGI (`$env`) environments behind a single, consistent object interface.

### Constructor and Core Accessors

```perl
use Misk::HTTP::Env;

my $env = Misk::HTTP::Env->new();           # wraps %ENV
my $env = Misk::HTTP::Env->new($psgi_env);  # wraps PSGI $env (merged with Config->http_env)

my $method = $env->method;
my $auth   = $env->header('Authorization'); # NOTE: there is no 'http()' method, use header()
```

| Category | Methods |
|---|---|
| Raw Access | `env()`, `get($key)`, `raw($key)`, `cfg()`, `is_psgi()` |
| Request / URL | `method()` (`request_method`), `script_name()`, `path_info()`, `query_string()`, `request_uri()`, `base_url()`, `host_url()` |
| Server | `server_name()`, `server_port()` (`port`), `protocol()` (`server_protocol`), `server_software()`, `document_root()`, `gateway_interface()`, `path_translated()` |
| Client / Content | `remote_addr()`, `remote_host()`, `remote_user()` (`user`), `remote_ident()`, `auth_type()`, `user_agent()`, `referer()`, `content_type()`, `content_length()` |
| Security & Headers | `secure()` (`is_secure`), `header($name)` (`header_in`), `headers()`, `is_ajax()` (`is_xhr`) |

> **Important:** To read incoming HTTP headers, use `$env->header('X-Custom')` or `$ctx->http->header_in('Authorization')`. There is no `http()` method on `Misk::HTTP::Env`.

---

## 4. `Misk::HTTP::Exit` (`lib/Misk/HTTP/Exit.pm`)

An early-exit exception carrier that prevents `exit()` calls from terminating the entire server process in PSGI and long-lived test/worker processes.

* Defines `""` string overload (`message || 'MISK_HTTP_EXIT'`) and `&{}` coderef overload (`as_psgi`).
* In PSGI/`no_exit` mode, `Misk::Apps::Runtime::do_exit()` automatically throws `die Misk::HTTP::Exit->new(...)`; the front controller (`Misk::Apps::dispatch` or the PSGI handler) catches it and finalizes a clean HTTP response.

| Method / Property | Default / Description |
|---|---|
| `new(%args)` | `status => 200`, `message => ''`, `headers => ['Content-Type' => 'text/html; charset=utf-8']`, `body => ''`, `is_fatal => ...` |
| `status([$val])`, `message([$val])`, `headers([$val])`, `body([$val])`, `is_fatal([$val])` | Read/write accessors |
| `as_psgi()` | Returns a `[ $self->{status}, $self->{headers}, \@body ]` PSGI response |

---

## 5. `Misk::HTTP::Util` (`lib/Misk/HTTP/Util.pm`)

Zero-dependency helper functions shared by the HTTP subsystem (`@EXPORT_OK`: `rearrange`, `make_attributes`, `expires`, `escape`, `unescape`, `unescapeHTML`).

```perl
use Misk::HTTP::Util qw(escape unescape expires rearrange make_attributes unescapeHTML);
```

| Function | Signature | Description |
|---|---|---|
| `escape` | `escape($str)` | Applies URL percent-encoding (`%XX`) |
| `unescape` | `unescape($str)` | Decodes URL encoding and `%uXXXX` sequences (`+` → space) |
| `unescapeHTML` | `unescapeHTML($str)` | Decodes `&amp;`, `&quot;`, `&gt;`, `&lt;`, `&#N;`, `&#xH;` HTML entities |
| `expires` | `expires($time_spec, [$format])` | Converts `now`, epoch, or `+1h`, `+7d`, `+1M`, `+1y` into an HTTP (`'http'`) or cookie (`'cookie'`) GMT date string |
| `rearrange` | `rearrange(\@order, @params)` | Orders named parameters in `-key => $val` or `\%hash` form; converts remaining ones into attribute strings via `make_attributes` |
| `make_attributes` | `make_attributes(\%attrs)` | Converts hash keys into HTML/HTTP attribute strings (`foo_bar => 'baz'` → `foo-bar="baz"`) |
