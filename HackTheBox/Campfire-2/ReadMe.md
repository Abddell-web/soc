# Hack The Box Sherlock : Campfire-2

## Overview

This investigation focused on identifying a suspected Kerberos AS-REP Roasting attack against the Forela Active Directory environment.

The security team detected an unusual Kerberos ticket request involving an old administrator account that was no longer in active use. The objective was to analyse Domain Controller Security logs, identify the targeted account, determine the compromised workstation, and establish which account was used to perform the attack.

## Investigation Findings

### 1. Identifying the AS-REP Roasting Activity

The investigation began by reviewing Windows Security Event ID `4768`, which records Kerberos Authentication Service ticket requests.

An unusual request was identified in which Kerberos pre-authentication was not required.

This is a significant indicator because accounts configured without Kerberos pre-authentication can be targeted by requesting an AS-REP response without first proving knowledge of the account password.

The returned response can then be subjected to offline password cracking.

| Finding | Result |
|---|---|
| Relevant Windows Event ID | `4768` |
| Authentication protocol | Kerberos |
| Suspicious activity | AS-REP Roasting |
| Pre-authentication | Not required |

### 2. Identifying the Targeted Account

The investigation identified the account targeted by the suspicious Kerberos request.

| Finding | Result |
|---|---|
| Targeted account | `arthur.kyle` |
| Account SID | `S-1-5-21-3239415629-1862073780-2394361899-1601` |

The account was particularly suspicious because it was an old administrator account that was reportedly no longer in use.

### 3. Identifying the Compromised Workstation

The Domain Controller Security logs were examined to identify the internal asset associated with the compromised account.

| Finding | Result |
|---|---|
| Compromised workstation IP | `172.17.79.129` |
| Compromised account | `arthur.kyle` |

This information helped associate the suspicious Kerberos activity with the affected internal asset.

### 4. Identifying the Account Used to Perform the Attack

The investigation also identified the account used to initiate the AS-REP Roasting activity.

| Finding | Result |
|---|---|
| Account used to perform the attack | `happy.grunwald` |

Identifying this account was important for determining which identity should be investigated and potentially contained.

### 5. Authentication Timeline

The investigation identified a subsequent authentication event associated with the targeted account.

| Finding | Result |
|---|---|
| Subsequent authentication timestamp | `2024-05-29 06:36:40` |
| Targeted account | `arthur.kyle` |

The subsequent authentication was consistent with the possibility that the account's password had been recovered and used for authentication.

However, a successful authentication after an AS-REP request does not independently prove that offline cracking occurred. Additional evidence would be required to establish the complete sequence conclusively.

## Investigation Summary

| Question | Finding |
|---|---|
| Attack technique | AS-REP Roasting |
| Relevant Event ID | `4768` |
| Targeted account | `arthur.kyle` |
| Target account SID | `S-1-5-21-3239415629-1862073780-2394361899-1601` |
| Compromised asset IP | `172.17.79.129` |
| Account used to perform the attack | `happy.grunwald` |
| Subsequent authentication | `2024-05-29 06:36:40` |

## Tools and Artifacts

- **Windows Event Viewer** : Reviewing Domain Controller Security logs.
- **Event ID 4768** : Investigating Kerberos Authentication Service ticket requests.
- **Active Directory Security Logs** : Identifying suspicious account authentication activity.
- **SID Analysis** : Identifying the account associated with the suspicious request.
- **Authentication Timeline Analysis** : Correlating ticket requests and subsequent logons.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Steal or Forge Kerberos Tickets: AS-REP Roasting | T1558.004 | Requesting Kerberos authentication material from an account without pre-authentication |
| Brute Force: Password Cracking | T1110.002 | Potential offline password recovery from the AS-REP response |

## Conclusion

The investigation identified suspicious Kerberos authentication activity consistent with an AS-REP Roasting attack against the Forela Active Directory environment.

The targeted account was `arthur.kyle`, with SID `S-1-5-21-3239415629-1862073780-2394361899-1601`. The compromised asset was identified as `172.17.79.129`, and the account used to perform the attack was `happy.grunwald`.

A subsequent authentication involving the targeted account was also identified, supporting further investigation into possible credential compromise.

**Verdict:** AS-REP Roasting activity identified through Domain Controller Security log analysis.

## Recommended Defensive Actions

- Enable Kerberos pre-authentication for all accounts wherever possible.
- Identify and remediate accounts configured with the `DONT_REQ_PREAUTH` attribute.
- Disable or remove unused administrator accounts.
- Review Event ID `4768` for unusual ticket requests.
- Monitor for Kerberos requests that do not require pre-authentication.
- Use strong, unique passwords for privileged Active Directory accounts.
- Investigate subsequent authentication activity involving targeted accounts.
- Rotate potentially compromised credentials and review associated account activity.
- Apply least-privilege principles to reduce the impact of account compromise.

## Skills Demonstrated

- Windows Security Event Log analysis
- Kerberos authentication investigation
- AS-REP Roasting detection
- Active Directory account investigation
- SID identification
- Domain Controller log analysis
- Authentication timeline reconstruction
- MITRE ATT&CK mapping
- SOC alert investigation and reporting

## Disclaimer

This investigation was completed in a Hack The Box Sherlock training environment for educational and defensive cybersecurity purposes. The findings are documented as part of my SOC Analyst learning portfolio.