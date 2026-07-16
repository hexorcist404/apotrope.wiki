# Installation & Quick Start

Apotrope can be installed in two ways: as a standalone `.exe` (no Python required) or via `pip` for Python users.

---

## Option A — Standalone Executable (Recommended for Field Use)

This is the fastest path. No Python installation needed.

1. Download `apotrope.exe` from the [Releases](https://github.com/hexorcist404/apotrope/releases) page
2. Open a terminal (**Command Prompt** or **PowerShell**) as **Administrator** for full results
   (Right-click the Start button → *Terminal (Admin)* or search for *cmd* → *Run as administrator*)
3. Navigate to the folder where you saved the file — for example, if it's in Downloads:

```powershell
cd $env:USERPROFILE\Downloads
```

(in **Command Prompt**: `cd %USERPROFILE%\Downloads`)

4. Run:

```powershell
.\apotrope.exe
```

> **Note:** the `.\` prefix is required — PowerShell doesn't run programs from the
> current folder by bare name. `.\apotrope.exe` works in Command Prompt too
> (where plain `apotrope.exe` is also fine).

That's it. You'll see a scored security report in your terminal within seconds.

To also generate an HTML report you can share or print:

```powershell
.\apotrope.exe --html report.html
```

### Why Run as Administrator?

Some checks (BitLocker encryption, SMB server configuration) require elevated privileges to query. Apotrope works without admin — it just skips those checks and tells you what it couldn't assess. Think of it like a doctor visit where you declined the blood draw: you still get a checkup, but some results are marked "not tested."

If you run without admin, you'll see a warning banner at the top:

```
⚠  Running without administrator privileges.
   Some checks (BitLocker, SMB configuration) will be skipped.
   For a complete audit, right-click and Run as Administrator.
```

---

## Option B — Install via pip

Requires **Python 3.12+** and a **Windows** machine.

```bash
pip install apotrope
```

Then run:

```bash
apotrope
```

### Install from Source (for development)

```bash
git clone https://github.com/hexorcist404/apotrope.git
cd apotrope
pip install -e ".[dev]"
apotrope
```

The `[dev]` extra installs `pytest` and `pytest-cov` for running tests.

---

## Building the Executable Yourself

If you want to compile the standalone `.exe` from source:

**Prerequisites:** Python 3.12+, then install build dependencies:

```bash
pip install pyinstaller pillow
```

**Build:**

```bash
python build_exe.py
```

The executable will be at `dist/apotrope.exe`. To build without the custom shield icon:

```bash
python build_exe.py --no-icon
```

The resulting `.exe` is fully self-contained — all dependencies (Rich, Jinja2, psutil, templates) are bundled inside. You can copy it to a USB drive and run it on any Windows 10/11 or Server 2016/2019/2022 machine without installing anything.

---

## System Requirements

| Requirement | Details |
|-------------|---------|
| **OS** | Windows 10, Windows 11, Windows Server 2016, Windows Server 2019, Windows Server 2022 |
| **Python** (pip install only) | 3.12 or newer |
| **Privileges** | Standard user (limited scan) or Administrator (full scan) |
| **Network** | Not required — Apotrope runs entirely offline |
| **Disk space** | ~15 MB for the standalone `.exe` |

---

## Verifying It Works

> **Verifying the download itself** (SHA-256, build provenance): see ["Verify Your Download"](https://github.com/hexorcist404/apotrope#verify-your-download) in the README. Since v0.1.10, release exes are built and cryptographically attested by GitHub Actions CI.

After installation, a quick smoke test:

```bash
apotrope --version
```

Should output:

```
apotrope 0.1.12
```

To see what checks would run without actually executing them:

```bash
apotrope --dry-run
```

This lists all discovered check modules and exits.

---

## Exit Codes

Apotrope uses exit codes so you can integrate it into scripts and automation:

| Exit Code | Meaning |
|-----------|---------|
| `0` | Score ≥ 70 (passing security posture) |
| `1` | Score < 70 (failing security posture) |
| `2` | Fatal scan error (unhandled exception) |
