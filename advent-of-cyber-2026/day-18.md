# Day 18: Living off the land (LOTL) attacks and Windows log investigation

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-19 | Blue team and Windows log analysis | Event Viewer |

## What it covered

In a living off the land (LOTL) attack, the attacker brings little or no malware of their own. They abuse programs that already ship with the operating system, such as PowerShell and other built-in Windows tools. These programs are signed by Microsoft and admins run them every day, so antivirus has no strange file to flag. What's left behind is a trail in the event logs.

The room explained what LOTL is and why it's hard to catch. Then I investigated Windows logs in Event Viewer to work out what the attacker had done, filtering thousands of events down to the few that told the story.

## Investigating a LOTL attack in Event Viewer

```mermaid
flowchart TD
    A[Something looks wrong on a Windows host] --> B[Open Event Viewer]
    B --> C{Which log?}
    C --> D[Security: logons, process starts, accounts]
    C --> E[System: services]
    C --> F[Applications and Services: per-product logs]
    D --> G[Filter by Event ID and time]
    E --> G
    F --> G
    G --> H[Open each event and read the details]
    H --> I[Built-in tool used in an odd way?]
    I -->|yes| J[Add it to the timeline]
    I -->|no, normal admin work| G
    J --> K[What the attacker did, in order]
```

## What I learned

| Idea | Short version |
|---|---|
| Living off the land | Attackers use trusted built-in tools (often called LOLBins) to download, run code, persist or move, so there's no new malware file to scan |
| Why it's hard to spot | The same tools do normal admin work. The tell is in the details: who ran it, when, from which parent process, with what command line |
| Logs are the evidence | With little or nothing on disk, the investigation becomes reading event logs and rebuilding a timeline |
| Event Viewer layout | Windows Logs (Application, Security, Setup, System, Forwarded Events) and Applications and Services Logs, which hold per-product logs such as PowerShell's |
| What an event holds | Event ID, source, level and time. The General tab is the readable summary and the Details tab shows the raw fields as XML |
| Filter Current Log | The main move: narrow by Event ID, level, source or time range until only the relevant events are left |

## Background: what to look for

This section is background I added after the room. It isn't from the room.

| Log | Event ID | Meaning |
|---|---|---|
| Security | 4624 / 4625 | Logon succeeded / failed |
| Security | 4688 | New process created (needs process auditing turned on; command lines need an extra policy setting) |
| Security | 4720 / 4732 | User account created / added to a local group |
| Security | 4698 | Scheduled task created |
| Security | 1102 | Security log cleared |
| System | 7045 | New service installed |
| PowerShell Operational | 4104 | Script block logging: the script text itself, even if it was encoded |
| Sysmon | 1 / 3 / 11 | Process create / network connection / file create (Sysmon is a free Microsoft add-on) |

Warning signs in a command line: encoded PowerShell, a non-browser tool downloading from a URL, an Office app starting a shell, hidden windows, and files dropped in temp or public folders. The [LOLBAS project](https://lolbas-project.github.io/) catalogues which Windows binaries can be abused and how.

Defences: process auditing with command lines, PowerShell script block logging, Sysmon, forwarding logs to a SIEM so a cleared local log survives elsewhere, and application control (AppLocker or WDAC) for built-in tools users don't need.

Related references: the 2024 joint guide *Identifying and Mitigating Living Off the Land Techniques* (CISA, NSA, FBI and partners), and MITRE ATT&CK T1059.001 (PowerShell), T1218 (System Binary Proxy Execution), T1105 (Ingress Tool Transfer), T1053.005 (Scheduled Task) and T1070.001 (Clear Windows Event Logs).

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 16](day-16.md) investigated Linux auth logs; this was the Windows side. [Day 14](day-14.md) covered malware, and LOTL is how "fileless" attacks get past file-based detection. [Day 17](day-17.md) was file forensics, which has little to work on here. |
| HTB CJCA | The Windows target part of Pentest in a Nutshell, which shows the attacker's side of the same built-in tools |
| ISC2 CC | Incident response (Domain 2) and logging and monitoring in security operations (Domain 5) |
| Automotive and OT | OT sites run Windows engineering workstations and HMIs, and LOTL is how groups such as Volt Typhoon stayed hidden in critical infrastructure. IEC 62443-3-3 asks for auditable events (SR 2.8) and accessible audit logs (SR 6.1), which is what makes this kind of investigation possible. |

[Back to the day list](README.md)
