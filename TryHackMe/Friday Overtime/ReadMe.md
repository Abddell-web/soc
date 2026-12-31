# TryHackMe : Friday Overtime

## Overview

This repository documents my completion of the **Friday Overtime** room on TryHackMe.

The investigation simulated a Cyber Threat Intelligence (CTI) analyst responding to a malware-related security ticket from SwiftSpend Finance. The objective was to analyze provided malware samples, research suspicious DLL files, identify associated malware infrastructure, and enrich indicators using public threat intelligence sources.

The investigation combined static file analysis, OSINT research, MITRE ATT&CK mapping, and VirusTotal intelligence.

**Platform:** TryHackMe  
**Room:** Friday Overtime  
**Category:** Cyber Threat Intelligence / Malware Analysis  
**Analysis Type:** Static Analysis and OSINT  
**Status:** Completed

## Investigation Objectives

- Identify who shared the suspicious malware samples.
- Extract and calculate the SHA-1 hash of a DLL file.
- Identify the malware framework associated with the DLL.
- Research its capabilities and map them to MITRE ATT&CK.
- Identify historical malicious download infrastructure.
- Identify a command-and-control (C2) server.
- Enrich the C2 indicator using VirusTotal.
- Investigate related Android spyware hosted on the same infrastructure.

## Tools Used

| Tool | Purpose |
|---|---|
| Linux Terminal | File extraction and analysis |
| `sha1sum` | Calculate SHA-1 file hashes |
| CyberChef | Defang URLs and IP addresses |
| VirusTotal | Threat intelligence and infrastructure pivoting |
| OSINT | Research malware families and threat actors |
| MITRE ATT&CK | Map identified malware capabilities |

## Investigation Process

### 1. Identifying the Malware Sample Source

I accessed the DocIntel platform and examined the latest message associated with the security ticket.

The message contained a suspicious ZIP archive named `samples.zip`.

**Finding:**
- Sender: `Oliver Bennett`

The archive included several DLL files for further investigation.

### 2. Extracting and Hashing the DLL

I extracted the password-protected archive using the password supplied in the DocIntel message.

I identified the DLL file `pRsm.dll` and calculated its SHA-1 hash using:

```bash
sha1sum pRsm.dll
```

**Finding:**

| Attribute | Value |
|---|---|
| Filename | `pRsm.dll` |
| SHA-1 | `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8` |

The hash provided a unique identifier for searching public malware intelligence databases.

### 3. Identifying the Malware Framework

I researched `pRsm.dll` using public threat intelligence sources.

The investigation connected the DLL to **MgBot**, a modular malware framework associated with the Evasive Panda threat group.

MgBot uses separate DLL components as add-on modules, allowing different capabilities to be incorporated into the framework.

**Finding:**
- Malware framework: `MgBot`
- Associated threat group: `Evasive Panda`

### 4. Mapping Malware Capabilities to MITRE ATT&CK

I reviewed the ESET threat intelligence research associated with the DLL.

The report linked `pRsm.dll` to audio surveillance functionality.

**Finding:**

| Technique | MITRE ID | Description |
|---|---|---|
| Audio Capture | T1123 | Capturing audio through the compromised system |

This capability is relevant to understanding the potential surveillance functionality of the malware framework.

### 5. Identifying the Malicious Download URL

I examined the network indicators documented in the threat intelligence report.

The investigation identified a malicious download URL first observed on November 2, 2020.

**Original URL:**

```text
http://update.browser.qq.com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe
```

I used CyberChef's **Defang URL** operation to convert it into a safer format for reporting.

**Defanged URL:**

```text
hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe
```

### 6. Identifying the Command-and-Control Server

I continued reviewing the historical network indicators associated with the malware modules.

The investigation identified a C2 server first observed on September 14, 2020.

**Original IP address:**

```text
122.10.90.12
```

After using CyberChef's **Defang IP** operation, the result was:

```text
122[.]10[.]90[.]12
```

This indicator could be used for threat hunting, network monitoring, and infrastructure correlation.

### 7. Enriching the C2 Indicator with VirusTotal

I searched for the identified C2 IP address in VirusTotal and examined its related infrastructure and file relationships.

The investigation identified an Android spyware sample associated with the same IP address and hosted in June 2025.

The sample was identified as belonging to the SpyAgent family.

**Finding:**

| Attribute | Value |
|---|---|
| Malware family | SpyAgent |
| Platform | Android |
| Related infrastructure | `122.10.90.12` |
| MD5 | `951F41930489A8BFE963FCED5D8DFD79` |

This demonstrated how infrastructure pivoting can reveal relationships between different malware samples and campaigns.

## Key Findings

| Investigation Item | Finding |
|---|---|
| Malware sample sender | Oliver Bennett |
| Archive | `samples.zip` |
| Investigated DLL | `pRsm.dll` |
| SHA-1 | `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8` |
| Malware framework | MgBot |
| Associated threat group | Evasive Panda |
| MITRE technique | T1123 : Audio Capture |
| Malicious download URL first observed | 2020-11-02 |
| C2 IP first observed | 2020-09-14 |
| C2 IP | `122[.]10[.]90[.]12` |
| Related Android spyware | SpyAgent |
| SpyAgent MD5 | `951F41930489A8BFE963FCED5D8DFD79` |

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Audio Capture | T1123 | Capability associated with the investigated MgBot module |

The mapping reflects the documented capability of the malware module, rather than proof that audio was actually recorded during this investigation.

## Security Recommendations

- Calculate and maintain hashes for suspicious files to support identification and threat intelligence sharing.
- Search suspicious DLLs across trusted threat intelligence platforms.
- Monitor network traffic for known malicious domains and IP addresses.
- Investigate relationships between suspicious infrastructure and other malware samples.
- Use defanged indicators when documenting malicious URLs and IP addresses in public reports.
- Review endpoint telemetry for suspicious DLL loading and unexpected audio capture activity.
- Correlate malware indicators with MITRE ATT&CK to improve detection coverage.

## Conclusion

I completed the **Friday Overtime** room and investigated a malware intelligence case involving the MgBot framework and Evasive Panda.

Through static file analysis, OSINT research, CyberChef, and VirusTotal, I identified the suspicious DLL, calculated its SHA-1 hash, researched its malware framework, mapped its documented capabilities to MITRE ATT&CK, and identified related malicious network infrastructure.

The investigation also demonstrated the value of infrastructure pivoting, where a single C2 indicator can reveal relationships with other malware families and campaigns.

This exercise strengthened my skills in malware intelligence, IOC enrichment, OSINT investigations, threat correlation, and CTI reporting.

**Status:** Completed