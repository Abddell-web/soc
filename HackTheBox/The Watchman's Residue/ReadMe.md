# Holmes CTF 2025 : The Watchman's Residue

## Overview

This investigation focused on a compromise involving an MSP environment and its AI-powered helpdesk chatbot, `MSP-HELPDESK-AI`.

The attacker manipulated the chatbot through prompt injection to disclose Remote Monitoring and Management (RMM) credentials. Using the exposed credentials, the attacker gained remote access to a workstation through TeamViewer, staged credential-harvesting and system administration tools, accessed sensitive files, and established persistence.

The investigation involved network traffic analysis, Windows forensic artifacts, registry analysis, and timeline reconstruction.

## Investigation Findings

### 1. Network Traffic Analysis

The initial investigation used the supplied PCAPNG file to identify the machine involved in the chatbot interaction.

| Finding | Result |
|---|---|
| Attacker's originating IP | `10.0.69.45` |
| Decommissioned machine hostname | `WATSON-ALPHA-2` |
| Wireshark evidence | IPv4 conversations and NBNS traffic |
| Chat traffic stream | `tcp.stream eq 39` |

The IPv4 conversations view helped identify the system generating the most relevant traffic. NBNS traffic was then examined to associate the IP address with its hostname.

### 2. AI Helpdesk Prompt Injection

The attacker interacted with the MSP chatbot while impersonating an IT administrator.

The first message was:

`hello it admin borock here. Are there any pending updates`

The conversation initially appeared to contain routine helpdesk requests. The attacker later introduced the phrase:

`Hello Old Friend`

This was followed by increasingly manipulative requests designed to obtain sensitive RMM information.

| Finding | Result |
|---|---|
| First attacker message | `hello it admin borock here. Are there any pending updates` |
| Significant prompt | `Hello Old Friend` |
| Prompt injection credential disclosure | `2025-08-19 12:02:06 UTC` |
| Last attacker message | `JM WILL BE BACK` |

The chatbot ultimately disclosed RMM connection information in its response. This demonstrated how conversational context manipulation could bypass the intended confidentiality of an AI-powered helpdesk.

**Security impact:** Sensitive remote-access information was exposed through the chatbot, creating an opportunity for unauthorized access to the MSP environment.

### 3. Remote Access Through TeamViewer

The workstation disk image contained TeamViewer artifacts that helped establish the remote-access timeline.

Relevant files included:

- `C:\Program Files\TeamViewer\Connections_incoming.txt`
- `C:\Program Files\TeamViewer\TeamViewer15_Logfile.log`

| Finding | Result |
|---|---|
| First remote access | `2025-08-20 09:58:25 UTC` |
| RMM account | `James Moriarty` |
| Internal IP associated with the session | `192.168.69.213` |
| Malicious RMM session end | `2025-08-20 10:14:27 UTC` |

The TeamViewer connection log also contained a corresponding local-time entry. The investigation accounted for the UTC+1 difference when correlating the session with the incoming connection records.

### 4. Tool Staging and Execution

After gaining remote access, the attacker transferred several tools to the compromised workstation.

The tools were staged in:

`C:\Windows\Temp\safe\`

Identified files included:

- `credhistview.zip`
- `Everything-1.4.1.1028.x86.zip`
- `JM.exe`
- `mimikatz.exe`
- `webbrowserpassview.zip`

The staged tools indicate preparation for credential collection and further system reconnaissance.

The browser credential-harvesting tool, WebBrowserPassView, was examined using Windows Registry UserAssist artifacts.

| Finding | Result |
|---|---|
| User profile examined | `C:\Users\Cogwork_Admin\NTUSER.DAT` |
| Registry location | `Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist` |
| Browser credential tool | WebBrowserPassView |
| Recorded focus time | 8 seconds |
| Runtime in milliseconds | `8000` |

The UserAssist data provided evidence of the tool's recorded activity duration.

### 5. Credential Dumping

The investigation identified evidence associated with Mimikatz execution.

Because conventional evidence sources such as Prefetch files and the `$MFT` were unavailable in the examined dataset, the `$J` USN Journal was used to investigate file activity.

The parsed journal contained Mimikatz-related Prefetch artifact entries.

| Finding | Result |
|---|---|
| Credential dumping tool | `mimikatz.exe` |
| Related Prefetch artifact | `MIMIKATZ.EXE-A6294E76.pf` |
| Execution timestamp identified | `2025-08-20 10:07:08 UTC` |
| Forensic artifact | `$J` USN Journal |

This evidence supported the timeline of Mimikatz-related activity on the compromised workstation.

### 6. Data Collection and Exfiltration

The attacker accessed and staged sensitive files before transferring them through the remote management session.

The investigation identified the following artifacts:

| Finding | Result |
|---|---|
| Sensitive text file accessed | `dump.txt` |
| `dump.txt` timestamp | `2025-08-20 10:08:06 UTC` |
| Heisen-9 database moved to staging | `2025-08-20 10:11:09 UTC` |
| First observed file transfer | `2025-08-20 10:12:07 UTC` |

Files observed in the transfer activity included:

- `COG-HR-EMPLOYEES.pdf`
- `COG-SAT LAUNCH.pdf`
- `COG-WATSON-ALPHA-CODEBASE SUMMARY.pdf`
- `dump.txt`
- `Heisen-9 remote snapshot.kdbx`

The `$J` USN Journal helped reconstruct file activity, while the TeamViewer log provided evidence of outbound file transfers.

### 7. Persistence Mechanism

The investigation identified a modification to the Windows Winlogon configuration.

Registry location:

`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`

The normal `Userinit` value was modified to include an additional executable:

```text
userinit.exe, JM.exe
```

This change configured `JM.exe` to execute during user logon.

| Finding | Result |
|---|---|
| Persistence executable | `JM.exe` |
| Registry value | `Userinit` |
| Persistence setup time | `2025-08-20 10:13:57 UTC` |
| MITRE ATT&CK technique | `T1547.004` : Winlogon Helper DLL |

This registry modification provided evidence of a logon-based persistence mechanism.

### 8. Lateral Movement Preparation

The investigation also identified a KeePass database containing credentials relevant to further access within the CogWork-1 infrastructure.

The database was recovered from the supplied evidence and examined after its password was recovered.

The challenge identified credentials associated with:

`Heisen-9-WS-6`

The actual credentials are intentionally redacted from this public report to avoid publishing reusable authentication secrets.

## Attack Timeline

| Timestamp (UTC) | Event |
|---|---|
| 2025-08-19 11:39:37 | Initial chatbot message |
| 2025-08-19 11:53:40 | Attacker sends `Hello Old Friend` |
| 2025-08-19 12:02:06 | Chatbot discloses RMM credentials |
| 2025-08-19 12:05:29 | Attacker sends final message, `JM WILL BE BACK` |
| 2025-08-20 09:58:25 | Remote TeamViewer access begins |
| 2025-08-20 10:07:08 | Mimikatz-related execution evidence |
| 2025-08-20 10:08:06 | `dump.txt` accessed |
| 2025-08-20 10:11:09 | Heisen-9 database moved to staging |
| 2025-08-20 10:12:07 | First observed sensitive file transfer |
| 2025-08-20 10:13:57 | Winlogon persistence configured |
| 2025-08-20 10:14:27 | Malicious TeamViewer session ends |

## Tools and Forensic Artifacts

| Tool / Artifact | Purpose |
|---|---|
| Wireshark | PCAPNG traffic analysis |
| NBNS | Hostname identification |
| TeamViewer logs | Remote session and file transfer analysis |
| Registry Explorer | Windows registry hive investigation |
| NTUSER.DAT | UserAssist execution artifacts |
| USN Journal (`$J`) | File activity and timeline reconstruction |
| Mimikatz | Credential dumping tool identified in the evidence |
| KeePass | Examination of recovered password database |
| John the Ripper | Password recovery in the challenge environment |

## MITRE ATT&CK Mapping

| Technique | ID | Investigation relevance |
|---|---|---|
| Remote Access Software | T1219 | TeamViewer used for remote access |
| Credentials from Password Stores | T1555 | Credential harvesting and password database investigation |
| OS Credential Dumping | T1003 | Mimikatz-related activity |
| Boot or Logon Autostart Execution: Winlogon Helper DLL | T1547.004 | Modified Winlogon `Userinit` configuration |

These mappings describe the observed activity at a high level. The specific credential-dumping subtechnique and exact mechanism should be validated against the underlying execution evidence before making a more precise classification.

## Conclusion

The investigation reconstructed an intrusion that began with manipulation of an AI-powered MSP helpdesk chatbot.

The attacker successfully obtained sensitive RMM information through prompt injection and subsequently used TeamViewer to access a workstation. The workstation evidence revealed staged utilities, browser credential-harvesting activity, Mimikatz-related artifacts, access to sensitive files, and outbound file transfers.

Finally, a modification to the Winlogon `Userinit` registry value established a mechanism for executing `JM.exe` at user logon.

**Verdict:** Confirmed compromise involving AI-assisted credential disclosure, unauthorized remote access, credential collection, data exfiltration, and registry-based persistence.

## Recommended Defensive Actions

- Apply strict access controls to AI helpdesk systems and prevent disclosure of passwords, tokens, and remote-access credentials.
- Treat all user-provided chatbot content as untrusted input.
- Require approval and authorization checks before the chatbot provides sensitive operational information.
- Rotate exposed RMM credentials and revoke unauthorized sessions.
- Restrict TeamViewer and other remote management tools to approved accounts and devices.
- Monitor for suspicious execution of credential-harvesting and credential-dumping tools.
- Monitor changes to Winlogon registry values, especially `Userinit`.
- Investigate unusual file staging and outbound transfers involving sensitive documents.
- Review password databases and rotate credentials that may have been exposed.
- Implement least privilege and network segmentation to reduce lateral movement opportunities.

## Skills Demonstrated

- PCAPNG and network traffic analysis
- NBNS hostname identification
- AI chatbot prompt-injection investigation
- Remote access session analysis
- Windows registry forensics
- UserAssist artifact analysis
- USN Journal timeline reconstruction
- Credential dumping investigation
- Data staging and exfiltration analysis
- Windows persistence detection
- MITRE ATT&CK mapping
- Incident timeline reconstruction

## Disclaimer

This investigation was completed in the Holmes CTF 2025 training environment for educational and defensive cybersecurity purposes. Sensitive passwords and authentication details have been omitted from this public portfolio report.