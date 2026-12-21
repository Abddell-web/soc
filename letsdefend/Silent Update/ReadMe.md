# LetsDefend : Silent Update

## Overview

This investigation focused on identifying an SSH intrusion against a public Ubuntu server and confirming the attacker's persistence mechanism.

The analysis followed a sequence of failed SSH authentication attempts, a successful login, an active remote session, and the deployment of a hidden binary executed through a systemd service and timer.

## Investigation Findings

### 1. SSH Brute-Force Activity

The suspicious activity began with repeated SSH authentication failures targeting the `devops` account.

| Finding | Result |
|---|---|
| First failed SSH attempt | `2026-01-30 19:34:45 UTC` |
| Source IP | `146.190.237.83` |
| Failed attempts before successful login | `123` |
| First successful login | `2026-01-30 19:38:42 UTC` |
| Time between first failure and successful login | `3 minutes, 56 seconds` |
| Systemd session ID | `58` |

The volume of failed attempts followed by a successful authentication from the same source IP is consistent with a successful SSH password-guessing or brute-force attack.

### 2. Session and Network Evidence

Additional artifacts helped correlate the successful login with the active remote connection.

| Finding | Result |
|---|---|
| Session ID examined | `60` |
| REALTIME value | `1769801941335566` |
| Active SSH remote endpoint | `146.190.237.83:42944` |

The network snapshot showed an active SSH connection associated with the same IP observed during the authentication failures.

### 3. Systemd Persistence

The investigation identified a systemd service configured to execute a hidden binary.

| Finding | Result |
|---|---|
| Service unit | `system-update.service` |
| Executed binary | `/usr/local/lib/sys/.upd` |
| Restart policy | `always` |
| Service restarts between 19:43:12 and 19:56:15 UTC | `14` |
| Enabling target | `multi-user.target` |

The `always` restart policy causes systemd to attempt to restart the service when its process exits, subject to systemd's restart limits and timing behavior.

### 4. Systemd Timer Configuration

A corresponding systemd timer provided scheduled activation of the persistence service.

| Timer setting | Value |
|---|---|
| `OnBootSec` | `5min` |
| `OnUnitActiveSec` | `15min` |

This configuration schedules activation after system boot and subsequent activations relative to the service's previous activation.

### 5. File System Evidence

The bodyfile provided metadata for the hidden executable.

| Finding | Result |
|---|---|
| File path | `/usr/local/lib/sys/.upd` |
| Modification time (mtime) | `2026-01-30 19:42:09 UTC` |
| MD5 | `3f3521f0a2663a7773867e0fe0bffbb5` |

The file modification time places the binary's recorded modification shortly after the successful SSH login, supporting the suspected intrusion timeline.

## Attack Timeline

| Timestamp (UTC) | Event |
|---|---|
| 19:34:45 | First suspicious SSH authentication failure |
| 19:38:42 | First successful SSH login |
| 19:42:09 | Hidden binary modification time |
| 19:43:12:19:56:15 | Persistence service recorded 14 restarts |

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Brute Force: Password Guessing | T1110.001 | Repeated SSH authentication failures preceding a successful login |
| Valid Accounts: Local Accounts | T1078.003 | Successful access using a local account, if the `devops` account is confirmed as local |
| Systemd Service | T1543.002 | Persistence through a systemd service unit |
| Scheduled Task/Job: Systemd Timers | T1053.006 | Scheduled execution through a systemd timer |

## Conclusion

The investigation established a suspicious SSH authentication sequence involving 123 failed attempts against `devops`, followed by a successful login from `146.190.237.83`.

Subsequent artifacts identified a hidden executable at `/usr/local/lib/sys/.upd`, a persistence service named `system-update.service`, and a systemd timer configured for recurring activation. The service's restart policy and observed restarts provide additional evidence of persistent execution.

**Verdict:** Confirmed suspicious SSH access followed by systemd-based persistence.

## Recommended Defensive Actions

- Restrict SSH access to trusted source IP addresses wherever possible.
- Disable password-based SSH authentication when key-based authentication is practical.
- Review and secure the `devops` account and other privileged accounts.
- Preserve authentication logs, systemd unit files, timer files, and relevant filesystem metadata.
- Isolate the affected server if active compromise is suspected.
- Investigate the hidden binary in a controlled environment before determining its functionality.
- Review systemd services and timers for unauthorized persistence.

## Skills Demonstrated

- Linux SSH authentication log analysis
- Identification of brute-force activity
- Correlation of authentication and network evidence
- Linux systemd service and timer investigation
- Persistence mechanism identification
- Filesystem timeline analysis
- MD5 hash identification
- MITRE ATT&CK technique mapping

## Disclaimer

This investigation was completed in a LetsDefend training environment for educational and defensive security purposes. The findings are documented as part of my SOC Analyst learning portfolio.