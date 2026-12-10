# Home lab

A second-hand small-form-factor office PC turned into an always-on **Proxmox VE** server, built from scratch starting in September 2026. It runs everyday home services and is becoming my security practice range.

> Addresses, hostnames, ports and anything else that maps my home network are left out on purpose.

## What runs on it

| Service | What it does | How it's set up |
|---|---|---|
| **Proxmox VE** | Hypervisor for containers and VMs | Fixed address, SSH key-only login, snapshots before every change |
| **Pi-hole + Unbound** | House-wide ad and tracker blocking, with recursive DNS (no third-party resolver) and DNSSEC hardening | Its own small container, so household DNS doesn't depend on Docker experiments |
| **Tailscale** | Private access to the lab from my phone and laptop, with Pi-hole as the tailnet's DNS | Subnet router + exit node |
| **Uptime Kuma** | Monitors the router, Proxmox, DNS and the other services | Docker container |
| **Homepage** | One dashboard for every service | Docker container, no access to the Docker socket |

## Lessons so far

- **One service per container where it matters.** DNS for the whole house shouldn't go down because a Docker test broke.
- **Snapshot first, change second.** Every risky step started with a snapshot to roll back to.
- **RAM is the limit.** 8 GB is enough for services, but not for a SIEM. Upgrading memory comes before Wazuh.

## Next (December 2026)

1. An **isolated attack range**: an attacker VM and a deliberately vulnerable target on a separate, internet-less network, to practise for the HTB CJCA.
2. A **SIEM (Wazuh)** once the RAM upgrade is in, to practise the defensive side.
