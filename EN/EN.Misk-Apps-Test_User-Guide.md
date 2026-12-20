# Misk::Apps::Test and Testing User Guide

**Module:** `Misk::Apps::Test` (`lib/Misk/Apps/Test.pm`) and `t/00-compile.t`  
**See Also:** [Apps Guide](EN.Misk-Apps_User-Guide.md) | [CLI Guide](EN.Misk-CLI_User-Guide.md) | [Validator Guide](EN.Misk-Util-Validator_User-Guide.md)  
**Version:** `4.2.0` | **Last Updated:** `2026-12-20`

---

## 1. Quick Start

Every test file (except `00-compile.t`) starts with the same 6-line header:

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Test::More;

my $ctx = Misk::Apps::Test->new(
    root_dir => "$Bin/..",
);

ok( $ctx, 'Test environment ready' );
is( $ctx->mode, 'sandbox', 'Default mode is sandbox' );

done_testing();
```

### Running tests

```powershell
# Single test
C:\msys64\usr\bin\perl.exe -Ilib t\catalog_sku_model.t

# Multiple tests
C:\msys64\usr\bin\perl.exe -Ilib -MTest::Harness -e "runtests(@ARGV)" t\*.t
```

### Public API Surface

`Misk::Apps::Test` intentionally exposes a minimal surface:

- `Misk::Apps::Test->new(%opts)` — creates the test context (`sandbox` or `live`).
- `$ctx->mode` — returns the active mode (`'sandbox'` or `'live'`).

Ready-to-use directories are already available on `$ctx->{path}`: `tmp_dir`, `img_dir`, `log_dir`, `dbase_dir`.

---

## 2. Constructor Options (`Misk::Apps::Test->new`)

Invalid `mode`, `role`, `http_mode`, `package`, or `clean` values, as well as conflicting `mode`/`sandbox` options, throw an error immediately.

| Option | Default | Description |
|---|---|---|
| `root_dir` | Booted Core root or `cwd` | Real project root directory |
| `mode` | `'sandbox'` | `'sandbox'` (isolated, writable) or `'live'` (real dirs, **mandatory read-only**) |
| `sandbox` | - | Shorthand for `mode` (`1` = `sandbox`, `0` = `live`). Dies if it conflicts with `mode` |
| `package` | - | Domain group profile (`%Misk::Apps::PACKAGES`) defining which domains are enabled. Dies if Core was already booted with another package |
| `sandbox_dir` | `<root_dir>/.sandbox` | Optional root override for parallel runs |
| `schema_dir` | *(auto)* | Optional explicit schema directory |
| `clean` | `0` | `sandbox` only: `1` wipes `.sandbox` before boot. Passing `1` in `live` mode throws |
| `role` | `'test'` | `'test'`, `'admin'`, `'site'`, `'api'`, or `'cli'`. `'admin'`/`'site'` loads the matching theme automatically |
| `http_mode` | `'cgi'` | `'cgi'`, `'psgi'`, or `'cli'` (defaults to `'cgi'` to match `Misk::Apps`) |
| `no_write` | `mode=sandbox`: `0`<br>`mode=live`: **`1` (mandatory)** | Switches framework (`Runtime`, `Util::File`) and `AmberDB` into **read-only** mode together. May be set to `1` in `sandbox` to test read-only behavior; cannot be disabled in `live` |
| `admin` | `1` | Mock admin session (authority `10`). Pass `admin => 0` for access-denied tests |
| `member` | `1` | Mock site member session. Pass `member => 0` for anonymous tests |

### `no_exit` and `no_write` behavior

These two flags serve completely separate purposes:

- **`no_exit` (internal, always `1`):** When the application calls `do_exit()`, it throws a **`Misk::HTTP::Exit`** exception instead of calling `exit()`. Code after `do_exit()` does not mistakenly keep running, and tests can catch it with `eval { ... };`.
- **`no_write`:** Switches the framework and `AmberDB` database into **read-only** mode. In `mode => 'live'` it is **mandatory**, and calling `$ctx->opt(no_write => 0)` throws an error.

---

## 3. Two Modes: `sandbox` vs `live`

| Feature | `mode => 'sandbox'` *(default)* | `mode => 'live'` |
|---|---|---|
| Purpose | Unit, model, controller, temp-file, and write tests | **Read-only** smoke/regression tests against real data |
| Directories & URLs | Isolated under `<sandbox_dir>` and `/.sandbox` | Real project directories and URLs |
| `no_write` | Defaults to `0` *(writable; pass `1` to test read-only)* | **Mandatory `1`** *(read-only; cannot be disabled)* |
| `clean => 1` | Allowed | **Forbidden** (throws error) |

> **Parallel execution:** The default `<root>/.sandbox` is shared across tests; running with `prove -j4` can cause `clean => 1` races. For parallel runs, pass `sandbox_dir => "$Bin/../.sandbox/$$"` and clean it up in an `END { remove_tree(...) }` block.

---

## 4. Mock Sessions (`admin` and `member`)

- **`admin` (default `1`, authority `10`):** Defaults to full authority because most unit/controller tests exercise admin flows (`{ statu => 1, user => 'testadmin', name => 'Test Administrator', authority => 10 }`). Pass `admin => 0` for authorization/access-denied tests (`{}`).
- **`member` (default `1`):** Provides an authenticated site member session (`{ statu => 1, uid => 'testmember', name => 'Test Member' }`). Pass `member => 0` for anonymous visitor tests (`{}`).

---

## 5. Examples

### Example 1: Isolated Model CRUD Test (Sandbox)

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Misk::Util::OS;
use Test::More;

my $root = "$Bin/..";
my $ctx  = Misk::Apps::Test->new(
    root_dir => $root,
    clean    => 1,
);

my $adb     = $ctx->adb;
my $type_id = $adb->insert_id('catalog_skutype', 0, 'Cover', 'Hardcover', 10, 'cover_hc');
ok( $type_id > 0, "Inserted skutype in sandbox DB: $type_id" );

# Use ready-made tmp_dir for temporary test files:
my $tmp_file = "$ctx->{path}{tmp_dir}/export.txt";

# Assert sandbox DB is active (no directory-creation side effects):
my $expected = Misk::Util::OS::normalize_path("$root/.sandbox/amberdb");
$expected =~ s{/+$}{};
is( $adb->path('dbase_dir'), $expected, 'Production DB untouched' );

done_testing();
```

### Example 2: Domain Group (`package`) and Admin Menu Test

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Test::More;

my $ctx = Misk::Apps::Test->new(
    root_dir  => "$Bin/..",
    package   => 'Software',
    role      => 'admin',
    http_mode => 'psgi',
);

require Software::View::Admin;
Software::View::Admin::admin_menu();

ok( $ctx->{_admin_menu} && @{ $ctx->{_admin_menu} }, 'Admin menu populated' );
done_testing();
```

### Example 3: Read-Only Live Regression Test (`mode => 'live'`)

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Test::More;

my $ctx = Misk::Apps::Test->new(
    root_dir  => "$Bin/..",
    mode      => 'live',
    http_mode => 'psgi',
);

my @prod = $ctx->adb->read_id('catalog_product', 264216);
ok( @prod, 'Read existing product record in read-only mode' );
done_testing();
```

### Example 4: Catching `do_exit()`

```perl
eval { $ctx->run->do_exit('stopped', 0) };
isa_ok( $@, 'Misk::HTTP::Exit', 'Exit caught as exception' );
```

### Example 5: `app.psgi` / `app.cgi` Integration Tests

Integration tests that load `app.psgi`, `app.cgi`, or bind a live socket verify the real entrypoint boot flow. Do **not** call `Misk::Apps::Test->new(...)` before loading `app.psgi`; `Misk::Core->boot`'s double-boot guard would hijack the entrypoint's configuration. Keep PSGI/HTTP `mock_request` helpers inside those test scripts.

---

## 6. Compile Checks: `t/00-compile.t`

`00-compile.t` is framework-independent (runs even if Core is broken). Each module compiles in a child process via `fork` + `alarm` + `exec` *(targets MSYS2/Unix; native Win32 without `fork` falls back without a hard timeout)*.

```powershell
# Fast batch check (default timeout: 15s, override via COMPILE_TIMEOUT)
C:\msys64\usr\bin\perl.exe t\00-compile.t

# Detailed single-module check: syntax timing, warnings, require, VERSION,
# new() (own|inherited|none), and Exporter/@EXPORT/@EXPORT_OK report
C:\msys64\usr\bin\perl.exe t\00-compile.t Misk::Core
C:\msys64\usr\bin\perl.exe t\00-compile.t Catalog::Model::Sku
```

---

## 7. Background Architecture (Brief)

- In `sandbox` mode, `$self->{path}` is cloned so shared `Misk::Core` paths are untouched; all writable `*_dir` keys (`base_dir`, `dbase_dir`, `img_dir`, `log_dir`, `queue_dir`, `journal_dir`, `daemon_dir`, `lock_dir`, `session_dir`, `token_dir`, `tmp_dir`) and `*_url`/`cdn` keys move under `<sandbox_dir>` / `/.sandbox`; `ramdisk_dir` and `config_rdir` are cleared.
- Read-only project roots (`root_dir`, `script_dir`, `lib_dir`, `libs_dir`, `config_dir`, `tpl_dir`, `schema_dir`) stay on the real project.
- The real project root uses `.amberdb` *(dot-prefixed)*; the sandbox database uses `<sandbox_dir>/amberdb` *(no dot)*; if `.sandbox/amberdb/schema` is empty, `.amberdb/schema` is reused read-only without copying.
- Multi-year and multi-branch scoping (`use_year`, `use_section`) are disabled (`0`) in tests.
- When `role => 'admin'` or `'site'` is passed, the matching theme and template directory are loaded automatically.

---

## 8. Common Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| `inside('model/...') must be called from within an active domain package` | Missing domain group (`package`) | Pass `package => 'Software'` to `Misk::Apps::Test->new(...)` |
| `unknown package` / `already booted with package` | Unknown profile or Core already booted with another package | Pass a valid `%PACKAGES` name; run in a separate test process |
| `no_write cannot be disabled in 'live' mode` | Passed `no_write => 0` in `live` mode | Move write tests to `mode => 'sandbox'` |
| `clean => 1 is not allowed in 'live' mode` | Passed `clean => 1` in `live` mode | Use `clean => 1` only in `sandbox` mode |
| Empty template output or wrong `rtr->link` | Left at `role => 'test'` | Pass `role => 'admin'` or `role => 'site'` |
| ID collision in empty sandbox (`$prod_id == $sku_id`) | Every table starts at ID `1` in an empty DB | Seed distinct fixture IDs explicitly |

---

## 9. Cheat Sheet

| API | Purpose |
|---|---|
| `Misk::Apps::Test->new(%opts)` | Create writable `sandbox` or mandatory read-only `live` context |
| `package => 'Software'` | Domain group profile selecting active domains (`%PACKAGES`) |
| `$ctx->mode` | Active mode (`'sandbox'` or `'live'`) |
| `$ctx->{path}{tmp_dir}` | Ready-to-use isolated temp directory |
| `perl t/00-compile.t [Mod::Name]` | Timeout-isolated batch check or detailed single-module report |
