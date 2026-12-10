# Day 9: IDOR (Insecure Direct Object Reference)

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-10 | Web access control | Browser |

## What it covered

How a website can show you someone else's private data when you change a value in the web address, such as an ID number.

## How it happens

```mermaid
sequenceDiagram
    actor A as Alice (logged in)
    participant S as Web server
    A->>S: GET /orders?id=1001
    S-->>A: Alice's order
    A->>S: GET /orders?id=1002 (she changed the number)
    alt Server never checks who owns order 1002
        S-->>A: Bob's order (IDOR)
    else Server checks ownership
        S-->>A: 403 Forbidden
    end
```

The ID in the address is normal. The bug is on the server, which hands over record 1002 without asking whether Alice is allowed to see it.

## What I took away

| Point | Detail |
|---|---|
| The flaw | A missing authorization check on the server |
| The fix | Check, on every request, that the logged-in user may see that record |
| Not a real fix | Random-looking IDs, which only make guessing harder |
| Category | Broken Access Control, the top category in the OWASP Top 10 |

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Introduction to Web Applications |
| ISC2 CC | Identity and access management: authentication vs authorization, least privilege |

[Back to the day list](README.md)
