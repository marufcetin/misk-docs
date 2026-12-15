# Misk::Core User Guide

**Related Modules:** `Misk::Core`, `Misk::Core::Config`, `Misk::Core::Log`, `Misk::Core::Event`, `Misk::Core::Job`, `Misk::Core::Queue`, `Misk::Core::Worker`, `Misk::Core::Cron`, `Misk::Core::Daemon`, `Misk::Core::Instance`  
**See Also:** [Background Processing Guide (Daemon/Worker/Cron/Queue)](EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md) | [Router Guide](EN.Misk-Core-Routing_System.md) | [Runtime Guide](EN.Misk-Core-Runtime_User-Guide.md) | [Session Guide](EN.Misk-Session_User-Guide.md) | [Architecture Map](EN.Misk-Framework_Architecture-and-Usage-Map.md)  
**Version:** `4.2.0`

---

## 1. Overview and Two-Layer Architecture

`Misk::Core` (`lib/Misk/Core.pm`) is the **persistent engine** layer of the Misk framework. It manages the singleton core context (`$msk`) that lives for the lifetime of the application across all execution modes, including CGI, PSGI/Plack, CLI, and background workers/daemons.

* **Persistent Layer (`Misk::Core` / `$msk`):** Security environment sanitization, path resolution, configuration (`cfg`, `path`), logging (`log`), event manager (`event`), database (`adb`), service/utility managers (`service`, `util`), router (`rtr`), and signal handlers (`__WARN__`, `__DIE__`, `PIPE`, `TERM`, `INT`).
* **Transient Layer (`Misk::Apps` / `$ctx`):** The request context generated on each HTTP/CLI request (can access the core via `$ctx->msk`). See the [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md) for details.

---

## 2. `Misk::Core` Lifecycle and API

### 2.1 Boot and Singleton Access

```perl
use Misk::Core;

# Boot the application engine (idempotent - returns existing $msk when called again)
my $msk = Misk::Core->boot(
    role      => 'site',        # 'site' | 'admin' | 'api' | 'cli'
    env       => $psgi_env,     # hashref in PSGI environment
    http_mode => 'psgi',        # 'cgi' | 'psgi' | 'cli'
    root_dir  => '/var/www/app',
    dbase_dir => '/var/www/app/.amberdb',
);

# Access the existing core from any module (does not boot)
my $msk = Misk::Core->instance();
```

When `boot(%args)` is executed, the following steps run in order (if an error occurs at any step, `_booted` is rolled back):
1. `_init_security()`: Clears environment variables (`IFS`, `CDPATH`, `PERL5LIB`, unsafe `PATH`, etc.) and locks `$ENV{PATH}` to safe system paths (`MISK_SAFE_PATH` is supported).
2. `init_setup(%args)`: Resolves directory paths and web URLs via `Misk::Core::Config`.
3. `Misk::Core::Log`: Initializes the logging service with `$msk->{path}{log_dir}` (default `.amberdb/logs`).
4. `_init_signals()`: Installs `__WARN__`, `__DIE__`, `SIGPIPE` (except `psgi`), and `SIGTERM`/`SIGINT` handlers for CGI/CLI (treats safe exits from `Misk::HTTP::Exit` and `MISK_EXIT` as non-fatal).
5. `load_config('core')` and appends `safe_path` if configured.
6. Initializes the `AmberDB` database object (`$msk->{adb}`), preloads schemas (`load_schemas()`) onto the persistent engine, and synchronizes `ramdisk_dir`, `config_rdir`, `lock_dir`, and `session_dir`.
7. Creates `Misk::Service` (`$msk->service`), `Misk::Util` (`$msk->util`), `Misk::Core::Event` (`$msk->event`), and `Misk::Core::Router` (`$msk->rtr`) components; discovers domain manifests via `list_domain_tree()`.
8. Registers common web/domain configurations and declarative `events` subscriptions from active manifests once via `init_config()`; then locks `$msk` keys with `Hash::Util::lock_keys` / `lock_value` (`cfg`, `path`).

> **Why at the Boot Layer?** Loading schemas, common configuration, and manifest event subscriptions once at boot prevents repeated disk reads on every HTTP request and avoids duplicate listener registrations in PSGI workers.

### 2.2 Component and Configuration Accessors

| Method / Accessor | Return / Behavior | Description |
|---|---|---|
| `Misk::Core->instance()` | `$msk` | Returns the singleton core object |
| `Misk::Core->boot(%args)` | `$msk` | Boots the engine (double-boot protected) |
| `$msk->adb` | `AmberDB` | Persistent AmberDB object for the core |
| `$msk->run` | `Misk::Core::Runtime` | Persistent core runtime engine object (see [Runtime Guide](EN.Misk-Core-Runtime_User-Guide.md)) |
| `$msk->rtr` | `Misk::Core::Router` | Persistent router object (see [Router Guide](EN.Misk-Core-Routing_System.md)) |
| `$msk->service` | `Misk::Service` | Service manager (see [Service Guide](EN.Misk-Service_User-Guide.md)) |
| `$msk->util` | `Misk::Util` | Utility manager (see [Util Guide](EN.Misk-Util_User-Guide.md)) |
| `$msk->log` | `Misk::Core::Log` | Logging object |
| `$msk->event` | `Misk::Core::Event` | Event manager |
| `$msk->cfg(...)` | Value / Hashref | Configuration read and write (see below) |
| `$msk->get($expr, @args)` | Component / Submodule | Resolves expressions like `'service.email'` or `('util', 'json')` |
| `$msk->load_config($name, $force)` | Hashref | Loads `config/$name.conf` |
| `Misk::Core->register($name, \&cb)` | - | Registers a custom lazy component builder |
| `$msk->init_setup(%opts)` | `($root, $base, $dbase)` | Resolves paths and HTTP URLs |

```perl
# Polymorphic component access
my $mail = $msk->get('service.email');
my $json = $msk->get('util', 'json');

# Config read/write
my $site_id = $msk->cfg('site_id');             # read
my $smtp_host = $msk->cfg('email', 'host');     # read
$msk->cfg('core', 'site_title', 'New Title');   # write
```

---

## 3. `Misk::Core::Config` (`lib/Misk/Core/Config.pm`)

A zero-dependency singleton configuration store shared by `Misk::Core`, `Misk::Server`, `Misk::Apps`, and `Misk::DB`. It reads TSV-formatted `.conf` files, decrypts `ENC:`-prefixed values using `Misk::Service::Crypt`, and writes compiled `.pl` caches when a RAM-disk is available.

### Core Methods

| Method | Signature / Usage | Description |
|---|---|---|
| `instance` | `Misk::Core::Config->instance(%opts)` | Retrieves or configures the singleton instance |
| `new` / `configure` | `$cfg->configure(config_dir => '...')` | Sets `config_dir`, `config_rdir`, `ramdisk_dir`, `crypt`, `http_env` |
| `reset` | `Misk::Core::Config->reset()` | Resets the singleton instance (especially useful in tests) |
| `resolve_paths` | `$cfg->resolve_paths(%opts)` | Computes `root_dir`, `base_dir`, `dbase_dir` (`.amberdb`), `log_dir`, `config_dir`, `lock_dir`, `session_dir`, `token_dir`, `img_dir`, `tpl_dir` |
| `path` | `$cfg->path()` / `$cfg->path('dbase_dir')` | Returns the resolved paths hashref or a single path |
| `http_env` | `$cfg->http_env(\%set)` | Reads/merges default HTTP environment headers |
| `load` | `$cfg->load($cfg_file, $force_or_opts)` | Loads `$config_dir/$cfg_file.conf` (`$force` or `{ force => 1, on_error => sub {...} }`) |
| `get` | `$cfg->get('section.key', $default)` | Reads a dot-notated or top-level key |
| `set` | `$cfg->set('section.key', $val)` | Writes an in-memory configuration value |
| `has` | `$cfg->has('section.key')` | Returns `1` if the key exists, `0` otherwise |

```perl
my $cfg = Misk::Core::Config->instance();
$cfg->resolve_paths( root_dir => '/var/www/app' );
$cfg->load('core');
$cfg->load('corporate');

my $site_id = $cfg->get('site_id', 'default');
my $host    = $cfg->get('corporate.site_name');
```

---

## 4. `Misk::Core::Log` (`lib/Misk/Core/Log.pm`)

Writes to domain-based daily log files (`{log_dir}/{domain}_YYYY-MM-DD.log`) while also maintaining an in-memory message buffer (`messages`) for the duration of the request.

### Methods

| Method | Parameters | Description |
|---|---|---|
| `new` | `Misk::Core::Log->new({ log_dir => '...', ctx => $ctx })` | Creates an instance (falls back to `$ctx->{path}{log_dir}`, `$dbase_dir/logs`, or `./.amberdb/logs` if `log_dir` is omitted) |
| `write` | `($domain, $type, $message, $user_id, $sess_id, $pid_id, $ip_addr)` | Writes a raw log entry to file and memory buffer |
| `log_write` | `($domain, $type, $message [, $user_id, $sess_id, $ctx])` | Resolves `user_id` (`admin_...`/`member_...`), `pid_id`, `sess_id`, and `remote_addr` from active `$ctx` and calls `write()` |
| `error` / `warn` / `info` / `debug` | `($msg)` | Shortcuts: `log_write('error','ERROR',$msg)`, `('error','WARN',$msg)`, `('info','INFO',$msg)`, `('debug','DEBUG',$msg)` |
| `messages` | `([$domain [, $type]])` | Returns filtered messages from the memory buffer as an arrayref |
| `last_message` | `()` | Returns the last log entry hashref in the buffer |
| `clear` | `([$domain])` | Clears the entire buffer or entries for a specific `domain` |

```perl
my $log = $msk->log;
$log->info('Application started');
$log->log_write('form', 'INVALID', 'Invalid email address');

my $errors = $log->messages('error', 'FATAL');
```

---

## 5. `Misk::Core::Event` (`lib/Misk/Core/Event.pm`)

A priority-ordered, error-isolated Pub-Sub / Hook system with wildcard and lazy module loading support.

### Methods

| Method | Description |
|---|---|
| `new(%opt)` | Created with `resolver => \&code`, `logger => \&code`, `max_depth => 8` options |
| `on($event, $cb, %opt)` | Adds a listener. `%opt`: `priority` (default `100`; lower runs first), `once => 1`, `module`, `method`. Wildcards (`sales.order.*`) supported |
| `once($event, $cb, %opt)` | Registers a one-time listener (`once => 1`) |
| `defer($event, $module, $method, %opt)` | Registers lazily without loading the module; loads via `resolver` on first trigger |
| `register_manifest_events(\%manifest, $dom_key)` | Registers the `events => [{ on, module, method, priority }]` list from a domain manifest once |
| `off($event [, $cb])` | Removes the specified callback or all listeners for the event |
| `trigger($event, @args)` | Executes listeners sequentially in separate `eval` blocks. Returns result list in list context, or successful listener count in scalar context |
| `filter($event, $value, @args)` | Value transformation pipeline: each listener passes `$cb->($value, @args)` output to the next |
| `halt($event)` | Stops propagation of the active `trigger` (veto) |
| `has_listeners($event)` | Returns `1` if a matching listener exists, `0` otherwise |
| `events()` | Returns all registered event and wildcard names in sorted order |
| `clear()` | Resets all listeners and state counters |

```perl
# Direct or lazy registration
$msk->event->on('sales.order.created', sub {
    my ($order_id, $order) = @_;
    ...
}, priority => 10);

$msk->event->defer('sales.order.created', 'Accounting::Model::Stock', 'on_order_created', priority => 20);

# Pipeline filtering
my $final_price = $msk->event->filter('sales.price.calc', $base_price, $product);
```

---

## 6. `Misk::Core::Job`, `Misk::Core::Queue`, `Misk::Core::Worker`, and `Misk::Core::Daemon`

Four components work together to decouple heavy or external I/O tasks (e.g., sending SMTP email) from HTTP response times:

### 6.1 `Misk::Core::Job` (`lib/Misk/Core/Job.pm`)

Provides class-level methods:

| Method | Description |
|---|---|
| `Misk::Core::Job->register($job_name, \&handler)` | Binds a coderef directly to a job name |
| `Misk::Core::Job->defer($job_name, $module, $method)` | Lazy registration that `require`s the module and resolves the method on first invocation |
| `Misk::Core::Job->handler($job_name)` | Returns the job's coderef (resolves and caches if deferred) |
| `Misk::Core::Job->unregister($job_name)` | Removes the job registration |
| `Misk::Core::Job->registered_jobs()` | Returns all registered job names in sorted order |
| `Misk::Core::Job->has_handler($job_name)` | Returns `1` if registered, `0` otherwise |
| `Misk::Core::Job->clear()` | Clears all registrations (for tests) |

### 6.2 `Misk::Core::Queue` (`lib/Misk/Core/Queue.pm`)

Uses a Maildir + Base64-TSV journal spool directory per named queue (`queue_dir/<name>/{seq,tmp,pending,processing,failed,done}`). Job files are written atomically via `Misk::Util::Storage` with zero-padded 12-digit FIFO IDs (`000000000001.job`); completed jobs are archived into `done/YYYY-MM-DD.journal`, and moved to `failed/` once `max_attempts` (default `3`) is exceeded. Accessed via `$msk->queue($name)` or `$ctx->queue($name)`.

| Method | Parameters / Options | Description |
|---|---|---|
| `new(%opt)` | `name`, `queue_dir`, `lock_dir` | Prepares the specified named queue (default name: `default`) |
| `push($event, \%payload, %opts)` | `delay`, `next_run_at`, `max_attempts`, `idempotency_key` | Enqueues a `pending` job; returns zero-padded `$job_id` or `undef` on error |
| `claim($limit, %opts)` | `status`, `now` | Atomically moves eligible jobs into `processing/` and returns them |
| `ack($job)` | - | Records the job in `done/YYYY-MM-DD.journal` and removes it from `processing/` |
| `fail($job, $error)` | - | Moves to `pending/` with exponential backoff (`retry`) if attempts remain, or to `failed/` if exhausted |
| `release($job)` / `reclaim_stale($sec)` / `reschedule($job, $at)` | - | Releases a job, recovers stalled `processing/` jobs, and reschedules |
| `failed_jobs()` / `replay_failed($id)` | - | Lists dead-letter (`failed/`) jobs and re-enqueues them |
| `process([$limit])` | Default `50` | Invokes `Misk::Core::Job->handler` for pending tasks; returns `{ processed, failed, skipped }` |
| `retry([$limit])` | Default `10` | Re-processes `retry` tasks whose `next_run_at` has arrived |
| `status()` | - | Returns `{ pending, processing, done, failed, retry }` counts |
| `clean([$days])` | Default `7` | Cleans up expired `done/*.journal` and `failed/*.job` records |

```perl
use Misk::Core::Job;

Misk::Core::Job->defer('email.send', 'Misk::Service::Email', 'handle_queue_job');

my $mail_q = $ctx->queue('mail');
my $job_id = $mail_q->push(
    'email.send',
    { from => 'noreply@example.com', to => 'user@example.com', subject => 'Confirmation', body => '...' },
    idempotency_key => 'order_confirm:1042',
);

# One-shot processing
my $stats = $mail_q->process(20);
```

### 6.3 `Misk::Core::Worker` and `Misk::Core::Daemon`

For detailed examples, disk spool layout, cron syntax, and the `Event -> Queue` bridge, see the **[Background Processing Guide (Daemon, Worker, Queue, Job, Cron, Event)](EN.Misk-Core-Daemon-Worker-Cron_User-Guide.md)**.

- **`Misk::Core::Worker` (`lib/Misk/Core/Worker.pm`) & `Misk::Core::Cron` (`lib/Misk/Core/Cron.pm`):** Allows external modules to register their own isolated worker definitions (`type => 'queue' | 'interval' | 'cron' | 'command'`) without touching the daemon core (`register`, `load_registry`, `save_registry`, `run`). The `cron` type parses standard 5-field cron expressions (`0 2 * * *`, `*/15 * * * 1-5`, `@daily`, `@hourly`, `@weekly`, `@monthly`) via `Misk::Core::Cron`, prevents double execution within the same minute using `daemon/cron_<name>.state`, and can run either `module`/`method` directly or `job`/`payload` (enqueueing a job). Each worker runs with its own `flock` PID lock, `SIGTERM`/`SIGINT` handling, and `daemon.epoch` polling.
- **`Misk::Core::Daemon` (`lib/Misk/Core/Daemon.pm`):** A multi-process supervisor that monitors registered workers as separate processes via `Misk::Util::OS::spawn_process`. Accessed via `$msk->daemon()` / `$ctx->daemon()`:
  - `ensure_worker(%spec)`: Persists the worker definition to `daemon/workers.json` and sends a `reload()` signal if the daemon is running.
  - `ensure_running()`: Performs an O(1) `flock` check on `daemon.pid` during CGI/PSGI/CLI calls; starts `bin/misk daemon run` in the background only if the daemon is not running.
  - `status()`, `reload()`, `stop()`, `run(%opts)`: Supervisor lifecycle, exponential backoff restarts after crashes, and live worker addition/removal via `daemon.epoch`.

---

## 7. `Misk::Core::Instance` (`lib/Misk/Core/Instance.pm`)

Used by lightweight modules such as domain view/menu modules to import only `$msk` and `$ctx` without triggering session or router side effects:

```perl
package Domain::View::AdminMenu;
use Misk::Core::Instance; # exports strict, warnings, v5.16, utf8 + $msk and $ctx
```
