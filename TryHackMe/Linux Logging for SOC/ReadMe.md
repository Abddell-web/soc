# Linux Logging for SOC : TryHackMe

## 1. Overview

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Room | Linux Logging for SOC |
| Category | Security Operations |
| Role | SOC Analyst : Tier 1 |
| Focus | Linux Log Analysis and Monitoring |
| Status | Completed |

## 2. Introduction

I completed the Linux Logging for SOC room on TryHackMe to develop my practical skills in analysing Linux logs and investigating suspicious activity.

During this exercise, I explored authentication logs, system logs, package manager logs, Bash history, and runtime monitoring with Auditd.

The objective was to understand how Linux records system activity and how SOC analysts can use these logs to identify potential security incidents.

## 3. Tools and Technologies

- **Linux Terminal:** Used to navigate the system and investigate log files.
- **Grep:** Used to filter logs and search for suspicious events.
- **Auditd:** Used to investigate system calls, process execution, and file activity.
- **Ausearch:** Used to search and interpret Auditd events.
- **TryHackMe:** Hands-on cybersecurity training environment.

## 4. Practical Tasks and Investigation

### Task 1 : Understanding Linux Logging

I explored how Linux systems generate and store logs and learned why log analysis is important for SOC operations.

I identified `/var/log/` as the main directory containing many Linux system logs.

I also learned how Linux logs differ from Windows Event Logs, particularly because many Linux logs are stored as plain-text files.

### Task 2 : Working with Text Logs

I investigated general system activity using:

`/var/log/syslog`

I used Linux commands to filter and search log entries, focusing on relevant system events.

**Key concepts practised:**

- Reading Linux system logs.
- Filtering log entries using `grep`.
- Identifying system and kernel messages.
- Understanding time synchronization events.
- Searching logs for relevant indicators.

### Task 3 : Authentication Logs

I explored authentication activity using:

`/var/log/auth.log`

I investigated login and logout events, SSH authentication attempts, and privilege-related activity.

I focused on identifying:

- Successful SSH logins.
- Failed authentication attempts.
- Suspicious login patterns.
- User session creation and termination.
- `sudo` and `su` activity.
- Potential brute-force attempts.

This exercise helped me understand how authentication logs can reveal unauthorized access attempts and suspicious account activity.

### Task 4 : Common Linux Logs

I explored different Linux log sources and their importance during security investigations.

| Log Source | Purpose |
|---|---|
| `/var/log/syslog` | General system activity |
| `/var/log/auth.log` | Authentication and user activity |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dpkg.log` | Package installation and management |
| `/var/log/audit/audit.log` | System auditing events |
| `~/.bash_history` | User command history |

I also examined package manager logs to understand how software installation activity can help identify unexpected system changes.

### Task 5 : Understanding System Calls

I learned how system calls allow applications to interact with the Linux operating system.

I explored why monitoring system calls is useful for security monitoring and how tools such as Auditd can record important system activity.

This helped me understand how SOC analysts can investigate process execution and file access at a deeper level.

### Task 6 : Using Auditd

I investigated Auditd as a Linux runtime monitoring solution.

I examined audit rules and analysed events recorded in:

`/var/log/audit/audit.log`

I used `ausearch` to search for specific audit events and interpret their details.

I focused on:

- Process execution.
- File access and modifications.
- Command-line arguments.
- Process IDs and parent process IDs.
- User IDs and audit user IDs.
- System call activity.
- Suspicious downloaded tools and network-related activity.

I also learned how Auditd can help reconstruct suspicious activity by connecting multiple events.

### Task 7 : Conclusion

I completed the practical exercises and strengthened my understanding of Linux logging and its role in security operations.

## 5. Important Linux Commands

| Command | Purpose |
|---|---|
| `ls -l /var/log` | List available log files |
| `cat /var/log/syslog` | Read system logs |
| `grep "keyword" file` | Search for specific log entries |
| `grep -R "keyword" /var/log` | Search recursively through logs |
| `tail -f file` | Monitor a log file in real time |
| `last` | Review previous login sessions |
| `ausearch -i` | Search and interpret audit events |
| `history` | Display shell command history |

## 6. Key Skills Practised

Through this practical exercise, I improved my understanding of:

- Linux system administration basics.
- Linux log file locations and formats.
- System log analysis.
- Authentication and SSH log investigation.
- Failed login detection.
- Brute-force attack indicators.
- User session monitoring.
- Package installation monitoring.
- Bash history analysis.
- Linux system calls.
- Auditd configuration and event analysis.
- Process execution monitoring.
- File access investigation.
- Log filtering and correlation.
- SOC triage and incident investigation.

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Brute Force | T1110 | Repeated authentication attempts |
| Valid Accounts | T1078 | Use of legitimate or compromised accounts |
| Command and Scripting Interpreter: Unix Shell | T1059.004 | Execution of commands through Unix shells |
| Ingress Tool Transfer | T1105 | Downloading tools or files onto a compromised system |
| System Services | T1569 | Abuse of system services |

## 8. Lessons Learned

This exercise helped me understand that Linux systems contain valuable security evidence across multiple log sources.

I learned that authentication logs can reveal suspicious access, system logs provide information about operating system activity, package logs help track software changes, and Auditd can provide detailed visibility into process execution and file access.

I also improved my ability to use Linux command-line tools to filter large amounts of log data and identify information relevant to a security investigation.

## 9. Conclusion

I successfully completed the Linux Logging for SOC room on TryHackMe.

This practical exercise strengthened my Linux log analysis skills and improved my understanding of how SOC analysts investigate suspicious activity on Linux systems.

The knowledge gained is relevant to SOC Analyst Tier 1 responsibilities, particularly alert triage, authentication monitoring, log analysis, and identifying indicators of compromise.

---

**Author:** SOC Analyst Portfolio Abddell-web
**Focus:** SOC Analysis | Blue Team | Linux Security | Incident Response