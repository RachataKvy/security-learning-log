# Module 5: Introduction to Bash Scripting

| Status | Area | Updated |
|---|---|---|
| In progress, 1 of 10 sections | Foundations | 2026-12-12 |

## Sections

What Bash is and how a script runs.

## Key concepts (my words)

### Bash and scripts

Bash (Bourne Again Shell) is the shell on most Linux systems and also a scripting language. A script is a file of shell commands with variables, conditions, loops and functions, read and run line by line with no compiling. Because Bash is on nearly every Linux server, a script runs on a target without installing anything, which is why it's worth knowing for security work.

| Way to run it | Needs | Note |
|---|---|---|
| `bash script.sh args` | Read permission | Always Bash |
| `sh script.sh args` | Read permission | On Debian `sh` is `dash`, so Bash-only syntax can fail |
| `./script.sh args` | `chmod +x` | Uses the interpreter in the first line, the shebang `#!/bin/bash` |

### The module's example: a network-range script

The module walks through a script that takes a domain name and:

```mermaid
flowchart TD
    A["./script.sh domain"] --> B{"Argument given?"}
    B -->|No| U["Print usage, exit 1"]
    B -->|Yes| C["host: domain → IP addresses"]
    C --> M["Menu: read the user's choice"]
    M --> D{"case"}
    D -->|1| NR["whois: the network range (CIDR) that owns each IP"]
    D -->|2| PH["ping hosts, count how many are up"]
    D -->|3| BOTH["both"]
```

It's a preview of the whole module: `if` and `[ $# -eq 0 ]` to check for an argument, `$0` and `$1`, command substitution (`ips=$(host ...)`), `for` and `while` loops, `((count++))`, `case`, functions, `read -p` for input, and `tee -a` to show output and save it at the same time.

### Running it in a lab

I didn't point it at the module's example domain. Its "all checks" option pings every address in the range `whois` returns, and that range is a /16: 65,536 addresses that belong to a hosting provider. So I built a stand-in in Docker. An 8-address network (written here as `198.51.100.0/29`) held a gateway and two containers. A local DNS name pointed at one container, and a three-line fake `whois` printed that range. The script ran unchanged.

Option 3 found 3 of 8 hosts up, exactly the gateway and the two containers, and took 15 seconds, mostly waiting on dead addresses. The run also showed three bugs:

| What happened | Why |
|---|---|
| "Ping discovered hosts" pinged nothing (`0 out of 0`) | The ping function reads a list that only the network-range function fills in |
| "All checks" pinged the whole range, not the host it found | Same list: it holds every address in the CIDR |
| Typing anything other than 1 to 3 didn't reach the exit branch | `"*"` in quotes only matches a literal asterisk; the catch-all is an unquoted `*` |

A version with those fixed, plus `ping -c 1 -W 1`, did the same 8-address check in 4 seconds. Lessons I'm keeping: test a script on something small before trusting it on something big, and know exactly how many addresses a range holds before sweeping it.

## How it connects

| Track | Link |
|---|---|
| CJCA module 4 | Every command in the script (`grep`, `awk`, `cut`, `tr`, `tee`, redirection) comes from Linux Fundamentals |
| CJCA modules 12 and 13 | The script is a tiny version of footprinting (whois, ranges) and host discovery (`nmap -sn` does it better) |
| Home lab | Scripts like this will automate checks across my Proxmox containers |

[Back to the module list](../README.md)
