# Day 5: OSINT basics

| Date | Skill area | Tools |
|---|---|---|
| Done by 2026-12-10 | Reconnaissance (OSINT) | Browser, ExifTool |

## What it covered

OSINT (open-source intelligence) means collecting information that is already public. The room taught it from the attacker's side: what someone can learn about a target before touching anything.

## Two places public information leaks from

```mermaid
flowchart LR
    T[Target organisation] --> W[Its website]
    T --> D[Documents it publishes, e.g. PDFs]
    W --> R["/robots.txt lists paths it asks search engines to skip"]
    R --> R2[Those paths can point at pages worth a look]
    D --> E[ExifTool reads the file's metadata]
    E --> E2[Author names, software used, dates created]
```

| Source | What it is | What it can give away |
|---|---|---|
| `robots.txt` | A public file at the root of most websites that tells search engines which paths not to crawl | The names of folders or pages the owner would rather not have found |
| Metadata | Hidden information stored inside a file, separate from what you see on the page | Who made the file, on what software, and when |
| ExifTool | A command-line tool that reads (and can edit) metadata in images, PDFs and many other formats | Everything above, in one listing |

Looking at it the attacker's way shows what a defender should clean up: a `robots.txt` that names sensitive paths, and documents published with their authors' names still inside.

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Footprinting |
| ISC2 CC | Security operations (data handling: what leaves the organisation) |

[Back to the day list](README.md)
