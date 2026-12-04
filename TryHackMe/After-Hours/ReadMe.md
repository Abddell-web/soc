# After Hours : TryHackMe

## 1. Overview

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Hacker Holidays 2026 : Day 12 |
| Room | After Hours |
| Investigation Type | Windows Digital Forensics |
| Role | SOC Analyst : Tier 1 |
| Focus | WMI Persistence and Malware Analysis |
| Status | Completed |

## 2. Introduction

I completed the After Hours room on TryHackMe as part of the Hacker Holidays event.

This practical exercise focused on investigating suspicious Windows persistence hidden inside the Windows Management Instrumentation (WMI) repository.

I analysed Windows forensic artifacts, identified suspicious configuration data, investigated an encoded PowerShell payload, and examined a recovered .NET executable.

The exercise helped me understand how attackers can abuse legitimate Windows features to maintain persistence while avoiding common detection methods.

## 3. Tools and Technologies

- **TryHackMe:** Hands-on digital forensics training environment.
- **Linux Terminal:** Used to inspect and process forensic artifacts.
- **7-Zip:** Used to extract investigation files.
- **Strings:** Used to identify readable content in binary files.
- **Grep:** Used to search for suspicious strings and indicators.
- **Base64:** Used to decode encoded data.
- **Deflate:** Used to decompress the recovered payload.
- **ILSpy:** Used for static analysis of the .NET executable.
- **Windows Management Instrumentation (WMI):** Investigated as a persistence mechanism.

## 4. Investigation Process

### Step 1 : Examining Windows Forensic Artifacts

I started by extracting the provided investigation archive and examining the available files.

The files represented components of the Windows WMI repository.

I identified the following artifacts:

| Artifact | Purpose |
|---|---|
| `OBJECTS.DATA` | Stores WMI objects, classes, instances, and properties |
| `INDEX.BTR` | Supports object indexing |
| `MAPPING1.MAP` | Contains repository mapping information |
| `MAPPING2.MAP` | Contains additional mapping information |
| `MAPPING3.MAP` | Contains additional mapping information |

I learned that the WMI repository can contain valuable forensic evidence that may not be visible through traditional startup and persistence locations.

### Step 2 : Investigating WMI Persistence

I investigated how WMI can be abused to maintain persistence on a Windows system.

I focused on the three main components associated with WMI event subscriptions:

- `__EventFilter`
- `__EventConsumer`
- `__FilterToConsumerBinding`

These components can be combined to trigger actions when specific system events occur.

This investigation helped me understand why WMI persistence can be difficult to identify using conventional persistence checks.

### Step 3 : Identifying Suspicious Configuration Data

I examined the WMI repository for suspicious classes and embedded configuration data.

I identified a custom WMI class:

`Win32_HardwareTelemetry`

I investigated its properties and identified an embedded payload stored in its configuration data.

This demonstrated how attackers can hide malicious content inside legitimate Windows management infrastructure.

### Step 4 : Analysing the PowerShell Payload

I investigated the PowerShell content embedded in the WMI configuration data.

I identified suspicious execution behaviour involving:

- Hidden PowerShell execution.
- Base64-encoded content.
- Compressed payload data.
- Retrieval of configuration information.
- In-memory assembly loading.

I learned how encoded and compressed scripts can make malicious activity harder to detect through basic text inspection.

### Step 5 : Decoding and Recovering the Payload

I examined the encoded data and followed the decoding process to recover the embedded executable.

The analysis involved:

1. Extracting the encoded content.
2. Decoding the Base64 data.
3. Decompressing the Deflate payload.
4. Recovering the embedded executable.
5. Identifying the recovered file as a Windows Portable Executable (PE).

This exercise improved my understanding of how malware can conceal executable content inside configuration data.

### Step 6 : Analysing the .NET Executable

I used ILSpy to perform static analysis of the recovered .NET executable.

I examined its structure and investigated suspicious program behaviour.

I focused on:

- .NET assembly structure.
- Embedded strings and configuration values.
- Process execution logic.
- Suspicious command execution.
- Encoded values.
- Potential backdoor functionality.

I also investigated how the recovered program could create an additional Windows user account.

This helped me understand how static analysis can reveal malicious functionality without executing a suspicious binary.

## 5. Investigation Findings

| Investigation Area | Finding |
|---|---|
| Main forensic artifact | `OBJECTS.DATA` |
| Persistence mechanism | WMI Event Subscription |
| Suspicious WMI class | `Win32_HardwareTelemetry` |
| Embedded script | PowerShell |
| Encoding identified | Base64 |
| Compression identified | Deflate |
| Recovered executable | Windows PE / .NET assembly |
| Static analysis tool | ILSpy |
| Suspicious behaviour | Hidden persistence and account creation |

## 6. Key Skills Practised

Through this practical exercise, I improved my understanding of:

- Windows digital forensics.
- WMI repository analysis.
- WMI event subscription persistence.
- Windows persistence mechanisms.
- PowerShell script analysis.
- Base64 decoding.
- Deflate decompression.
- Embedded payload extraction.
- Portable Executable identification.
- .NET static malware analysis.
- ILSpy usage.
- Suspicious process execution.
- Backdoor behaviour investigation.
- Forensic artifact analysis.
- Indicators of compromise.
- Incident investigation and documentation.

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Event Triggered Execution: Windows Management Instrumentation Event Subscription | T1546.003 | Persistence through WMI event subscriptions |
| Command and Scripting Interpreter: PowerShell | T1059.001 | Execution of commands through PowerShell |
| Deobfuscate/Decode Files or Information | T1140 | Decoding or deobfuscating embedded content |
| Create Account | T1136 | Creating an account for continued access |
| System Binary Proxy Execution | T1218 | Abuse of trusted system utilities, where applicable |

## 8. Detection and Remediation Recommendations

Based on the behaviours investigated, I recommend:

1. Monitor WMI event subscriptions for unexpected filters, consumers, and bindings.
2. Investigate suspicious custom WMI classes and unusual configuration properties.
3. Enable PowerShell logging and monitor suspicious encoded commands.
4. Analyse suspicious executable files using safe static analysis techniques.
5. Monitor unexpected Windows account creation.
6. Review privileged accounts and apply least-privilege principles.
7. Correlate WMI activity with process creation and authentication events.
8. Investigate suspicious persistence mechanisms that are not detected by traditional startup checks.
9. Preserve relevant forensic artifacts during incident response.

## 9. Lessons Learned

This exercise taught me that Windows persistence is not limited to Startup folders, Scheduled Tasks, or registry Run keys.

I learned that WMI can be abused to hide persistence mechanisms and that analysing the raw WMI repository can reveal evidence that conventional tools may overlook.

I also improved my understanding of encoded PowerShell payloads, Base64 decoding, Deflate decompression, and .NET static analysis using ILSpy.

Most importantly, I learned the value of correlating different forensic artifacts to understand how suspicious activity operates on a compromised system.

## 10. Conclusion

I successfully completed the After Hours room on TryHackMe.

This exercise strengthened my Windows forensics and malware analysis skills, particularly in investigating WMI persistence, analysing PowerShell payloads, recovering embedded executables, and examining .NET assemblies.

These skills are valuable for SOC Analyst Tier 1 responsibilities and provide a foundation for more advanced Blue Team and Digital Forensics and Incident Response (DFIR) investigations.

## References

- [TryHackMe – After Hours](https://tryhackme.com/room/hh-afterhours-b090d1f0)
- [MITRE ATT&CK – WMI Event Subscription](https://attack.mitre.org/techniques/T1546/003/)
- [Microsoft – Windows Management Instrumentation](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page)

---

**Author:** SOC Analyst Portfolio Abddell-web
**Focus:** SOC Analysis | Blue Team | Windows Forensics | Malware Analysis | DFIR
