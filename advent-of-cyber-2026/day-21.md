# Day 21: Linux privilege escalation (PwnKit, Baron Samedit, sudo chroot)

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-22 | Privilege escalation | Linux terminal on a low-privilege shell |

## What it covered

Starting from a low-privilege foothold on a Linux machine and working up to root. The day split privilege escalation into two kinds, horizontal (becoming another user at the same level) and vertical (going from a normal user up to root), and then looked at three well-known local root bugs: PwnKit (CVE-2021-4034), Baron Samedit (CVE-2021-3156) and CVE-2025-32463 in sudo's chroot option. For each one: how it works and how to defend against it.

## From foothold to root

```mermaid
flowchart TD
    A[Low-privilege foothold<br/>e.g. a web service user] --> B[Enumerate<br/>user, groups, sudo rights,<br/>SUID files, software versions]
    B --> C{Credentials for<br/>another user?}
    C -- yes --> D[Horizontal escalation<br/>become that user]
    D --> B
    C -- no --> E{Vulnerable SUID-root<br/>program or sudo version?}
    E -- old pkexec --> F[PwnKit]
    E -- sudo 1.8.2 to 1.9.5p1 --> G[Baron Samedit]
    E -- sudo 1.9.14 to 1.9.17 --> H[CVE-2025-32463]
    F --> I[Attacker code loaded<br/>inside a root process]
    G --> I
    H --> I
    I --> J[Vertical escalation: root]
```

## What I learned

| Idea | Short version |
|---|---|
| Foothold | A shell as some low-level account, often a web or service user. On its own it can do very little |
| Horizontal escalation | Moving sideways to another account at the same level, for example with a password left in a config file. Often done first because that account has more rights |
| Vertical escalation | Moving up to root or an admin account |
| Enumeration first | Who am I, which groups, what can I run with `sudo`, which programs are SUID, which versions of the kernel and key packages are installed. The versions decide whether a known CVE applies |
| SUID-root programs | A SUID program runs as its owner no matter who starts it, so a memory bug in a SUID-root program is a direct route to root. `pkexec` and `sudo` are both SUID-root and installed almost everywhere |
| PwnKit (CVE-2021-4034) | polkit's `pkexec` assumed it always got at least one argument. Started with none, it read and wrote one slot past the end of its argument list, which in memory is the first environment variable. That let a dangerous variable back in after the system had stripped it, and pkexec ended up loading attacker code as root. Present since pkexec's first release in 2009 and disclosed in January 2022 |
| Baron Samedit (CVE-2021-3156) | A heap buffer overflow in sudo's handling of escaped characters in shell mode. An argument ending in a single backslash made a copy loop run past the end of its buffer. Any local user could reach it through `sudoedit`, even without a sudoers entry. Affected sudo 1.8.2 to 1.8.31p2 and 1.9.0 to 1.9.5p1, fixed in 1.9.5p2 |
| CVE-2025-32463 | From sudo 1.9.14, the `-R` (chroot) option made sudo switch into a directory the user picked while it was still checking the sudoers rules. Name lookups then read their configuration from that user-controlled directory, which can point to a library the user wrote, and sudo loads it as root. No sudoers entry needed. Affected 1.9.14 to 1.9.17, fixed in 1.9.17p1, which also deprecated the chroot option |
| The common pattern | A privileged program trusts something the normal user controls (the argument count, the argument text, a directory path), and it ends with the user's code running inside a root process |

## Background: defending against it

This section is background I added after the room. It isn't from the room.

| Defence | What it does |
|---|---|
| Patch quickly | All three are fixed upstream and in every major distribution. Automatic security updates on servers close most of this |
| Check versions | `sudo --version` and the polkit package version, compared to the ranges above. For Baron Samedit, sudo's own advisory gives a harmless check: `sudoedit -s /` prints "not a regular file" on a vulnerable sudo and a usage message on a fixed one |
| Drop SUID you don't need | Qualys' stopgap for PwnKit was to remove the SUID bit from `pkexec` until a patch arrived. Auditing the SUID list against a known baseline catches surprises |
| Tight sudoers | Grant specific commands, avoid `NOPASSWD` on editors, pagers and interpreters (they can open a shell), and review the rules |
| `nosuid` mounts | Mounting user-writable places such as `/tmp` and `/home` with `nosuid` stops SUID files planted there |
| Watch the logs | `auditd` rules on `pkexec`, `sudo` and `sudoedit` show odd calls: pkexec with no arguments, sudoedit with long backslash arguments, sudo with `-R`. Crashing SUID programs are worth a look too |

References: MITRE ATT&CK T1068 (Exploitation for Privilege Escalation), T1548.001 (Setuid and Setgid) and T1548.003 (Sudo and Sudo Caching). CISA lists all three CVEs as known exploited. Primary write-ups: the Qualys advisories for PwnKit and Baron Samedit, and the sudo project's advisories at sudo.ws.

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 20](day-20.md) was recon to find a way in. Today is what comes after the foothold. [Day 19](day-19.md) covered the scope that has to exist before any of this on a real system |
| HTB CJCA | The Pentest in a Nutshell module did a Linux privilege escalation by hand with sudo rights and LinPEAS, and Linux Fundamentals covered users, permissions and SUID |
| ISC2 CC | Domain 3 (access control and least privilege) and Domain 5 (security operations: patch and configuration management) |
| Automotive and OT | Infotainment units, telematics boxes and many OT gateways run embedded Linux, often with old sudo or polkit builds. ISO/SAE 21434 and UN R155 require tracking CVEs like these across a vehicle's software for its whole life, and IEC 62443 asks for least privilege on industrial hosts |

[Back to the day list](README.md)
