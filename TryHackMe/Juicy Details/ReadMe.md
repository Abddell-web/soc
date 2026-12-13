# TryHackMe  : Juicy Details

## Overview

This investigation focused on analysing web server access logs from a simulated juice shop environment to identify suspicious activity, understand the attacker's actions, and determine whether sensitive information was exposed.

The investigation involved reviewing HTTP requests, identifying reconnaissance tools, examining brute-force and SQL injection attempts, and tracing potential data theft.

## Investigation Objectives

- Identify tools used during reconnaissance.
- Detect brute-force attempts against authentication endpoints.
- Identify SQL injection activity and the affected parameter.
- Investigate attempts to retrieve files from the web server.
- Determine what sensitive information the attacker accessed.
- Review whether the brute-force attack resulted in a successful login.

## Tools and Evidence

- Web server access logs
- HTTP request analysis
- Command-line log analysis
- User-Agent inspection
- Endpoint and parameter analysis

## Investigation Findings

### 1. Reconnaissance

The access logs revealed activity associated with several reconnaissance and web testing tools:

- Nmap
- Hydra
- SQLmap
- cURL
- Feroxbuster

These tools indicated network discovery, authentication testing, web application enumeration, and automated request activity.

### 2. Brute-Force Activity

The attacker targeted the following authentication endpoint:

`/rest/user/login`

The logs showed repeated authentication attempts consistent with brute-force activity.

**Result:** The investigation indicated that the brute-force attempt was unsuccessful.

Recorded timestamp associated with the unsuccessful attempt:

`11/Apr/2021:09:16:31 +0000`

### 3. SQL Injection Activity

The following endpoint was targeted:

`/rest/products/search`

The attacker used the parameter:

`q`

SQLmap-related activity in the logs indicated attempts to test the endpoint for SQL injection.

The investigation identified email addresses and passwords among the information retrievable through the vulnerable endpoint.

### 4. File Retrieval Attempts

The attacker attempted to access the FTP-related endpoint:

`/ftp`

The following files were targeted:

- `coupons_2013.md.bak`
- `www-data.bak`

The logs identified two service/account combinations associated with file retrieval activity:

- FTP — `anonymous`
- SSH — `www-data`

### 5. Potential Data Exposure

The product reviews section of the website was used to collect user email addresses.

The SQL injection activity also exposed user-related information, including email addresses and passwords.

These findings indicate potential exposure of sensitive customer information and highlight the importance of protecting web application endpoints and restricting access to sensitive files.

## Attack Summary

| Activity | Finding |
|---|---|
| Reconnaissance | Nmap, Hydra, SQLmap, cURL, Feroxbuster |
| Brute-force target | `/rest/user/login` |
| Brute-force result | Unsuccessful |
| SQL injection target | `/rest/products/search` |
| SQL injection parameter | `q` |
| File retrieval endpoint | `/ftp` |
| Targeted files | `coupons_2013.md.bak`, `www-data.bak` |
| Review scraping | Product reviews |
| Exposed information | Email addresses and passwords |
| File retrieval accounts | `anonymous`, `www-data` |

## MITRE ATT&CK Mapping

| Technique | Description |
|---|---|
| T1595 | Active Scanning |
| T1110 | Brute Force |
| T1190 | Exploit Public-Facing Application |
| T1213 | Data from Information Repositories |
| T1005 | Data from Local System |

*These mappings describe activity categories suggested by the observed behaviour. They should not be treated as proof of every technique without supporting log evidence.*

## Recommended Defensive Actions

1. Implement rate limiting and account lockout protections on authentication endpoints.
2. Use parameterized queries to prevent SQL injection.
3. Validate and sanitize user input on all web application endpoints.
4. Restrict access to FTP directories and sensitive backup files.
5. Disable anonymous FTP access unless explicitly required.
6. Review SSH access and enforce strong authentication.
7. Monitor web access logs for suspicious User-Agent strings, repeated requests, and unusual endpoint access.
8. Avoid exposing sensitive information such as passwords and customer email addresses through application responses.
9. Alert on unusual access to backup files and sensitive directories.

## Skills Demonstrated

- Web server access log analysis
- Reconnaissance detection
- Brute-force investigation
- SQL injection detection
- HTTP endpoint analysis
- Suspicious file access investigation
- Data exposure identification
- MITRE ATT&CK mapping
- SOC investigation documentation

## Conclusion

This investigation demonstrated how web server access logs can reveal multiple stages of suspicious activity, from reconnaissance and authentication attacks to SQL injection and attempts to retrieve sensitive files.

By correlating HTTP requests, endpoints, parameters, and account activity, I identified potential security weaknesses and documented defensive measures to reduce the risk of similar attacks.

**Status:** Completed

**Environment:** TryHackMe — Simulated training environment

**Purpose:** Educational SOC analyst and Blue Team practice.