# Module 12: Network Enumeration with Nmap

| Status | Area | Updated |
|---|---|---|
| In progress, 1 of 12 sections | Offensive | 2026-12-21 |

## Sections

The module has three chapters: an introduction to Nmap, host enumeration, and getting past security measures such as firewalls and intrusion detection. Done so far: section 1, what enumeration is and why tools alone are not enough.

## Key concepts (my words)

Any example on this page runs in a throwaway Debian 13 container against small stand in machines I build there, using `example.com` names and documentation IP ranges. No real host is scanned or contacted, and nothing here solves a section.

### Enumeration (section 1)

Enumeration means talking to each service on a target and collecting everything it gives away: what the service is, its version and settings, user names, hostnames, comments left in pages. Scanning tells you which ports are open. Enumeration tells you what is behind them. The more you collect, the more ways in you can see, and most of what turns up comes from settings someone left open or forgot about.

| Step | Question it answers | Touches the target |
|---|---|---|
| Passive recon | What is public already? | No |
| Scanning | Which hosts are up, which ports are open? | Lightly |
| Enumeration | What exactly runs on each port and what does it reveal? | Yes, interactively |
| Vulnerability assessment | Which of those details are weaknesses? | Yes |

```mermaid
flowchart TD
    A["Scan: which ports are open?"] --> B["Identify: which service and version?"]
    B --> C["Interact by hand: banner, login, pages"]
    C --> D{"New information?"}
    D -->|"hostname, user, path, version"| E["Note it, add new targets"]
    E --> A
    D -->|"nothing new"| F["Move to vulnerability assessment"]
```

A scanner is where you start. It sends standard probes and guesses from the replies, so an unusual service on an unusual port can slip past it or get a vague label. I built a stand in host at 203.0.113.10 with a web server on port 80 and an FTP style service on port 4505, then scanned it from a second container (Nmap 7.95, real output):

```shell-session
$ nmap 203.0.113.10
PORT   STATE SERVICE
80/tcp open  http

$ nmap -p- 203.0.113.10
PORT     STATE SERVICE
80/tcp   open  http
4505/tcp open  unknown

$ nmap -sV -p 80,4505 203.0.113.10
PORT     STATE SERVICE VERSION
80/tcp   open  http    ExampleWeb/1.4
4505/tcp open  ftp

$ (printf 'USER anonymous\r\n'; sleep 2) | ncat -w 3 203.0.113.10 4505
220 files.example.com FTP service (ExampleFTPd 2.3) ready
331 Password required for anonymous
```

The default scan never saw port 4505. A full port scan found it, version detection guessed the protocol but not the product, and reading the banner by hand gave the product, version and a hostname.

| Trap from the run | Why |
|---|---|
| Plain `nmap` missed the service on 4505 | Without `-p` it checks only the 1000 most common ports |
| `-sV` showed `ftp` with an empty version column | It matched the protocol, not the product. The raw banner sits in the long fingerprint dump it prints |
| `printf ... \| ncat host port` printed nothing | Ncat quits as soon as its piped input ends, before the server answers. Keeping input open for a moment fixes it |
| `ncat --recv-only` hung until the timeout | It waits for the server to close the connection, which an FTP style service never does on its own |
| A port with nothing listening showed `closed` | The host replied with a reset. `filtered` would mean no reply at all, usually a firewall |

## How it connects

- Builds on the recon and scope ideas from [module 10](10-intro-penetration-testing.md) and the passive recon in Advent of Cyber 2026 [day 5](../../advent-of-cyber-2026/day-05.md).
- Goes deeper into the scanning step from [module 11, Pentest in a Nutshell](11-pentest-in-a-nutshell.md), where Nmap found the services on both targets.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
