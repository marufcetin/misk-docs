# Misk Framework — Modular Monolith Guide

**Purpose:** Explain the conceptual foundation of the **Modular Monolith** architecture on the Misk Framework, the boundary contract enforced through the `Misk::Core::Domain` object (`$ctx->domain->inside_domain`, `$ctx->domain->outside_domain`, `manifest`), and the rules for PSGI-safe production applications.  
**See Also:** [Example Application Guide](EN.Misk-Example-App_Guide.md) | [Architecture Map](EN.Misk-Framework_Architecture-and-Usage-Map.md) | [Apps Guide](EN.Misk-Apps_User-Guide.md) | [Router Guide](EN.Misk-Core-Routing_System.md)

---

## 1. What Is a Modular Monolith and How Does Misk Solve It?

In classic monoliths, all business logic is scattered across technical layers (`controllers/`, `models/`), which over time turns into **distributed spaghetti**; the `Sales` module starts touching `Catalog` tables and internal models directly. Microservices enforce that boundary over the network (HTTP/gRPC), but introduce high operational complexity and network latency.

The **Misk Modular Monolith** approach targets the sweet spot between the two:

| Feature | Classic Monolith | Microservices | Misk Modular Monolith |
| :--- | :--- | :--- | :--- |
| **Deployment / Process** | Single process | Multi-process / network | **Single PSGI/CGI process** |
| **Directory Layout** | Technical (`models/`, `views/`) | Separate repositories | **Domain-based (`Catalog/`, `Sales/`, `Member/`)** |
| **Module Boundary** | None (everything accesses everything) | Network/API contract | **API design + `my_domain()` boundary check** |
| **Cross-Domain Communication** | Direct internal class/table access | HTTP / Message Broker | **`outside_domain` (synchronous) + `events` (asynchronous)** |
| **Cost** | Low | High | **Zero network cost, lazy-load + request-scoped cache** |

---

## 2. Core Responsibility Separation

Three main structures in the Misk core are separated by clear lines:

1. **`Misk::Apps::*` (Application / Execution Role):**
   * `Misk::Apps::Site`, `Misk::Apps::Admin`, `Misk::Apps::API`, `Misk::Apps::CLI`.
   * Manages which entry gate the request arrived through, along with its session and authorization context. Domains are business modules shared across these roles.
2. **`Misk::Core::Domain` (Domain Discovery, Manifest, and Boundary Manager):**
   * Every caller gets **its own instance**; the two instances do not leak into each other:
     ```perl
     $msk->{domain} = $msk->{run}->use_module('Misk::Core::Domain', $msk);   # Misk::Core
     $ctx->{domain} = $ctx->{run}->use_module('Misk::Core::Domain', $ctx);   # Misk::Apps (per request)
     ```
   * **`$msk->domain` (Core instance):** Persistent for domain discovery and `Manifest.pm` loading (identifying domains alongside the Router). `list_domains()` / `load_all()` / `load_domain()` run here.
   * **`$ctx->domain` (request instance):** Used for modular monolith access (`inside_domain`, `outside_domain`, `manifest`). Created inside `Misk::Apps->new`, immediately followed by `$self->{domain}->list_domains()`; class instances and manifest copies belong solely to this request.
   * `my_domain()`: Determines the caller package's domain and enforces the intra-domain / cross-domain boundary.
3. **`Misk::Core::Router` (Routing and Slug Resolution):**
   * Delegates domain discovery to `Misk::Core::Domain`; it only reads `Web/Router.pm` (`routes()`) maps to resolve URL segments and slugs into record IDs.

---

## 3. Structural Boundary Contract (`inside_domain`, `outside_domain`, `manifest`)

In Misk, the modular monolith boundary is enforced through two access gates and one shared contract reader on `$ctx->domain`:

### 3.1 `$ctx->domain->inside_domain('layer/name')` — Intra-Domain Kitchen

When a domain needs to access its own internal layers (`Model`, `View`, `Config`, `Web`, `Action`, `Script`, etc.), it uses `inside_domain` **without even writing the domain name**:

```perl
package Catalog::Controller::SiteCatalog;

# Automatically loads Catalog::Model::Product and caches it on the request object
my $product_model = $ctx->domain->inside_domain('model/product');

# Automatically loads Catalog::View::Site
my $site_view     = $ctx->domain->inside_domain('view/site');

# Automatically loads Catalog::Config::Shop
my $shop_cfg      = $ctx->domain->inside_domain('config/shop');
```

**How Does It Enforce Protection?**
* `Misk::Core::Domain::my_domain()` walks the call stack (`caller($i)`), skipping `Misk::*` layers to find the actual calling package (`Catalog::Controller::SiteCatalog` → `catalog`).
* `inside_domain` always resolves **only to the caller's own domain**. Therefore, reaching from `Sales` into `Catalog`'s internal model is blocked via Misk's domain access API (applies to domain packages calling `inside_domain` directly; no non-Misk helper class should sit in between).
* If called from outside an active domain package (such as `main`), it immediately throws an error via `Carp::croak`.

### 3.2 `$ctx->domain->outside_domain('domain/action')` — Cross-Domain External Contract

When one domain (e.g., `Sales`, `Website`, or `CLI` / `API`) needs synchronous data or workflow execution from another domain, it can only access that domain's **`Action`** layer:

```perl
package Sales::Model::Order;

# Loads Catalog::Action::Product and caches it on the request object
my $catalog_product = $ctx->domain->outside_domain('catalog/product');
my $product_data    = $catalog_product->get_product(154);
```

**Why Only `Action`?**
* `Catalog::Action::Product` is the domain's public contract (validation, price/stock aggregation, and business rules live here).
* `outside_domain` never grants access to `Model`, `View`, or `Config` layers, so other domains do not break when `Catalog`'s internal table schema or model structure changes.

### 3.3 `$ctx->manifest('domain')` — Reading the Shared Contract

`Manifest.pm` is a domain's identity card exposed to the outside world (controllers, URLs, select definitions, widgets, events). Because it is an outward-facing contract, it is not subject to the `inside`/`outside` split and can be read from anywhere (`$ctx->manifest('catalog')` is equivalent to `$ctx->domain->manifest('catalog')`). Each `Misk::Core::Domain` instance holds **its own copy** of the manifest, so no extra read-only enforcement is needed: modifying a manifest during one request does not affect Core, the central definition, or other requests. The copy is discarded at the end of the request (`reset_request`):

```perl
my $catalog_mf = $ctx->manifest('catalog');
my $widgets    = $catalog_mf->{widgets};
```

### Access Summary

| Call | Target | Usage Scope | Boundary Rule |
| :--- | :--- | :--- | :--- |
| `$ctx->domain->inside_domain('model/product')` | `<MyDomain>::Model::Product` | Intra-domain only | `my_domain()` must be an active domain (`croak`) |
| `$ctx->domain->inside_domain('view/site')` | `<MyDomain>::View::Site` | Intra-domain only | `my_domain()` must be an active domain (`croak`) |
| `$ctx->domain->outside_domain('catalog/product')` | `Catalog::Action::Product` | Anywhere (domains, CLI, API) | Allows only the `Action` layer |
| `$ctx->manifest('catalog')` | `catalog` domain manifest | Anywhere | Per-object copy (does not leak to Core or other requests) |

---

## 4. Synchronous vs. Asynchronous Communication (`outside_domain` vs. `events`)

When two domains communicate, choosing the right mechanism matters:

* **Synchronous (use `$ctx->domain->outside_domain(...)`):**
  * When the calling domain needs the answer **immediately** (e.g., `Sales` fetching the current product price and sales status via `catalog/product` when adding an item to the cart).
* **Asynchronous / Loosely Coupled (use `Manifest` → `events`):**
  * When multiple domains need to react to an occurrence and the main flow does not need to know about the other domains (e.g., when `order.paid` fires, `Software::Model::Provision` issues a license and `Accounting` generates an invoice).
  * That way, the `Sales` domain does not even know `Software` or `Accounting` exist.

```perl
# Declarative subscription inside lib/Software/Manifest.pm:
events => [
    {
        on       => 'order.paid',
        module   => 'Software::Model::Provision',
        method   => 'handle_order',
        priority => 10,
    },
],
```

---

## 5. PSGI Worker Safety and Lifecycle

In persistent PSGI worker processes (`app.psgi`), two rules are mandatory to prevent memory and context leaks:

1. **Use `$self->{ctx}` in `Action` and `Model` Classes:**
   * Instead of holding package-level lexical variables (`my ($_ctx, $_adb);`), every object must store its own `$self->{ctx}` reference:
   ```perl
   sub new {
       my ( $class, $ctx ) = @_;
       return bless { ctx => $ctx }, $class;
   }

   sub get_product {
       my ( $self, $id ) = @_;
       my $adb = $self->{ctx}->adb;
       return $adb->read_id( 'catalog_product', $id );
   }
   ```
2. **Request-Scoped Lazy-Load Cache:**
   * `inside_domain` and `outside_domain` cache loaded modules on the **request object (`$ctx->domain`)**, not on the persistent core object (`$msk->domain`).
   * Even if `$ctx->domain->outside_domain('catalog/product')` is called 10 times within the same request, the module is loaded only once.
   * When `Misk::Apps->reset_request()` runs at the end of the request, the class cache and manifest copies on `$ctx->domain` are automatically cleared so the next request starts clean.

---

## 6. End-to-End Example: `Sales` → `Catalog` Interaction

```perl
package Sales::Action::Cart;

use Misk::Pragma;

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

sub add_item {
    my ( $self, $product_id, $qty ) = @_;
    my $ctx = $self->{ctx};

    # 1. Cross-domain call: goes only to Catalog's Action contract
    my $catalog = $ctx->domain->outside_domain('catalog/product');
    my $product = $catalog->get_product($product_id);
    return { ok => 0, error => 'Product not found' } unless $product;

    # 2. Intra-domain call: Sales accesses its own internal model (no need to specify domain name)
    my $cart_model = $ctx->domain->inside_domain('model/cart');
    return $cart_model->insert_item( $product, $qty );
}

1;
```
