# Misk::Web::Photo User Guide

**Related Module:** `Misk::Web::Photo` (`lib/Misk/Web/Photo.pm`)  
**Access:** `$ctx->web->photo` or `$web->photo`  
**Write / Processing Side:** `Misk::Service::Image` ([Service Guide](EN.Misk-Service_User-Guide.md))  
**See Also:** [Web Guide](EN.Misk-Web_User-Guide.md) | [Router Guide](EN.Misk-Core-Routing_System.md)  
**Version:** `4.2.0`

---

## 1. Overview and Standards

`Misk::Web::Photo` is the **read/service standard** for resolving image files from disk, URL generation, multi-gallery slot management, cleanup, and WebP conversion. Uploading, resizing, and compression are handled by the write side, `Misk::Service::Image`.

### Canonical Constants and Accessors

| Constant / Accessor | Value | Description |
|---|---|---|
| `default_ext()` (`$DEFAULT_EXT`) | `'webp'` | Canonical image extension |
| `@FALLBACK_EXT` | `qw(webp jpg png)` | Disk read priority order (`jpeg` is not searched) |
| `@WEB_EXT` | `qw(webp jpg png gif)` | General web request extensions |
| `gallery_max()` (`$GALLERY_MAX`) | `7` | Multi-gallery slot limit (`1..7`) |
| `no_pict()` (`$NO_PICT`) | `'no-pict'` | Default fallback image name |

```perl
my $Photo = $ctx->web->photo;
my $max   = $Image->gallery_max; # 7
my $ext   = $Image->default_ext; # 'webp'
```

---

## 2. File and URL Resolution

| Method | Signature | Description |
|---|---|---|
| `normalize_ext` | `$Image->normalize_ext($ext)` | Lowercases the extension; normalizes `'jpeg'` to `'jpg'` |
| `resolve` | `$Image->resolve($dir, $name)` | Checks `$dir` (anchored to `$path->{img_dir}` if relative) first for a name that already has an extension, otherwise checks `webp → jpg → png → svg` in order and returns the filename (`'123.webp'`) |
| `resolve_url` | `$Image->resolve_url($subdir, $name, [$default])` | Searches in order: record image → `$default` / `no-pict` in subdir → root `images/no-pict`, and returns the full `$path->{img_url}` URL (`''` if not found) |
| `variants` | `$Image->variants($dir, $name)` | Returns the list of candidate full file paths for `@FALLBACK_EXT` (`"$dir/123.webp"`, `"$dir/123.jpg"`, `"$dir/123.png"`) |
| `existing` | `$Image->existing($dir, $name)` | Returns the paths from `variants(...)` that actually exist on disk (`-e`) |
| `resolve_chain` | `$Image->resolve_chain($base_dir, ["big:$id", "small:$id", "cat:$cat"])` | Follows the given `"subdir:name"` candidate order and returns the first matching `"subdir/file"` path |

---

## 3. Gallery and Slot Management

| Method | Signature | Description |
|---|---|---|
| `resolve_gallery` | `$Image->resolve_gallery($gallery_dir)` | Returns an ordered list of the first matching filenames corresponding to slots `1..$GALLERY_MAX` in the directory |
| `get_images` | `$Image->get_images($subdir, $id, \%opts)` | Returns the main image (slot `1`) and gallery images (slots `2..8`, `num => 1..7`) as a structured list of hashrefs. `%opts`: `main_size => 'big'`, `thumb_size => 'small'`, `gallery => 'gallery'`, `has_main`, `has_gallery` |
| `delete_slot` | `$Image->delete_slot($subdir, $id, $target, \%opts)` | If `$target` is `'main'`/`'1'`, deletes the main image in all sizes (`orig`, `big`, `small`); if a numeric slot (`2..7`), deletes the corresponding gallery file (and removes the directory if empty). Returns the count of deleted files |
| `purge` | `$Image->purge($subdir, $id, \%opts)` | Cleans up all main image sizes and the entire gallery directory for an entity (`1` / `0`) |

```perl
my @images = $Image->get_images('catalog', $product_id, {
    main_size  => 'big',
    thumb_size => 'small',
});
# Return items: { type => 'main'|'gallery', slot => 1..8, num => 1..7, file => '...', url => '...', thumb => '...' }
```

---

## 4. Router + Manifest Image Resolution and WebP Conversion

### 4.1 `resolve_route_image(\%info)`

On `/img/...` routes, uses `Router` and `image` definitions in domain manifests to resolve the relative file path under `img_dir` (e.g. `catalog/small/123.webp`):

```perl
my $rel_path = $Image->resolve_route_image({
    dom     => 'catalog',
    entity  => 'product',
    op      => 'product',
    table   => 'catalog_product',
    id      => 123,
    variant => 'thumbnail',   # or gallery number (e.g. 2)
});
```

* In `sized` layouts, `thumbnail` → `small`, `default` → `big`, and `gallery/1..7` are resolved; if not found, a hierarchical `no-pict` fallback chain is applied.
* In sub-entity folder layouts (`image => { dir, legacy, default }`), searches `$dir` first, then `$legacy`, then `default-${op}.svg` / `default-${entity}.svg`, and finally `no-pict`.

### 4.2 `convert($src, $dst_webp)`

Converts a source image to `.webp` format without resizing; tries `Misk::Service::Image->save_as` first, falling back to `geometry($dim, $src, $dst)` if unavailable:

```perl
my $ok = $Image->convert('/tmp/upload.jpg', '/var/www/app/images/catalog/big/123.webp');
```
