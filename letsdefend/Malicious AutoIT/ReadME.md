# LetsDefend : Malicious AutoIT

## Overview

This investigation focused on analysing a suspicious Windows executable developed using AutoIt.

The objective was to identify file characteristics, inspect executable metadata, unpack the compiled AutoIt script, recover embedded code, and identify the remote infrastructure used to download additional malicious files.

The analysis revealed a suspicious domain, an encoded Windows directory path, and the use of a Windows API function associated with executing code.

## Investigation Objectives

- Calculate the sample's MD5 hash.
- Examine executable entropy using Detect It Easy (DIE).
- Identify the `.text` section's virtual address.
- Extract the executable's timestamp and entry point.
- Unpack the compiled AutoIt executable.
- Identify the domain used by the embedded code.
- Decode the hexadecimal file path.
- Identify the Windows DLL called by the malicious script.

## Tools Used

- **HashCalc** : File hash calculation.
- **Detect It Easy (DIE)** : Executable metadata and entropy analysis.
- **VirusTotal** : File reputation and network indicators.
- **AutoIt-Ripper** : Extraction of compiled AutoIt scripts.
- **PowerShell** : Running the analysis tools and examining extracted code.
- **Hexadecimal decoding** : Recovering encoded strings and file paths.

## Investigation Findings

### 1. Sample Identification

The suspicious sample was provided in the challenge archive:

```text
C:\Users\LetsDefend\Desktop\ChallengeFile\sample.zip
```

The archive password was:

```text
infected
```

After extracting the executable, I calculated its MD5 hash using HashCalc.

<text></text>

**MD5 hash:**

```text
5e53b40cf972f4eb08990999ce17c5c8
```

VirusTotal analysis identified the executable as an AutoIt-based sample.

AutoIt is a Windows scripting language commonly used for GUI automation. However, compiled AutoIt scripts can also be abused to distribute and execute malicious code.

### 2. Executable Entropy Analysis

I examined the executable using Detect It Easy (DIE) and inspected its entropy information.

**Total entropy:**

```text
6.58565
```

Entropy can help identify packed or obfuscated executable content. However, entropy alone is not sufficient to classify a file as malicious or packed.

### 3. PE Section Analysis

The `.text` section was examined in DIE.

**Virtual address:**

```text
0x1000
```

This identified the starting virtual address of the executable's `.text` section.

### 4. PE Timestamp

The executable's timestamp identified by DIE was:

```text
2020-02-26 21:41:13
```

This metadata can provide useful context during malware analysis, although PE timestamps should not be treated as definitive proof of when a file was created because they can be modified.

### 5. Entry Point Address

The executable's entry point was identified as:

```text
0x42800a
```

The entry point indicates where execution begins when the Windows loader starts the program.

### 6. AutoIt Script Extraction

The executable was identified as a compiled AutoIt sample.

To inspect its embedded script, I used **AutoIt-Ripper** to extract the compiled AutoIt content.

The extracted script revealed functionality that:

- Communicated with a remote domain.
- Downloaded two additional files.
- Used a hexadecimal-encoded destination path.
- Called a Windows API function through `user32.dll`.

This analysis made it possible to understand the suspicious behaviour without relying solely on the executable's file reputation.

### 7. Command-and-Control Domain

The embedded malicious code referenced the following domain:

```text
office-cleaner-commander.com
```

This domain was identified as the remote infrastructure used by the script to retrieve additional files.

It should be treated as a suspicious network indicator and investigated in the context of the sample.

### 8. Hexadecimal Path Decoding

The script contained a file path encoded in hexadecimal.

After decoding the value, I recovered the destination directory:

```text
:\Windows\System32\
```

The recovered path indicates that the script intended to place downloaded files in the Windows System32 directory.

The leading colon is retained as reported by the challenge; it should not be interpreted as a complete valid Windows path on its own.

### 9. Windows DLL Analysis

The malicious script called the following DLL:

```text
user32.dll
```

The extracted code referenced the Windows API function:

```text
CallWindowsProcW
```

This API-related activity was part of the script's execution logic and warranted further investigation to understand how the downloaded code was handled.

## Key Findings Summary

| Investigation Item | Finding |
|---|---|
| Sample type | Compiled AutoIt executable |
| MD5 | `5e53b40cf972f4eb08990999ce17c5c8` |
| Entropy | `6.58565` |
| `.text` virtual address | `0x1000` |
| PE timestamp | `2020-02-26 21:41:13` |
| Entry point | `0x42800a` |
| Extraction tool | AutoIt-Ripper |
| Remote domain | `office-cleaner-commander.com` |
| Encoded destination path | `:\Windows\System32\` |
| DLL | `user32.dll` |
| API function reference | `CallWindowsProcW` |
| Additional files | Two files downloaded by the script |

## MITRE ATT&CK Mapping

| Technique | Description | Investigation Relevance |
|---|---|---|
| T1027 | Obfuscated Files or Information | Encoded path and compiled script analysis |
| T1140 | Deobfuscate/Decode Files or Information | Extracting and decoding embedded script content |
| T1105 | Ingress Tool Transfer | Downloading additional files from remote infrastructure |
| T1071.001 | Web Protocols | HTTP-based communication indicated by the sample's retrieval behaviour |
| T1059.010 | AutoHotKey & AutoIT | AutoIt script execution |

*These mappings describe behaviours indicated by the extracted script. They do not independently establish successful execution of every downloaded file or the final impact on a host.*

## Indicators of Compromise (IOCs)

| Indicator Type | Value |
|---|---|
| MD5 | `5e53b40cf972f4eb08990999ce17c5c8` |
| Domain | `office-cleaner-commander.com` |
| Destination directory | `:\Windows\System32\` |
| DLL reference | `user32.dll` |

## Recommended Defensive Actions

1. Investigate DNS requests and outbound connections to `office-cleaner-commander.com`.
2. Monitor endpoints for suspicious AutoIt executables.
3. Inspect unexpected files written to the Windows System32 directory.
4. Analyse downloaded files separately in an isolated malware-analysis environment.
5. Monitor suspicious use of Windows API functions by unsigned or unexpected processes.
6. Use endpoint detection tools to identify unusual process execution and file creation.
7. Preserve executable samples and calculate hashes before analysis.
8. Correlate network indicators with endpoint telemetry to determine whether additional payloads were successfully downloaded or executed.

## Skills Demonstrated

- Windows malware analysis
- AutoIt executable analysis
- MD5 hash calculation
- PE metadata examination
- Entropy analysis
- Executable section analysis
- AutoIt script extraction
- Hexadecimal decoding
- Windows API investigation
- Command-and-control identification
- IOC documentation
- MITRE ATT&CK mapping

## Conclusion

I completed the analysis of a suspicious AutoIt executable using HashCalc, Detect It Easy, VirusTotal, and AutoIt-Ripper.

I identified the executable's hash, entropy, PE metadata, and entry point. After extracting the embedded AutoIt script, I identified a suspicious remote domain, two additional file downloads, an encoded Windows directory path, and a reference to `user32.dll`.

This investigation strengthened my understanding of Windows malware analysis, script extraction, executable metadata, and identifying suspicious network indicators.

**Status:** Completed

**Platform:** LetsDefend

**Focus:** Windows Malware Analysis and Blue Team Investigation

**Purpose:** SOC Analyst Tier 1 and Blue Team practice.