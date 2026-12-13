# Day 12: Race conditions (TOCTOU)

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-13 | Web security | A short Python script that sends requests in parallel |

## What it covered

A race condition is when two or more actions run at almost the same time and the result depends on which one finishes first. On a website it shows up when the server checks a value and then acts on it in two separate steps. If many requests arrive in the gap between the check and the update, they all pass the check before any of them writes the change, so a "only once" limit lets several actions through. The gap has a name: time-of-check to time-of-use, or TOCTOU.

## The TOCTOU window

Server logic is often three steps: check a value, do the work, then update the value. Between the check and the update there is a short window where the old value is still true. Requests that overlap inside that window all read the old value.

```mermaid
sequenceDiagram
    participant A as Many requests, sent together
    participant S as Server
    participant D as Database (limit = 1)
    A->>S: Request 1
    A->>S: Request 2
    S->>D: Check: limit used? (req 1)
    S->>D: Check: limit used? (req 2)
    Note over D: Both read "not used yet"<br/>because neither update has landed
    D-->>S: OK, OK
    S->>D: Do action + mark used (req 1)
    S->>D: Do action + mark used (req 2)
    Note over D: The action ran twice<br/>though it was allowed once
```

| Step | One request | Many at once |
|---|---|---|
| Check the limit | Reads "not used" | Every request reads "not used" |
| Do the work | Runs once | Runs once per request |
| Update the limit | Marked "used" | All the work already ran before the first mark |

## What makes requests actually race

Sending requests one after another does not trigger a race, because the first update usually lands before the next check. The requests have to overlap in time. In code that means lining them up so they leave together: start several threads, have each wait at a shared barrier, then release them all at once. Even a few dozen parallel requests are often enough to see the effect on a test app. I kept my practice script pointed at a lab I was allowed to test.

## Where it can bite

| Example | What the race lets you do |
|---|---|
| One-time discount code | Redeem it many times |
| Account balance | Withdraw or transfer the same money twice |
| "One per user" limit | Create more than the allowed number |
| Rate limit | Slip many requests past a counter that updates too late |

## How to defend against it

This section is background I added after the room. The fix is to make the check and the update one step that cannot be split, not to add more checks.

| Defence | Effect |
|---|---|
| Atomic database update (`UPDATE ... WHERE balance >= 10`, act only if one row changed) | No separate read then write, so two requests cannot both pass |
| Row lock / `SELECT ... FOR UPDATE` | The second request waits for the first to finish |
| Unique constraint (one redemption per user) | The second insert fails even if it passed the check |
| Idempotency key | The server does the action once per key, however many times it arrives |
| Short-lived lock (mutex or Redis lock) | Only one request is in the critical section at a time |

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | Same family as [Day 10](day-10.md) SQL injection: a web-app logic bug, and the atomic-update fix reuses parameterised queries |
| Weakness class | CWE-362 (improper synchronization of a shared resource), CWE-367 for the file-system TOCTOU case |
| ISC2 CC | Secure design: a control has to hold under concurrent use, not just one request at a time |

[Back to the day list](README.md)
