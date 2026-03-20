# Contributing

WinPosture welcomes contributions — whether that's a new check module, a bug fix, better documentation, or test coverage improvements. This page covers the full workflow from fork to merged PR.

---

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork:
   ```bash
   git clone https://github.com/YOUR-USERNAME/winposture.git
   cd winposture
   ```
3. **Install** in development mode:
   ```bash
   pip install -e ".[dev]"
   ```
4. **Create a branch** for your change:
   ```bash
   git checkout -b feat/my-new-check
   ```
5. Make your changes, add tests, and verify everything passes:
   ```bash
   pytest tests/ -q
   ```
6. **Open a pull request** into `main`

---

## Adding a New Check Module

This is the most common contribution. Each check module is self-contained — you can add one without touching any other file (except the module registry).

### Step 1 — Create the module file

Create `src/winposture/checks/mycheck.py`:

```python
"""Check: Brief description of what this module audits."""

from __future__ import annotations

import logging

from winposture.exceptions import WinPostureError
from winposture.models import CheckResult, Severity, Status
from winposture.utils import run_powershell, run_powershell_json

log = logging.getLogger(__name__)

CATEGORY = "MyCategory"
# REQUIRES_ADMIN = True  # uncomment if the check needs elevation


def run() -> list[CheckResult]:
    """Return check results for this module.

    Returns:
        list[CheckResult]: One or more results describing what was found.
    """
    results: list[CheckResult] = []

    try:
        data = run_powershell_json("Your-PowerShell-Command | ConvertTo-Json -Compress")
    except WinPostureError as exc:
        return [CheckResult(
            category=CATEGORY,
            check_name="My Check Name",
            status=Status.ERROR,
            severity=Severity.HIGH,
            description="What this check verifies.",
            details=str(exc),
            remediation="Run with --log-level DEBUG for more detail.",
        )]

    # Analyze the data and build results
    # ...

    results.append(CheckResult(
        category=CATEGORY,
        check_name="My Check Name",
        status=Status.PASS,        # or FAIL, WARN, INFO
        severity=Severity.HIGH,     # CRITICAL, HIGH, MEDIUM, LOW, INFO
        description="What this check verifies.",
        details="What was found on the system.",
        remediation="",             # empty string for PASS; fix instructions for FAIL/WARN
    ))

    return results
```

### Step 2 — Register the module

Add the module name to the `MODULES` list in `src/winposture/checks/__init__.py`:

```python
MODULES: list[str] = [
    "accounts",
    "antivirus",
    # ... existing modules ...
    "mycheck",    # ← add your module here
]
```

This list is only needed for PyInstaller compatibility. The scanner auto-discovers modules via `pkgutil` in normal Python, but the frozen `.exe` requires an explicit registry.

### Step 3 — Add CIS mapping (if applicable)

If your check maps to a CIS Benchmark control, add an entry in `src/winposture/cis_map.py`:

```python
_PREFIX_MAP: dict[str, str] = {
    # ... existing entries ...
    "My Check Name":  "CIS X.Y.Z",
}
```

The map uses prefix matching, so a single entry like `"BitLocker"` covers dynamically-named checks like `"BitLocker — C:"` and `"BitLocker — D:"`.

### Step 4 — Write tests

Create `tests/test_checks/test_mycheck.py`. All tests should mock `subprocess.run` so they run on any OS without actually calling PowerShell:

```python
"""Tests for winposture.checks.mycheck."""

from unittest.mock import patch, MagicMock
import subprocess
import json

from winposture.checks import mycheck
from winposture.models import Status, Severity


def _mock_ps(stdout: str, returncode: int = 0):
    """Return a mock subprocess.CompletedProcess."""
    return MagicMock(
        spec=subprocess.CompletedProcess,
        stdout=stdout,
        stderr="",
        returncode=returncode,
    )


class TestMyCheck:
    """Tests for the mycheck module."""

    @patch("subprocess.run")
    def test_passing_case(self, mock_run):
        mock_run.return_value = _mock_ps(json.dumps({"key": "good_value"}))
        results = mycheck.run()
        assert len(results) >= 1
        assert results[0].status == Status.PASS

    @patch("subprocess.run")
    def test_failing_case(self, mock_run):
        mock_run.return_value = _mock_ps(json.dumps({"key": "bad_value"}))
        results = mycheck.run()
        assert any(r.status == Status.FAIL for r in results)

    @patch("subprocess.run")
    def test_error_handling(self, mock_run):
        mock_run.return_value = _mock_ps("", returncode=1)
        results = mycheck.run()
        assert any(r.status == Status.ERROR for r in results)
```

### Step 5 — Run the full test suite

```bash
pytest tests/ -q
```

All 511+ tests must pass before submitting a PR.

---

## Module Design Guidelines

These conventions keep the codebase consistent:

**Error handling** — Never let a module crash. Catch all exceptions from utility functions and return `Status.ERROR` results. The scanner has a safety net try/except, but modules should handle their own errors with meaningful detail messages.

**Use utils.py** — All PowerShell, registry, and WMI calls go through `utils.py`. Never import `subprocess` directly in a check module. This keeps mocking consistent across the test suite.

**One module per category** — Each `.py` file in `checks/` represents one logical category. If your check fits an existing category, add it to that module's `run()` function rather than creating a new file.

**Return type** — `run()` must return `list[CheckResult]`, even if there's only one check. Never return a bare `CheckResult`.

**Remediation text** — Every FAIL and WARN result should include actionable remediation text. For PASS results, use an empty string. Remediation should be specific enough to act on (e.g., the exact PowerShell command to fix the issue), not vague advice.

**Type hints and docstrings** — Type hints on all functions, docstrings on all public functions. The codebase uses `from __future__ import annotations` for modern annotation syntax.

**Logging** — Use `logging.getLogger(__name__)` for debug/info messages. Never use `print()`.

---

## Code Style

- Python 3.12+ features are welcome
- Type hints everywhere
- Docstrings on all public functions (Google style or reStructuredText)
- Use `from __future__ import annotations` at the top of every module
- No unused imports
- Logging via `logging` module, not `print()`

---

## CI Pipeline

The GitHub Actions workflow (`.github/workflows/test.yml`) runs on every push and PR:

- **Matrix:** Python 3.12 and 3.13 on `windows-latest`
- **Steps:** Install package with dev dependencies → run `pytest tests/ -q --tb=short`

All tests must pass on both Python versions before a PR can be merged.

---

## Reporting Security Issues

If you find a security vulnerability in WinPosture, **do not open a public issue**. See [SECURITY.md](https://github.com/hexorcist404/winposture/blob/main/SECURITY.md) for responsible disclosure instructions.

---

## License

By contributing to WinPosture, you agree that your contributions will be licensed under the MIT License.
