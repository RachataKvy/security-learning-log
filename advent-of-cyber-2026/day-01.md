# Day 1: User accounts and Windows event logs

| Date | Skill area | Tools |
|---|---|---|
| Done by 2026-12-10 | Windows administration and logging | Local Users and Groups, Event Viewer |

## What it covered

How Windows organises the people who use a computer into accounts and groups, and how Event Viewer shows a record each time an account is created or someone logs in.

## Accounts and groups

| Term | What it means |
|---|---|
| User account | One identity on the computer, with its own name, password and settings |
| Administrator | An account allowed to change the whole system: install software, add users, change security settings |
| Standard user | An account that can use the computer but can't change system-wide settings |
| Local user | An account that exists only on this one computer, not on a company domain |
| Group | A set of accounts that share the same permissions, such as `Administrators` or `Users` |

Giving permissions to a group and then adding people to it is easier to manage than setting them one account at a time. Local Users and Groups is where you see and change both on a single machine.

## What the log records

```mermaid
flowchart LR
    A[An admin creates a new account] --> B[Security log: event 4720]
    C[Someone logs in to an account] --> D[Security log: event 4624]
    B --> E[Event Viewer: filter the Security log by event ID]
    D --> E
    E --> F[Which accounts were made, and who logged in, and when]
```

| Event ID | Meaning |
|---|---|
| 4720 | A user account was created |
| 4624 | An account successfully logged on |

The Security log holds a very large number of events, so scrolling through it doesn't work. I used Event Viewer's filter to show one event ID at a time, then read each event's details to find the account names involved.

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Windows Fundamentals; Windows Event Logs & Finding Evil |
| ISC2 CC | Access controls (accounts, groups, least privilege); Security operations (logging and monitoring) |

[Back to the day list](README.md)
