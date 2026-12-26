# Misk::DB and AmberDB Adapters Guide

**Related Modules:** `Misk::DB`, `Misk::DB::AmberDB`, `Misk::DB::AmberDB::Auth`, `Misk::DB::AmberDB::Server`  
**See Also:** [Authentication (`Misk::Auth`) Guide](EN.Misk-Auth_User-Guide.md) | [Server (`Misk::Server`) Guide](EN.Misk-Server_User-Guide.md) | [Architecture Map](EN.Misk-Framework_Architecture-and-Usage-Map.md)  
**Version:** `4.2.2`

---

## 1. Overview and Facade Architecture (`Misk::DB`)

`Misk::DB` (`lib/Misk/DB.pm`) is a thin Facade class that shares the underlying database driver connection and lazily loads role-based adapters (`server`, `auth`). All `Misk::DB::*` modules run in `Misk::Pragma qw(-bytes)` mode for raw octet safety.

```perl
use Misk::DB;

my $db = Misk::DB->new(
    driver    => 'AmberDB',              # default: 'AmberDB'
    dbase_dir => '/var/www/app/.amberdb',
    site_id   => 'mysite',               # required for RAM-disk tiers (r2/r3/r4)
    tier      => 'r3',                   # 'r0'|'r2'|'r3'|'r4' (or 0,2,3,4)
);

my $driver = $db->driver;      # Misk::DB::AmberDB
my $name   = $db->driver_name; # 'AmberDB'
my $auth   = $db->auth;        # Misk::DB::AmberDB::Auth
my $server = $db->server;      # Misk::DB::AmberDB::Server
```

---

## 2. `Misk::DB::AmberDB` and RAM-Disk Tiers

`Misk::DB::AmberDB` (`lib/Misk/DB/AmberDB.pm`) manages the core `AmberDB` connection, database identity resolution (`database` / `site_id` / `HTTP_HOST`), and memory/disk tier (`tier`) normalization.

### Supported `tier` / `use_ramdisk` Values (`normalize_tier`)

| Value | Aliases | Description |
|---|---|---|
| `0` | `r0`, `disk` | Persistent disk-based storage |
| `2` | `r2`, `dual`, `durable` | RAM + Disk bidirectional mirroring |
| `3` *(default)* | `r3`, `volatile`, `ram` | Pure volatile RAM-disk (sessions, room presence, transient events) |
| `4` | `r4`, `async` | Asynchronous background disk write-behind (requires AmberDB sync daemon on the system) |

> **Fallback Behavior:** If `tier > 0` is selected but the database name cannot be resolved via `database`, `site_id`, `HTTP_HOST`, or `SERVER_NAME`, it emits a warning (`warn`) and automatically falls back to `r0` (disk) mode.

### Constructor and Helper Methods

* `new( adb => $existing_adb )`: Shares an existing `AmberDB` instance (`AmberDB->new( srv => $opts{adb} )`).
* `new( dbase_dir => $dir, tier => ..., site_id => ..., language => 'gb' )`: Opens a new `AmberDB` connection (calls `close_all()` during `DESTROY`).
* Accessors: `adb()`, `tier()`, `database()`, `bounds($table)` (returns the table's first and last record ID bounds `($first, $last)`).

---

## 3. `Misk::DB::AmberDB::Auth` (`$db->auth`)

The read-only credential and security verification adapter for user/member accounts, corporate private keys (`privatekey`), IP whitelists, and branches/departments (`section`), used by `Misk::Auth`, `Misk::Apps::Admin`, `Misk::Apps::API`, `Misk::Apps::Site`, and `Misk::Apps::CLI`. User/member account CRUD belongs in the application's domain layer (e.g. `Manage::`).

### Role-Based Tables and Options

* `role => 'admin' | 'site' | 'api' | 'cli'` (or explicit `user_table => '...'`; no silent fallback if `role` is missing or unknown):
  * `admin` / `api` / `cli` -> `user_account` (`user`, `pass`, `name`, `email`, `auth`, `branch`, `gsm`, `tax_id`, `mods`, `date`, `member`, `unit`, `job`, `career`)
  * `site` -> `member_account` (`id`, `password`, `fullname`, `contact`, `email`, `title`, `mobile`, `create_date`, `status`, `username`, `personal_info`, `extra_info`, `editor_note`, `tags`, `reference_id`, `tax_id`)
* `ip_table => 'website_iptrue'` (`ip_id`, `statu`, `user`)
* `section_table => 'section_datas'` (`id`, `name`, `user_id`, `type`, `status`, `member_id`)
* `tier => 'r0'` (default persistent disk)

### Method Reference

| Category | Methods |
|---|---|
| Credential Lookup & Verification | `get_user($username)` (maps columns dynamically from the table schema), `authenticate($username, $password)` (rejects inactive `user_account` with `auth == '0'` and `member_account` with `status != '1'`; on success, strips `pass`/`password` and returns hashref) |
| Corporate Private Key (`privatekey`) | `get_private_key()`, `verify_private_key($pos1, $char1, $pos2, $char2)` (returns `1` if no `privatekey` is stored; checks 1-indexed character positions) |
| IP Whitelist | `is_ip_allowed($ip)`, `allow_ip($ip, [$user, $ts])`, `revoke_ip($ip)` |
| Branch / Department (`section`) | `section_exists($id)`, `get_section($id)` (`{ id, name }`), `list_sections()` (`[ { id, name }, ... ]`) |

```perl
my $db      = Misk::DB->new( driver => 'AmberDB', dbase_dir => $dir, role => 'admin' );
my $auth_db = $db->auth;

my $info = $auth_db->authenticate('alice', 'StrongPassword123');
```

---

## 4. `Misk::DB::AmberDB::Server` (`$db->server`)

Shares the **`Misk::Server::EventHub`** event log and **`Misk::Server::Room`** room presence state across multiple workers in `Prefork` mode.

### Options and Accessors

| Option / Accessor | Default | Description |
|---|---|---|
| `table` (`event_table`) | `'eventhub_data'` | Event log table (`id, channel, type, ref_id, ts`) |
| `presence_table` | `'eventhub_roompresence'` | Room presence table (`id, room, conn_key, member_id, ts`) |
| `presence_tier` | `3` if `database` is set, else `0` | RAM-disk tier of the presence table |
| `retention_count` / `cleanup_every` | `1000` / `100` | Prunes old events exceeding the retention window (`1000`) every `100` inserts |
| Accessors | `driver()`, `tier()`, `table()`, `presence_table()`, `retention_count()`, `effective_tier()` | Returns adapter configuration details |

### EventHub Log and Presence Interface

* **EventHub Log:** `append(\%ev)`, `prune($cutoff_id, [$max_delete])`, `last_id()`, `fetch($after, [$limit])` (returns `(\@events, $oldest_id)`).
* **Room Presence:** `add_member($room, $conn_key, $member_id)`, `remove_member($room, $conn_key)`, `remove_conn($conn_key)`, `members($room)` (returns an arrayref of unique member IDs).

```perl
my $hub  = Misk::Server::EventHub->new( log => $db->server );
my $room = Misk::Server::Room->new( hub => $hub, presence => 1 );
```
