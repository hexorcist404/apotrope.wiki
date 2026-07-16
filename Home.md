# Apotrope Wiki

Welcome to the Apotrope wiki — the documentation hub for the **portable Windows security posture auditor**.

Apotrope is a single-command tool that scans a Windows machine's security configuration and produces a scored report with plain-English remediation advice. Think of it like a health checkup for your PC's security settings: it examines firewall rules, antivirus status, encryption, password policies, and dozens of other configuration points, then gives you a letter grade and tells you exactly what to fix.

No cloud connectivity required. No installation needed. No system changes made. Drop it on a USB drive, run it, and get answers.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Installation & Quick Start](Installation-&-Quick-Start) | Get up and running in under a minute |
| [Usage Guide](Usage-Guide) | CLI flags, examples, and workflows |
| [Check Reference](Check-Reference) | Every security check explained |
| [Scoring System](Scoring-System) | How the 0–100 score and letter grades work |
| [HTML & JSON Reports](HTML-&-JSON-Reports) | Understanding and using report output |
| [Architecture & Developer Docs](Architecture-&-Developer-Docs) | Codebase structure, data models, and how modules work |
| [Contributing](Contributing) | How to add checks, submit PRs, and run tests |
| [FAQ & Troubleshooting](FAQ-&-Troubleshooting) | Common questions and error resolution |

---

## At a Glance

- **Version:** 0.1.12
- **License:** MIT
- **Python:** 3.12+
- **Platforms:** Windows 10, Windows 11, Windows Server 2016, Windows Server 2019, Windows Server 2022
- **Checks:** 50+ individual checks across 14 categories (machine-dependent, typically 52–56)
- **Tests:** Comprehensive automated test suite (pytest) covering all check modules
- **Output:** Rich terminal display, self-contained HTML report, JSON export

---

## Who Is This For?

- **MSP technicians** who audit client machines on-site and need a quick, portable assessment tool
- **Sysadmins** who want a repeatable security baseline check across their fleet
- **Security analysts** building remediation reports for endpoints
- **IT students and career changers** learning Windows security hardening through hands-on tooling

---

## Authorized Use Notice

> **Apotrope is a READ-ONLY auditing tool.** It does not modify any system settings, write to the registry, or make network connections. All data stays on the machine being audited.
>
> **Only run Apotrope on systems you own or have explicit written authorization to audit.** Unauthorized use may violate computer fraud laws in your jurisdiction.
