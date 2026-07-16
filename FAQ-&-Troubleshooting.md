# FAQ & Troubleshooting

---

## Frequently Asked Questions

### Does Apotrope modify anything on my system?

No. Apotrope is strictly read-only. It queries system configuration through PowerShell, WMI, and registry reads but never writes to the registry, changes settings, starts/stops services, or makes network connections. All data stays on the machine being audited.

### Do I need admin privileges to run it?

No, but you'll get a more complete picture with admin. Without elevation, Apotrope runs every check it can and skips the ones that need admin access (currently BitLocker and SMB server configuration). Skipped checks are recorded as INFO results with a note to rerun as Administrator. See the [Check Reference](Check-Reference) for which checks are marked with 🔒.

### Does it need an internet connection?

No. Apotrope runs entirely offline. It makes no network requests, no telemetry calls, and no license checks. You can run it on an air-gapped machine.

### Why does SmartScreen (or my antivirus) warn about the exe?

The exe is not yet Authenticode-signed (no code-signing certificate yet), so Windows SmartScreen shows an "unrecognized app" warning on first run. PyInstaller-packaged executables also sometimes trip antivirus machine-learning heuristics, so a couple of generic detections on VirusTotal are expected for this class of binary.

Since v0.1.10 every release exe is built and attested by GitHub Actions, so you can prove your download came from this repo's CI:

```bash
gh attestation verify apotrope.exe --repo hexorcist404/apotrope
```

See ["Verify Your Download"](https://github.com/hexorcist404/apotrope#verify-your-download) in the README for the full steps (SHA-256 hashes, `pip install apotrope` as the audit-friendly channel).

### What Windows versions are supported?

Windows 10, Windows 11, Windows Server 2016, Windows Server 2019, and Windows Server 2022. The tool requires PowerShell 5.1 (included in all supported Windows versions) and uses `Get-CimInstance` rather than the deprecated `Get-WmiObject`.

### Can I run it on Linux or macOS?

No. Apotrope is Windows-only by design — it queries Windows-specific APIs (PowerShell, WMI, Windows registry). The test suite runs cross-platform (all system calls are mocked), but the tool itself only produces meaningful results on Windows.

### How is this different from Nessus, Qualys, or OpenVAS?

Those are full vulnerability scanners that probe for known CVEs, test network services, and often require agents or network access. Apotrope is a local configuration auditor — it checks whether the machine's settings follow security best practices. Think of it as the difference between a penetration test and a compliance checklist. Apotrope is designed to be fast (seconds, not minutes), portable (single .exe), and offline (no cloud dependency).

### What's the relationship to CIS Benchmarks?

Apotrope maps many of its checks to specific CIS Microsoft Windows Benchmark control IDs. Apotrope automatically selects the correct version at scan time: CIS Microsoft Windows 11 Enterprise Benchmark v5.0.0 for Windows 11, and CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0 for Windows 10. Windows Server 2016, 2019, and 2022 use the Windows 10 v4.0.0 baseline as a best-effort approximation (the report flags this with a caveat). These references are approximate. They should not be treated as a formal compliance certification — always verify against the current official benchmark for your specific OS version and edition.

### Can I use Apotrope commercially / at work / for clients?

Yes. The MIT license permits commercial use. Just ensure you have authorization to audit any machine you scan — Apotrope's authorized use notice applies regardless of the license.

### How do I update the end-of-life (EOL) table for new Windows releases?

The EOL lookup table is in `src/apotrope/checks/os_info.py`. It's a hardcoded dictionary mapping build numbers to friendly names and end-of-support dates. When Microsoft releases a new Windows version, add the build number and EOL date to `_EOL_TABLE`. If the build number is a base release that cumulative updates will push past, also add it to `_EOL_RANGES`.

---

## Troubleshooting

### "The term 'apotrope.exe' is not recognized as the name of a cmdlet..."

You're in PowerShell, which deliberately doesn't run programs from the current
folder by bare name (so a malicious local file can't shadow a real command).
Prefix the command with `.\`:

```powershell
.\apotrope.exe
```

This works in Command Prompt too. (Classic Command Prompt also accepts plain
`apotrope.exe`.) If instead you get a *different* "not recognized" error after
`pip install apotrope`, your Python Scripts directory probably isn't on PATH —
run `python -m apotrope` instead, or reinstall Python with "Add Python to
PATH" checked.

### "X check(s) could not complete. Run as Administrator for full results."

This message appears when one or more checks returned `Status.ERROR`, usually because they require elevated privileges. Right-click your terminal and select "Run as Administrator", then run the scan again.

If you're already running as admin and still seeing errors, run with `--log-level DEBUG` for detailed error output:

```bash
apotrope --log-level DEBUG
```

### "powershell.exe not found — is this Windows?"

Apotrope requires PowerShell, which is included in all supported Windows versions. This error typically means one of:
- You're running on Linux or macOS (not supported)
- PowerShell's location isn't in your system PATH (unusual but possible on heavily customized systems)

### Checks are slow or timing out

The default PowerShell timeout is 30 seconds per command. Slow checks are usually caused by WMI queries on machines with many services, adapters, or scheduled tasks. Run with `--log-level DEBUG` to see which module is slow. If a specific check is problematic, you can disable it via a custom profile:

```toml
[disabled_checks]
checks = ["Slow Check Name"]
```

### The HTML report doesn't display correctly

The HTML report is self-contained with no external dependencies, so it should render in any modern browser. If the CSS gauge or collapsible sections aren't working, check that:
- You're opening the file directly in a browser (not in a restricted viewer)
- JavaScript isn't blocked — the redesigned report uses JavaScript for the collapsible finding rows, the status-pill filters, and the search box (it no longer relies on `<details>` elements), so scripting must be enabled for these to work
- The file wasn't truncated during copy/transfer

### Score seems too high (or too low)

A few things to check:

**Score seems too high:**
- Are you running without admin? Admin-only checks (BitLocker, SMB) are skipped, meaning potential failures aren't counted. Rerun as Administrator for the full picture.
- Is a custom profile disabling checks? Check whether a `apotrope.toml` exists in your working directory or home folder.

**Score seems too low:**
- Run with `--verbose` to see exactly which checks failed and their deduction weights.
- Check whether a profile is overriding severity levels upward.
- Remember that a single CRITICAL FAIL costs 15 points. Two of them and you're already down to 70.

See the [Scoring System](Scoring-System) page for the full deduction table and example calculations.

### PyInstaller build fails

Common issues with `python build_exe.py`:

**"PyInstaller not found"** — Install it: `pip install pyinstaller`

**"Pillow not found"** (when building with icon) — Install it: `pip install pillow`, or build without the icon: `python build_exe.py --no-icon`

**"[build] FAILED — exe bundles no check modules (--dry-run probe)"** — The build
succeeded mechanically but the exe contains no check modules, so the build script
rejects it. PyInstaller's `--collect-submodules` imports `apotrope.checks` in a
subprocess that must be able to import the package. The build script puts `src/`
on `PYTHONPATH` automatically; if you still see this, you're likely running an
older `build_exe.py` (or `build.py`) — update your checkout, or `pip install -e .`
before building.

**Antivirus flags the .exe** — This is a common false positive with PyInstaller-bundled executables. The .exe bundles a Python interpreter and all dependencies into a single file, which some heuristic AV engines flag as suspicious. You may need to whitelist the output path in your AV software.

### Tests fail with import errors

Make sure you installed in development mode:

```bash
pip install -e ".[dev]"
```

The `-e` flag installs the package in editable mode so Python can find the `apotrope` package. The `[dev]` extra installs `pytest` and `pytest-cov`.

### Comparison shows unexpected "New" or "Resolved" findings

The comparison engine matches checks by `(category, check_name)`. If a check's name changed between the baseline and the current scan (e.g., because you updated Apotrope to a version that renamed a check), the old name appears as "Resolved" and the new name appears as "New" even though it's the same underlying check. This is expected behavior when check names change across versions.

### "Profile threshold X is not an integer — ignoring"

The `[thresholds]` section in `apotrope.toml` requires integer values. If you have something like `max_update_age_warn = "45"` (with quotes), remove the quotes — TOML distinguishes between strings and integers.

---

## Getting Help

- **Bug reports:** Open an issue on [GitHub](https://github.com/hexorcist404/apotrope/issues) with the output from `apotrope --version` and `apotrope --log-level DEBUG`
- **Security vulnerabilities:** See [SECURITY.md](https://github.com/hexorcist404/apotrope/blob/main/SECURITY.md) — do not open a public issue
- **Feature requests:** Open an issue on GitHub describing the use case
