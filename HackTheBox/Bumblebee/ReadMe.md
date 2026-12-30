# Hack The Box Sherlock : Bumblebee

## Overview

This repository documents my completion of the **Bumblebee** Sherlock challenge on Hack The Box.

The investigation involved analyzing web server access logs and a SQLite database to identify suspicious activity performed by an external contractor who accessed Forela's internal forum through the guest Wi-Fi network.

The investigation focused on identifying the contractor, tracing malicious forum activity, investigating administrator account access, and determining whether sensitive database information had been accessed and downloaded.

**Platform:** Hack The Box  
**Challenge:** Sherlock : Bumblebee  
**Category:** Digital Forensics and Incident Response (DFIR)  
**Difficulty:** Easy  
**Analysis Type:** Web Log Analysis and SQLite Database Forensics

## Investigation Objectives

- Identify the external contractor's username and IP address.
- Investigate suspicious forum posts.
- Identify the credential-stealing destination URL.
- Determine when the contractor accessed the forum as an administrator.
- Investigate administrator privilege escalation.
- Identify exposed LDAP credentials in the forum configuration.
- Determine when the database backup was downloaded.
- Establish the size of the downloaded database backup.

## Tools Used

| Tool | Purpose |
|---|---|
| SQLite3 | Database inspection and SQL queries |
| Linux terminal | Log and database analysis |
| Vim | Reviewing web server access logs |
| Apache access logs | Investigating HTTP requests and activity |

## Investigation Process

### 1. Identifying the External Contractor

I started by examining the provided SQLite database, `phpbb.sqlite3`.

I inspected the available tables and focused on `phpbb_users` to identify the contractor's account.

The investigation identified the contractor's username and the IP address associated with account creation.

**Findings:**
- Contractor username: `apoole1`
- Account creation IP: `10.10.0.78`

I also distinguished this account from another contractor email address that did not show corresponding login activity.

### 2. Investigating the Malicious Forum Post

I examined the `phpbb_posts` table and used the contractor's IP address to identify posts associated with the suspicious account.

The investigation identified a malicious post containing a credential-stealing form.

**Finding:**
- Malicious post ID: `9`

The form submitted captured credentials to the following destination:

`http://10.10.0.78/update.php`

This was an important indicator of credential theft activity within the forum.

### 3. Investigating Administrator Access

I examined the `phpbb_log` table to identify administrator-related activity.

The investigation revealed a suspicious administrator login associated with the contractor.

**Finding:**
- Malicious administrator login: `2023-04-26 10:53:12 UTC`

The associated activity included adding a user to the administrator group and performing a database backup operation.

### 4. Identifying Exposed LDAP Credentials

I inspected the `phpbb_config` table and reviewed the stored configuration values.

The investigation revealed plaintext credentials associated with the LDAP connection.

**Security finding:**

The forum configuration contained an exposed LDAP password.

For security reasons, the credential itself is intentionally omitted from this public portfolio report.

### 5. Identifying the Administrator User-Agent

I reviewed the Apache access log and examined requests associated with the administrator interface.

The administrator's User-Agent was identified as:

`Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/112.0.0.0 Safari/537.36`

This information helped correlate administrator activity with the web server access logs.

### 6. Investigating Privilege Escalation

I reviewed the forum activity logs to determine when the contractor added themselves to the Administrator group.

**Finding:**
- Administrator group modification: `2023-04-26 10:53:51 UTC`

This activity occurred shortly after the suspicious administrator login.

### 7. Investigating Database Backup Exfiltration

I examined the access log entries following the database backup operation to identify the corresponding download request.

The investigation identified the database backup download.

**Findings:**
- Download timestamp: `2023-04-26 11:01:38 UTC`
- Database backup size: `34,707 bytes`

The download timestamp was verified against the challenge's expected answer because the referenced article contained an inconsistent timestamp in its initial explanation.

## Key Findings

| Investigation Item | Finding |
|---|---|
| External contractor | `apoole1` |
| Account creation IP | `10.10.0.78` |
| Malicious forum post ID | `9` |
| Credential collection URL | `http://10.10.0.78/update.php` |
| Malicious administrator login | `2023-04-26 10:53:12 UTC` |
| Administrator group modification | `2023-04-26 10:53:51 UTC` |
| Database backup download | `2023-04-26 11:01:38 UTC` |
| Database backup size | `34,707 bytes` |

## Security Observations

The investigation identified several security weaknesses and suspicious activities:

- An external contractor account was associated with a malicious forum post.
- A credential-stealing form was embedded in the forum.
- Administrator access was used to modify group membership.
- Plaintext LDAP credentials were stored in the forum configuration.
- A database backup was subsequently downloaded.

These findings indicate a potential compromise involving credential theft, privilege escalation, and sensitive data exposure.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | Credential collection through a malicious web form; technique mapping is contextual |
| Valid Accounts | T1078 | Use of administrator credentials |
| Account Manipulation | T1098 | Addition of an account to the Administrator group |
| Data from Local System | T1005 | Database information accessed for backup |
| Exfiltration Over Web Service | T1567 | Potential data transfer through HTTP; the observed download alone does not establish this specific technique |

## Recommendations

- Remove unauthorized administrator privileges and review all privileged accounts.
- Reset potentially exposed administrator and LDAP credentials.
- Avoid storing sensitive credentials in plaintext configuration values.
- Review forum permissions and restrict access to administrative functionality.
- Monitor suspicious HTTP POST requests and unusual database backup downloads.
- Restrict guest Wi-Fi access to internal applications and sensitive resources.
- Retain and correlate web server logs with application and authentication logs.

## Conclusion

I completed the **Bumblebee** Sherlock challenge and investigated suspicious activity involving an external contractor accessing Forela's internal forum.

By correlating Apache access logs with SQLite database records, I identified the contractor account, malicious forum post, credential collection destination, administrator activity, privilege escalation, and database backup download.

This investigation strengthened my practical skills in web log analysis, SQLite database investigation, incident timeline reconstruction, and identifying indicators of credential theft and potential data exfiltration.

**Status:** Completed