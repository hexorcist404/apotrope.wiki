# Check Reference

WinPosture performs **27 individual checks** across **14 categories**. This page documents every check: what it examines, why it matters, how it's scored, and the CIS Benchmark control it maps to (where applicable).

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
| Defender Real-Time Protection | CRITICAL | CIS 10.1 | Windows Defender (or another AV) has real-time protection enabled |
| Defender Signature Age | HIGH | CIS 10.2 | Antivirus definitions are no more than 7 days old |
| Defender Tamper Protection | MEDIUM | CIS 10.3 | Tamper protection is enabled (prevents malware from disabling Defender) |

**How it works:** Uses `Get-MpComputerStatus` for Defender status, and falls back to `SecurityCenter2` WMI namespace to detect third-party AV products. No real-time protection is a CRITICAL failure.

---

## Patching

Checks whether Windows Updates are being installed regularly. Unpatched systems are the most exploited attack vector in small business environments — the digital equivalent of ignoring the recall notice on your car's brakes.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Last Windows Update | CRITICAL / HIGH | CIS 18.9.101.2 | A hotfix has been installed within the last 30 days (WARN) or 60 days (FAIL) |
| Windows Update Service | HIGH | CIS 18.9.101.1 | The `wuauserv` service is running |
| Pending Windows Updates | MEDIUM | CIS 18.9.101.2 | Count of available but uninstalled updates |

**Thresholds** (configurable via profiles):
- WARN if no updates in 30 days (override: `max_update_age_warn`)
- FAIL if no updates in 60 days (override: `max_update_age_fail`)

**How it works:** Uses `Get-HotFix` for install history and the `Microsoft.Update.Session` COM object for pending updates.

---

## Encryption 🔒

Checks BitLocker drive encryption status. An unencrypted laptop is a data breach waiting to happen — if the device is lost or stolen, anyone can pull the drive and read everything on it.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| BitLocker — [drive letter] | HIGH (OS drive) / MEDIUM (data drives) | CIS 18.9.11.1.1 | BitLocker encryption is active and protection is on for each fixed drive |

**Requires Administrator.** Uses `Get-BitLockerVolume`. Without admin, a single INFO result is returned noting the check was skipped.

**How it works:** Produces one result per detected fixed volume. The OS drive (typically `C:`) is scored as HIGH severity; additional data drives are MEDIUM.

---

## Accounts

Examines local user accounts and password policies. Default or weak account configurations are the low-hanging fruit that attackers check first.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| Guest Account | HIGH | CIS 2.3.1.1 | Built-in Guest account is disabled |
| Built-in Administrator Account | MEDIUM | CIS 2.3.1.3 | Built-in Administrator account status |
| Local Administrators | MEDIUM | CIS 2.3.1.4 | Number of accounts in the local Administrators group (warns if >2) |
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
| LLMNR Disabled | MEDIUM | CIS 18.5.4.2 | Link-Local Multicast Name Resolution is disabled (prevents poisoning attacks) |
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
| SMBv1 Disabled | CRITICAL | CIS 18.4.11.2 | SMBv1 protocol is disabled |
| SMB Signing Required | HIGH | CIS 2.3.8.3 | SMB signing is enforced (prevents relay attacks) |
| SMB Encryption | MEDIUM | CIS 2.3.8.5 | SMB encryption is enabled |

**Requires Administrator.** Uses `Get-SmbServerConfiguration`.

---

## Remote Access (RDP)

Checks Remote Desktop Protocol configuration. RDP is the most commonly brute-forced service on Windows machines exposed to the internet.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| RDP Enabled | MEDIUM | CIS 18.9.59.2.1 | Whether Remote Desktop is enabled (informational if disabled) |
| RDP Network Level Authentication | HIGH | CIS 18.9.59.2.2 | NLA is required for RDP connections (only checked if RDP is enabled) |
| RDP Port | LOW | CIS 18.9.59.2.3 | Whether RDP is using the default port 3389 (only checked if RDP is enabled) |

**How it works:** Reads Terminal Server registry keys in a single PowerShell call. NLA and port checks are only performed when RDP is found to be enabled.

---

## Access Control (UAC)

Checks User Account Control configuration. UAC is the last line of defense between a standard user accidentally running malware and that malware getting admin privileges.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| UAC Enabled | CRITICAL | CIS 2.3.17.1 | UAC is enabled (EnableLUA = 1) |
| UAC Admin Consent Behavior | HIGH | CIS 2.3.17.2 | Admin elevation prompts are not set to "elevate without prompting" |
| UAC Secure Desktop | MEDIUM | CIS 2.3.17.4 | Elevation prompts appear on the secure desktop |
| UAC Standard User Behavior | LOW | CIS 2.3.17.5 | Standard user elevation request behavior |

**How it works:** Reads UAC registry values from `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`.

---

## PowerShell

Checks PowerShell security configuration. PowerShell is the most commonly abused living-off-the-land tool in Windows attacks — proper logging and execution restrictions make a significant difference in both detection and prevention.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| PowerShell Execution Policy | MEDIUM | CIS 18.9.95.2 | Execution policy is not Bypass or Unrestricted |
| PowerShell Script Block Logging | HIGH | CIS 18.9.95.1.2 | Script block logging is enabled (records full command content) |
| PowerShell Module Logging | MEDIUM | CIS 18.9.95.1.1 | Module logging is enabled |
| PowerShell Constrained Language Mode | LOW | CIS 18.9.95.3 | Whether constrained language mode is active |
| PowerShell v2 | MEDIUM | CIS 18.9.95.4 | PowerShell v2 feature is disabled (v2 bypasses all modern logging) |

**How it works:** Uses `Get-ExecutionPolicy`, registry reads for logging policies, `$ExecutionContext.SessionState.LanguageMode` for CLM, and `Get-WindowsOptionalFeature` for PSv2.

---

## System (OS Info)

Gathers system-level information and checks whether the OS build is still supported.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| OS Version / Build | HIGH | — | OS build number is mapped to a known release; FAIL if past end-of-support |
| System Uptime | MEDIUM | — | WARN if uptime exceeds 30 days (suggests missed patch reboots) |
| Domain / Workgroup | INFO | — | Whether the machine is domain-joined or in a workgroup |
| Secure Boot | MEDIUM | CIS 18.9.11.2 | Secure Boot is enabled |
| TPM Status | MEDIUM | CIS 18.9.11.3 | TPM is present and active |

**How it works:** Uses `Get-CimInstance Win32_OperatingSystem`, the build number is matched against a hardcoded end-of-life lookup table sourced from Microsoft's release health page.

---

## Hardening (Miscellaneous)

Catches common hardening gaps that don't fit neatly into other categories.

| Check Name | Severity | CIS Reference | What It Verifies |
|------------|----------|---------------|------------------|
| AutoPlay Disabled | MEDIUM | CIS 18.9.8.2 | AutoPlay is disabled for removable media |
| WinRM Status | MEDIUM | CIS 18.9.102.1 | Windows Remote Management service status |
| Speculative Execution Mitigations | MEDIUM | CIS 18.3.5 | Spectre/Meltdown registry mitigations are in place |
| Audit Policy | MEDIUM | CIS 17.1.1 | Key security audit subcategories are configured for success/failure logging |
| Screen Lock | LOW | — | Screen saver is password-protected with a reasonable timeout |

---

## CIS Benchmark Mapping

Many checks include a `cis_reference` field that maps to a specific control in the [CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0](https://www.cisecurity.org/benchmark/microsoft_windows_desktop). These references are approximate — always verify against the current official benchmark for your specific OS version and edition before use in a formal compliance assessment.

CIS references appear in the JSON report, HTML report detailed findings, and verbose terminal output.
