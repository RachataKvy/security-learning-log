# Module 12: Network Enumeration with Nmap

| Status | Area | Updated |
|---|---|---|
| In progress, 3 of 12 sections | Offensive | 2026-12-21 |

## Sections

The module has three chapters: an introduction to Nmap, host enumeration, and getting past security measures such as firewalls and intrusion detection. Done so far: the introduction chapter (sections 1 and 2), covering what enumeration is, why tools alone are not enough, what Nmap does, SYN versus connect scans and the six port states. Host enumeration has started with host discovery (section 3).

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

### Introduction to Nmap (section 2)

Nmap is a free, open source network scanner. It finds which hosts are up, which ports are open, what service and version sits on each port, what OS the host probably runs, and whether a firewall is filtering the traffic. Its scripting engine (NSE, scripts written in Lua) adds deeper checks on top. A command has the shape `nmap <scan types> <options> <target>`, where the target can be an address, a range, a CIDR block or a hostname.

```mermaid
flowchart LR
    A["Host discovery"] --> B["Port scanning"]
    B --> C["Service and version detection"]
    C --> D["OS detection"]
    D --> E["Scripting engine"]
```

Run as root, Nmap defaults to a SYN scan. It sends a SYN, and a SYN-ACK back means open. It never completes the handshake, so it is called half open. Without root it can't craft raw packets, so it falls back to a connect scan, which completes the handshake through the operating system and is more likely to show up in the service's own logs.

```mermaid
sequenceDiagram
    participant S as Scanner
    participant T as Target port
    S->>T: SYN
    alt open
        T-->>S: SYN-ACK
        S->>T: RST from the scanner's kernel
    else closed
        T-->>S: RST
    else filtered
        Note over T: dropped, no reply
    end
```

| Port state | Meaning |
|---|---|
| open | Something accepts connections or answers |
| closed | Reachable, nothing listening |
| filtered | No answer, usually a firewall, so Nmap can't tell |
| unfiltered | Reachable but open or closed is unknown (ACK scan only) |
| open\|filtered | No reply where an open port might also stay silent (UDP and some odd TCP scans) |
| closed\|filtered | Closed or filtered (idle scan only) |

To see all of these I set up a stand in host with one open web port, one port with a real listener behind a firewall drop rule, one dropped port with nothing behind it and one plain closed port, plus three UDP ports. Real output from Nmap 7.95, run as root:

```shell-session
$ nmap -p 22,80,443,8080 --reason 203.0.113.10
PORT     STATE    SERVICE    REASON
22/tcp   closed   ssh        reset ttl 64
80/tcp   open     http       syn-ack ttl 64
443/tcp  filtered https      no-response
8080/tcp filtered http-proxy no-response

$ nmap -sA -p 22,80,443,8080 --reason 203.0.113.10
PORT     STATE      SERVICE    REASON
22/tcp   unfiltered ssh        reset ttl 64
80/tcp   unfiltered http       reset ttl 64
443/tcp  filtered   https      no-response
8080/tcp filtered   http-proxy no-response

$ nmap -sU -p 161,162,500 --reason 203.0.113.10
PORT    STATE         SERVICE  REASON
161/udp open          snmp     udp-response ttl 64
162/udp closed        snmptrap port-unreach ttl 64
500/udp open|filtered isakmp   no-response
```

| Trap from the run | Why |
|---|---|
| The same `nmap` command gave `reset` as root and `conn-refused` as a normal user | Root gets a SYN scan, a normal user silently gets a connect scan. `--reason` shows which one ran |
| `-sS` or `-sU` as a normal user stops with "requires root privileges" | Raw packets need root, so these scans are usually run with `sudo` |
| Port 443 had a real service and still showed `filtered`, same as the empty port 8080 | A drop rule hides open and closed ports alike |
| The ACK scan marked ports 22 and 80 both `unfiltered` | It only learns whether packets get through, so it maps firewall rules and can't find open ports |
| UDP 500 came back `open\|filtered` | Many UDP services stay silent on an empty probe, so no reply proves nothing |
| `--packet-trace` showed the SYN and the SYN-ACK but no reset | The reset comes from the scanner's own kernel, which Nmap doesn't log |

### Host discovery (section 3)

Before scanning ports, find out which addresses actually have a machine behind them. Port scanning every address in a range spends most of its time on empty IPs. `-sn` tells Nmap to stop after this step, `-sL` only lists the targets without sending anything, and `-Pn` skips discovery and treats every address as up.

What Nmap sends depends on who runs it and where the target is:

```mermaid
flowchart TD
    A["nmap -sn target"] --> B{"Running as root?"}
    B -->|"no"| C["TCP connect to 80 and 443"]
    B -->|"yes"| D{"Same local Ethernet segment?"}
    D -->|"yes"| E["ARP request"]
    D -->|"no"| F["ICMP echo, TCP SYN 443, TCP ACK 80, ICMP timestamp"]
    C --> G{"Any reply?"}
    E --> G
    F --> G
    G -->|"yes"| H["Up"]
    G -->|"no"| I["Treated as down and skipped, unless -Pn"]
```

The Nmap book's chapter on host discovery strategies measured how many responsive internet hosts each probe finds. ICMP echo alone found about 62% of them, and combining echo, an ACK to 80, a SYN to 443 and a timestamp request raised that to about 89%. Its advice, in short: mix ICMP with both SYN and ACK probes, include a high port because many firewalls only guard the low ones, pick ports used by different kinds of systems, and accept that every extra probe costs time and adds some false positives.

I built four stand in hosts on one Docker network: a normal one, one that drops ICMP, one that drops every new connection and ICMP, and one address with nothing on it. Real output from Nmap 7.95:

```shell-session
$ nmap -sn --reason 203.0.113.0/28 | grep "Host is"           # root, same segment
Host is up, received arp-response
Host is up, received arp-response
Host is up, received arp-response

$ nmap -sn --disable-arp-ping --reason 203.0.113.0/28 | grep -E "report|Host is"
Nmap scan report for 203.0.113.10
Host is up, received echo-reply ttl 64
Nmap scan report for 203.0.113.11
Host is up, received reset ttl 64

$ nmap -p 22,80 --disable-arp-ping 203.0.113.12
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
$ nmap -Pn -p 22,80 --disable-arp-ping 203.0.113.12
PORT   STATE    SERVICE
22/tcp filtered ssh
80/tcp filtered http
```

(Trimmed to the four test hosts, .10 to .13. The scans covered the whole /28, so the gateway and the scanner also answered. Hostnames and latency figures removed.)

| Trap from the run | Why |
|---|---|
| On the local segment even the host that drops everything showed as up | Root uses ARP there, and ARP sits below IP, so the host's firewall never sees it. Over a VPN to a remote lab you are not on the same segment, so the IP probes apply |
| An ICMP echo only scan missed the host that blocks ICMP | One probe type is not enough |
| The ICMP blocking host still came back up, by `reset` | A TCP probe hit a closed port, and a reset proves something is there |
| A normal port scan of the fully firewalled host printed only "Host seems down" | No discovery probe got an answer, so Nmap never scanned its ports. `-Pn` forces the scan |
| The scanner's own address and the network gateway showed up in the sweep | They are live addresses in the range too, so leave them out when counting hosts |
| Saving with `-oA` gives three files (normal, grepable, XML) | The grepable one is easy to turn into a target list for `-iL` |

## How it connects

- Builds on the recon and scope ideas from [module 10](10-intro-penetration-testing.md) and the passive recon in Advent of Cyber 2026 [day 5](../../advent-of-cyber-2026/day-05.md).
- Goes deeper into the scanning step from [module 11, Pentest in a Nutshell](11-pentest-in-a-nutshell.md), where Nmap found the services on both targets.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
