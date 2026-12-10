# Day 8: Directory brute-forcing with Gobuster

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-09 | Web reconnaissance | Gobuster |

## What it covered

Finding pages and folders on a website that nothing links to, by guessing their names from a wordlist.

## How Gobuster finds them

```mermaid
flowchart LR
    W[Wordlist] --> G[Gobuster takes the next word]
    G --> R["Request /word<br/>(and /word.php, /word.txt with -x)"]
    R --> C{Server's status code}
    C -- "page exists" --> F[Reported as found]
    C -- "404 not found" --> N[Skipped]
    F --> G
    N --> G
```

It sends one request per word and reports the paths the server says exist.

## The options I used

| Option | What it sets | Example |
|---|---|---|
| `-u` | The target URL | `-u http://target.example` |
| `-w` | The wordlist to guess from | `-w wordlist.txt` |
| `-x` | Extra file extensions to try | `-x php,txt` tries `backup`, `backup.php` and `backup.txt` |

## What I took away

A page nobody links to is still reachable if its name can be guessed. Every guess is also a line in the server's logs, so this kind of scan is loud and only belongs on systems I have permission to test.

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Introduction to Web Applications, Footprinting |
| ISC2 CC | Security operations: what reconnaissance looks like from the defender's side |

[Back to the day list](README.md)
