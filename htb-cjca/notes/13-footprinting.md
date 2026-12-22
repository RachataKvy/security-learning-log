# Module 13: Footprinting

| Status | Area | Updated |
|---|---|---|
| In progress, 3 of 21 sections | Offensive | 2026-12-22 |

## Sections

Footprinting is the deep enumeration of a target's services: finding every host, service and version exposed, and the small misconfigurations in each one, so that later steps have somewhere to start. The module has five chapters: an introduction, infrastructure based enumeration, host based enumeration (the large one, covering DNS, SMB, NFS, SMTP, databases and more), remote management protocols, and a skills assessment. Done so far: the two introduction sections on enumeration principles and methodology, and domain information (section 3).

## Key concepts (my words)

Any example on this page runs against throwaway services I build in local Debian containers, using `example.com` names and documentation IP ranges (203.0.113.0/24). No real host is contacted, and nothing here solves a section.

### Enumeration principles (section 1)

Enumeration means collecting everything you can about a target: hosts, domains, services, versions, users and settings. Footprinting is doing that carefully, one service at a time. The goal is to understand what each system is for and how the parts connect, because that points to the likely mistake faster than trying exploits at random.

| Habit | Why |
|---|---|
| Look past the first result | An open port is only the start. Behind it are versions, settings, users and links to other systems |
| Note what is missing | A filtered port, a host that should answer and doesn't, or a service with no banner is information too |
| Ask the same questions every time | For each thing I find: why is it there, what does it tell me about the setup, and how could I use it. Then the same for each thing I expected and didn't find: why is it hidden, and what does the gap suggest |
| Stuck means a gap in understanding | Usually the missing piece is how the technology works. Go back, read up on the service and ask it more before reaching for an exploit |
| Passive before active | Public sources (search engines, certificate logs, DNS, the company site) can't be seen by the target. Scans and service queries can, so they need scope and permission |

### Enumeration methodology (section 2)

A methodology is a fixed order of steps, so every test covers the same ground and someone else could repeat it. Footprinting works from the outside in, roughly in these layers:

```mermaid
flowchart TD
    A[What the company exposes on the internet<br/>domains, IP ranges, cloud] --> B[What filters the edge<br/>firewall, WAF, VPN]
    B --> C[Services on each host<br/>ports, versions, banners]
    C --> D[What the services do with data]
    D --> E[Users, groups and rights]
    E --> F[The host's own OS and configuration]
    C -. new host or domain found .-> A
```

The layers come in three pairs. The outer two (what is exposed and what guards the edge) are infrastructure based enumeration, mostly done from outside with public sources. The middle two (the services and what they do) are host based enumeration, done by talking to each service, and most of this module lives there. The inner two (users and rights, then the OS itself) are OS based enumeration, which needs access to the machine first and overlaps with privilege escalation. The same idea appears in PTES (intelligence gathering), NIST SP 800-115 (target identification and analysis) and MITRE ATT&CK's Reconnaissance tactic.

### Domain information (section 3)

The first outside layer is the company's internet presence: which domains and subdomains it uses, where they point, and which outside services it depends on. As much as possible this is done passively, from public sources, so nothing reaches the company's own machines.

| Source | What it gives |
|---|---|
| The company website | What the company does and which services its infrastructure has to support |
| Certificate transparency logs (searchable on crt.sh) | Every public TLS certificate issued for the domain, so old and forgotten subdomains show up too |
| DNS A and AAAA records | The IP behind each name, which shows whether the company hosts it or a cloud, CDN or SaaS provider does. Third party hosts are usually outside the scope |
| MX, NS and TXT records | Who runs mail and DNS. SPF lines and domain verification tokens in TXT name the outside services the company uses |

```mermaid
flowchart LR
    A[Main domain] --> B[Certificate log<br/>every name ever certified]
    B --> C[Clean the list<br/>split, lower case, drop wildcards, unique]
    C --> D[Resolve each name]
    D --> E{Who owns the IP?}
    E -- the company --> F[Candidate for host based enumeration]
    E -- cloud, CDN or SaaS --> G[Check scope first]
    A --> H[MX and TXT records<br/>mail and SaaS providers]
```

I practised on a made-up certificate log and a local DNS server for `example.com` in a Debian container. Things the run showed:

| Trap | What happened |
|---|---|
| Overlapping certificates | 7 certificates listed 11 names, but only 8 were unique hosts |
| `jq` without `-r` | A certificate with several names printed as one quoted string with a literal `\n` in it |
| Case | `VPN.example.com` and `vpn.example.com` both survive `sort -u` unless the list is lower cased first |
| Expired certificates | Hosts whose certificates had expired still resolved, so every name needs checking |
| Shared IPs | Several names on one IP point to virtual hosts, which may each be a different site |
| `dig ANY` | Returned only the records of the exact name, so `_dmarc.example.com` needed its own query. Many real DNS providers also answer ANY with almost nothing (RFC 8482) |

## Tools I got comfortable with

- Filled in as the module goes.

## How it connects

- Follows [module 12, Network Enumeration with Nmap](12-network-enumeration-nmap.md): Nmap finds the open ports, footprinting is what you do with each service behind them.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
