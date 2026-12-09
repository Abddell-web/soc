# HTB Sherlock  : Campfire-1

## Overview

**Campfire-1** is a Hack The Box Sherlock investigation focused on detecting and analysing an Active Directory Kerberoasting attack.

The investigation involved reviewing Windows Security Event Logs from a Domain Controller, PowerShell Operational Logs, and Prefetch artifacts from an affected workstation.

The objective was to identify the Kerberoasting activity, determine the targeted service account, identify the compromised workstation, and establish which tools were used during the attack.

## Investigation Objectives

- Identify when the Kerberoasting activity occurred.
- Determine the targeted Active Directory service account.
- Identify the source workstation involved in the attack.
- Detect the PowerShell script used to enumerate Active Directory objects.
- Determine when the enumeration script was executed.
- Identify the tool used to perform Kerberoasting.
- Establish when the credential-dumping tool was executed.

## Tools and Artifacts

| Tool / Artifact | Purpose |
|---|---|
| Windows Event Viewer | Review Domain Controller and PowerShell logs |
| Security Event Logs | Identify Kerberos service ticket requests |
| PowerShell Operational Logs | Investigate script execution |
| Prefetch files | Identify executed applications and execution times |
| PECmd | Parse Windows Prefetch artifacts |
| Timeline Explorer | Review and correlate forensic timelines |
| MITRE ATT&CK | Map the observed attack techniques |

## Investigation Process

### 1. Identifying Kerberoasting Activity

I began by analysing the Domain Controller's Windows Security Event Logs.

I focused on Kerberos service ticket request events and examined the **Ticket Encryption Type** field.

The value `0x17` indicated RC4-HMAC encryption, which can be associated with Kerberoasting activity.

By correlating the event details, I identified the relevant timestamp and the targeted service account.

**Findings:**

- Kerberoasting activity: `2024-05-21 03:18:09 UTC`
- Targeted service account: `MSSQLService`

This activity was consistent with an attempt to obtain service tickets that could potentially be subjected to offline password cracking.

### 2. Identifying the Source Workstation

I examined the same Kerberos service ticket request events to identify the workstation responsible for the suspicious activity.

The source IP address was:

```text
172.17.79.129
```

This allowed me to identify the affected workstation and correlate its activity with the endpoint forensic artifacts.

### 3. Investigating PowerShell Operational Logs

After identifying the workstation, I examined its PowerShell Operational Logs.

I focused on:

- Event ID 4104: PowerShell Script Block Logging.
- Event ID 4100: PowerShell engine and execution-related error information.

The logs showed an attempt to load a PowerShell script named:

```text
powerview.ps1
```

An initial error indicated that the script could not be loaded. Further activity suggested that the execution restrictions were bypassed and the script was subsequently executed.

**Findings:**

- Enumeration script: `powerview.ps1`
- Script execution time: `2024-05-21 03:16:32 UTC`

PowerView is commonly used for Active Directory enumeration and can help identify accounts and services that may be vulnerable to Kerberoasting.

### 4. Analysing Prefetch Artifacts

I then examined the Prefetch files from the affected workstation to identify the executable used to perform the Kerberoasting attack.

I used PECmd to parse the Prefetch artifacts and export the results into CSV format.

```powershell
PECmd.exe -d "C:\Evidence\Prefetch" --csv "C:\Evidence\Output" --csvf prefetch.csv
```

The resulting data helped identify executed applications and their associated file paths.

The analysis identified Rubeus as the tool used during the attack.

**Finding:**

```text
C:\USERS\ALONZO.SPIRE\DOWNLOADS\RUBEUS.EXE
```

Rubeus is a tool commonly used for Kerberos-related operations, including Kerberoasting.

### 5. Determining the Credential-Dumping Execution Time

Finally, I correlated the Rubeus Prefetch artifact with its execution information to determine when the tool was executed.

**Finding:**

- Rubeus execution time: `2024-05-21 03:18:08 UTC`

This timestamp was closely associated with the Kerberoasting activity identified in the Domain Controller logs.

The correlation between the endpoint Prefetch evidence and the Domain Controller Security Logs helped establish the attack timeline.

## Key Findings

| Investigation Question | Finding |
|---|---|
| Kerberoasting timestamp | `2024-05-21 03:18:09 UTC` |
| Targeted service account | `MSSQLService` |
| Source workstation IP | `172.17.79.129` |
| Active Directory enumeration script | `powerview.ps1` |
| PowerView execution time | `2024-05-21 03:16:32 UTC` |
| Kerberoasting tool | Rubeus |
| Full Rubeus path | `C:\USERS\ALONZO.SPIRE\DOWNLOADS\RUBEUS.EXE` |
| Rubeus execution time | `2024-05-21 03:18:08 UTC` |

## Attack Timeline

| Time (UTC) | Activity |
|---|---|
| 03:16:32 | PowerView script execution |
| 03:18:08 | Rubeus execution |
| 03:18:09 | Kerberoasting activity recorded on the Domain Controller |

The timeline demonstrates how endpoint and Domain Controller logs can be correlated to reconstruct suspicious Active Directory activity.

## MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1059.001 | PowerShell | Execution of `powerview.ps1` |
| T1558.003 | Steal or Forge Kerberos Tickets: Kerberoasting | Suspicious Kerberos service ticket requests using RC4 encryption |
| T1057 | Process Discovery | Potential process and system enumeration activity; not independently established by the findings listed above |

## Security Recommendations

- Monitor Kerberos service ticket requests, especially unusual RC4-HMAC usage.
- Investigate Event ID 4769 for suspicious service ticket request patterns.
- Prefer AES encryption for Kerberos wherever possible.
- Use strong, unique passwords for service accounts.
- Implement Group Managed Service Accounts (gMSAs) where appropriate.
- Monitor PowerShell Script Block Logging, particularly Event ID 4104.
- Investigate unexpected execution of PowerView, Rubeus, and similar tools.
- Monitor Prefetch and endpoint telemetry for suspicious executable execution.
- Apply least-privilege principles to service accounts.
- Alert on unusual Kerberos activity originating from workstations.

## Skills Demonstrated

- Active Directory security investigation
- Kerberoasting detection
- Windows Security Event Log analysis
- Kerberos authentication analysis
- PowerShell Operational Log analysis
- PowerShell Script Block Logging
- Prefetch artifact analysis
- PECmd usage
- Timeline reconstruction
- Rubeus identification
- MITRE ATT&CK mapping
- Digital Forensics and Incident Response (DFIR)

## Conclusion

I completed the Campfire-1 investigation by analysing Domain Controller Security Logs, PowerShell Operational Logs, and Windows Prefetch artifacts.

The investigation identified suspicious Kerberos service ticket activity targeting the `MSSQLService` account, originating from workstation `172.17.79.129`.

I also identified the use of `powerview.ps1` for Active Directory enumeration and Rubeus for the Kerberoasting activity. Correlating the endpoint and Domain Controller evidence helped reconstruct the sequence of events.

This investigation strengthened my understanding of Kerberos authentication, Active Directory attack detection, Windows event analysis, and endpoint forensic artifact correlation.

---

**Platform:** Hack The Box  
**Challenge:** Sherlock  : Campfire-1  
**Category:** Digital Forensics and Incident Response (DFIR)  
**Focus:** Active Directory | Kerberoasting | PowerShell | Windows Logs | Prefetch Analysis

*This documentation is for educational and defensive cybersecurity purposes.*