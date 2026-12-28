# Hack The Box Sherlock : UFO-1

## Overview

This investigation focused on researching the Sandworm Team, a threat actor also known as BlackEnergy Group and APT44.

The objective was to use MITRE ATT&CK and supporting threat intelligence sources to understand the group's history, techniques, malware, infrastructure, and attacks against critical infrastructure, particularly industrial control systems (ICS).

The investigation covered credential access, scripting, persistence, execution, destructive malware, ransomware, modem targeting, and relationships with other threat groups.

## 1. Threat Actor Background

Sandworm is a threat actor associated with cyber operations targeting government organizations, critical infrastructure, and industrial control systems.

| Finding | Result |
|---|---|
| Threat actor | Sandworm Team |
| Alternative names | BlackEnergy Group, APT44 |
| Beginning of operations | 2009 |
| Research platform | MITRE ATT&CK |

The group's history and documented techniques were reviewed using MITRE ATT&CK threat intelligence.

## 2. Credential Access Techniques

During the 2016 campaign against the Ukrainian electric power grid, Sandworm was associated with multiple credential access techniques.

Two techniques identified were:

| Technique | MITRE ATT&CK ID |
|---|---|
| OS Credential Dumping: LSASS Memory | `T1003.001` |
| Brute Force | `T1110` |

These techniques demonstrate how attackers can obtain credentials and use them to access additional systems within a compromised environment.

## 3. Visual Basic Script Used During the 2016 Campaign

The investigation identified a VBS script associated with the group's operations.

| Finding | Result |
|---|---|
| Script filename | `ufn.vbs` |
| File type | Visual Basic Script |
| Related activity | Lateral transfer of ICS-specific payloads |

The script was associated with operations involving the transfer of ICS-related payloads, including `101.dll`, across targeted systems.

## 4. Persistence Through Web Server Abuse

During a major campaign in 2022, Sandworm abused a server application to maintain persistence and enable remote access.

| Finding | Result |
|---|---|
| Malware/tool | `Neo-REGEORG` |
| MITRE ATT&CK technique | `T1505.003` |
| Technique name | Server Software Component: Web Shell |

Web shells can provide attackers with a persistent method of interacting with compromised web servers.

## 5. SCADA System Code Execution

The investigation identified a SCADA application binary abused to achieve code execution on industrial control systems.

| Finding | Result |
|---|---|
| SCADA application binary | `scilc.exe` |
| Execution technique | Abuse of a legitimate application |
| Environment | SCADA systems |

The associated command line was:

```cmd
C:\sc\prog\exec\scilc.exe -do pack\scil\s1.txt
```

This command was associated with performing actions against substations in the SCADA environment.

The finding demonstrates the importance of monitoring legitimate industrial software for unexpected execution and command-line arguments.

## 6. Destructive Malware : CaddyWiper

The investigation identified CaddyWiper as a destructive malware tool used by Sandworm.

| Finding | Result |
|---|---|
| Malware | `CaddyWiper` |
| Purpose | Data destruction |
| Additional ATT&CK technique | `T1106` |
| Technique name | Native API |

CaddyWiper was associated with destructive operations against compromised environments.

The additional Native API capability highlights the importance of examining malware behaviour beyond its primary destructive function.

## 7. NotPetya Ransomware

Sandworm has also been associated with NotPetya, malware that combined ransomware-like behaviour with worm-like propagation.

| Finding | Result |
|---|---|
| Malware | `NotPetya` |
| Vulnerability exploited for propagation | MS17-010 |
| Microsoft security bulletin | `MS17-010` |

The vulnerability was associated with SMB exploitation and enabled rapid propagation across vulnerable Windows systems.

NotPetya demonstrated how malware initially presented as ransomware could cause widespread destructive impact.

## 8. Modem-Targeting Malware

The investigation identified a malware tool associated with Sandworm operations targeting modems.

| Finding | Result |
|---|---|
| Malware/tool | `AcidRain` |
| Target | Modems and networking equipment |

AcidRain was associated with destructive activity against networking equipment, demonstrating the risks posed to telecommunications and critical infrastructure devices.

## 9. Non-Standard SSH Port

Threat actors sometimes use non-standard network ports as part of their operational infrastructure.

The investigation identified the SSH listening port associated with Sandworm:

| Finding | Result |
|---|---|
| Service | SSH |
| Listening port | `6789` |

Monitoring only standard service ports can leave suspicious activity undetected. Network defenders should also investigate unexpected services and unusual listening ports.

## 10. Relationship With Other Threat Groups

The investigation identified another APT group reported to have collaborated with Sandworm.

| Finding | Result |
|---|---|
| Associated group | `APT28` |

This relationship highlights the importance of tracking threat actor collaboration and shared operational activity when conducting threat intelligence research.

## Investigation Summary

| Question | Finding |
|---|---|
| Year Sandworm began operations | `2009` |
| Additional credential access technique | `T1110` |
| VBS script | `ufn.vbs` |
| Persistence technique | `T1505.003` |
| Persistence malware/tool | `Neo-REGEORG` |
| SCADA application binary | `scilc.exe` |
| SCADA command | `C:\sc\prog\exec\scilc.exe -do pack\scil\s1.txt` |
| Destructive malware | `CaddyWiper` |
| Additional execution technique | `T1106` |
| Worm-like ransomware | `NotPetya` |
| Microsoft vulnerability bulletin | `MS17-010` |
| Modem-targeting malware | `AcidRain` |
| SSH listening port | `6789` |
| Associated APT group | `APT28` |

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| OS Credential Dumping: LSASS Memory | T1003.001 | Credential access during the 2016 campaign |
| Brute Force | T1110 | Additional credential access technique |
| Server Software Component: Web Shell | T1505.003 | Persistence through Neo-REGEORG |
| Native API | T1106 | Additional CaddyWiper execution capability |
| Exploitation of Remote Services | T1210 | Relevant to exploitation of vulnerable SMB services; validate against the specific NotPetya propagation evidence |

## Tools and Resources Used

- **MITRE ATT&CK** : Threat actor profiles, campaigns, tactics, and techniques.
- **MITRE ATT&CK Navigator** : Exploring and mapping adversary techniques.
- **Threat Intelligence Research** : Reviewing documented Sandworm operations.
- **OSINT** : Correlating malware names, campaigns, and infrastructure.
- **Security Bulletin Research** : Understanding the MS17-010 vulnerability.

## Conclusion

The investigation provided an overview of Sandworm's historical operations and documented capabilities.

The research identified credential access techniques used during the 2016 Ukrainian power grid campaign, the `ufn.vbs` script, Neo-REGEORG web shell persistence, and the abuse of `scilc.exe` in SCADA environments.

Additional research covered destructive malware such as CaddyWiper and AcidRain, NotPetya's worm-like propagation using the MS17-010 vulnerability, non-standard SSH infrastructure, and the reported relationship with APT28.

**Verdict:** Threat intelligence research completed. Sandworm's documented tactics, techniques, malware, and critical infrastructure targeting were identified and mapped to MITRE ATT&CK.

## Skills Demonstrated

- Threat intelligence research
- MITRE ATT&CK framework navigation
- MITRE ATT&CK technique mapping
- APT group profiling
- Malware research
- ICS and SCADA security research
- Credential access technique identification
- Persistence mechanism analysis
- Destructive malware investigation
- Vulnerability and exploit research
- OSINT investigation
- Threat actor relationship analysis

## Disclaimer

This investigation was completed in a Hack The Box Sherlock training environment for educational and defensive cybersecurity purposes. The findings are based on publicly documented threat intelligence and MITRE ATT&CK resources.