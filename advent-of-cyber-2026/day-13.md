# Day 13: SOC fundamentals with a SIEM

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-14 | Blue team / security operations | A SIEM and a browser-based practice game |

## What it covered

A Security Operations Centre (SOC) is the team that watches an organisation's systems around the clock and reacts when something looks wrong. Its main tool is a SIEM (Security Information and Event Management). A SIEM collects logs from many machines into one place, lets analysts search them, and raises an alert when a detection rule matches. The room used a short interactive game to practise the basic words an analyst works with: source, destination, event, log, alert, incident and escalate.

## From log to escalation

```mermaid
flowchart LR
    A[Systems write logs<br/>firewall, server, endpoint] --> B[SIEM collects them<br/>each entry is one event]
    B --> C{Matches a<br/>detection rule?}
    C -- no --> D[Kept for search]
    C -- yes --> E[Alert]
    E --> F{Analyst checks:<br/>real?}
    F -- false positive --> G[Close and tune the rule]
    F -- true positive --> H[Incident]
    H --> I{Serious or beyond<br/>first line?}
    I -- no --> J[Handled and closed]
    I -- yes --> K[Escalate]
```

There are far more events than alerts, and far more alerts than incidents. Most of an analyst's day goes into triage: deciding quickly which alerts are real.

## What I learned

| Term | Meaning | Made-up example |
|---|---|---|
| Log | The record a system keeps of what happened | A firewall log file |
| Event | One thing that happened, recorded as a log entry | One failed login |
| Source | Where the activity came from (IP, host or user) | 203.0.113.50 |
| Destination | Where it went (server, port or account) | 192.0.2.10, port 22 |
| Alert | Raised when events match a detection rule; may be a false positive | 50 failed logins in one minute from one IP |
| Incident | An alert confirmed as real and harmful, or likely to be | A later login from that IP succeeded and the account was misused |
| Escalate | Hand the case to a higher tier or the response team | Passed from first-line triage to incident response |

## Background: tiers and alert outcomes

This section is background I added after the room.

| Idea | Short version |
|---|---|
| SOC tiers | Tier 1 triages alerts, Tier 2 investigates and contains, Tier 3 hunts threats and writes detection rules. Escalation usually moves a case up these tiers. |
| True positive | Alert on a real attack |
| False positive | Alert on normal activity; too many of these cause alert fatigue |
| False negative | A real attack with no alert, the most dangerous outcome |
| Correlation | Linking events from different sources (firewall, server, endpoint) into one alert, which one log alone cannot show |
| Incident response lifecycle | NIST SP 800-61: preparation, detection and analysis, containment and recovery, lessons learned. This room sits in detection and analysis. |

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 1](day-01.md) covered Windows event logs, which are one of the sources a SIEM collects. Days [9](day-09.md), [10](day-10.md) and [12](day-12.md) were attacks; this day is how a SOC would spot them. |
| ISC2 CC | Incident response (Domain 2) and logging and monitoring in security operations (Domain 5) |
| MITRE ATT&CK | Alerts map to techniques, e.g. T1110 Brute Force for the failed-login example |
| Automotive | UN R155 expects carmakers to monitor and respond to attacks on their vehicles, which is the job of a Vehicle SOC (VSOC) |

[Back to the day list](README.md)
