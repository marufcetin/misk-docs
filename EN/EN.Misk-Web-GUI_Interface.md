# TEMPLATE READY FUNCTIONS: Misk::Web::GUI

## 1. GUI Overview and Architecture
- `$gui` is an instance of `Misk::Web::GUI` (accessed via `$ctx->gui` or `$run->use_module("Misk::Web::GUI", $ctx)`).
- `$gui` generates template-based components in the MVC architecture, eliminating the need to write raw HTML strings or nested table structures inside Controller classes.
- `$gui` uses the `Misk::Template ($tpl)` engine. Its output is 100% compatible with the template system and the active theme (Admin / Site).

### CSS-Framework Agnostic Design and Template Engine Separation
> [!IMPORTANT]
> **GUI does NOT depend on Bootstrap or any other CSS library.**
> Bootstrap is only used as a reference CSS library in the project's current default templates (`template/$role/$theme/gui/*.htm`).
> 
> - `Misk::Web::GUI` is purely a semantic interface and data bridge (Facade) layer.
> - When methods like `$gui->card(...)`, `$gui->menu_2blok(...)`, `$gui->line_col(...)`, or `$gui->table_view(...)` are called in Controller code, no CSS framework is enforced on the Perl side.
> - The resulting HTML structure and CSS classes (e.g. Bootstrap `card`, `col-6`, `d-flex` or Tailwind `bg-white rounded shadow`, `w-1/2`, `flex justify-between`) **are determined entirely by the corresponding theme template**.
> - If template documents are authored with **Tailwind CSS**, for example, all GUI output automatically becomes Tailwind-compatible **without changing any Perl code** in Controllers.

### Page Output Lifecycle
In Controller methods, the standard page lifecycle via `$ctx = $self->{ctx} // Misk::Apps->instance()` is:
```perl
my $http = $ctx->http;
my $gui  = $ctx->web->gui; # or $ctx->gui

$http->header();
$ctx->page_head();    # or $ctx->page_head('mini')
my $out = '';
# ... build $out with $gui components ...
$http->print($out);
$ctx->page_foot();    # or $ctx->page_foot('mini')
```
*(Note: `$ctx->page_foot()` prints output directly and calls `finalize()`; it must NOT be used as `$out .= $ctx->page_foot();`).*

---

## 2. Headers and Dividers

### Headings (`header1` - `header6`)
Creates semantic heading components from level 1 to 6.
```perl
# Standard heading
$out .= $gui->header1("Order Management");

# With options (id, class, etc.)
$out .= $gui->header2("Company Registration Wizard", { id => "company_hdr", class => "text-center mt-2 mb-3" });

# With subtitle: text after <br> is automatically wrapped in <small>
$out .= $gui->header3("Product List<br>Active products in stock");
```

### Horizontal Rules and Alignment
```perl
$out .= $gui->hr();                         # Standard <hr>
$out .= $gui->header_hr("General Settings");# Heading with a horizontal rule above it
$out .= $gui->div_center($content);         # Wrapper that centers content
```

---

## 3. Two-Block Layout and Navigation (`Layout & Navigation`)

### Two-Block Layout (`menu_2blok`)
Used for page headers, filter bars, left/right toolbars, and side-by-side split displays (`d-flex justify-content-between` in the default template, `flex justify-between` in a Tailwind template).
```perl
# Title or button on the left, counter or action link on the right
$out .= $gui->menu_2blok(
    "<b>Order Tracking List</b>",
    "<span class='text-muted small'>New orders: $ocount</span>"
);

# Usage with link and filter
$out .= $gui->menu_2blok(
    $gui->print_link("Add New Record", "/admin/catalog/prod_form", { icon => "plus", class => "btn btn-primary btn-sm" }),
    "Total Records: $count",
    7, 5
);
```

### Flat Menu (`menu_flat`, `menu_flat2`)
Button/action bars placed above record lists and tables.
```perl
my @menu_flat = (
    [ "/admin/catalog/prod_form", "Add New Product", "", "plus" ], # [ link, title, is_active, icon ]
    [ "/admin/catalog/wizard/prod_import", "Bulk Import", "", "upload" ],
);
$out .= $gui->menu_flat(@menu_flat);
```

---

## 4. Card and Grid Components (`Cards & Grid`)

### Single Card (`card`)
Generates a card component with a clean interface. Card body, header, and footer are formatted according to the theme template.
```perl
# Simple card
$out .= $gui->card("Card Title", $card_content);

# Card with options (style: primary | secondary | success | danger | warning | info | dark | light)
$out .= $gui->card(
    "Customer Information",
    $card_content,
    {
        style  => "primary",        # Status/accent color
        class  => "shadow-sm mb-3", # Additional style classes
        footer => "<small class='text-muted'>Last updated: 2026-09-14</small>",
    }
);
```

### Card Group (`card_group`)
Groups multiple cards side by side in equal columns.
```perl
my $card1 = $gui->card("Active Orders", "<h3>24</h3>", { style => "success" });
my $card2 = $gui->card("Pending Supply", "<h3>5</h3>", { style => "warning" });
my $card3 = $gui->card("Return Requests", "<h3>1</h3>", { style => "danger" });

$out .= $gui->card_group($card1, $card2, $card3);
```

### Row and Column Grid (`line_row`, `line_col`)
Builds a responsive column grid without manually writing HTML tags:
```perl
my @cols;
foreach my $order (@orders) {
    my $card = $gui->card( $order->{title}, $order->{detail}, { class => "shadow-sm" } );
    # col=6 for 2-column layout, col=4 for 3-column, col=3 for 4-column
    push @cols, $gui->line_col($card, 6);
}
# Wraps all columns inside a row template:
$out .= $gui->line_row(@cols);
```

---

## 5. Table Views (`table_view`)

`table_view` is the centerpiece of list displays in Misk applications. It features flexible row and cell metadata hashref support at the engine level.

### 5.1. Simple Direct Usage (`lines` mode)
`table_view` takes a single hashref (`\%table`); it supports `head`, `lines`, and an optional submenu (`menu`):
```perl
my @head = ( "Qty", "Product Name", "Brand / Company", "Barcode", "Shelf" );
my @lines;

foreach my $product (@products) {
    push @lines, [
        $product->{qty},
        $product->{name},
        $product->{company},
        $product->{barcode},
        $product->{shelf},
    ];
}

$out .= $gui->table_view({
    head  => \@head,
    lines => \@lines,
    menu  => [ [ "/admin/catalog/prod_form", "Add New Product" ] ], # optional
});
```

### 5.2. Row Metadata Support (`<tr>` Attributes via `table_hash_ref`)
If the **first element** of a row array is given as a hashref (without `content`, `value`, or `text` keys), that hashref is applied as attributes (`class`, `style`, `id`, `onclick`, etc.) on the row's `<tr>` tag:
```perl
push @lines, [
    { class => "table-danger fw-bold", id => "row_123" }, # <-- TR attributes
    "Urgent", "Critical Stock Alert", "Warehouse 1"
];

push @lines, [
    { class => "table-success" },                        # <-- TR green background
    "Normal", "Stock OK", "Warehouse 2"
];
```

### 5.3. Cell-Level Metadata (`<td>` Colspan, Rowspan, Color, and Alignment)
Cells can be plain scalar values or hashrefs with advanced attributes:
```perl
# Group Header Row (Row spanning all columns):
push @lines, [
    { class => "table-secondary fw-bold text-center" },      # TR class
    { content => "Marmara Region Orders", colspan => 5 }     # TD colspan
];

# Custom aligned or styled cells:
push @lines, [
    { content => "12", align => "center" },
    "Product Name",
    { content => "350.00 TRY", align => "end", class => "text-success fw-bold" },
    { content => "No Details", colspan => 2, align => "center" },
];
```

*(Note: The declarative `cols` + `records` mode with bulk selection checkboxes and model/array index mapping is only available in `table_form` below; for `table_view`, rows are prepared in `lines` and link/action cells are placed via `print_link`.)*

---

## 6. Form Tables (`table_form`)

Used for inline data entry, bulk updates (stock, price, discount comparison, etc.), and selection tables. `table_form` also takes a single hashref (`\%table`), defining form settings under `form => { ... }`, buttons under `actions => [ ... ]`, and supporting both `lines` and declarative `cols` + `records` modes.

```perl
# A. Direct lines mode
my @lines;
foreach my $item (@items) {
    push @lines, [
        $item->{name},
        $item->{current_stock},
        $gui->form_input({ type => 'number', name => "stock_$item->{id}", value => $item->{new_stock}, bare => 1, size => 'sm' }),
    ];
}

$out .= $gui->table_form({
    form => {
        id     => "stock_form",
        action => "/admin/accounting/stock/stock_move",
        method => "post",
        hidden => { warehouse_id => $warehouse_id },
    },
    head    => [ "Product", "Current", "New Stock" ],
    lines   => \@lines,
    actions => [
        { type => 'submit', label => 'Save Changes', name => 'action', value => 'save', class => 'primary', pos => 'bottom' },
    ],
    pagination => $pagination_html,
});

# B. Declarative cols + records + check_all mode
$out .= $gui->table_form({
    form => {
        id     => "bulk_form",
        action => "/admin/catalog/wizard/prod_bulk_action",
        method => "post",
    },
    head => [ { type => 'check_all' }, "ID", "Product Name", "New Price" ],
    cols => [
        { type => 'checkbox', field => 0, name => 'ids' },
        { type => 'view',     field => 0 },
        { type => 'view',     field => 1 },
        { type => 'text',     field => 3, name => 'price_%s', size => 'sm' },
    ],
    records => \@records,
    actions => [
        { type => 'submit', label => 'Bulk Update', pos => 'both' },
    ],
});
```

---

## 7. Form Controls

Standard forms are built with `$gui->form_start`, `$gui->form_input`, and `$gui->form_end`.

### 7.1. Starting and Ending a Form
```perl
$out .= $gui->form_start("form_id", {
    size   => "full|big|medium|small", # Form width
    action => "/admin/catalog/prod_process",
    ftype  => "multipart",             # When file upload is included
    method => "POST",
});

# ... form_input fields ...

$out .= $gui->form_end();
```

### 7.2. Standard Form Fields (`form_input`)
```perl
# Text
$out .= $gui->form_input("Username", "text", "username", $val, [], "required minlength='3'");

# Password
$out .= $gui->form_input("Password", "password", "pass", "", [], "required minlength='6'");

# Email & Number
$out .= $gui->form_input("Email", "email", "email", $val, [], "required email");
$out .= $gui->form_input("Quantity", "number", "qty", 1, [], "min='1' max='100'");

# Dropdown (Select)
my @cities = ( ["", "Select"], ["34", "Istanbul"], ["06", "Ankara"] );
$out .= $gui->form_input("City", "select", "city", "34", \@cities, "required");

# Radio Buttons (Radio & Radio Inline)
my @genders = ( ["M", "Male"], ["F", "Female"] );
$out .= $gui->form_input("Gender", "radio_inline", "gender", "M", \@genders);

# Checkboxes (Checkbox & Checkbox Inline)
my @roles = ( ["admin", "Admin"], ["editor", "Editor"] );
$out .= $gui->form_input("Roles", "checkbox_inline", "roles", "admin", \@roles);

# Textarea & Summernote Editor
$out .= $gui->form_input("Description", "textarea", "description", $text, [], "rows='4'");
$out .= $gui->form_input("Content", "summernote", "content", $html, [], "required");

# File Upload
$out .= $gui->form_input("Product Image", "file", "image", "", [], "");

# Hidden Field and Submit
$out .= $gui->form_input("", "hidden", "id", $id, [], "");
$out .= $gui->form_input("", "submit", "", "Save", [], "class='btn btn-primary'");

# Save/Close & Save/Cancel buttons for Popups
$out .= $gui->form_input("", "submitclose", "submit", "Save and Close", []);
$out .= $gui->form_input("", "submitcancel", "submit", "Save", []);
```

### 7.3. Special Selection Inputs (Popup / Ajax / Modal)
```perl
# Searchable list selection popup:
$out .= $gui->form_input(
    "Manufacturer", "selectbyfind", "producer", $company_id,
    [ [ "form_id", "producer" ], [ "catalog_producer", 2 ], [ "Select Manufacturer", "" ] ],
    "required"
);

# Category tree selection popup:
$out .= $gui->form_input(
    "Category", "selectbylist", "category", $cat_id,
    [ [ "form_id", "category" ], [ "catalog_category", 2 ], [ "Select Category", "" ] ],
    "required",
    1 # Multi-select
);
```

---

## 8. Search Forms

### 8.1. Quick In-Table Search (`form_search`)
Adds a convenient search box above a module's index list:
```perl
# Assigned to $tpl->{view}->{page}->{searchbox} to display in template
$tpl->{view}->{page}->{searchbox} = $gui->form_search(
    "search_firm",      # Form name
    "catalog",          # Module ($mod)
    "producer_index",   # Action ($op)
    "Search company...",# Placeholder text
    { status => "active" } # Optional extra hidden parameters
);
```

### 8.2. Advanced Filtered Search (`search_form2`)
Multi-parameter search box with a dropdown filter:
```perl
my %search = (
    placeholder => "Search order or member...",
    select => {
        id     => "search_type",
        name   => "search_type",
        option => [ [ "order", "Order No" ], [ "member", "Member Name" ] ]
    },
    hiddens => [ [ "op", "order_list" ], [ "mod", "sales" ] ],
);
$out .= $gui->search_form2(\%search);
```

---

## 9. Alerts and Status Badges

### Alert Messages (`alert_message`)
Creates error, success, or info alert boxes.
```perl
# Standard alert boxes
$out .= $gui->alert_message("Operation completed successfully.", "success");
$out .= $gui->alert_message("Please fill in the required fields!", "danger");

# Sized usage
$out .= $gui->alert_message(
    "Order is being prepared.",
    { type => "warning", size => "medium" } # size: small | medium | big | full
);
```

### Status Badges (`print_label`)
Badges that visualize record statuses (Active, Inactive, Pending, etc.):
```perl
# label types: success | danger | warning | info | primary | secondary
$out .= $gui->print_label("PAID", "success");
$out .= $gui->print_label("PENDING", "warning");
$out .= $gui->print_label("CANCELLED", "danger");
```

---

## 10. Links, Icons, and Helpers

### Links (`print_link`)
Links with icons, confirmation dialogs, or button styling:
```perl
# Standard link with icon
$out .= $gui->print_link("Edit", "$admin_url?op=edit&id=$id", { icon => "edit" });

# Delete link with confirmation
$out .= $gui->print_link(
    "Delete",
    "$admin_url?op=del&id=$id",
    {
        icon    => "trash",
        class   => "btn btn-danger btn-sm",
        onclick => "return confirm('Are you sure you want to delete this record?');"
    }
);
```

### Icons (`print_icon`)
```perl
$out .= $gui->print_icon("check", "lg"); # Icon name and size
```

---

## 11. Record Info / Detail Pages (`view_info`)
Displays a record's details (attributes, photos, side action menu) in a clean grid layout:
```perl
my $record_info = {
    header1 => "Customer Profile Card",
    lines   => [
        [ "Customer Name", $member->[2] ],
        [ "Email",         $member->[3] ],
        [ "Phone",         $member->[4] ],
        [ "Balance",       $gui->print_label("$balance TRY", "success") ],
    ],
    menus   => [
        [ "$admin_url?op=member_form&id=$id", "Update Details", "edit" ],
        [ "$admin_url?op=member_orders&id=$id", "Order History", "shopping-cart" ],
    ],
};
$out .= $gui->view_info($record_info);
```

---

## 12. Printable Reports and Pagination

### Letterhead List (`antetli_liste`)
Used for letterhead outputs such as invoice lists, shipping/supply manifests, and official stock reports:
```perl
my $letterhead = {
    head_brand => $ctx->cfg('site_name') || "Company Name",
    head_page  => "Daily Stock Delivery List",
    desc_left  => "Prepared by: Warehouse Manager",
    desc_right => "Date: 2026-09-14",
};

my $head = [ "Qty", "Product", "Shelf Code", "Barcode" ];
my @list = (
    [ "5", "Programming with Perl", "A-12", "978123456789" ],
    [ "2", "Modern Web Architecture", "B-04", "978987654321" ],
);

$out .= $gui->antetli_liste($letterhead, $head, @list);
```

### Pagination (`pagenation`)
```perl
# Pass $start, $limit, $count, and target link URL:
$out .= $gui->pagenation($start, $limit, $count, "$admin_url?op=$op");
```

---

## 13. Refactoring and Migration Guide

When modernizing legacy code, observe the following mappings:

| Legacy / Incorrect Pattern | Modern `$gui` Equivalent |
| :--- | :--- |
| `<table width='100%'><tr><td>Left</td><td align='right'>Right</td></tr></table>` | `$gui->menu_2blok($left, $right)` |
| `<table class='table'>...manual tr/td loop...</table>` | `$gui->table_view({ head => \@h, lines => \@l })` |
| `<form><table class='table'>...inputs...</table><input type=submit></form>` | `$gui->table_form({ form => { action => $url }, head => \@h, lines => \@l, actions => [...] })` |
| `<tr class='table-danger'>...` (conditional row color) | Prepend `{ class => 'table-danger' }` hashref to `@line` |
| `<td colspan='5'><b>Group Header</b></td>` | `{ content => 'Group Header', colspan => 5, class => 'table-secondary' }` |
| `<div class='card'><div class='card-body'>...</div></div>` | `$gui->card($title, $content, \%opts)` |
| `<tr><td width='50%'>1</td><td width='50%'>2</td></tr>` | `$gui->line_row( $gui->line_col($c1, 6), $gui->line_col($c2, 6) )` |
| `<span class='badge bg-danger'>...</span>` | `$gui->print_label($text, "danger")` |
| `<a href='...'><i class='fa fa-edit'></i> Edit</a>` | `$gui->print_link("Edit", $url, { icon => "edit" })` |
| `$out .= page_foot(); $http->print($out);` | `$http->print($out); $ctx->page_foot();` (Output lifecycle rule) |
