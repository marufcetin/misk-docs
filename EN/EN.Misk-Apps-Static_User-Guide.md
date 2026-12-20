# Misk Static (`Misk::HTTP::PSGI::Static` & `Misk::Apps::Static`) User Guide

**Modules:** `Misk::HTTP::PSGI::Static` (`lib/Misk/HTTP/PSGI/Static.pm`), `Misk::Apps::Static` (`lib/Misk/Apps/Static.pm`), `Website::Config::Static` (`config/static.conf`)  
**See Also:** [Apps Guide](EN.Misk-Apps_User-Guide.md) | [Session Guide](EN.Misk-Session_User-Guide.md) | [Web Image Guide](EN.Misk-Web-Image_User-Guide.md)  
**Version:** `4.2.0` | **Last Updated:** `2026-12-20`

---

## 1. Overview

Misk serves static assets under **one shared contract for both CGI (`app.cgi`) and PSGI (`app.psgi`)** (no separate `static.cgi` required).

- **Zero `Core` / `AmberDB` / `Session` / `Template` boot:** CSS, JS, fonts, images, CDN assets, and `/robots.txt` are served without booting the full framework.
- **Shared IP ban enforcement:** Performs a read-only lookup of `<session_dir>/<ip>.ban` (written by `Misk::Session`), stopping banned scrapers on static requests with `429 Too Many Requests` + `Retry-After` (never uses `sleep()`).
- **Automatic `ETag` + `304` + selective `gzip`:** Caching and compression work out of the box without Apache/Nginx tuning.
- **Low-level `$http` contract:** `Misk::Apps::Static->handle_image()` uses `$http` directly instead of initializing `$web`.

---

## 2. Wiring: `app.cgi` and `app.psgi`

### `app.cgi` (single entrypoint, early fast-path)

```perl
if ( ( $ENV{PATH_INFO} // '' ) =~ m{^/(?:assets|css|js|template|images|media|cdn|favicon\.ico|robots\.txt)(?:/|$)}i ) {
    require Misk::HTTP::PSGI::Static;
    my $static = Misk::HTTP::PSGI::Static->new(
        root        => $APP_DIR,
        session_dir => "$APP_DIR/.amberdb/session",
        config_file => "$APP_DIR/config/static.conf",
    );
    exit 0 if $static->serve_cgi(\%ENV);
}

require Misk::Apps;
Misk::Apps->dispatch( http_mode => 'cgi' );
```

### `app.psgi`

```perl
use Misk::HTTP::PSGI::Static;

my $static = Misk::HTTP::PSGI::Static->new(
    root        => $APP_DIR,
    session_dir => "$APP_DIR/.amberdb/session",
    config_file => "$APP_DIR/config/static.conf",
);

my $app = sub {
    my $env = shift;
    if ( my $res = $static->handle($env) ) {
        return $res;
    }
    ...
};
```

> `Misk::Apps::Static->serve_static(%opts)` is a thin wrapper over the same engine (`http_mode => 'cgi'` or `'psgi'`).

---

## 3. Configuration: `config/static.conf`

`config/static.conf` uses Misk's standard **TSV (`key<TAB>value`)** format with `mtime` caching. In applications like Eticaretim, it is managed via **`Website::Config::Static`** in the Settings panel.

```tsv
# Static delivery (shared by CGI & PSGI)
gzip	1
min_gzip_size	1024
cache_max_age	86400

# Dynamic robots.txt (1=always dynamic, 0=physical file takes precedence)
dynamic_robots	1
robots_user_agent	*
robots_disallow	/admin/, /api/

# Honeypot trap paths — shared with Misk::Session::_is_trap_path
robots_trap	/usage, /all-maps, /stars

# Optional sitemap
# robots_sitemap	https://www.example.com/sitemap.xml
```

### Keys and Defaults

| Key | Default | Description |
|---|---|---|
| `gzip` | `1` | Selective gzip compression (`1`=on, `0`=off) |
| `min_gzip_size` | `1024` | Files smaller than this (bytes) are not compressed |
| `cache_max_age` | `86400` | `Cache-Control: public, max-age=<sec>` |
| `dynamic_robots` | `0` | `1` always generates dynamically; `0` generates when no physical `robots.txt` exists |
| `robots_user_agent` | `*` | `User-agent:` line |
| `robots_disallow` | `/admin/, /api/` | Comma-separated `Disallow:` paths |
| `robots_trap` | `/usage, /all-maps, /stars` | Honeypot trap paths. **Shared with `Misk::Session`:** changing this updates both `/robots.txt` and trap ban detection |
| `robots_sitemap` | `''` | Adds a `Sitemap:` line when set |

---

## 4. Security, Compression, and Caching

- **Whitelist:** Defaults strictly to `assets`, `css`, `js`, `template`, `images`, `media`, `cdn`, `favicon.ico`, and `robots.txt`; unmatched paths pass through (`undef` / `0`).
- **Blocked (`403 Forbidden`):** `..` path traversal, `\x00` bytes, and hidden dot-files/dirs (e.g. `/images/.hidden.png`). Directories like `.amberdb`, `.sandbox`, `lib/`, and `config/` are never served.
- **IP ban enforcement (`429 Too Many Requests`):** When `<session_dir>/<safe_ip>.ban` is active (`time - last_attempt < duration`), responds immediately with `Retry-After` and `Cache-Control: no-store`. Expired ban files are left intact (cleanup belongs to `Misk::Session`).
- **Selective `gzip`:** Only `css`, `js`, `json`, `html`, `htm`, `txt`, `xml`, and `svg` with `Accept-Encoding: gzip` and size `>= min_gzip_size` are compressed via stdlib `Compress::Zlib`; `Vary: Accept-Encoding` is always emitted. Binary images, fonts, and audio/video files are never compressed.
- **Audio/Video, archives, streaming & `Range` (`206` / `416`):**
  - **Video:** `mp4`, `m4v`, `webm`, `ogv`
  - **Audio:** `mp3`, `m4a`, `ogg`, `opus`, `aac`
  - **Archives:** `zip`, `gz` (covers `.tar.gz`), `tgz`
  - Heavy/uncompressed formats (`wav`, `avi`, `mov`, `flac`) are intentionally omitted for web delivery.
  - Uncompressed files stream in **64 KB chunks** (no full-file slurp in CGI or PSGI); single-range `Range: bytes=...` requests return `Accept-Ranges: bytes` + `206 Partial Content` (`416` when unsatisfiable, `200` fallback on multi-range). `HEAD` requests return headers with an empty body without reading the file.
  - **Resumable downloads (`If-Range`):** Interrupted downloads (`zip`, `tar.gz`, `pdf`, `mp4`, etc.) resume via `206` only when the strong `ETag` or `Last-Modified` matches; changed files or weak ETags (`W/"..."`) safely return a full `200`.
- **External CDN:** Heavy shared assets and high-traffic videos can live on an external domain/CDN; local `Static` handles only whitelisted paths.

---

## 5. Dynamic Images: `Misk::Apps::Static->handle_image`

Dynamic `/img/...` requests requiring slug-to-ID lookup are handled by `Misk::Apps::Static->handle_image($ctx, %opts)`. It uses `$http` directly (avoiding `$web` theme/GUI/validator initialization).

---

## 6. Cheat Sheet

| API / File | Purpose |
|---|---|
| `Misk::HTTP::PSGI::Static->new(%opts)` | Zero-`Core` static delivery engine |
| `$static->handle($env)` | Returns PSGI `[status, headers, body]` or `undef` (pass-through) |
| `$static->serve_cgi(\%ENV)` | Emits CGI response to `STDOUT`; returns `1` if handled, `0` otherwise |
| `Misk::Apps::Static->serve_static(%opts)` | One-line CGI/PSGI wrapper |
| `Misk::Apps::Static->handle_image($ctx, %opts)` | Dynamic `/img/...` handler (`$http`-based) |
| `config/static.conf` / `Website::Config::Static` | Static and `robots_trap` configuration |
