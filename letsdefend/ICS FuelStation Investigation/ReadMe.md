# LetsDefend  : ICS FuelStation Investigation

## Overview

This investigation focused on a simulated cyberattack against an Industrial Control System (ICS) used in a petroleum fuel station.

The investigation involved analysing network traffic to identify reconnaissance, unauthorized access to the tank gauge system, access to sensitive delivery and shift reports, and manipulation of tank information.

The attacker also attempted to extort the organization by changing tank gauge values and product names to communicate a ransom demand.

The investigation demonstrated how network packet analysis can help SOC analysts identify suspicious activity targeting industrial environments.

## Investigation Objectives

- Identify when the attacker started and stopped scanning the subnet.
- Identify the internal asset used by the threat actor.
- Determine which ports were accessible on the target system.
- Identify the vendor and hostname of the automated tank gauge system.
- Investigate unauthorized access to delivery and shift reports.
- Identify suspicious tank readings and inventory information.
- Determine the ransom demand and attacker contact address.
- Reconstruct the attack timeline and document the findings.

## Tools Used

- **Wireshark**  : Network packet capture analysis.
- **TCP filtering**  : Identifying scanning and connection activity.
- **Follow TCP Stream**  : Inspecting communications between the attacker and ICS system.
- **Packet analysis**  : Reviewing tank gauge requests, responses, and suspicious activity.

## Investigation Findings

### 1. Network Reconnaissance

The attacker initially scanned the subnet to identify accessible services and potential targets.

**Port scanning start:**

```text
2025-08-27 07:27:31
```

**Port scanning stop:**

```text
2025-08-27 07:27:34
```

The scanning activity indicated reconnaissance against the internal network before the attacker interacted with the target system.

### 2. Internal Asset Identification

The internal IP address associated with the threat actor's activity was:

```text
10.10.32.130
```

This address was identified as the internal asset used by the threat actor during the investigation.

### 3. Open Ports and ICS Service

The investigation identified two relevant open ports on the system.

| Port | Finding |
|---|---|
| 21 | FTP service |
| 10001 | ICS tank gauge system |

Port 10001 was associated with communication involving the industrial control system.

Port 21 was another accessible service identified during the investigation.

### 4. Automated Tank Gauge System

The automated tank gauge system was identified as being manufactured by:

```text
Veeder
```

The petroleum pump being targeted was:

```text
LD Refinery
```

The hostname of the machine running the tank gauge software was:

```text
ld-petroleum-site-6
```

These details helped identify the affected industrial equipment and the system involved in the incident.

### 5. Unauthorized Access to Delivery Reports

The attacker accessed the station's delivery reports using the following function code:

```text
i20200
```

The last delivery recorded in the reports occurred at:

```text
2025-08-27 02:24
```

Access to delivery information is particularly sensitive in a fuel station environment because it can reveal operational and inventory details.

### 6. Access to Shift Reports

The attacker also gained access to the site's shift reports.

**Access timestamp:**

```text
2025-08-27 07:35
```

This indicated that the attacker accessed additional operational information after the initial subnet scanning activity.

### 7. Tank Leak Detection

A leak was detected from one of the tanks at:

```text
03:14 AM
```

This was an important operational finding because tank leakage can affect safety, environmental conditions, and fuel inventory accuracy.

### 8. Inventory and Tank Information

The investigation identified the following tank and product information:

**First product inventory status:**

```text
filling-in-progress
```

**Second gasoline product temperature:**

```text
-34.66
```

**Product stored in the fourth tank:**

```text
jetfuel
```

These values were relevant to understanding the state of the tank gauge system during the incident.

### 9. Ransom Demand and Attacker Identification

The attacker manipulated tank gauge values and changed product names to deliver a ransom message to the organization and its staff.

**Ransom demand:**

```text
50 ethereum
```

**Attacker email address:**

```text
legiongroup@protonmail.com
```

The manipulation of industrial control information, combined with the ransom demand, indicated an extortion attempt targeting the petroleum station's operations.

## Attack Timeline

| Date and Time | Event |
|---|---|
| 2025-08-27 02:24 | Last delivery recorded in the delivery reports |
| 2025-08-27 03:14 AM | Leak detected from one of the tanks |
| 2025-08-27 07:27:31 | Port scanning activity started |
| 2025-08-27 07:27:34 | Port scanning activity stopped |
| 2025-08-27 07:35 | Attacker accessed the site's shift reports |

*The timeline combines the challenge's reported timestamps. The leak and delivery entries are operational events and should not automatically be attributed to the attacker.*

## Key Findings Summary

| Investigation Item | Finding |
|---|---|
| Port scan start | `2025-08-27 07:27:31` |
| Port scan stop | `2025-08-27 07:27:34` |
| Internal asset used by threat actor | `10.10.32.130` |
| Additional open port | `21` |
| ICS system port | `10001` |
| Tank gauge vendor | Veeder |
| Petroleum pump | LD Refinery |
| Delivery report function code | `i20200` |
| Tank leak detection time | `03:14 AM` |
| First product inventory status | `filling-in-progress` |
| Last delivery time | `2025-08-27 02:24` |
| Shift report access | `2025-08-27 07:35` |
| Second gasoline product temperature | `-34.66` |
| Fourth tank product | `jetfuel` |
| Tank gauge hostname | `ld-petroleum-site-6` |
| Ransom demand | `50 ethereum` |
| Attacker email | `legiongroup@protonmail.com` |

## MITRE ATT&CK Mapping

| Technique ID | Technique | Investigation Relevance |
|---|---|---|
| T1046 | Network Service Discovery | Subnet and port scanning |
| T1078 | Valid Accounts | Potential unauthorized access using legitimate credentials; requires authentication evidence |
| T1005 | Data from Local System | Access to operational information; exact collection method requires further evidence |
| T1490 | Inhibit System Recovery | Not established by the supplied findings; not included as a confirmed technique |
| T1499 | Endpoint Denial of Service | Not established by the supplied findings; not included as a confirmed technique |

*MITRE ATT&CK mappings should be treated as behavioural context, not proof. The available findings directly support network scanning and unauthorized access to operational information, but do not establish every possible attack technique.*

## Recommended Defensive Actions

1. Restrict access to ICS devices using network segmentation and strict firewall rules.
2. Allow only authorized hosts to communicate with tank gauge systems.
3. Investigate unexpected connections to ports 21 and 10001.
4. Monitor network traffic for unusual scanning and repeated connection attempts.
5. Restrict access to delivery reports, shift reports, and other sensitive operational information.
6. Implement authentication and authorization controls for ICS management interfaces.
7. Monitor changes to tank levels, product names, temperatures, and inventory status.
8. Alert on unexpected changes to industrial control system configurations and readings.
9. Preserve network packet captures and system logs for incident response.
10. Establish an ICS incident response plan that prioritizes personnel safety and safe operation of industrial equipment.
11. Verify tank readings through independent monitoring systems before making operational decisions.
12. Investigate the attacker's email address and related infrastructure through approved threat intelligence processes.

## Skills Demonstrated

- Industrial Control System security investigation
- Wireshark packet analysis
- TCP port scanning detection
- Network reconnaissance investigation
- ICS service identification
- Industrial protocol traffic analysis
- Operational data access investigation
- Tank gauge system analysis
- Incident timeline reconstruction
- Ransomware and extortion investigation
- IOC documentation
- SOC incident reporting

## Conclusion

I completed an investigation into a simulated attack against a petroleum station's Industrial Control System.

I identified the internal asset used by the threat actor, the scanning timeframe, accessible services, and the automated tank gauge system involved in the incident.

I also investigated unauthorized access to delivery and shift reports, reviewed tank inventory information, and identified the ransom demand and associated email address.

This challenge strengthened my understanding of network traffic analysis and the importance of protecting industrial control systems from unauthorized access, data manipulation, and extortion.

**Status:** Completed

**Platform:** LetsDefend

**Environment:** Simulated ICS / Fuel Station investigation

**Tools:** Wireshark

**Focus:** ICS Security, Network Forensics, and Blue Team Incident Response

**Purpose:** SOC Analyst Tier 1 and Blue Team practice.