# Misk::HTTP::CGI and Misk::HTTP::PSGI Guide

**Modules:** `Misk::HTTP::CGI`, `Misk::HTTP::PSGI`, `Misk::HTTP::PSGI::Request`, `Misk::HTTP::PSGI::Response`, `Misk::HTTP::PSGI::Static`, `Misk::HTTP::PSGI::Upload`  
**Access:** `$http->cgi` / `$http->psgi` / `$http->engine`  
**See Also:** [HTTP Guide](EN.Misk-HTTP_User-Guide.md) | [Helper Modules](EN.Misk-HTTP-Helper-Modules_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Role of the Protocol Engines

Application code uses the unifying [Misk::HTTP](EN.Misk-HTTP_User-Guide.md) bridge instead of calling `Misk::HTTP::CGI` or `Misk::HTTP::PSGI` directly. Both engines provide the same request/response contract (parameters, uploads, cookies, headers, redirects).

---

## 2. `Misk::HTTP::CGI` (`lib/Misk/HTTP/CGI.pm`)

A CGI engine adapted from `CGI::Simple` with no external CPAN dependencies. In the constructor flow, `STDIN` is set to `:raw` and `STDOUT` is set to `:raw:utf8`.

### Constructor and Options

```perl
use Misk::HTTP::CGI;

my $cgi = Misk::HTTP::CGI->new(
    disable_uploads => 0,             # global default: 1
    post_max        => 33_554_432,    # global default: 102_400
    no_null         => 1,
    param_utf8      => 1,
    env             => \%ENV,
);
```

> Note: `Misk::HTTP->new('cgi')` initializes this engine with defaults `disable_uploads => 0`, `post_max => 32 * 1024 * 1024`, and `param_utf8 => 1`.

### Core Methods

* **Parameters:** `param([$name [, @vals]])`, `url_param($name)`, `delete($name)`, `delete_all()`, `query_string()`, `parse_query_string()`
* **File Uploads:**
  * `upload([$filename, $writefile])` — With no arguments, returns uploaded filenames; with `$filename`, returns a filehandle; if `$writefile` is provided, writes to that file (`1` / `undef`).
  * `upload_fieldnames()`, `upload_filename($param)`, `upload_info($filename, 'mime'\|'size')`
* **Headers / Redirects / Cookies:**
  * `header(@params)` (`-type`, `-status`, `-cookie`, `-target`, `-expires`, `-nph`, `-charset`, `-attachment`, `-p3p`)
  * `cookie(...)` — Automatically applies `-httponly => 1` and `-samesite => 'Lax'` to cookies named `m_tok|m_usr|m_stt|m_adm|session_id|sid|token|auth|csrf`.
  * `raw_cookie([$key])`, `redirect($url, @params)`, `url_encode($s)`, `url_decode($s)`

---

## 3. `Misk::HTTP::PSGI` (`lib/Misk/HTTP/PSGI.pm`)

Adapted from CPAN's `Plack` module. It is the `Request` and `Response` adapter for Plack / Starman / `Misk::Server` PSGI environments.

```perl
use Misk::HTTP::PSGI;

my $psgi = Misk::HTTP::PSGI->new( env => $env );
# or: my $psgi = Misk::HTTP::PSGI->new($env);

$psgi->header( -type => 'text/html', -charset => 'utf-8', -status => 200 );
$psgi->res->body(['<h1>Hello</h1>']);
return $psgi->finalize(); # [ $status, \@headers, \@body ]
```

### Accessors and Bridge Methods

* `req()` / `request()` → `Misk::HTTP::PSGI::Request`
* `res()` / `response()` → `Misk::HTTP::PSGI::Response`
* `env([$key])` → Raw `$env` hashref or specific key
* `env_obj()` → Lazy `Misk::HTTP::Env` object
* Full CGI-parity delegation: `param`, `url_param`, `multi_param`, `delete`, `delete_all` (`reset`), `upload`, `upload_filename`, `upload_info`, `cookie`, `header`, `redirect`, `finalize`, `to_app`, `url_encode`/`escape`, `url_decode`/`unescape`, and environment methods (`method`, `script_name`, `path_info`, `remote_addr`, `secure`, `virtual_host`, `content`, etc.).

---

## 4. PSGI Subcomponents

### 4.1 `Misk::HTTP::PSGI::Request` (`lib/Misk/HTTP/PSGI/Request.pm`)

Wraps the PSGI `$env` hash into an object:
* Parses `application/x-www-form-urlencoded`, raw body (`content()`), and streaming 64 KB-buffered `multipart/form-data` bodies (`post_max` defaults to 32 MB).
* Writes uploaded files to `File::Temp` (`UNLINK => 0`) temporary files and cleans them up when the object is `DESTROY`ed.
* The upload method also supports additional security parameters:
  ```perl
  my $ok = $req->upload('photo', '/path/to/save.jpg', 4, 'jpeg|png|webp');
  # ($field, $save_file, $max_upload_mb, $accept_format)
  ```
* Cookie methods: `cookies()` and `cookie($name)`.

### 4.2 `Misk::HTTP::PSGI::Upload` (`lib/Misk/HTTP/PSGI/Upload.pm`)

Value object representing each uploaded file (`$req->uploads->{$field}->[0]`):
* Accessors: `field_name`, `filename`, `tempname` (`path`), `size`, `content_type` (`mime`), `headers`
* `fh()` (`open`): Returns a readable filehandle in binary mode (`binmode`) to the temporary file.

### 4.3 `Misk::HTTP::PSGI::Response` (`lib/Misk/HTTP/PSGI/Response.pm`)

Builds the 3-element PSGI response array `[ $status, \@headers, \@body ]`:
* `new($status, $headers, $body)` (default `200, [], []`)
* `status([$code])` (`code`), `body([$content])` (`content`), `headers([\@hdrs])`, `header($key, [$val])`
* `content_type([$type])`, `location([$url])`, `redirect($url, [$status])` (`302`)
* `cookie($name, $val, %opts)` or `cookie($misk_cookie_obj)`
* `finalize()` → `[ $status, \@headers, \@body ]` (appends added cookies as `Set-Cookie`)
* `to_app()` → `sub { $self->finalize }`

### 4.4 `Misk::HTTP::PSGI::Static` (`lib/Misk/HTTP/PSGI/Static.pm`)

Serves static files in PSGI applications without external dependencies (with `..` path traversal protection, `If-Modified-Since` → `304 Not Modified`, MIME lookup table, and file streaming):

```perl
use Misk::HTTP::PSGI::Static;

my $static = Misk::HTTP::PSGI::Static->new(
    root => '/var/www/app',
    path => qr{^/(?:assets|css|js|template|images|favicon\.ico|robots\.txt)},
);

my $res = $static->handle($env); # PSGI [200/304/403,...] if matched, otherwise undef
```
