# Day 16: Tracing an SSH brute-force attack in Linux authentication logs

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-17 | Log analysis and incident investigation | Terminal and the Linux authentication log |

## What it covered

An SSH brute-force attack is someone trying login after login against a server's SSH service until a username and password pair works. Every attempt is written to the Linux authentication log, so the attack can be rebuilt afterwards from that file alone. The room was an investigation of such a log. The goals were to find the attacker's IP, the usernames they tried, which of those usernames are real accounts on the system, and the time the first account was cracked.

## How a brute force shows up in the log

```mermaid
sequenceDiagram
    participant A as Attacker (one IP)
    participant S as sshd on the server
    participant L as Auth log
    A->>S: try a username that does not exist
    S->>L: Invalid user ... from IP
    A->>S: try a real account, wrong password (many times)
    S->>L: Failed password for ... from IP
    A->>S: try a real account, right password
    S->>L: Accepted password for ... from IP
    Note over L: first Accepted line from the attacker's IP is the time of compromise
```

Reading it in order gives a short timeline: who attacked, what they tried, what was real, and when it worked.

## What I learned

| Idea | Short version |
|---|---|
| Where the log lives | `/var/log/auth.log` on Debian and Ubuntu, `/var/log/secure` on RHEL family systems |
| A log line | Timestamp, host, process (`sshd[PID]`) and a message |
| The brute-force pattern | Many failures from one IP, close together, often across many usernames |
| Finding the attacker | Count failures per source IP; the attacker stands far above users who mistyped once |
| Targeted usernames | The usernames in the failed lines are the attacker's guess list |
| Real vs fake accounts | OpenSSH logs a nonexistent name as "Invalid user", and a real one as "Failed password for" without that word |
| The compromise | The first "Accepted password" from the attacker's IP marks when the brute force succeeded |

### Message types

The wording is OpenSSH's standard format. The example values are made up (a documentation IP and generic names), not the room's.

| Example line | Meaning |
|---|---|
| `Invalid user admin from 203.0.113.50` | Username does not exist |
| `Failed password for invalid user test from 203.0.113.50` | Wrong password for a name that does not exist |
| `Failed password for alice from 203.0.113.50` | Wrong password for a real account |
| `Accepted password for alice from 203.0.113.50` | Login succeeded |
| `session opened for user alice` | A session started after the login |

## Background: defences

This section is background I added after the room.

| Defence | Why it helps |
|---|---|
| SSH keys only (`PasswordAuthentication no`) | There is no password left to guess |
| `PermitRootLogin no` and `AllowUsers` | Shrinks the list of accounts worth attacking |
| fail2ban or similar | Bans an IP after a set number of failures |
| SSH behind a VPN, not open to the internet | The attacker never reaches the login prompt |
| Alerting on many failures from one IP | The SOC sees it while it happens, not afterwards |

Related references: MITRE ATT&CK T1110 (Brute Force, including T1110.001 Password Guessing and T1110.003 Password Spraying) and CWE 307 (Improper Restriction of Excessive Authentication Attempts).

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 1](day-01.md) read Windows event logs; this was the Linux side. [Day 13](day-13.md) covered the SIEM alert this investigation would follow. [Day 2](day-02.md) showed why weak passwords make a brute force work. |
| HTB CJCA | Linux fundamentals: users, `/etc/passwd` and reading logs from the shell |
| ISC2 CC | Incident response (Domain 2) and access control, lockout and logging (Domain 5) |
| Automotive and OT | Telematics backends and OT jump hosts often run Linux with SSH. IEC 62443 asks for limits on failed logins and auditable events, and UN R155 asks for monitoring and response to attacks. |

[Back to the day list](README.md)
