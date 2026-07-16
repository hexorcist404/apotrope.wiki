# HTML & JSON Reports

Apotrope can produce three types of file output alongside the terminal display: a self-contained HTML report (ideal for sharing with clients or printing), a JSON export (ideal for automation, SIEM ingestion, or programmatic analysis), and a plain-English executive report via `--exec-report FILE` (a print-first "Security Posture Assessment" for decision-makers, which the technical `--html` report links to).

---

## HTML Report

Generate with:

```bash
apotrope --html report.html
```

### What's in the report

The HTML report is a single, self-contained file — no external CSS, no JavaScript CDN links, no images to break. You can email it, put it on a USB drive, or print it directly from a browser.

**Executive summary** — Scan metadata (hostname, OS version, scan date/time, duration) and the overall 0–100 score with its letter grade. The passed / failed / warnings / info counters are buttons: click one (or focus it and press Enter) to jump to the results with the matching filter applied.

**Result distribution & category scores** — A donut chart of the PASS / FAIL / WARN / INFO mix, plus a numeric N/100 score for each of the 14 categories.

**Top issues** — A prioritized remediation list of every failing check, sorted by severity (CRITICAL first), each with its severity chip, category, plain-English fix, and CIS Benchmark reference.

**Results by category** — One section per category with a row per check. FAIL and WARN rows start expanded; PASS and INFO rows start collapsed. Click a row header to toggle it, or use the EXPAND ALL / COLLAPSE controls; the results toolbar also has status filter tabs (ALL / PASS / FAIL / WARN / INFO) and a text search. Expanded rows show what was checked, what was found, and the CIS mapping; failing checks add a cyan "Elevated PowerShell" remediation console with a copy button that copies only the command, plus a caution note (commands run elevated and can change system settings).

**Footer** — Version stamp, timestamp, a sharing warning (the report embeds the host's name, account names, services, and configuration — review before sharing it outside your organization), and a disclaimer noting the report is informational and does not constitute a complete security assessment.

### Styling

The HTML report uses clean, professional styling: system font stack, responsive layout, and print-friendly CSS (`@media print`). It's designed to look reasonable both on screen and printed on paper. No external dependencies means it renders identically on any machine.

### CIS references in the report

Checks that map to a CIS Benchmark control display the control ID (e.g., "CIS 9.1.1") in the detailed findings section of the HTML report.

---

## JSON Report

Generate with:

```bash
apotrope --json report.json
```

### Structure

The JSON report is a direct serialization of the `AuditReport` dataclass. Here's the top-level structure:

```json
{
  "hostname": "WORKSTATION-01",
  "os_version": "10.0.22631",
  "scan_timestamp": "2026-03-20T14:30:00+00:00",
  "scan_duration": 8.42,
  "results": [ ... ],
  "score": 78,
  "is_admin": true
}
```

Each item in the `results` array is a serialized `CheckResult`:

```json
{
  "category": "Firewall",
  "check_name": "Firewall — Domain Profile Enabled",
  "status": "PASS",
  "severity": "HIGH",
  "description": "Checks whether Windows Firewall is enabled for the Domain profile.",
  "details": "Domain profile firewall is enabled.",
  "remediation": "",
  "command": "",
  "check_duration": 1.23,
  "cis_reference": "CIS 9.1.1"
}
```

### Field reference

| Field | Type | Description |
|-------|------|-------------|
| `category` | string | Logical grouping (e.g., "Firewall", "Antivirus") |
| `check_name` | string | Human-readable check identifier |
| `status` | string | `PASS`, `FAIL`, `WARN`, `INFO`, or `ERROR` |
| `severity` | string | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `INFO` |
| `description` | string | What this check verifies |
| `details` | string | What was actually found on the system |
| `remediation` | string | Plain-English explanation of what to fix and why (empty string for PASS/INFO results) |
| `command` | string | Ready-to-paste PowerShell that applies the fix (may be multi-line; empty string for PASS/INFO results) |
| `check_duration` | float | How long the parent module took to run (seconds) |
| `cis_reference` | string | CIS Benchmark control ID, or empty string if unmapped |

### Using JSON for automation

The JSON format is useful for:

- **SIEM ingestion** — Parse and forward findings to your security information platform
- **Fleet comparisons** — Run on multiple machines, collect the JSONs, and diff them
- **CI/CD gates** — Parse the `score` field and fail a pipeline if below threshold
- **Custom dashboards** — Feed results into your own reporting tools
- **Baselines** — The `--baseline` and `--compare` features use this same JSON format

Example: extracting all FAIL results with PowerShell:

```powershell
$report = Get-Content report.json | ConvertFrom-Json
$report.results | Where-Object { $_.status -eq "FAIL" } | Format-Table category, check_name, severity
```

Example: extracting the score with Python:

```python
import json
with open("report.json") as f:
    report = json.load(f)
print(f"Score: {report['score']}")
```

---

## Generating Both at Once

You can produce HTML and JSON (and a baseline) in a single scan:

```bash
apotrope --html report.html --json report.json --baseline baseline.json
```

All three outputs come from the same scan run — no redundant checks are performed.
