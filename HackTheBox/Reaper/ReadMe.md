# Hack The Box Sherlock  : Reaper

## Overview

This investigation focused on a suspicious Windows logon event detected by a SIEM alert.

The alert identified a mismatch between the source IP address and the workstation name associated with an authentication attempt. I investigated the provided network capture and Windows event logs to identify the unknown device, determine which account was compromised, and reconstruct the suspicious authentication activity.

The investigation highlighted the use of NTLM authentication and an apparent NTLM relay attack involving SMB traffic.

## Investigation Objectives

- Identify the IP addresses of the two Forela workstations.
- Identify the user account whose authentication hash was captured.
- Determine the IP address of the unknown device.
- Identify the network share accessed by the victim account.
- Recover the source port and Logon ID associated with the malicious session.
- Correlate the workstation hostname with the source IP address.
- Establish the UTC timestamp of the suspicious logon.
- Identify the SMB share accessed during the authentication process.

## Tools Used

- **Wireshark**  : Network traffic and protocol analysis.
- **Windows Security Event Logs**  : Authentication and network share access investigation.
- **SMB2 filtering**  : Identifying suspicious SMB communication.
- **NBNS filtering**  : Identifying workstation name registrations and unknown devices.
- **Event ID 5140 analysis**  : Investigating network share access.
- **Log correlation**  : Matching network evidence with Windows authentication events.

## Investigation Findings

### 1. Workstation Identification

I examined NetBIOS Name Service (NBNS) traffic in Wireshark to identify the IP addresses associated with the Forela workstations.

**Forela-Wkstn001:**

```text
172.17.79.129
```

**Forela-Wkstn002:**

```text
172.17.79.136
```

These addresses established the expected workstation-to-IP mappings needed to investigate the SIEM alert.

### 2. Compromised User Account

I investigated SMB2 traffic originating from the unknown device and identified successful authentication activity involving the following account:

```text
arthur.kyle
```

The Windows audit logs also contained a suspicious NTLM authentication event associated with this account.

This indicated that the account's authentication material had been captured and subsequently used during the suspicious activity.

### 3. Unknown Device Identification

The unknown device was identified through NBNS and SMB traffic analysis.

**Attacker IP address:**

```text
172.17.79.135
```

The device was not one of the expected Forela workstation addresses.

Further investigation of its SMB traffic showed authentication activity using the compromised account.

### 4. Network Share Accessed by the Victim

The investigation identified the following network share as the share navigated by the victim account:

```text
\\DC01\Trip
```

The SMB2 Tree Connect response indicated an error associated with the share access attempt.

This artifact helped identify the network resource involved in the suspicious authentication sequence.

### 5. Source Port of the Malicious Logon

The source port used during the suspicious authentication to the target workstation was:

```text
40252
```

Source port information helped correlate the network capture with the corresponding Windows security events.

### 6. Malicious Session Logon ID

The Logon ID associated with the suspicious session was:

```text
0x64A799
```

Logon IDs are useful when correlating Windows Security events that belong to the same authentication session.

### 7. Workstation and Source IP Mismatch

The suspicious logon contained the following workstation and source IP information:

**Workstation name:**

```text
FORELA-WKSTN002
```

**Source IP address:**

```text
172.17.79.135
```

The expected IP address for `FORELA-WKSTN002` was `172.17.79.136`.

The mismatch between the workstation identity and the source IP address was a key indicator that the authentication did not originate from the expected workstation.

### 8. Malicious Logon Timestamp

The suspicious authentication event occurred at:

```text
2024-07-31 04:55:16 UTC
```

This timestamp was identified through correlation of the Windows audit logs and network evidence.

### 9. SMB Share Used During Authentication

The investigation identified the following SMB share in Windows Event ID 5140:

```text
\\*\IPC$
```

The `IPC$` share is a standard Windows administrative share used for inter-process communication and certain network authentication operations.

Its presence in the event logs provided additional evidence of the SMB authentication activity.

## Attack Timeline

| Event | Finding |
|---|---|
| Workstation identification | Forela-Wkstn001: `172.17.79.129` |
| Workstation identification | Forela-Wkstn002: `172.17.79.136` |
| Unknown device identified | `172.17.79.135` |
| Compromised account identified | `arthur.kyle` |
| Victim network share | `\\DC01\Trip` |
| Suspicious source port | `40252` |
| Malicious Logon ID | `0x64A799` |
| Suspicious logon | `2024-07-31 04:55:16 UTC` |
| Workstation identity in logon | `FORELA-WKSTN002` |
| SMB authentication share | `\\*\IPC$` |

## Key Findings Summary

| Investigation Item | Finding |
|---|---|
| Forela-Wkstn001 IP | `172.17.79.129` |
| Forela-Wkstn002 IP | `172.17.79.136` |
| Compromised account | `arthur.kyle` |
| Unknown device IP | `172.17.79.135` |
| Victim network share | `\\DC01\Trip` |
| Source port | `40252` |
| Malicious Logon ID | `0x64A799` |
| Workstation name | `FORELA-WKSTN002` |
| Source IP in malicious logon | `172.17.79.135` |
| Malicious logon timestamp | `2024-07-31 04:55:16 UTC` |
| SMB share | `\\*\IPC$` |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Investigation Relevance |
|---|---|---|
| T1557.001 | LLMNR/NBT-NS Poisoning and SMB Relay | Network name-resolution and NTLM relay investigation |
| T1078.002 | Valid Accounts: Domain Accounts | Use of the compromised domain account |
| T1021.002 | Remote Services: SMB/Windows Admin Shares | SMB communication and share access requiring further investigation |

*The findings are consistent with an NTLM relay scenario. The ATT&CK mappings describe the suspected behaviour; the presence of SMB traffic alone does not prove that every mapped technique was successfully performed.*

## Recommended Defensive Actions

1. Investigate the unknown device at `172.17.79.135` and determine whether it is authorized.
2. Reset the credentials associated with the compromised account.
3. Review authentication events involving `arthur.kyle` across domain systems.
4. Investigate other logons where workstation names and source IP addresses do not match.
5. Enable SMB signing where supported to help protect against SMB relay attacks.
6. Disable LLMNR and NetBIOS name resolution where they are not required.
7. Prefer Kerberos authentication and reduce unnecessary NTLM usage.
8. Monitor suspicious NBNS, LLMNR, and SMB traffic.
9. Review Windows Security Events 4624, 4625, 4648, and 5140 for related activity.
10. Correlate network captures with endpoint and domain controller logs during incident response.

## Skills Demonstrated

- Network traffic analysis with Wireshark
- NBNS protocol investigation
- SMB2 traffic analysis
- NTLM authentication investigation
- NTLM relay attack detection
- Windows Security Event Log analysis
- Logon ID correlation
- Source IP and hostname correlation
- Network share access investigation
- Incident timeline reconstruction
- MITRE ATT&CK mapping
- SOC incident reporting

## Conclusion

I completed an investigation into a suspicious Windows authentication event involving an unknown network device and the account `arthur.kyle`.

By analysing NBNS and SMB2 traffic alongside Windows Security Event Logs, I identified the unknown device, the compromised account, the suspicious source port, and the malicious session's Logon ID.

The mismatch between the workstation name `FORELA-WKSTN002` and the source IP address `172.17.79.135` was a key indicator of suspicious authentication activity.

This investigation strengthened my understanding of NTLM relay attacks, SMB traffic analysis, Windows authentication logs, and the importance of correlating network and endpoint evidence during SOC investigations.

**Status:** Completed

**Platform:** Hack The Box  : Sherlock

**Tools:** Wireshark, Windows Security Event Logs

**Focus:** Active Directory Security, NTLM Relay Investigation, and Network Forensics

**Purpose:** SOC Analyst Tier 1 and Blue Team practice.