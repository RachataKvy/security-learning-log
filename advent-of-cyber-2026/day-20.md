# Day 20: Nmap scanning, following clues and port knocking

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-21 | Network reconnaissance | nmap, ncat, curl |

## What it covered

A hands-on scan of one server with Nmap. The idea was to find which ports are open, see what each service says, and follow the clues from one step to the next. The clues led to port knocking, where a hidden port only opens after the server sees connection attempts on other ports in the right order. ncat and curl were used next to Nmap to talk to the services directly.

## Knocking open a hidden port

```mermaid
sequenceDiagram
    participant T as Tester
    participant S as Server
    T->>S: nmap scan
    S-->>T: open ports and services
    T->>S: ncat / curl to read what each service says
    S-->>T: clues pointing to a knock sequence
    T->>S: knock the first port in the sequence
    T->>S: knock the next port(s), in order
    Note over S: sequence matches, firewall opens a port for this IP
    T->>S: nmap scan again
    S-->>T: new port now open
    T->>S: connect to the new port
```

## What I learned

| Idea | Short version |
|---|---|
| What Nmap does | Sends probes to a host and sorts each port as open, closed or filtered. By default it checks the 1000 most common TCP ports, so services on unusual ports need a wider range (`-p-` scans all 65535) |
| Port states | Open: a service answered. Closed: the host answered but nothing listens there. Filtered: no answer at all, usually a firewall dropping the packet |
| Service detection | `-sV` reads banners and guesses the service and version. That tells you what to try next, and the banner text can itself hold a hint |
| ncat | Opens a raw TCP connection, so you can read a service's greeting and type to it by hand. It can also just touch a port once and close |
| curl | Fetches from a web port on the command line. `-i` shows the response headers, where extra information sometimes sits |
| Port knocking | A port stays shut until the server sees connection attempts on a secret list of ports, in order. A rescan afterwards shows a port that wasn't there before |
| Recon loop | Scan, read the results, follow the clue, scan again. Each answer decides the next step |

## Background: how knocking works and where it falls short

This section is background I added after the room. It isn't from the room.

A knock daemon (`knockd` is a common one) watches incoming connection attempts. When one source IP hits the right ports in the right order within a few seconds, it adds a firewall rule that lets that IP reach the hidden port, and a timeout or a closing sequence removes the rule again.

| Point | Why it matters |
|---|---|
| Order matters | A scanner that sends the ports in one batch may hit them in a different order, so knocks are usually sent one at a time |
| It is a secret sent in plain text | Anyone who can see the traffic can copy the sequence and replay it |
| Better option | Single Packet Authorization (for example `fwknop`) uses one encrypted, signed packet instead of a guessable sequence |
| Not a login | Knocking hides a service. The service behind it still needs real authentication |
| Defender's view | A burst of connection attempts to unrelated ports in a fixed order, followed by a connection to a port that was closed, stands out in firewall logs |

References: MITRE ATT&CK T1046 (Network Service Discovery) and T1205.001 (Traffic Signaling: Port Knocking), which real malware has used to wake a hidden backdoor. CWE-656 (Reliance on Security Through Obscurity) describes the weakness of relying on knocking alone. Only scan systems you have permission to test.

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 8](day-08.md) was the same recon idea for hidden web paths. [Day 7](day-07.md) explained the HTTP that curl shows. [Day 15](day-15.md) showed what scans look like in a packet capture. [Day 19](day-19.md) covered the scope that has to exist before any scan. |
| HTB CJCA | Network Enumeration with Nmap is my next module, so this day was a preview of host discovery, port states, service detection and getting past firewalls |
| ISC2 CC | Domain 4 (network security: ports, protocols and firewalls) |
| Automotive and OT | Active Nmap scans can crash fragile PLCs and field devices, so OT practice under IEC 62443 prefers passive asset discovery or scanning on a test bench. Vehicle gateways and telematics units get port scans during ISO/SAE 21434 testing. |

[Back to the day list](README.md)
