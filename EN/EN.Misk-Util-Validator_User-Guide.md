# Misk::Util::Validator User Guide

**Module:** `Misk::Util::Validator` (`lib/Misk/Util/Validator.pm`)  
**Access:** `$ctx->util->validator`, `$web->validator`, `$web->param($name, $rule)`, or class method `Misk::Util::Validator->validate(...)`  
**See Also:** [Util Guide](EN.Misk-Util_User-Guide.md) | [Web Guide](EN.Misk-Web_User-Guide.md) | [HTTP Guide](EN.Misk-HTTP_User-Guide.md)  
**Version:** `4.2.2` | **Last Updated:** `2026-12-20`

---

## 1. Overview

`Misk::Util::Validator` is the rule-based validation and sanitization layer for application parameters, form inputs, CLI/job data, and uploaded file metadata. It is completely independent of the protocol (`Misk::HTTP`) and is used in two ways:

1. **Directly:** `$validator->validate($value, $rule)` and `$validator->validate_file($upload_info, $rule)`
2. **Via `Misk::Web`:** `$web->param($name, $rule)` (rule type string or hashref)

---

## 2. Validation Rule Types (`validate`)

```perl
my $v = $ctx->util->validator;

my ($clean_val, $is_valid) = $v->validate($raw_value, \%rule);

# Short form (type name only):
my ($slug, $ok) = $v->validate('Iğdır Şişli Örnek!', 'slug');  # ('igdir-sisli-ornek', 1)

# Class method (uses internal singleton):
my ($num, $valid) = Misk::Util::Validator->validate($raw, 'int');
```

### Empty (`undef` / `''`) Value Behavior

When `$raw_value` is `undef` or `''`, the validator returns `($default, 1)` immediately without running the rule:

| Case | Returned Value |
|---|---|
| `default => ''` or `default => undef` is provided | `''` (left unprocessed; not turned into `0` even for `int`, and `undef` normalizes to `''`) |
| `default => 0` (or another value, e.g. `default => 1`) is provided | Given value (`0` **is** honored and returned as `0`) |
| `type => 'int' \| 'integer'`, `action ne 'reject'`, no explicit `default` | **`0`** |
| `action => 'reject'`, no explicit `default` | `''` |
| All other types (`text`, `slug`, `email`, `float`, etc.), no explicit `default` | `''` |

> **Contract note:** `$web->param(...)` never returns `undef`; missing/undefined parameters are normalized to the empty string `''` so callers check for *empty* (`''`) rather than *undefined* (`undef`).

This lets you replace `my $num = $web->param('num') // 0;` with:

```perl
my $num = $web->param('num', 'int');  # empty/undef => 0
```

### Supported `type` Values

| `type` | Behavior / Sanitization | Special Options |
|---|---|---|
| `raw` (default) | Value type is not converted; only `regex` and `max_len` rules are applied | `regex`, `max_len` |
| `text` / `string` | Strips control characters (preserving `\t\n\r`), `<script>`/`<style>` blocks, HTML tags, `<>"'` characters, and `javascript:`/`vbscript:`/`data:` URI schemes; trims leading/trailing whitespace | - |
| `word` / `chr` | Removes `\0` and `\W` characters (only `[A-Za-z0-9_]` remains) | - |
| `html` | Strips null bytes and trims leading/trailing whitespace; preserves HTML tags (for trusted admin/editor input only) | - |
| `safe` | Performs allowlist-based safe HTML sanitization via `Misk::Util::HTML->sanitize($val)` (removes event handlers and dangerous URLs) | - |
| `ascii` | Transliterates Turkish characters (`ı/İ/ş/Ş/ğ/Ğ`) and removes accents with `Unicode::Normalize::NFD`; retains only `[a-zA-Z0-9,.\-_ ]` | - |
| `slug` | After Turkish character and NFD conversion, produces a lowercase SEO-friendly hyphenated URL slug (`[a-z0-9-]`) | - |
| `int` / `integer` | Integer validation (`^-?\d+$`) and min/max bounds checking. In `autocorrect` mode, strips non-numeric characters and clamps to `min`/`max`. Empty/`undef` defaults to `0` | `min`, `max` |
| `float` / `num` / `numeric` | Decimal number validation (converts `,` to `.`). Cleans, rounds (`precision`), and clamps in `autocorrect` mode | `min`, `max`, `precision` |
| `email` | Lowercases and validates email format (max 254 characters); returns `$is_valid = 0` if invalid | - |

### Choosing Between `text`, `safe`, and `html`

| Type | When to use | Sample input | Output |
|---|---|---|---|
| `text` | Plain text fields (title, name, search) | `<b>Hello</b> <script>x()</script>` | `Hello` |
| `safe` | User-submitted rich text (comments, descriptions) | `<p onclick="x()">Hello</p><script>y()</script>` | `<p>Hello</p>` |
| `html` | Trusted editor input only (Summernote etc., privileged admin) | `<p class="lead">Hello</p>` | `<p class="lead">Hello</p>` |

### Rule Control Options

| Key | Default | Description |
|---|---|---|
| `action` / `proc` / `on_fail` | `'autocorrect'` | `'autocorrect'` (cleans/clamps where possible) or `'reject'` (returns `$default` and `0` if invalid) |
| `default` | `0` for `int`/`integer` (`action ne 'reject'`); otherwise `''` | Value returned when empty or rejected via `on_fail => 'reject'` |
| `regex` | - | Additional regular expression check (`qr/.../`) |
| `max_len` | - | Maximum character length (truncates under `autocorrect`, otherwise marks invalid) |
| `name` | `$type` | Field name shown in error messages (`errors()`) |

### `autocorrect` vs `reject` Comparison

| Input | Rule | Returned Value | `$is_valid` |
|---|---|---|---|
| `'12px'` | `'int'` (`autocorrect`) | `12` | `1` |
| `'12px'` | `{ type => 'int', action => 'reject' }` | `''` | `0` |
| `'abc'` | `'int'` (`autocorrect`) | `0` | `1` |
| `'abc'` | `{ type => 'int', action => 'reject', default => 1 }` | `1` | `0` |
| `''` | `'int'` | `0` | `1` |
| `''` | `{ type => 'int', default => '', action => 'reject' }` | `''` | `1` |
| `'0'` | `{ type => 'int', default => '', action => 'reject' }` | `'0'` | `1` |
| `'19,957'` | `{ type => 'float', precision => 2 }` | `19.96` | `1` |
| `'150'` | `{ type => 'int', min => 1, max => 100 }` | `100` | `1` |

---

## 3. File Validation (`validate_file`)

```perl
my ($ok, $err_msg) = $v->validate_file(
    {
        filename => 'invoice.pdf',
        size     => 420_000,
        type     => 'application/pdf',
    },
    {
        ext      => [qw(pdf png jpg)],   # or extensions => [...]
        max_size => '2MB',               # numeric bytes or K/M/G unit
        mime     => ['application/pdf', 'image/png'],
    }
);
```

* Returns `(1, "")` on success, `(0, $err_msg)` on failure.
* `$upload_info` may be a hashref (`{ filename, size, type }`) or a filename string.
* Supported file criteria:
  * `ext` / `extensions`: Allowed file extension(s) (single string or arrayref, case-insensitive)
  * `max_size`: Maximum file size (bytes or `K`, `M`, `G` unit; e.g. `'512K'`, `'2MB'`, `'1GB'`)
  * `mime`: Allowed MIME types (string or arrayref). **Note:** Checked only when `$upload_info->{type}` is present.

---

## 4. `Misk::Web` Integration

`Misk::HTTP` (`$http->param`) only reads raw input keys and values from the CGI/PSGI transport level; validation and caching happen in the Web layer (`$web->param`):

```perl
# Common usages
my $id     = $web->param('id', 'int');                                            # empty/undef => 0
my $page   = $web->param('page', { type => 'int', min => 1, default => 1 });      # minimum 1
my $price  = $web->param('price', { type => 'float', min => 0, precision => 2 });
my $email  = $web->param('email', { type => 'email', on_fail => 'reject', default => '' });
my $slug   = $web->param('slug', 'slug');
my $code   = $web->param('code', { type => 'word', regex => qr/^[A-Z0-9_]+$/i, max_len => 32 });

# Distinguishing "0" from omitted parameter (e.g. add/edit forms):
my $statu = $web->param('statu', { type => 'int', default => '', action => 'reject' });
if ( !length $statu ) {
    $statu = ( $op2 eq 'edit' && @record && defined $record[9] ) ? $record[9] : 1;
}

# File upload validation ($http->upload_info + Validator->validate_file)
my $file = $web->param('avatar', { type => 'file', ext => [qw(webp jpg png)], max_size => '2MB' });
```

* If `on_fail => 'reject'` (or `action => 'reject'`) is set and validation fails, `$web->param(...)` returns `$rule->{default} // ''`, does not write the value to the `$web->{param}` cache, and does not delete the underlying raw `$http->param(...)` value.
* [Misk::Web](EN.Misk-Web_User-Guide.md) also automatically passes allowlisted parameters through `Misk::Util::Validator` by class (`chr` → `word`, `num` → `int`, `str` → `string`) during `Misk::Web::init_vars()`.

---

## 5. Error Handling Methods

```perl
$v->clear_errors;
my ($email, $ok) = $v->validate('invalid', { type => 'email', name => 'email', action => 'reject' });

if ( $v->has_errors ) {
    my @errs = $v->errors;  # ('email validation failed')
    $v->clear_errors;
}
```
