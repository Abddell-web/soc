# OctoRAT .NET Malware Static Analysis

## Overview

This report documents my static analysis of **OctoRAT**, a .NET-based Remote Access Trojan (RAT) discovered during a routine threat-hunting investigation.

The analysis focused on understanding the malware's internal structure, configuration handling, persistence mechanisms, privilege escalation, command-and-control (C2) communication, surveillance capabilities, and data theft functionality.

The malware contains multiple capabilities, including remote desktop streaming, keylogging, browser data extraction, cryptocurrency wallet theft, clipboard monitoring, and remote file operations.

**Analysis Type:** Static Malware Analysis  
**File Type:** .NET Executable  
**Malware Category:** Remote Access Trojan (RAT)  
**Status:** Completed

## Investigation Objectives

- Identify the malware's instance-control mechanism.
- Investigate its UAC bypass and persistence techniques.
- Understand configuration parsing and self-deletion functionality.
- Identify registry modifications and firewall-disabling behaviour.
- Examine C2 communication and connection management.
- Investigate remote desktop and keylogging capabilities.
- Identify browser data and cryptocurrency wallet theft functionality.
- Understand additional remote commands and malicious behaviours.

## Malware Analysis Findings

### 1. Instance Control

The malware creates a named mutex to prevent multiple instances from running simultaneously.

**Mutex:**

```text
octorat_client_mutex_{b4e5f6a7-8c9d-0e1f-2a3b-4c5d6e7f8a9b}
```

A mutex allows the malware to check whether another instance is already running before continuing execution.

### 2. UAC Bypass

The malware abuses the legitimate Windows binary:

```text
fodhelper.exe
```

It hijacks the following registry key:

```text
Software\Classes\ms-settings\shell\open\command
```

The malware sets the following registry value to an empty string:

```text
DelegateExecute
```

This technique abuses the Windows `fodhelper.exe` auto-elevation behaviour to attempt to execute a command with elevated privileges without displaying the normal UAC prompt.

### 3. Persistence Through Scheduled Tasks

The malware creates a scheduled task to maintain persistence across system activity.

**Scheduled task name:**

```text
WindowsUpdate
```

**Execution interval:**

```text
1 minute
```

The task re-executes the malware at one-minute intervals, allowing it to regain execution if the process terminates.

### 4. Configuration Parsing

The malware retrieves its configuration string from embedded resources.

The configuration string uses the following separator:

```text
|
```

The resulting configuration array is checked at index:

```text
2
```

This index controls whether the malware's **melt** feature is enabled.

### 5. Self-Deletion and File Hiding

When the melt feature triggers `SelfDelete`, the malware combines the following file attributes:

```text
Hidden | System
```

These attributes make the executable less visible during ordinary file browsing.

### 6. Registry Modification to Disable UAC

When the malware receives the `disable_uac` command from its C2 server, it modifies:

```text
Software\Microsoft\Windows\CurrentVersion\Policies\System
```

This registry location contains Windows security and UAC-related policy settings.

The modification is intended to weaken User Account Control protections.

### 7. Disabling Windows Firewall

The malware uses `netsh` with the following argument:

```text
advfirewall set allprofiles state off
```

This command disables Windows Firewall across all network profiles.

Disabling the firewall can reduce network protections and make additional malicious communication easier.

## Command-and-Control Communication

### 1. Connection Management

The malware implements connection-health monitoring and error handling.

| Behaviour | Value |
|---|---|
| Maximum consecutive errors | 20 |
| C2 health-check timeout | 10,000 ms |
| Maximum concurrent network sends | 20 |
| Network concurrency object | `networkSemaphore` |

The malware tolerates up to 20 consecutive errors before disconnecting from the C2 server.

It also uses a 10-second connection health-check timeout to detect an unresponsive connection.

The `networkSemaphore` limits concurrent network send operations to 20.

### 2. Debug Logging

The malware writes debug information to:

```text
%TEMP%\client_debug.log
```

This file may provide useful forensic evidence about malware execution and troubleshooting activity.

### 3. Victim Identification

Immediately after a successful C2 connection, the client sends a packet with the following type:

```text
info
```

This packet is used to identify and provide information about the victim machine to the server.

## Remote Surveillance Capabilities

### 1. Remote Desktop Streaming

OctoRAT supports remote desktop screen streaming.

**Target frame rate:**

```text
60 FPS
```

This capability allows the operator to monitor the victim's desktop remotely.

### 2. Keylogging

The malware captures keyboard activity and sends the collected keystrokes to the C2 server using the packet type:

```text
keylog_data
```

This functionality can expose sensitive information, including credentials and other user input.

### 3. Clipboard Monitoring

The malware uses the following method:

```text
ClipboardMonitor.Start
```

The method receives the `network` object as a parameter.

This allows clipboard monitoring functionality to relay captured clipboard content through the malware's network communication component.

## Credential and Data Theft

### 1. Cryptocurrency Wallet Theft

The malware uses the following class:

```text
walletgrabber
```

This class is responsible for collecting cryptocurrency wallet data from the victim's system.

The stolen wallet data is packaged into:

```text
AllWallets.zip
```

The archive is then prepared for exfiltration to the C2 server.

### 2. Browser Data Extraction

Before connecting to the C2 server, the malware instantiates the following class in its `Main` method:

```text
browserdataextractor
```

This indicates that browser data extraction is part of the malware's initial execution workflow.

### 3. Browser History Collection

The malware supports a remote command:

```text
get_browser_history
```

When the command does not specify a browser, the default target is:

```text
chrome
```

This functionality allows the attacker to retrieve browsing information from the victim's system.

## Additional Malicious Functionality

### File Explorer Spam

The malware supports a command named:

```text
fun_spam_disk
```

This command opens multiple File Explorer windows.

| Setting | Value |
|---|---|
| Maximum windows | 100 |
| Delay between windows | 100 ms |

This functionality can disrupt normal desktop usage and overwhelm the victim with repeated windows.

## Key Findings Summary

| Investigation Area | Finding |
|---|---|
| Malware type | .NET Remote Access Trojan |
| Mutex | `octorat_client_mutex_{b4e5f6a7-8c9d-0e1f-2a3b-4c5d6e7f8a9b}` |
| UAC bypass binary | `fodhelper.exe` |
| Hijacked registry key | `Software\Classes\ms-settings\shell\open\command` |
| UAC bypass value | `DelegateExecute` |
| Scheduled task | `WindowsUpdate` |
| Persistence interval | 1 minute |
| Configuration separator | `|` |
| Melt configuration index | `2` |
| Self-delete attributes | `Hidden | System` |
| UAC policy registry path | `Software\Microsoft\Windows\CurrentVersion\Policies\System` |
| Firewall command | `advfirewall set allprofiles state off` |
| Maximum consecutive errors | 20 |
| C2 health timeout | 10,000 ms |
| Debug log | `client_debug.log` |
| Initial C2 packet | `info` |
| Remote desktop target | 60 FPS |
| Keylogging packet | `keylog_data` |
| Cryptocurrency theft class | `walletgrabber` |
| Wallet archive | `AllWallets.zip` |
| Browser extraction class | `browserdataextractor` |
| Default browser | `chrome` |
| Maximum Explorer windows | 100 |
| Explorer window delay | 100 ms |
| Maximum network send operations | 20 |
| Clipboard monitor parameter | `network` |

## MITRE ATT&CK Mapping

| Technique | ID | Observed Behaviour |
|---|---|---|
| System Binary Proxy Execution: Fodhelper | T1548.002 | UAC bypass through `fodhelper.exe` |
| Scheduled Task/Job: Scheduled Task | T1053.005 | Persistence using the `WindowsUpdate` scheduled task |
| Modify Registry | T1112 | Modification of Windows registry settings |
| Impair Defenses: Disable or Modify Tools | T1562.001 | Disabling Windows Firewall |
| File and Directory Discovery | T1083 | File and wallet discovery capabilities |
| Screen Capture | T1113 | Remote desktop screen capture |
| Input Capture: Keylogging | T1056.001 | Keyboard input collection |
| Clipboard Data | T1115 | Clipboard monitoring |
| Browser Information Discovery | T1217 | Browser data and history collection |
| Data from Local System | T1005 | Collection of local files and wallet data |
| Archive Collected Data | T1560 | Packaging stolen wallets into an archive |
| Exfiltration Over C2 Channel | T1041 | Sending collected information through C2 communication |

*These mappings describe capabilities identified during static analysis. They do not establish that every capability was successfully executed on an infected machine.*

## Detection and Defensive Recommendations

- Monitor registry modifications involving `Software\Classes\ms-settings\shell\open\command`.
- Investigate unexpected execution of `fodhelper.exe`, especially when associated with suspicious registry changes.
- Monitor scheduled task creation and unusually frequent execution intervals.
- Alert on unexpected changes to Windows UAC policy settings.
- Detect commands that disable Windows Firewall across network profiles.
- Monitor suspicious .NET processes creating mutexes and debug logs in temporary directories.
- Investigate unexpected screen capture, keyboard monitoring, and clipboard access.
- Monitor browser credential and history access by unknown processes.
- Look for cryptocurrency wallet archives and suspicious outbound transfers.
- Correlate endpoint telemetry with network activity to identify C2 communication.

## Conclusion

I completed the static analysis of OctoRAT and identified a broad set of capabilities associated with a fully featured .NET Remote Access Trojan.

The investigation revealed UAC bypass behaviour, scheduled-task persistence, registry manipulation, firewall disabling, C2 communication, remote desktop streaming, keylogging, clipboard monitoring, browser data extraction, and cryptocurrency wallet theft.

The findings demonstrate how a RAT can combine privilege escalation, persistence, surveillance, credential theft, and data exfiltration into a single malware framework.

This analysis strengthened my understanding of .NET malware internals, Windows persistence mechanisms, registry-based privilege escalation, C2 communication, and mapping malware capabilities to MITRE ATT&CK.

**Status:** Completed