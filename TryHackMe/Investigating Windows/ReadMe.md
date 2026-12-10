# TryHackMe  : Investigating Windows

## Overview

**Investigating Windows** is a TryHackMe Blue Team investigation focused on analysing Windows system artifacts, identifying suspicious account activity, detecting persistence mechanisms, and reconstructing a potential compromise.

The investigation involved reviewing Windows Security Event Logs, scheduled tasks, PowerShell scripts, Prefetch-related files, firewall rules, and the Windows `hosts` file.

The objective was to identify suspicious activity on a Windows Server 2016 machine, determine how persistence was established, and identify evidence of credential theft and Command and Control (C2) infrastructure.

## Investigation Objectives

- Identify the Windows operating system version.
- Determine the most recent logged-in account.
- Investigate previous user logon activity.
- Identify suspicious network connections.
- Detect accounts with unexpected administrative privileges.
- Investigate malicious scheduled tasks.
- Identify scripts and tools used during the compromise.
- Detect credential-dumping activity.
- Identify suspected C2 infrastructure.
- Investigate suspicious firewall and DNS configuration changes.

## Tools and Artifacts

| Tool / Artifact | Purpose |
|---|---|
| Windows Event Viewer | Review Windows event logs |
| PowerShell | Query system information and investigate artifacts |
| Security Event Logs | Analyse logons, privileges, and account changes |
| PowerShell Operational Logs | Investigate PowerShell execution |
| Scheduled Tasks | Identify persistence mechanisms |
| Prefetch artifacts | Investigate application execution |
| Windows Firewall | Review inbound firewall rules |
| `hosts` file | Identify suspicious hostname-to-IP mappings |
| MITRE ATT&CK | Map observed attacker behaviour |

## Investigation Process

### 1. Identifying the Windows Version

I started by examining the operating system information using PowerShell.

```powershell
systeminfo | findstr /B /C:"OS Name" /B /C:"OS Version"
```

**Finding:**

- Operating system: Windows Server 2016 Datacenter
- Version: `10.0.14393`
- Build: `14393`

This established the operating system environment being investigated.

### 2. Identifying the Last Logged-In User

I reviewed Windows Security Event ID `4624`, which records successful logon events.

I used PowerShell to retrieve successful logons and inspect the associated account information.

```powershell
$Logins = Get-WinEvent -LogName "Security" |
    Where-Object { $_.Id -eq 4624 }

foreach ($Login in $Logins) {
    $Login.Properties[5]
}
```

**Finding:**

- Last logged-in account identified by the challenge: `Administrator`

I also investigated the previous login activity associated with the user John.

**Finding:**

- User: `John`
- Last logon: `03/02/2019 5:48:32 PM`

### 3. Identifying the Initial Network Connection

I investigated the system's startup behaviour and identified an executable configured to run from:

```text
C:\TMP\p.exe
```

The executable was associated with a network connection to:

```text
10.34.2.3
```

This was an important indicator because unexpected network connections initiated during startup can indicate persistence or unauthorised communication.

### 4. Investigating Administrative Accounts

I checked the local Administrators group using PowerShell.

```powershell
Get-LocalGroupMember "Administrators"
```

**Finding:**

Two additional accounts were listed with administrative privileges:

- `Jenny`
- `Guest`

The presence of the Guest account in the Administrators group was particularly suspicious because guest accounts should not normally have elevated privileges.

### 5. Detecting the Malicious Scheduled Task

I examined the scheduled tasks configured on the system.

```powershell
Get-ScheduledTask
```

The investigation identified a suspicious scheduled task named:

```text
Clean file system
```

I inspected its configured action:

```powershell
(Get-ScheduledTask -TaskName "Clean file system").Actions
```

**Finding:**

- Scheduled task: `Clean file system`
- Executed script: `C:\TMP\nc.ps1`
- Argument: `-l 1348`
- Local listening port: `1348`

The script and listening argument were suspicious because they indicated that a PowerShell script was configured to listen for incoming network connections.

### 6. Investigating the Jenny Account

I reviewed successful logon events to determine whether the `Jenny` account had ever logged in.

**Finding:**

- Account: `Jenny`
- Logon status: `Never`

This was an important distinction: the account had administrative privileges but no successful interactive logon was identified in the reviewed Security logs.

### 7. Establishing the Compromise Date

I correlated suspicious scheduled task creation, account changes, and file creation timestamps.

The investigation showed that suspicious activity was associated with:

**Finding:**

- Suspected compromise date: `03/02/2019`

Security Event ID `4732` was also examined to identify changes to local group membership.

The evidence showed that `Jenny` and `Guest` were added to the Administrators group on the same date.

### 8. Investigating Special Privilege Assignment

I examined Security Event ID `4672`, which records special privileges assigned to a new logon.

The challenge's expected answer was:

```text
03/02/2019 4:04:49 PM
```

However, the event timestamps discussed in the investigation did not align cleanly with the other suspicious activity.

I therefore documented this as the challenge's expected timestamp rather than treating it as a fully corroborated point in the attack timeline.

### 9. Identifying the Credential-Dumping Tool

I investigated the files stored in:

```text
C:\TMP
```

A suspicious executable named `mim.exe` was associated with a scheduled task and an output file:

```text
C:\TMP\mim-out.txt
```

I inspected the output file and identified evidence associated with:

**Finding:**

- Credential-dumping tool: `Mimikatz`

Mimikatz is a well-known security tool that can extract authentication credentials and other sensitive information from Windows systems.

The investigation reference also noted inconsistencies in the supplied output file, including account and computer information that did not match the examined machine. Consequently, the presence of the output file should not be treated as definitive proof that the displayed credentials were successfully extracted from this specific system.

### 10. Identifying the External C2 Address

I examined the Windows `hosts` file:

```text
C:\Windows\System32\drivers\etc\hosts
```

The file contained a suspicious external IP address.

**Finding:**

```text
76.32.97.132
```

This address was identified as the challenge's external Command and Control server IP.

The same file contained a suspicious hostname mapping involving:

```text
google.com
```

This suggested possible DNS manipulation through the local `hosts` file.

### 11. Investigating the Uploaded Web Shell

I examined the web root directory:

```text
C:\inetpub\wwwroot
```

The investigation identified a file with the extension:

```text
.jsp
```

The file was named:

```text
tests.jsp
```

The extension and file placement were consistent with the challenge's web-shell investigation scenario.

However, the reference also noted that the machine did not appear to have IIS installed or a web server listening on the expected HTTP/HTTPS ports. This makes the web-shell scenario difficult to corroborate from the available machine evidence.

### 12. Investigating Firewall Rules

I examined the inbound Windows Firewall rules to identify suspiciously opened ports.

The investigation identified:

**Finding:**

- Suspicious inbound port: `1337`

An unexpected inbound firewall rule can allow unauthorised remote access or communication with an attacker-controlled system.

### 13. Investigating DNS Manipulation

I returned to the Windows `hosts` file and reviewed its hostname mappings.

**Finding:**

- Targeted hostname: `google.com`

The mapping suggested an attempt to redirect hostname resolution locally instead of relying on the expected DNS resolution process.

This is an important indicator to investigate because malicious `hosts` file modifications can redirect users to attacker-controlled infrastructure.

## Key Findings

| Investigation Question | Finding |
|---|---|
| Windows version | Windows Server 2016 |
| Last logged-in account | `Administrator` |
| John's last logon | `03/02/2019 5:48:32 PM` |
| Startup executable | `C:\TMP\p.exe` |
| Startup network destination | `10.34.2.3` |
| Additional administrators | `Jenny`, `Guest` |
| Malicious scheduled task | `Clean file system` |
| Scheduled task script | `C:\TMP\nc.ps1` |
| Local listening port | `1348` |
| Jenny's last logon | `Never` |
| Suspected compromise date | `03/02/2019` |
| Challenge's special privilege timestamp | `03/02/2019 4:04:49 PM` |
| Credential-dumping tool | `Mimikatz` |
| External C2 IP | `76.32.97.132` |
| Web-shell extension | `.jsp` |
| Suspicious inbound firewall port | `1337` |
| DNS-manipulated hostname | `google.com` |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1053.005 | Scheduled Task/Job: Scheduled Task | Suspicious scheduled task named `Clean file system` |
| T1059.001 | Command and Scripting Interpreter: PowerShell | Execution of `nc.ps1` |
| T1003.001 | OS Credential Dumping: LSASS Memory | Investigation of Mimikatz-related credential-dumping activity; successful extraction is not independently confirmed |
| T1565.001 | Data Manipulation: Stored Data Manipulation | Suspicious modification of the Windows `hosts` file |
| T1071 | Application Layer Protocol | Potential C2 communication; the exact protocol is not established by the findings listed here |

These mappings represent investigative interpretations of the available artifacts. They do not independently prove every suspected attacker action.

## Security Recommendations

- Review local Administrators group membership and remove unauthorised accounts.
- Disable or restrict the Guest account.
- Monitor Security Event IDs `4624`, `4672`, and `4732`.
- Investigate suspicious scheduled tasks and their configured actions.
- Monitor PowerShell execution and script activity.
- Investigate unexpected listening ports and inbound firewall rules.
- Monitor startup executables and persistence mechanisms.
- Investigate suspicious use of Mimikatz and other credential-dumping tools.
- Review the Windows `hosts` file for unauthorised modifications.
- Restrict unnecessary inbound network connections.
- Preserve endpoint and event log evidence during incident response.

## Skills Demonstrated

- Windows Server investigation
- Windows Event Log analysis
- PowerShell log querying
- Successful logon investigation
- Local account and group analysis
- Scheduled task investigation
- Windows persistence detection
- Credential-dumping tool identification
- Firewall rule analysis
- DNS manipulation investigation
- Windows `hosts` file analysis
- MITRE ATT&CK mapping
- Digital Forensics and Incident Response (DFIR)

## Conclusion

I completed the Investigating Windows investigation by examining Windows Security Logs, scheduled tasks, PowerShell activity, local account privileges, firewall configuration, and system artifacts.

The investigation identified suspicious administrative accounts, a malicious scheduled task, PowerShell script execution, Mimikatz-related artifacts, an external C2 address, and suspicious changes involving the Windows `hosts` file.

I also identified inconsistencies in some of the challenge's supplied evidence and timestamps. Recognising these discrepancies was an important part of the investigation because forensic conclusions should be based on corroborated evidence rather than assumptions.

This challenge strengthened my understanding of Windows event analysis, persistence detection, credential-dumping investigations, and Windows system forensics.

---

**Platform:** TryHackMe  
**Room:** Investigating Windows  
**Category:** Blue Team / Digital Forensics and Incident Response  
**Focus:** Windows Logs | Persistence | Scheduled Tasks | Mimikatz | Firewall | DNS Manipulation

*This documentation is for educational and defensive cybersecurity purposes.*