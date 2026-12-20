# Misk Routing System

**Related Module:** `Misk::Core::Router` (`lib/Misk/Core/Router.pm`)  
**See Also:** [Misk::Core Guide](EN.Misk-Core_User-Guide.md) | [Runtime Guide](EN.Misk-Core-Runtime_User-Guide.md) | [Web::Image Guide](EN.Misk-Web-Image_User-Guide.md)
**Date:** 2026-12-11

---

## 1. Overview and Core Contract

Misk Router is a deterministic, convention-driven routing engine that works across both modern **PSGI/Plack (PATH_INFO)** environments and traditional **CGI** requests.

The Router's sole responsibility is: **To parse the incoming HTTP/URL path and produce a route dictionary (hashref) containing the target role, module, action, and parameters (`role, mod, op, id, op2, dom`).**

How this target is laid out on disk or which Perl class or function is invoked is not the Router's concern; that is handled at runtime by the Application Runner (`Misk::Apps::{Role}`) and Executor (`Misk::Core::Runtime::call_action`).

---

## 2. Core Resolution Contract

At the framework level, routes are based on the following default parameter contract:

```
[role]/[mod]/[op]/[id]/[op2 or page]
```

Optionally, in scenarios where modules belong to a parent group or domain, `dom` is also resolved:
```
[role]/[dom]/[mod]/[op]/[id]/[op2 or page]
```

### Resolution Output (Route Hashref)
When the Router resolves a request, it returns a standard data structure:

```perl
{
    role => 'site',        # 'site' | 'admin' | 'api' | 'image'
    mod  => 'product',     # Target module / controller name
    op   => 'show',        # Target operation / action name (default: 'main_index')
    id   => '123',         # Entity ID or resolved slug ID (optional)
    op2  => 'edit',        # Secondary operation code (optional)
    page => 1,             # Page number (in paginated lists)
    dom  => 'catalog',     # Optional parent domain / group name
}
```

---

## 3. Supported URL Patterns

Misk Router (via `resolve_route` and `router()`) natively resolves the following URL patterns:

### Pattern 1: Standard Module & Action Pattern
The most common route structure:
```
/{mod}/{op}
/{mod}/{op}/{id}
/{mod}/{op}/{id}/{op2}
/{mod}/{op}/{id}/{page}
```
* `/product/show` ➔ `{ mod: 'product', op: 'show' }`
* `/product/show/123` ➔ `{ mod: 'product', op: 'show', id: 123 }`
* `/product/show/123/edit` ➔ `{ mod: 'product', op: 'show', id: 123, op2: 'edit' }`
* `/product/reviews/123/2` ➔ `{ mod: 'product', op: 'reviews', id: 123, page: 2 }`

---

### Pattern 2: Role-Prefixed Routing
Determines the role of the request (`admin`, `api`):
```
/{role}/{mod}/{op}
/{role}/{mod}/{op}/{id}
/{role}/{mod}/{op}/{id}/{op2}
```
* `/admin/user/form/5` ➔ `{ role: 'admin', mod: 'user', op: 'form', id: 5 }`
* `/api/stock/update/12` ➔ `{ role: 'api', mod: 'stock', op: 'update', id: 12 }`
* `/api/login` ➔ `{ role: 'api', mod: 'login' }` (`Misk::Apps::API::api_login` token login)

---

### Pattern 3: Optional Group / Domain Separation (`dom`)
When the second segment is defined as a submodule of the first segment, `dom` and `mod` are separated:
```
/{dom}/{mod}/{op}/{id}
/{role}/{dom}/{mod}/{op}/{id}
```
* `/catalog/wizard/start` ➔ `{ dom: 'catalog', mod: 'wizard', op: 'start' }`
* `/admin/catalog/wizard/step2` ➔ `{ role: 'admin', dom: 'catalog', mod: 'wizard', op: 'step2' }`

---

### Pattern 4: Core Service and System Calls (Core Subsystem)
Reserved for framework-level microservices, AJAX lookups, and system calls:
```
/core/{subsystem}/{service}/{method}
/{role}/core/{subsystem}/{service}/{method}
```
* `/core/api/select` ➔ `{ is_core: 1, subsystem: 'api', service: 'select' }`
* `/core/web/select/by_find` ➔ `{ subsystem: 'web', service: 'select', method: 'by_find' }`

---

### Pattern 5: Media and Dynamic Image Routes (Image Routing)
Clean Router + Manifest + `Misk::Web::Image`-based route for static and dynamic images:
```
/img/{type}/{slug}_{variant}.{ext}
```
* `/img/product/urun-resmi_thumbnail.webp` ➔ `resolve_route()` outputs `{ role: 'image', path: 'product/urun-resmi_thumbnail.webp' }` (`Misk::Apps::resolve_role` dispatches this request to the `static` runner `Misk::Apps::Static->handle_image`).
* `Misk::Core::Router::get_image_route($type)` resolves `{ dom, op, entity, table }` via `routes()`, manifest `select` definitions, and the `.slg` table; `Misk::Web::Image::resolve_route_image()` locates the actual file on disk based on the domain manifest's `image` settings (or directory conventions).

---

### Pattern 6: SEO Slug and Paginated Detail Routes
In tables with slugs enabled, pages with `.html` extensions or direct slugs are resolved to IDs:
```
/{prefix}/{slug}.html
/{prefix}/{slug}/{page}
```
* `/urun/tolstoy-savas-ve-baris.html` ➔ Resolves the slug and returns `{ mod: 'product', op: 'show', id: 1234 }`.
* `/kategori/roman/2` ➔ `{ mod: 'category', id: 10, page: 2 }`

---

### Pattern 7: Query String URLs and Single `app.cgi` Calls
Standard parameter format for HTML forms, environments without rewrite rules, and direct front-controller links:
```
/?mod=product&op=show&id=123
/admin?mod=user&op=edit&id=5
/app.cgi?role=api&mod=software&op=license_activate
/app.cgi?role=site&mod=catalog&op=list
```
> **Important:** In direct calls to `app.cgi?...`, the role cannot be inferred from the URL path (`PATH_INFO`), so the default role is **`site`**. For API or Admin endpoints, explicitly include **`role=api`** / **`role=admin`** (see the [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md) and [API Guide](EN.Misk-Apps-API_User-Guide.md)).

### Apache `.htaccess` Regeneration
`Misk::Core::Router` is strictly read-only and does not write `.htaccess`. Application-level `.htaccess` generation (pointing to the single `app.cgi` front controller and routing static asset paths through its fast-path) lives in the app's `Manage` domain (`Manage::Model::Htaccess`, invoked via `perl bin/misk exec --dom=manage --op=set_htaccess --root=.`).

---

## 4. Input Parameters: Web (`$web->param`) vs HTTP (`$http->param`)

In the Misk architecture, parameter handling uses a two-tier, secure approach:

1. **Core Validated Parameters (`$web->param` / `$web->{param}`):**
   * Holds only whitelisted (`allowed_vars` / `router_params`) parameters recognized by the Router and core system:
     `dom, mod, op, op2, id, ref, by, sort, start, limit, find, back, page, mobile, rw`
   * Automatically sanitized by `Misk::Util::Validator` according to their types (`chr`, `num`, `str`).
   * Developers can extend this list at application startup if needed.
2. **Dynamic and Custom Parameters (`$http->param`):**
   * Free-form parameters such as facet filters, dynamic search criteria, or form fields can be read directly via `$http->param('filter')`.
   * This keeps core route parameters isolated and safe while leaving domain-specific dynamic parameters unrestricted.

---

## 5. Outbound URL Generation (`$rtr->link`)

Misk Router provides a fast, cached `link()` method for reverse routing:

```perl
# Basic module action
$rtr->link('catalog/product', 1234);
# Output: /catalog/product/1234

# Paginated list link.
# Pass `undef` as the second parameter for links without an ID.
$rtr->link('catalog/brands', undef, page => 2);
# Output: /catalog/brands/2

# Link with secondary parameter (op2)
$rtr->link('admin/user/profile', 5, 'edit');
# Output: /admin/user/profile/5/edit

# Slug-based SEO link
$rtr->link('catalog/product', $record);
# Output: /urun/is-bankasi/tolstoy-savas-ve-baris.html

# Full absolute URL (including host and protocol)
$rtr->link_full('catalog/product', $record);
# Output: https://example.com/urun/is-bankasi/tolstoy-savas-ve-baris.html
```

---

## 6. Route Groups (`route_group` and `classify_route_group`)

**What Is It and What Does It Do?**  
Not every request has the same rate-limit and security requirements: for example, a search/export page or a `login` endpoint must be protected more strictly than a normal catalog page. `Misk::Core::Router` automatically classifies the resolved route into a **route group**, providing a policy signal to the `Misk::Web` and `Misk::Session` layers.

| Group | When Assigned? | Purpose |
|---|---|---|
| `api` | `role eq 'api'` | API quota and CSRF exemption |
| `scan` | `op eq '404'` | Strictly rate-limit undefined path / scanning traffic |
| `auth` | `login`, `auth`, `register`, `logout`, `password`, `reset`, `otp`, `2fa`, `token` actions | Protect login and identity endpoints against brute-force |
| `heavy` | `search`, `find`, `report`, `export`, `pdf`, `excel`, `csv`, `dump`, or `find` parameter | Limit the cost of heavy queries and exports |
| `write` | `POST`/`PUT`/`PATCH`/`DELETE`, or `save`, `add`, `edit`, `del`, `delete`, `update`, `create`, `upload`, `submit` | Protect write/mutating operations |
| `admin` | `role eq 'admin'` (not matching other groups) | Admin panel traffic |
| `public` | Default read/storefront requests | Normal visitor browsing |

```perl
# Get the resolved route group for the current request
my $group = $ctx->rtr->route_group();   # 'public', 'auth', 'heavy', 'scan' ...

# Custom group mapping (via config)
# $cfg->{rate_limit}{route_groups} = { 'site:catalog:compare' => 'heavy' };
```
