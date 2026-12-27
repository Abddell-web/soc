# TryHackMe : Packed Light

## Overview

This investigation focused on analysing a network packet capture to identify suspicious Python script activity and recover data transmitted through a covert HTTP communication channel.

The analysis involved inspecting HTTP requests in Wireshark, extracting a suspicious Python script, understanding its keyboard-monitoring functionality, and decoding information hidden inside HTTP Cookie headers.

The investigation demonstrated how malware can use legitimate web traffic to exfiltrate captured information while attempting to blend in with normal HTTP communication.

## 1. Network Traffic Analysis

The investigation began by examining the supplied PCAPNG file in Wireshark.

The following display filter was used to identify HTTP requests:

```text
http.request
```

Packet 16 stood out because it contained a Python script named:

`updates.py`

The script was extracted using:

**File → Export Objects → HTTP**

The extracted file was then examined to understand its functionality.

## 2. Python Script Analysis

Static analysis of `updates.py` revealed several Python libraries that indicated suspicious behaviour.

| Library | Purpose |
|---|---|
| `pynput.keyboard` | Capturing keyboard input |
| `requests` | Sending HTTP requests |
| `base64` | Encoding collected data |

The use of keyboard monitoring together with HTTP communication suggested a keylogging and data exfiltration mechanism.

## 3. Identifying the Covert Communication Channel

Further examination of the Python script revealed that captured information was transmitted through an HTTP Cookie header.

The cookie parameter used was:

`hotel_sess_state`

The relevant HTTP requests contained values similar to:

```http
Cookie: hotel_sess_state=HA==
```

Rather than transmitting the captured information in an obvious request body, the script placed encoded data inside the cookie value.

This demonstrated how attackers can abuse ordinary HTTP headers as covert communication channels.

## 4. Understanding the Encoding Process

The script revealed that each character was processed using XOR before being encoded with Base64.

The encoding sequence was:

1. Original character
2. XOR operation
3. Base64 encoding
4. Storage in the HTTP Cookie header

To recover the original information, the reverse process was required:

1. Extract the cookie values.
2. Decode the Base64 data.
3. Reverse the XOR operation.
4. Reconstruct the original text.

This was important because Base64 decoding alone did not produce readable information. The XOR operation still needed to be reversed.

## 5. Extracting HTTP Cookie Values

Wireshark was used to inspect the HTTP requests sent after the Python script was downloaded.

The first relevant cookie value appeared in packet 391:

```text
HA==
```

The following packet contained:

```text
AA==
```

The subsequent cookie values were collected from the HTTP request headers and assembled in their original order.

Preserving the sequence was essential because the values represented individual parts of the transmitted information.

## 6. Base64 Decoding

The collected cookie values were decoded using CyberChef.

Operation:

```text
From Base64
```

The resulting data contained unreadable characters.

This was expected because the data had undergone XOR encryption before Base64 encoding.

The investigation therefore continued by examining the Python script to identify the XOR key.

## 7. Identifying the XOR Key

Static analysis of `updates.py` revealed the XOR key:

```text
H0t3lSt@ff0NlyK3epS3cr3t!
```

The script indicated that UTF-8 encoding was used during processing.

This information provided the necessary context to reverse the XOR operation and recover the original data.

## 8. Recovering the Hidden Data

The Base64-decoded values were combined and examined using the identified XOR key.

The first decryption attempt did not produce the expected readable result. Further analysis revealed that the key alignment needed to be adjusted.

The recovered data was validated against the expected TryHackMe flag format.

This completed the investigation into the covert data transmission mechanism.

## Investigation Summary

| Finding | Result |
|---|---|
| Network analysis tool | Wireshark |
| Suspicious script | `updates.py` |
| Suspicious packet | `16` |
| Script download method | HTTP |
| Keyboard monitoring library | `pynput.keyboard` |
| HTTP communication library | `requests` |
| Encoding library | `base64` |
| Covert communication channel | HTTP Cookie header |
| Cookie parameter | `hotel_sess_state` |
| First collected cookie value | `HA==` |
| Second collected cookie value | `AA==` |
| XOR key | Redacted from public report |
| Decoding tool | CyberChef |
| Character encoding | UTF-8 |

## Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Network packet analysis |
| CyberChef | Base64 decoding and XOR transformation |
| Visual Studio Code | Static Python script analysis |
| Python | Understanding the encoding and data collection logic |

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Input Capture: Keylogging | T1056.001 | Python script used keyboard monitoring functionality |
| Application Layer Protocol: Web Protocols | T1071.001 | HTTP requests used for communication |
| Exfiltration Over Web Service | T1567 | Relevant to data exfiltration over web-based communication; the specific service technique requires further evidence |
| Obfuscated Files or Information | T1027 | XOR and Base64 transformations concealed the transmitted information |
| Data Encoding | T1132 | Base64 encoding used to represent the collected data |

## Conclusion

The investigation identified a suspicious Python script named `updates.py` transferred through HTTP.

Static analysis revealed keyboard-monitoring functionality using `pynput.keyboard`, while the `requests` and `base64` libraries supported communication and data encoding.

The investigation also uncovered a covert channel that transmitted encoded information through the `hotel_sess_state` HTTP Cookie header.

By extracting the cookie values, decoding Base64, and reversing the XOR operation using the key identified in the script, the hidden data could be recovered.

**Verdict:** Python-based keylogging functionality and covert HTTP cookie data transmission identified through network forensic analysis.

## Recommended Defensive Actions

- Monitor suspicious Python scripts downloaded through HTTP.
- Investigate unexpected use of keyboard-monitoring libraries.
- Inspect unusual or high-frequency HTTP Cookie values.
- Monitor outbound HTTP requests containing unusually encoded data.
- Analyse downloaded scripts before execution.
- Use endpoint detection tools to identify unauthorized keyboard monitoring.
- Correlate network traffic with endpoint telemetry to identify possible data theft.
- Restrict unauthorized Python execution where appropriate.

## Skills Demonstrated

- Wireshark packet capture analysis
- HTTP request inspection
- HTTP object extraction
- Python static analysis
- Keylogger identification
- Covert channel detection
- HTTP Cookie analysis
- Base64 decoding
- XOR decryption
- CyberChef usage
- Data exfiltration investigation
- MITRE ATT&CK mapping

## Disclaimer

This investigation was completed in a TryHackMe training environment for educational and defensive cybersecurity purposes. The report documents the analysis of supplied challenge artifacts.