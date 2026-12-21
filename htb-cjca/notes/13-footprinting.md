# Module 13: Footprinting

| Status | Area | Updated |
|---|---|---|
| In progress, 0 of 21 sections | Offensive | 2026-12-21 |

## Sections

Footprinting is the deep enumeration of a target's services: finding every host, service and version exposed, and the small misconfigurations in each one, so that later steps have somewhere to start. The module has five chapters: an introduction, infrastructure based enumeration, host based enumeration (the large one, covering DNS, SMB, NFS, SMTP, databases and more), remote management protocols, and a skills assessment. Nothing done yet.

## Key concepts (my words)

Any example on this page runs against throwaway services I build in local Debian containers, using `example.com` names and documentation IP ranges (203.0.113.0/24). No real host is contacted, and nothing here solves a section.

## Tools I got comfortable with

- Filled in as the module goes.

## How it connects

- Follows [module 12, Network Enumeration with Nmap](12-network-enumeration-nmap.md): Nmap finds the open ports, footprinting is what you do with each service behind them.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
