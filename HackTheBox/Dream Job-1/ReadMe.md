# Hack The Box Sherlock  : Dream Job-1

## Overview

This investigation focused on researching **Operation Dream Job**, an attack campaign attributed to the Lazarus Group. The exercise involved analysing threat intelligence, reviewing adversary tactics, identifying malware characteristics, and investigating file indicators using VirusTotal.

The investigation demonstrated how SOC analysts can combine threat intelligence sources with file reputation and malware metadata to understand an attack campaign.

## Investigation Objectives

- Identify the threat actor associated with Operation Dream Job.
- Determine when the campaign was first observed.
- Identify related campaigns and adversary techniques.
- Investigate malware and remote access capabilities.
- Analyse file hashes using VirusTotal.
- Identify suspicious filenames, execution relationships, and contacted URLs.
- Map observed behaviours to MITRE ATT&CK.

## Investigation Findings

### 1. Threat Actor Identification

The investigation identified the **Lazarus Group** as the threat actor associated with Operation Dream Job.

The campaign is associated with targeted job-related lures designed to attract potential victims.

**Campaign:** Operation Dream Job  
**MITRE ATT&CK Campaign ID:** `C0022`  
**Threat Actor:** Lazarus Group

### 2. Campaign Timeline

The campaign was first observed in:

```text
September 2019
```

Two associated campaigns were identified:

- Operation North Star
- Operation Interception

This information helped establish the broader threat intelligence context surrounding the activity.

### 3. Adversary Techniques

The investigation identified the following techniques associated with the campaign:

| Activity | Finding |
|---|---|
| Binary proxy execution | Regsvr32 and Rundll32 |
| Lateral movement | Internal Spearphishing |
| Lateral movement technique ID | T1534 |
| Remote Access Trojan | DRATzarus |
| Malware execution | Native API |
| Sandbox evasion | Time-Based Evasion |

These findings illustrate how the adversary used legitimate Windows system binaries and malware capabilities during the campaign.

### 4. Malware Investigation

The investigation identified **DRATzarus** as a Remote Access Trojan associated with Operation Dream Job.

The malware's documented characteristics included:

- Native API execution.
- Time-based sandbox evasion.

These capabilities are relevant when investigating suspicious processes and analysing malware behaviour in controlled environments.

### 5. File Hash Analysis

The investigation used VirusTotal to examine three file hashes supplied with the challenge.

**First file**

```text
7bb93be636b332d0a142ff11aedb5bf0ff56deabba3aa02520c85bd99258406f
```

Identified filename:

```text
IEXPLORE.EXE
```

**Second file**

```text
adce894e3ce69c9822da57196707c7a15acee11319ccc963b84d83c23c3ea802
```

File creation timestamp:

```text
2020-05-12 19:26:17
```

Execution parent:

```text
BAE_HPC_SE.iso
```

**Third file**

```text
0160375e19e606d06f672be6e43f70fa70093d2a30031affd2929a5c446d07c1
```

Filename associated with the campaign:

```text
Salary_Lockheed_Martin_job_opportunities_confidential.doc
```

The filename was consistent with the campaign's use of fake job opportunities as lures.

### 6. Network Indicator Investigation

VirusTotal relationship data identified a URL contacted by the file associated with the third hash.

**Observed URL:**

```text
https://markettrendingcenter.com/lk_job_oppor.docx
```

**Recorded date:**

```text
2022-08-03
```

This indicator provided additional context for the file's network activity and supported further investigation of potentially malicious infrastructure.

## Key Findings Summary

| Investigation Area | Finding |
|---|---|
| Threat actor | Lazarus Group |
| Campaign | Operation Dream Job |
| Campaign ID | C0022 |
| First observed | September 2019 |
| Associated campaigns | Operation North Star, Operation Interception |
| Proxy execution binaries | Regsvr32, Rundll32 |
| Lateral movement | Internal Spearphishing |
| Technique ID | T1534 |
| Remote Access Trojan | DRATzarus |
| Malware execution | Native API |
| Sandbox evasion | Time-Based Evasion |
| First hash filename | IEXPLORE.EXE |
| Second file creation time | 2020-05-12 19:26:17 |
| Second file execution parent | BAE_HPC_SE.iso |
| Third file name | Salary_Lockheed_Martin_job_opportunities_confidential.doc |
| Contacted URL | `markettrendingcenter.com/lk_job_oppor.docx` |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1218.010 | Regsvr32 | System binary proxy execution |
| T1218.011 | Rundll32 | System binary proxy execution |
| T1534 | Internal Spearphishing | Lateral movement |
| T1106 | Native API | Malware execution |
| T1497.003 | Time Based Checks | Sandbox evasion |

*These mappings describe techniques documented for the campaign and malware. They do not imply that every technique was independently observed in a single endpoint's telemetry.*

## Tools and Resources

- **MITRE ATT&CK:** Campaign and technique research.
- **VirusTotal:** File hash reputation, metadata, execution relationships, and contacted URLs.
- **IOC analysis:** Identification and documentation of file and network indicators.

## Recommended Defensive Actions

1. Monitor for suspicious use of Regsvr32 and Rundll32.
2. Investigate unexpected execution of files delivered through job-related documents or archives.
3. Monitor internal phishing activity and suspicious lateral movement.
4. Analyse suspicious executables using file hashes and reputable threat intelligence sources.
5. Review network connections to known or suspected malicious infrastructure.
6. Use endpoint detection tools to identify unusual native API and malware execution behaviour.
7. Apply application control and least-privilege policies.
8. Educate employees about fake recruitment offers and unexpected job-related attachments.

## Skills Demonstrated

- Threat intelligence research
- Threat actor identification
- MITRE ATT&CK analysis
- Malware capability investigation
- File hash analysis
- VirusTotal investigation
- IOC identification
- Network indicator analysis
- Campaign research
- SOC investigation documentation

## Conclusion

I investigated Operation Dream Job by researching its associated threat actor, campaign history, adversary techniques, and malware characteristics.

I also analysed three file hashes using VirusTotal to identify filenames, file metadata, execution relationships, and a contacted URL.

This investigation strengthened my understanding of how threat intelligence and malware indicators can be combined to support SOC investigations, identify suspicious activity, and improve defensive monitoring.

**Status:** Completed

**Platform:** Hack The Box  : Sherlock

**Focus:** Threat Intelligence and Blue Team Investigation

**Purpose:** SOC Analyst Tier 1 and Blue Team practice.