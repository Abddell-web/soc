# TryHackMe : Masterminds

## Overview

This investigation focused on analysing network traffic from three separate malware infection scenarios.

Using Brim and Zeek logs, I examined suspicious HTTP requests, DNS queries, executable downloads, and Suricata alerts to identify compromised hosts, malicious infrastructure, and malware families.

The investigation covered three infections involving Emotet, RedLine Stealer, and Phorphiex.

## Infection 1 : Emotet

### 1. Identifying the Victim

The first step was analysing the source IP addresses in the network logs to identify the compromised endpoint.

| Finding | Result |
|---|---|
| Victim IP address | `192.168.75.249` |

### 2. Suspicious HTTP Requests

The victim attempted HTTP connections to two suspicious domains that returned `404 Not Found`.

| Finding | Result |
|---|---|
| First suspicious domain | `cambiasuhistoria.growlab.es` |
| Second suspicious domain | `www.letscompareonline.com` |

A further successful HTTP request was identified through its response body length.

| Finding | Result |
|---|---|
| Successful HTTP domain | `ww25.gocphongthe.com` |
| Destination IP | `199.59.242.153` |
| Response body length | `1,309` bytes |

### 3. DNS and Download Analysis

DNS query analysis identified repeated requests to a suspicious domain.

| Finding | Result |
|---|---|
| DNS domain | `cab.myfkn.com` |
| Unique DNS requests | `7` |
| HTTP URI | `/cgi-bin/JBbb8/` |

The investigation also identified an executable download.

| Finding | Result |
|---|---|
| Download server IP | `185.239.243.112` |
| Downloaded executable | `catzx.exe` |
| Identified malware family | Emotet |

VirusTotal community intelligence provided additional context for identifying the malware family.

## Infection 2 : RedLine Stealer

### 1. Identifying the Victim

The second infection involved a different endpoint within the same internal network.

| Finding | Result |
|---|---|
| Victim IP address | `192.168.75.146` |

### 2. Suspicious POST Connections

HTTP traffic analysis identified repeated POST requests from the compromised host to an external IP address.

| Finding | Result |
|---|---|
| Destination IP | `5.181.156.252` |
| Number of POST connections | `3` |

### 3. Malicious Binary Download

Further inspection of HTTP GET requests identified the domain and URI used to download the binary.

| Finding | Result |
|---|---|
| Download domain | `hypercustom.top` |
| Download URI | `/jollion/apines.exe` |
| Download server IP | `45.95.203.28` |

Suricata generated two alerts with the category:

`A Network Trojan was detected`

| Finding | Result |
|---|---|
| Alert source IP | `192.168.75.146` |
| Alert destination IP | `45.95.203.28` |
| Malware family | RedLine Stealer |

URLhaus intelligence was used to identify the stealer associated with the suspicious domain.

## Infection 3 : Phorphiex

### 1. Identifying the Victim

The third infection involved another endpoint generating suspicious network traffic.

| Finding | Result |
|---|---|
| Victim IP address | `192.168.75.232` |

### 2. Identifying Command-and-Control Domains

HTTP GET request analysis identified three suspicious domains used to download binaries.

The domains were ordered chronologically from earliest to latest.

| Order | Domain |
|---|---|
| 1 | `efhoahegue.ru` |
| 2 | `afhoahegue.ru` |
| 3 | `xfhoahegue.ru` |

The associated destination IP addresses were:

| Domain | Destination IP |
|---|---|
| `efhoahegue.ru` | `162.217.98.146` |
| `afhoahegue.ru` | `199.21.76.77` |
| `xfhoahegue.ru` | `63.251.106.25` |

### 3. DNS and Binary Download Activity

Further analysis of the first domain identified DNS and HTTP download activity.

| Finding | Result |
|---|---|
| Unique DNS queries to the first domain's associated infrastructure | `2` |
| Binaries downloaded from `efhoahegue.ru` | `5` |
| Total DNS connections in the capture | `986` |

The HTTP requests also exposed the user-agent string used when downloading the binaries.

```text
Mozilla/5.0 (Macintosh; Intel Mac OS X 10.9; rv:25.0) Gecko/20100101 Firefox/25.0
```

### 4. Malware Family Identification

Open-source intelligence research using the first suspicious domain identified the malware family as:

**Phorphiex**

The domain was researched without directly interacting with the suspicious infrastructure.

## Investigation Summary

| Infection | Victim IP | Malware family |
|---|---|---|
| Infection 1 | `192.168.75.249` | Emotet |
| Infection 2 | `192.168.75.146` | RedLine Stealer |
| Infection 3 | `192.168.75.232` | Phorphiex |

### Key Indicators of Compromise

**Infection 1**
- `cambiasuhistoria.growlab.es`
- `www.letscompareonline.com`
- `ww25.gocphongthe.com`
- `185.239.243.112`
- `catzx.exe`

**Infection 2**
- `5.181.156.252`
- `hypercustom.top`
- `45.95.203.28`
- `/jollion/apines.exe`

**Infection 3**
- `efhoahegue.ru`
- `afhoahegue.ru`
- `xfhoahegue.ru`
- `162.217.98.146`
- `199.21.76.77`
- `63.251.106.25`

## Tools and Techniques

| Tool / Technology | Purpose |
|---|---|
| Brim | Searching and analysing network logs |
| Zeek | Analysing HTTP, DNS, and connection metadata |
| Suricata | Reviewing network intrusion detection alerts |
| VirusTotal | Malware and indicator intelligence |
| URLhaus | Identifying malicious download infrastructure |
| OSINT | Researching malware families and suspicious domains |

### Useful Brim Queries

The following query examples were useful during the investigation.

**Identify source IP addresses:**

```text
* | count() by id.orig_h
```

**Filter HTTP requests with a 404 response:**

```text
id.orig_h==192.168.75.249 status_code==404 | http
```

**Identify successful HTTP requests:**

```text
id.orig_h==192.168.75.249 http status_code!=404
```

**Count unique DNS requests:**

```text
id.orig_h==192.168.75.249 dns | count() by query
```

**Identify HTTP GET requests:**

```text
id.orig_h==192.168.75.146 http method=="GET"
```

**Identify Suricata alerts:**

```text
event_type=="alert" | count() by alert.severity,alert.category | sort count
```

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Ingress Tool Transfer | T1105 | Executable downloads from suspicious external infrastructure |
| Application Layer Protocol: Web Protocols | T1071.001 | HTTP-based communication |
| Application Layer Protocol: DNS | T1071.004 | DNS-based communication observed during the infections |
| Command and Scripting Interpreter | T1059 | Not established by network metadata alone; requires endpoint evidence |

These mappings describe relevant network behaviours. The packet capture alone does not establish every stage of malware execution or post-compromise activity.

## Conclusion

The investigation identified three separate malware infection scenarios affecting different internal hosts.

The first infection involved Emotet-related activity and the download of `catzx.exe`. The second involved RedLine Stealer, with suspicious POST requests and the download of `apines.exe`. The third involved multiple suspicious `.ru` domains, five downloaded binaries, and infrastructure associated with Phorphiex.

Brim and Zeek made it possible to investigate network activity efficiently, while Suricata alerts and external threat intelligence helped validate the findings.

**Verdict:** Three malware infection scenarios identified through network traffic analysis: Emotet, RedLine Stealer, and Phorphiex.

## Recommended Defensive Actions

- Block confirmed malicious domains and IP addresses using validated threat intelligence.
- Investigate the three victim endpoints for downloaded executables and persistence mechanisms.
- Review DNS logs for repeated connections to suspicious infrastructure.
- Monitor unusual HTTP GET and POST activity.
- Use Suricata alerts to identify additional potentially infected systems.
- Isolate affected endpoints when active compromise is suspected.
- Perform endpoint malware analysis before removing suspicious files.
- Correlate network indicators with endpoint telemetry to determine the full impact.

## Skills Demonstrated

- Network traffic analysis
- Brim and Zeek log investigation
- HTTP GET and POST analysis
- DNS query investigation
- Suricata alert analysis
- Malware download identification
- Threat intelligence research
- Emotet identification
- RedLine Stealer identification
- Phorphiex identification
- Indicator of Compromise extraction
- Incident investigation and reporting

## Disclaimer

This investigation was completed in a TryHackMe training environment for educational and defensive cybersecurity purposes. The listed IP addresses and domains are documented as investigation indicators. They should not be accessed directly.