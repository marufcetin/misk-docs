# Misk::Util User Guide

**Modules:** `Misk::Util`, `Misk::Util::JSON`, `Misk::Util::Math`, `Misk::Util::Markdown`, `Misk::Util::String`, `Misk::Util::Hash`, `Misk::Util::Validator`, `Misk::Util::HTML`, `Misk::Util::Random`, `Misk::Util::Excel`, `Misk::Util::File`, `Misk::Util::XML`, `Misk::Util::OS`, `Misk::Util::Storage`  
**Access:** `$ctx->util->...` or `$msk->util->...`  
**See Also:** [Validator Guide (`Misk::Util::Validator`)](EN.Misk-Util-Validator_User-Guide.md) | [Service Guide](EN.Misk-Service_User-Guide.md)  
**Version:** `4.2.2`

---

## 1. Overview and the `Misk::Util` Manager

`Misk::Util` (`lib/Misk/Util.pm`) is the manager class that loads and caches all utility modules as lazy singletons. Each module can also be used directly via `use Misk::Util::*`.

```perl
my $util = $ctx->util;

# Direct accessor methods (recommended):
my $json  = $util->json;
my $math  = $util->math;
my $md    = $util->markdown;
my $str   = $util->string;
my $hash  = $util->hash;
my $val   = $util->validator;
my $html  = $util->html;
my $rng   = $util->random;
my $excel = $util->excel;
my $file  = $util->file;   # also $ctx->file
my $xml     = $util->xml;
my $os      = $util->os;
my $storage = $util->storage;

# Generic get() interface (also accessible via Misk::Core->get):
my $math2 = $util->get('math');
my $json2 = $msk->get('util.json');
```

Supported submodules: `json` (`Misk::Util::JSON`), `math` (`Misk::Util::Math`), `markdown` (`Misk::Util::Markdown`), `string` (`Misk::Util::String`), `hash` (`Misk::Util::Hash`), `validator` ([`Misk::Util::Validator`](EN.Misk-Util-Validator_User-Guide.md)), `html` (`Misk::Util::HTML`), `random` (`Misk::Util::Random`), `excel` (`Misk::Util::Excel`), `file` (`Misk::Util::File`), `xml` (`Misk::Util::XML`), `os` (`Misk::Util::OS`), `storage` (`Misk::Util::Storage`). When the corresponding XS/CPAN drivers (`JSON::XS`, `Crypt::PRNG`, `Spreadsheet::XLSX`, `Spreadsheet::ParseExcel`, `Excel::Writer::XLSX`, `XML::Parser`) are installed, it automatically selects them; otherwise it falls back to the built-in Pure-Perl driver. Additionally, `AUTOLOAD` attempts to resolve unknown utility submodule names through `get($name)`.

---

## 2. `Misk::Util::JSON` (`lib/Misk/Util/JSON.pm`)

Uses `JSON::XS` if installed, otherwise core `JSON::PP` (`backend()` can be queried for the active driver). Both function import and OOP / class calls are supported.

### Importable Functions
```perl
use Misk::Util::JSON qw(encode_json decode_json to_json from_json read_json write_json);
```

### API Summary

| Method / Function | Signature | Description |
|---|---|---|
| `new(%opts)` | `Misk::Util::JSON->new( pretty => 0, canonical => 1, utf8 => 1 )` | Creates an object with default serialization options |
| `encode_json` (`encode`, `to_json`) | `encode_json($data, pretty => 1)` or `encode_json($data, 1)` | Serializes data to a JSON string; returns `undef` and logs via `cluck` on error |
| `decode_json` (`decode`, `from_json`) | `decode_json($json_str)` | Decodes a JSON string into a Perl structure (`utf8(0/1)` is automatically adjusted based on the UTF-8 flag) |
| `read_json` | `read_json($file_path)` | Reads a file in binary mode and decodes it with `decode_json` |
| `write_json` | `write_json($file_path, $data, %opts)` | Encodes data to JSON and writes it to a file (`1` or `undef`) |
| `backend` | `Misk::Util::JSON->backend()` | Returns `'JSON::XS'` or `'JSON::PP'` |

---

## 3. `Misk::Util::Math` (`lib/Misk/Util/Math.pm`)

Provides numeric normalization, commercial calculations (VAT, discount, profit margin, lossless cent splitting), rounding, statistics, and pagination helpers.

### Number Cleaning, Rounding, and Currency

| Method | Parameters | Description |
|---|---|---|
| `round_number` | `($num, [$round])` | Converts commas to dots; if `$round` is omitted, selects `2/3/4/6` decimals based on fractional length (`sprintf`) |
| `string2number` | `($str)` | Strips characters other than digits, `.`, and `-`; returns a number |
| `whole_number` | `($num, [$min, $max])` | Cleans to an integer and clamps to optional lower/upper bounds |
| `exchange_rate` | `($inn, $out, $amount)` | `( $amount * $inn ) / $out` (with divide-by-zero protection) |
| `round_step` | `($num, $step_exp)` | Rounds the number up to the next `10 ** $step_exp` step |
| `safe_divide` | `($a, $b, [$default])` | Returns `$default` (default `0`) if `$b == 0` |
| `clamp` | `($num, $min, $max)` | Clamps the number to the `[$min, $max]` range |
| `round_half_even` | `($num, [$precision])` | Banker's rounding (default `precision = 2`) |
| `floor_to` / `ceil_to` | `($num, $step)` | Rounds down / up to a multiple of `$step` |

### Commercial and Cent-Accurate Calculations

| Method | Parameters | Description |
|---|---|---|
| `tax_add` | `($net_price, $rate)` | Adds tax (`$net * (1 + $rate/100)`) |
| `tax_remove` | `($gross_price, $rate)` | Extracts the net amount excluding tax from a gross price |
| `tax_amount` | `($gross_price, $rate)` | Calculates the tax amount included in a gross price |
| `discount_percent` | `($price, $rate)` | Price after percentage discount |
| `discount_fixed` | `($price, $amount)` | Fixed amount discount (minimum `0`) |
| `discount_rate` | `($old_price, $new_price)` | Discount percentage between two prices |
| `margin` | `($cost, $sell)` | Profit margin: `( $sell - $cost ) / $sell` (`4` decimals) |
| `markup` | `($cost, $sell)` | Markup over cost: `( $sell - $cost ) / $cost` (`4` decimals) |
| `split_amount` | `($total, $parts)` | Returns an arrayref splitting an amount into `$parts` without cent loss (Largest Remainder) |

### Statistics and Pagination

| Method | Parameters | Description |
|---|---|---|
| `sum` / `avg` | `(\@list)` | Array sum and arithmetic mean |
| `weighted_avg` | `(\@values, \@weights)` | Weighted average |
| `page_count` | `($total, $per_page)` | Returns total number of pages |
| `page_offset` | `($page, $per_page)` | Returns page start offset (`($page - 1) * $per_page`) |
| `page_slice` | `($start, $limit, \@records \| @records)` | Returns total record count and sliced records as `($count, @sliced)` |

---

## 4. `Misk::Util::Markdown` (`lib/Misk/Util/Markdown.pm`)

A Pure-Perl Markdown-to-HTML converter requiring no additional dependencies.

```perl
my $html = $ctx->util->markdown->markdown2html($md_text);
# or class/direct call:
my $html = Misk::Util::Markdown->markdown2html($md_text);
```

**Supported Syntax (`markdown2html($text)`):**
* Code blocks (` ```lang ... ``` ` and `~~~lang ... ~~~`, HTML-escaped) and inline code (`` `code` ``)
* Headings (`# H1` .. `###### H6`), horizontal rules (`---`, `***`, `___`), blockquotes (`>`)
* Aligned tables (`| col |` and `:---`, `:---:`, `---:` alignment markers; Bootstrap-compatible `table table-bordered table-striped table-hover`)
* Unordered and ordered lists (`-`, `*`, `+` and `1.`)
* Images (`![alt](url "title")`), links (`[label](url "title")`), auto-links (`<https://...>`)
* Emphasis (`**bold**`, `__bold__`, `*italic*`, `_italic_`, `~~del~~`)

---

## 5. `Misk::Util::String` (`lib/Misk/Util/String.pm`)

Includes text truncation, locale-aware ASCII conversion, HTML escaping/conversion, and content type detection utilities.

| Method | Parameters | Description |
|---|---|---|
| `to_ascii` | `($str)` | First converts Turkish `ı`/`İ` characters and strips accents with `Unicode::Normalize::NFD` |
| `substring` | `($str, $length)` | Safe length truncation (`substr`) |
| `sub_str` | `($string, $length)` | Truncates at a word boundary and appends `" ..."` |
| `short_title` | `($str, [$limit])` | Shortens an ASCII title to `$limit` characters (default `32`) |
| `truncate_text` | `($text, $length)` | Strips HTML tags, collapses whitespace, and truncates (`$length >= 8`) |
| `trim_space` | `($string, [$flatten])` | Trims leading/trailing whitespace; if `$flatten` is true, collapses all newlines to a single space |
| `remove_tags` | `($html)` | Converts `<br>`, `<p>`, `<div>` tags to newlines and strips HTML tags |
| `html_ascode` / `code_ashtml` | `($str)` | Converts `&`, `"`, `$`, `<`, `>`, `@` characters to HTML numeric entities |
| `str_code` | `($name)` | Generates an 8-character uppercase ASCII code from the first word |
| `text2html` | `($plain_text)` | If it does not already contain `<p|br|div|ul|ol|h1-6>`, escapes `& < >` and converts to `<p>` / `<br>` blocks |
| `html2text` | `($html)` | Converts to plain text via `Misk::Util::HTML->to_text($html)` |
| `markdown2html` | `($md_text)` | Calls `Misk::Util::Markdown->markdown2html($md_text)` |
| `what_isthis` | `($str)` | Guesses string type: `none`, `space`, `email`, `barcode`, `gsm`, `phone`, `tcno`, `number`, `ascii`, `letter`, `domain`, `other` |

---

## 6. `Misk::Util::Hash` (`lib/Misk/Util/Hash.pm`)

Provides hash comparison, key-value inversion, and flattening helpers.

| Method | Signature | Description |
|---|---|---|
| `hash_diff` | `$hash_util->hash_diff(\%h1, \%h2)` | Returns differences present in only one hash as `{ hash1 => {...}, hash2 => {...} }` |
| `hash_reverse` | `$hash_util->hash_reverse(%hash)` | Returns a new `%hash` with keys and values swapped |
| `hash2array` | `$hash_util->hash2array(%hash)` | Returns a nested hash structure as a multidimensional `[ $key, ... ]` list |
| `deep_clone` | `$hash_util->deep_clone($ref)` | Deep-clones nested hash/array references (with circular reference protection) |

---

## 7. `Misk::Util::HTML` (`lib/Misk/Util/HTML.pm`)

HTML escaping, entity decoding, tolerant Pure-Perl tokenizer, allowlist-based XSS sanitizer (`Misk::Util::Validator` `type => 'safe'`), and plain-text converter (`Misk::Util::String::html2text`). All main methods can be called both on the class and via `$util->html`.

| Method | Signature / Behavior | Description |
|---|---|---|
| `escape($str)` | `Misk::Util::HTML->escape($str)` | Encodes `&`, `<`, `>`, `"`, `'` characters |
| `unescape($str)` | `Misk::Util::HTML->unescape($str)` | Decodes named (`amp`, `lt`, `gt`, `quot`, `apos`, `nbsp`, `tab`, `newline`, `colon`) and numeric/hex entities |
| `parse_html($html)` | `Misk::Util::HTML->parse_html($html)` | Returns an arrayref of `{ type => 'text'|'comment'|'tag', ... }` tokens |
| `sanitize($html, %opts)` | `Misk::Util::HTML->sanitize($html, allowed_tags => ...)` | Completely drops `script`, `style`, `iframe`, `object`, `embed`, `applet`, `svg`, `math` bodies; retains only allowlisted tags/attributes, adds `rel="noopener noreferrer"` to `_blank` links, and rejects URL schemes other than `http:`/`https:`/`mailto:` or relative paths |
| `to_text($html)` | `Misk::Util::HTML->to_text($html)` | Strips `script`/`style` blocks and converts headings, paragraphs, lists (`- `), and `<br>` elements into readable plain text |

---

## 8. `Misk::Util::Random` (`lib/Misk/Util/Random.pm`)

Cross-platform CSPRNG (cryptographically secure pseudo-random number generator). Uses `Crypt::PRNG` first if installed; otherwise uses `RtlGenRandom` via `Win32::API` on Windows `MSWin32`, and reads `/dev/urandom` / `/dev/arandom` on Linux/macOS/BSD/MSYS2/Cygwin. If no secure source is available, it **never** falls back to `rand()` and fails closed with `croak`.

```perl
use Misk::Util::Random qw(urandom random_bytes random_int random_hex random_token);
# or: my $rng = $ctx->util->random;

my $bytes = random_bytes(32);    # (alias: urandom) 32 raw random bytes
my $num   = random_int(100);     # unbiased random integer in 0..99
my $hex   = random_hex(16);      # 32 hex chars (16 bytes; default 24 bytes -> 48 hex)
my $tok   = random_token(32);    # 43-char URL-safe Base64 token (default 32 bytes)
```

---

## 9. `Misk::Util::Excel` (`lib/Misk/Util/Excel.pm`)

Provides OpenXML (`.xlsx`) read/write and `.xls`/multi-worksheet support. Uses `Spreadsheet::XLSX`, `Spreadsheet::ParseExcel`, and `Excel::Writer::XLSX` drivers if installed; otherwise falls back to the built-in Pure-Perl `Archive::Zip` engine (`read_excel`/`save_excel` methods in `Misk::Util::File` also delegate to this module).

```perl
my $excel = $ctx->util->excel;

# Simple 2D matrix (.xlsx) write and read:
$excel->write_xlsx('/tmp/report.xlsx', [
    [ 'ID', 'Product', 'Price' ],
    [ 101,  'Notebook', 49.90 ],
]);
my @rows = $excel->read_xlsx('/tmp/report.xlsx');

# Multi-sheet / .xls-capable interface:
$excel->write_excel('/tmp/book.xlsx', [ 'Sheet1', @rows ]);   # alias: save_excel
my @book = $excel->read_excel('/tmp/book.xlsx');
```

---

## 10. `Misk::Util::XML` (`lib/Misk/Util/XML.pm`)

Uses `XML::Parser` (Expat) if installed; otherwise uses the built-in Pure-Perl XML parser and serializer (`backend()` can be queried for `'XML::Parser'` or `'PurePerl'`; `parse_xml`/`dump_xml` methods in `Misk::Util::File` also delegate to this module).

```perl
my $xml = $ctx->util->xml;

my $data    = $xml->parse_xml($xml_string);           # Attributes are decoded under _attr / _content keys
my $xml_str = $xml->dump_xml($data_ref, 'response');  # Generates UTF-8 XML with <?xml ...?> header (default root: 'root')
```

---

## 11. `Misk::Util::File` (`lib/Misk/Util/File.pm`)

Provides file read/write (with locking and `no_write` mode awareness), recursive directory listing/copying/moving/deleting, tailing (`tail_file`), tar/zip archiving, CSV, and Excel/XML operations (via `Misk::Util::Excel` and `Misk::Util::XML`).

```perl
my $file = $ctx->util->file;   # or shortcut: $ctx->file

# Read / Write
$file->write_file( $path, $content );
my $data  = $file->read_file($path);
my @lines = $file->tail_file( $log_path, 50 );

# Copy / Move / Directory Cleanup
$file->cppath( $src, $dst );
$file->mvpath( $src, $dst );
$file->rmpath($dir_path);
my @files = $file->listfiles($dir_path);
my @dirs  = $file->listdirs($dir_path);

# Archive & Excel / XML
$file->tar_backup( $tar_path, @files );
$file->save_excel( $xlsx_path, \@rows );
my @rows = $file->read_excel($xlsx_path);
```

---

## 12. `Misk::Util::OS` (`lib/Misk/Util/OS.pm`)

Centralizes platform-independent operating system primitives (tier detection, MSYS/Cygwin path normalization, atomic rename + file/directory `sync`, PID locking and process management, socket/errno helpers, and IPC channels) for all Misk subsystems and applications. Can be used both via `Misk::Util::OS::...` / `@EXPORT_OK` functional calls and the `$ctx->util->os` object interface (console/chcp/screen-size helpers live under `Misk::CLI::Console`).

```perl
my $os = $ctx->util->os;

# Platform and path info
my $tier = $os->platform_tier();          # 'win32' | 'msys' | 'unix'
my $path = $os->normalize_path('/c/app'); # 'C:/app' under MSYS

# Executable lookup, durability, and process management
my $qpdf = $os->which('qpdf');
$os->sync_handle($fh);
$os->atomic_rename( $tmp_file, $target_file );
$os->sync_dir($target_dir);

my $pid = $os->spawn_process( [ $^X, '-e', 'sleep 5' ], cwd => $workdir );
my $st  = $os->poll_process($pid);        # { alive => ..., reaped => ..., exit_code => ..., signal => ..., core => ... }
$os->stop_process( $pid, timeout => 3 );
```

---

## 13. `Misk::Util::Storage` (`lib/Misk/Util/Storage.pm`)

Provides atomic file writes, locked TSV/line appending, and crash-safe (torn-tail-protected) Base64-TSV journal streaming on top of `Misk::Util::OS` without an AmberDB dependency. `Misk::Util::File` (`read_file`, `write_file`, `read_csv`, `write_csv`, `add_line`), `Misk::Core::Log`, and `Misk::Core::Queue` use this layer.

* **Raw & Plain Text Operations:** `read_raw($path)`, `write_atomic($path, $data, \%opts)`, `append_text($path, @fields)` (plain single-line TSV with no backslash escaping, intended for human-readable logs such as `Core::Log`).
* **Base64-TSV Streams (`.lock` sidecar-locked):** `encode_row(\@cols, $payload)`, `decode_row($line)`, `append_tsv($path, @entries, \%opts)` (fsynced durable append), `scan($path, \&cb)` (torn-tail safe).
* **Directory Ownership:** `Storage` does not create directories; callers must ensure parent directories exist beforehand. Can be called as OO (`$ctx->util->storage->...`), class method, or direct package function (for early boot).
