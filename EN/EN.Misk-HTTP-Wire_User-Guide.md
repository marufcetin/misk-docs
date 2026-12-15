# Misk::HTTP::Wire Comprehensive User Guide

**Last Updated:** 2026-11-14 | **Framework:** Misk (Perl Application Framework)

---

## 1. Overview and the Problem It Solves

In modern web applications, HTML-based hypermedia libraries such as **HTMX**, **Unpoly**, **Datastar**, or **Hotwire/Turbo** are widely used to build interactive experiences without full page reloads.

However, coupling these libraries directly to the controller layer causes several issues:
1. **Frontend Vendor Lock-in:** Library-specific code such as `$ENV{HTTP_HX_REQUEST}`, `hx-swap-oob="true"`, or `HX-Redirect` leaks into controller logic.
2. **Redirect Dilemma:** When a classic 302 HTTP redirect is issued during a fragment request, the browser may replace only the clicked button area with the new page instead of navigating the full page, breaking the UI.
3. **Standard Fallback Complexity:** When a request arrives as a classic POST/GET from a standard browser (`is_partial == 0`), the controller has to maintain two separate code paths.

`Misk::HTTP::Wire` unifies all of these libraries into a **single abstraction and adapter architecture**.

```
┌─────────────────────────────────────────────────────────────┐
│                 Application Code (Controller)               │
│   $wire = $http->wire;                                      │
│   if ( $wire->is_partial ) { ... }                          │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                      Misk::HTTP::Wire                       │
│   • Automatic Protocol Detection (detect)                   │
│   • Out-of-Band (OOB) Fragment Wrapping (oob)               │
│   • In-Fragment Full-Page Redirect (redirect)               │
│   • $gui Integration (Toast & Modal OOB Wrapping)           │
└──────────────┬────────────────┬────────────────┬────────────┘
               │                │                │
               ▼                ▼                ▼
     ┌──────────────────┐ ┌────────────┐ ┌────────────────┐
     │ Misk::HTTP::     │ │Misk::HTTP  │ │ Misk::HTTP::   │
     │ Wire::HTMX       │ │Wire::Unpoly│ │ Wire::Standard │
     │ (hx-swap-oob,    │ │(up-flock,  │ │ (Full Page /   │
     │  HX-Redirect...) │ │ X-Up-Loc)  │ │  Fallback)     │
     └──────────────────┘ └────────────┘ └────────────────┘
```

---

## 2. Core Concepts and API

When `$http->wire` is called on a `Misk::HTTP` object, it inspects the current HTTP request headers (`HX-Request`, `X-Up-Version`, etc.), automatically returns the appropriate driver, and caches it for the duration of the request.

### Request Inspection Methods

| Method | Description |
|---|---|
| `$wire->driver_name` | Active driver name: `'htmx'`, `'unpoly'`, or `'standard'` |
| `$wire->is_wire` | Did the request originate from a wire library? (1 / 0) |
| `$wire->is_partial` | Is the request expecting a fragment instead of a full page? (1 / 0) |
| `$wire->target` | CSS ID or selector targeted by the client (`HX-Target` / `X-Up-Target`) |
| `$wire->trigger` | ID of the element that triggered the request (`HX-Trigger`) |

---

### Response Generation Methods

#### 1. Out-of-Band Fragment Update (`oob`)
Used to update another DOM element outside the primary target (e.g., a basket count badge in the header):

```perl
# For HTMX:     <span id="header-basket-count" hx-swap-oob="true">3</span>
# For Unpoly:   <span id="header-basket-count" up-flock>3</span>
# For Standard: "" (no-op)
my $badge_html = $wire->oob( 'header-basket-count', $basket_count );
```

A custom swap type can be specified:
```perl
my $div_html = $wire->oob( 'cart-list', $items_html, 'innerHTML' );
```

#### 2. In-Fragment Full-Page Redirect (`redirect`)
Redirects the entire browser window to a new URL from within a fragment request:
- In HTMX, produces the `HX-Redirect: $url` header.
- In Unpoly, produces the `X-Up-Location: $url` header.
- In Standard mode, performs an HTTP 302 redirect.

```perl
$wire->redirect( $ctx->rtr->link('sales/basket') );
```

#### 3. UI Triggers (Opening Toasts and Modals -> `$gui` Layer)
Because client-side scripts such as toast notifications and modal triggers are UI components, they belong to the **`$gui` (`Misk::Web::GUI`)** layer:
- `$gui->show_toast($message, $type, $title)` (alias: `$gui->toast(...)`)
- `$gui->open_modal($modal_id, $back_url)`

When the active request is a wire/fragment request (`$wire->is_partial`), `$gui` automatically wraps the generated JS script as an Out-of-Band fragment via `$wire->oob('toast-container', ...)`; on standard requests, it outputs a `<script>` tag directly.

---

## 3. Controller Examples

### Example 1: Add to Basket & Authorization Check

```perl
sub add_basket {
    my ($self) = @_;
    my $ctx  = $self->{ctx} // Misk::Apps->instance();
    my $http = $ctx->http;
    my $web  = $ctx->web;
    my $gui  = $ctx->gui;
    my $rtr  = $ctx->rtr;
    my $run  = $ctx->run;
    my $wire = $http->wire;

    my $id   = $web->param('id');
    my $adet = $web->param('adet', { type => 'int', min => 1, default => 1 });

    # 1. Membership Check
    if ( !$ctx->{member}->{statu} ) {
        if ( $wire->is_partial ) {
            my $back = $rtr->link('sales/add_basket', $id, adet => $adet);

            # $gui methods automatically perform OOB wrapping on partial requests
            $http->header();
            $http->print(
                $gui->show_toast("Please sign in to add items to your basket.", "warning", "Sign In Required") .
                $gui->open_modal('loginModal', $back)
            );
            $run->do_exit();
        }

        # Standard request fallback (redirect to normal page)
        $web->set_param('back', $rtr->link('sales/add_basket', $id, adet => $adet));
        $rtr->forward("Member::Controller::SiteMember", "login");
    }

    # 2. Order Processing
    my $Order = $run->use_module("Sales::Model::Order", $ctx);
    # ... add product to order ...

    # 3. Success Response
    if ( $wire->is_partial ) {
        my $Basket = $run->use_module("Sales::Model::Basket", $ctx);
        my ($basket_count) = $Basket->basket(\@siparis);

        $http->header();
        $http->print(
            $wire->oob('header-basket-count', $basket_count) .
            $gui->show_toast("$prod_name added to basket.", "success", "Basket Updated")
        );
        $run->do_exit();
    }

    # Standard request fallback
    $http->redirect( $rtr->link('sales/basket') );
}
```

---

## 4. Integration with the `$gui` Layer

The `Misk::Web::GUI` class is fully integrated with `Misk::HTTP::Wire`. When UI components are called through `$gui`, they automatically detect the environment:

- If the request is a **Wire/Partial** request (`$wire->is_partial`), the output is wrapped in the active wire library's format (for example, `hx-swap-oob="beforeend"` targeting `#toast-container` for HTMX).
- If the request is a standard page request, it produces a standard `<script>` tag that executes directly in the browser.

```perl
# Displaying a Toast / Notification:
my $toast_html = $gui->toast("Operation succeeded!", "success");
my $toast_html = $gui->show_toast("Operation succeeded!", "success", "Success");

# Opening a Modal window:
my $modal_html = $gui->open_modal("productQuickViewModal");
my $login_html = $gui->open_modal('loginModal');
```

---

## 5. Adding a New Driver (e.g., Datastar)

To add a new library, simply derive a new subclass under `Misk/HTTP/Wire/` and add it to the detection block in `Wire.pm`:

```perl
package Misk::HTTP::Wire::Datastar;
use strict;
use warnings;
use parent 'Misk::HTTP::Wire::Base';

sub driver_name { 'datastar' }
sub is_wire     { 1 }
sub is_partial  { 1 }

# Datastar SSE format
sub oob {
    my ($self, $target_id, $html) = @_;
    return "event: datastar-merge-fragments\ndata: fragments <span id=\"$target_id\">$html</span>\n\n";
}

1;
```

This keeps the entire system extensible, clean, and future-proof.
