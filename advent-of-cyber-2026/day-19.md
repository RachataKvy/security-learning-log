# Day 19: Offensive security fundamentals: scope, evidence and safe proof

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-20 | Red team and penetration testing | Browser (interactive examples in the room) |

## What it covered

Offensive security means attacking a system on purpose, with the owner's permission, so they learn how a real attacker would get in. The room covered how an authorised tester works: stay inside the agreed scope, collect evidence at every step, prove each weakness with the smallest harmless action, then join the findings into an attack path and report it. It used interactive examples to practise each part.

## From scope to report in an authorised test

```mermaid
flowchart TD
    A[Written authorisation and scope agreed] --> B[Recon on in-scope targets]
    B --> C[Possible weakness found]
    C --> D{Target and technique in scope?}
    D -->|no or unsure| E[Stop and ask the client contact]
    D -->|yes| F[Safe proof: smallest harmless action that shows impact]
    F --> G[Capture evidence: time, target, request, response, screenshot]
    G --> H{Leads to more access?}
    H -->|yes| B
    H -->|no| I[Link findings into the attack path]
    I --> J[Report: summary, attack path, findings, fixes]
    F -.->|critical issue or sign of a real breach| K[Tell the client straight away]
```

## What I learned

| Idea | Short version |
|---|---|
| Permission | The same techniques can be legal or a crime. Written authorisation and an agreed scope make the difference |
| Scope | Which targets are in and out, which techniques are allowed, when testing may happen and who to call if something breaks. If a target isn't listed, treat it as out of scope and ask |
| Evidence | Recorded during the test: timestamp, target, what was sent, what came back, screenshots. A finding without evidence can't be reproduced or trusted |
| Safe proof | Show the weakness is real with the smallest harmless action. Prove access without taking real data, changing anything or breaking a service |
| Attack path | Findings joined in order, from first foothold to the goal. A chain of small issues can matter more than any single one |
| Report | The part the client keeps. Each finding needs severity, evidence, impact and a fix, and the attack path is told as a story |

## Background: safe proof in practice

This section is background I added after the room. It isn't from the room. The examples are generic.

| Finding | Safe proof | Goes too far |
|---|---|---|
| SQL injection | Read the database version or the current database user | Dump a table of customer records |
| Remote code execution | Show which user the code runs as, or write a harmless marker file | Install a backdoor or move to other hosts without permission |
| IDOR | Read a second test account you created yourself | Browse real users' records |
| Weak password | Log in once, note the access level, log out | Change settings or read mail |
| Denial of service | Describe it with the evidence for it | Take the service down, unless that was scoped |

A good evidence log holds a UTC timestamp, the tester's source IP, the target, the exact command or request, the raw response and any screenshots. It also helps the client's security team tell test traffic apart from a real attacker who happens to be active at the same time. Passwords and personal data in the report get redacted, and collected evidence is deleted on the agreed date.

A well known case on scope: in 2019 two testers were arrested during an authorised physical test of a county courthouse in Iowa, because the body that authorised the test and the body that owned the building disagreed about who could approve it. The charges were later dropped. Scope has to name who owns each target.

Related references: PTES (Penetration Testing Execution Standard), NIST SP 800-115, the OWASP Web Security Testing Guide, CVSS v4.0 for scoring severity, and MITRE ATT&CK tactics for describing each step of an attack path.

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 18](day-18.md) looked at an attack from the defender's side in Windows logs. [Day 5](day-05.md) and [Day 8](day-08.md) were recon, the first step once scope is agreed. [Day 9](day-09.md) and [Day 10](day-10.md) were IDOR and SQL injection, where safe proof matters most because real data is one request away. |
| HTB CJCA | Introduction to Penetration Testing (phases and the legal side) and Pentest in a Nutshell, whose pre-engagement part covers scope, NDA and rules of engagement, and whose last part covers the report |
| ISC2 CC | Domain 1 (the ISC2 Code of Ethics) and security assessment within security operations |
| Automotive and OT | ISO/SAE 21434 lists penetration testing as a verification method, and UN R155 asks manufacturers to test that their security measures work. IEC 62443-4-1 requires vulnerability and penetration testing (SVV-3 and SVV-4). On a car or a live plant, a careless test can hurt people, so safe proof there means a bench or test rig. |

[Back to the day list](README.md)
