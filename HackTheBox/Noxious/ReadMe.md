# HTB Sherlock  : Noxious

## Overview

**Noxious** is a Hack The Box Sherlock investigation focused on detecting and analysing an LLMNR poisoning attack within an Active Directory network.

The investigation involved analysing a packet capture in Wireshark to identify a rogue device, investigate suspicious LLMNR responses, recover captured NTLMv2 authentication information, and determine whether the victim's password could be cracked.

The attack involved a user attempting to access a network share using an incorrectly typed hostname. A rogue machine responded to the LLMNR request and captured the victim's NTLM authentication exchange.

## Investigation Objectives

- Identify the malicious IP address performing LLMNR poisoning.
- Determine the hostname of the rogue device.
- Identify the user whose NTLM authentication information was captured.
- Establish when the credentials were first captured.
- Identify the hostname typo that triggered the attack.
- Extract the NTLM server challenge and NTProofStr.
- Assess whether the captured password was crackable.
- Identify the intended network share.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Analyse network packets and authentication traffic |
| DHCP analysis | Identify the hostname associated with the rogue IP |
| SMB2 analysis | Investigate NTLM authentication exchanges |
| NTLMv2 | Understand captured authentication challenge-response data |
| Hashcat | Assess password strength using the captured response |
| MITRE ATT&CK | Map the attack techniques |

## Investigation Process

### 1. Identifying the LLMNR Poisoning Activity

I began by opening the supplied packet capture in Wireshark.

I used the following display filter to identify LLMNR queries and responses:

```text
udp.port == 5355
```

The investigation showed that the workstation `172.17.79.136` generated LLMNR queries for the hostname:

```text
DCC01
```

A different machine responded to the query, providing a suspicious name-resolution response.

**Findings:**

- Victim workstation: `172.17.79.136`
- Rogue device IP: `172.17.79.135`

The unexpected response indicated that a rogue device was potentially poisoning LLMNR requests.

### 2. Identifying the Rogue Device Hostname

After identifying the suspicious IP address, I examined DHCP traffic to determine which hostname was associated with the device.

**Finding:**

- Rogue device hostname: `kali`

This helped establish that the suspicious response originated from a Kali Linux machine rather than an expected Active Directory infrastructure device.

### 3. Identifying the Captured Username

I investigated SMB2 traffic occurring around the same time as the LLMNR activity.

The packets showed NTLM authentication negotiations between the victim workstation and the rogue machine.

By inspecting the authentication exchange, I identified the account whose authentication information had been captured.

**Finding:**

- Captured username: `john.deacon`

This demonstrated how an attacker can abuse name-resolution protocols to intercept authentication attempts.

### 4. Determining the First Credential Capture Time

I correlated the NTLM authentication packets with the LLMNR activity to establish when the credentials were first captured.

**Finding:**

- First capture timestamp: `2024-06-24 11:18:30`

This timestamp helped establish the beginning of the credential interception activity.

### 5. Identifying the Victim's Typographical Error

I examined the LLMNR query to understand why the victim's workstation attempted to resolve an unexpected hostname.

The victim had made a typo when attempting to access the Domain Controller's network share.

**Finding:**

- Incorrect hostname: `DCC01`
- Intended hostname: `DC01`

Because the requested hostname could not be resolved through the normal name-resolution process, the workstation generated an LLMNR request.

The rogue machine responded to this request and positioned itself to receive the victim's authentication exchange.

### 6. Extracting the NTLM Server Challenge

I examined the NTLMSSP authentication negotiation packets.

The NTLM server challenge was obtained from the `NTLMSSP_CHALLENGE` message.

**Finding:**

```text
601019d191f054f1
```

This value was required to reconstruct the NTLMv2 challenge-response information for password-strength testing.

### 7. Identifying the NTProofStr

I then examined the `NTLMSSP_AUTH` packet.

The NTProofStr is part of the NTLMv2 response and is required when reconstructing the captured authentication material.

**Finding:**

```text
c0cc803a6d9fb5a9082253a04dbd4cd4
```

I correlated this value with the server challenge and the remaining authentication response data.

### 8. Assessing Password Strength

After extracting the required NTLMv2 authentication information, I prepared it in a format suitable for Hashcat.

The relevant Hashcat mode was:

```bash
hashcat -a 0 -m 5600 hashfile.txt /usr/share/wordlists/rockyou.txt
```

Mode `5600` is used for NetNTLMv2 password recovery.

**Finding:**

- Recovered password: `NotMyPassword0k?`

The successful recovery demonstrated that the captured password was vulnerable to offline dictionary-based cracking.

This also showed why strong, unique passwords are important for protecting NTLM authentication.

### 9. Identifying the Intended Network Share

Finally, I examined the authentication exchange and its associated server information to identify the actual network share the victim intended to access.

**Finding:**

```text
\\DC01\DC-Confidential
```

The typo in the hostname caused the victim's machine to attempt name resolution for the wrong destination, creating an opportunity for the rogue device to intercept authentication information.

## Key Findings

| Investigation Question | Finding |
|---|---|
| Victim workstation IP | `172.17.79.136` |
| Rogue device IP | `172.17.79.135` |
| Rogue device hostname | `kali` |
| Captured username | `john.deacon` |
| First credential capture | `2024-06-24 11:18:30` |
| Incorrect hostname | `DCC01` |
| Intended hostname | `DC01` |
| NTLM server challenge | `601019d191f054f1` |
| NTProofStr | `c0cc803a6d9fb5a9082253a04dbd4cd4` |
| Password recovery result | `NotMyPassword0k?` |
| Intended network share | `\\DC01\DC-Confidential` |

## Attack Timeline

| Event | Description |
|---|---|
| LLMNR query | Victim attempted to resolve the mistyped hostname `DCC01` |
| Rogue response | Machine `172.17.79.135` responded to the query |
| Authentication exchange | Victim account `john.deacon` authenticated to the rogue machine |
| Credential capture | NTLMv2 authentication information was captured |
| Password assessment | Captured response was successfully recovered using Hashcat |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1557.001 | Adversary-in-the-Middle: LLMNR/NBT-NS Poisoning and SMB Relay | Rogue device responded to LLMNR queries and captured authentication information |
| T1110.002 | Brute Force: Password Cracking | Offline dictionary-based recovery of the captured NTLMv2 response |
| T1071 | Application Layer Protocol | Network protocol activity associated with the investigation; not independently established as C2 |

## Security Recommendations

- Disable LLMNR through Group Policy where it is not required.
- Disable NetBIOS over TCP/IP where operationally appropriate.
- Prefer secure DNS-based name resolution.
- Monitor unexpected LLMNR responses from non-authorised devices.
- Investigate suspicious SMB authentication traffic.
- Use strong, unique passwords for Active Directory accounts.
- Consider disabling NTLM where possible and migrating to Kerberos.
- Apply SMB signing to help protect against SMB relay attacks.
- Monitor for rogue devices connected to internal network segments.
- Alert on unusual authentication attempts involving sensitive file shares.

## Skills Demonstrated

- Network forensics
- Wireshark packet analysis
- LLMNR poisoning detection
- DHCP traffic analysis
- SMB2 investigation
- NTLM authentication analysis
- NTLMv2 challenge-response reconstruction
- Hashcat password-strength assessment
- Active Directory attack investigation
- MITRE ATT&CK mapping
- Digital Forensics and Incident Response (DFIR)

## Conclusion

I completed the Noxious investigation by analysing the supplied packet capture and identifying an LLMNR poisoning attack within the Active Directory network.

The investigation identified a rogue Kali Linux device at `172.17.79.135`, which responded to a request from the victim workstation after the user mistyped `DC01` as `DCC01`.

I recovered the captured account information for `john.deacon`, reconstructed the relevant NTLMv2 authentication data, and successfully assessed the password using Hashcat.

This investigation strengthened my understanding of LLMNR poisoning, NTLM authentication, network traffic analysis, and the risks associated with insecure name-resolution protocols.

---

**Platform:** Hack The Box  
**Sherlock:** Noxious  
**Category:** Digital Forensics and Incident Response (DFIR)  
**Focus:** Network Forensics | LLMNR Poisoning | NTLMv2 | Wireshark | Hashcat

*This documentation is for educational and defensive cybersecurity purposes.*