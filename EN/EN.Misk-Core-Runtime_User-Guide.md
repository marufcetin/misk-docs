# Misk Runtime System Guide (`Misk::Core::Runtime` & `Misk::Apps::Runtime`)

**Related Modules:** `Misk::Core::Runtime`, `Misk::Apps::Runtime`  
**See Also:** [Core Guide](EN.Misk-Core_User-Guide.md) | [Apps Guide](EN.Misk-Apps_User-Guide.md) | [HTTP Exit & Submodules](EN.Misk-HTTP-Helper-Modules_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Two-Layer Runtime Architecture

In the Misk framework, the runtime engine is divided into two classes:

1. **`Misk::Core::Runtime` (`lib/Misk/Core/Runtime.pm`):** Belongs to the persistent core layer (`$msk->run`). Provides dynamic module loading (`is_module`, `use_module`), action invocation (`call_action`), timing/benchmarking, file/directory helpers, and process exit (`do_exit`).
2. **`Misk::Apps::Runtime` (`lib/Misk/Apps/Runtime.pm`):** Inherits from `Misk::Core::Runtime` and binds to each request context (`$ctx->run`). Adds request-level behavior:
   * Enforcing the `no_write` option (`open_file`, `do_unlink`)
   * Context-aware error and debug output (`debug`, `error`, `do_timeout`)
   * Request cleanup (`http->finalize()`, removal of `.ip` rate-limit and `ctx->{lock}` files, `adb->close_all()`)
   * Throwing `Misk::HTTP::Exit` instead of killing the process in PSGI or `no_exit` mode

---

## 2. Constructors

```perl
# Core runtime (automatically initialized in Misk::Core)
my $core_run = Misk::Core::Runtime->new( msk => $msk );

# Request-level runtime (automatically initialized in Misk::Apps)
my $app_run = Misk::Apps::Runtime->new( ctx => $ctx );
# or short form:
my $app_run = Misk::Apps::Runtime->new($ctx);
```

In application and controller code, it is accessed directly via `$ctx->run` (or `$msk->run` in the core).

---

## 3. Dynamic Module Loading and Action Invocation

| Method | Parameters | Behavior |
|---|---|---|
| `is_module($module)` | Package name (`'Catalog::Model::Product'`) | Checks for the `.pm` file in `@INC` and caches the result (`1` / `0`) |
| `use_module($module, @args)` | Module name and optional `new()` arguments | Validates module name (`^[\w_:]+$`), `require`s it, and returns an object if `new(@args)` exists. When called with no arguments or a single `Misk::Core`/`Misk::Apps` argument, the instance is cached in the request cache (`_mods`) |
| `call_action($module, $action, @args)` | Class, method name, and optional `$ctx` / arguments | Guards against infinite loops (`_call_action`), retrieves the instance via `use_module`, and invokes `$action` |

> **Important Difference:** If the target class or method is not found, `Misk::Apps::Runtime::call_action` writes a `404 Not Found` response in the active HTTP context and finishes via `$self->do_exit()`; if recursion is detected, it returns `500 Internal Server Error`.

```perl
my $run = $ctx->run;

if ( $run->is_module('Catalog::Model::Product') ) {
    my $model = $run->use_module( 'Catalog::Model::Product', $ctx );
}

# Dynamic controller action execution
$run->call_action( 'Catalog::Controller::SiteCatalog', 'show' );
```

---

## 4. Request Cache

Stores in-memory key-value pairs for the lifetime of a given runtime instance:

```perl
$run->set_cache( 'active_menu', \@menu );
$run->set_cache({ a => 1, b => 2 });

my $val = $run->get_cache('active_menu');
my $all = $run->get_cache();

$run->set_cache( 'active_menu', undef ); # deletes a single key
$run->set_cache();                       # clears the entire cache
```

---

## 5. Timing and Benchmarking Tools

### 5.1 `run_time([$unit, $start])`

Calculates elapsed time since startup (`$START_TIME` is initialized with `Time::HiRes::gettimeofday` when the module loads).

* Supported units (`$unit`): `'min'`, `'s'`, `'sec'`, `'ms'`, `'us'` / `'µs'`, `'raw'` (raw number in seconds). If no unit is given, the scale is chosen automatically.
* Resetting the timer: `$run->run_time('reset')` (or `'start'` / `'set'`).

```perl
my $elapsed_auto = $run->run_time();
my $elapsed_ms   = $run->run_time('ms');
my $elapsed_num  = $run->run_time('raw');
```

### 5.2 `benchmark([$label])` and `benchmark_finalize([$label])`

Records step-by-step durations and file/line locations, generating a formatted table string at the end so you can see how much time each stage takes in your application.

```perl
$run->benchmark('Database Query');
# ... operations ...
$run->benchmark('Template Render');
# ... operations ...
my $report = $run->benchmark_finalize('End');
```

---

## 6. Error, Debugging, and Exit Management

| Method | Parameters | Description |
|---|---|---|
| `is_error()` | - | Returns `1` if `$self->{error}->{message}` is non-empty, `0` otherwise |
| `debug(@lines)` | Values to inspect | Formats call site, elapsed time, `mod`/`op`/`id`, `$@`, and `Data::Dumper` output of arguments; in `Apps::Runtime`, prints HTML `<pre>` on Web or plain text on CLI and exits |
| `error($msg, [$debug])` | Error text, debug flag | Logs the error message (unless `$debug`), writes to output, and calls `do_exit($msg)` |
| `do_timeout([$msg])` | Optional error detail | Writes to `STDERR` on CLI or `504 Gateway Timeout` response on Web and exits |
| `do_exit([$msg, $code])` | Exit message and code | Cleans up resources; calls `exit($code // 0)` in CGI/CLI, or `die`s with a `Misk::HTTP::Exit` object in PSGI/`no_exit` mode |

### `Misk::Apps::Runtime::do_exit` Cleanup Order

1. In non-CLI modes, if `$ctx->http` exists, `$ctx->http->finalize()` is called.
2. If `$message` is present, a warning/log trace is emitted via `cluck`.
3. The client IP's `.ip` rate-limit file under `$ctx->{path}->{session_dir}` is deleted (`do_unlink`).
4. All `.lock` files tracked in `$ctx->{lock}` are removed from `$ctx->{path}->{lock_dir}`.
5. `$ctx->{adb}` database handles are closed (`close_all()`).
6. If `no_exit` is active or `http_mode eq 'psgi'`, throws `die Misk::HTTP::Exit->new( status => ($is_fatal ? 500 : 200), message => ..., is_fatal => ... )`; otherwise terminates the process with `exit($code // 0)`.

---

## 7. File, Directory, and System Helpers

| Method | Signature | Description |
|---|---|---|
| `open_file` | `$run->open_file($file_path, $mode)` | Opens a file; applies `binmode` + `LOCK_EX` in write mode (`>`). Under `Apps::Runtime`, blocks write mode if `no_write` is active (returns `undef`) |
| `close_file` | `$run->close_file($fh, $unlock)` | Unlocks (`LOCK_UN`) if `$unlock` is true and closes the file |
| `do_path` | `$run->do_path($dir, [$file])` | Creates the directory via `do_mkdir` if missing; returns `"$dir/$file"` if `$file` is given |
| `do_mkdir` | `$run->do_mkdir(@dirs)` | Normalizes backslashes to `/` and creates the full directory tree (no-op under `$^C` syntax check) |
| `do_unlink` | `$run->do_unlink(@files)` | Deletes files (no-op in `Apps::Runtime` if `no_write` is active) |
| `do_rmdir` | `$run->do_rmdir(@dirs)` | Removes empty directories |
| `do_chmod` | `$run->do_chmod($mode, $file_path)` | Updates file permissions |
| `do_rename` | `$run->do_rename($src, $dst)` or `([$s1,$d1], ...)` | Renames files/directories |
| `do_copy` | `$run->do_copy($src, $dst)` or `([$s1,$d1], ...)` | Copies via `File::Copy::copy` |
| `do_move` | `$run->do_move($src, $dst)` or `([$s1,$d1], ...)` | Moves via `File::Copy::move` |
| `do_file` | `$run->do_file($file)` | Executes a Perl file with `do` and catches parse/I/O errors |
| `do_system` | `$run->do_system(@cmd_parts)` | Executes an external command, logs the exit code, and returns stdout |
| `do_sleep` | `$run->do_sleep($seconds)` | Sleeps with fractional-second precision (`Time::HiRes::sleep`) |
| `do_eval` | `$run->do_eval($code_str)` | Evaluates a Perl code string with `eval` (`1` / `0`) |
| `do_caller` | `$run->do_caller([caller()])` | Returns a call-stack summary string (`CALLER: { SUB: ..., FILE: ..., LINE: ... }`) |
| `chompln` | `$run->chompln($line)` | Strips `\r\n`, `\n`, or `\r` line endings |
| `dumper` | `$run->dumper(@vars)` | Returns `Data::Dumper::Dumper` output |
| `wait_file` | `$run->wait_file($file, [$limit])` | Waits with exponential backoff (starting at `0.1s`) until the file is deleted; returns `1` if still present, `0` if gone |
