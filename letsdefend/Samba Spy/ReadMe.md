# LetsDefend  : Samba Spy

## Overview

**Samba Spy** is a LetsDefend malware analysis challenge focused on investigating a suspicious Java application (`.jar` file).

The investigation involved reverse engineering Java code, identifying anti-analysis techniques, examining environment checks, and understanding how the malware extracts and executes a second-stage payload.

The malware uses virtual machine detection and system language checks to determine whether it should continue execution. It also extracts an archive, disguises a JAR file with a `.png` extension, and executes it through Java.

## Investigation Objectives

- Identify the method responsible for virtual machine detection.
- Determine the system language required for execution.
- Identify the method used to extract an embedded ZIP archive.
- Determine the default extraction directory.
- Identify the second-stage payload.
- Investigate how the extracted payload is executed.
- Identify the additional process used for virtual machine detection.
- Determine how many virtualization vendors are checked.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| JD-GUI | Decompile Java applications and inspect source code |
| Java Decompiler | Analyse Java classes and methods |
| VirusTotal | Investigate file reputation and identify file characteristics |
| PowerShell | Calculate file hashes and inspect files |
| MITRE ATT&CK | Map observed malware techniques |

## Investigation Process

### 1. Extracting the Suspicious Java Application

I started by locating the challenge archive in the `ChallengeFile` directory.

After extracting the archive, I identified the suspicious Java application:

```text
1.jar
```

I opened the file using JD-GUI to inspect its internal Java classes and reconstruct the source code.

The main class identified during analysis was:

```text
JavaApplication1.class
```

This allowed me to inspect the application's methods and understand its execution logic without running the suspicious sample.

### 2. Identifying the Virtual Machine Detection Method

I examined the methods inside `JavaApplication1` and identified:

```java
isRunningInVM()
```

This method checks whether the program is executing inside a virtualized environment.

The application uses system information and virtualization-related indicators to determine whether it should continue execution.

This behaviour is suspicious because malware may attempt to detect virtual machines and analysis sandboxes to avoid security investigation.

**Finding:**

- Virtual machine detection method: `isRunningInVM()`

**MITRE ATT&CK:**
- T1497.001 – Virtualization/Sandbox Evasion: System Checks

### 3. Identifying the Required System Language

I continued examining the Java methods and identified:

```java
isSystemLanguageItalian()
```

This method checks the system language.

The application requires the system language to be Italian before continuing execution.

This suggests that the malware uses an environment-based execution condition, potentially to restrict its targeting or avoid analysis in environments with different language configurations.

**Finding:**

- Required system language: Italian

### 4. Identifying the ZIP Extraction Method

I examined the `extractLibs()` method and found the reference to the embedded archive:

```text
Prodotto.zip
```

The method responsible for extracting the archive was:

```java
extractLibs()
```

The extraction destination was defined through the `DestinationPath` variable.

**Finding:**

- Archive: `Prodotto.zip`
- Extraction method: `extractLibs()`
- Default extraction directory: `C:\Users\Public`

The use of the Public directory is notable because it is accessible to multiple local user accounts and can be used as a staging location for additional payloads.

### 5. Identifying the Second-Stage Payload

I inspected the application's main method to determine which file was accessed after extracting `Prodotto.zip`.

The application referenced:

```text
prodotto.png
```

Although the file used a `.png` extension, the code attempted to execute it as a Java archive.

This is an example of file type masquerading, where a file's extension does not reflect its actual format.

**Finding:**

- Extracted payload name: `prodotto.png`
- Actual file type: JAR

I also used VirusTotal to investigate the file's characteristics and confirm the discrepancy between its extension and actual file format.

### 6. Identifying the Payload Execution Command

I examined the `Runtime.getRuntime().exec()` call used by the application.

The extracted payload was executed using:

```cmd
java -jar C:\Users\Public\Prodotto.png
```

The Java runtime treats the file as a JAR archive despite its `.png` extension.

This behaviour can make the payload less obvious during basic file inspection.

**Finding:**

- Execution command: `java -jar C:\Users\Public\Prodotto.png`

**MITRE ATT&CK:**
- T1036.008 – Masquerading: Masquerade File Type

### 7. Identifying the Additional Virtual Machine Detection Process

I continued analysing the `isRunningInVM()` method to identify another method used to detect virtualized environments.

The application executed the following command:

```cmd
wmic baseboard get manufacturer
```

This command retrieves the motherboard manufacturer information through Windows Management Instrumentation.

The malware compares the returned manufacturer information against known virtualization indicators.

**Finding:**

- Detection command: `wmic baseboard get manufacturer`

This provides another way to identify whether the application is executing inside a virtual machine.

### 8. Identifying the Number of Virtualization Vendors

Finally, I examined the `vmIndicators` list inside the Java application.

The list contained four virtualization vendor indicators.

**Finding:**

- Number of virtualization vendors checked: `4`

This confirmed that the application used multiple environment indicators rather than relying on a single virtualization check.

## Key Findings

| Investigation Question | Finding |
|---|---|
| Initial Java application | `1.jar` |
| Main Java class | `JavaApplication1.class` |
| Virtual machine detection method | `isRunningInVM()` |
| Required system language | Italian |
| ZIP extraction method | `extractLibs()` |
| Embedded archive | `Prodotto.zip` |
| Default extraction directory | `C:\Users\Public` |
| Extracted second-stage file | `prodotto.png` |
| Actual second-stage file type | JAR |
| Payload execution command | `java -jar C:\Users\Public\Prodotto.png` |
| Additional VM detection command | `wmic baseboard get manufacturer` |
| Number of virtualization vendors checked | `4` |

## File Hash

The original Java application was also identified by its SHA-256 hash:

```text
49BBFAC69CA7633414172EC07E996D0DABD3F7811F134EECAFE89ACB8D55B93A
```

This hash can be used as an indicator when searching for the same sample in malware analysis platforms.

## MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Behaviour |
|---|---|---|
| T1497.001 | Virtualization/Sandbox Evasion: System Checks | Checks for virtualized environments |
| T1036.008 | Masquerading: Masquerade File Type | JAR payload disguised with a `.png` extension |
| T1059.007 | Command and Scripting Interpreter: JavaScript | Not applicable to the observed Java implementation; omitted from confirmed mappings |

The investigation directly supports the virtualization checks and file type masquerading techniques. The use of Java alone should not be classified as JavaScript execution.

## Security Recommendations

- Analyse suspicious Java archives before execution.
- Use static analysis tools such as JD-GUI to inspect unfamiliar Java applications.
- Monitor applications that execute `wmic` to collect hardware or system information.
- Investigate suspicious archive extraction into shared directories such as `C:\Users\Public`.
- Detect file extension mismatches by inspecting file signatures and magic bytes.
- Monitor unusual Java command-line execution.
- Use endpoint detection tools to identify suspicious child processes.
- Analyse suspicious files in isolated environments while accounting for anti-VM behaviour.
- Monitor unexpected execution of secondary payloads extracted from archives.
- Preserve file hashes and suspicious samples for threat intelligence and incident response.

## Skills Demonstrated

- Java malware analysis
- Static code analysis
- Java decompilation with JD-GUI
- Anti-VM detection investigation
- System language checks
- Windows Management Instrumentation analysis
- Archive extraction analysis
- Second-stage payload identification
- File type masquerading detection
- VirusTotal investigation
- SHA-256 hash identification
- MITRE ATT&CK mapping
- Malware reverse engineering fundamentals

## Conclusion

I completed the Samba Spy investigation by analysing a suspicious Java application using JD-GUI and VirusTotal.

The investigation identified virtual machine detection through `isRunningInVM()`, a system language requirement of Italian, and the extraction of `Prodotto.zip` into `C:\Users\Public`.

I also identified a second-stage Java archive disguised as `prodotto.png`, which was executed using the Java command:

```cmd
java -jar C:\Users\Public\Prodotto.png
```

Further analysis revealed that the application used the `wmic baseboard get manufacturer` command and checked four virtualization vendor indicators.

This investigation strengthened my understanding of Java malware analysis, anti-analysis techniques, file type masquerading, and static reverse engineering.

---

**Platform:** LetsDefend  
**Challenge:** Samba Spy  
**Category:** Malware Analysis  
**Focus:** Java | JD-GUI | Anti-VM Detection | File Masquerading | Static Analysis

*This documentation is for educational and defensive cybersecurity purposes.*