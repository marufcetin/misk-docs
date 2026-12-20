# Misk Admin Panel (`Misk::Apps::Admin`) User Guide

**Related Module:** `Misk::Apps::Admin` (`lib/Misk/Apps/Admin.pm`)  
**Common Application Lifecycle:** [Misk Application Layer (`Misk::Apps`) Guide](EN.Misk-Apps_User-Guide.md)  
**Date:** 2026-11-24

---

## Table of Contents
1. [Overview and Differences from the Common Architecture](#1-overview-and-differences-from-the-common-architecture)
2. [Admin Entry Points and `dispatch('admin')` Flow](#2-admin-entry-points-and-dispatchadmin-flow)
3. [Authentication: Sessions, Cookies, and `privatekey`](#3-authentication-sessions-cookies-and-privatekey)
4. [Security Policies: IP Verification, Brute-Force Lockout, and `no_write`](#4-security-policies-ip-verification-brute-force-lockout-and-no_write)
5. [Module and Action Authorization (`authority` / `$auth->permission`)](#5-module-and-action-authorization-authority--auth-permission)
6. [Multi-Branch (`section`) and Fiscal Year (`year`) Management](#6-multi-branch-section-and-fiscal-year-year-management)
7. [Admin Helper Methods and Core Select API](#7-admin-helper-methods-and-core-select-api)
8. [Example Admin Controller Module](#8-example-admin-controller-module)
9. [Quick Reference (Cheat Sheet)](#9-quick-reference-cheat-sheet)

---

## 1. Overview and Differences from the Common Architecture

`Misk::Apps::Admin` is the runner for the Misk administration panel (`admin` role). It uses the common `Misk::Apps` infrastructure for front-controller startup (`app.cgi` / `app.psgi`), role resolution (`resolve_role`), and request cleanup (`reset_request`) (see [Misk::Apps Guide](EN.Misk-Apps_User-Guide.md)).

Core behaviors specific to the `admin` role:
- **Mandatory Authentication:** `authenticate()` runs on every request except `login` actions; unauthenticated users are redirected to the login screen.
- **Default `no_write` Protection:** Write operations are locked (`no_write = 1`) until identity and section verification succeed.
- **No Timeout Restriction:** `Misk::Apps->dispatch` does not apply `alarm()` in the `admin` role so large reports, bulk updates, and imports/exports are not interrupted.

---

## 2. Admin Entry Points and `dispatch('admin')` Flow

A request is routed to the `admin` role via:
- **Clean URL:** `/admin`, `/admin/{mod}/{op}/{id}`, or `/admin/{dom}/{mod}/{op}/{id}/{op2}`
- **Direct Front-Controller Parameter:** `app.cgi?role=admin&mod=...&op=...`

Execution flow of `Misk::Apps->dispatch('admin')`:
1. Initializes the `Misk::Apps::Admin` context (`_init_loading()`).
2. If the request targets an action other than `login` / `login_action` / `logout`, `Misk::Apps::Admin::authenticate()` is called.
3. The target module is resolved in this priority order:
   - By convention `{Domain}::Controller::Admin{UcFirstMod}` or `{Domain}::Controller::Admin{UcFirstDom}`,
   - The `controller->{admin}->{$mod}` suffix defined in the manifest (`{Domain}::Controller::Admin{Suffix}`),
   - `Misk::Apps::Admin` for built-in management actions (`login_form`, `login_action`, `logout`, `change_section`, etc.).
4. The `no_write` flag is updated based on verified authority (`authority > 1`) and a valid section (`section`).

---

## 3. Authentication: Sessions, Cookies, and `privatekey`

### Session and Cookie Keys
`Misk::Apps::Admin` loads the `admin` session profile (`$ctx->sess->load_session('admin')`) and manages these five cookie values (`_cook_name`):

| Cookie | Description |
|---|---|
| `adm_tok` | Signed admin token generated via `$ctx->auth->issue_token( type => 'admin', ... )` (or `$ctx->token->create(...)`) |
| `adm_uid` | Admin user ID |
| `adm_pwd` | Session verification digest |
| `adm_sec` | Active branch / section (`section`) code |
| `adm_year` | Active working / fiscal year value |

### Login and Logout Actions
- **`login_form([$message])`:** Renders the admin login template, displaying an error message if provided.
- **`login_action()`:** Reads username, password, and (if required) the **2-digit `privatekey`** security code from the form; verifies against the `user_account` table, generates a token, and writes admin cookies.
- **`logout()`:** Clears the admin session and `adm_*` cookies and returns to the login screen.
- **`login_error($message)`:** Logs the login error and presents it to the user via `login_form($message)`.

---

## 4. Security Policies: IP Verification, Brute-Force Lockout, and `no_write`

`Misk::Apps::Admin` enforces a multi-layered defense mechanism:

1. **IP Restriction (`website_iptrue`):** When allowed IP rules are enabled for the site/panel, admin login is only permitted from authorized IP addresses. Enabling this is recommended if the company and departments have static IP addresses.
2. **Brute-Force Protection:** Failed login attempts are tracked via `$ctx->sess->login_lock_check` / `login_lock_fail` / `login_lock_clear`; if the threshold is exceeded, a temporary lock and an IP ban in `.amberdb/session/<ip>.ban` (log: `.amberdb/logs/banned_*.ban`) are triggered.
3. **Default `no_write = 1` Protection:** Initially, `no_write = 1` is set across all admin contexts. Only when `authenticate()` succeeds and the admin has `authority > 1` and a valid section is `no_write = 0` enabled. If the section system is not active, the section check is skipped.

---

## 5. Module and Action Authorization (`authority` / $auth->permission)

Admin role and action-level permissions are checked via `$ctx->auth->permission($level, 'admin')` and `$ctx->{admin}->{authority}`:

```perl
# Example: Minimum permission level check (stops with admin_error if insufficient)
$ctx->auth->permission(7, 'admin');
```

- For low-privilege read-only users (`authority <= 1`), `no_write` always remains `1`, blocking database writes at the framework level.

---

## 6. Multi-Branch (`section`) and Fiscal Year (`year`) Management

For multi-branch enterprise setups, `Misk::Apps::Admin` provides built-in section/year switching methods:

| Method | Description |
|---|---|
| `check_section()` | Verifies that the selected section/year in the active session is valid and authorized |
| `change_section()` | Switches to the new section (`adm_sec`) or year (`adm_year`) chosen by the admin |
| `select_section()` | Prepares the list of sections accessible to the user for the selection UI |
| `section_years()` | Lists the working years belonging to the selected section |
| `section_go()` | Redirects to the target panel after switching sections |

---

## 7. Admin Helper Methods and Core Select API

### Built-in Helpers
- **`$ctx->web->page_head()` / `$ctx->web->page_foot()`:** Sets up the admin panel header/footer layout, menus, and `$tpl->{view}->{url}` (`manifest->{$dom}{url}{admin}`) addresses.
- **`$ctx->admin_error($message)`:** Outputs the standard admin error message and terminates the request (`do_exit`).
- **`$web->confirm(...)`:** Generates a confirmation dialog/page for record deletion operations.

### Admin Core API (`/admin/core/api/select`)
For AJAX autocomplete and dynamic dropdown calls in admin forms, the `Misk::Web::API->select('admin', $params)` service is used:
- After the request passes admin session authentication (`authenticate`), tables whose `roles` list in `manifest->{$dom}{select}` permits `'admin'` (default `['admin']`) can be safely queried.

---

## 8. Example Admin Controller Module

Controller methods take no parameters/arguments; all inputs are read via `$ctx->web->param(...)`, and template output is rendered via `$tpl->{view}` and `$tpl->load_template(...)`:

```perl
package Catalog::Controller::AdminProduct;

use Misk::Pragma;
use Misk::Apps;

# Authentication is performed automatically because "role => 'admin'" is specified
my $ctx = Misk::Apps->new( role => 'admin' );

sub form {
    # If this method requires permission level 9
    $ctx->auth->permission(9, 'admin');

    my $web  = $ctx->web;
    my $id   = $web->param('id');
    my $item = $id ? $ctx->adb->read_id( 'products', $id, { deflate => 1 } ) : {};

    my $tpl = $ctx->tpl;
    $tpl->{view}->{product_name} = $item->{name} // '';

    $web->header();
    $web->page_head();
    $web->print( $tpl->load_template('catalog/action/admin_product_form') );
    $web->page_foot();
}
```

---

## 9. Quick Reference (Cheat Sheet)

| Symbol / Method | Type | Description |
|---|---|---|
| `Misk::Apps->new( role => 'admin' )` | Constructor | Initializes the admin context (`Misk::Apps::Admin`) (`debug=1`, initial `no_write=1`) |
| `authenticate()` | Function | Verifies `adm_*` token and session; redirects to `login_form` if needed |
| `login_form([$msg])` | Function | Renders the admin login page |
| `login_action()` | Function | Validates password + `privatekey` + IP + lock and issues token/cookies |
| `logout()` | Function | Terminates the admin session and cookies |
| `$ctx->auth->permission($level, 'admin')` | Function | Checks numeric permission level (`authority >= $level`) |
| `$ctx->admin_error($msg)` | Method | Displays the admin error page and exits |
| `$web->confirm(...)` | Method | Creates a delete confirmation component |
| `$ctx->web->page_head()` / `$ctx->web->page_foot()` | Method | Outputs admin UI header/footer templates |
| `check_section()` / `change_section()` | Function | Multi-branch and fiscal year switch management |
| `user_root($user)` | Function | Sets the admin user root path (`.amberdb_members/$user`) as the AmberDB data directory |
