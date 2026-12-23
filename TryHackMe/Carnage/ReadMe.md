# TryHackMe : Carnage

## Overview

This investigation focused on analysing a malicious network capture using Wireshark. The objective was to identify suspicious HTTP downloads, malicious domains, Cobalt Strike command-and-control infrastructure, post-infection communication, and malicious email activity.

The analysis involved inspecting HTTP requests and responses, TLS handshakes, DNS queries, TCP conversations, and SMTP traffic to reconstruct the activity observed in the network capture.

## Investigation Findings

### 1. Initial Malicious HTTP Connection

The investigation began by filtering HTTP traffic and identifying the first connection to the malicious IP address.

| Finding | Result |
|---|---|
| First HTTP connection | `2021-09-24 16:44:38 UTC` |
| Downloaded archive | `documents.zip` |
| Hosting domain | `attirenepal.com` |
| Extracted filename | `chart-1530076591.xls` |
| Web server | `LiteSpeed` |
| Server technology/version | `PHP/7.2.34` |

The HTTP response headers provided information about the web server and its software environment.

The downloaded archive contained an Excel file with a suspicious filename.

### 2. Additional Malicious Download Domains

Further analysis of TLS Client Hello packets helped identify additional domains involved in malicious file downloads.

The following three domains were identified:

| Domain |
|---|
| `finejewels.com.au` |
| `thietbiagt.com` |
| `new.americold.com` |

The certificate authority associated with the first domain was identified as:

`GoDaddy`

This investigation demonstrated the value of combining TLS handshake inspection with timestamp correlation to narrow down suspicious network activity.

### 3. Cobalt Strike Command-and-Control Infrastructure

The network capture contained traffic associated with two Cobalt Strike command-and-control servers.

| Finding | Result |
|---|---|
| First C2 IP | `185.106.96.158` |
| Second C2 IP | `185.125.204.174` |
| First C2 domain | `survmeter.live` |
| Second C2 domain | `securitybusinpuff.com` |
| First C2 HTTP Host header | `oscp.verisign.com` |

VirusTotal community intelligence was used to corroborate the identification of the two IP addresses as Cobalt Strike infrastructure.

The HTTP Host header also demonstrated how network traffic can contain domain information that differs from the destination IP address.

### 4. Post-Infection Communication

The investigation identified a domain associated with post-infection network traffic.

| Finding | Result |
|---|---|
| Post-infection domain | `maldivehost.net` |
| First 11 characters sent by victim | `zLIisQRWZI` |
| First packet length sent to C2 | `281` |
| IP-check DNS domain | `api.ipify.org` |
| DNS query timestamp | `2021-09-24 17:00:04 UTC` |

The DNS query to `api.ipify.org` was identified during analysis of the malware's IP-checking activity.

The packet contents and TCP stream information helped identify the data exchanged with the post-infection domain.

### 5. Malspam and SMTP Traffic

The network capture also contained evidence of suspicious email activity.

SMTP traffic was filtered to identify the first observed sender address.

| Finding | Result |
|---|---|
| First observed MAIL FROM address | `farshin@mailfa.com` |
| Total SMTP packets | `1439` |

The SMTP packet analysis provided evidence of email-related activity within the same network capture.

## Investigation Timeline

| Timestamp (UTC) | Event |
|---|---|
| 2021-09-24 16:44:38 | First HTTP connection to malicious IP |
| 2021-09-24 16:44:38 onward | Malicious archive download activity |
| 2021-09-24 16:45:11:16:45:30 | Time window examined for additional malicious download domains |
| 2021-09-24 17:00:04 | DNS query to `api.ipify.org` |

## Wireshark Filters and Techniques

The following filters and analysis features were useful during the investigation.

| Filter / Feature | Purpose |
|---|---|
| `http` | Identify HTTP requests and responses |
| `http.request.method == "GET"` | Find HTTP download requests |
| `tls.handshake.type == 1` | Inspect TLS Client Hello packets |
| `dns` | Investigate DNS queries |
| `smtp` | Identify SMTP traffic |
| `tcp.stream eq 39` | Inspect a specific TCP conversation |
| `Follow TCP Stream` | Reconstruct application-layer communication |
| `Statistics → Conversations` | Identify recurring network communications |
| `Frame contains "MAIL FROM"` | Find SMTP sender information |

## Tools Used

- **Wireshark** : Packet capture inspection and protocol analysis.
- **VirusTotal** : IP and domain reputation research.
- **TCP Stream Analysis** : Reconstructing communication between hosts.
- **DNS Analysis** : Identifying domains associated with suspicious activity.
- **HTTP Analysis** : Examining download requests, responses, and server headers.
- **SMTP Analysis** : Investigating suspicious email traffic.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Ingress Tool Transfer | T1105 | Malicious archive and file download activity |
| Application Layer Protocol: Web Protocols | T1071.001 | HTTP-based communication with suspicious infrastructure |
| Application Layer Protocol: Mail Protocols | T1071.003 | SMTP-related network activity |
| Proxy: Domain Fronting | T1090.004 | Relevant as an investigation consideration when Host headers and destination infrastructure differ; not confirmed by that observation alone |

These mappings describe relevant techniques and investigation leads. The presence of a protocol or suspicious domain alone does not prove that a particular ATT&CK technique was used.

## Conclusion

The investigation identified multiple indicators of malicious network activity within the supplied packet capture.

The analysis uncovered a suspicious ZIP archive download containing an Excel file, additional malicious download domains, two IP addresses associated with Cobalt Strike infrastructure, post-infection communication, and SMTP activity.

Wireshark was essential for reconstructing the network activity through HTTP, TLS, DNS, TCP, and SMTP analysis. VirusTotal community intelligence provided additional context when validating the suspected Cobalt Strike servers.

**Verdict:** Malicious network activity identified, including suspicious downloads, Cobalt Strike command-and-control infrastructure, post-infection communication, and malspam-related traffic.

## Skills Demonstrated

- Network traffic analysis
- Wireshark packet inspection
- HTTP request and response analysis
- TLS handshake investigation
- DNS investigation
- TCP stream reconstruction
- Cobalt Strike C2 identification
- Threat intelligence research with VirusTotal
- SMTP and malspam analysis
- Indicator of Compromise identification
- MITRE ATT&CK mapping
- Incident timeline reconstruction

## Disclaimer

This investigation was completed in a TryHackMe training environment for educational and defensive cybersecurity purposes. Suspicious domains and indicators are documented as forensic findings and should not be visited directly.