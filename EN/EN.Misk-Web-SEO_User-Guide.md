# Misk::Web::SEO User Guide

**Related Module:** `Misk::Web::SEO` (`lib/Misk/Web/SEO.pm`)  
**Access:** `$ctx->web->seo` (or `$run->use_module('Misk::Web::SEO', $ctx)`)  
**See Also:** [Web Guide](EN.Misk-Web_User-Guide.md) | [Site Apps Guide](EN.Misk-Apps-Site_User-Guide.md) | [Template Guide](EN.Misk-Template_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Overview

`Misk::Web::SEO` prepares page meta tags (`title`, `description`, `keywords`, `robots`), canonical URLs, mobile titles, OpenGraph tags, and product schema meta fields, writing them into the template engine's `$tpl->{view}->{meta}` and `$tpl->{view}->{page}` structures.

```perl
my $seo = $ctx->web->seo;
```

---

## 2. `set_metatag(%args)`

> **Important Contract:** `set_metatag` takes **named pairs (`%args`)**, not positional arguments. Once `$tpl->{view}->{meta}->{ok}` is set on the template side, subsequent automatic calls will not overwrite existing meta information.

```perl
$ctx->web->seo->set_metatag(
    title     => 'War and Peace',
    desc      => 'Tolstoy classics and world literature...',
    keys      => 'tolstoy, classic, novel',
    page      => 2,
    canonical => 'https://example.com/book/war-and-peace.html',
    image     => 'https://example.com/img/catalog/123.webp',
    type      => 'article',
    robot     => 'index,follow',
    count     => 42,
);
```

### Supported `%args` Keys

| Key | Default / Source | Description |
|---|---|---|
| `title` | `site_title` / `site_name \| site_brand` | Page title (HTML/quotes stripped; appends `- Page N` if `page > 1` and `\| $site_name` if needed) |
| `desc` | `main_desc` / `site_brand` | Meta description (truncated at word boundary to `160` characters) |
| `keys` | `main_keys` + site/title words | Deduplicated via `AmberDB::Locale->normalize` + `array_nodup` (`limit_keys = 15`, longer than 2 chars) |
| `page` | `0` | Page number (appends page info to title and description if `> 1`) |
| `table` & `data` | Optional table name and `@records` arrayref | Automatically generates title, description, and keywords from the table's `view_block` / `seo_block` columns when explicit arguments are omitted |
| `robot` / `robots` | `'index,follow'` | `robots` meta directive |
| `canonical` | Request URI + `path.site_url` / `cfg.site_url` / `path.base_url` | Canonical URL and OpenGraph `og_url` default. If site URL is unconfigured (CLI/unit tests), only `request_uri` or `'/'` is used |
| `type` | `'website'` | `og_type` value |
| `image` | - | `og_image` image URL |
| `count` | `$tpl->{view}->{count}` | Appends `($cnt)` to `$view->{mobile}->{title}` in mobile view |

### Generated Template Fields (`$tpl->{view}`)

* `$view->{meta}->{title}`, `desc`, `keys`, `robot`, `ok = 1`
* `$view->{meta}->{og_title}`, `og_desc`, `og_type`, `og_url`, `og_image`, `canonical`
* `$view->{page}->{title}` (clean in-page title)
* `$view->{mobile}->{title}` (on mobile requests)

---

## 3. Canonical, Robots, OpenGraph, and Product Tags

| Method | Signature | Description |
|---|---|---|
| `set_canonical` | `$seo->set_canonical($url)` | Strips trailing `/` characters (except `'/'`) and sets `$tpl->{view}->{meta}->{canonical}` |
| `set_robots` | `$seo->set_robots('noindex,nofollow')` | Sets `$tpl->{view}->{meta}->{robot}` (default `'index,follow'`) |
| `set_og` | `$seo->set_og(%args)` | Sets `title`, `desc`, `url`, `image`, `type`; unspecified fields inherit from existing `meta` fields |
| `set_product` | `$seo->set_product(%args)` | Sanitizes and writes product OpenGraph meta fields (`og_product = 1`, `og_type ||= 'product'`) |

### `set_product(%args)` Field Mapping

| Parameter (`%args`) | Template Target (`$view->{meta}->{...}`) |
|---|---|
| `price_amount` | `og_product_price_amount` |
| `price_currency` | `og_product_price_currency` |
| `availability` | `og_product_availability` |
| `condition` | `og_product_condition` |
| `retailer_item_id` | `og_product_retailer_item_id` |
| `brand` | `og_product_brand` |
| `category` | `og_product_category` |
| `item_group_id` | `og_product_item_group_id` |
