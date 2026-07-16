# Usage Guide

This page covers every CLI flag, common workflows, custom profiles, and baseline comparisons.

---

## Command Syntax

```
apotrope [OPTIONS]
```

All options are optional. Running `apotrope` with no arguments performs a full audit and displays the results in the terminal.

---

## CLI Flags Reference

| Flag | Argument | Description |
|------|----------|-------------|
| `--html` | `FILE` | Save a self-contained HTML report to the specified path |
| `--json` | `FILE` | Save a JSON report to the specified path |
| `--exec-report` | `FILE` | Save a plain-English "Security Posture Assessment" executive report (print-first HTML for decision-makers). The technical `--html` report links to it. |
| `--baseline` | `FILE` | Save the current scan as a JSON baseline for future comparisons |
| `--compare` | `FILE` | Compare the current scan against a previously saved baseline |
| `--profile` | `FILE` | Load a custom check profile from a TOML file |
| `--category` | `CATS` | Comma-separated list of categories to audit (e.g. `firewall,encryption`) |
| `--dry-run` | — | List check modules that would run without executing them |
| `--fix` | — | *Deprecated (0.1.7+).* No-op kept for script compatibility — fixes are shown by default |
| `--verbose` | — | Show detailed output for every check, including passes |
| `--no-color` | — | Disable Rich color formatting (useful for piping or CI) |
| `--log-level` | `LEVEL` | Internal logging verbosity: `DEBUG`, `INFO`, `WARNING` (default), `ERROR` |
| `--version` | — | Print version and exit |
| `-h` / `--help` | — | Show help message and exit |

---

## Common Workflows

### Full audit with terminal output only

```bash
apotrope
```

### Save an HTML report for a client

```bash
apotrope --html "C:\Reports\client-name-2026-03-20.html"
```

Open the HTML file in any browser. It's fully self-contained (no external CSS or JavaScript dependencies) and print-friendly.

### Save JSON for automation or SIEM ingestion

```bash
apotrope --json report.json
```

The JSON includes every `CheckResult` field: category, check name, status, severity, description, details, remediation text, the ready-to-paste PowerShell `command`, check duration, and CIS Benchmark reference.

### Copy-paste-ready fixes (shown by default)

```bash
apotrope
```

Every category with failing or warning checks gets its own box listing each finding, a plain-English fix, and the exact PowerShell command on its own line(s) — select and paste straight into an elevated PowerShell. No flag is needed; this triage view is the default terminal output. `--verbose` shows the same boxes for every category and check, passing ones included. The same command text appears in the HTML report (with a copy button) and in the JSON `command` field.

> **Note:** `--fix` is retired as of 0.1.7 and kept only as a hidden no-op so existing scripts don't error — remediation is shown by default now.

### Audit only specific categories

```bash
apotrope --category firewall,patching,encryption
```

Category names are case-insensitive. See the [Check Reference](Check-Reference) for all category names.

### Full detail mode

```bash
apotrope --verbose
```

In default mode, Apotrope shows a compact summary — pass/fail icons with one-line details for failures. Verbose mode expands every check to show severity, full details, and remediation steps, including checks that passed.

### Script-friendly mode (no color, exit codes)

```bash
apotrope --no-color --log-level ERROR
echo Exit code: %ERRORLEVEL%
```

Exit code `0` means the score is 70 or above (passing). Exit code `1` means the score is below 70. Exit code `2` means a fatal error occurred during the scan.

### Preview which checks would run

```bash
apotrope --dry-run
```

Lists module names and count without executing anything. Useful for verifying category filters or profile configurations.

---

## Baseline Comparisons

Baselines let you track remediation progress over time. The workflow is: scan once, save the baseline, fix issues, scan again, compare.

### Step 1 — Save a baseline

```bash
apotrope --baseline baseline.json
```

This runs a normal scan and saves the full results as a JSON file.

### Step 2 — Remediate findings

Fix the issues identified in the first scan.

### Step 3 — Compare

```bash
apotrope --compare baseline.json
```

This runs a new scan and then diffs it against the saved baseline. The output categorizes findings as:

| Category | Meaning |
|----------|---------|
| **Resolved** | Was FAIL/WARN in the baseline, now PASS/INFO — you fixed it |
| **New** | FAIL/WARN in the current scan that wasn't in the baseline |
| **Worsened** | Was PASS/INFO in the baseline, now FAIL/WARN — regression |
| **Ongoing** | FAIL/WARN in both scans — still unresolved |

The score delta is also shown (e.g., `Score: 62 → 78  (+16)`).

You can combine `--compare` with `--html` or `--json` to also save the current scan's report.

---

## Custom Profiles

Profiles let you customize Apotrope's behavior without editing source code. This is especially useful for MSP teams who want consistent audit configurations across clients.

### Profile search order

Apotrope looks for profiles in this order:

1. Path supplied by `--profile` flag
2. `apotrope.toml` in the current working directory
3. `~/.apotrope.toml` in the user's home directory

If no profile is found, defaults are used.

### Example `apotrope.toml`

```toml
[profile]
name = "MSP-Baseline"

[disabled_checks]
# Skip checks that aren't relevant for this environment
checks = [
    "SMBv1 Disabled",
    "Firewall — Public Default Inbound Action",
]

[severity_overrides]
# Downgrade checks that are noisy but low risk here
"Defender Tamper Protection" = "LOW"

[thresholds]
# Allow 45 days between updates before warning (default is 30)
max_update_age_warn = 45
max_update_age_fail = 90
```

### Profile sections

**`[profile]`** — Optional metadata. The `name` field appears in logs.

**`[disabled_checks]`** — A `checks` list of exact `check_name` strings to exclude entirely from the scan. Disabled checks do not appear in results and do not affect the score.

**`[severity_overrides]`** — Map of `check_name` → new severity string (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`). This changes how much a failed check deducts from the score without removing the check.

**`[thresholds]`** — Numeric threshold overrides passed to check modules that support them. Currently recognized:
- `max_update_age_warn` — Days before the "Last Windows Update" check triggers a WARN (default: 30)
- `max_update_age_fail` — Days before it triggers a FAIL (default: 60)

---

## Combining Flags

Flags compose naturally:

```bash
# Full audit → HTML + JSON + baseline, verbose output, custom profile
apotrope --html report.html --json report.json --baseline baseline.json --verbose --profile client.toml

# Only firewall checks, compare against last week's baseline
apotrope --category firewall --compare baseline-2026-03-13.json

# CI pipeline: silent, exit code only
apotrope --no-color --log-level ERROR --json artifacts/scan.json
```
