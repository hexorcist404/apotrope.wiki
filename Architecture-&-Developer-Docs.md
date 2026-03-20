# Architecture & Developer Docs

This page explains how WinPosture is structured internally — the data flow, module system, and key design decisions. If you want to understand the codebase, add a new check, or debug an issue, start here.

---

## High-Level Data Flow

The entire scan follows a straightforward pipeline:

```
CLI (cli.py)
  → parses arguments, loads profile, detects admin status
  → creates Scanner + Reporter

Scanner (scanner.py)
  → discovers check modules in checks/
  → runs each module's run() function
  → collects list[CheckResult]
  → applies CIS references (cis_map.py)
  → applies profile transforms (disabled checks, severity overrides)
  → calculates score (scoring.py)
  → returns AuditReport

Reporter (reporter.py)
  → receives AuditReport
  → renders terminal output (Rich) with progress bar
  → optionally generates HTML (Jinja2 template)
  → optionally generates JSON (dataclass serialization)

Compare (compare.py) — optional
  → loads a saved baseline JSON
  → diffs it against the current AuditReport
  → produces a ScanDiff with resolved/new/worsened findings
```

The key insight is that check modules are completely independent of each other and of the output format. A check module's only job is to query the system and return a list of `CheckResult` dataclasses. Everything upstream (discovery, orchestration, error handling) and downstream (scoring, formatting, comparison) is handled by other components.

---

## Project Structure

```
winposture/
├── src/winposture/
│   ├── __init__.py          # Package init, __version__
│   ├── __main__.py          # Entry point: python -m winposture
│   ├── cli.py               # Argument parsing, main() orchestration
│   ├── scanner.py           # Module discovery, run orchestration, error handling
│   ├── reporter.py          # Terminal (Rich), HTML (Jinja2), and JSON output
│   ├── scoring.py           # Score calculation, grade assignment
│   ├── models.py            # CheckResult, AuditReport, Status, Severity enums
│   ├── utils.py             # PowerShell runner, registry reader, WMI helper, is_admin()
│   ├── exceptions.py        # WinPostureError base exception
│   ├── compare.py           # Baseline save/load and scan diffing
│   ├── profile.py           # TOML profile loading and parsing
│   ├── cis_map.py           # CIS Benchmark control ID lookup by check name
│   └── checks/              # One file per check category
│       ├── __init__.py      # MODULES registry for PyInstaller compatibility
│       ├── accounts.py      # Local users, admins, password policy
│       ├── antivirus.py     # Defender / AV status
│       ├── encryption.py    # BitLocker (requires admin)
│       ├── firewall.py      # Windows Firewall profiles
│       ├── misc.py          # AutoPlay, WinRM, Spectre, audit policy, screen lock
│       ├── network.py       # Listening ports, LLMNR, NetBIOS, IPv6
│       ├── os_info.py       # OS version, EOL status, uptime, Secure Boot, TPM
│       ├── powershell.py    # Execution policy, logging, CLM, PSv2
│       ├── rdp.py           # RDP status, NLA, port
│       ├── services.py      # Risky services, unquoted paths
│       ├── smb.py           # SMBv1, signing, encryption (requires admin)
│       ├── startup.py       # Startup programs, scheduled tasks
│       ├── uac.py           # UAC configuration
│       └── updates.py       # Windows Update status, pending updates
├── templates/
│   └── report.html.j2      # Jinja2 HTML report template
├── tests/                   # 511 tests across 20 files
├── assets/
│   ├── icon.ico             # Shield icon for the .exe
│   └── screenshots/         # Terminal output screenshots for README
├── pyproject.toml           # PEP 621 project metadata
├── build.py                 # PyInstaller build script
├── CLAUDE.md                # Claude Code project context
├── CHANGELOG.md
├── SECURITY.md
├── LICENSE                  # MIT
└── README.md
```

---

## Core Data Models (`models.py`)

Everything flows through two dataclasses and two enums.

### Status Enum

Represents the outcome of a single check:

| Value | Meaning |
|-------|---------|
| `PASS` | Check passed — configuration is as expected |
| `FAIL` | Check failed — a security issue was found |
| `WARN` | Check produced a warning — not ideal but not critically wrong |
| `INFO` | Informational — inventory data, no pass/fail judgment |
| `ERROR` | Check could not complete — access denied, timeout, missing cmdlet |

### Severity Enum

Represents the risk level if the check fails:

| Value | Meaning |
|-------|---------|
| `CRITICAL` | Immediate risk — actively exploitable or widely targeted |
| `HIGH` | Significant risk — should be addressed promptly |
| `MEDIUM` | Moderate risk — should be addressed in normal hardening |
| `LOW` | Minor risk — good practice but low impact |
| `INFO` | No risk judgment — purely informational |

### CheckResult

The atomic unit of scan output. Every check module returns a list of these:

```python
@dataclass
class CheckResult:
    category: str          # e.g., "Firewall", "Encryption"
    check_name: str        # e.g., "Firewall — Domain Profile Enabled"
    status: Status         # PASS, FAIL, WARN, INFO, ERROR
    severity: Severity     # CRITICAL, HIGH, MEDIUM, LOW, INFO
    description: str       # What this check verifies
    details: str           # What was actually found on the system
    remediation: str       # How to fix it (empty string for PASS)
    check_duration: float  # Seconds the parent module took (set by scanner)
    cis_reference: str     # CIS Benchmark control ID (set by scanner)
```

### AuditReport

The top-level container for a complete scan:

```python
@dataclass
class AuditReport:
    hostname: str
    os_version: str
    scan_timestamp: datetime
    scan_duration: float
    results: list[CheckResult]
    score: int
    is_admin: bool
```

Includes convenience methods: `by_status()`, `by_category()`, and properties for `fail_count`, `warn_count`, `pass_count`, `error_count`.

---

## The Check Module Contract

Every file in `checks/` follows the same contract. The scanner auto-discovers modules — no registration is required beyond adding the module name to the `MODULES` list in `checks/__init__.py` (needed only for PyInstaller compatibility).

### Required exports

| Export | Type | Purpose |
|--------|------|---------|
| `CATEGORY` | `str` | Logical grouping name displayed in reports |
| `run()` | `-> list[CheckResult]` | Performs the checks and returns results |

### Optional exports

| Export | Type | Purpose |
|--------|------|---------|
| `REQUIRES_ADMIN` | `bool` | If `True`, the scanner skips this module when not elevated and records an INFO result instead |
| `configure(thresholds: dict)` | function | Called by the scanner when a profile with `[thresholds]` is active. Allows the module to adjust its own parameters (e.g., update age limits) |

### Module pattern

Every check module follows this general shape:

```python
from winposture.models import CheckResult, Severity, Status
from winposture.utils import run_powershell_json

CATEGORY = "MyCategory"
# REQUIRES_ADMIN = True  # uncomment if elevation is needed

def run() -> list[CheckResult]:
    try:
        data = run_powershell_json("some PowerShell command")
    except WinPostureError as exc:
        return [CheckResult(
            category=CATEGORY,
            check_name="My Check",
            status=Status.ERROR,
            severity=Severity.HIGH,
            description="What this checks.",
            details=str(exc),
            remediation="Run with --log-level DEBUG for more detail.",
        )]

    results = []
    # ... analyze data, append CheckResult objects ...
    return results
```

The critical rule: **a check module must never crash**. All exceptions should be caught and returned as `Status.ERROR` results. The scanner also wraps each module in a try/except as a safety net, but modules should handle their own errors gracefully.

---

## Utility Layer (`utils.py`)

All system interaction goes through `utils.py`. Check modules never call `subprocess.run` directly — they use these helpers instead. This centralized approach makes the entire codebase testable: tests mock `subprocess.run` in one place, and all check modules inherit the mock automatically.

### Key functions

**`run_powershell(command, timeout=30) -> str`** — Runs a PowerShell command and returns stdout. Raises `WinPostureError` on non-zero exit, timeout, or if `powershell.exe` isn't found.

**`run_powershell_json(command, timeout=30) -> dict | list`** — Runs a command whose output is JSON (the command must pipe through `ConvertTo-Json`), parses it, and returns the parsed Python object.

**`read_registry(hive, path, value_name) -> str | int | None`** — Reads a single registry value via PowerShell's `Get-ItemProperty`. Returns `None` if the key or value doesn't exist.

**`get_wmi_object(wmi_class, namespace, properties) -> list[dict]`** — Queries WMI via `Get-CimInstance` and returns a list of dicts. Returns an empty list on any error.

**`is_admin() -> bool`** — Checks for administrator privileges via `ctypes.windll.shell32.IsUserAnAdmin()`.

**`ps_bool(command) -> bool`** — Convenience wrapper that runs a command and parses a `True`/`False` string result.

All PowerShell commands are invoked with `-NonInteractive -NoProfile -ExecutionPolicy Bypass` to ensure consistent behavior regardless of the user's PowerShell configuration.

---

## Scanner Internals (`scanner.py`)

### Module discovery

On normal Python installs, the scanner uses `pkgutil.iter_modules` to find all non-underscore modules in the `checks/` package. Inside a PyInstaller `--onefile` bundle, `pkgutil` can't traverse the frozen archive, so the scanner falls back to the explicit `MODULES` list in `checks/__init__.py`.

### Run lifecycle

1. Discover modules (apply category filter if `--category` was used)
2. For each module:
   - If `REQUIRES_ADMIN` and not admin → return INFO result, skip
   - If profile has thresholds and module has `configure()` → call it
   - Call `module.run()` inside try/except
   - On success → record `check_duration` on each result
   - On exception → return synthetic ERROR result
3. Apply CIS references from `cis_map.py`
4. Apply profile transforms (remove disabled checks, apply severity overrides)
5. Calculate score
6. Build and return `AuditReport`

### CIS reference application

`cis_map.py` maintains a prefix-matching dictionary. A check named "BitLocker — C:" matches the prefix "BitLocker" and gets the reference "CIS 18.9.11.1.1". This handles dynamically-named checks (like per-drive BitLocker results) with a single map entry.

---

## Reporter Internals (`reporter.py`)

The reporter handles three output modes, all from the same `AuditReport`:

### Terminal output (Rich)

- Animated progress bar during the scan (module name, count, elapsed time, ETA)
- Score panel with colored grade and bar visualization
- Per-category panels with pass/fail icons and inline details
- Top Issues panel highlighting the highest-severity findings with remediation
- Footer with scan duration, saved file paths, and admin/error warnings
- Falls back to plain text if Rich isn't installed

The terminal output automatically detects whether the console supports Unicode. If it does (any modern terminal), it uses characters like ✓, ✗, █, ░. On legacy `cmd.exe` with CP1252 encoding, it falls back to ASCII equivalents (+, x, =, -).

### HTML report (Jinja2)

Built from `templates/report.html.j2`. The reporter constructs a context dict with pre-sorted results, category scores, top findings, and an auto-generated executive summary paragraph, then passes it to Jinja2. The template handles the CSS conic-gradient score gauge, collapsible category sections, and print media queries.

When running inside a PyInstaller bundle, the template is located via `sys._MEIPASS` (PyInstaller's temporary extraction directory).

### JSON report

A straightforward `dataclasses.asdict()` serialization with a custom default handler for `datetime`, `Status`, and `Severity` objects. The same format is used for baseline save/load.

---

## Comparison Engine (`compare.py`)

Baselines and comparisons work by matching checks on the tuple `(category, check_name)`. The diff categorizes every check into one of four buckets:

| Bucket | Baseline Status | Current Status |
|--------|----------------|----------------|
| Resolved | FAIL or WARN | PASS or INFO |
| New | not present | FAIL or WARN |
| Worsened | PASS or INFO | FAIL or WARN |
| Unchanged (bad) | FAIL or WARN | FAIL or WARN |

Checks that were PASS in both scans are counted but not listed individually.

---

## Profile System (`profile.py`)

Profiles are loaded from TOML files using `tomllib` (Python 3.11+) or the `tomli` backport. The `Profile` dataclass holds:

- `disabled_checks` — list of exact `check_name` strings to remove from results
- `severity_overrides` — dict mapping `check_name` to a new severity string
- `thresholds` — dict of numeric values passed to modules via `configure()`

Profile transforms are applied *after* all checks have run and CIS references have been assigned, but *before* the score is calculated. This means disabled checks don't affect the score at all.

---

## Testing Strategy

All 511 tests run on any OS (Linux, macOS, Windows) by mocking `subprocess.run` in `conftest.py`. Tests never actually call PowerShell — they inject realistic PowerShell output strings and verify that check modules parse them correctly.

Test files mirror the source structure:

| Test File | What It Tests |
|-----------|---------------|
| `test_checks/test_firewall.py` | Firewall check module logic |
| `test_checks/test_accounts.py` | Account and password policy checks |
| ... (one per check module) | ... |
| `test_scoring.py` | Score calculation and grade assignment |
| `test_scanner.py` | Module discovery, admin skipping, error handling |
| `test_reporter.py` | Terminal and HTML output generation |
| `test_cli.py` | Argument parsing and main() flow |
| `test_compare.py` | Baseline loading and scan diffing |
| `test_profile.py` | TOML parsing and profile application |
| `test_scenarios.py` | End-to-end integration scenarios |
| `test_utils.py` | PowerShell runner, registry reader, WMI helper |

Run the full suite:

```bash
pytest tests/ -q
```

Run with coverage:

```bash
pytest tests/ --cov=src/winposture --cov-report=term-missing
```
