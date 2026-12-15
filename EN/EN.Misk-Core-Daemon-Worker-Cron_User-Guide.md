# Misk::Core Background Processing Guide (Daemon, Worker, Queue, Job, Cron, Event)

**Related Modules:** `Misk::Core::Daemon`, `Misk::Core::Worker`, `Misk::Core::Cron`, `Misk::Core::Queue`, `Misk::Core::Job`, `Misk::Core::Event`, `Misk::Service::Email`  
**Access:** `$ctx->daemon`, `$ctx->queue($name)`, `$ctx->event`, `bin/misk daemon|worker`  
**See Also:** [Misk::Core Guide](EN.Misk-Core_User-Guide.md) | [Misk::Service Guide](EN.Misk-Service_User-Guide.md) | [CLI Guide](EN.Misk-CLI_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Architectural Overview

The Misk background processing layer is designed to completely decouple short-lived HTTP (CGI/PSGI) requests from long-running I/O (SMTP email, invoice/report generation, periodic maintenance) and scheduled tasks:

```
HTTP / CLI Request ($ctx)
  ├── Synchronous events ────────► Misk::Core::Event (in-request pub/sub & filter)
  ├── Job enqueueing ────────────► Misk::Core::Queue ($ctx->queue('mail')->push(...))
  └── Singleton check ───────────► Misk::Core::Daemon ($ctx->daemon()->ensure_running())
                                        │  (O(1) flock probe; spawns if not running)
                                        ▼
                          Misk::Core::Daemon (Supervisor)
                            ├── worker: mail    (type => 'queue',    queue => 'mail')
                            ├── worker: report  (type => 'cron',     cron => '0 2 * * *')
                            ├── worker: cleanup (type => 'interval', interval => 300)
                            └── worker: custom  (type => 'command',  cmd => [...])
```

Core principles:
- **Process Isolation:** Each worker is a separate OS process (`Misk::Util::OS::spawn_process`). A slow SMTP server or a crashing report worker does not block other workers or HTTP requests.
- **Singleton Lock (`flock`):** Both the daemon and each worker hold an `flock` lock on their respective `.pid` files. If a process crashes, the OS automatically releases the lock; stale PID file issues do not occur.
- **Explicit Bridge:** `Event` is synchronous; when an event needs to be offloaded to the background, the listener explicitly calls `$ctx->queue(...)->push(...)` or `$ctx->service->email->send_email(...)`.

---

## 2. Disk and Spool Directory Layout

All runtime files are stored under `dbase_dir` (default `./.amberdb`) and resolved via `AmberDB->get_path(...)`:

```text
.amberdb/
├── lock/
│   ├── daemon.pid                  # Main supervisor flock lock
│   ├── worker_<name>.pid           # Separate flock lock per worker
│   └── queue_<name>.lock           # Queue seq / reclaim lock
├── daemon/
│   ├── workers.json                # Persistent worker registry
│   ├── daemon.epoch                # Live reload signal (epoch file)
│   ├── status.json                 # Latest worker status snapshot
│   └── cron_<name>.state           # Last executed minute key (double-trigger guard)
└── queue/
    └── <queue_name>/               # e.g., mail, reports, default
        ├── seq                     # Zero-padded counter (000000000001.job)
        ├── tmp/                    # Atomic write staging area
        ├── pending/                # Queued and retry-waiting jobs
        ├── processing/             # Active jobs claimed by a worker
        ├── failed/                 # Dead-letter jobs after max_attempts
        └── done/
            └── YYYY-MM-DD.journal  # Daily Base64-TSV archive of completed jobs
```

---

## 3. `Misk::Core::Job` and `Misk::Core::Queue` (Persistent Job Queue)

### 3.1 `Misk::Core::Job` — Job Name → Handler Registry

`Misk::Core::Job` is not a scheduler; it maps a queued `event` name to the Perl function to execute. To preserve CGI/PSGI performance, lazy registration with **`defer`** is recommended (the module is `require`d only when a worker processes the job):

```perl
use Misk::Core::Job;

# Lazy registration (recommended): module is loaded only when the worker runs
Misk::Core::Job->defer('report.daily_sales', 'Sales::Model::Report', 'handle_daily_job');

# Direct coderef registration
Misk::Core::Job->register('cache.warm', sub {
    my ($payload, $job_meta) = @_;
    ...
    return 1;
});
```

### 3.2 `Misk::Core::Queue` — Maildir + Base64-TSV Spool

`Queue` atomically writes JSON payloads as Base64-TSV lines into `.job` files via `Misk::Util::Storage` (`tmp/` → `sync` → `atomic_rename` → `pending/`).

```perl
my $q = $ctx->queue('reports');

my $job_id = $q->push(
    'report.daily_sales',
    { date => '2026-12-12', format => 'xlsx' },
    idempotency_key => 'daily_sales:2026-12-12',   # Prevents duplicate writes if key is already pending/processing
    delay           => 0,                           # Optional delay (seconds)
    max_attempts    => 3,                           # Default: 3
);
```

**Lifecycle Methods:**

| Method | Description |
|---|---|
| `push($event, \%payload, %opts)` | Adds a job under `pending/`; returns 12-digit `$job_id` (`000000000001`). |
| `claim($limit, %opts)` | Atomically moves jobs with `next_run_at <= now` into `processing/`. |
| `ack($job)` | Appends the job to `done/YYYY-MM-DD.journal` and removes the `processing/` file. |
| `fail($job, $error)` | Moves to `pending/` (`status => 'retry'`) with exponential backoff (`30s * 2^(attempt-1)`) if attempts remain, or to `failed/` if exhausted. |
| `release($job)` | Returns the job to `pending/` if no handler is found or upon interruption. |
| `reclaim_stale([$timeout])` | Recovers `processing/` jobs exceeding `stale_timeout` (default `300s`) (moves back to `pending/` or to `failed/`). |
| `reschedule($job, $next_run_at)` | Updates the job's scheduled execution time. |
| `failed_jobs()` / `replay_failed($id)` | Lists dead-letter (`failed/`) jobs and re-enqueues them into `pending/`. |
| `process([$limit])` / `retry([$limit])` | Processes queued jobs or due `retry` jobs (`{ processed, failed, skipped }`). |
| `status()` | Returns queue depth counts: `{ pending, processing, done, failed, retry }`. |
| `clean([$days])` | Deletes `done/*.journal` and `failed/*.job` files older than `$days` (default `7`). |

> **Delivery Guarantee (At-Least-Once):** If a process crashes immediately after the handler finishes and before `ack()`, the job may run again. Therefore, store only data (`order_id`, `date`) in the payload and write idempotent handlers.

---

## 4. `Misk::Core::Cron` (5-Field Calendar Scheduler)

While `interval` simply waits a fixed number of seconds between runs, `Misk::Core::Cron` runs according to real calendar time (e.g., every night at `02:00`, weekdays at `08:30`, 1st of every month).

### 4.1 Supported Cron Expressions

5 fields: `<minute> <hour> <day_of_month> <month> <day_of_week>`

| Field | Range | Names / Special Values |
|---|---|---|
| Minute | `0..59` | `*`, `*/15`, `0,30`, `10-20` |
| Hour | `0..23` | `*`, `*/2`, `9-18/2` |
| Day of Month (`mday`) | `1..31` | `*`, `1,15`, `1-5` |
| Month (`month`) | `1..12` | `jan..dec` (case-insensitive) |
| Day of Week (`wday`) | `0..7` (`0` and `7` are Sunday) | `sun..sat`, `1-5` (Mon-Fri) |

**Built-in Macros:** `@hourly` (`0 * * * *`), `@daily` / `@midnight` (`0 0 * * *`), `@weekly` (`0 0 * * 0`), `@monthly` (`0 0 1 * *`), `@yearly` / `@annually` (`0 0 1 1 *`).

> **Vixie DOM/DOW Rule:** When neither day-of-month nor day-of-week is `*` (e.g., `0 9 15 * 1`), the job runs when **either** matches (OR logic — i.e., on the 15th of every month **or** every Monday at 09:00). If either field is `*`, both conditions must be satisfied.

### 4.2 Direct API Usage

```perl
use Misk::Core::Cron;

my $compiled = Misk::Core::Cron->parse('0 2 * * 1-5');   # Croaks if invalid
if ( Misk::Core::Cron->matches( $compiled, time() ) ) {
    ...
}
my $next_ts = Misk::Core::Cron->next_run( '*/15 * * * *', time() );
```

---

## 5. `Misk::Core::Worker` (Isolated Worker Registry and Runner)

`Misk::Core::Worker` supports four distinct worker types:

### 5.1 Type 1: `queue` (Queue Consumer)

```perl
$ctx->daemon()->ensure_worker(
    name             => 'mail',
    type             => 'queue',
    queue            => 'mail',
    poll_interval    => 2,      # Queue check interval (sec)
    batch_size       => 20,     # Number of jobs to claim per cycle
    stale_timeout    => 300,    # processing/ recovery threshold (sec)
    reclaim_interval => 60,     # reclaim_stale check frequency (sec)
    max_attempts     => 3,
);
```

### 5.2 Type 2: `cron` (Calendar-Based Scheduled Job)

Can operate in two modes: invoke a module/method directly **or** push a periodic job (`job` + `payload`) onto a target queue:

```perl
# A) Cron worker calling a module/method directly
$ctx->daemon()->ensure_worker(
    name          => 'daily_cleanup',
    type          => 'cron',
    cron          => '30 3 * * *',              # Every night at 03:30
    module        => 'Supply::Model::Cleanup',
    method        => 'purge_expired_tokens',
    poll_interval => 5,
);

# B) Cron worker enqueueing a job at a scheduled time (with reports queue)
$ctx->daemon()->ensure_worker(
    name          => 'daily_sales_cron',
    type          => 'cron',
    cron          => '0 2 * * *',               # Every night at 02:00
    queue         => 'reports',
    job           => 'report.daily_sales',
    payload       => { format => 'xlsx' },
    poll_interval => 5,
);
```

*Note:* Every time a `cron` worker runs, it writes the minute key (`int(time()/60)`) to `daemon/cron_<name>.state`; even if the worker or daemon restarts within the same minute, the job will not fire a second time.

### 5.3 Type 3: `interval` (Fixed-Interval Periodic Job)

```perl
# Persistent registration (writes to workers.json and sends reload signal to running daemon):
$ctx->daemon()->ensure_worker(
    name     => 'amberdb_sync',
    type     => 'interval',
    interval => 5,                   # Every 5 seconds
    module   => 'AmberDB',
    method   => 'ramdisk_sync_all',
);
```

> **`Worker->register(...)` vs `$daemon->ensure_worker(...)`:** `Misk::Core::Worker->register(...)` only registers in the current process memory (does not write to `workers.json`; used in standalone CLI/test scripts running `Worker->run()`). To have the background `Misk::Core::Daemon` supervisor manage the worker, use `$ctx->daemon()->ensure_worker(...)` (writes atomically to `workers.json` and triggers `reload()`).

### 5.4 Type 4: `command` (External Command Process)

```perl
$ctx->daemon()->ensure_worker(
    name => 'custom_indexer',
    type => 'command',
    cmd  => [ $^X, 'bin/cli.pl', 'catalog', 'reindex' ],
    cwd  => $ctx->{path}->{root_dir},
);
```

---

## 6. `Misk::Core::Daemon` (Multi-Worker Supervisor)

`Misk::Core::Daemon` spawns all enabled (`enabled => 1`) workers in `workers.json` as child processes, restarts crashed workers with exponential backoff (`0.5s`, `1s`, `2s` ... `max_backoff => 30s`), and applies newly added/removed workers live whenever `daemon.epoch` changes.

```perl
my $daemon = $ctx->daemon();

# 1. Register / update worker (workers.json + live reload)
$daemon->ensure_worker(
    name          => 'reports',
    type          => 'queue',
    queue         => 'reports',
    poll_interval => 2,
);

# 2. Safely start background daemon during CGI / PSGI request (~0.05 ms flock check)
$daemon->ensure_running();

# 3. Status query, reload signal, and graceful shutdown
my $st = $daemon->status();     # { running => 1|0, pid => ..., epoch => ..., workers => {...} }
$daemon->reload();              # updates daemon.epoch
$daemon->stop( timeout => 5 );  # stops Daemon + all child workers
```

### Automatic Email Queue (`Misk::Service::Email`)

When `Misk::Service::Email::send_email(...)` is called:
1. Recipient/subject/body are validated early (`@localhost` and missing fields are rejected before entering the queue).
2. The job is written to the `mail` queue (`email.send`).
3. `$daemon->ensure_worker(name => 'mail', type => 'queue', queue => 'mail', ...)` and `$daemon->ensure_running()` are called to automatically start the background sender.
4. To disable: pass `auto_daemon => 0` in the call, set `daemon.auto_start => 0` in config, or set `MISK_DISABLE_AUTO_DAEMON=1` in the environment. Actual SMTP delivery is performed inside the worker by `_send_email()`.

---

## 7. `Event` → `Queue` Explicit Bridge Pattern

When a domain event (such as `sales.order.created`) is triggered in `eticaretim`, long-running work should not execute directly inside the handler; instead, it should be offloaded to a queue:

```perl
# Inside Domain Manifest:
events => [
    { on => 'sales.order.created', module => 'Sales::Action::OrderNotify', method => 'on_order_created' },
]

# Triggering side (e.g., order confirmation flow):
#   $ctx->{event}->trigger('sales.order.created', $order_id, $customer_email);

# Inside Sales::Action::OrderNotify:
sub on_order_created {
    my ( $order_id, $customer_email ) = @_;
    my $ctx = Misk::Apps->instance();

    # Email (pushes to mail queue and automatically triggers mail daemon)
    $ctx->service->email->send_email(
        from            => $ctx->{msk}{cfg}{site_email},
        to              => $customer_email,
        subject         => "Order #$order_id Received",
        body            => $html_body,
        idempotency_key => "order_confirm:$order_id",
    );

    # Dedicated queue for invoice / heavy work + duplicate-generation guard + ensure_running
    $ctx->queue('invoice')->push(
        'invoice.generate',
        { order_id => $order_id },
        idempotency_key => "invoice:$order_id",
        max_attempts    => 3,
    );
    $ctx->daemon()->ensure_worker( name => 'invoice', type => 'queue', queue => 'invoice' );
    $ctx->daemon()->ensure_running();
}
```

---

## 8. `bin/misk` Command-Line Management

To run as a foreground supervisor in production (e.g., `systemd`) or inspect during development:

```bash
# Run supervisor in the foreground (systemd / development)
perl bin/misk daemon run --root=/var/www/eticaretim

# Status JSON output, live reload, and stop
perl bin/misk daemon status --root=/var/www/eticaretim
perl bin/misk daemon reload --root=/var/www/eticaretim
perl bin/misk daemon stop   --root=/var/www/eticaretim

# List registered workers or run a single worker directly
perl bin/misk worker list --root=/var/www/eticaretim
perl bin/misk worker run --name=mail --root=/var/www/eticaretim
```

*Note:* `ensure_running()` and `Daemon->run()` automatically propagate current `@INC` / `PERL5LIB` paths and the `--daemon-dir` parameter to spawned child processes.
