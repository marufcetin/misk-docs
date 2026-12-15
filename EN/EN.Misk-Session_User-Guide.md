# Misk::Session User Guide

**Related Module:** `Misk::Session` (`lib/Misk/Session.pm`)  
**Access:** `$ctx->sess` or `$ctx->web->session` (session data: `$ctx->{session}` / `$ctx->{"${role}_session"}`)  
**See Also:** [Core Guide](EN.Misk-Core_User-Guide.md) | [Apps Guide](EN.Misk-Apps_User-Guide.md) | [Web Guide](EN.Misk-Web_User-Guide.md)  
**Version:** `4.2.0`

---

## 1. Overview

`Misk::Session` provides centralized user/client session and security management for Web (`site`, `admin`, `api`, `test`) and CLI (`cli`) applications.

Key responsibilities:
* **Session management:** Opens and manages role-based sessions for visitors, members, administrators, and API clients.
* **CSRF protection:** Protects forms and state-changing `POST` requests against forged requests.
* **Rate limiting:** Throttles excessive or automated traffic by route group and client class.
* **Bot detection and IP banning:** Distinguishes search engines, scrapers, and malicious IPs; temporarily bans abusive IPs and logs them for analysis.
* **Login lock:** Limits consecutive failed attempts on Admin and API logins.
* **State locking:** Prevents two users or processes from editing the same record simultaneously.

---

## 2. Basic Usage

* **Session Storage and Lifecycle:** Session data, active IP bans (`<ip>.ban`), and `min_interval` violation counters (`<ip>.incorr`) are stored in the RAM-disk-backed `AmberDB` (`use_simple => 1, use_ramdisk => 3, no_backup => 1`) directory `$sess_dir` (`.amberdb/session/`); persistent ban analysis logs (`banned_YYYY-MM-DD.ban`) are stored under `log_dir`.
* **PSGI Worker Reset (`$sess->reset()`):** In persistent PSGI workers, at the end of each request `_bot`, `_bot_risk`, `_bot_tier`, `_client_ip`, `session`, and `lock` caches are cleared, `sess_db->close_all()` is called, and `$ctx->{session}` / `$ctx->{lock}` are reset.

```perl
my $sess = $ctx->sess;

# Load or create session for the role
$sess->load_session('site');

# Access session data
my $sid   = $ctx->{session}->{id};
my $token = $sess->csrf_token();
my $class = $sess->client_class();   # api | auth | session | anon
```

> **Note:** In persistent PSGI workers, `$sess->reset()` is called at the end of the request to clear per-request session state.

---

## 3. Session, Client Class, and CSRF Protection Methods

| Method | Purpose | Example Usage |
|---|---|---|
| `load_session($role, [%opts])` | Loads an existing session or opens a new one for the role (`skip_csrf => 1` skips CSRF) | `$sess->load_session('site')` |
| `session_id([$role])` | Generates a new session ID | `my $id = $sess->session_id('site')` |
| `client_class()` | Classifies the client: `api`, `auth`, `session`, or `anon` | `my $cc = $sess->client_class()` |
| `csrf_token()` | Returns the active session's CSRF token (also populated in templates as `$tpl->{view}->{csrf_token}`) | `my $tok = $sess->csrf_token()` |
| `is_csrf_exempt()` | Returns `1` if the request is exempt from CSRF checks, `0` otherwise (`csrf_exempt_ops`, `csrf_exempt_groups`, `api`) | `return if $sess->is_csrf_exempt()` |
| `validate_csrf()` | Validates the form/header CSRF token on `POST`/mutating requests; returns `403` if invalid | `$sess->validate_csrf()` |
| `sweep([$max_age])` | Cleans up session files older than the specified duration (default `86400s`) | `$sess->sweep(86400)` |

---

## 4. Rate Limiting, Bot Management, and Persistent IP Banning

### 4.1 Rate Limiting (`check_rate_limit`)

The Router classifies incoming visitors according to the request they make. This is called a route group.

The `check_rate_limit` method enforces request limits by route group (`scan`, `auth`, `heavy`, `write`, `api`, `admin`, `public`) and client class, returning `429 Too Many Requests` (with `Retry-After`) when exceeded.

**Purpose and Technical Mechanics:**
* **Two-Phase Quota:** `pre_session` cuts off floods early by IP + `route_group` before touching the session file; `post_session` applies separate quotas to `api`, `auth`, and `session` classes using their own identity keys after the session is loaded.
* **Bounded Memory Store (`%RATE_STORE`):** Counters are swept using `expires_at` regardless of window size; if the store size exceeds `$MAX_STORE_KEYS` (`4096`), expired or oldest entries are evicted down to `75%`.
* **Non-blocking `min_interval` (`1s`):** For external `gray` bots and `scan` (`404`) traffic, intervals are measured with `Time::HiRes::time()` precision; instead of blocking the worker with `sleep`, it immediately returns `429 Too Many Requests` (`-Retry-After`). Normal users' parallel page/XHR requests are not interrupted.

```perl
# Manual check or threshold testing (dry_run => 1 returns result without blocking)
my $res = $sess->check_rate_limit(
    route_group => 'auth',
    limit       => 30,
    window      => 60,
    dry_run     => 1,
);
```

| Method | Purpose |
|---|---|
| `check_rate_limit(%opts)` | Checks request rate limit (`phase => 'pre_session' \| 'post_session'`, `limit`, `window`, `dry_run`) |
| `limit_byip(%opts)` | Applies IP-based rate limiting via `check_rate_limit` for legacy callers |
| `reset_rate_store()` | Resets in-memory rate-limit counters |

### 4.2 Bot Classification and IP Banning (`.amberdb/session/` & `logs/`)

Requests are evaluated at 4 levels based on behavior and `User-Agent`:
* **`human`:** Normal browser users.
* **`clean`:** Search engines and live AI search bots (`Googlebot`, `Bingbot`, `ChatGPT-User`, `OAI-SearchBot`, `Claude-User`, `Perplexity-User`, `GrokBot`, `Qwen`, etc.).
* **`gray`:** Automation tools, scrapers, and bulk training crawlers (`curl`, `wget`, `GPTBot`, `ClaudeBot`, etc.) — subject to lower quotas and a short minimum request interval.
* **`black`:** Banned IPs that hit trap paths (`/usage`, `/all-maps`, `/stars`), exceed the login lock, or repeatedly violate limits — blocked directly with `403 Forbidden`.

Banned IPs are stored in RAM-disk-backed `.amberdb/session/<ip>.ban` files, and consecutive `min_interval` violations in `.amberdb/session/<ip>.incorr` files, so CGI processes and all PSGI workers share the same counters and bans. IPv4 and IPv6 addresses are canonicalized (`:` is replaced with `_` in IPv6 filenames). Once expired, `<ip>.ban` is deleted and access is restored; daily `.amberdb/logs/banned_YYYY-MM-DD.ban` logs (`ip \t epoch \t reason`) are kept under `log_dir` for persistent analysis.

> **Performance Protection:** `is_black_bot()` is strictly read-only (does not write to disk during `bot_tier`, `bot_risk`, `is_bot`, or `login_lock_check` calls). Cooldown renewal and TTL escalation are performed only at block time via `touch_black_bot()` and are throttled to at most once every 5 seconds under flood conditions.

| Method | Purpose | Example Usage |
|---|---|---|
| `bot_tier()` | Returns the client tier: `human`, `clean`, `gray`, `black` | `my $tier = $sess->bot_tier()` |
| `bot_risk()` | Returns numeric risk score (`0`..`3`) | `my $risk = $sess->bot_risk()` |
| `is_bot()` | Returns `1` if bot or banned client, `0` otherwise | `if ($sess->is_bot) { ... }` |
| `mark_black_bot($ip, $ttl, $reason)` | Bans the IP for the given duration and logs it to the daily ban file | `$sess->mark_black_bot($ip, 1800, 'spam')` |
| `is_black_bot([$ip])` | Returns `1` if the IP is currently banned, `0` otherwise | `if ($sess->is_black_bot($ip)) { ... }` |
| `clear_black_bot([$ip])` | Removes the active ban for the IP | `$sess->clear_black_bot($ip)` |

---

## 5. Login Lock

Failed attempts on Admin and API logins are managed through `$ctx->sess`; if the threshold is exceeded, the IP is also added to the persistent ban list.

| Method | Purpose | Example Usage |
|---|---|---|
| `login_lock_check($ip, [%opts])` | Returns `1` if the IP is locked or banned, `0` otherwise | `if ($sess->login_lock_check($ip)) { ... }` |
| `login_lock_fail($ip, [%opts])` | Increments the failed login counter; locks/bans when threshold is exceeded | `$sess->login_lock_fail($ip)` |
| `login_lock_clear($ip, [%opts])` | Clears the IP lock after a successful login | `$sess->login_lock_clear($ip)` |
| `login_lock_reset_all()` | Resets all IP login locks | `$sess->login_lock_reset_all()` |

---

## 6. State Locking and Timers

Used to prevent concurrent editing conflicts on the same record; temporary locks are automatically cleaned up at the end of the request.

| Method | Purpose | Example Usage |
|---|---|---|
| `lock_start(@keys, [ttl => 600])` | Starts a lock for a resource | `$sess->lock_start('invoice', $id, ttl => 600)` |
| `lock_touch(@keys)` | Renews the TTL of an active lock | `$sess->lock_touch('invoice', $id)` |
| `lock_exists(@keys)` | Returns `1` if the lock is active, `0` otherwise | `if ($sess->lock_exists('invoice', $id)) { ... }` |
| `lock_time(@keys)` | Returns how many seconds the lock has been open | `my $sec = $sess->lock_time('invoice', $id)` |
| `lock_info(@keys)` | Returns lock details (`user`, `elapsed`, `remaining`, `ttl`) | `my $info = $sess->lock_info('invoice', $id)` |
| `lock_end(@keys)` | Releases the lock | `$sess->lock_end('invoice', $id)` |
| `scoped_name(@keys)` | Generates a lock name prefixed with active `section`/`year` | `$sess->scoped_name('invoice', $id)` |
| `set_alarm($timeout, [$add])` | Sets an execution timeout in the `site` role | `$sess->set_alarm(15)` |
| `set_proctime($name, [$start])` | Records step execution time into the session | `$sess->set_proctime('db_query')` |

---

## 7. Request Lifecycle and Configuration Options

### 7.1 End-to-End Request Flow

A web request passes through the `Misk::Session` layer in the following order:

```text
Misk::HTTP (raw request + IP normalization)
  -> Misk::Core::Router (route_group classification: auth, heavy, write, api, admin, public, scan)
  -> check_rate_limit(phase => 'pre_session')
       1. Persistent IP ban (is_black_bot) -> 403 if banned
       2. Trap path check (trap_paths)     -> ban + 403 if matched
       3. min_interval (gray bot / scan)   -> 429 if throttled
       4. IP + route_group window quota    -> 429 if exceeded
  -> load_session($role)
       1. Load or create session, determine client_class (api | auth | session | anon)
       2. validate_csrf() on mutating requests with an existing session (unless exempt)
       3. _post_session_rate_check() (identity-based quota for api / auth / session)
  -> Controller (business logic & AmberDB)
  -> reset() (PSGI end-of-request memory cleanup)
```

### 7.2 Configuration Schema (`$cfg`)

All rate limit, bot, ban, and CSRF exemption settings can be customized via `$cfg` (module defaults apply for omitted fields):

```perl
$cfg->{timeout}         = 600;   # site role set_alarm default (sec)
$cfg->{lock_ttl}        = 600;   # State lock default duration (sec)
$cfg->{cookie_samesite} = 'Lax'; # Session cookie SameSite policy

# CSRF exemptions (webhooks / payment callbacks, etc.)
$cfg->{csrf_exempt}        = 0;
$cfg->{csrf_exempt_ops}    = [ 'site:payment:callback', 'webhook' ]; # "role:mod:op", "mod:op", or "op"
$cfg->{csrf_exempt_groups} = { api => 1 };

# Rate limit, bot, and persistent ban settings
$cfg->{rate_limit} = {
    enabled                   => 1,
    window                    => 60,     # Window duration (sec)
    exempt_ips                => [ '127.0.0.1', '::1' ],
    traps_enabled             => 1,
    trap_paths                => [ '/usage', '/all-maps', '/stars' ], # Add as Disallow in robots.txt to catch bots ignoring robots.txt.
    bot_min_interval          => 1,      # Minimum request interval for gray/scan (sec)
    black_violation_threshold => 5,      # Ban threshold on consecutive min_interval violations
    login_black_threshold     => 5,      # Ban threshold on consecutive failed logins
    black_ttl                 => 1800,   # Initial ban duration: 30 min
    max_ban_ttl               => 86400,  # Escalation cap: 24 hours
    bot_multiplier            => 0.5,    # Quota multiplier for risk >= 2
    soft_bot_multiplier       => 0.75,   # Quota multiplier for risk == 1

    pre_limits => {
        scan    => 20,
        bot     => 30,
        auth    => 30,
        heavy   => 40,
        crawler => 60,
        write   => 60,
        api     => 120,
        admin   => 120,
        public  => 180,
    },
    post_limits => {
        api     => 240,
        auth    => 180,
        session => 120,
        anon    => 60,
    },
};
```

### 7.3 `check_rate_limit` Return Values (`dry_run => 1` or Allowed Request)

`check_rate_limit()` always returns a hash reference:

| Field | Description |
|---|---|
| `allowed` | `1` if the request can proceed, `0` if limit exceeded or banned |
| `limit` | Computed window limit (with bot multiplier applied) |
| `count` | Current request count in the active window |
| `remaining` | Remaining request allowance (`0` or positive) |
| `reset_in` | Seconds remaining until the window resets |
| `key` | Counter key used (`pre:...`, `post:...`, `int:...`, `black:...`) |
| `reason` | Rejection reason (`min_interval`, `trap:/usage`, `login_abuse`, `blacklisted`) |
| `tier` | Client bot tier (`human`, `clean`, `gray`, `black`) |
| `skipped` / `exempt` | `1` if check was skipped (`cli`/`static`/`enabled => 0`) or IP is exempt |

---

## 8. Practical Scenarios (Recipes)

### 8.1 CSRF Usage in HTML Forms and AJAX/HTMX Requests

When `load_session()` is called, `$tpl->{view}->{csrf_token}` is populated automatically.

**HTML Form:**

```html
<form method="post" action="/sales/order">
    <input type="hidden" name="csrf_token" value="$view->{csrf_token}">
    <!-- other fields -->
    <button type="submit">Save</button>
</form>
```

**Fetch / HTMX (via Header):**

```html
<button hx-post="/basket/add"
        hx-headers='{"X-CSRF-Token": "$view->{csrf_token}"}'>
    Add to Cart
</button>
```

### 8.2 Exempting Webhooks and External POST Endpoints from CSRF

Because payment provider callbacks or external service webhooks do not carry a browser session, exempt them in one of two ways:

```perl
# Method 1 (Recommended): Route-based exemption via configuration
# -> role:mod:op
$cfg->{csrf_exempt_ops} = [ 'site:payment:callback' ];

# Method 2: Load session without CSRF validation at that entrypoint
$ctx->sess->load_session( 'site', skip_csrf => 1 );
```

### 8.3 Lock and Auto-Ban in Login Flows

```perl
my $sess = $ctx->sess;
my $http = $ctx->http;
my $ip   = $http->remote_addr;

if ( $sess->login_lock_check($ip) ) {
    die "429 Too Many Requests: Too many failed attempts\n";
}

if ( $auth_ok ) {
    $sess->login_lock_clear($ip);
}
else {
    # If threshold (login_black_threshold) is exceeded, IP is automatically recorded under .amberdb/session/<ip>.ban (and logs/banned_*.ban)
    $sess->login_lock_fail($ip);
}
```

### 8.4 Concurrent Record Editing Lock (State Lock)

To prevent two administrators from overwriting the same invoice or content simultaneously:

```perl
my $sess = $ctx->sess;

# 1. Check when opening the edit screen
if ( $sess->lock_exists( 'invoice', $id ) ) {
    my $info = $sess->lock_info( 'invoice', $id );
    if ( $info->{session_id} ne ( $ctx->{session}->{id} // '' ) ) {
        return "This record is currently being edited by $info->{user} (remaining: $info->{remaining} sec).";
    }
    $sess->lock_touch( 'invoice', $id ); # Renew own lock duration
}
else {
    $sess->lock_start( 'invoice', $id, ttl => 600 );
}

# 2. Release lock when saved or cancelled
$sess->lock_end( 'invoice', $id );
```

### 8.5 Threshold Calibration with Shadow Mode (`dry_run => 1`)

To observe the real load of a specific route group without interrupting production traffic:

```perl
my $res = $ctx->sess->check_rate_limit(
    route_group => 'heavy',
    limit       => 25,
    window      => 60,
    dry_run     => 1,
);

if ( !$res->{allowed} ) {
    $ctx->{log}->warn(
        "SHADOW RATE LIMIT: key=$res->{key} count=$res->{count}/$res->{limit} reset=$res->{reset_in}s"
    );
}
```
