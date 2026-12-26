# Hack The Box Sherlock : Logjammer

## Overview

This investigation focused on analysing Windows Event Logs from the Forela-Security environment to identify suspicious activity performed by the `CyberJunkie` user.

The investigation covered successful logons, firewall configuration changes, audit policy modifications, scheduled task creation, antivirus detections, PowerShell execution, and Windows Firewall log clearing.

The objective was to reconstruct the activity timeline and identify potential attacker actions using Windows event logs.

## Investigation Findings

### 1. Initial User Logon

The investigation began by reviewing Windows Security Event ID `4624`, which records successful account logons.

The logs were filtered by the `CyberJunkie` account and sorted chronologically to identify the first successful login.

| Finding | Result |
|---|---|
| User | `CyberJunkie` |
| Event ID | `4624` |
| First successful logon | `2023-03-27 14:37:09 UTC` |

This timestamp established the starting point for correlating the user's subsequent activity.

### 2. Firewall Configuration Modification

The firewall event logs revealed that a new rule had been added to the Windows Firewall configuration.

| Finding | Result |
|---|---|
| Firewall rule name | `Metasploit C2 Bypass` |
| Direction | `Outbound` |

The rule name and outbound direction were suspicious because they could facilitate communication between the compromised workstation and external command-and-control infrastructure.

### 3. Audit Policy Modification

Windows Security Event ID `4719` was examined to identify changes to the system audit policy.

| Finding | Result |
|---|---|
| Event ID | `4719` |
| Modified audit subcategory | `Other Object Access Events` |

Changes to audit policy can reduce visibility into system activity and may indicate an attempt to interfere with security monitoring.

### 4. Scheduled Task Creation

Event ID `4698` was used to identify a scheduled task created by the `CyberJunkie` user.

| Finding | Result |
|---|---|
| Scheduled task name | `HTB-AUTOMATION` |
| Event ID | `4698` |
| Scheduled script | `C:\Users\CyberJunkie\Desktop\Automation-HTB.ps1` |
| Command argument | `-A cyberjunkie@hackthebox.eu` |

The scheduled task was configured to execute a PowerShell script. Its purpose and legitimacy required further investigation because scheduled tasks can be abused for persistence or automated execution.

### 5. Antivirus Detection

Windows Defender logs were examined to identify threats detected on the workstation.

| Finding | Result |
|---|---|
| Detected tool | `SharpHound` |
| File path | `C:\Users\CyberJunkie\Downloads\SharpHound-v1.1.0.zip` |
| Antivirus action | `Quarantine` |

SharpHound is associated with BloodHound data collection and can be used to enumerate Active Directory relationships and identify potential attack paths.

Its presence was relevant to the investigation because directory enumeration can support further Active Directory attacks.

### 6. PowerShell Command Execution

PowerShell logs were examined to identify commands executed by the user.

The investigation identified the following command:

```powershell
Get-FileHash -Algorithm md5 .\Desktop\Automation-HTB.ps1
```

| Finding | Result |
|---|---|
| Command | `Get-FileHash` |
| Hash algorithm | `MD5` |
| Target file | `Automation-HTB.ps1` |

This command calculates the MD5 hash of the PowerShell script. Its execution may indicate that the user was checking the script's integrity or comparing it against another copy.

### 7. Windows Firewall Log Clearing

The investigation also identified evidence that a Windows Firewall event log had been cleared.

| Finding | Result |
|---|---|
| Cleared log | `Microsoft-Windows-Windows Firewall With Advanced Security/Firewall` |

Clearing security-related logs can remove useful forensic evidence and is a suspicious activity that should be investigated.

## Investigation Timeline

| Timestamp (UTC) | Event |
|---|---|
| 2023-03-27 14:37:09 | First successful logon by `CyberJunkie` |

The remaining findings were correlated with the user's activity and associated event records. Exact timestamps for those actions are not included here because they were not specified in the investigation findings.

## Windows Event IDs Used

| Event ID | Description | Investigation purpose |
|---|---|---|
| `4624` | Successful account logon | Identifying the first successful login |
| `4719` | System audit policy changed | Detecting audit policy modifications |
| `4698` | Scheduled task created | Identifying scheduled task creation |

Additional evidence was obtained from Windows Firewall, Windows Defender, and PowerShell operational logs.

## Tools and Artifacts

- **Windows Event Viewer** : Reviewing Windows event logs.
- **Security Event Log** : Investigating successful logons, audit policy changes, and scheduled tasks.
- **Windows Firewall Logs** : Identifying firewall rule modifications and log clearing.
- **Windows Defender Logs** : Investigating malware detections and quarantine actions.
- **PowerShell Logs** : Identifying commands executed by the user.
- **Event ID Filtering** : Narrowing the investigation to relevant security events.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Scheduled Task/Job: Scheduled Task | T1053.005 | Creation of the `HTB-AUTOMATION` scheduled task |
| Impair Defenses: Disable or Modify System Firewall | T1562.004 | Modification of firewall configuration |
| Impair Defenses: Clear Windows Event Logs | T1070.001 | Clearing the Windows Firewall event log |
| Active Directory Discovery | T1018 / T1069.002 | SharpHound is capable of collecting information about network and domain relationships; actual discovery activity requires supporting execution evidence |

The mappings describe the observed actions and relevant capabilities. The presence of a tool or configuration change does not independently establish the full attacker objective.

## Conclusion

The investigation identified multiple suspicious actions performed by the `CyberJunkie` user on the Forela-Security workstation.

The findings included an outbound firewall rule named `Metasploit C2 Bypass`, a modification to the audit policy, creation of a PowerShell scheduled task named `HTB-AUTOMATION`, a Windows Defender detection of SharpHound, PowerShell script hash calculation, and clearing of the Windows Firewall event log.

Together, these findings indicate activity consistent with system configuration tampering, potential Active Directory reconnaissance, scheduled execution, and interference with forensic visibility.

**Verdict:** Suspicious Windows activity identified through event log analysis, including firewall modification, scheduled task creation, security-tool detection, and log clearing.

## Recommended Defensive Actions

- Investigate the `Metasploit C2 Bypass` firewall rule and remove it if unauthorized.
- Review outbound firewall rules for suspicious or unnecessary permissions.
- Restore appropriate audit policy settings.
- Review the `HTB-AUTOMATION` scheduled task and its PowerShell script.
- Investigate the origin and execution history of SharpHound.
- Verify the integrity of PowerShell scripts before execution.
- Forward Windows event logs to a centralized SIEM to reduce the impact of local log clearing.
- Monitor Event ID `1102` and other log-clearing indicators.
- Review the `CyberJunkie` account's privileges and authentication history.
- Investigate possible communication with external command-and-control infrastructure.

## Skills Demonstrated

- Windows Event Log analysis
- Security Event ID investigation
- Successful logon analysis
- Windows Firewall investigation
- Audit policy change detection
- Scheduled task investigation
- Windows Defender alert analysis
- PowerShell command analysis
- Active Directory reconnaissance detection
- Log clearing detection
- MITRE ATT&CK mapping
- Incident timeline reconstruction

## Disclaimer

This investigation was completed in a Hack The Box Sherlock training environment for educational and defensive cybersecurity purposes. The findings are documented as part of my SOC Analyst learning portfolio.