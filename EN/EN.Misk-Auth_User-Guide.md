# Misk::Auth User Guide

**Related Modules:** `Misk::Auth` (`lib/Misk/Auth.pm`), `Misk::DB::AmberDB::Auth` (`lib/Misk/DB/AmberDB/Auth.pm`), `Misk::Service::Token`  
**Access:** `$ctx->auth`  
**See Also:** [Admin Guide](EN.Misk-Apps-Admin_User-Guide.md) | [API Guide](EN.Misk-Apps-API_User-Guide.md) | [CLI Guide](EN.Misk-CLI_User-Guide.md) | [Database (`Misk::DB`) Guide](EN.Misk-DB_User-Guide.md)
**Version:** `4.2.2`

---

## 1. Overview

`Misk::Auth` is the shared authentication, token, HS256 JWT, constant-time comparison, and brute-force lock engine used across all application roles (`Admin`, `API`, `CLI`, `Site`).

* **Credential Verification:** Admin authentication uses the `user_account` table via `$ctx->auth->db('admin')` and `$ctx->service->crypt->verify_password`. Member authentication uses the `member_account` table via `$ctx->auth->db('site')`.
* **File-Based Tickets / Tokens:** Manages `cli_*.tok`, `admin_*.tok`, `api_*.tok`, and `web_*.tok` files under `.amberdb/token/` via `$ctx->service->token`.
* **HS256 JWT:** Generates and verifies HMAC-SHA256 JWTs using `config/api_secret.conf` (if missing, automatically generates a 64-hex-character CSPRNG key).
* **Brute-Force Lock:** Maintains IP- or key-based failed login counters under `.amberdb/lock/`.

---

## 2. Initialization and Request Reset

```perl
# Recommended usage (lazy singleton via Misk::Apps):
my $auth = $ctx->auth;

# Or direct instantiation:
# When instantiating directly, inject the $ctx object into new.
use Misk::Auth;
my $auth = Misk::Auth->new($ctx);
# or: Misk::Auth->new( ctx => $ctx )

# End-of-request cache cleanup in PSGI workers:
$auth->reset(); # automatically called by $ctx->end_request()
```

---

## 3. Role-Based Authentication, Session Binding, and Adapter Access

| Method | Signature | Return / Description |
|---|---|---|
| `authenticate_table` | `$auth->authenticate_table([$role])` | Resolves the auth table for `$role` (`admin`/`api`/`cli` → `user_account`, `site` → `member_account`, or `$cfg->{_authenticate_table}->{$role}`); croaks if `$role` is missing or unknown |
| `authenticate_user` | `$auth->authenticate_user($user, $pass, %opts)` | Verifies the password against the role's table (`role => ...`) and returns the user hashref (excluding `pass`/`password`); `undef` on failure. If `min_auth => N` is given, enforces `$user_info->{auth} >= N` |
| `authenticate_role` | `$auth->authenticate_role($role, %opts)` | Unified role authentication: `api` (Bearer JWT / file token, optional `verify_user => 1`), password login (`user`/`password`), token (`token`), or active role-scoped `Misk::Session` (`$ctx->{"${role}_session"}`) |
| `bind_session` | `$auth->bind_session($role, $identity)` | Binds an authenticated identity into `$ctx->{"${role}_session"}` and `$ctx->sess->{session}` (persisting to `sess_db` when a session ID is active) |
| `bearer_token` | `$auth->bearer_token([$http])` | Extracts the Bearer token string from the HTTP `Authorization` header (tolerating leading whitespace), returning `''` if absent |
| `db` | `$auth->db([$role])` | Returns the lazy role-scoped `Misk::DB::AmberDB::Auth` adapter (`get_user`, `authenticate`, `get_private_key`/`verify_private_key`, `is_ip_allowed`/`allow_ip`, `section_exists`, etc. - see [Misk::DB Guide](EN.Misk-DB_User-Guide.md)) |

---

## 4. File-Based Tokens (`Misk::Service::Token`)

```perl
# Issuing an Admin or CLI token
my $tok = $auth->issue_token(
    type      => 'admin',        # 'cli' | 'api' | 'jwt' | 'web' | 'admin'
    user      => 'alice',
    authority => 9,              # admin authority level 1-9
    ttl       => 86400,          # seconds (0 = no expiration)
    one_time  => 0,
    data      => { section => 'center' }, # section: department
);

# Verification (expected type is optional)
my $info = $auth->verify_token( $tok, 'admin' );
if ($info) {
    my $username = $info->{user};
    my $level    = $info->{authority};
}

# Revocation
$auth->revoke_token($tok);
```

* `token_service()`: Returns the underlying `Misk::Service::Token` object.

---

## 5. HS256 JWT Operations

### `issue_jwt($user, $authority, %opts)`

* Default validity: `$opts{ttl} // $cfg->{api_token_ttl} // 86400` seconds.
* Signing key: `$path->{config_dir}/api_secret.conf` (at least 32 characters; if missing, creates it via `Misk::Util::Random::random_hex(32)` with `O_CREAT | O_EXCL` and `0600` permissions, or falls back to an in-process SHA-256 key if unwritable).
* Generated payload keys: `{ user => $user, auth => $authority + 0, iat => $now, exp => $now + $ttl }`.

### `verify_jwt($token)`

* Validates format (`header.payload.sig`), HMAC-SHA256 signature (constant-time comparison via `ct_eq`), and `exp > time`.
* Returns the payload hashref (`$data->{user}`, `$data->{auth}`, `$data->{iat}`, `$data->{exp}`) if valid, or `undef` otherwise.

```perl
my $jwt     = $ctx->auth->issue_jwt( 'alice', 9, ttl => 3600 );
my $payload = $ctx->auth->verify_jwt($jwt);
if ($payload) {
    my $user = $payload->{user};
    my $auth = $payload->{auth};
}
```

---

## 6. Brute-Force Login Lock and Constant-Time Comparison

Lock files are stored at `$lock_dir/{prefix}_{key}.lock` (`login_` or `api_login_`). If `$key` is omitted, the client IP address (`remote_addr`) normalized to canonical IPv4/IPv6 format is used.

> **Single Application-Layer Entrypoint (`$ctx->sess`):** `Admin` and `API` login flows call these methods via **`$ctx->sess->login_lock_*`** rather than `$auth` directly. That way, when the failure threshold (`login_black_threshold => 5`) is exceeded, `Misk::Session` automatically records the IP in the persistent `.amberdb/session/<ip>.ban` (and `.amberdb/logs/banned_YYYY-MM-DD.ban`) blacklist as well.

| Method | Signature & Defaults | Description |
|---|---|---|
| `login_lock_check` | `$auth->login_lock_check($ip, max => 3, timeout => 300, prefix => 'login')` | Returns remaining lock duration (seconds) if threshold exceeded, or `0` otherwise (deleting the file if expired) |
| `login_lock_fail` | `$auth->login_lock_fail($ip, prefix => 'login')` | Appends a failed attempt timestamp (`time`) to the lock file |
| `login_lock_clear` | `$auth->login_lock_clear($ip, [prefix => '...'])` | Deletes the lock file for `prefix` if given, or both `login_*` and `api_login_*` otherwise |
| `login_lock_reset_all` | `$auth->login_lock_reset_all()` | Removes all `login_*.lock` and `api_login_*.lock` files |
| `ct_eq` | `Misk::Auth::ct_eq($a, $b)` (or `$auth->ct_eq($a, $b)`) | Constant-time UTF-8/byte equality check against timing attacks (`1` / `0`) |
