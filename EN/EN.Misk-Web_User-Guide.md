# Misk::Web User Guide

**Related Modules:** `Misk::Web`, `Misk::Web::API`  
**Access:** `$ctx->web` and `$ctx->web->api` (or `$web->api`)  
**Submodule Guides:** [GUI Guide](EN.Misk-Web-GUI_Interface.md) | [Web Image Guide](EN.Misk-Web-Image_User-Guide.md) | [Web SEO Guide](EN.Misk-Web-SEO_User-Guide.md) | [Session Guide](EN.Misk-Session_User-Guide.md)  
**Version:** `4.2.2`

---

## 1. Overview and Lifecycle

`Misk::Web` (`lib/Misk/Web.pm`) is the request initialization, parameter security, theme/path resolution, and submodule (`api`, `gui`, `image`, `seo`, `session`) management center for web roles (`site`, `admin`, `api`, `test`, `static`, `image`).

```perl
my $web  = $ctx->web;
my $api  = $web->api;       # Misk::Web::API
my $gui  = $web->gui;       # Misk::Web::GUI
my $img  = $web->photo;     # Misk::Web::Photo
my $seo  = $web->seo;       # Misk::Web::SEO
my $sess = $web->sess;      # Misk::Session (delegates to $ctx->sess)
```

---

## 2. Initialization and Configuration (`init_*`)

When preparing a web request, `Misk::Apps` calls `$web->init_web()`; in `static`/`image` roles, only basic parameter and path initialization is performed before returning early. For other web roles, the flow proceeds as follows:

1. **`init_config()`:** Prepares shared and domain-based configurations for use; triggers the `web.config.loaded` event if present.
2. **`init_vars()`:**
   * Secures CGI environment keys (`HTTPS`, `QUERY_STRING`, `SCRIPT_NAME`, `HTTP_AUTHORIZATION`, `HTTP_HOST`, `REMOTE_ADDR`, etc.).
   * Builds the parameter allowlist (`chr`, `num`, `str`):
     * `chr`: `dom, mod, op, op2, id, ref, by, sort, mobile`
     * `num`: `start, limit, page`
     * `str`: `find, back, rw`
     * Additional fields can be extended via `allowed_vars` or `router_params` (`HASH` or `ARRAY`).
   * Sanitizes incoming parameters with `Misk::Util::Validator` and blocks external redirects in the `back` parameter.
   * Query string parameters not in the allowlist are not placed into `$web->{param}`; use `$web->param('filter')` for those.
3. **`init_paths()` and `init_urls([$base_url])`:** Determines `img_dir` (image directory), `tpl_dir` (template directory), `host_url` (main host URL), `base_url` (home URL), `img_url` (image URL), `tpl_url` (template URL), and `cdn` paths.
4. **`$ctx->rtr->router()`:** Resolves the request route and `route_group` class (`api`, `scan`, `auth`, `heavy`, `write`, `admin`, `public`). The request route or route group is determined by the Router to group user requests, allowing stricter rate limits on groups like `auth`, `heavy`, and `write` while keeping limits higher for `public` page requests.
5. **`is_mobile()`:** Determines mobile device status from the query parameter, cookie, `Sec-CH-UA-Mobile` header, and `User-Agent`. This can alter template behavior.
6. **`init_theme([$role])`:** Sets the active role theme (or `?preview=1&theme=...` preview) and template paths.
7. **`$web->sess` and Early Rate Limiting:** Prepares the `$ctx->sess` session manager and runs an early rate-limit check for IP + `route_group` before loading the session.

---

## 3. Parameter and Page Skeleton Methods

### 3.1 `$web->param(...)` and `set_param`

| Usage | Return / Behavior |
|---|---|
| `my $all = $web->param();` | Sanitized `$web->{param}` hashref in scalar context |
| `my @keys = $web->param();` | List of keys in list context |
| `my $id = $web->param('id');` | `$web->{param}->{id}` if present, otherwise `$http->param('id')` (`''` if empty) |
| `my $cat = $web->param('cat', { type => 'int' });` | Reads and caches using a [Misk::Util::Validator](EN.Misk-Util-Validator_User-Guide.md) rule (`\%rule` or rule name like `'int'`) (does not cache if `on_fail => 'reject'`); for `{ type => 'file', ... }`, validates files via `$http->upload_info` |
| `$web->set_param('id', 123);` | Sets a parameter manually |
| `$web->validator` | Returns the shared `Misk::Util::Validator` singleton instance |

### 3.2 `page_head([$mode])`, `page_foot([$mode])`, and `widget([$w])`

* `widget([$w])`: Sets or returns the widget controller object used when rendering `header` / `footer`.
* `page_head([$mode])`: Runs only once, guarded by `$tpl->{_printed_head}`.
  * In `admin` role, prepares `page->{url}`, `view->{admin}`, `meta->{title}`; renders `header_short` if `$mode` is `'mini'` or `'popup'`, otherwise `header`, and outputs via `$http->print(...)`.
  * In `site` role, triggers `Misk::Web::SEO->set_metatag( title => ... )` if `$tpl->{view}->{meta}->{ok}` is not set.
* `page_foot([$mode])`: Outputs the `footer` (or `footer_short` for `'mini'`/`'popup'`) template, appends the execution time comment, and calls `$http->finalize()`.
* `page_head` uses `template/{role}/{theme}/header.htm` and `page_foot` uses `template/{role}/{theme}/footer.htm`. Templates are rendered with the Template engine.

### 3.3 Controller HTTP Facade Methods (`$web->header`, `$web->print`, etc.)

To keep Web Controllers focused on a single `$web` interface without mixing `$http` and `$web`, `Misk::Web` exposes thin delegators to the active `Misk::HTTP` gateway (`$web->http`):

* **Response & Output:** `$web->header(...)`, `$web->redirect($url, ...)`, `$web->print(...)`, `$web->say(...)`, `$web->echo(...)`
* **Request & State:** `$web->cookie(...)`, `$web->method()`, `$web->json()`, `$web->header_in($name)`, `$web->is_json()`, `$web->is_partial()`
* **Uploads:** `$web->upload($key)`, `$web->upload_filename($key)`, `$web->upload_info($key, [$attr])`
* **Low-level escape hatch:** `$web->http` returns the underlying `Misk::HTTP` instance.

```perl
$web->header();
$web->page_head();
my $name = $web->param('name');
$web->print("Hello $name");
$web->page_foot();
```

---

## 4. `Misk::Web::API` (`lib/Misk/Web/API.pm`)

Can be used directly like a Controller. Manages JSON response generation and the generic domain-manifest-based data selector (`select` / AJAX Select2-autocomplete) endpoint.

```perl
my $api = $ctx->web->api;
```

### 4.1 Standard JSON Responses

| Method | Signature | Produced JSON and Behavior |
|---|---|---|
| `json_ok` | `$api->json_ok($data, \%extra)` | HTTP `200`, `application/json`; outputs `{ status => 'ok', data => $data, ...%extra }` and terminates with `$ctx->run->do_exit()` |
| `json_error` | `$api->json_error($message, $status)` | HTTP `$status` (default `400`); outputs `{ status => 'error', message => $message, code => $status }` (`code` is added only if `$status != 200`) and terminates with `$ctx->run->do_exit()` |

```perl
$web->api->json_ok( \@items, { total => scalar @items } );
$web->api->json_error( 'Record not found', 404 );
```

### 4.2 Manifest-Based Data Selector (`select`)

The `Misk::Web::API::select($role, $params)` method runs on the `/core/api/select` (or `/admin/core/api/select`) core route and uses `select => { <type> => { ... } }` definitions from domain `Manifest.pm` files:

* `get_select_source($type, $role)`: Checks whether the given `type` is defined in the manifest and whether the `roles` list (default `['admin']`) permits the active `$role`; returns `403` if unauthorized.
* `by => 'find'` (default): Returns a `{ id, name }` list via `$adb->search_table` / `$adb->read_all` (supports `find` / `q`, `start` / `offset`, `limit`, `extra_col`).
* `by => 'list'`: Returns hierarchical tree navigation using the `parent` parameter (default `0`) (items with `has_child` in `data`, plus `crumbs`, `type`, `by` as extra fields).

---

## 5. Submodule Map

| Submodule | Access | Guide |
|---|---|---|
| `Misk::Web::API` | `$web->api` | This guide (Section 4) |
| `Misk::Web::GUI` | `$web->gui` | [Web GUI Guide](EN.Misk-Web-GUI_Interface.md) |
| `Misk::Web::Photo` | `$web->photo` | [Web Image Guide](EN.Misk-Web-Image_User-Guide.md) |
| `Misk::Web::SEO` | `$web->seo` | [Web SEO Guide](EN.Misk-Web-SEO_User-Guide.md) |
| `Misk::Session` | `$web->sess` (delegates to `$ctx->sess`) | [Session Guide](EN.Misk-Session_User-Guide.md) |
