# Misk Site Application (`Misk::Apps::Site`) User Guide

**Related Module:** `Misk::Apps::Site` (`lib/Misk/Apps/Site.pm`)  
**Common Application Lifecycle:** [Misk Application Layer (`Misk::Apps`) Guide](EN.Misk-Apps_User-Guide.md)  
**Date:** 2026-11-24

---

## Table of Contents
1. [Overview and Differences from the Common Architecture](#1-overview-and-differences-from-the-common-architecture)
2. [Site Initialization Flow (`_init_loading`) and `dispatch('site')`](#2-site-initialization-flow-_init_loading-and-dispatchsite)
3. [Maintenance Mode (`maintenance.flag`)](#3-maintenance-mode-maintenanceflag)
4. [Themes, Mobile View, and Preview Support](#4-themes-mobile-view-and-preview-support)
5. [Slot and Widget System (`Misk::Template::Slot`)](#5-slot-and-widget-system-misktemplateslot)
6. [Session and Member Authentication Integration](#6-session-and-member-authentication-integration)
7. [Page Skeleton and Error Helpers](#7-page-skeleton-and-error-helpers)
8. [SEO and Slug-Based Routes](#8-seo-and-slug-based-routes)
9. [Example Site Controller Module](#9-example-site-controller-module)
10. [Quick Reference (Cheat Sheet)](#10-quick-reference-cheat-sheet)

---

## 1. Overview and Differences from the Common Architecture

`Misk::Apps::Site` is the runner for the public website (`site` role). It uses the common `Misk::Apps` infrastructure for front-controller initialization (`app.cgi` / `app.psgi`), role resolution (`resolve_role`), and request cleanup (`reset_request`) (see [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md)).

Key responsibilities that distinguish the `site` role from other roles:
- **Default Role:** If `PATH_INFO`, `?role=`, or `MISK_ROLE` is not set, every web request automatically falls back to the `site` role.
- **Visitor & Member Session:** Loads the `site` session (`site_sess_id`) and runs member cookie verification (`cookie_pass`).
- **Corporate / SEO / Theme Setup:** Automatically prepares `corporate` and `meta` settings, domain manifest `url->{site}` maps, and the `Misk::Template::Slot` widget structure. (E-commerce-specific settings such as currency are not hardcoded in the Misk core; they come from the relevant domain manifest/configuration.)
- **CGI Timeout:** Under `Misk::Apps->run( http_mode => 'cgi' )`, `site` requests are protected by a 15-second safety `alarm()`.

---

## 2. Site Initialization Flow (`_init_loading`) and `dispatch('site')`

When `Misk::Apps::Site->new(...)` or `Misk::Apps->dispatch('site')` is called, `_init_loading()` executes the following steps in order:

1. **`$ctx->web->init_web()`:** Prepares configurations, validates URL parameters against the allowlist, initializes paths, resolves the route and `route_group` via `$ctx->rtr->router()`, configures theme/mobile settings, and applies early pre-session rate limiting (`check_rate_limit`).
2. **Configuration Loading:** Loads `corporate` and `meta` configuration files and merges them under `$ctx->{cfg}`.
3. **Session Loading:** Starts the session for the `site` role (`site_sess_id` cookie, `client_class` classification, and CSRF verification on existing sessions).
4. **Data Directory and Router:** Synchronizes `$ctx->adb->set_datadir(...)` and the route dictionary (`dom`, `mod`, `op`, `id`, `op2`, `page`) from `$ctx->rtr->router()`.
5. **Member Cookie Pass:** If `Member::Model::Auth` is available, runs `cookie_pass()` to automatically recognize an existing member session.
6. **Manifest URL Map:** Populates `$tpl->{view}->{url}` with `url->{site}` maps from domain manifests.
7. **Slot / Widget Initialization:** Calls `Misk::Template::Slot->init($ctx, $widget)` once to prepare declarative manifest and `slot.conf` slots.

### Controller Dispatch Priority
`dispatch('site')` resolves the target action from the router output in this order:
1. If `mod != dom`, by convention `{Domain}::Controller::Site{UcFirstMod}`,
2. Main domain controller `{Domain}::Controller::Site{UcFirstDom}`,
3. The `controller->{site}->{$mod}` suffix defined in the domain manifest (`{Domain}::Controller::Site{Suffix}`),
4. `Misk::Apps::Site` itself for built-in site helpers or root actions.

---

## 3. Maintenance Mode (`maintenance.flag`)

During `Misk::Apps->dispatch('site')`, the presence of `maintenance.flag` in the data/system root is checked:
- If the file exists (and no access exception applies), an HTTP **`503 Service Unavailable`** status with a maintenance message is returned to the user.
- This check only affects the `site` storefront; access to the `admin` panel remains open.

---

## 4. Themes, Mobile View, and Preview Support

Theme management is handled through `$ctx->web` (`Misk::Web`):
- **`$ctx->web->init_theme('site')`:** Loads the active site theme and sets `$tpl` template root paths.
- **Live Theme Preview:** Passing `?preview=1&theme=<theme_name>` in query parameters allows testing the selected theme only for that request or preview session.
- **Mobile Detection:** `$ctx->web->is_mobile()` returns whether the client is mobile based on User-Agent and the `mobile` parameter; template selection can branch accordingly.

---

## 5. Slot and Widget System (`Misk::Template::Slot`)

Modular areas on websites (top menu, cart summary, campaign block, footer widgets, etc.) are fed through domain manifests and the `Misk::Template::Slot` infrastructure:
- During `_init_loading()`, `Misk::Template::Slot->init($ctx, $widget)` is called once; declarative `widget_controller`, `widgets`, and `slots` definitions in domain manifests along with `slot.conf` settings are bound to the template.
- Templates (`$tpl`) invoke the corresponding domain widget methods during rendering via `<!--SLOT:...-->` and `load_template(..., $widget)`.

---

## 6. Session and Member Authentication Integration

- For anonymous visitors, a session ID is preserved via `site_sess_id` (cart, language, currency, recently viewed items, etc.).
- Logged-in member details are read via `$ctx->member` (and `$ctx->user`).
- Inside controllers, all accesses should be performed in OOP style through the `$ctx` object (`$ctx->sess`, `$ctx->{session}`, `$ctx->member`, `$ctx->web->param(...)`, `$ctx->tpl`).

> [!NOTE]
> Calling `Misk::Apps->new(role => 'site')` or `Misk::Apps->dispatch('site')` automatically executes the `_init_loading()` steps and prepares the `Misk::Apps::Site` context (`$ctx`). OOP `$ctx` usage is standard instead of the legacy Exporter-based `use Misk::Apps::Site qw(...)`.

---

## 7. Page Skeleton and Error Helpers

`Misk::Apps::Site` provides commonly used page header/footer and error output methods:

| Helper | Usage | Description |
|---|---|---|
| `page_head()` | `$ctx->web->page_head()` | Outputs HTTP headers, SEO meta tags, and the theme top layout (`header`) |
| `page_foot()` | `$ctx->web->page_foot()` | Outputs the theme bottom layout (`footer`) and prepares to close the response stream |
| `site_error($msg)` | `$ctx->site_error($msg)` | Renders the user-friendly error template and terminates the request (`do_exit`) |
| `form_error($mod, $op, $msg)` | `$ctx->form_error(...)` | Displays form validation errors in the context of the relevant module/action |
| `del_confirm(...)` | `$ctx->del_confirm(...)` | Generates a standard confirmation box before deletion or critical operations |

---

## 8. SEO and Slug-Based Routes

Site pages typically use `.html` SEO slugs or clean hierarchical URLs:
- Incoming `/urun/ornek-urun.html` or `/kategori/elektronik/2` requests are automatically converted into `dom`, `mod`, `op`, `id`, `page` values by `Misk::Core::Router`.
- For in-page meta tags (`<title>`, `description`, `keywords`), `Misk::Web::SEO` can be used:
  ```perl
  my $seo = $ctx->web->seo();
  $seo->set_metatag(
      title => $title,
      desc  => $description,
      keys  => join(', ', @keywords),
  );
  ```
- When generating links within pages, always use `$ctx->rtr->link(...)`, or `$ctx->rtr->link_full(...)` when a full URL is needed.

---

## 9. Example Site Controller Module

Controller methods do not take external arguments; request inputs are managed via `$ctx->web->param(...)` (or `$ctx->http->param(...)`), and template variables via `$tpl->{view}` and `$tpl->load_template(...)`:

```perl
package Catalog::Controller::SiteProduct;

use Misk::Pragma;
use Misk::Apps;

my $ctx = Misk::Apps->new( role => 'site' );

sub show {
    my $web  = $ctx->web;
    my $id   = $web->param('id');
    my $item = $ctx->adb->read_id( 'products', $id, { deflate => 1 } );

    $ctx->site_error('Product not found') unless $item;

    my $seo = $web->seo();
    $seo->set_metatag(
        title => $item->{title},
        desc  => $item->{summary},
    );

    my $tpl = $ctx->tpl;
    $tpl->{view}->{item_title}   = $item->{title};
    $tpl->{view}->{item_summary} = $item->{summary};

    $web->header();
    $web->page_head();
    $web->print( $tpl->load_template('catalog/action/product') );
    $web->page_foot();
}
```

---

## 10. Quick Reference (Cheat Sheet)

| Symbol / Method | Type | Description |
|---|---|---|
| `Misk::Apps->new( role => 'site' )` | Constructor | Sets up the site context (`Misk::Apps::Site`) and runs `_init_loading()` |
| `$ctx->web->page_head()` / `$ctx->web->page_foot()` | Method | Outputs site header and footer layout templates |
| `$ctx->site_error($message)` | Method | Outputs error screen and terminates the request |
| `$ctx->form_error($mod, $op, $message)` | Method | Displays a form error message |
| `$ctx->del_confirm(...)` | Method | Generates a confirmation prompt component |
| `$ctx->web->is_mobile()` | Accessor | Returns whether the client is a mobile device |
| `$ctx->web->init_theme('site')` | Method | Loads the active or `?preview=1&theme=` theme |
| `$ctx->web->seo()` | Accessor | Returns the `Misk::Web::SEO` object |
| `$ctx->rtr->link($target, $id, %opt)` | Method | Generates an SEO-friendly clean site URL |
