# TryHackMe : Mayhem

## Overview

**Mayhem** is a TryHackMe Blue Team investigation focused on network traffic analysis, malware investigation, and Command and Control (C2) communication.

The investigation involved analysing a packet capture in Wireshark, identifying a compromised Windows host, extracting a suspicious executable, and investigating network traffic associated with the Havoc C2 framework.

The main objective was to reconstruct the attacker's activity and recover evidence from encrypted C2 communications.

## Investigation Objectives

- Identify the compromised host and suspected attacker/C2 server.
- Analyse HTTP traffic and identify downloaded files.
- Extract and investigate a suspicious executable.
- Identify the Command and Control framework.
- Understand the structure of Havoc C2 network communications.
- Decrypt relevant C2 traffic to recover attacker activity.
- Identify account and file-related evidence.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Network traffic and packet analysis |
| TCP Follow Stream | Inspect HTTP communication |
| HTTP Object Export | Extract transferred executables |
| VirusTotal | Investigate suspicious files |
| Strings | Identify embedded strings and references in executables |
| CyberChef | Decrypt captured C2 traffic |
| Havoc C2 | Understand the identified C2 framework |
| Python | Review Havoc packet parsing logic |
| MITRE ATT&CK | Map observed attacker techniques |

## Investigation Process

### 1. Analysing the Packet Capture

I started by extracting the supplied archive and opening the packet capture in Wireshark.

The traffic revealed communication between two internal hosts:

- Suspected compromised host: `10.0.2.38`
- Suspected attacker/C2 server: `10.0.2.37`

The compromised host requested a PowerShell script named `install.ps1` from the second host.

Following the HTTP stream revealed that the script downloaded an executable named `notepad.exe`.

The executable was saved to:

```text
C:\Users\paco\Downloads\notepad.exe
```

The script used `Invoke-WebRequest` and the .NET `WebClient` download functionality to retrieve the file.

### 2. Extracting the Suspicious Executable

I used Wireshark's HTTP object export functionality to extract `notepad.exe` from the packet capture.

The extracted executable was then inspected using strings analysis.

During this investigation, I identified a reference to another executable:

```text
demon.x64.exe
```

This provided an important lead for identifying the malware and its associated Command and Control framework.

### 3. Investigating the Malware

I investigated the suspicious executable using VirusTotal.

The analysis and community information associated with the executable pointed toward **Havoc C2**, a post-exploitation Command and Control framework.

The network traffic also showed the compromised host communicating with the suspected C2 server after the executable was retrieved and executed.

### 4. Understanding Havoc C2 Communication

To investigate the C2 traffic, I examined the Havoc communication structure and its packet format.

The analysis identified several important characteristics:

- Havoc agents communicate with the C2 server over HTTP or HTTPS.
- The initial agent registration message uses the `DEMON_INIT` command.
- The initial message contains information required to decrypt subsequent communication.
- The C2 communication uses AES encryption in CTR mode.
- Subsequent requests and responses contain encrypted command and response data.

Understanding this structure made it possible to analyse the captured traffic beyond the visible HTTP metadata.

### 5. Identifying the Initialisation Packet

I examined the initial relevant POST request in the packet capture.

The packet header contained a command identifier that converted to decimal value `99`.

This corresponded to:

```text
DEMON_INIT
```

The initialisation packet contained the AES key and initialization vector required to decrypt the relevant session traffic.

The investigation established these packet structure details:

| Field | Size |
|---|---:|
| Payload size | 4 bytes |
| Magic bytes | 4 bytes |
| Agent ID | 4 bytes |
| Command ID | 4 bytes |
| Memory ID | 4 bytes |
| Total header | 20 bytes |

The AES encryption parameters identified were:

- Encryption algorithm: AES
- Mode: CTR
- Key size: 32 bytes
- IV size: 16 bytes

I used CyberChef to decrypt the relevant payloads after identifying the required session information.

### 6. Filtering Relevant C2 Traffic

I used a Wireshark display filter to reduce unnecessary HTTP traffic and focus on packets containing useful C2 data.

The investigation excluded communication on port `1337` and filtered out empty or routine check-in messages.

This helped focus the analysis on packets containing encrypted commands and responses rather than repetitive communication without useful payload data.

### 7. Recovering Host and User Information

After decrypting the relevant C2 messages, I recovered information about the user context under which the attacker was operating.

**Finding:**

- User SID: `S-1-5-21-679395392-3966376528-1349639417-1103`

I also recovered the server's link-local IPv6 address.

**Finding:**

```text
fe80::e134:1b0c:c8d5:3020%6
```

The interface scope identifier `%6` is part of the address representation and should be preserved when documenting the exact finding.

### 8. Detecting Account Creation

Further analysis of decrypted C2 traffic revealed that the attacker added a new account as a persistence mechanism.

**Finding:**

- Account username: `administrato:WfD3hz3AXZ4n`
- Password: Not disclosed in the reference material

The account creation activity was an important indicator of an attempt to maintain access to the compromised system.

### 9. Identifying the Important File

The decrypted traffic also revealed that the attacker searched for an important file on the compromised host.

**Finding:**

```text
C:\Users\paco\Desktop\Files\clients.csv
```

This file was relevant to the investigation because it contained a flag requested by the challenge.

The flag values are intentionally not reproduced in this report.

## Key Findings

| Investigation Item | Finding |
|---|---|
| Compromised host | `10.0.2.38` |
| Suspected attacker/C2 server | `10.0.2.37` |
| Initial script | `install.ps1` |
| Downloaded executable | `notepad.exe` |
| Download destination | `C:\Users\paco\Downloads\notepad.exe` |
| Additional executable reference | `demon.x64.exe` |
| Identified C2 framework | Havoc C2 |
| C2 initialisation command | `DEMON_INIT` |
| Initialisation command ID | `99` |
| Encryption algorithm | AES-256-CTR |
| User SID | `S-1-5-21-679395392-3966376528-1349639417-1103` |
| Server link-local IPv6 | `fe80::e134:1b0c:c8d5:3020%6` |
| Newly created account | `administrato` |
| Important file | `C:\Users\paco\Desktop\Files\clients.csv` |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1105 | Ingress Tool Transfer | Download of the suspicious executable from the attacker-controlled host |
| T1059.001 | PowerShell | Execution of the PowerShell download script |
| T1071.001 | Web Protocols | HTTP-based C2 communication |
| T1136.001 | Create Account: Local Account | Creation of a new local account for persistence |

These mappings describe the observed behaviour and should be treated as investigative classifications rather than proof of every possible technique used by the attacker.

## Security Recommendations

- Monitor unexpected HTTP downloads from internal or untrusted hosts.
- Investigate suspicious executables disguised as legitimate Windows applications.
- Use endpoint detection tools to identify unusual process execution and command-line activity.
- Monitor outbound connections to suspicious IP addresses and unusual services.
- Inspect PowerShell execution and script download activity.
- Monitor account creation and unexpected changes to local accounts.
- Use network monitoring to identify unusual encrypted C2 communication patterns.
- Preserve packet captures and endpoint logs for incident investigation.
- Apply network segmentation and restrict unnecessary outbound connections.

## Skills Demonstrated

- Network traffic analysis with Wireshark
- HTTP stream investigation
- Packet capture analysis
- Executable extraction from network traffic
- Basic malware investigation
- VirusTotal analysis
- Havoc C2 protocol analysis
- AES-CTR encrypted traffic analysis
- CyberChef decryption
- Windows host investigation
- Account persistence detection
- MITRE ATT&CK mapping
- Digital Forensics and Incident Response (DFIR)

## Conclusion

I completed the Mayhem investigation by analysing network traffic, extracting a suspicious executable, and investigating communications associated with the Havoc C2 framework.

The investigation identified the suspected compromised host, the attacker-controlled server, the downloaded executable, and the encrypted C2 communication structure. By examining the initialisation packet and decrypting relevant traffic, I recovered the user SID, server IPv6 address, evidence of account creation, and the path of an important file on the compromised system.

This challenge strengthened my understanding of packet analysis, malware investigation, encrypted C2 traffic, and the importance of correlating network evidence during a Blue Team investigation.

---

**Platform:** TryHackMe  
**Challenge:** Mayhem  
**Category:** Blue Team / DFIR  
**Focus:** Network Forensics | Malware Analysis | Havoc C2 | Encrypted Traffic

*This documentation is for educational and defensive cybersecurity purposes.*