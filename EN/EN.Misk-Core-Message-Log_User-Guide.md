# Misk::Core::Message & Misk::Core::Log — User Guide

This guide explains why Misk separates **request-scoped user/application messages** (`Misk::Core::Message`), **persistent technical logging** (`Misk::Core::Log`), and **fatal runtime errors** (`Misk::Core::Runtime`), how each works under the hood, and when to use each in day-to-day code.

---

## 1. Responsibility Separation

| Layer | Accessor | Audience | Contents | Lifecycle |
|---|---|---|---|---|
| `Misk::Core::Message` | `$ctx->msg` | End user, API client, CLI user | Validation errors, business warnings, info notices, success confirmations | Request-scoped (cleared in `reset_request()`) |
| `Misk::Core::Log` | `$ctx->log` / `$msk->log` | Developer, sysadmin | Audit trail, invalid requests, auth failures, system events, debug records | Persistent daily log files (`<log_dir>/<domain>_YYYY-MM-DD.log`) + request-cleared memory buffer |
| `Misk::Core::Runtime` | `$ctx->run` / `$msk->run` | Framework, process | Fatal failures, `die`/`eval`, `do_exit`, `debug()` dump | Process / request execution control |

### Which One Should I Use?

| Scenario | Right Place | Why |
|---|---|---|
| `"Out of stock"`, `"Invalid email format"` | `$ctx->msg->error(...)` | User/client-facing business feedback; should not pollute server logs. |
| `"Price saved as 0"` | `$ctx->msg->warn(...)` | Operation succeeded, but the user should be alerted (`has_error` remains `0`). |
| `"List item deleted successfully."` | `$ctx->msg->success(...)` | Unlike legacy `$ctx->{error}->{message}`, success notices carry their true type. |
| `"Failed login: user=alice ip=..."` | `$ctx->log->log_write('invalid', 'AUTH', ...)` | Security/audit event; must persist on disk without leaking internals to the client. |
| `"Payment gateway 30s timeout"` | `$ctx->log->error(...)` + `$ctx->msg->error(...)` | Technical root cause goes to the log; a safe message goes to the user. |
| Multi-line bot/maintenance progress output | Local `$out` + `$gui->print_say($text)` | Neither an audit log nor a structured notification; render directly as plain text output. |
| Missing critical module, unexpected `die` | `Misk::Core::Runtime` (`error` / `do_exit`) | Execution cannot safely continue; abort and log. |

---

## 2. `Misk::Core::Message` (`$ctx->msg`)

Lazy-loaded on `Misk::Apps` via `$ctx->msg` — if a request adds no messages, no object is allocated. It has zero dependency on `Log`, `HTTP`, or `Web`, so it works identically across `Site`, `Admin`, `API`, and `CLI`.

### Why Hashref Entries Instead of a Flat String?
The legacy `$ctx->{error}->{message}` string mixed errors and success notices together and could not associate a message with a specific form field or API error code. `Misk::Core::Message` keeps each entry small and structured:

```perl
{
    type  => 'error',          # error | warning | info | success
    text  => 'Out of stock',
    field => 'qty',            # optional: form field or JSON validation key
    code  => 'OUT_OF_STOCK',   # optional: API clients & future i18n mapping
}
```

- Unknown `type` values fall back to `'info'`; `'warn'` is normalized to `'warning'`.
- Empty (`''`) or `undef` text is ignored, preventing blank entries during conditional checks.
- `has_error()` only checks `type eq 'error'`; `warning`, `info`, and `success` keep it `0`.

### API Reference

```perl
# Adding messages (chainable; empty/undef text is ignored)
$ctx->msg->error( 'Out of stock', field => 'qty', code => 'OUT_OF_STOCK' );
$ctx->msg->warn( 'Price saved as 0', field => 'price' );
$ctx->msg->info('Draft saved');
$ctx->msg->success('Product updated');
$ctx->msg->add( type => 'warning', text => 'Check tax rate', field => 'vat' );

# Checking & reading
if ( $ctx->msg->has_error ) {
    my $errors = $ctx->msg->errors;             # arrayref of error hashrefs
    my $txt    = $ctx->msg->text('error');      # joined string (default sep: ' ')
    my $lines  = $ctx->msg->text( 'error', "\n" );
}

my $all      = $ctx->msg->all;                  # all entries in order
my $warnings = $ctx->msg->all('warning');       # 'warn' alias also accepted
my $qty_msgs = $ctx->msg->for_field('qty');     # entries matching field => 'qty'

# Clearing
$ctx->msg->clear('error');                      # remove only errors
$ctx->msg->clear();                             # remove all (alias: reset())
```

### Model → Controller → Channel Flow

A `Message` error is **not** a Perl `die` exception. Models that push an error via `$ctx->msg->error(...)` must also explicitly return `0` or `undef` so callers running multiple model calls in one action know which step failed.

```perl
# Inside a Model (channel-agnostic: knows nothing about HTML/JSON)
sub reserve_stock {
    my ( $self, $id, $qty ) = @_;
    my $ctx = $self->{ctx};
    if ( $qty <= 0 ) {
        $ctx->msg->error( 'Quantity must be positive', field => 'qty', code => 'INVALID_QTY' );
        return 0;
    }
    $ctx->msg->success('Stock reserved');
    return 1;
}

# Inside a Controller (same buffer, rendered per role)
my $ok = $Stock->reserve_stock( $id, $qty );
if ( !$ok ) {
    # API role -> JSON 422, Site/Admin -> HTML error or form re-render
    $web->error( $ctx->msg->text('error'), status => 422 );
}
# On success:
$out .= $gui->alert_message();   # reads $ctx->msg automatically when no text is passed
```

### Integration with Core Components
- **`$web->error($message, %opts)`** (`Misk::Web`): Records into `$ctx->msg` on form re-render, avoids duplicating text already in `$ctx->msg->text('error')`, and renders Admin HTML (log + `Call:` + `Back!`), Site HTML, or JSON (`$web->api->json_error` via `$ctx->util->json`).
- **`$ctx->auth->permission($min_level, [$role])`** (`Misk::Auth`): Records `code => 'FORBIDDEN'` in `$ctx->msg` and calls `$ctx->web->error(..., status => 403)` (or `$ctx->run->error(...)` in CLI).
- **`$gui->alert_message([$text], [\%opts])`** (`Misk::Web::GUI`): When `$text` is omitted, reads `$ctx->msg` automatically (`danger` if `has_error`, `success` otherwise).
- **`$gui->print_say(@strings)`** (`Misk::Web::GUI`): Renders plain multi-line bot/maintenance progress text through the `gui/print_say` template without polluting `$ctx->msg` or adding a copy button (which belongs to `copy_pre`).
- **`$run->is_error()` & `$run->debug()`** (`Misk::Core::Runtime`): Read `$ctx->{msg}` directly (in CLI mode, `debug()` emits raw text without HTML escaping and guards `$web`).

---

## 3. `Misk::Core::Log` (`$ctx->log` / `$msk->log`)

Provides both **durable daily log files** and a **request-scoped in-memory buffer**. Lines are appended using locked `Misk::Util::Storage::append_line` so concurrent CGI requests or PSGI workers never interleave partial lines.

### Choosing Between the Three Write Methods

1. **Level shortcuts (`error`, `warn`, `info`, `debug`):**
   Forward to `log_write()` with fixed domain and type values:
   - `error($msg)` → `log_write('error', 'ERROR', $msg)` (`error_YYYY-MM-DD.log`)
   - `warn($msg)` → `log_write('error', 'WARN', $msg)` (`error_YYYY-MM-DD.log`)
   - `info($msg)` → `log_write('info', 'INFO', $msg)` (`info_YYYY-MM-DD.log`)
   - `debug($msg)` → `log_write('debug', 'DEBUG', $msg)` (`debug_YYYY-MM-DD.log`)
2. **`log_write($domain, $type, $message [, $user_id, $sess_id, $ctx])`:**
   Preferred method for application and security events. Automatically resolves missing metadata from `$ctx`:
   - **`user_id`:** `admin_<user>`, then `member_<uid>`, falling back to `user_system`.
   - **`sess_id`:** Active role session ID from `$ctx->{"${role}_session"}{id}`.
   - **`pid_id`:** Request trace ID (`$ctx->pid_id`, defaulting to `NOPID`).
   - **`ip_addr`:** `$ctx->http->remote_addr` (defaulting to `127.0.0.1` in CLI/non-HTTP contexts).
   - Custom domains (e.g. `invalid`, `payment`, `auth`) write to their own daily file (`invalid_YYYY-MM-DD.log`).
3. **Low-level `write($domain, $type, $message, $user_id, $sess_id, $pid_id, $ip_addr)`:**
   Used when passing all metadata explicitly or running outside a `$ctx` context.

### API Reference

```perl
# Level shortcuts
$ctx->log->error('Payment gateway timeout');
$ctx->log->warn('Deprecated route accessed');
$ctx->log->info('Daemon started');
$ctx->log->debug('Payload snapshot');

# Structured domain/type entries
$ctx->log->log_write( 'invalid', 'FORM', "Bad input ($call)" );
$ctx->log->log_write( 'invalid', 'AUTH', "Failed login: user=$user" );

# In-memory buffer inspection & reset (current request/process only)
my $all  = $ctx->log->messages();
my $errs = $ctx->log->messages( 'error', 'ERROR' );
my $last = $ctx->log->last_message();
$ctx->log->clear();            # or single domain: clear('error')
```

### File Format & Single-Line Rule
Entries are written to `<log_dir>/<domain>_YYYY-MM-DD.log` as tab-delimited single lines. `write()` collapses internal newlines and repeated whitespace into single spaces so log files remain line-safe and easy to scan with `grep`:

```text
TME:2026-12-20T01:20:00	PID:A1B2C3	TYP:FORM	USR:admin_alice	IP:127.0.0.1	SESS:20261220...	MSG:Invalid input
```

`messages()` and `last_message()` read only the in-memory `$self->{messages}` buffer, never the disk. Use them for in-request checks and tests; read the daily log files for historical queries.

---

## 4. PSGI Lifecycle & Common Pitfalls

### Why `reset_request()` Clears Both Buffers
Under classic CGI, each request runs in its own process and memory vanishes automatically. Under persistent PSGI workers, the same `$ctx` / `$log` / `$msg` objects are reused across requests. Without clearing:
- User A's `"Password updated"` or `"Account locked"` notice can leak into User B's page.
- `$log->{messages}` grows unboundedly across requests.

`Misk::Apps::reset_request()` and PSGI `dispatch()` reuse therefore clear both:

```perl
$ctx->{msg}->clear() if $ctx->{msg} && eval { $ctx->{msg}->can('clear') };
$ctx->{log}->clear() if $ctx->{log} && eval { $ctx->{log}->can('clear') };
```

### Things to Avoid
- **Never log passwords, tokens, API secrets, or card data:** `log_write()` writes plain text to disk.
- **Always return early after `$ctx->msg->error(...)`:** Do not rely on callers inspecting the buffer without a falsy return value (`return 0;` / `undef`).
- **Don't mark non-fatal notices as `error`:** Use `warn()` or `info()` so `$ctx->msg->has_error` remains meaningful.
- **Don't confuse `$ctx->log->error(...)` with `$ctx->msg->error(...)`:** The former persists technical records on disk; the latter queues user-facing feedback for the current request.

---

## 5. Migration Summary (from Legacy State)

- `$ctx->{error}->{message}` and `$ctx->error(...)` have been removed from `Misk::Apps`. Use `$ctx->msg->error(...)` / `warn(...)` / `info(...)` / `success(...)` / `has_error` / `text(...)`.
- Unused `$self->{error}->{dbase}` has been removed from `Misk::Core::Runtime::debug()`, and dead `$ctx->{error}->{member}` reads have been removed from `eticaretim` controllers.
- Legacy `user_permission` → `$ctx->auth->permission($level, $role)`.
- Legacy `del_confirm` → `$web->confirm(@extra_param)`.
- Legacy `site_error` / `admin_error` / `form_error` → `$web->error($message, %opts)` (thin compatibility wrappers remain in `Misk::Apps::Site` and `Misk::Apps::Admin`).
