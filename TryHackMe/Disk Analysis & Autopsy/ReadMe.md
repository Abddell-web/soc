# TryHackMe  : Disk Analysis & Autopsy

## Overview

This investigation focused on analysing a Windows forensic disk image using **Autopsy** to identify user activity, installed applications, network configuration, suspicious files, and potential signs of compromise.

The investigation involved examining filesystem artifacts, Windows Registry data, browser bookmarks, PowerShell command history, and Windows Defender detection records.

## Investigation Objectives

- Calculate and verify the forensic image hash.
- Identify the computer name and local user accounts.
- Determine the last user to access the system.
- Recover network configuration details.
- Examine installed applications and network monitoring tools.
- Investigate user activity through desktop files and browser artifacts.
- Identify password-related tools and suspicious scripts.
- Locate evidence of attempted privilege escalation and domain controller exploitation.

## Tools Used

- **Autopsy**  : Disk image examination and artifact analysis.
- **Windows Registry analysis**  : System and network configuration.
- **PowerShell history analysis**  : User command execution.
- **Windows Defender logs**  : Detection history and malware artifacts.
- **File search**  : Locating suspicious files and YARA rules.

## Investigation Findings

### 1. Forensic Image Identification

The forensic image was examined in Autopsy, and its container information was reviewed.

**MD5 hash:**

```text
3f08c518adb3b5c1359849657a9b2079
```

### 2. System Information

The computer account name identified in the Windows operating system information was:

```text
DESKTOP-0R59DJ3
```

### 3. User Account Enumeration

The following user accounts were identified:

```text
H4S4N
joshwa
keshav
sandhya
shreya
sivapriya
srini
suba
```

The last user identified through the account access information was:

```text
sivapriya
```

### 4. Network Configuration

The machine's IP address was recovered from the configuration file associated with the installed Look@LAN application.

**IP address:**

```text
192.168.130.216
```

**MAC address:**

```text
08-00-27-2c-c4-b9
```

**Network adapter:**

```text
Intel(R) PRO/1000 MT Desktop Adapter
```

### 5. Network Monitoring Software

The installed network monitoring application was:

```text
Look@LAN
```

Its configuration file contained useful network information, including the machine's IP address and network interface identifier.

This demonstrated the importance of examining application configuration files when standard Windows Registry artifacts do not provide the required information.

### 6. Browser and User Activity

A Google Maps bookmark was recovered from the browser artifacts.

**Coordinates:**

```text
12°52'23.0"N 80°13'25.0"E
```

A user's desktop wallpaper was also examined to identify the person's full name.

**Identified name:**

```text
Anto Joshwa
```

The investigation demonstrated how browser bookmarks, user profile files, and desktop artifacts can provide useful information about system usage.

### 7. PowerShell History Investigation

A file named `shreya.txt` was discovered on the user's desktop.

The associated PowerShell history was examined at:

```text
APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

The original flag recovered from the command history was:

```text
flag{HarleyQuinnForQueen}
```

A PowerShell script named `exploit.ps1` was also identified on the user's desktop.

The script contained the following message:

```text
flag{I-hacked-you}
```

These artifacts provided evidence of PowerShell activity and a potentially suspicious privilege-escalation script.

### 8. Password Recovery Tools

Two password-related tools were identified:

- LaZagne
- Mimikatz

The Mimikatz archive was found in the H4S4N user's Downloads directory:

```text
mimikatz_trunk.zip
```

LaZagne was identified through Windows Defender detection history.

Relevant Defender records were located under:

```text
C:\ProgramData\Microsoft\Windows Defender\Scans\History
```

This investigation highlighted the value of Windows Defender history as a forensic evidence source, particularly when suspicious executables are difficult to locate through ordinary file searches.

### 9. YARA Rule Investigation

A YARA rule file was discovered on the system.

**Author:**

```text
Benjamin DELPY (gentilkiwi)
```

YARA files are used to describe patterns that can help identify malware and other suspicious files.

### 10. Domain Controller Exploit Artifact

A deleted archive associated with a Zerologon exploit was identified in the Sandhya user's Downloads directory.

**Filename:**

```text
2.2.0 20200918 Zerologon encrypted.zip
```

Zerologon is associated with the Netlogon Remote Protocol (MS-NRPC) vulnerability.

The recovered archive name and its location provided evidence of exploit-related material on the workstation. The presence of the archive alone does not establish that the exploit was successfully executed.

## Key Findings Summary

| Investigation Area | Finding |
|---|---|
| Forensic image MD5 | `3f08c518adb3b5c1359849657a9b2079` |
| Computer name | `DESKTOP-0R59DJ3` |
| Last user identified | `sivapriya` |
| IP address | `192.168.130.216` |
| MAC address | `08-00-27-2c-c4-b9` |
| Network adapter | Intel(R) PRO/1000 MT Desktop Adapter |
| Network monitoring tool | Look@LAN |
| Wallpaper identity | Anto Joshwa |
| PowerShell history flag | `flag{HarleyQuinnForQueen}` |
| Script message | `flag{I-hacked-you}` |
| Password tools | LaZagne, Mimikatz |
| YARA author | Benjamin DELPY (gentilkiwi) |
| Exploit archive | `2.2.0 20200918 Zerologon encrypted.zip` |

## MITRE ATT&CK Mapping

| Technique | Description | Investigation Relevance |
|---|---|---|
| T1059.001 | PowerShell | PowerShell command history and script artifacts |
| T1003 | OS Credential Dumping | Mimikatz and LaZagne artifacts |
| T1068 | Exploitation for Privilege Escalation | Presence of a privilege-escalation script |
| T1190 | Exploit Public-Facing Application | Not established by the recovered artifacts; omitted from confirmed findings |

*The presence of tools and exploit-related files does not prove that credential dumping or successful exploitation occurred. The mappings describe investigative leads and potential behaviours.*

## Recommended Defensive Actions

1. Review PowerShell command history and enable Script Block Logging.
2. Monitor for suspicious use of credential-dumping tools such as Mimikatz and LaZagne.
3. Investigate unexpected PowerShell scripts and privilege-escalation attempts.
4. Monitor Windows Defender detection history and preserve relevant records.
5. Investigate exploit archives and suspicious files found in user Downloads directories.
6. Maintain current Windows security updates, particularly for domain controller vulnerabilities.
7. Restrict administrative privileges using least-privilege principles.
8. Preserve forensic images and calculate hashes to maintain evidence integrity.

## Skills Demonstrated

- Digital forensics and disk image analysis
- Autopsy investigation
- Windows Registry examination
- User account enumeration
- Network artifact recovery
- Browser artifact analysis
- PowerShell history investigation
- Windows Defender log analysis
- Malware tool identification
- YARA rule investigation
- Exploit artifact identification
- Evidence correlation and documentation

## Conclusion

I completed a Windows disk forensics investigation using Autopsy and examined multiple sources of evidence, including Registry artifacts, user profiles, browser bookmarks, PowerShell history, and Windows Defender records.

The investigation identified system and network information, recovered user activity artifacts, discovered password-related tools, and located a Zerologon exploit archive.

This exercise strengthened my ability to investigate Windows systems, correlate forensic artifacts, and distinguish evidence of suspicious activity from proof of successful compromise.

**Status:** Completed

**Platform:** TryHackMe

**Tools:** Autopsy, Windows Registry artifacts, PowerShell history, Windows Defender

**Focus:** Digital Forensics and Blue Team Investigation