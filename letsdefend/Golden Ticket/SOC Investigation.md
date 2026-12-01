# SOC Investigation  Golden Ticket Attack (LetsDefend)

## 1. Incident Overview

| Category | Details |
|---|---|
| Platform | LetsDefend |
| Challenge | Golden Ticket |
| Investigation Type | Active Directory Security |
| Role | SOC Analyst – Tier 1 |
| Log Source | Windows Security Event Logs |
| Analysis Tool | Event Log Explorer |
| Severity | High |
| MITRE ATT&CK | T1558.001 |

## 2. Incident Description

A security alert was triggered after suspicious activity was detected within an Active Directory environment.

The attacker gained access to a compromised service account and performed Kerberos-related attacks against the domain.

The investigation focused on identifying the attacker's initial access, compromised account, source IP address, AS-REP Roasting activity, and suspected Golden Ticket usage.

The objective was to reconstruct the attack timeline by analysing Windows Security Event Logs and identifying suspicious authentication events.

## 3. Tools Used

- **LetsDefend:** SOC investigation and challenge platform.
- **Event Log Explorer:** Windows Security Event Log analysis.
- **Windows Security Logs:** Authentication and account activity investigation.
- **MITRE ATT&CK:** Attack technique identification and classification.

## 4. Investigation Process

### Step 1 – Identifying Initial Access and Service Account Compromise

I started by extracting the provided `goldenticket.7z` archive, which contained a Windows Security Event Log file named `Security.evtx`.

I opened the file using Event Log Explorer and investigated successful authentication events.

I focused on:

- Event ID 4624 – Successful Logon.
- Account names containing service-related keywords.
- Logon Type 3 – Network Logon.

The investigation revealed that the attacker successfully accessed the compromised service account.

**Identified compromised account:** SQLSERVICE

**Initial access timestamp:** 2024-10-05 16:50:29 UTC

**Attacker source IP and port:** 192.168.110.129:48858

These findings helped identify the compromised account and the source of the attacker's connection.

### Step 2 – Investigating AS-REP Roasting

After identifying the compromised service account, I investigated earlier Kerberos authentication activity.

The attacker had previously attempted an AS-REP Roasting attack.

AS-REP Roasting is a technique that targets Active Directory accounts configured without Kerberos pre-authentication.

I examined Kerberos authentication events, particularly:

- Event ID 4768 – Kerberos TGT requested.
- Pre-Authentication Type 0 – Kerberos pre-authentication not performed.
- Event ID 4769 – Kerberos Service Ticket requested.

The investigation identified the targeted account:

**Target account:** corrado

**TGT request timestamp:** 2024-10-05 14:42:44 UTC

This activity was consistent with an AS-REP Roasting attempt.

**MITRE ATT&CK: T1558.004 – Steal or Forge Kerberos Tickets: AS-REP Roasting.**

### Step 3 – Investigating Golden Ticket Activity

After gaining access to the Domain Controller environment, the attacker attempted to generate a Golden Ticket.

A Golden Ticket is a forged Kerberos Ticket Granting Ticket (TGT) created using the KRBTGT account's password hash.

An attacker who obtains the KRBTGT hash can potentially forge authentication tickets and impersonate domain users, including privileged accounts.

I investigated Kerberos authentication activity and focused on suspicious account usage and authentication events.

The investigation identified the account targeted for impersonation:

**Administrator**

This indicated an attempt to impersonate a highly privileged Active Directory account.

**MITRE ATT&CK: T1558.001 – Steal or Forge Kerberos Tickets: Golden Ticket.**

### Step 4 – Correlating Authentication Events

To reconstruct the attack timeline, I correlated the authentication events recorded in the Windows Security Event Logs.

I focused on:

- Event ID 4624 – Successful Logon.
- Event ID 4625 – Failed Logon.
- Event ID 4768 – Kerberos TGT Request.
- Event ID 4769 – Kerberos Service Ticket Request.

The investigation identified suspicious authentication activity involving the Administrator account.

The suspected Golden Ticket login attempt occurred at:

**2024-10-05 17:57:03 UTC**

This timestamp was identified as the likely time when the attacker attempted to log in using the Golden Ticket.

The sequence of authentication events provided useful evidence for reconstructing the attacker's activities.

## 5. Investigation Findings – Challenge Answers

| Question | Answer |
|---|---|
| When did the attacker first access the service account? | 2024-10-05 16:50:29 UTC |
| What was the compromised service account? | SQLSERVICE |
| What IP address and port did the attacker use? | 192.168.110.129:48858 |
| Which account was targeted during AS-REP Roasting? | corrado |
| When was the AS-REP TGT requested? | 2024-10-05 14:42:44 UTC |
| Which account was targeted for Golden Ticket impersonation? | Administrator |
| When did the attacker attempt to log in using the Golden Ticket? | 2024-10-05 17:57:03 UTC |

## 6. Attack Timeline

| Date and Time (UTC) | Activity |
|---|---|
| 2024-10-05 14:42:44 | AS-REP Roasting TGT request targeting corrado |
| 2024-10-05 16:50:29 | Initial successful access to SQLSERVICE |
| 2024-10-05 17:57:03 | Suspected Golden Ticket login attempt using Administrator |

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Golden Ticket | T1558.001 | Forging Kerberos Ticket Granting Tickets |
| AS-REP Roasting | T1558.004 | Targeting accounts without Kerberos pre-authentication |
| Valid Accounts | T1078 | Potential use of compromised accounts |

## 8. Recommended Remediation

Based on the investigation, I recommend the following security measures:

1. Investigate the SQLSERVICE account and determine how its credentials were compromised.
2. Review authentication activity associated with the Administrator account.
3. Investigate potential compromise of the KRBTGT account.
4. Review Active Directory accounts with Kerberos pre-authentication disabled.
5. Enable Kerberos pre-authentication wherever operationally possible.
6. If KRBTGT compromise is confirmed, coordinate a controlled password reset twice with Active Directory administrators.
7. Monitor Domain Controller authentication logs for suspicious Kerberos activity.
8. Review privileged account permissions and apply the principle of least privilege.

## 9. Lessons Learned

Through this investigation, I improved my understanding of:

- Active Directory authentication.
- Kerberos authentication and ticket management.
- Golden Ticket attacks.
- AS-REP Roasting techniques.
- Windows Security Event Log analysis.
- Event IDs 4624, 4625, 4768 and 4769.
- Authentication event correlation.
- Attack timeline reconstruction.
- MITRE ATT&CK framework mapping.
- SOC investigation and incident documentation.

## 10. References

- LetsDefend – Golden Ticket Challenge: https://app.letsdefend.io/challenge/golden-ticket
- Original walkthrough by Drew Arpino: https://stumblesec.medium.com/letsdefend-golden-ticket-challenge-walkthrough-f9e6bf032223
- MITRE ATT&CK – Golden Ticket: https://attack.mitre.org/techniques/T1558/001/
- MITRE ATT&CK – AS-REP Roasting: https://attack.mitre.org/techniques/T1558/004/
- Microsoft – Kerberos Authentication: https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview

---

**Disclaimer:** This investigation was performed in a simulated LetsDefend environment for educational purposes. The findings are based on the challenge evidence and investigation walkthrough.

**Author:** SOC Analyst Portfolio Abddell-web  
**Status:** Completed
