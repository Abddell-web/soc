# Windows Logging for SOC – TryHackMe

## 1. Overview

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Room | Windows Logging for SOC |
| Category | Security Operations |
| Role | SOC Analyst – Tier 1 |
| Focus | Windows Event Logs, PowerShell Logging |
| Status | Completed |

## 2. Introduction

I completed the Windows Logging for SOC room on TryHackMe to improve my understanding of Windows logging and how SOC analysts use event logs to investigate suspicious activities.

During this practical exercise, I explored different Windows log sources, analysed authentication events, investigated user account modifications, examined process execution, and reviewed network activity.

I also investigated PowerShell command history to understand how attackers may use legitimate Windows tools during an intrusion.

## 3. Tools and Technologies

- **Windows Event Viewer:** Used to access and analyse Windows event logs.
- **Windows Security Logs:** Used to investigate authentication attempts and user management activity.
- **PowerShell:** Examined command execution and PowerShell history.
- **TryHackMe:** Hands-on cybersecurity training environment.

## 4. Investigation and Practical Tasks

### Task 1  Understanding Windows Logging

I learned how Windows records system and user activities in event logs.

I explored the importance of logging for:

- Incident response
- Threat hunting
- Security monitoring
- Alert investigation
- Identifying suspicious activities

I also learned how to access Windows Event Viewer and navigate different log categories.

**Key finding:**

- Event ID `4624` – Successful logon.

### Task 2 – Security Logs: Authentication

I investigated Windows authentication events to identify suspicious login attempts.

I focused on:

- Event ID `4624` – Successful logon.
- Event ID `4625` – Failed logon.

I analysed login attempts and identified indicators of brute-force activity and suspicious Remote Desktop Protocol (RDP) access.

**Investigation findings:**

| Question | Finding |
|---|---|
| Attacker IP address | `10.10.53.248` |
| Compromised account | `Administrator` |
| Malicious RDP Logon ID | `0x183C36D` |

This task helped me understand how repeated failed logins followed by a successful authentication can indicate a compromised account.

### Task 3  Security Logs: User Management

I investigated Windows user management events to identify suspicious account creation and privilege modifications.

I focused on identifying newly created accounts and checking whether they were added to privileged groups.

**Investigation findings:**

| Question | Finding |
|---|---|
| Account created by the attacker | `svc_sysrestore` |
| Privileged group 1 | `Backup Operators` |
| Privileged group 2 | `Remote Desktop Users` |
| Logon ID correlation | `Yea` |

I learned how correlating Logon IDs can help connect account changes to the authentication session responsible for them.

### Task 4 : Process Monitoring

I focused on Event ID `1`, which records process creation.

I examined:

- Process names and executable paths.
- Process IDs.
- File hashes.
- User context and Logon IDs.

**Investigation finding:**

The browser used by the user was:

`Google Chrome`

I also identified a downloaded executable:

`C:\Users\sarah.miller\Downloads\ckjg.exe`

The download source was:

`http://gettsveriff.com/bgj3/ckjg.exe`

This exercise helped me understand how process creation logs can reveal suspicious downloads and potentially malicious execution chains.

### Task 5: Files and Network Activity

I investigated additional events to understand how malware can modify files and communicate with external infrastructure.

I examined:

- File creation activity.
- Network connections.
- DNS queries.
- Process IDs.
- Suspicious external destinations.

**Investigation findings:**

| Question | Finding |
|---|---|
| Persistence file | `C:\Users\sarah.miller\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\DeleteApp.url` |
| Command and Control IP and port | `193.46.217.4:7777` |
| Associated domain | `hkfasfsafg.click` |

I learned how correlating events can help identify malware persistence mechanisms and suspicious network communications.

### Task 6 – PowerShell Logging

I investigated how PowerShell activity can be monitored and why process creation logs alone may not provide enough visibility into commands executed within a PowerShell session.

I examined the PowerShell history file:

`C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt`

**Investigation findings:**

| Question | Finding |
|---|---|
| First PowerShell command | `Get-ComputerInfo` |
| First command date | May 18, 2025 |
| Identified flag | `THM{it_was_me!}` |

This task helped me understand how PowerShell history can provide useful evidence during an investigation, while also recognising that it does not record command output or every possible execution method.

## 5. Important Windows Event IDs

| Event ID | Description | SOC Use |
|---|---|---|
| 4624 | Successful logon | Identify successful authentication |
| 4625 | Failed logon | Detect brute-force attempts |
| 4720 | User account created | Detect suspicious account creation |
| 4732 | Member added to a security-enabled local group | Identify privilege changes |

## 6. Key Skills Practised

Through this practical exercise, I improved my understanding of:

- Windows Event Viewer.
- Windows Security Event Logs.
- Authentication monitoring.
- Failed and successful login analysis.
- Brute-force attack investigation.
- RDP logon analysis.
- User account management events.
- Privilege escalation indicators.
- Process and parent-process correlation.
- Malware download investigation.
- File and network activity analysis.
- DNS and Command and Control identification.
- Windows persistence mechanisms.
- PowerShell command history analysis.
- Log correlation and incident investigation.

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Brute Force | T1110 | Repeated authentication attempts |
| Valid Accounts | T1078 | Use of legitimate or compromised accounts |
| Remote Services: RDP | T1021.001 | Remote Desktop Protocol access |
| Create Account | T1136 | Creation of an account |
| Boot or Logon Autostart Execution | T1547 | Persistence through startup mechanisms |
| Command and Scripting Interpreter: PowerShell | T1059.001 | PowerShell command execution |

## 8. Lessons Learned

This exercise helped me understand the importance of Windows logging in day-to-day SOC operations.

I learned that individual events may not provide enough information to understand an attack. By correlating authentication events, process activity, file modifications, and network connections, an analyst can build a clearer picture of suspicious activity.

I also gained practical experience identifying brute-force attempts, suspicious account modifications, malicious processes, persistence indicators, and potentially malicious network communications.

## 9. Conclusion

**Status: Completed**

I successfully completed the Windows Logging for SOC practical room on TryHackMe.

This exercise strengthened my foundational knowledge of Windows logging and improved my ability to investigate suspicious activity using Event Viewer, Security Logs, and PowerShell history.

These skills are important for SOC Analyst Tier 1 responsibilities, particularly alert triage, event investigation, identifying indicators of compromise, and documenting findings.

---

**Author:** SOC Analyst Portfolio Abddell-web
**Focus:** SOC Analysis | Blue Team | Windows Security | Incident Response