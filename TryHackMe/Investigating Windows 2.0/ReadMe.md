# TryHackMe : Investigating Windows 2.0

## Overview

This investigation focused on analysing a potentially compromised Windows system to identify persistence mechanisms, suspicious process activity, defense evasion, and malicious scripts.

The investigation involved examining scheduled tasks, Registry persistence, Windows Management Instrumentation (WMI), and short-lived processes. I also used Loki to identify suspicious binaries and created a custom YARA rule to detect a binary that was missed during the initial scan.

## Investigation Objectives

- Identify suspicious scheduled tasks and Registry persistence.
- Investigate interference with security analysis tools.
- Examine WMI event filters and consumers.
- Identify suspicious scripts and processes.
- Analyse parent-child process relationships.
- Scan suspicious files using Loki.
- Identify masquerading and potentially malicious binaries.
- Investigate detection gaps and develop a custom YARA rule.

## Tools Used

- **Process Monitor (Procmon)** : Process, file, and registry activity monitoring.
- **Process Explorer** : Process inspection and parent-child relationship analysis.
- **Autoruns** : Persistence mechanism investigation.
- **Loki** : IOC and suspicious file scanning.
- **YARA** : Custom malware detection rules.
- **Strings** : Extracting readable strings from suspicious binaries.
- **Windows Registry Editor** : Registry persistence investigation.
- **WMI** : Examining event filters, consumers, and bindings.

## Investigation Findings

### 1. Scheduled Task and Registry Persistence

I started by examining scheduled tasks and identified a suspicious task named:

```text
GameOver
```

The task executed a command that was also stored in the following Registry location:

```text
HKCU\Environment\UserIntMprLogonScript
```

This indicated multiple persistence mechanisms associated with the same command.

Using both a scheduled task and a Registry autostart entry can allow malicious activity to persist even if one mechanism is removed.

### 2. Security Tool Interference

During the investigation, I attempted to launch Process Explorer.

The executable:

```text
procexp64.exe
```

closed immediately after launch.

Further investigation revealed a WMI event filter monitoring the creation of this process.

**WQL query:**

```sql
SELECT * FROM Win32_ProcessStartTrace WHERE ProcessName = 'procexp64.exe'
```

This query monitored process creation events involving Process Explorer.

The behaviour indicated deliberate interference with an analysis tool, making it more difficult to investigate the compromised system.

### 3. WMI Persistence Investigation

The WMI investigation identified a script written in:

```text
VBScript
```

Another script was identified as:

```text
LaunchBeaconingBackdoor
```

The script contained references to:

```text
Motobit Software
```

The associated websites were:

```text
http://www.motobit.com
http://motobit.cz
```

Further research identified an associated attack script:

```text
WMIBackdoor.ps1
```

The relevant script files were located in:

```text
C:\TMP
```

The WMI investigation also identified the following event filter:

```text
ProcessStartTrigger
```

The associated WMI binding class was:

```text
__FilterToConsumerBinding
```

This class connects WMI event filters to their consumers, allowing an action to execute when the specified event occurs.

### 4. Suspicious Process Activity

Using Process Monitor, I identified two processes that repeatedly started and stopped every few minutes:

```text
mim.exe
powershell.exe
```

Their parent process was:

```text
svchost.exe
```

The first recorded operation was:

```text
Process Start
```

The process properties exposed four important investigation fields:

- Parent PID
- Command Line
- Current Directory
- Environment

These fields helped provide context about how the suspicious processes were launched and what execution environment they used.

The investigation also identified no distinct unusual process in the specific disk-operation check.

### 5. Loki Investigation

I ran Loki to scan the system for suspicious files, indicators, and known malware patterns.

The module displayed after initialization was:

```text
WMIScan
```

The scan identified several suspicious artifacts.

**WMI event filter:**

```text
ProcessStartTrigger
```

**WMI class:**

```text
__FilterToConsumerBinding
```

The investigation also identified several suspicious binaries and files.

### 6. Suspicious Binary Analysis

The Loki scan identified the following files:

| File | Finding |
|---|---|
| `nbtscan.exe` | Known bad / dual-use tool detection |
| `p.exe` | APT Cloaked detection |
| `schtasks-backdoor.ps1` | Associated with `somethingwindows.dmp` |
| `xCmd.exe` | Encrypted and Trojan-like characteristics |
| `svchost.exe` | Suspicious binary in a non-standard location |
| `en-US.js` | Identified as a hacktool |

The `nbtscan.exe` detection was associated with the following description:

```text
Known Bad / Dual use classics
```

The binary `p.exe` was flagged as APT Cloaked.

The related match strings were:

```text
psexesvc.exe
Sysinternals PsExec
```

This suggested that the binary was masquerading as a PsExec-related executable.

### 7. Suspicious svchost.exe Location

The investigation identified a binary named `svchost.exe` in an unusual directory:

```text
C:\Users\Public\svchost.exe
```

The legitimate Windows system version is normally located at:

```text
C:\Windows\System32
```

A system process name appearing in a user-writable directory is suspicious and should be investigated for masquerading.

Loki described this finding as:

```text
Stuff running where it normally shouldn't
```

### 8. YARA Detection

The Loki investigation identified the following YARA rule:

```text
CACTUSTORCH
```

This rule matched suspicious content associated with one of the detected files.

However, the scan did not identify:

```text
mim.exe
```

This was an important detection gap because Procmon and Process Explorer had already shown the process running repeatedly.

### 9. Custom YARA Rule Development

To investigate the missed binary, I extracted readable strings from `mim.exe` and identified three useful indicators:

```text
mk.ps1
mk.exe
v2.0.50727
```

These strings were used to complete a custom YARA rule.

The rule was added to:

```text
test.yar
```

After updating the detection rule and running the scan again, the previously missed binary could be identified.

This demonstrated how custom detection logic can improve coverage when existing security tools do not detect a suspicious file.

## Key Findings Summary

| Investigation Item | Finding |
|---|---|
| Suspicious scheduled task | `GameOver` |
| Registry persistence | `HKCU\Environment\UserIntMprLogonScript` |
| Analysis tool targeted | `procexp64.exe` |
| WQL query | `SELECT * FROM Win32_ProcessStartTrace WHERE ProcessName = 'procexp64.exe'` |
| Script language | VBScript |
| Other script | `LaunchBeaconingBackdoor` |
| Software company | Motobit Software |
| Associated attack script | `WMIBackdoor.ps1` |
| Script directory | `C:\TMP` |
| Short-lived processes | `mim.exe`, `powershell.exe` |
| Parent process | `svchost.exe` |
| First process operation | `Process Start` |
| Loki module | `WMIScan` |
| WMI event filter | `ProcessStartTrigger` |
| WMI binding class | `__FilterToConsumerBinding` |
| First binary alert | `nbtscan.exe` |
| APT Cloaked binary | `p.exe` |
| Associated match strings | `psexesvc.exe`, `Sysinternals PsExec` |
| Backdoor script | `schtasks-backdoor.ps1` |
| Encrypted suspicious binary | `xCmd.exe` |
| Masquerading binary | `C:\Users\Public\svchost.exe` |
| Legitimate system path | `C:\Windows\System32` |
| Hacktool file | `en-US.js` |
| Loki YARA rule | `CACTUSTORCH` |
| Initially missed binary | `mim.exe` |
| Custom YARA strings | `mk.ps1`, `mk.exe`, `v2.0.50727` |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Investigation Relevance |
|---|---|---|
| T1053.005 | Scheduled Task/Job: Scheduled Task | Suspicious scheduled task persistence |
| T1546.003 | Event Triggered Execution: WMI Event Subscription | WMI filters, consumers, and bindings |
| T1547.001 | Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder | Registry-based persistence investigation |
| T1036 | Masquerading | Suspicious system-like binary names and locations |
| T1562.001 | Impair Defenses: Disable or Modify Tools | Interference with Process Explorer |
| T1059.001 | PowerShell | Suspicious PowerShell process activity |
| T1059.005 | Visual Basic | VBScript execution |
| T1059.010 | Command and Scripting Interpreter: AutoHotKey & AutoIT | Not applicable; omitted from confirmed findings |

*These mappings reflect observed artifacts and suspected behaviours. Tool interference, persistence, and suspicious process activity should be correlated with execution evidence before concluding the full scope of compromise.*

## Recommended Defensive Actions

1. Monitor scheduled task creation and modification.
2. Review Registry autostart locations for unexpected commands.
3. Audit WMI event filters, consumers, and filter-to-consumer bindings.
4. Investigate processes that repeatedly start and terminate unexpectedly.
5. Alert when security analysis tools are terminated by unexpected processes.
6. Verify Windows system binaries using their expected paths and digital signatures.
7. Investigate suspicious executables located in user-writable directories.
8. Use multiple detection tools and correlate their findings.
9. Develop and test custom YARA rules to address detection gaps.
10. Preserve process, Registry, and WMI evidence during incident response.

## Skills Demonstrated

- Windows endpoint investigation
- Registry persistence analysis
- Scheduled task investigation
- WMI event subscription analysis
- Process monitoring with Procmon
- Process inspection with Process Explorer
- Defense evasion detection
- Loki malware scanning
- Binary and string analysis
- YARA rule development
- Masquerading detection
- MITRE ATT&CK mapping
- SOC investigation documentation

## Conclusion

I completed an investigation into a compromised Windows environment involving multiple persistence mechanisms, WMI-based execution, suspicious process activity, and defense evasion.

I identified a suspicious scheduled task and Registry entry, investigated WMI event subscriptions, and discovered processes that repeatedly launched through `svchost.exe`.

I also used Loki to identify suspicious binaries, investigated a masquerading executable, and addressed a detection gap by developing a custom YARA rule for `mim.exe`.

This investigation strengthened my skills in Windows forensics, persistence detection, process analysis, malware hunting, and detection engineering.

**Status:** Completed

**Platform:** TryHackMe

**Tools:** Procmon, Process Explorer, Autoruns, Loki, YARA, Strings

**Focus:** Windows Persistence, WMI Investigation, Malware Detection, and Threat Hunting

**Purpose:** SOC Analyst Tier 1 and Blue Team practice.