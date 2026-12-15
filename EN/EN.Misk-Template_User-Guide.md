# Misk::Template - Detailed User Guide

## Table of Contents

1. [Overview](#1-overview)
2. [Object Creation and Configuration](#2-object-creation-and-configuration)
3. [`load_template` - Processing Order](#3-load_template---processing-order)
4. [Syntax Rules](#4-syntax-rules)
5. [Template Tags](#5-template-tags)
6. [Variables](#6-variables)
7. [Controller Side](#7-controller-side)
8. [URL and Image Paths Rule](#8-url-and-image-paths-rule)
9. [Slot Map - header.htm / footer.htm](#9-slot-map---headerhtm--footerhtm)
10. [Differences Between TEMPLATE and SLOT](#10-differences-between-template-and-slot)
11. [`cache_this` - Caching](#11-cache_this---caching)
12. [Extension Guide](#12-extension-guide)
13. [Common Mistakes and Things to Watch Out For](#13-common-mistakes-and-things-to-watch-out-for)

---

## 1. Overview

`Misk::Template` is a template engine that transforms `.htm` template files into HTML output.

- Templates are located under the `template/<site|admin>/<theme>/` directory.
- All tags are written inside HTML comment blocks (`<!--...-->`), allowing templates to be viewed as valid HTML in a browser even before processing.
- The engine does not use `eval`; IF conditions are only evaluated as truthy/falsy, keeping the template layer secure.

---

## 2. Object Creation and Configuration

### Basic usage

```perl
use Misk::Template;

my $tpl = Misk::Template->new({
    path         => \%path,   # Path info such as tpl_dir, tpl_url
    cfg          => \%cfg,    # Configuration such as mobile flag
    allowed_vars => {},       # Root variables allowed besides $view
    view         => {},       # View data to pass to the template
    loop         => {},       # FOR loop data
});
```

### `allowed_vars` - Additional root variables

By default, the template engine **only** accepts the `$view->{}` variable. If you want to use other root variables (`$param`, `$cfg`, `$path`, etc.), declare them via `allowed_vars` when creating the object:

```perl
$tpl = Misk::Template->new(
    cfg          => {},
    path         => {},
    allowed_vars => { param => \%param, cfg => \%cfg, path => \%path },
);
```

After this, `$param->{method}` is rendered in the template. To assign or update a value later:

```perl
$tpl->{param}->{metod} = "new value";
```

### Root variable table

| Variable | Source |
| --- | --- |
| `$view->{...}` | `$tpl->{view}` (populated by the controller) |
| `$data->{...}` | `$tpl->{loop}` (FOR loop data) |
| others | Variables assigned via `allowed_vars` |

---

## 3. `load_template` - Processing Order

When `$tpl->load_template($template_id, $model_object)` is called, operations are applied in the following order:

| Step | Method | Description |
| --- | --- | --- |
| 1 | `read_file` | Reads the template file from disk (or cache) |
| 2 | - | Removes `<!--COMMENT:...-->` blocks |
| 3 | - | Converts relative `./` links to the theme URL |
| 4 | `tmplt_mobile` | Filters `MOBILE` / `NOMOBILE` blocks by device |
| 5 | `tmplt_slot` | Populates `SLOT` tags with widgets declared by the controller |
| 6 | `tmplt_include` | Registers and places `INCLUDE` blocks |
| 7 | - | Loads `TEMPLATE` tags (recursively) |
| 8 | `tmplt_forloop` | Processes `FOR` loops |
| 9 | `tmplt_ifloop` | Evaluates `IF / ELSIF / ELSE` blocks |
| 10 | `tmplt_allvars` | Substitutes `$view`, `$cfg`, `$param`, etc. variables |

### Model object (controller trigger)

`load_template` can take a model/widget object as a second argument:

```perl
print $tpl->load_template("template_id", $widget);
```

The engine extracts the last segment of `template_id` as a method name and, if `$widget->can($method_name)` is true, automatically calls that method. In other words, if `$widget->template_id` exists, it acts as the controller for that template.

---

## 4. Syntax Rules

1. **All tags** are written inside HTML comment blocks: `<!--...-->`
2. **No spaces at the start or end.** For example, `<!-- TEMPLATE:...-->` (with a leading space) is not recognized by the engine; the tag must be written exactly as `<!--TEMPLATE:` without spaces.
3. All tags are used with an **id**; IDs must be unique.
4. Opening and closing IDs must match identically.

**Examples:**

```text
<!--IF:check:$view->{is_admin}--> ... <!--ELSE:check--> ... <!--/IF:check-->
<!--FOR:product_list--><!--/FOR:product_list-->
<!--INCLUDE:jquery_js--><!--/INCLUDE:jquery_js-->
<!--COMMENT:notes--><!--/COMMENT:notes-->
<!--MOBILE:banner--><!--/MOBILE:banner-->
<!--SLOT:content_top-->
<!--TEMPLATE:latest_product-->
<!--PRINT_INCLUDES:foot-->
```

---

## 5. Template Tags

### COMMENT

Completely removes its content from output; these lines are never rendered.

```html
<!--COMMENT:notes-->
These lines are never rendered.
<!--/COMMENT:notes-->
```

---

### MOBILE / NOMOBILE

Shows or hides blocks based on device type. Mobile detection is based on the `$cfg->{mobile}` flag.

```html
<!--MOBILE:banner-->
  <!-- Visible only on mobile -->
  <img src="./assets/mobile_banner.jpg">
<!--/MOBILE:banner-->

<!--NOMOBILE:sidebar-->
  <!-- Visible on desktop, removed on mobile -->
  <aside>...</aside>
<!--/NOMOBILE:sidebar-->
```

| Mode | MOBILE block | NOMOBILE block |
| --- | --- | --- |
| Mobile (`cfg.mobile = 1`) | Shown | Removed |
| Desktop (`cfg.mobile = 0`) | Removed | Shown |

---

### SLOT

Replaces a placeholder in the template (`<!--SLOT:name-->`) with a widget template declared by the controller at runtime. If the controller does not declare that slot, the tag is replaced with an **empty string** — no need to touch the template file.

**In the template:**

```html
<!--SLOT:content_hero-->
<!--SLOT:content_top-->
```

**Global default (Router / application layer):**

```perl
# Defaults valid for the entire site - defined in router or base controller
$tpl->set_slot('content_hero', 'core/content_hero', 'global');
$tpl->set_slot('content_top',  'core/content_top',  'global');
```

**Using in a Controller:**

When you assign a widget to a slot in a controller, it **appends** to that slot; i.e., it adds a new widget to the end of the widgets already in the slot:

```perl
$tpl->set_slot('content_hero', 'core/content_hero');
$tpl->set_slot('content_top',  'core/content_top');
```

**Overriding the default (`reset`):**

If you want to assign **only** a new widget in place of the existing widgets in the slot, use the `'reset'` parameter:

```perl
# With 'reset', the existing default is cleared and only the newly assigned template remains
$tpl->set_slot('hero_row', 'catalog/hero_slider', 'reset');
$ctx->http->header();
$ctx->page_head();
```

#### `set_slot` signature and modes

```perl
$tpl->set_slot($slot_id, $template, $action);
```

| `$action` | Behavior |
| --- | --- |
| `'global'` | Writes to `_global_slots`; persists across all requests. Called once during module init. |
| `''` / omitted | Writes to `_slots`; reset at the start of each request. Appends to the end of existing content. |
| `'reset'` | Clears the slot's current content, leaving only the newly assigned widget. |
| `$template` empty/undef | Completely clears the slot and deletes the `$view->{slot}->{$slot_id}` flag (hidden in template). |

> Note: If an `_allowed_slots` allowlist is defined in the codebase, assignments can only be made to registered slots; disabled (`0`) or missing slots are rejected.

#### Behavior rules

| Situation | Result |
| --- | --- |
| Slot is declared | The corresponding `.htm` template is rendered and inserted |
| Slot is not declared | The tag is removed even if assigned later, leaving empty space in output |
| Multiple `set_slot` calls on the same slot | Templates are queued sequentially and rendered in order |
| `set_slot(..., 'reset')` is called | Current slot content is cleared; only the newly assigned widget remains |
| Same slot used in multiple places | Each tag independently renders the same widget |
| Using `header` and `footer` | Using `header` and `footer` is recommended. The risk with a single-piece template is that widgets in the footer may be rendered prematurely. |
| Flexible usage in template | You can use `IF/ELSE` for flexible slot handling. When `set_slot` is called, `$view->{slot}->{slot_name}` is automatically set. For example, if the left-block slot is empty, the column count in the HTML grid can be adjusted dynamically. |

#### SLOT usage examples

```perl
# Default in router / base controller
$tpl->set_slot('hero_row', 'core/hero_row');

# With global default, active in all modules
$tpl->set_slot('hero_row', 'core/hero_row', 'global');

# If an override is needed in a specific action (usually inside the controller action)
$tpl->set_slot('hero_row', 'catalog/hero_slider', 'reset');
```

**Checking Slot Occupancy in Template:**

```html
<!--IF:has_left:$view->{slot}->{sidebar_left}-->
  <div class="col-3">
    <!--SLOT:sidebar_left-->
  </div>
<!--/IF:has_left-->
```

#### `Misk::Template::Slot` Registry API

Declarative `slots`, `widgets`, and `widget_controller` definitions in domain `Manifest.pm` files are loaded via `Misk::Template::Slot`:

| Method | Description |
| --- | --- |
| `Misk::Template::Slot->new()` | Creates an empty slot/widget registry instance |
| `add_default($slot_id, $template)` | Adds a default widget template to the specified slot |
| `add_widget(\%widget_data)` | Adds a widget definition (`id` field is required) |
| `add_controller($controller_class)` | Registers a domain widget controller class |
| `load_manifests($ctx)` | Reads `slots` / `widgets` / `widget_controller` fields from all loaded domain manifests |
| `init($ctx, [$widget])` | Applies manifest-collected default slots onto `$ctx->tpl` and URL/controller context onto `$widget` |
| `defaults()` / `available()` | Returns defined default slots or the available widget map |
| `widget_controllers()` / `controllers()` | Returns the list of registered widget controller classes (`controllers` is an alias) |
| `get_all()` / `widget_ids()` / `count()` | Returns all widget definitions, list of IDs, or total widget count |
| `has_widget($widget_id)` | Checks whether the given `widget_id` is registered |

---

### INCLUDE / PRINT_INCLUDES

Allows printing code snippets (JS, CSS, inline scripts, etc.) **only once** across different regions of a template. What sets INCLUDE apart is that it executes the code only once and prevents duplication. For example, if you include the jQuery library in your template, it is included only once.

```html
<!--INCLUDE:jquery_js-->
  <script src='./assets/js/vendor/jquery-1.12.0.min.js'></script>
<!--/INCLUDE:jquery_js-->
```

#### INCLUDE_LOCALE - Redirecting to a region

`<!--INCLUDE_LOCALE:foot-->` is used to redirect a block to a specific region. For example, you might want to place JS code from inside a widget at the bottom of the page:

```html
<!--INCLUDE:my_script-->
  <!--INCLUDE_LOCALE:foot-->
  <script>/* ... */</script>
<!--/INCLUDE:my_script-->
```

#### PRINT_INCLUDES - Printing redirected blocks

Redirected blocks are printed together at the location of the `<!--PRINT_INCLUDES:foot-->` tag (e.g. at the end of `footer.htm`):

```html
<!--PRINT_INCLUDES:foot-->
```

---

### TEMPLATE

Loads another template file **recursively**:

```html
<!--TEMPLATE:core/main_menu-->
<!--TEMPLATE:catalog/widget_toplist-->
```

The file path is resolved as `<theme_dir>/<template_id>.htm`. You can use subdirectories to organize widgets. Nested `TEMPLATE` structures can be very useful.

---

### FOR loop

Repeats the block for each record assigned to `$tpl->{loop}->{block_name}` in the controller.

**Controller:**

```perl
$tpl->{loop}->{product_list} = \@records;
```

**Template:**

```html
<!--FOR:product_list-->
  <div class="product">
    <h3>$data->{name}</h3>
    <span>$data->{price}</span>
  </div>
<!--/FOR:product_list-->
```

- Inside the loop, only `$data->{key}` variables represent the current row.
- `$data->{}` used inside a FOR loop belongs only to the current row of that loop; however, `$view->{}` or other root variables (if any) can also be used.
- `IF` blocks can be used inside `FOR` loops. Conversely, loops can also be used inside `IF` blocks — if the condition is not met, they are automatically removed from the template.

#### FORELSE - Alternative block when the list is empty

If `$tpl->{loop}->{block_name}` is empty (`[]`) or undefined, the optional `<!--FORELSE:block_name-->` block is rendered:

```html
<!--FOR:product_list-->
  <div class="product">
    <h3>$data->{name}</h3>
    <span>$data->{price}</span>
  </div>
<!--FORELSE:product_list-->
  <div class="alert alert-info">There are no products in this category yet.</div>
<!--/FOR:product_list-->
```

- If the list is non-empty, the `FORELSE` block is completely ignored; only the list items are repeated.
- If the list is empty or undefined, only the `FORELSE` block is printed.
- `$view->{...}` variables and `IF` conditions work normally inside the `FORELSE` block.
- This eliminates the need to wrap the loop in an extra outer `IF/ELSE` just to display a "No records found" message when the list is empty.

#### Nested FOR loops

`FOR` supports nested loops:

- If there is a second inner loop inside, it must be given a **separate FOR id** and still accessed via `$data->{}`.
- Inner loop lists must be stored under the `records` key of each item.
- In the HTML template, the parent/child relationship must match by id; **`_item` must be appended to the child**. Example: parent `parent_id` → child `parent_id_item`.
- In nested loops, the innermost `$data` hashref variables are resolved first. Therefore, using `$data` in both outer and inner loops causes no conflict.

**Example - Admin menu (Controller):**

```perl
foreach my $modul ( @modules ) {
    my $mid   = shift @$modul;
    my $mname = shift @$modul;
    my $micon = shift @$modul;
    my @sub_items;
    foreach my $comm (@$modul) {
        next if ref( $comm->[0] ) eq "ARRAY";
        push @sub_items, {
            link => $comm->[0],
            name => $comm->[1],
            icon => $comm->[2] || "circle-o",
        };
    }
    push @menu, {
        id      => $mid,
        name    => $mname,
        icon    => $micon || "arrow-right",
        records => \@sub_items,
    };
}
$tpl->{loop}->{admin_menu} = \@menu;
```

**Example - HTML template:**

```html
<!--FOR:admin_menu-->
<li class="treeview">
    <a href="#">
        <i class="fa fa-$data->{icon}"></i> <span>$data->{name}</span>
        <span class="pull-right-container">
            <i class="fa fa-angle-right pull-right"></i>
        </span>
    </a>
    <ul class="treeview-menu">
        <!--FOR:admin_menu_item-->
        <li><a href="$data->{link}"><i class="fa fa-$data->{icon}"></i>$data->{name}</a></li>
        <!--/FOR:admin_menu_item-->
    </ul>
</li>
<!--/FOR:admin_menu-->
```

---

### IF / ELSIF / ELSE

Conditionally displays blocks based on a variable's value. Condition blocks across the entire template engine rely on a **deterministic ID** architecture.

**Important constraints and rules:**

- `eval` is not used; file checks or complex logical operators such as `&&`, `||`, `==` are not allowed in templates.
- Only **truthy/falsy** evaluation is performed (considered true if defined, non-empty, or non-zero).
- **Mandatory Deterministic ID:** The `id` defined in the opening `<!--IF:id:condition-->` must be **identical** in the following `<!--ELSIF:id:condition-->`, `<!--ELSE:id-->`, and `<!--/IF:id-->` tags. Legacy ID-less `<!--ELSE-->` or `<!--/IF-->` syntax is strictly invalid.
- The colon (`:`) separator is mandatory in the opening tag as well as in `ELSE` and `/IF` closing tags.

**Basic usage (IF / ELSE):**

```html
<!--IF:control:$view->{has_discount}-->
  <span class="badge">Discounted!</span>
<!--ELSE:control-->
  <span class="badge">List Price</span>
<!--/IF:control-->
```

**Chained condition (ELSIF):**

```html
<!--IF:user_statu:$view->{role}->{admin}-->
  Admin Panel
<!--ELSIF:user_statu:$view->{is_guest}-->
  Guest User
<!--ELSE:user_statu-->
  Registered Member
<!--/IF:user_statu-->
```

**Negation (`!`) is supported:**

```html
<!--IF:check:!$view->{is_logged_in}-->
  Please log in.
<!--/IF:check-->
```

**Array Indices and Complex Fields:**

Index-based fields in loop or model arrays (e.g., `$data->[29]` or `$data->[10]->[2]`) can be passed directly as condition variables:

```html
<!--FOR:katalog-->
  <!--IF:salable_statu:$data->[29]-->
    <a href="$view->{url}->{add_basket}&id=$data->[0]" class="btn btn-primary">Add to Cart</a>
  <!--ELSE:salable_statu-->
    <a href="$view->{url}->{add_notify}&id=$data->[0]" class="btn btn-warning">Notify When Available</a>
  <!--/IF:salable_statu-->
<!--/FOR:katalog-->
```

---

## 6. Variables

- Variables are used in templates with `$view->{}`; in the controller, they are assigned via `$tpl->{view}->{}`.
- Variables inside a `FOR` loop are used in templates with `$data->{}`.
- Variables must be **at least one hash/array ref** deep. Direct scalar, hash, or array variables are not accepted. For example, `$view` alone is not rendered, whereas `$view->{title}` is rendered.
- Using a literal `$` sign in templates is **safe**. Apart from root variables (`view`, `data`) and `allowed_vars`, any `$` sign is left untouched. For example, jQuery usage works without issue; if `$example` appears in a template, it remains as is.

### Chained access examples

```text
$view->{url}->{home}
$view->{url}->{login}->[2]
$view->{img}->{logo}->{small}
$data->{records}->[0]->{name}
```

> **CAUTION:** Always write the full `->` arrow in template variables.
> - Correct: `$view->{url}->{login}`
> - Incorrect: `$view->{url}{login}`

---

## 7. Controller Side

```perl
# Data preparation
$tpl->{view}->{title}  = "Home";
$tpl->{view}->{count}  = scalar @records;
$tpl->{loop}->{items}  = \@records;  # For FOR loop

# SLOT declaration (must be done before rendering header.htm and footer.htm)
# Global defaults are already defined at the router/base layer.
# If page-specific (controller) overrides or additional slots are needed:
$tpl->set_slot('main_area',             'core/catalog_4x2_area');
$tpl->set_slot('right_block',           'catalog/widget/most_product');
$tpl->set_slot('content_before_banner', 'core/content_before_banner');
$tpl->set_slot('product_modal',         'core/product_detail_modal');

# Output (via OOP $ctx in Controller)
$ctx->http->header();                 # Sends/buffers HTTP headers
$ctx->page_head();                    # Renders header.htm (SLOTs are resolved here)
$ctx->http->print( $tpl->load_template("catalog/widget_toplist", $ctx->web->widget) );
$ctx->page_foot();                    # Renders footer.htm and calls finalize()
```

> **Important:** `$tpl->{_slots}` values must be assigned **before** calling `$http->header()`; otherwise SLOT tags remain empty.

**Global default flow:** `set_slot` is called once at the router/base layer; that slot arrives populated in all actions. To show a different widget in a specific action, call `set_slot('slot_id', 'new_template', 'reset')`.

### 7.1 Widget Controller and Domain Manifest Architecture

Data preparation logic (controller code) for a module's widget must never be written inside the page's action controller. Module and widget responsibilities are kept separate.

#### How It Works:
1. **Declaration in Domain Manifest (`Manifest.pm`):**
   The domain manifest declares the widget controller class, widget definitions (list of hashrefs; `id` is required), and default slots:
   ```perl
   # Return value of manifest() inside Catalog/Manifest.pm:
   widget_controller => 'Catalog::View::Widget',
   widgets           => [
       { id => 'catalog/widget/side_tree_menu', name => 'Category Menu', compatible_slots => [qw(content_left)] },
       { id => 'catalog/widget/most_product',   name => 'Best Sellers',  compatible_slots => [qw(content_right)] },
   ],
   slots => {
       content_left => 'catalog/widget/side_tree_menu',
   },
   ```
2. **Widget Controller Module (`$Domain/View/Widget.pm`):**
   Contains a method whose name matches the last segment (`widget_id`) of the corresponding widget template:
   ```perl
   package Catalog::View::Widget;
   use Misk::Pragma;

   sub new {
       my ( $class, $ctx ) = @_;
       $ctx //= Misk::Apps->instance();
       return bless { ctx => $ctx }, $class;
   }

   # Called when 'catalog/widget/side_tree_menu' is loaded
   sub side_tree_menu {
       my ($self) = @_;
       my $ctx = $self->{ctx};
       # Read categories from database and populate the loop:
       $ctx->{tpl}->{loop}->{category_menu} = \@categories;
   }

   # Called when 'catalog/widget/most_product' is loaded
   sub most_product {
       my ($self) = @_;
       my $ctx = $self->{ctx};
       $ctx->{tpl}->{loop}->{most_product} = \@products;
   }
   ```
3. **Template Loading and Automatic Controller Trigger:**
   At the application layer, the widget object is loaded (`my $widget_obj = $run->use_module("$Domain::View::Widget", $ctx);`) and passed to the template engine:
   ```perl
   $tpl->load_template("$domain/widget/$widget_id", $widget_obj);
   ```
   When `load_template` runs, the template engine inspects the last segment of `template_id` (`$widget_id`) as a method name (`$widget_obj->can($widget_id)`). If present, it automatically invokes that method as the widget controller.

4. **Usage Inside Action Controller:**
   The page controller (`SiteCatalog.pm`) only assigns slots; it does not touch the widget's internal data or loops:
   ```perl
   $tpl->set_slot( 'content_left', 'catalog/widget/side_tree_menu' );
   $tpl->set_slot( 'content_left', 'catalog/widget/most_product' );
   ```

---

## 8. URL and Image Paths Rule

Templates **do not use** `$path->{}`. All URLs and image paths are provided by the controller under `$tpl->{view}` via two standard sub-hashes.

When the application's site view/widget controller (`$widget`) is loaded, `url => { site => { ... } }` definitions from active domain manifests are dynamically populated under `$view->{url}`. Domain widget controllers and widget definitions are bound to the `$widget` object from declarative `widget_controller` / `widgets` / `slots` fields in domain `Manifest.pm` files via `Misk::Template::Slot->init($ctx, $widget)`. The `$widget` object should be passed as the second argument to `load_template`:

```perl
print $tpl->load_template("template_id", $widget);
```

### `$view->{url}` - Navigation links

| Key | URL |
| --- | --- |
| `$view->{url}->{base}` | Site base URL (for form action) |
| `$view->{url}->{member}` | Member panel |
| `$view->{url}->{login}` | Login page |
| `$view->{url}->{logout}` | Logout |
| `$view->{url}->{member_form}` | New member registration / member form |
| `$view->{url}->{sepet}` | Cart page |
| `$view->{url}->{orders}` | My orders |
| `$view->{url}->{add_basket}` | Add to cart (base URL for JS) |
| `$view->{url}->{irtibat}` | Contact form |
| `$view->{url}->{soncikan}` | New releases toplist |
| `$view->{url}->{kampanyali}` | On-sale toplist |
| `$view->{url}->{editorden}` | Editor's picks toplist |
| `$view->{url}->{topseller}` | Best sellers toplist |
| `$view->{url}->{sozlesme_uyelik}` | Membership agreement |
| `$view->{url}->{sozlesme_satis}` | Sales and delivery terms |
| `$view->{url}->{sozlesme_iade}` | Return and cancellation policy |
| `$view->{url}->{sozlesme_gizlilik}` | Privacy policy |

*(Note: The actual list of these addresses is dynamically populated from `url->{site}` definitions in active domain manifests.)*

### `$view->{img}` - Image and theme paths

| Key | Returns |
| --- | --- |
| `$view->{img}->{base}` | `/images` (general image base) |
| `$view->{img}->{banner}` | `/images/banner` |
| `$view->{img}->{catalog}` | `/images/catalog` |
| `$view->{img}->{thm}` | `/template/site/<theme>` (theme asset base) |
| `$view->{img}->{logo}` | `/images/<site_id>-logo.png` |

### Module-specific URLs

Page-specific URLs not present in core slot templates are set in the relevant controller's own action sub using `$ctx->rtr->link(...)`:

```perl
$ctx->{tpl}->{view}->{url_review_post} = $ctx->rtr->link('catalog/review_post', $id);
$ctx->{tpl}->{view}->{url_review}      = $ctx->rtr->link('catalog/review', $id);
```

### Template usage examples

```html
<!-- Form action -->
<form action="$view->{url}->{base}">

<!-- Navigation link -->
<a href="$view->{url}->{login}">Log In</a>
<a href="$view->{url}->{sepet}">My Cart</a>

<!-- Logo -->
<a href="$view->{url}->{base}">
  <img src="$view->{img}->{logo}" alt="logo" />
</a>

<!-- Banner photo -->
<img src="$view->{img}->{banner}/$view->{hero_banner_static}->{img}" />

<!-- Theme icon -->
<img src="$view->{img}->{thumb}/assets/img/icon-img/service-1.png" />

<!-- Add to cart in JS -->
<script>
function add_basket(id) {
    window.location.href = "$view->{url}->{add_basket}&id=" + id + "&adet=1";
}
</script>
```

**Assignments in Controller:**

```perl
$tpl->{view}->{img}->{banner}        = "/images/banner";
$tpl->{view}->{img}->{catalog}       = "/images/catalog";
$tpl->{view}->{hero_banner_static}   = "foo bar";
$tpl->{view}->{url}->{base}          = "site/url";
$tpl->{view}->{img}->{logo}          = "logo/image";
$tpl->{view}->{img}->{thumb}         = "img/thumb/path";
```

---

## 9. Slot Map - header.htm / footer.htm

`header.htm` and `footer.htm` together form the page skeleton. Slot names are **position-based** — they describe **where** they sit on the page, not what content fills them. Business logic (products, social media, newsletter, etc.) is not reflected in slot names; those decisions live in the controller or template file.

```text
page
 │
 ├── overlay                 ← floating/fixed UI (whatsapp, live chat, cookie bar, etc.)
 │
 ├── <header>
 │   ├── topbar_left        ← top bar left (social icons, language/currency selector, etc.)
 │   ├── topbar_right       ← top bar right (login, member, account links, etc.)
 │   ├── header_left        ← middle area left (logo)
 │   ├── header_center      ← middle area center (search)
 │   ├── header_right       ← middle area right (cart, user icons)
 │   └── main_menu          ← main navigation menu
 │
 ├── hero                    ← full-width area below header (slider, hero banner)
 │
 ├── <section.home-main-area>
 │   ├── sidebar_left        ← left sidebar (optional; template includes its own col wrapper)
 │   ├── content_top         ← strip above content (mini banner, breadcrumb, etc.)
 │   ├── [page_head() output]
 │   ├── content_bottom      ← widget list below content
 │   ├── sidebar_right       ← right sidebar
 │   └── section_bottom      ← full-width below section
 │
 ├── footer_before           ← full-width strip before footer
 │
 ├── <footer>
 │   ├── footer_cols         ← footer column contents
 │   └── footer_bottom       ← copyright / bottom bar
 │
 └── modal                   ← page overlay layer (modal, drawer, etc.)
```

### Global defaults (Router / base layer)

> The outline suggested here is not a strict rule, just an example. Place some of these in `header.htm` and others in `footer.htm`.

| Slot | Global default | Description |
| --- | --- | --- |
| `overlay_top` | `core/overlay_top` | At the top of the page, inside body |
| `topbar_left` | `core/topbar_left` | Top bar left column |
| `topbar_right` | `core/topbar_right` | Top bar right column |
| `header_left` | `core/header_by_logo` | Logo area |
| `header_center` | `core/header_by_search` | Search box |
| `header_right` | `core/header_right` | Cart and user icons |
| `main_menu` | `core/main_menu` | Main navigation |
| `content_hero` | - | Populated per action |
| `content_left` | - | Populated per action |
| `content_top` | - | Populated per action |
| `content_bottom` | - | Populated per action |
| `content_right` | - | Populated per action |
| `content_after` | - | Populated per action |
| `footer_before` | `core/footer_before` | Quote + social strip |
| `footer_left` | `core/footer_left` | Footer column contents |
| `footer_center` | `core/footer_center` | Footer column contents |
| `footer_right` | `core/footer_right` | Footer column contents |
| `footer_after` | `core/footer_after` | Copyright bar |
| `overlay_bottom` | - | At the bottom of the page, populated per action |

### Render flow and slot resolution order

```text
Router/Base layer:
  $tpl->set_slot('...', '...', 'global')  ← global defaults (overlay, top_bar_*, header_*, footer_before, footer_*)
         ↓
Action/Controller:
  $tpl->set_slot('...', '...', 'reset')   ← optional: override by clearing default
         ↓
$http->header()            ← renders header.htm: resolves overlay → header_* → hero → content_top
         ↓
page_head() / content template  ← page-specific template (fills inside col-12)
         ↓
page_foot()               ← renders footer.htm: resolves content_bottom → sidebar_right →
                             section_bottom → footer_before → footer_* → modal
```

### Controller examples

**Catalog home page (`Site::Catalog::main_index`):**

```perl
# Top area (overlay, header_*, footer_before, footer_*) comes from global defaults
$tpl->set_slot('content_hero',   'core/content_hero');
$tpl->set_slot('content_top',    'core/content_top_banner');
$tpl->set_slot('content_bottom', 'core/content_bottom');
$tpl->set_slot('content_right',  'core/content_right');
$tpl->set_slot('content_after',  'core/content_after');
$tpl->set_slot('modal',          'core/product_detail_modal');
$http->header();
```

**Overriding Hero:**

```perl
# No global default; use a different slider
$tpl->set_slot('hero', 'catalog/hero_slider', 'reset');
$http->header();
```

**Modal for product detail page (`Site::Catalog::product`):**

```perl
$tpl->set_slot('modal', 'core/product_detail_modal');
$http->header();
```

---

## 10. Differences Between TEMPLATE and SLOT

Template partials can also be used dynamically and recursive `TEMPLATE` structures can be very handy. However, the two mechanisms have different responsibilities:

| Feature | SLOT | TEMPLATE |
| --- | --- | --- |
| Responsibility | Concerned with the **overall layout** of the template | Concerned with loading **template partials** |
| Management | Managed by the **Controller** | Managed by **HTML templates** |
| Controller intervention | Fully controlled via `set_slot` | Cannot be altered from the Controller |

---

## 11. `cache_this` - Caching

Enables in-memory caching of template content; disk reads are not repeated. Simply add the tag anywhere in the file. It is especially useful for frequently repeated small snippets.

```html
<!--cache_this-->
```

---

## 12. Extension Guide

### Adding a SLOT-based widget to a new page

1. Add the placeholder to `header.htm` or the target template:

   ```html
   <!--SLOT:my_widget-->
   ```

2. If you want it shown site-wide, add a global default at the router/base layer:

   ```perl
   $tpl->set_slot('my_widget', 'catalog/my_widget_template', 'global');
   ```

3. If you want it shown only in a specific action, add it to that controller:

   ```perl
   $tpl->set_slot('my_widget', 'catalog/my_widget_template');
   $http->header();
   ```

4. Create `template/<site>/catalog/my_widget_template.htm`.

> Widget templates are stored in their module's folder; there is no need for a separate wrapper file under `core/`. If no global default is defined and the action does not declare it either, the slot becomes an empty string — the shared template remains unchanged.

---

## 13. Common Mistakes and Things to Watch Out For

1. **Space at start of tag:** `<!-- TEMPLATE:...-->` is not recognized; it must be written without spaces as `<!--TEMPLATE:...-->`.
2. **Missing `->`:** `$view->{url}{login}` will not work; write `$view->{url}->{login}`.
3. **Scalar root variable:** Direct scalar values are not accepted; the variable must be at least one hash/array ref deep (`$view->{title}`, not `$view`).
4. **Assigning slots too late:** `set_slot` calls must be made **before** `$http->header()`; otherwise SLOT tags remain empty.
5. **Single-piece template risk:** Prefer using `header` and `footer`. In a single-piece template, widgets in the footer may be rendered prematurely.
6. **`$path->{}` is not used in templates:** All URL and image paths are provided via `$view->{url}` and `$view->{img}`.
7. **Nested FOR loop id rule:** On the template side, the child loop's id must be `parent_id` + `_item`, and on the controller side, the inner list must be stored under each item's `records` key.
8. **INCLUDE deduplication:** An INCLUDE block with the same id is rendered only once; this is intentional to prevent libraries like jQuery from being included multiple times.
9. **IF limitations:** `IF` blocks do not support `eval`, file checks, or logical operators; only truthy/falsy and `!` negation are supported.
10. **If a slot is not declared:** The tag is replaced with an empty string; even if assigned later, this does not change — make sure to declare the slot before using it.
11. **Mandatory Deterministic ID:** In `<!--IF:id:...-->` blocks, the exact same `:id` must appear in `<!--ELSE:id-->` and `<!--/IF:id-->` closing tags. ID-less `<!--ELSE-->` or `<!--/IF-->` usage is strictly invalid.
12. **Widget Controller Responsibility:** Data preparation logic for a widget must be written as a method named after the widget id inside the corresponding Domain Widget Controller module (`$Domain::View::Widget`) declared in the Manifest, not inside the page action controller.

---

This guide covers `Misk::Template` end-to-end, both on the template tags side and on the controller side. Let me know if you would like to dive deeper into a specific section (such as slot architecture, FOR loops, or INCLUDE redirection) or prepare a sample template + controller skeleton for a real page.
