# Misk::Util::Validator User Guide

**Module:** `Misk::Util::Validator` (`lib/Misk/Util/Validator.pm`)  
**Access:** `$ctx->util->validator`, `$web->validator`, or `$web->param($name, \%rule)`  
**See Also:** [Util Guide](EN.Misk-Util_User-Guide.md) | [Web Guide](EN.Misk-Web_User-Guide.md) | [HTTP Guide](EN.Misk-HTTP_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Overview

`Misk::Util::Validator` is the rule-based validation and sanitization layer for application parameters, form inputs, CLI/job data, and uploaded file metadata. It is completely independent of the protocol (`Misk::HTTP`) and is used in two ways:

1. **Directly:** `$validator->validate($value, \%rule)` and `$validator->validate_file($upload_info, \%rule)`
2. **Via `Misk::Web`:** `$web->param($name, \%rule)` (or a rule name such as `'int'`, `'slug'`)

---

## 2. Validation Rule Types (`validate`)

```perl
my $v = $ctx->util->validator;

my ($clean_val, $is_valid) = $v->validate($raw_value, \%rule);
# or by passing only the type name:
my ($slug, $ok) = $v->validate($title, 'slug');
```

> **Note:** If `$raw_value` is `undef` or `''`, the validator returns `$rule->{default} // ''` along with `$is_valid = 1`.

### Supported `type` Values

| `type` | Behavior / Sanitization | Special Options |
|---|---|---|
| `raw` (default) | Value type is not converted; only `regex` and `max_len` rules are applied | `regex`, `max_len` |
| `text` / `string` | Strips null/control characters, `<script>`/`<style>` blocks, HTML tags, `<>"'` characters, and `javascript:`/`vbscript:`/`data:` URI schemes; trims leading/trailing whitespace | - |
| `word` / `chr` | Removes `\0` and `\W` characters (only `[A-Za-z0-9_]` remains) | - |
| `html` | Strips null bytes and trims leading/trailing whitespace; preserves HTML tags (for trusted editor input) | - |
| `safe` | Performs allowlist-based safe HTML sanitization via `Misk::Util::HTML->sanitize($val)` (removes event handlers and dangerous URLs) | - |
| `ascii` | Converts Turkish characters (`ı/İ/ş/Ş/ğ/Ğ`), removes accents with `Unicode::Normalize::NFD`; retains only `[a-zA-Z0-9,.\-_ ]` | - |
| `slug` | After Turkish character and NFD conversion, produces a lowercase SEO-friendly hyphenated URL slug (`[a-z0-9-]`) | - |
| `int` / `integer` | Integer validation (`^-?\d+$`) and min/max bounds checking. In `autocorrect` mode, strips non-numeric characters and clamps to `min`/`max` | `min`, `max` |
| `float` / `num` / `numeric` | Decimal number validation (converts `,` to `.`). Cleans and clamps in `autocorrect` mode | `min`, `max`, `precision` |
| `email` | Lowercases and validates email format (max 254 characters); returns `$is_valid = 0` if invalid | - |

### Rule Control Options

| Key | Default | Description |
|---|---|---|
| `action` / `proc` / `on_fail` | `'autocorrect'` | `'autocorrect'` (cleans/clamps where possible) or `'reject'` (returns `$default` and `0` if invalid) |
| `default` | `''` | Value returned when empty or rejected via `on_fail => 'reject'` |
| `regex` | - | Additional regular expression check (`qr/.../`) |
| `max_len` | - | Maximum character length (truncates under `autocorrect`, otherwise marks invalid) |
| `name` | `$type` | Field name shown in error messages (`_errors`) |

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
* Supported file criteria:
  * `ext` / `extensions`: Allowed file extension(s) (single string or arrayref, case-insensitive)
  * `max_size`: Maximum file size (bytes or `'512K'`, `'2MB'`, `'1GB'`)
  * `mime`: Allowed MIME types (string or arrayref)

---

## 4. `Misk::Web` Integration

`Misk::HTTP` (`$http->param`) only reads raw input keys and values from the CGI/PSGI transport level; validation and caching happen in the Web layer (`$web->param`):

### Using `$web->param($name, \%rule)`

```perl
my $page  = $web->param('page_input',  { type => 'int', min => 1, default => 1 });
my $email = $web->param('email_input', { type => 'email', on_fail => 'reject', default => '' });
my $slug  = $web->param('slug_input',  'slug');

# File upload validation ($http->upload_info + Validator->validate_file)
my $file  = $web->param('avatar_file_input', { type => 'file', ext => [qw(webp jpg png)], max_size => '2MB' });
```

* If `on_fail => 'reject'` (or `action => 'reject'`) is set and validation fails, `$web->param(...)` returns `$rule->{default} // ''`, does not write the value to the `$web->{param}` cache, and does not delete the underlying raw `$http->param(...)` value.
* [Misk::Web](EN.Misk-Web_User-Guide.md) also automatically passes allowlisted parameters through `Misk::Util::Validator` by class (`chr` → `word`, `num` → `int`, `str` → `string`) during `Misk::Web::init_vars()`.

---

## 5. Error Handling Methods

```perl
if ( $v->has_errors ) {
    my @errs = $v->errors;
    $v->clear_errors;
}
```
