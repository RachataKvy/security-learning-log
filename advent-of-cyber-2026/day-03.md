# Day 3: Spotting phishing emails

| Date | Skill area | Tools |
|---|---|---|
| Done by 2026-12-10 | Social engineering awareness | Email client |

## What it covered

The signs that give a phishing email away, and the habit of checking before clicking anything in it.

## Signs of a phishing email

| Sign | What to look for |
|---|---|
| Real sender vs display name | The name shown can be anything, like "IT Support". The actual address behind it is what counts |
| Lookalike domain | An address that is one letter off or uses a different ending, such as `examp1e.com` or `example-support.net` instead of `example.com` |
| Masked link | The link text says one site, but the real address (shown when you hover over it) goes somewhere else |
| Urgency and pressure | "Your account closes in 24 hours", "Act now", anything that pushes me to skip thinking |
| Generic greeting | "Dear customer" or "Dear user" from a company that knows my name |

One sign alone can be innocent. Several together are a strong hint.

## Check before you click

```mermaid
flowchart TD
    A[Email arrives] --> B{Does the real sender address match the display name and domain?}
    B -- No --> R[Treat as phishing and report it]
    B -- Yes --> C{Does every link go where its text says, when I hover?}
    C -- No --> R
    C -- Yes --> D{Is it rushing me, or does it greet me generically?}
    D -- Yes --> E[Check through a separate channel: open the site myself or call]
    D -- No --> F[Probably fine, still stay careful]
```

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Not covered directly |
| ISC2 CC | Security operations (security awareness training, social engineering) |

[Back to the day list](README.md)
