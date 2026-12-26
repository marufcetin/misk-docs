# Misk Framework - Security Architecture Guide

**Purpose:** Explain the low-dependency **defense in depth** security architecture of the Misk Framework-walking through every layer an HTTP request passes from initial arrival to final response, along with design decisions, practical code examples, and a production hardening checklist.  
**Related Modules:** `Misk::HTTP::PSGI::Static`, `Misk::Session`, `Misk::HTTP::Env`, `Misk::Server::Util::Proxy`, `Misk::Util::Random`, `Misk::Service::Crypt`, `Misk::Auth`, `Misk::DB::AmberDB::Auth`, `Misk::Service::Token`, `Misk::Util::Validator`, `Misk::Util::HTML`, `Misk::Service::Captcha`  
**See Also:** [Architecture Map](EN.Misk-Framework_Architecture-and-Usage-Map.md) | [Authentication (`Misk::Auth`)](EN.Misk-Auth_User-Guide.md) | [Session (`Misk::Session`)](EN.Misk-Session_User-Guide.md) | [Services (`Misk::Service`)](EN.Misk-Service_User-Guide.md) | [Input Validator (`Misk::Util::Validator`)](EN.Misk-Util-Validator_User-Guide.md) | [Static Assets (`Static`)](EN.Misk-Apps-Static_User-Guide.md) | [Application Server (`Misk::Server`)](EN.Misk-Server_User-Guide.md)  
**Version:** `4.2.2`

---

## 1. Overview and Core Principles

> **Being a lightweight framework does not mean having a lightweight security architecture.**

In Misk, security is not bolted on as an optional middleware or a third-party package bundle-it is a **native part of the core design**. Without heavy dependency chains, it operates consistently across both classic **CGI** and persistent **PSGI** (Persistent Worker) runtimes.

Misk's security model follows **defense in depth**. Bypassing a single mechanism does not compromise the system; each layer is responsible for its own boundary:

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B["1. Static Layer (Misk::HTTP::PSGI::Static)"]
    B -->|"Banned IP"| X1["403 Forbidden (Zero-Core Boot)"]
    B -->|"Dynamic / Safe File"| C["2. Pre-Request Bot & Rate Limit (Misk::Session)"]
    C -->|"Honeypot Trap Path"| X2["403 Forbidden + Persistent Ban"]
    C -->|"min_interval / Pre-Limit Exceeded"| X3["429 Too Many Requests"]
    C --> D["3. Route & Session (load_session)"]
    D -->|"Missing/Invalid CSRF Token"| X4["403 Forbidden"]
    D -->|"Post-Session Limit Exceeded"| X6["429 Too Many Requests"]
    D --> E["4. Identity & Authority (Misk::Auth)"]
    E -->|"Brute-Force Lock / Bad Password / JWT"| X5["401 / 403 / 429"]
    E --> F["5. Input Validation & Application Security"]
    F --> G["Validator (text/safe/reject/file) • Captcha (svg/math/honeypot) • HTML Escape/Sanitize • Argon2id & AES-256-GCM"]
```

Three core principles anchor this architecture:

1. **Fail-Closed:** If a cryptographically secure random source (CSPRNG) is unavailable, a key is invalid, or ciphertext has been tampered with, the framework never silently degrades to an insecure fallback-it rejects the operation or throws an exception.
2. **Non-Short-Circuit Comparison (`Misk::Auth::ct_eq`):** Token, CSRF, signature, and CAPTCHA comparisons use `Misk::Auth::ct_eq` instead of standard `eq`, avoiding character-by-character early exit. *(Note: It returns early when lengths differ, which is rarely an issue for fixed-length hex/HMAC outputs. At the Perl interpreter level, a `substr` loop cannot guarantee strict hardware constant-time execution, so this layer should be viewed as non-short-circuit comparison.)*
3. **Cross-Request Security Isolation (PSGI Isolation):** In persistent PSGI workers, `Misk::Auth::reset()` and `Misk::Session::reset()` run at the end of every request to clear cached database adapters, session state, bot classification, and lock states. A request's security context (e.g., an authenticated member or admin handle) never leaks into the next request.

---

## 2. Perimeter Defense: Zero-Core Boot and the Static File Layer

The most effective way to prevent attackers and aggressive crawlers from tying up the application core, session engine, and database is to stop them **before the application even loads**.

Under Misk's **`zero-core boot`** approach, `Misk::HTTP::PSGI::Static` runs without initializing Core, AmberDB, or Template layers. Even so, it checks the shared persistent ban records (written by `Misk::Session`) in read-only mode. Any IP banned on the dynamic side is immediately rejected on static asset requests (`/assets/...`, `/images/...`) at minimal CPU/RAM cost.

The same layer also generates a dynamic `/robots.txt` from `config/static.conf` to advertise **honeypot trap paths** for abusive crawlers. See the [Static Assets (`Static`) Guide](EN.Misk-Apps-Static_User-Guide.md) for configuration details.

---

## 3. Smart Bot Classification, Trap Paths, and Two-Phase Rate Limiting

Not every bot is malicious. Search engines and live AI search assistants acting on behalf of users should crawl cleanly, while aggressive scrapers and vulnerability scanners must be throttled.

`Misk::Session` assigns every client to one of four tiers (`bot_tier()`):

| Tier (`tier`) | Risk (`bot_risk`) | Scope | Applied Policy |
| :--- | :---: | :--- | :--- |
| `human` | `0` | Normal browsers | Standard rate limits |
| `clean` | `0` | Search engines (`googlebot`, `bingbot`, `yandex`, etc.) and live AI search bots (`chatgpt-user`, `claude-user`, `perplexity-user`, etc.) | `crawler` limit applied (default 60/min) |
| `gray` | `1`–`2` | HTTP clients (`curl`, `python-requests`, `headlesschrome`), bulk SEO/AI crawlers, very short/empty User-Agent | Reduced limit (`0.5x`–`0.75x`) and non-blocking `min_interval` |
| `black` | `3` | IPs hitting a trap path or repeating `min_interval` violations | Immediate `403 Forbidden` via persistent ban record |

> [!NOTE]
> **User-Agent Is Not Authentication:** The `clean` tier relies on User-Agent matching and is designed as a **traffic policy**. Any attacker can send `User-Agent: Googlebot` to enter this tier; high-security deployments requiring verified bot identity should also validate against published provider IP ranges or reverse DNS (rDNS).

### 3.1 Honeypot Trap Paths and Exponential Backoff

Default trap paths can be customized with `robots_trap`. An IP requesting any of these paths is immediately flagged as a `black` bot:

- A persistent ban record is stored on disk with IPv4 and IPv6 support.
- The event is written to the date-stamped audit log.
- Repeated violations trigger **exponential backoff** on ban duration (starting from a default 30 minutes up to 24 hours).
- To avoid disk I/O bottlenecks under flood traffic, `touch_black_bot()` updates are throttled to at most once every 5 seconds.

### 3.2 Non-Blocking `min_interval` and Two-Phase Rate Limiting

Instead of calling `sleep()`-which ties up worker processes and actually helps attackers-Misk compares sub-second timestamps via `Time::HiRes::time()`. Requests arriving too early are immediately rejected with `429 Too Many Requests` and a `Retry-After` header. Once violations exceed `black_violation_threshold` (default `5`), the IP is automatically promoted to the `black` list.

Rate limiting runs in two phases:

- **`pre_session`**: Keyed by IP + `route_group` (`scan`, `bot`, `auth`, `heavy`, `crawler`, `write`, `api`, `admin`, `public`).
- **`post_session`**: Keyed by client class (`api`, `auth`, `session`, `anon`) and actual identity (API key, username, or session ID) + `route_group`.

To prevent memory bloat (memory DoS) in long-lived PSGI workers, in-memory stores are capped (default `4,096` entries); when the cap is reached, expired entries-and oldest entries if needed-are evicted automatically.

> [!WARNING]
> **CGI vs. Multi-Worker PSGI Trade-Off:** Because `%RATE_STORE` lives in per-process memory:
> - In **multi-worker PSGI** mode (e.g., 4 workers), a client can theoretically send up to **roughly N×** the configured limit.
> - In **CGI mode**, every request spawns a fresh Perl process, so `%RATE_STORE` does not carry counters across requests; in-memory `pre_session` and `post_session` bucket limits do not provide persistent counting there.
> - By contrast, **persistent bans, violation counters, login locks, and Argon2 concurrency locks** are stored on disk and **shared across all CGI and PSGI workers**. (A shared file/AmberDB-backed rate-limit store can close this gap in the future.)

### 3.3 IP Trust: `remote_addr` and `X-Forwarded-For`

Every ban, rate limit, and brute-force lock depends on the client IP, making safe IP resolution critical:

- **`Misk::HTTP::Env::remote_addr()`** reads `$env->{REMOTE_ADDR}` directly and **never blindly trusts** `X-Forwarded-For`.
- Behind a reverse proxy (Nginx/Caddy/HAProxy, etc.), **`Misk::Server::Util::Proxy::sanitize_and_resolve()`** parses `X-Forwarded-For` **right-to-left** only when the physical `peer_ip` belongs to the CIDR-validated **`trusted_proxies`** list, stopping at the first untrusted hop.
- `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Port`, and `X-Forwarded-Host` headers from untrusted peers are **ignored**; `allowed_hosts` mitigates Host Header Poisoning.
- Leaving `trusted_proxies` empty makes every proxied user share the proxy's IP; making it overly broad (such as `0.0.0.0/0`) exposes the app to IP spoofing.

```perl
# Manual check or dry_run example
my $res = $ctx->sess->check_rate_limit(
    route_group => 'auth',
    phase       => 'pre_session',
    limit       => 10,
    window      => 60,
    dry_run     => 1,    # Does not abort the response; returns result only
);

if (!$res->{allowed}) {
    # $res->{remaining}, $res->{reset_in}, $res->{reason}
    $ctx->log->warn("Rate limit exceeded: $res->{key}");
}
```

---

## 4. Cryptography and Secure Randomness (`Misk::Service::Crypt` & `Misk::Util::Random`)

A security architecture is only as strong as its cryptographic primitives.

### 4.1 Cross-Platform CSPRNG (`Misk::Util::Random`)

Everywhere randomness matters-from password salts to session and CSRF tokens-Misk uses a cryptographically secure random number generator (CSPRNG) in the following priority order:

1. `Crypt::PRNG` (XS-accelerated when installed),
2. `advapi32` / `RtlGenRandom` (`SystemFunction036`) on native Windows (`MSWin32`),
3. `/dev/urandom` (or `/dev/arandom`) on Linux, macOS, BSD, and MSYS2.

> [!IMPORTANT]
> If none of these sources work, `Misk::Util::Random` **never** falls back to insecure `rand()`; it immediately calls `croak`. Additionally, `random_int($max)` uses **rejection sampling** to eliminate modulo bias.

### 4.2 Argon2id Password Hashing and DoS Protection

`Misk::Service::Crypt` hashes passwords using **Argon2id** (`CryptX >= 0.088`) in the standard **RFC 9106 / PHC** format:

- **Memory (`m`):** `65_536` KiB (64 MiB)
- **Time/Iterations (`t`):** `3`
- **Parallelism (`p`):** `1`
- **Salt:** 16 bytes CSPRNG
- **Output:** 32 bytes (`$argon2id$v=19$...` PHC string)

Legacy PBKDF2-HMAC-SHA256 hashes remain verifiable via `verify_password()`. Using `needs_rehash($hash)`, older algorithms or lower-cost parameters can be transparently upgraded to Argon2id on successful login.

To prevent memory/CPU DoS via crafted or foreign hashes, verification enforces upper bounds on memory, iteration, and parallelism parameters (e.g., max 256 MiB for Argon2).

> [!NOTE]
> **Performance, Memory Trade-Off, and Concurrency Cap:** The `64 MiB / t=3 / p=1` profile exceeds OWASP's 19 MiB / t=2 recommendation while differing from RFC 9106's `64 MiB / t=3` profile only by being single-threaded (`p=1` vs. `p=4`), which reduces CPU contention on multi-user web servers. For single-IP attacks, `login_lock_check($ip)` runs **before** password verification so locked IPs never trigger Argon2. Against distributed (multi-IP) bursts, `Misk::Auth::authenticate_user()` uses a cross-process (shared across CGI and PSGI) non-blocking slot semaphore (`argon2_max_concurrent`, default `8` slots ≈ `512 MiB` ceiling; disable with `0`): normal staggered logins pass freely, while excess concurrent requests fail fast with `last_error eq 'busy'` without running Argon2, and `Admin`/`API` do not count that as a failed login attempt.

### 4.3 AES-256-GCM and HMAC-SHA256

For symmetric encryption (such as CAPTCHA payloads or sensitive token data), Misk uses **AES-256-GCM** with **HKDF-SHA256** key derivation. Output is URL-safe Base64 encoding `nonce[12] + tag[16] + ciphertext`. Flipping even a single bit causes `decrypt()` to fail authentication tag verification and return `undef`.

```perl
my $crypt = $ctx->service->crypt;

# Password hashing and verification
my $hash = $crypt->hash_password($plain_password);
if ($crypt->verify_password($plain_password, $hash)) {
    if ($crypt->needs_rehash($hash)) {
        # Re-hash with current Argon2id parameters
        my $new_hash = $crypt->hash_password($plain_password);
    }
}

# Authenticated symmetric encryption (AES-256-GCM)
my $cipher = $crypt->encrypt('secret-data', $secret_key);
my $plain  = $crypt->decrypt($cipher, $secret_key);    # undef if tampered

# HMAC-SHA256 signing and constant-time verification
my $sig = $crypt->sign($payload, $hmac_key);
my $ok  = $crypt->verify($payload, $hmac_key, $sig);
```

---

## 5. Unified Authentication, JWT, Tokens, and Brute-Force Protection

Authentication in Misk is split cleanly across three modules:

- **`Misk::Auth`**: Cross-role coordinator, HS256 JWT issuance/verification, brute-force locks, `permission()` checks, and `ct_eq()`.
- **`Misk::DB::AmberDB::Auth`**: Read-only authentication adapter. Leaves user CRUD business logic in the application layer and handles verification only.
- **`Misk::Service::Token`**: File-based, prefix-tagged token/ticket manager.

### 5.1 Role-Based Table Isolation and Account Checks

`Misk::Auth` never mixes administrator and member accounts in the same table: `admin`, `api`, and `cli` roles use the administrator account table, while `site` and `member` roles use the separate member account table.

During verification, `Misk::DB::AmberDB::Auth`:

1. Validates the username (rejecting control characters, excessive length, and direct login to reserved system keys).
2. Rejects inactive accounts.
3. Verifies the password via `Misk::Service::Crypt::verify_password()`.
4. Strips password fields from the returned hashref before returning success.

For high-security enterprise scenarios such as admin panels, the adapter provides two additional internal guards:

- **Static IP Allowlist (`iptrue`):** Restricts admin access via `is_ip_allowed($ip)` to approved office/VPN IP addresses.
- **Internal Second Passphrase (`privatekey`):** When enabled, even an attacker who obtains a user's personal password must supply requested character positions from the shared internal `privatekey` (`verify_private_key()`).

### 5.2 Constant-Time Approach (`Misk::Auth::ct_eq`)

Standard string comparison stops at the first differing byte, enabling attackers to guess secrets character by character via timing side-channels. Misk routes sensitive comparisons through `ct_eq`:

```perl
# Comparing a webhook signature or custom token
my $provided = $ctx->http->header_in('X-Webhook-Signature') // '';
my $expected = $ctx->service->crypt->sign($raw_body, $webhook_secret);

if (!Misk::Auth::ct_eq($provided, $expected)) {
    $ctx->web->error('Invalid signature.', status => 403);
}
```

> [!NOTE]
> `ct_eq` returns early when lengths differ (length can leak, though the risk is low for fixed-length token/HMAC/CSRF values). Because a Perl interpreter `substr` loop does not offer strict hardware constant-time guarantees, it should be understood as preventing character-level early exit.

### 5.3 File-Based Tokens (`Misk::Service::Token`)

For web sessions, CLI automation, or short-lived tickets, Misk stores prefix-tagged token files with restrictive permissions:

- Files and directories are created readable/writable by owner only (`0600` / `0700`).
- Strict character and length filtering blocks path traversal attacks.
- `type` checking prevents a CLI token from being accepted as an Admin session.
- `one_time => 1` automatically deletes the token file upon first verification.
- Expired tokens are purged lazily during `verify()` or in bulk via `sweep()`.

```perl
my $auth = $ctx->auth;

# Issue a 2-hour, single-use CLI token
my $tok = $auth->issue_token(
    type      => 'cli',
    user      => 'deploy_bot',
    authority => 9,
    ttl       => 7200,
    one_time  => 1,
);

# Accept only as type 'cli' (consumed on first verification)
my $info = $auth->verify_token($tok, 'cli');
```

### 5.4 HS256 JWT and Atomic Secret Generation

The REST API (`Misk::Apps::API`) uses stateless **HS256 JWT** tokens. The signing secret is loaded from a private server config file; if missing, it is generated atomically with `0600` permissions (at least 32 bytes CSPRNG) to prevent race conditions.

During verification, `verify_jwt($token, %opts)`:
- Enforces the strict three-segment URL-safe token format.
- Computes **`HMAC-SHA256` unconditionally** with the server secret and compares via `ct_eq()`.
- Explicitly requires the header **`alg`** to equal **`HS256`** (double lock against `alg: none` and `RS256 → HS256` algorithm confusion).
- Validates `exp` and optional `nbf`/`iat` claims with a default **60-second `clock_skew`** tolerance.

### 5.5 Brute-Force Protection and Authority Levels (`permission`)

Both the admin panel and API login check IP/key-based login locks **before** running password verification (Argon2). Thresholds differ by layer:

- **Admin Panel (`Misk::Apps::Admin`):** Default `Misk::Auth::login_lock_check($ip)` locks for **5 minutes (300 s) after 3 failed attempts**; at **5 failed attempts** (`login_black_threshold => 5`), `Misk::Session::login_lock_fail()` promotes the IP to a persistent `black` bot ban for **30 minutes (`1800 s`)**.
- **REST API (`Misk::Apps::API`):** Uses the separate `api_login` prefix-locking for **5 minutes (300 s) after 5 failed attempts**, with the same threshold promoting the IP to a **30-minute (`1800 s`)** `black` bot ban.

```perl
my $auth = $ctx->auth;
my $ip   = $ctx->http->remote_addr;

# Lock for 300 seconds after 5 failures (isolated 'api_login' prefix)
if (my $wait = $auth->login_lock_check($ip, max => 5, timeout => 300, prefix => 'api_login')) {
    Misk::Apps::API::api_error(429, "Too many failed attempts. Please wait $wait seconds.");
}

my $user_info = $auth->authenticate_user($user, $pass, role => 'api');
if ($user_info) {
    $auth->login_lock_clear($ip, prefix => 'api_login');
    my $jwt = $auth->issue_jwt($user_info->{user}, $user_info->{auth});
    Misk::Apps::API::api_ok({ token => $jwt, user => $user_info->{user} });
}
else {
    $auth->login_lock_fail($ip, prefix => 'api_login');
    Misk::Apps::API::api_error(401, "Invalid username or password.");
}
```

### Authorization Layer: `permission($min_level, $role)`

Logging in (*authentication*) does not mean a user is allowed to access every layer of the system (*authorization*). In Misk, every user or session identity carries a numeric **authority level** (`authority` / `auth`; typically `1–9` for admin accounts). Sensitive modules and operations enforce a minimum required level before running.

`$ctx->auth->permission($min_level, $role)` works as follows:

- If omitted, `$min_level` defaults to **`1`** and `$role` defaults to the active request role (`$ctx->opt('role')`, otherwise `'site'`).
- The authority value is read from the role-isolated identity: `$ctx->{admin}{authority}` (or `$ctx->{admin_session}{auth}`) for `admin`, `$ctx->{api}{authority}` (or `$ctx->{api_session}{auth}`) for `api`, and `$ctx->{"${role}_session"}` / `$ctx->{user}` / `$ctx->{member}` for other roles. If absent, it defaults to `0`.
- When `$authority >= $min_level`, it returns `1` and execution continues.
- Otherwise, it records `$ctx->msg->error(..., code => 'FORBIDDEN')` and aborts with `$ctx->web->error(..., status => 403, role => $role)` in web contexts (or `$ctx->run->error()` / `croak` outside web contexts).

```perl
# Requires minimum authority level 7 for the active role; returns 403 Forbidden otherwise
$ctx->auth->permission(7);

# Role can also be passed explicitly
$ctx->auth->permission(9, 'admin');
```

---

## 6. Session Security and Automatic CSRF Protection

`Misk::Session` manages sessions with strict role isolation:

- **Cookie Isolation:** Admin sessions use `admin_sess_id` and visitor/member sessions use `site_sess_id`, preventing collisions or overwrites between roles.
- **Secure Cookie Flags:** `Misk::HTTP::Cookie` defaults to `HttpOnly => 1`, `SameSite => 'Lax'` (configurable), and automatically sets `Secure => 1` over HTTPS.
- **Session ID Generation & Format:** `session_id()` generates **32 hex characters (128 bits of entropy)** via CSPRNG (`random_hex(16)`) without leaking timestamps. `load_session()` validates the incoming cookie value strictly from start to end (trailing garbage is rejected; legacy 24-character session IDs continue working smoothly during migration).

### 6.1 Automatic CSRF Validation

Every new session generates a **32-hex-character** (16 bytes = **128 bits of entropy**) `csrf_token` via CSPRNG (`random_hex(16)`) and exposes it automatically to templates (`$tpl->{view}->{csrf_token}`). During `load_session()`:

- All state-changing methods other than `GET`, `HEAD`, and `OPTIONS` (`POST`, `PUT`, `DELETE`, etc.) automatically invoke `validate_csrf()`.
- The token is read from `csrf_token` / `_csrf_token` form parameters or the `X-CSRF-Token` HTTP header (compatible with HTMX/Fetch/AJAX).
- Failed `Misk::Auth::ct_eq()` verification is logged and aborted with `403 Forbidden`.
- `api`, `cli`, and `static` roles plus configurable `csrf_exempt_ops` / `csrf_exempt_groups` routes are exempted.

> [!TIP]
> `Misk::Apps::Admin` resolves the route **before** calling `load_session()`, ensuring `csrf_exempt_ops` and `csrf_exempt_groups` rules inspect the active `mod`/`op`/`route_group` accurately.

---

## 7. Input Validation, `safe` Mode, and Application Security

Security is not limited to authentication and cryptography-**every external input is untrusted**. `Misk::Util::Validator` is a first-class part of Misk's security architecture, integrated directly into the request layer through `$web->param($name, $rule)`.

### 7.1 Rule-Based Validation and `safe` Mode (`Misk::Util::Validator`)

Validator supports both **sanitization (`autocorrect`, default)** and strict **rejection (`action => 'reject'`)**. The most security-critical rule types are:

| Rule Type | Security Behavior | Typical Use |
| :--- | :--- | :--- |
| `safe` | Performs **whitelist-based** HTML sanitization via `Misk::Util::HTML->sanitize()`; strips dangerous tags, event handlers (`onerror`, `onclick`), and unsafe URLs | Comments, product descriptions, user-supplied rich text |
| `text` / `string` | Strips null/control chars (except `\t\n\r`), `<script>`/`<style>` blocks with bodies, HTML tags, and stray `<>"'` chars; blocks leading `javascript:`, `vbscript:`, and `data:` schemes *(adds defense in depth if later placed inside `href`/`src`)* | Titles, names, search queries, plain text fields |
| `word` / `chr` | Strips null bytes and `\W` characters (`[A-Za-z0-9_]` only) | Module names, short codes, safe identifier keys |
| `html` | Strips null bytes while preserving HTML tags | **Trusted admin editors only** (use `safe` for external user input) |
| `int` / `float` | `min`/`max` bounds checks; `action => 'reject'` rejects invalid or out-of-range values | Page IDs, prices, quantities, authority levels |
| `slug` / `ascii` | Null-byte removal, Turkish character transliteration, and Unicode NFD normalization | SEO-friendly URLs and safe file/identifier names |
| `email` | 254-char cap and format validation (normalized to lowercase) | Registration, login, and contact forms |

> [!WARNING]
> The `html` rule **preserves tags as-is**. Never use `html` on external user input; always prefer **`safe`** wherever rich text is accepted.

```perl
# Direct validation inside a controller via $web->param()
my $id      = $web->param('id', { type => 'int', min => 1, action => 'reject' });
my $title   = $web->param('title', { type => 'text', max_len => 120 });
my $comment = $web->param('comment', { type => 'safe' }); # XSS-sanitized HTML

# File upload validation via Validator
my $validator = $ctx->util->validator;
my ($ok, $err) = $validator->validate_file(
    {
        filename => $upload->{filename},
        size     => $upload->{size},
        type     => $upload->{type},
    },
    {
        ext      => [qw(jpg jpeg png webp pdf)],
        max_size => '2MB',
        mime     => [qw(image/jpeg image/png image/webp application/pdf)],
    },
);

if (!$ok) {
    $ctx->web->error("Invalid file: $err", status => 400);
}
```

> [!TIP]
> **File Upload Security Note:** A client-supplied `MIME` (`Content-Type`) header is not trustworthy on its own. For critical uploads, verify actual file contents using **magic-byte / signature checks**, store files **outside the web root**, and prevent web server script execution.

### 7.2 Three-Driver, Zero-Dependency CAPTCHA (`Misk::Service::Captcha`)

To stop bots without sending data to external providers or installing heavy image libraries, Misk ships three built-in drivers:

1. **`svg`** *(default)*: Inline SVG with rotated characters and noise lines.
2. **`math`**: Localized arithmetic challenge (built-in `tr`/`en` and `config/captcha_<lang>.json` support).
3. **`honeypot`**: Frictionless protection invisible to humans, relying on submit-time checks and a hidden trap field.

All challenge metadata (answer, timestamp, `ttl`, `min_sec`, and single-use `nonce`) is serialized to JSON and encrypted with **AES-256-GCM** inside a hidden form field. During verification:

- If the invisible `hp_<name>` honeypot field is filled, the session is immediately flagged as a `black` bot.
- Submissions faster than `min_seconds` are rejected as bot traffic.
- Reusing the same `nonce` is rejected as a **replay attack**. *(Important caveat: the seen-nonce list is currently kept **in memory** on the Captcha object, so it applies for the lifetime of that process/object and is not shared across CGI processes or multiple PSGI workers.)*
- Answers are compared with `ct_eq()`.

```perl
my $captcha = $ctx->service->captcha;

# Rendering the form
my $html = $captcha->render('iamhuman', driver => 'math', lang => 'en', min_seconds => 2);

# On form submission
if (!$captcha->verify('iamhuman')) {
    $ctx->web->error('Security verification failed.', status => 400);
}
```

### 7.3 XSS Defense: `safe` (Sanitization) vs. `escape` (Output Escaping)

These two mechanisms are not interchangeable, and Misk keeps them intentionally distinct:

- **`safe` (HTML Sanitization):** Filters user-supplied rich HTML against a whitelist, stripping unsafe tags and attributes.
- **`escape` (Output Escaping):** Encodes plain text for safe HTML rendering (`&`, `<`, `>`, `"`, `'` to entities). JavaScript, CSS, and URL parameter contexts require context-appropriate encoding.

For rich-text inputs, the pure-Perl tokenizer in `Misk::Util::HTML` sanitizer runs:

- `script`, `style`, `iframe`, `object`, `embed`, `applet`, `svg`, and `math` tags are completely removed **along with their contents**.
- Only whitelisted tags and attributes are permitted.
- `href` and `src` values are checked against unsafe schemes (`javascript:`, `data:`, etc.).
- Links with `target="_blank"` automatically receive `rel="noopener noreferrer"` to prevent reverse tabnabbing.

---

## 8. Production Security Checklist

Key items to review when deploying a Misk application to production:

- [ ] Ensure `CryptX` (`>= 0.088`) and `Crypt::PRNG` are installed (required for Argon2id and AES-256-GCM).
- [ ] Verify secret keys and token directories are readable/writable only by the server user (`0600` / `0700`).
- [ ] Serve the application over HTTPS; Misk automatically enables the `Secure` cookie flag.
- [ ] Behind a reverse proxy, restrict **`trusted_proxies`** strictly to your own proxy IP/CIDR ranges, and configure **`allowed_hosts`** when binding to a wildcard address (mitigates IP spoofing and Host Header Poisoning).
- [ ] Account for PSGI worker count when tuning in-memory **rate limits** (N workers ≈ N× effective limit); rely on disk-backed persistent bans and login locks for critical thresholds.
- [ ] In CGI mode, review **`argon2_max_concurrent`** against available RAM for Argon2id (`64 MiB` each; default `8` slots ≈ `512 MiB` ceiling).
- [ ] Enable the **`iptrue`** IP allowlist and, where appropriate, the internal **`privatekey`** second passphrase for the admin panel.
- [ ] Check `robots_trap` paths in `config/static.conf` to ensure they do not collide with real application routes.
- [ ] Schedule periodic cron jobs calling `sess->sweep()` and `token->sweep()` to clean up expired session and token files.

---

## 9. Roadmap: Two-Factor Authentication (2FA)

Misk's existing cryptography, one-time token, email, and brute-force lock primitives already provide a solid foundation for 2FA. Planned additions include:

- **TOTP (RFC 6238):** Authenticator app support using core `Digest::SHA` (no extra dependencies), AES-256-GCM encrypted secret storage, replay protection via last-used time step, and Argon2id-hashed single-use recovery codes.
- **Email / SMS OTP:** After password verification, issue a short-lived `Misk::Service::Token` (`one_time => 1`) ticket and send a CSPRNG-generated one-time code.
- **Shared Flow:** Transition successful password checks into a short-lived `2fa_pending` state instead of a full session, enforcing `login_lock_check` on the 2FA verification step as well.

---

## 10. Summary

Rather than relying on a single monolithic security library, Misk builds **small, auditable, standards-based, complementary controls at every layer**. From perimeter static file ban checks to Argon2id/AES-256-GCM primitives, automatic CSRF and non-short-circuit comparison, and honeypot-backed rate limiting, every component follows the same philosophy: **secure defaults, fail-closed behavior, and minimal dependencies.**

---

> **Türkçe:** [Güvenlik Mimarisi Rehberi (TR)](../TR/TR.Misk-Guvenlik-Mimarisi_Rehberi.md) | **English Index:** [EN.README.md](EN.README.md)
