# Sherlock : Unit42 | Hack The Box

## 1. Overview

| Category | Details |
|---|---|
| Platform | Hack The Box |
| Challenge | Unit42 |
| Category | Digital Forensics and Incident Response (DFIR) |
| Difficulty | Very Easy |
| Role | SOC Analyst : Tier 1 |
| Main Tool | Sysmon |
| Log Format | Windows EVTX |
| Status | Completed |

## 2. Introduction

I completed the Unit42 Sherlock challenge on Hack The Box to improve my Windows forensic investigation and incident response skills.

The scenario focused on analysing suspicious activity on a Windows system using Sysmon logs. The investigation was inspired by a campaign involving a backdoored version of UltraVNC used by attackers to maintain access to compromised systems.

My objective was to investigate the initial infection, identify the malicious executable, trace its delivery source, analyse file activity, and reconstruct the process and network activity using Windows event logs.

## 3. Tools and Technologies

- **Hack The Box:** Hands-on DFIR investigation platform.
- **Sysmon:** Used to investigate process creation, file activity, DNS queries, network connections, and process termination.
- **Windows Event Viewer:** Used to inspect Windows event logs.
- **EvtxECmd:** Used to parse Windows EVTX files.
- **Timeline Explorer:** Used to organise and analyse parsed event data.
- **VirusTotal:** Used as an additional resource for investigating suspicious file hashes.

## 4. Investigation Process

### Step 1 : Analysing Sysmon Logs

I started by examining the provided Windows Sysmon Operational event log.

I focused on identifying relevant Sysmon Event IDs to reconstruct the infection activity.

Important events included:

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 2 | File creation time changed |
| 3 | Network connection |
| 5 | Process terminated |
| 11 | File created |
| 22 | DNS query |

### Step 2 : Investigating File Creation Events

I filtered the Sysmon logs for Event ID `11` to identify file creation activity.

This helped me understand which files were created during the suspicious execution sequence.

**Finding:**

- Total Event ID 11 records: `56`

### Step 3 : Identifying the Malicious Executable

I investigated Event ID `1`, which records process creation activity.

I examined executable paths, command-line information, and process details to identify the suspicious program.

I identified an executable running from the user's Downloads directory with a double file extension.

**Malicious executable:**

`C:\Users\CyberJunkie\Downloads\Preventivo24.02.14.exe.exe`

This executable was identified as the initial malicious file associated with the infection.

### Step 4 : Identifying the Malware Distribution Source

I examined Sysmon Event ID `22` to investigate DNS queries and identify domains accessed before the malicious executable was launched.

The investigation revealed that the malware was distributed through:

**Cloud storage service:** Dropbox

This helped establish the likely delivery source of the suspicious executable.

### Step 5 : Investigating File Timestamp Manipulation

I investigated Sysmon Event ID `2`, which records changes to file creation timestamps.

This activity can indicate timestomping, a technique attackers may use to make files appear older and complicate forensic investigations.

I identified the timestamp applied to a PDF file.

**Modified timestamp:**

`2024-01-14 08:10:06`

This finding demonstrated the importance of comparing file timestamps with the surrounding event timeline.

### Step 6 : Identifying Dropped Files

I searched the Sysmon logs for the file `once.cmd` and examined Event ID `11`.

I identified the original location of the file within the user's AppData directory.

**Full file path:**

`C:\Users\CyberJunkie\AppData\Roaming\Photo and Fax Vn\Photo and vn 1.1.2\install\F97891C\WindowsVolume\Games\once.cmd`

This helped identify additional files associated with the suspicious installation activity.

### Step 7 : Investigating DNS Activity

I examined Sysmon Event ID `22` to identify the domain contacted by the malicious process.

The investigation revealed a DNS query for a domain commonly used as a connectivity test.

**Domain:**

`www.example.com`

This activity provided another indicator for reconstructing the malware's network behaviour.

### Step 8 : Investigating Network Connections

I examined Sysmon Event ID `3`, which records network connection activity.

I correlated the network event with the suspicious process to identify the destination IP address.

**Destination IP address:**

`93.184.216.34`

This helped establish the network activity associated with the malicious execution sequence.

### Step 9 : Identifying Process Termination

Finally, I investigated Sysmon Event ID `5` to determine when the malicious process terminated.

I examined the event timestamp and correlated it with the previously identified process activity.

**Process termination timestamp:**

`2024-02-14 03:41:58`

This helped complete the reconstruction of the suspicious execution sequence.

## 5. Investigation Findings

| Investigation Question | Finding |
|---|---|
| Number of Event ID 11 records | `56` |
| Malicious executable | `C:\Users\CyberJunkie\Downloads\Preventivo24.02.14.exe.exe` |
| Cloud storage service | `Dropbox` |
| Modified PDF timestamp | `2024-01-14 08:10:06` |
| Location of `once.cmd` | `C:\Users\CyberJunkie\AppData\Roaming\Photo and Fax Vn\Photo and vn 1.1.2\install\F97891C\WindowsVolume\Games\once.cmd` |
| DNS query | `www.example.com` |
| Destination IP address | `93.184.216.34` |
| Process termination time | `2024-02-14 03:41:58` |

## 6. Attack Timeline

| Activity | Evidence |
|---|---|
| Malware distribution | Dropbox |
| Initial suspicious executable | `Preventivo24.02.14.exe.exe` |
| Process execution | Sysmon Event ID 1 |
| File creation and modification | Sysmon Event IDs 11 and 2 |
| DNS activity | Sysmon Event ID 22 |
| Network connection | Sysmon Event ID 3 |
| Process termination | Sysmon Event ID 5 |

Correlating these events helped me understand the sequence of suspicious activity on the Windows system.

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| User Execution: Malicious File | T1204.002 | Execution of a malicious file by a user |
| Ingress Tool Transfer | T1105 | Transferring tools or files into a compromised environment |
| Masquerading | T1036 | Disguising malicious files to appear legitimate |
| File and Directory Discovery | T1083 | Discovering files and directories |
| System Time Modification | T1070.006 | Modifying file timestamps to evade detection |

## 8. Detection and Remediation Recommendations

Based on this investigation, I recommend:

1. Monitor process creation events for suspicious executables launched from Downloads and temporary directories.
2. Investigate files with misleading or unusual extensions.
3. Monitor unexpected downloads from cloud storage services.
4. Review Sysmon Event ID `2` for suspicious file timestamp modifications.
5. Correlate process creation, file creation, DNS, and network connection events.
6. Investigate unusual DNS queries and unexpected outbound connections.
7. Use file hashes and trusted threat intelligence sources to assess suspicious executables.
8. Review endpoint activity for signs of unauthorised remote access software.
9. Isolate affected systems and preserve forensic evidence when compromise is confirmed.

## 9. Lessons Learned

Through this practical exercise, I improved my understanding of:

- Windows digital forensics.
- Sysmon event analysis.
- EVTX log parsing.
- Process creation investigation.
- File creation monitoring.
- File timestamp manipulation.
- DNS query analysis.
- Network connection investigation.
- Malware delivery through cloud storage.
- Suspicious executable identification.
- Process termination analysis.
- Event correlation and timeline reconstruction.
- MITRE ATT&CK mapping.
- Incident response documentation.

## 10. Conclusion

I successfully completed the Unit42 Sherlock challenge on Hack The Box.

This exercise strengthened my ability to investigate Windows endpoint activity using Sysmon logs and helped me understand how to reconstruct a malware infection through process, file, DNS, and network events.

These skills are directly relevant to SOC Analyst Tier 1 responsibilities, particularly alert triage, endpoint investigation, identifying indicators of compromise, and documenting incident findings.

## References

- [Hack The Box – Sherlocks](https://www.hackthebox.com/hacker/sherlocks)
- [Microsoft Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [VirusTotal](https://www.virustotal.com/)

---

**Author:** SOC Analyst Portfolio Abddell-web
**Focus:** SOC Analysis | Blue Team | DFIR | Windows Forensics | Malware Investigation