# VoIP Traffic Analysis : LetsDefend

## 1. Overview

| Category | Details |
|---|---|
| Platform | LetsDefend |
| Challenge | VoIP Challenge |
| Investigation Type | Network Traffic Analysis |
| Role | SOC Analyst : Tier 1 |
| Tool | Wireshark |
| Protocols | SIP, RTP |
| Attack Type | Vishing (Voice Phishing) |
| Status | Completed |

## 2. Introduction

I completed the VoIP Challenge on LetsDefend to improve my network traffic analysis and incident investigation skills.

The scenario involved a suspicious phone call received by a user named James from someone impersonating a bank representative.

The caller attempted to obtain sensitive personal information, raising suspicion of a Voice Phishing (Vishing) attack.

My objective was to analyse the captured VoIP traffic, investigate call metadata, identify the caller and recipient, and reconstruct the conversation using Wireshark.

## 3. Tools and Technologies

- **LetsDefend:** Hands-on SOC investigation platform.
- **Wireshark:** Used to inspect and analyse network packet captures.
- **SIP (Session Initiation Protocol):** Analysed call signalling information.
- **RTP (Real-time Transport Protocol):** Investigated voice traffic and media streams.
- **RTP Player:** Used to reconstruct and listen to the captured call audio.

## 4. Investigation Process

### Step 1 : Analysing RTP Traffic

I opened the provided packet capture in Wireshark and used the following display filter:

`rtp`

This allowed me to isolate Real-time Transport Protocol packets and investigate the voice traffic.

**Finding:**

- Total RTP packets: `18348`

### Step 2 : Identifying the Call Start Time

I examined the RTP traffic and adjusted Wireshark's time display format to show the full date and time.

I used the packet timestamps to identify when the suspicious call started.

**Finding:**

`2024-05-03 20:36:36`

### Step 3 : Investigating SIP Signalling

I used the following Wireshark display filter:

`sip`

SIP is responsible for establishing, managing, and terminating VoIP sessions.

I followed the SIP call stream to inspect the signalling information and identify the recipient's phone number.

**Finding:**

- James's phone number: `7001`

### Step 4 : Determining the Call Duration

I used Wireshark's Telephony tools to investigate the call duration.

Navigation:

`Telephony → VoIP Calls`

I examined the available call information to determine how long the suspicious conversation lasted.

**Finding:**

`00:01:35`

### Step 5 : Identifying the Caller

I analysed the SIP signalling information and examined the caller details in the `From` field.

This allowed me to identify the phone number associated with the person impersonating the bank.

**Finding:**

- Suspicious caller phone number: `01326947697`

### Step 6 : Reconstructing the Voice Conversation

I used Wireshark's VoIP analysis functionality to reconstruct the captured audio.

Navigation:

`Telephony → VoIP Calls → Play Streams`

I selected the relevant call and used the RTP Player to listen to the reconstructed conversation.

During the analysis, I identified the bank name mentioned by the caller.

**Finding:**

- Impersonated bank: `Bank of Wealth`

### Step 7 : Identifying Sensitive Information

By analysing the reconstructed audio, I identified sensitive information disclosed during the conversation.

**Finding:**

- Social Security Number mentioned: `5678`

This demonstrated how voice phishing attacks can be used to obtain sensitive personal information through social engineering.

## 5. Investigation Findings

| Investigation Question | Finding |
|---|---|
| Total RTP packets | `18348` |
| Call start time | `2024-05-03 20:36:36` |
| James's phone number | `7001` |
| Call duration | `00:01:35` |
| Caller phone number | `01326947697` |
| Impersonated bank | `Bank of Wealth` |
| Social Security Number mentioned | `5678` |

## 6. Important Protocols and Wireshark Filters

| Protocol / Filter | Purpose |
|---|---|
| SIP | VoIP call signalling |
| RTP | Real-time voice and media transmission |
| `sip` | Filter SIP packets |
| `rtp` | Filter RTP packets |
| Telephony → VoIP Calls | Review VoIP call details |
| Follow → SIP Call | Inspect SIP signalling streams |
| Play Streams | Reconstruct and listen to RTP audio |

## 7. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Phishing: Spearphishing Voice | T1598.004 | Obtaining sensitive information through voice-based social engineering |
| Phishing for Information | T1598 | Attempting to obtain information through deceptive communication |

## 8. Detection and Prevention Recommendations

Based on this investigation, I recommend:

1. Educate employees about vishing and social engineering techniques.
2. Never disclose passwords, authentication codes, or sensitive personal information over unsolicited calls.
3. Verify the identity of callers through official communication channels.
4. Monitor suspicious VoIP traffic and unusual call patterns.
5. Preserve packet captures for further investigation when suspicious calls are reported.
6. Use network monitoring tools to investigate unexpected SIP and RTP communications.
7. Establish procedures for reporting suspected impersonation and phishing calls.
8. Protect sensitive personal information and follow appropriate data-handling policies.

## 9. Lessons Learned

Through this practical exercise, I improved my understanding of:

- VoIP communication.
- SIP signalling analysis.
- RTP packet analysis.
- Wireshark display filters.
- Packet capture investigation.
- SIP stream inspection.
- VoIP call reconstruction.
- RTP audio analysis.
- Identifying suspicious caller information.
- Vishing and voice-based social engineering.
- Extracting evidence from network traffic.
- SOC investigation and incident documentation.

## 10. Conclusion

I successfully completed the VoIP Challenge on LetsDefend.

This exercise strengthened my network traffic analysis skills and taught me how to investigate suspicious voice communications using Wireshark.

I gained practical experience analysing SIP and RTP traffic, reconstructing VoIP calls, extracting call metadata, and identifying indicators of a potential vishing attack.

These skills are valuable for SOC Analyst Tier 1 responsibilities, especially network investigations, phishing analysis, alert triage, and incident documentation.

## References

- [LetsDefend – VoIP Challenge](https://app.letsdefend.io/challenge/voip)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [RFC 3261 – SIP](https://www.rfc-editor.org/rfc/rfc3261)
- [RFC 3550 – RTP](https://www.rfc-editor.org/rfc/rfc3550)
- [MITRE ATT&CK – Phishing for Information](https://attack.mitre.org/techniques/T1598/)

---

**Author:** SOC Analyst Portfolio Abddell-web
**Focus:** SOC Analysis | Blue Team | Network Traffic Analysis | VoIP Security | Incident Response