# Misk::CLI Comprehensive User Guide

**Last Updated:** 2026-12-20 | **Framework:** Misk Framework v4 | **Author:** Maruf Çetin 

---

## Table of Contents

1. [Overview and Architectural Design](#1-overview-and-architectural-design)
2. [Quick Start](#2-quick-start)
3. [Application Launcher: `Misk::Apps::CLI`](#3-application-launcher-miskappscli)
   - [3.1 Constructor Options](#31-constructor-options)
   - [3.2 Context Accessors](#32-context-accessors)
   - [3.3 Helper Methods](#33-helper-methods)
4. [Central Gateway: `Misk::CLI`](#4-central-gateway-miskcli)
5. [Terminal and Console Driver: `Misk::CLI::Console`](#5-terminal-and-console-driver-miskcliconsole)
   - [5.1 Code Page (chcp) and Character Encoding (UTF-8)](#51-code-page-chcp-and-character-encoding-utf-8)
   - [5.2 Window Title and Screen Clearing](#52-window-title-and-screen-clearing)
   - [5.3 TTY and Interactivity Detection](#53-tty-and-interactivity-detection)
   - [5.4 Screen Dimensions](#54-screen-dimensions)
   - [5.5 Console Input and Output Operations](#55-console-input-and-output-operations)
6. [Command-Line Argument Parser: `Misk::CLI::Args`](#6-command-line-argument-parser-miskcliargs)
   - [6.1 Dual Syntax Support](#61-dual-syntax-support)
   - [6.2 Quote-Preserving Parsing](#62-quote-preserving-parsing)
   - [6.3 Automatic Help and Usage Screens (`--help`, `--usage`)](#63-automatic-help-and-usage-screens---help---usage)
   - [6.4 Option and Argument Access (`$ctx->options`, `$cli->opt`, `@args`)](#64-option-and-argument-access-ctx-options-cli-opt-args)
7. [Terminal User Interface: `Misk::CLI::GUI`](#7-terminal-user-interface-miskcligui)
   - [7.1 Page Header and Footer (`page_head`, `page_foot`)](#71-page-header-and-footer-page_head-page_foot)
   - [7.2 Sections and Dividers (`section`, `hr`)](#72-sections-and-dividers-section-hr)
   - [7.3 Key-Value Lists (`kv`)](#73-key-value-lists-kv)
   - [7.4 ASCII Tables (`table`)](#74-ascii-tables-table)
   - [7.5 Status Badges (`status_ok`, `status_warn`, `status_fail`, `status_info`)](#75-status-badges-status_ok-status_warn-status_fail-status_info)
   - [7.6 Progress Bar (`progress`)](#76-progress-bar-progress)
   - [7.7 Interactive User Input (`stdin`, `confirm`)](#77-interactive-user-input-stdin-confirm)
8. [JSON I/O and Pipeline Integration](#8-json-io-and-pipeline-integration)
9. [Security, Authentication, and Environment Isolation](#9-security-authentication-and-environment-isolation)
10. [Example Usage Scenarios](#10-example-usage-scenarios)
    - [Scenario 1: Recurring Background Task (Cron / Batch)](#scenario-1-recurring-background-task-cron--batch)
    - [Scenario 2: Interactive Setup and Maintenance Wizard](#scenario-2-interactive-setup-and-maintenance-wizard)
    - [Scenario 3: Domain CLI Controller (`{Domain}::Controller::CLI*`) and `misk exec`](#scenario-3-domain-cli-controller-domaincontrollercli-and-misk-exec)
11. [Coding Standards and Best Practices](#11-coding-standards-and-best-practices)
12. [Quick Reference and Method Cheat Sheet](#12-quick-reference-and-method-cheat-sheet)

---

## 1. Overview and Architectural Design

The Misk CLI layer is an independent execution infrastructure built for command-line tools, periodic cron jobs, data migrations, and background administration scripts. Independent of the web layer, it focuses directly on console I/O, argument parsing, and terminal UI components.

The Misk CLI architecture is based on the principles of **single responsibility** and **layered design**:

```
┌────────────────────────────────────────────────────────────────────────┐
│                       Application Script (bin/*.pl)                    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Misk::Apps::CLI->new(...)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                          Misk::Apps::CLI (OOP)                         │
│  • Framework Bootstrapper (role => 'cli', http_mode => 'cli')          │
│  • $ctx->cli, $ctx->gui, $ctx->options, $ctx->args, $ctx->adb          │
│  • Automatic argument checking, validation, and exit management        │
│  • Authentication and environment security (authenticate)              │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                             Misk::CLI                                  │
│  • Coordinator / Facade & Bridge Gateway                               │
│  • Shortcut bridge to Console, Args, and GUI subsystems                │
│  • JSON I/O helpers ($cli->json, $cli->read_json)                      │
└───────────────┬───────────────────┼────────────────────┬───────────────┘
                │                   │                    │
                ▼                   ▼                    ▼
┌───────────────────────┐ ┌───────────────────┐ ┌────────────────────────┐
│  Misk::CLI::Console   │ │  Misk::CLI::Args  │ │    Misk::CLI::GUI      │
│ • Terminal I/O        │ │ • POSIX / GNU     │ │ • page_head / foot     │
│ • Code Page (chcp)    │ │   arguments       │ │ • section / hr         │
│ • UTF-8 binmode       │ │ • Getopt::Long    │ │ • kv alignment         │
│ • TTY & Size detect   │ │ • key=value compat│ │ • ASCII Tables         │
│ • Window title / cls  │ │ • Auto --help     │ │ • Progress bars        │
│ • read_line / slurping│ │ • Arg validation  │ │ • stdin / confirm      │
└───────────────────────┘ └───────────────────┘ └────────────────────────┘
```

### Layers and Responsibilities

| Module | Role and Area of Responsibility |
|---|---|
| **`Misk::Apps::CLI`** | Initializes the pure-OOP CLI application context (subclass of `Misk::Apps`); provides `$ctx->cli`, `$ctx->gui`, `$ctx->options`, and `$ctx->args` accessors. |
| **`Misk::CLI`** | Main gateway (facade) class coordinating all CLI subsystems. |
| **`Misk::CLI::Console`** | Physical terminal channel, encoding (`chcp`), TTY detection, and raw I/O. |
| **`Misk::CLI::Args`** | Argument parsing, option validation, and automatic help screen generation. |
| **`Misk::CLI::GUI`** | Headers, tables, key-value lists, progress bars, and interactive components. |

---

## 2. Quick Start

In its simplest form, a modern (pure-OOP) Misk CLI script looks like this:

```perl
#!/usr/bin/env perl

use Misk::Pragma;
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'User Synchronization Tool',
    description => 'Imports users from a remote CRM service into the local AmberDB store.',
    options     => [
        'limit|l=i' => 'Maximum number of records to process (default: 100)',
        'dry-run|n' => 'Runs a simulation without writing to the database',
        'verbose|v' => 'Produces detailed output',
    ],
    defaults    => { limit => 100 },
    examples    => [
        '--limit=500 --dry-run',
        'limit=50 -v',
    ],
);

my $cli = $ctx->cli;
my $gui = $ctx->gui;
my $opt = $ctx->options;

# Set terminal encoding to UTF-8
$ctx->header();

# Print header banner
$ctx->page_head();

$ctx->section("Execution Parameters");
$gui->kv(
    "Target Limit" => $opt->{limit},
    "Mode"         => ( $opt->{'dry-run'} ? "SIMULATION (Dry-Run)" : "LIVE WRITE" ),
);

# Execute task...
$gui->status_ok("Synchronization completed successfully.");

# Footer banner and elapsed time
$ctx->page_foot();
```

This script automatically gains the following features:
- Passing `--help` or `-h` outputs formatted full documentation.
- Passing `--usage` prints a short one-line usage summary.
- Both `--limit=50` and `limit=50` parameter syntaxes are accepted.
- Execution time is measured with microsecond precision and displayed via `$ctx->page_foot()`.

---

## 3. Application Launcher: `Misk::Apps::CLI`

`Misk::Apps::CLI` is a **pure object-oriented (OOP)** CLI launcher inheriting from `Misk::Apps` (`use Misk::Apps::CLI` does not export any symbols or variables). All subsystems and helper methods are accessed through the `$ctx` object returned by `Misk::Apps::CLI->new(...)`.

### 3.1 Constructor Options

Parameters passed to `Misk::Apps::CLI->new(...)`:

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Data Importer',
    description => 'Reads CSV files and imports them into the catalog table.',
    options     => [
        'file|f=s'  => 'Path to the input CSV file',
        'batch=i'   => 'Batch processing size',
        'force!'    => 'Overwrites existing records (--force / --no-force)',
        'tags=s@'   => 'Multiple tags (repeatable option)',
    ],
    required    => ['file'],                 # Automatically prints error and help if missing
    defaults    => { batch => 500 },         # Default values
    args        => '[extra_param ...]',      # Positional argument hint
    examples    => [
        '--file=data.csv --batch=1000',
        'file=data.csv --force',
    ],
    domain      => 'catalog',                # Optional: target domain for $ctx->controller()
    session     => 1,                        # Optional: load CLI session ($ctx->sess)
    auth        => { token => 1 },           # Optional security verification rule
);
```

#### Supported Getopt::Long Specifiers

| Specifier | Description | Example |
|---|---|---|
| `=s` | Required string parameter | `'host=s'` |
| `:s` | Optional string parameter | `'log:s'` |
| `=i` | Integer parameter | `'port=i'` |
| `=f` | Floating-point number parameter | `'ratio=f'` |
| `!`  | Negatable boolean flag; also generates `--no-` prefix | `'cache!'` (`--cache`, `--no-cache`) |
| `@`  | Array parameter (may be given multiple times) | `'id=i@'` (`--id=1 --id=2`) |
| `\|` | Alternative short or long names | `'verbose\|v'`, `'output\|out\|o=s'` |

### 3.2 Context Accessors

Properties accessed through the `$ctx` object (a `Misk::Apps` subclass) returned by `Misk::Apps::CLI->new(...)`:

| Method / Field | Type | Description |
|---|---|---|
| `$ctx->cli` | Object (`Misk::CLI`) | Central CLI gateway object. |
| `$ctx->gui` | Object (`Misk::CLI::GUI`) | Terminal UI and table presentation object. |
| `$ctx->options` | Hashref | All parsed command-line options (`$ctx->options->{file}`). |
| `$ctx->opt($name)` | Scalar / Hashref | Returns a single option or the entire `opt` hashref (`$ctx->opt('limit')`). |
| `$ctx->args` | List | Remaining positional arguments after options (`my @cli_args = $ctx->args`). |
| `$ctx->msk` | Object (`Misk::Core`) | Core engine singleton object. |
| `$ctx->adb` | Object (`AmberDB`) | Database and storage engine object. |
| `$ctx->run` | Object (`Misk::Core::Runtime`) | Dynamic module runner and runtime controller. |
| `$ctx->util->file` | Object (`Misk::Util::File`) | Filesystem and directory management helper (`$ctx->file`). |
| `$ctx->crypt` | Object (`Misk::Service::Crypt`) | Cryptography, encryption, and password verification service. |
| `$ctx->log` | Object (`Misk::Core::Log`) | Logging infrastructure. |
| `$ctx->msg` | Object (`Misk::Core::Message`) | Request/command-scoped typed message buffer (`error`, `warn`, `info`, `success`, `has_error`, `text`). |
| `$ctx->auth` | Object (`Misk::Auth`) | Authentication, token/JWT, and permission guard (`$ctx->auth->permission`). |
| `$ctx->sess` | Object (`Misk::Session`) | Optional CLI session and lock management (`session => 1`). |
| `$ctx->domain` | Object (`Misk::Core::Domain`) | Intra-domain (`inside`) and cross-domain (`outside`) layer access. |
| `$ctx->controller([$dom [, $mod]])` | Object (`{Domain}::Controller::CLI*`) | Loads and returns a domain CLI controller without HTTP or Router. |
| `$ctx->util->json` | Object (`Misk::Util::JSON`) | JSON encode/decode helper preferring `JSON::XS`. |
| `$ctx->math` | Object (`Misk::Util::Math`) | Numeric and mathematical helpers. |
| `$ctx->date` | Hashref | Current date/time fields (`year`, `month`, `day`, `short`, `day_id`, etc.). |

### 3.3 Helper Methods

#### `$ctx->header(%opts)`
Configures console streams and the Windows code page (shortcut for `$ctx->cli->header(@_)`).

#### `$ctx->page_head([$title])`
Prints the script's main title inside a double-lined frame to the console. Executed only **once** per script run; duplicate calls are ignored.

#### `$ctx->page_foot()`
Prints the script's total execution time in seconds below a dashed line (`done in 0.42s`). Executed only once.

#### `$ctx->section($title)`
Prints a visual subheading formatted as `>>> Step Title` between processing steps.

#### `$ctx->print(@msg)` / `$ctx->say(@msg)`
Writes output directly to the console (delegates to `$ctx->cli->print` / `$ctx->cli->say`).

#### `$ctx->cli_usage($message, [$exit_code])`
Prints the error message to STDERR followed by a short usage hint, and terminates the process with the specified exit code (default: 2).

#### `$ctx->cli_error($message, [$exit_code])`
Prints `ERROR: $message` to STDERR and terminates the process (default exit code: 1).

#### `$ctx->authenticate(%rules)`
Prevents the CLI script from being invoked without authorization, from a web environment, or with missing credentials. See [9. Security](#9-security-authentication-and-environment-isolation) for details.

---

## 4. Central Gateway: `Misk::CLI`

`Misk::CLI` is the command-line interface's control hub, accessed via `$ctx->cli`:

```perl
my $cli     = $ctx->cli;
my $console = $cli->console;  # Misk::CLI::Console object
my $args    = $cli->args;     # Misk::CLI::Args object
my $gui     = $cli->gui;      # Misk::CLI::GUI object
```

The `$cli` object provides direct shortcut methods to the most frequently used subsystem operations:

```perl
$cli->header( chcp => 'utf8' );           # Console encoding setup
$cli->title("Data Cleanup");              # Terminal window title
$cli->clear();                            # Clear screen (cls)
$cli->say("Process started");             # STDOUT output (with newline)
$cli->print("Loading...");                # STDOUT output (without newline)
my $val = $cli->opt('date');              # Read parsed option
my %all = %{ $cli->opts };                # Get all options as a hash
my $ans = $cli->confirm("Are you sure?"); # Prompt user for confirmation
```

It also includes built-in JSON serialization methods:
- `$cli->json($data)`: Serializes data directly into a JSON string and prints it.
- `$cli->read_json()`: Slurps STDIN and decodes it as JSON.
- `$cli->opt_json($name)`: Decodes the value of the specified option as JSON.

---

## 5. Terminal and Console Driver: `Misk::CLI::Console`

`Misk::CLI::Console` manages OS-level terminal streams, character encodings, window properties, and screen control.

### 5.1 Code Page (chcp) and Character Encoding (UTF-8)

Especially on Windows command prompts (CMD and PowerShell), to prevent character corruption, the code page is automatically switched to `65001` (UTF-8) and the `:encoding(UTF-8)` layer is applied to Perl's `STDIN`, `STDOUT`, and `STDERR` streams.

```perl
# Defaults to UTF-8
$console->header();

# Explicitly specify a code page
$console->header( chcp => 'utf8' );   # Windows: chcp 65001 >nul
$console->header( chcp => '1254' );   # Windows: chcp 1254 >nul (Turkish ANSI)
$console->header( chcp => 'raw' );    # Binary stream
```

### 5.2 Window Title and Screen Clearing

```perl
# Changes the terminal window title
# Windows: title command | Linux/macOS: ANSI OSC escape sequence (\e]0;...\a)
$console->title("Catalog Sync - 45%");

# Clears the terminal screen and moves the cursor to the top
$console->clear();
# or shortcut:
$console->cls();
```

### 5.3 TTY and Interactivity Detection

Checks whether the script is running in an interactive user terminal or in a pipe, cron job, or test environment:

```perl
if ( $console->is_interactive() ) {
    # Clear screen or set title only in a real user terminal
    $console->title("Task");
}
else {
    # Avoid ANSI codes when redirected to a pipe or file
}
```

> **Important Note:** `Misk::CLI::Console` automatically suppresses ANSI and OSC escape sequences when the script is piped or running in a test environment.

### 5.4 Screen Dimensions

Dynamically detects the row and column dimensions of the current terminal window:

```perl
my ( $cols, $rows ) = $console->size();
my $width = $console->cols();  # Default: 80
```

### 5.5 Console Input and Output Operations

```perl
# Output
$console->print("Progress: ");
$console->say("Completed.");
$console->err("Critical warning!");

# Read a single line from user (trailing newline is automatically stripped)
my $name = $console->read_line("Please enter your name: ");

# Read a password (characters typed are hidden on the terminal)
my $password = $console->read_password("Password: ");

# Slurp all data from a pipe in one read
# e.g.: cat data.txt | perl script.pl
my $content = $console->read_all();
```

---

## 6. Command-Line Argument Parser: `Misk::CLI::Args`

`Misk::CLI::Args` parses, validates, and exposes command-line arguments (`@ARGV`).

### 6.1 Dual Syntax Support

Misk supports both industry-standard POSIX/GNU syntax and traditional `key=value` format **simultaneously**:

```bash
# 1. Standard GNU / POSIX Format:
perl script.pl --date=2026-10-10 --dry-run -v --limit=50

# 2. Traditional Key=Value Format:
perl script.pl date=2026-10-10 dry-run=1 limit=50

# 3. Hybrid Usage:
perl script.pl --date=2026-10-10 dry-run=1 -v
```

Behind the scenes, `Misk::CLI::Args` safely converts unprefixed `key=value` parameters into `--key=value` before passing them to `Getopt::Long`.

### 6.2 Quote-Preserving Parsing

Advanced CLI tools may receive JSON strings or space-separated expressions as parameters. `Misk::CLI::Args` uses `Text::ParseWords::quotewords` to parse quoted spaces and JSON structures intact:

```bash
perl script.pl --filter='category:books status:active' --data='{"price": 150, "stock": 10}'
```

### 6.3 Automatic Help and Usage Screens (`--help`, `--usage`)

Using the `options`, `description`, and `examples` arrays defined in `Misk::Apps::CLI->new(...)`, an automatic help screen is generated:

```bash
$ perl bin/recurring_billing.pl --help

Recurring Billing

Renews due subscriptions, processes failed payments and expired plans.

Usage: recurring_billing.pl [options]

Options:
  --date=STR       Target check date YYYY-MM-DD (default: today)
  -n, --dry-run    Simulate without making changes
  -v, --verbose    Print detailed output
  -h, --help       Show this help
  --usage          Show a short usage line

Examples:
  recurring_billing.pl --date=2026-01-01 --dry-run
  recurring_billing.pl date=2026-01-01 -v
```

When the user passes `--usage`, only a single-line syntax summary is printed:

```bash
$ perl bin/recurring_billing.pl --usage
Usage: recurring_billing.pl [options]
```

### 6.4 Option and Argument Access (`$ctx->options`, `$cli->opt`, `@args`)

Parsed command-line options and positional arguments can be accessed directly through the `Misk::Apps::CLI` object (`$ctx`) and `Misk::CLI` (`$cli`) methods:

```perl
# 1. Via $ctx->options hashref:
my $opt  = $ctx->options;
my $date = $opt->{date};
my $sim  = $opt->{'dry-run'};

# 2. Via $ctx->opt or $cli->opt method:
my $date = $ctx->opt('date');
my $sim2 = $cli->opt('dry-run');

# 3. Via $cli->opts / $ctx->{cli}->{opts}:
my $opts_hash = $cli->opts;
my $sim1      = $ctx->{cli}->{opts}->{'dry-run'};

# 4. Positional arguments (via $ctx->args or $cli->args->args):
my @cli_args   = $ctx->args;
my $first_file = $cli_args[0];
my @files      = $cli->args->args;
```

---

## 7. Terminal User Interface: `Misk::CLI::GUI`

`Misk::CLI::GUI` ensures console output is presented in a clean, consistent, and readable visual standard.

### 7.1 Page Header and Footer (`page_head`, `page_foot`)

```perl
$ctx->page_head("Customer Maintenance Console");
# ... processing code ...
$ctx->page_foot();
```

Sample output:
```text
============================================================
  Customer Maintenance Console
============================================================

------------------------------------------------------------
  done in 1.48s
```

### 7.2 Sections and Dividers (`section`, `hr`)

```perl
$ctx->section("Step 1: Database Integrity Check");
$gui->hr('-');      # 60-character horizontal line
$gui->hr('=', 40);  # Custom character and length line
```

Output:
```text
>>> Step 1: Database Integrity Check
------------------------------------------------------------
```

### 7.3 Key-Value Lists (`kv`)

Aligns key-value pairs cleanly based on the width of the longest key:

```perl
$gui->kv(
    "Target Table"  => "catalog_product",
    "Total Records" => "128,450",
    "Storage Size"  => "42.8 MB",
    "Index Status"  => "B-Tree Active",
);
```

Output:
```text
Target Table : catalog_product
Total Records: 128,450
Storage Size : 42.8 MB
Index Status : B-Tree Active
```

> **Tip:** You can pass a list (`@pairs`), an array reference (`\@pairs`), or a hash reference (`\%hash`) to `kv`. When a hash reference is passed, keys are sorted alphabetically.

### 7.4 ASCII Tables (`table`)

Accepts headers and row data; dynamically calculates each column's width based on data length and renders a bordered ASCII table:

```perl
my $headers = [ "File Name", "Record Count", "Size (KB)" ];
my $rows    = [
    [ "products.dat",    "10,420", "1,048" ],
    [ "categories.dat",  "150",    "32"    ],
    [ "brand_index.idx", "820",    "128"   ],
];

$gui->table( $headers, $rows );
```

Output:
```text
+-----------------+--------------+-----------+
| File Name       | Record Count | Size (KB) |
+-----------------+--------------+-----------+
| products.dat    | 10,420       | 1,048     |
| categories.dat  | 150          | 32        |
| brand_index.idx | 820          | 128       |
+-----------------+--------------+-----------+
```

### 7.5 Status Badges (`status_ok`, `status_warn`, `status_fail`, `status_info`)

```perl
$gui->status_ok("Database connection succeeded.");
$gui->status_info("2,400 records loaded into memory.");
$gui->status_warn("Some image files are missing.");
$gui->status_fail("Server did not respond (Timeout).");
```

Sample output:
```text
[OK]    Database connection succeeded.
[INFO]  2,400 records loaded into memory.
[WARN]  Some image files are missing.
[FAIL]  Server did not respond (Timeout).
```

### 7.6 Progress Bar (`progress`)

Updates the terminal line in place using `\r` to render a smooth progress bar during large loops:

```perl
my $total = 250;
for my $i ( 1 .. $total ) {
    # ... work ...
    $gui->progress( $i, $total, "Importing Products" );
    select( undef, undef, undef, 0.01 ); # simulation delay
}
```

Output:
```text
Importing Products: [===================>        ]  65% (163/250)
```
When the loop reaches `100%`, the cursor automatically advances to the next line.

### 7.7 Interactive User Input (`stdin`, `confirm`)

Used to prompt the user for dynamic values or confirmation before critical actions:

```perl
# 1. Text Input:
my $db_name = $gui->stdin("Enter database name", "eticaret_db");
# Displays: Enter database name [eticaret_db]: 

# 2. Yes/No Confirmation:
if ( $gui->confirm("All table data will be deleted. Continue?", 0) ) {
    $gui->status_warn("Clearing tables...");
}
else {
    $cli->say("Operation cancelled by user.");
}
```

`confirm` takes `1` (Yes) or `0` (No) as the default value. If the user presses `Enter` directly, the default is chosen; `e`, `y`, `1`, `evet`, `yes` return `1`, and anything else returns `0`.

---

## 8. JSON I/O and Pipeline Integration

In modern microservice and cloud architectures, CLI tools frequently read data from `stdin` and return JSON on `stdout`. Misk CLI provides high-speed JSON I/O support via `Misk::Util::JSON`.

### 8.1 Reading JSON from STDIN (`read_json`)

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title => 'Catalog Bulk Price Updater',
);
my $cli = $ctx->cli;
my $adb = $ctx->adb;

my $payload = $cli->read_json();
unless ($payload && ref $payload eq 'ARRAY') {
    $ctx->cli_error("Invalid JSON stream. Expected: [{id: 1, price: 99.9}]");
}

for my $item (@$payload) {
    $adb->update_id("catalog_product", $item->{id}, { price => $item->{price} });
}

$cli->json({ status => 'success', updated => scalar @$payload });
```

Running in a terminal pipeline:
```bash
cat new_prices.json | perl bin/update_prices.pl | jq .
```

### 8.2 Parsing JSON from an Option (`opt_json`)

```perl
# Invocation: perl script.pl --data='{"status": 2, "notify": true}'
my $data = $cli->opt_json('data');
if ($data->{notify}) {
    # send notification...
}
```

---

## 9. Security, Authentication, and Environment Isolation

Triggering CLI scripts by unauthorized users or through web browsers creates a serious security vulnerability. `Misk::Apps::CLI` provides a three-stage built-in security barrier:

### 9.1 Web Environment Guard

When a CLI script is invoked inside a web server environment such as CGI or mod_perl, environment variables (`GATEWAY_INTERFACE`, `HTTP_HOST`, `SERVER_NAME`) are automatically detected and the process is terminated immediately:

```text
ERROR: CLI script executed from web environment. Blocked.
```

### 9.2 Token Protection (`token => 1`)

A token can be required for automation servers or cron jobs:

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title => 'Critical System Task',
    auth  => { token => 1, min_auth => 5 },
);
```

When this guard is active, execution is verified through the following mechanisms:

1. **File-Based Ticket Mechanism (`Misk::Service::Token` - Recommended):**
   `cli_{hex}.tok` ticket files generated by `$ctx->service->token` under `.amberdb/token/` are verified:
   ```bash
   perl script.pl --token=cli_7f3a9c2e01b4...
   # or via environment variable (hidden from process list):
   CLI_TOKEN=cli_7f3a9c2e01b4... perl script.pl
   ```
   When the ticket is verified, the user's identity (`user`) and authority level (`authority`) are loaded automatically. If `min_auth` is defined, the authority level is also checked.

2. **Static Configuration Token:**
   A static `token` value defined in `config/cli.json` is verified using constant-time string comparison (`_same_string`) to prevent timing attacks.

> **Security Tip:** On Linux/UNIX systems, `ps aux` exposes process arguments, so passing secret tokens via the `CLI_TOKEN` environment variable is recommended instead of `--token=...`.

### 9.3 User Password and Authority Level (`require_user => 1`)

Username and password authentication can be required for critical admin-level operations:

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title => 'Database Reset Tool',
    auth  => {
        require_user => 1,
        min_auth     => 9,  # Minimum super-admin authority level
    },
);
```

Invocation:
```bash
perl script.pl --user=admin --pass=SecretPass123
```

The system verifies the password in the `user_account` table via `$ctx->auth->authenticate_user($user, $pass)` through `Misk::DB::AmberDB::Auth`, and checks the user's authority level (`auth >= min_auth`). On success, it populates `$ctx->{admin}` fields (`user`, `name`, `authority`).

---

## 10. Example Usage Scenarios

### Scenario 1: Recurring Background Task (Cron / Batch)

Parameter validation, simulation (`dry-run`) support, and status reporting for periodic cron or scheduled automation jobs:

```perl
#!/usr/bin/env perl
use FindBin qw($Bin);

use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );

use Misk::Pragma;
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Recurring Subscription Billing',
    description => 'Renews due periodic subscriptions and processes charges.',
    options     => [
        'date=s'    => 'Target date to check (YYYY-MM-DD, default: today)',
        'dry-run|n' => 'Simulate without charging',
        'verbose|v' => 'Print detailed operation log',
    ],
    examples    => [
        '--date=2026-10-15 --dry-run',
        'date=2026-10-15 -v',
    ],
);

my $cli = $ctx->cli;
my $gui = $ctx->gui;
my $opt = $ctx->options;
my $run = $ctx->run;

$ctx->header();
$ctx->page_head();

my $d           = $ctx->date;
my $today       = sprintf( '%04d-%02d-%02d', $d->{year}, $d->{month}, $d->{day} );
my $target_date = $opt->{date} // $today;
my $is_dry      = $opt->{'dry-run'} ? 1 : 0;

$ctx->section("Starting Billing Cycle" . ( $is_dry ? " [SIMULATION]" : "" ));

# Load business logic module
my $Billing = $run->use_module("Software::Script::RecurringBilling", $ctx);
$ctx->cli_error("Failed to load billing module!") unless $Billing;

my $stats = $Billing->process_due_subscriptions(
    date    => $target_date,
    dry_run => $is_dry,
);

$cli->say();
$gui->kv(
    "Target Date"          => $target_date,
    "Checked Subscriptions" => $stats->{total_checked},
    "Successful Renewals"  => $stats->{renewed},
    "Failed Charges"       => $stats->{failed},
    "Expired"              => $stats->{expired},
);

if ( $opt->{verbose} && @{ $stats->{logs} // [] } ) {
    $ctx->section("Detailed Operation Log");
    for my $item ( @{ $stats->{logs} } ) {
        $cli->say( sprintf( " - [#%d] Customer: %-20s Status: %s", $item->{id}, $item->{customer}, $item->{status} ) );
    }
}

if ( $stats->{failed} > 0 ) {
    $gui->status_warn("$stats->{failed} charges failed. Notification emails queued.");
}
else {
    $gui->status_ok("All due subscriptions renewed successfully.");
}

$ctx->page_foot();
```

---

### Scenario 2: Interactive Setup and Maintenance Wizard

A maintenance tool that takes dynamic user input, requests confirmation, and displays progress with a progress bar:

```perl
#!/usr/bin/env perl
use FindBin qw($Bin);

use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );

use Misk::Pragma;
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Database Maintenance and Re-Indexing Wizard',
    description => 'Interactive RAM-Disk and B-Tree indexing tool.',
);

my $cli = $ctx->cli;
my $gui = $ctx->gui;
my $adb = $ctx->adb;

$ctx->header();
$ctx->page_head();

$ctx->section("Current Status Analysis");
my @tables = qw(catalog_product member orders sales_invoice);
my @status_rows;

for my $t (@tables) {
    my $c = $adb->table_count($t) // 0;
    push @status_rows, [ $t, $c, ( $c > 0 ? "Ready" : "Empty" ) ];
}
$gui->table( [ "Table Name", "Record Count", "Status" ], \@status_rows );

# Ask user for target table
my $target = $gui->stdin("Which table should be re-indexed?", "catalog_product");

unless ( grep { $_ eq $target } @tables ) {
    $ctx->cli_error("Invalid table name specified: $target");
}

if ( $gui->confirm("Table '$target' will be indexed. Do you confirm?", 1) ) {
    $ctx->section("Indexing Operation");
    my $total = $adb->table_count($target);
    for my $i ( 1 .. $total ) {
        # indexing steps...
        $gui->progress( $i, $total, "Building Index" ) if $i % 10 == 0 || $i == $total;
    }
    $gui->status_ok("All inverted indexes for '$target' have been updated.");
}
else {
    $cli->say("Operation stopped by user.");
}

$ctx->page_foot();
```

---

### Scenario 3: Domain CLI Controller (`{Domain}::Controller::CLI*`) and `misk exec`

In Misk, CLI is **not forced to imitate the Web**: it does not need `Router`, `$web`, `page_head`, or `page_foot`. The goal is to let terminal scripts and cron jobs access both the Misk object tree (`$ctx->auth`, `$ctx->sess`, `$ctx->msg`, `$ctx->log`, `$ctx->util->json`) and the domain layer tree (`inside()` / `outside()`) **without knowing how tables or internal records are stored**.

Two natural patterns are supported side by side:
1. **Standalone script (`bin/*.pl`):** Pass `domain => 'catalog'` and call `$cli->controller->method()` directly.
2. **Central runner (`bin/misk exec`):** Instead of maintaining a separate `bin/cli.pl` in every project, run `perl bin/misk exec --dom=... --op=...`.

#### Step 1 — Domain CLI Controller (`lib/Catalog/Controller/CLICatalog.pm`)

Follows the exact same naming convention as `SiteCatalog`, `AdminCatalog`, and `APICatalog`. Because `Misk::Core::Domain::inside()` inspects the caller package name, `inside('model/...')` and `inside('infra/...')` work natively inside this class, while public actions of other domains are called via `outside('domain/action')`.

```perl
package Catalog::Controller::CLICatalog;

use Misk::Pragma;
use Misk::Apps;

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

# Example 1: Intra-domain model + outbound infra adapter + message buffer
sub sync {
    my ( $self, $limit ) = @_;
    my $ctx     = $self->{ctx} // Misk::Apps->instance();
    my $Product = $ctx->domain->inside('model/product');
    my $Webbot  = $ctx->domain->inside('infra/webbot');

    $limit //= $ctx->opt('limit') // 100;

    if ( $limit <= 0 ) {
        $ctx->msg->error('Limit must be a positive number.');
        return 0;
    }

    my $count = $Product->count_active();
    $ctx->cli->say("Active products: $count (limit: $limit, webbot: " . ref($Webbot) . ")");
    $ctx->msg->success('Synchronization complete.');
    return 1;
}

# Example 2: Calling another domain's public Action layer (outside)
sub notify_member {
    my ( $self, $member_id, $subject ) = @_;
    my $ctx  = $self->{ctx} // Misk::Apps->instance();
    my $Comm = $ctx->domain->outside('member/communication');

    # Same Auth permission guard works in CLI too
    $ctx->auth->permission( 7, 'cli' );

    return $Comm->send_notice( $member_id, $subject );
}

1;
```

> **Note:** To override the controller suffix, declare `controller => { cli => { custom => 'Custom' } }` inside the domain's `Manifest.pm`. `$cli->controller('custom')` or `--mod=custom` will then load `Catalog::Controller::CLICustom`.

#### Step 2 — Calling from a Standalone Script (`bin/catalog_sync.pl`)

```perl
#!/usr/bin/env perl
use FindBin qw($Bin);
use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );

use Misk::Pragma;
use Misk::Apps::CLI;

my $cli = Misk::Apps::CLI->new(
    domain   => 'catalog',
    options  => [ 'limit|l=i' => 'Maximum records to process' ],
    defaults => { limit => 100 },
);

my $ok = $cli->controller->sync( $cli->opt('limit') );
if ( !$ok || $cli->msg->has_error ) {
    print STDERR "ERROR: " . $cli->msg->text( 'error', "\n" ) . "\n";
    $cli->run->do_exit( undef, 1 );
}

$cli->run->do_exit( undef, 0 );
```

#### Step 3 — Calling via the Central `misk exec` Command

Run domain CLI actions directly through the framework tool with no per-project `bin/cli.pl` boilerplate:

```bash
# Basic usage (from project root)
perl bin/misk exec --dom=catalog --op=sync --root=.

# Custom controller suffix (--mod) and positional arguments
perl bin/misk exec --dom=catalog --mod=custom --op=rebuild --root=/var/www/app 2026

# With optional authentication and CLI session
perl bin/misk exec --dom=catalog --op=notify_member --root=. --user=alice --pass=Secret123! --session 42 "Notice"
```

`misk exec` behavior:
- Loads `<root>/lib/init.pl` (if present) or `<root>/lib` and calls `Misk::Core->boot( http_mode => 'cli', ... )` so domain discovery works from any working directory.
- Exits with code `2` and prints usage if `--dom` or `--op` is missing.
- Prints errors to `STDERR` and exits with code `1` on exceptions or when `$cli->msg->has_error` is true; exits `0` on success.

---

## 11. Coding Standards and Best Practices

In accordance with `General_Rules.md` and Misk Framework development standards:

1. **Use `$cli->say` or `$gui` Instead of `print`:**
   Use `$cli->say()`, `$cli->print()`, or `$gui->*` methods instead of calling Perl's built-in `print` directly. This preserves UTF-8 encoding layers and prevents wide-character warnings.

2. **Module Path (`@INC`) Resolution:**
   Prepend the `$Bin`-based `lib/` path at the top of CLI scripts (`Misk::Apps::CLI` auto-bootstraps the framework core):
   ```perl
   use FindBin qw($Bin);
   use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );
   ```

3. **Proper Process Exit Codes and Lifecycle:**
   Always use `$run->do_exit()` instead of Perl's native `exit` so that database locks (`flock`), log buffers, and resource cleanup complete safely:
   - Success exit: `$run->do_exit(undef, 0)`
   - General error: `$ctx->cli_error($msg, 1)`
   - Syntax or missing argument error: `$ctx->cli_usage($msg, 2)`
   - Unauthorized access: `$ctx->cli_error($msg, 3)`

4. **TTY Awareness (Pipeline Compatibility):**
   When output is piped (`|`) to another program, terminal title (`$console->title`) and screen-clear (`$console->clear`) codes must not corrupt the stream. `Misk::CLI::Console` handles this automatically via `is_interactive()`.

5. **Use `Misk::Util::JSON` for JSON Operations:**
   Prefer Misk's built-in `$cli->json()`, `$cli->read_json()`, or `Misk::Util::JSON` over raw libraries for JSON serialization.

---

## 12. Quick Reference and Method Cheat Sheet

### `Misk::Apps::CLI` (OOP Accessors and Methods)

| Method | Type / Parameter | Description |
|---|---|---|
| `new(%opts)` | Constructor | Initializes CLI context and parses arguments |
| `cli()` | Accessor | Returns `Misk::CLI` object |
| `gui()` | Accessor | Returns `Misk::CLI::GUI` object |
| `options()` | Accessor | Returns all parsed options as a hashref |
| `opt($name)` | Accessor | Returns the value of the specified option |
| `args()` | Accessor | Returns the list of remaining positional arguments |
| `controller([$dom [, $mod]])` | Method | Loads and returns `{Domain}::Controller::CLI*` |
| `header(%opts)` | Method | Configures code page and stream encoding |
| `page_head([$title])` | Method | Prints the top header banner (only once) |
| `page_foot()` | Method | Prints the elapsed-time footer (only once) |
| `section($title)` | Method | Prints `>>> Title` step indicator |
| `cli_usage($msg, [$code])` | Method | Prints error + usage and exits (exit code: 2) |
| `cli_error($msg, [$code])` | Method | Prints error and exits (exit code: 1) |
| `authenticate(%opts)` | Method | Web, token, and user security check |

### `Misk::CLI`

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `header(%opts)` | `chcp => 'utf8'\|'1254'` | `$self` | Configures code page and encoding |
| `title($str)` | `$text` | `1` | Changes window title |
| `clear()` / `cls()` | - | `1` | Clears the screen |
| `say(@args)` | `@strings` | `1` | Prints to screen with trailing newline |
| `print(@args)` | `@strings` | `1` | Prints to screen |
| `opt($name)` / `param($name)` | `$option_name` | Scalar / Array | Returns parsed option value |
| `opts()` / `all_parameters()` / `params()` | - | Hashref | Returns all options as a hash |
| `args()` | - | `Misk::CLI::Args` | Returns argument parser object (use `$ctx->args` or `$cli->args->args` for positional args) |
| `stdin` / `confirm` / `kv` / `table` | Delegates to `Misk::CLI::GUI` | - | Convenience shortcuts; actual implementation is in `Misk::CLI::GUI` |
| `json($data, [@opts])` | `$ref` | JSON string | Prints data as JSON |
| `read_json()` | - | Reference | Reads and decodes JSON from STDIN |
| `opt_json($name)` (`param_json`) | `$option_name` | Reference | Decodes an option value as JSON |

### `Misk::CLI::Console`

| Method | Description |
|---|---|
| `is_interactive()` / `is_tty()` | Returns whether the terminal is an interactive user session vs. pipe/cron (`1` / `0`) |
| `size()` | Returns `($cols, $rows)` terminal dimensions |
| `cols()` | Returns column width (default: 80) |
| `read_line([$prompt])` | Reads a single line from STDIN (newline stripped) |
| `read_all()` | Slurps all data from STDIN in one read |
| `read_password([$prompt])` | Reads a password from the terminal with input hidden |

### `Misk::CLI::GUI`

| Method | Description |
|---|---|
| `page_head([$title])` / `page_foot()` / `section($title)` | Prints header frame, duration footer, and section heading |
| `stdin($prompt, [$def])` / `confirm($prompt, [$def])` | Prompts for interactive text input and Yes/No confirmation |
| `kv(@pairs \| \@pairs \| \%hash)` / `table($heads, $rows)` | Prints aligned key-value list and ASCII table |
| `status_ok($msg)` | Prints `[OK]    ...` status message |
| `status_warn($msg)` | Prints `[WARN]  ...` status message |
| `status_fail($msg)` | Prints `[FAIL]  ...` status message |
| `status_info($msg)` | Prints `[INFO]  ...` status message |
| `progress($curr, $max, [$prefix])` | Displays `Progress: [===>   ] 50%` bar |
| `hr([$char, $length])` | Draws a horizontal divider line |

### Framework Command: `bin/misk`

Commands: `server`, `daemon`, `worker`, `exec`, `version`, `info`, `check`, `help` (defaults to `help` if no command is given).

```bash
perl bin/misk server app.psgi -p 5000             # HTTP/1.1 PSGI application server (see Server guide)
perl bin/misk exec --dom=catalog --op=sync --root=.  # Runs a {Domain}::Controller::CLI* action
perl bin/misk version                             # Shows Misk and Perl versions
perl bin/misk info                                # Framework path and version
perl bin/misk check                               # Verifies all Misk modules can be loaded
perl bin/misk help                                # Help screen

perl bin/misk daemon run    --root=/var/www/app   # Starts multi-worker supervisor in the foreground
perl bin/misk daemon status --root=/var/www/app   # Returns running daemon and worker status as JSON
perl bin/misk daemon reload --root=/var/www/app   # Reloads worker list by updating daemon.epoch
perl bin/misk daemon stop   --root=/var/www/app   # Gracefully stops daemon and child workers

perl bin/misk worker list   --root=/var/www/app   # Lists registered workers in workers.json
perl bin/misk worker run --name=mail --root=/var/www/app  # Runs a single isolated worker loop
```

Common `daemon` / `worker` options: `--root`, `--dbase-dir`, `--lock-dir`, `--daemon-dir`, `--max-ticks`, `--poll-interval`, `--idle-timeout`. `worker run` also accepts `--name` (required), `--type`, `--queue`, and `--epoch-file`. If no `daemon` subcommand is given, `status` is assumed; if no `worker` subcommand is given, `run` is assumed.
