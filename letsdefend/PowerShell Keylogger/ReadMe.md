# PowerShell Keylogger Analysis : LetsDefend

## 1. Overview

| Category | Details |
|---|---|
| Platform | LetsDefend |
| Challenge | PowerShell Keylogger |
| Investigation Type | Malware Analysis |
| Role | SOC Analyst : Tier 1 |
| Operating System | Windows |
| Language Analysed | PowerShell |
| Status | Completed |

## 2. Introduction

I completed the PowerShell Keylogger challenge on LetsDefend to develop my malware analysis and threat investigation skills.

During this exercise, I analysed a suspicious PowerShell script designed to capture keyboard input, communicate with a remote server, and transfer collected information.

My objective was to understand the script's functionality, identify suspicious configuration values, examine its communication mechanisms, and recognise potential indicators of compromise.

## 3. Tools and Technologies

- **LetsDefend:** Hands-on SOC investigation and malware analysis platform.
- **PowerShell:** Analysed the suspicious script and its functions.
- **Notepad++:** Inspected the script's source code.
- **Windows Environment:** Examined the script and its configuration.
- **MITRE ATT&CK:** Mapped observed behaviours to known adversary techniques.

## 4. Investigation Process

### Step 1 : Extracting and Inspecting the Sample

I located the provided archive:

`C:\Users\LetsDefend\Desktop\ChallengeFile\sample.7z`

After extracting the archive, I inspected the PowerShell script to understand its structure and identify suspicious functions, variables, and configuration values.

I focused on:

- Remote server configuration.
- Proxy settings.
- Keylogging functionality.
- File storage locations.
- Data upload commands.
- Persistence-related functionality.
- Connection retry behaviour.

### Step 2 : Analysing Network Configuration

I examined the script's network parameters and identified its configured proxy settings.

**Findings:**

| Parameter | Value |
|---|---|
| Proxy IP address | `37.143.129.165` |
| Proxy port | `9050` |
| Remote server port | `9999` |

The configured proxy port is commonly associated with Tor SOCKS proxy traffic. This is a useful indicator to investigate when analysing suspicious network communication.

### Step 3 : Identifying Keylogging Functionality

I investigated the script's keylogging implementation and identified the function responsible for starting the keylogger.

**Identified function:**

`Start-Keylogger`

I also identified the Windows DLL imported by the script to access keyboard-related APIs.

**DLL:**

`user32.dll`

The script uses Windows API functions including:

- `GetAsyncKeyState`
- `GetKeyboardState`
- `MapVirtualKey`
- `ToUnicode`

These functions provide keyboard-state and key-translation functionality that can be abused by keylogging malware.

### Step 4 : Identifying Keylog Storage

I examined how the script stores captured keyboard input.

**Identified file:**

`%TEMP%\keylog.txt`

The script appends captured keystrokes to this file.

This is important during malware investigations because temporary directories can contain files created by suspicious processes.

### Step 5 : Investigating Persistence and Remote Commands

I analysed the script's command-handling functionality to understand how it processes instructions received from the remote server.

**Identified commands:**

| Command | Purpose |
|---|---|
| `persist` | Handles a persistence-related request |
| `upload:` | Handles file upload requests |

The script indicates that the persistence mechanism is managed separately, so identifying the `persist` command does not by itself establish exactly how persistence is implemented.

### Step 6 : Analysing IP Address Filtering

I inspected the script's system-information collection function.

The script uses the following regular expression to filter certain IPv4 addresses:

`^(127\.|169\.254\.)`

This excludes addresses beginning with:

- `127.` : Loopback addresses.
- `169.254.` : Link-local addresses.

This filtering helps the script select a different IPv4 address when collecting system information.

### Step 7 : Investigating Connection Retry Behaviour

I examined the connection-handling loop and identified the delay used when a connection attempt fails.

**Retry interval:**

`60 seconds`

The script waits 60 seconds before attempting to re-establish the connection after an error.

This behaviour is relevant when investigating malware that repeatedly attempts to communicate with remote infrastructure.

## 5. Investigation Findings

| Investigation Question | Finding |
|---|---|
| Proxy port | `9050` |
| Function used to start keylogging | `Start-Keylogger` |
| Keylog storage file | `keylog.txt` |
| Persistence-related command | `persist` |
| Data upload command | `upload:` |
| IP filtering regex | `^(127\.|169\.254\.)` |
| Imported DLL | `user32.dll` |
| Connection retry interval | `60 seconds` |

## 6. Indicators and Suspicious Behaviours

| Indicator | Observation |
|---|---|
| Suspicious script | PowerShell keylogger |
| Keylogging function | `Start-Keylogger` |
| Keylog file | `%TEMP%\keylog.txt` |
| Proxy IP | `37.143.129.165` |
| Proxy port | `9050` |
| Remote server port | `9999` |
| Imported DLL | `user32.dll` |
| Data transfer command | `upload:` |
| Connection retry | 60 seconds |

These findings provide useful starting points for endpoint and network investigations. They should be correlated with host telemetry and network evidence before making conclusions about an actual compromise.

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Input Capture: Keylogging | T1056.001 | Capturing keyboard input |
| Proxy | T1090 | Routing communications through proxy infrastructure |
| Exfiltration Over C2 Channel | T1041 | Transferring collected information through a command-and-control channel |
| Command and Scripting Interpreter: PowerShell | T1059.001 | Executing commands through PowerShell |

## 8. Recommended Detection and Remediation

Based on the behaviours identified, I recommend the following security measures:

1. Monitor suspicious PowerShell execution and investigate unusual command-line activity.
2. Enable PowerShell Script Block Logging and appropriate PowerShell security monitoring.
3. Monitor processes that access keyboard-related APIs unexpectedly.
4. Investigate suspicious files created in temporary directories.
5. Monitor unexpected outbound connections and unusual proxy usage.
6. Investigate suspicious file uploads and possible data exfiltration.
7. Review persistence mechanisms and startup locations for unauthorised modifications.
8. Isolate affected endpoints when malicious activity is confirmed.
9. Preserve relevant endpoint and network evidence for further investigation.

## 9. Lessons Learned

Through this practical exercise, I improved my understanding of:

- PowerShell malware analysis.
- Keylogger functionality.
- Windows API usage.
- Suspicious DLL imports.
- Script-based command execution.
- Proxy configuration and network communication.
- Data collection and exfiltration behaviour.
- Persistence-related commands.
- IP address filtering with regular expressions.
- Connection retry mechanisms.
- Malware indicators of compromise.
- MITRE ATT&CK technique mapping.

## 10. Conclusion

I successfully completed the PowerShell Keylogger challenge on LetsDefend.

This exercise strengthened my ability to inspect suspicious PowerShell scripts, identify keylogging behaviour, understand remote communication mechanisms, and recognise potential data exfiltration activity.

These skills are relevant to SOC Analyst Tier 1 responsibilities, especially alert triage, suspicious script investigation, malware analysis, and documenting indicators of compromise.

## References

- [LetsDefend – PowerShell Keylogger Challenge](https://app.letsdefend.io/challenge/powershell-keylogger)
- [MITRE ATT&CK – Input Capture: Keylogging](https://attack.mitre.org/techniques/T1056/001/)
- [MITRE ATT&CK – Proxy](https://attack.mitre.org/techniques/T1090/)
- [MITRE ATT&CK – Exfiltration Over C2 Channel](https://attack.mitre.org/techniques/T1041/)
- [Microsoft – PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)

---

**Author:** SOC Analyst Portfolio Abddell-web
**Focus:** SOC Analysis | Blue Team | Malware Analysis | PowerShell Security | Incident Response