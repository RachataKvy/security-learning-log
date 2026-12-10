# Day 2: Better passwords and password managers

| Date | Skill area | Tools |
|---|---|---|
| Done by 2026-12-10 | Authentication | Password manager |

## What it covered

What makes a password hard to guess, and why using the same password on many sites is the bigger problem. A password manager fixes that.

## Why reuse is the problem

```mermaid
flowchart LR
    A[Same password on sites A, B and C] --> B[Site A is breached and its passwords leak]
    B --> C[Attacker tries that email and password on B and C]
    C --> D[All three accounts are open]
    E[Password manager: a different random password per site] --> F[Leak from A opens only A]
```

A strong password still fails if it's reused. Once one site leaks it, every other account that shares it is exposed.

## Weak and strong passwords

| Weaker | Stronger |
|---|---|
| Short | Long; length adds the most strength |
| A single dictionary word or a name | Several unrelated words (a passphrase) or random characters |
| Easy to link to me: birthday, pet, team | Nothing personal someone could look up |
| Common swaps like `P@ssw0rd` | Something no list of common passwords would contain |
| Same password everywhere | A different one for every site |

## What a password manager does

| Job | Why it helps |
|---|---|
| Generates long random passwords | I don't have to invent them |
| Stores one per site | Reuse stops |
| Fills them in for me | I only remember one master password |

The master password then matters a lot, so it should be long and used nowhere else.

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Not covered directly |
| ISC2 CC | Access controls (authentication); Security operations (password policy, security awareness) |

[Back to the day list](README.md)
