# Check Reference

Apotrope performs **50+ individual checks** across **14 categories**. The exact number is machine-dependent (typically 52–56) — firewall profiles, BitLocker drives, and RDP sub-checks are enumerated per system, so a default-secure box reports fewer than one with RDP enabled or multiple fixed drives. This page documents every check: what it examines, why it matters, how it's scored, and the CIS Benchmark control it maps to (where applicable).

Checks marked with 🔒 require **Administrator** privileges. When running without admin, these checks are skipped and an INFO result is recorded instead.

---

## Firewall

These checks verify that Windows Firewall is active and properly configured on all three network profiles. A disabled firewall is one of the most common misconfigurations on workstations — analogous to leaving your front door unlocked because the lock was inconvenient.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Firewall — Domain Profile Enabled | HIGH | CIS 9.1.1 | Windows Firewall is enabled for domain-connected networks |
| Firewall — Private Profile Enabled | HIGH | CIS 9.2.1 | Windows Firewall is enabled for private/home networks |
| Firewall — Public Profile Enabled | HIGH | CIS 9.3.1 | Windows Firewall is enabled for public/untrusted networks |
| Firewall — Domain Default Inbound | MEDIUM | CIS 9.1.2 | Default inbound action is Block (not Allow) for domain profile |
| Firewall — Private Default Inbound | MEDIUM | CIS 9.2.2 | Default inbound action is Block for private profile |
| Firewall — Public Default Inbound | MEDIUM | CIS 9.3.2 | Default inbound action is Block for public profile |

**How it works:** Queries `Get-NetFirewallProfile` and checks each profile's `Enabled` state and `DefaultInboundAction`. A disabled profile is a FAIL; an "Allow" default inbound action is a WARN.

---

## Antivirus

Verifies that real-time malware protection is active and current. On unmanaged workstations, it's common to find Defender disabled by third-party software that was later uninstalled — leaving the machine with no active AV at all.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Defender Real-Time Protection | CRITICAL | CIS 18.10.42.10.3 / Win10: 18.10.43.10.3 | Windows Defender (or another AV) has real-time protection enabled |
| Defender Signature Age | HIGH | CIS 18.10.42.14 / Win10: 18.10.43.14 | Antivirus definitions are no more than 7 days old |
| Defender Tamper Protection | MEDIUM | -- | Tamper protection is enabled (prevents malware from disabling Defender) |

**How it works:** Uses `Get-MpComputerStatus` for Defender status, and falls back to `SecurityCenter2` WMI namespace to detect third-party AV products. No real-time protection is a CRITICAL failure.

---

## Patching

Checks whether Windows Updates are being installed regularly. Unpatched systems are the most exploited attack vector in small business environments — the digital equivalent of ignoring the recall notice on your car's brakes.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Last Windows Update | CRITICAL / HIGH | CIS 18.10.94.2.1 / Win10: 18.10.93.2.1 | A hotfix has been installed within the last 30 days (WARN) or 60 days (FAIL) |
| Windows Update Service | HIGH | CIS 18.10.94.2.1 / Win10: 18.10.93.2.1 | The `wuauserv` service is running |
| Pending Windows Updates | MEDIUM | CIS 18.10.94.2.1 / Win10: 18.10.93.2.1 | Count of available but uninstalled updates |

**Thresholds** (configurable via profiles):
- WARN if no updates in 30 days (override: `max_update_age_warn`)
- FAIL if no updates in 60 days (override: `max_update_age_fail`)

**How it works:** Uses `Get-HotFix` for install history and the `Microsoft.Update.Session` COM object for pending updates.

---

## Encryption 🔒

Checks BitLocker drive encryption status. An unencrypted laptop is a data breach waiting to happen — if the device is lost or stolen, anyone can pull the drive and read everything on it.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| BitLocker — [drive letter] | HIGH (OS drive) / MEDIUM (data drives) | CIS 18.10.10 | BitLocker encryption is active and protection is on for each fixed drive |

**Requires Administrator.** Uses `Get-BitLockerVolume`. Without admin, a single INFO result is returned noting the check was skipped.

**How it works:** Produces one result per detected fixed volume. The OS drive (typically `C:`) is scored as HIGH severity; additional data drives are MEDIUM.

---

## Accounts

Examines local user accounts and password policies. Default or weak account configurations are the low-hanging fruit that attackers check first.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Guest Account | HIGH | CIS 2.3.1.1 | Built-in Guest account is disabled |
| Built-in Administrator Account | MEDIUM | CIS 2.3.1.3 | Built-in Administrator account status |
| Local Administrators | MEDIUM | -- | Number of accounts in the local Administrators group (warns if >2) |
| Password Policy — Minimum Length | HIGH | CIS 1.1.4 | Minimum password length is at least 8 characters (FAIL) or 12 (WARN) |
| Password Policy — Account Lockout | MEDIUM | CIS 1.2.1 | Account lockout threshold is configured |
| Password Policy — Complexity | MEDIUM | CIS 1.1.5 | Password complexity requirements are enabled |

**How it works:** Uses `Get-LocalUser`, `Get-LocalGroupMember`, `net accounts`, and `secedit /export` to gather account and policy data.

---

## Services

Detects running services that are unnecessary, insecure, or misconfigured. Risky services are like leaving extra doors open in your house — each one is another potential entry point.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Risky Services | CRITICAL–MEDIUM | — | Detects running services known to be insecure: Telnet, SNMP, FTP, Remote Registry, and others |
| Unquoted Service Paths | HIGH | — | Detects service executables with unquoted paths containing spaces — a classic privilege escalation vector |

**How it works:** Queries `Get-Service` for running services and cross-references against a known-risky list. Uses `Win32_Service` WMI class to find unquoted path vulnerabilities.

---

## Network

Examines network exposure: listening ports and protocol configurations that expand the attack surface.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Listening Ports | CRITICAL–MEDIUM | — | Flags risky listening ports: Telnet (23), FTP (21), TFTP (69), RDP (3389) |
| LLMNR Disabled | MEDIUM | CIS 18.6.4.4 | Link-Local Multicast Name Resolution is disabled (prevents poisoning attacks) |
| NetBIOS Status | LOW | — | NetBIOS over TCP/IP configuration per adapter |
| IPv6 Status | INFO | — | Whether IPv6 is active on any adapter |

**How it works:** Uses `Get-NetTCPConnection` for listening ports, registry reads for LLMNR, and `Win32_NetworkAdapterConfiguration` for NetBIOS status.

---

## Persistence (Startup)

Inventories programs that launch at boot or login. Unexpected startup entries can indicate malware persistence or unwanted software.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Startup Programs | INFO | — | Lists all programs registered in Run/RunOnce keys and startup folders |
| Scheduled Tasks (Non-Microsoft) | INFO | — | Lists non-Microsoft scheduled tasks that are not disabled |

**How it works:** Uses `Win32_StartupCommand` WMI class and `Get-ScheduledTask`.

---

## File Sharing (SMB) 🔒

Checks SMB server configuration. SMBv1 is the protocol that made WannaCry and EternalBlue possible — it should be disabled on every machine built after 2017.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| SMBv1 Disabled | CRITICAL | CIS 18.4.2 | SMBv1 protocol is disabled |
| SMB Signing Required | HIGH | CIS 2.3.9.2 | SMB signing is enforced (prevents relay attacks) |
| SMB Encryption | MEDIUM | CIS 18.6.8.7 (Win11 only) | SMB encryption is enabled |

**Requires Administrator.** Uses `Get-SmbServerConfiguration`.

---

## Remote Access (RDP)

Checks Remote Desktop Protocol configuration. RDP is the most commonly brute-forced service on Windows machines exposed to the internet.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| RDP Enabled | MEDIUM | CIS 18.10.57.3.2.1 | Whether Remote Desktop is enabled (informational if disabled) |
| RDP Network Level Authentication | HIGH | CIS 18.10.57.3.9.4 | NLA is required for RDP connections (only checked if RDP is enabled) |
| RDP Port | LOW | -- | Whether RDP is using the default port 3389 (only checked if RDP is enabled) |

**How it works:** Reads Terminal Server registry keys in a single PowerShell call. NLA and port checks are only performed when RDP is found to be enabled.

---

## Access Control (UAC)

Checks User Account Control configuration. UAC is the last line of defense between a standard user accidentally running malware and that malware getting admin privileges.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| UAC Enabled | CRITICAL | CIS 2.3.17.6 | UAC is enabled (EnableLUA = 1) |
| UAC Admin Consent Behavior | HIGH | CIS 2.3.17.2 | Admin elevation prompts are not set to "elevate without prompting" |
| UAC Secure Desktop | MEDIUM | CIS 2.3.17.7 | Elevation prompts appear on the secure desktop |
| UAC Standard User Behavior | LOW | CIS 2.3.17.3 | Standard user elevation request behavior |

**How it works:** Reads UAC registry values from `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`.

---

## PowerShell

Checks PowerShell security configuration. PowerShell is the most commonly abused living-off-the-land tool in Windows attacks — proper logging and execution restrictions make a significant difference in both detection and prevention.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| PowerShell Execution Policy | MEDIUM | -- | Execution policy is not Bypass or Unrestricted |
| PowerShell Script Block Logging | HIGH | CIS 18.10.88.1 / Win10: 18.10.87.1 | Script block logging is enabled (records full command content) |
| PowerShell Module Logging | MEDIUM | -- | Module logging is enabled |
| PowerShell Constrained Language Mode | LOW | -- | Whether constrained language mode is active |
| PowerShell v2 | MEDIUM | -- | PowerShell v2 feature is disabled (v2 bypasses all modern logging) |

**How it works:** Uses `Get-ExecutionPolicy`, registry reads for logging policies, `$ExecutionContext.SessionState.LanguageMode` for CLM, and `Get-WindowsOptionalFeature` for PSv2.

---

## System (OS Info)

Gathers system-level information and checks whether the OS build is still supported.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| OS Version / Build | HIGH | — | OS build number is mapped to a known release; FAIL if past end-of-support |
| System Uptime | MEDIUM | — | WARN if uptime exceeds 30 days (suggests missed patch reboots) |
| Domain / Workgroup | INFO | — | Whether the machine is domain-joined or in a workgroup |
| Secure Boot | MEDIUM | CIS 18.10.10.2.2 | Secure Boot is enabled |
| TPM Status | MEDIUM | -- | TPM is present and active |

**How it works:** Uses `Get-CimInstance Win32_OperatingSystem`, the build number is matched against a hardcoded end-of-life lookup table sourced from Microsoft's release health page.

---

## Hardening (Miscellaneous)

Catches common hardening gaps that don't fit neatly into other categories.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| AutoPlay Disabled | MEDIUM | CIS 18.10.8.3 | AutoPlay is disabled for removable media |
| WinRM Status | MEDIUM | CIS 18.10.90.2.2 / Win10: 18.10.89.2.2 | Windows Remote Management service status |
| Speculative Execution Mitigations | MEDIUM | -- | Spectre/Meltdown registry mitigations are in place |
| Audit Policy | MEDIUM | CIS 17.1.1 | Key security audit subcategories are configured for success/failure logging |
| Screen Lock | LOW | — | Screen saver is password-protected with a reasonable timeout |

---

## CIS Benchmark Mapping

Checks that include a `cis_reference` field map to a specific control in the CIS Microsoft Windows Benchmark. Apotrope automatically selects the correct benchmark version at scan time:

- **Windows 11** -> CIS Microsoft Windows 11 Enterprise Benchmark **v5.0.0**
- **Windows 10** -> CIS Microsoft Windows 10 Enterprise Benchmark **v4.0.0**
- **Windows Server 2016 / 2019 / 2022** -> CIS Microsoft Windows 10 Enterprise Benchmark **v4.0.0**, applied as a best-effort baseline (the report carries a caveat noting the approximation)

The OS is detected from the build number: builds below 22000 are treated as Windows 10; builds 22000 and above are Windows 11. Between v4.0.0 and v5.0.0, several Administrative Template sections were renumbered (notably Defender moved from 18.10.43 to 18.10.42, PowerShell from 18.10.87 to 18.10.88, WinRM from 18.10.89 to 18.10.90, and Windows Update from 18.10.93 to 18.10.94).

These references are approximate -- always verify against the current official benchmark for your specific OS version and edition before use in a formal compliance assessment.

CIS references appear in the JSON report, HTML report detailed findings, and verbose terminal output.
