# Module 6: Windows Fundamentals

| Status | Area | Updated |
|---|---|---|
| In progress, 1 of 15 sections | Foundations | 2026-12-13 |

## Sections

Windows versions and build numbers; reading system information through WMI; local and remote access, with RDP from Linux.

## Key concepts (my words)

### Windows versions (section 1)

Windows has an internal version number next to its marketing name. XP is 5.1, Windows 7 is 6.1 and Windows 8.1 is 6.3. From Windows 10 onwards every release reports 10.0, including Windows 11 and the 2016 to 2025 server editions, so the build number is what separates them. Windows 11 builds start at 22000, for example. When you look at a host from a security angle, version plus build tells you which patches and known vulnerabilities apply, so it is one of the first things to check.

PowerShell can read this from WMI (Windows Management Instrumentation), the system Windows uses to expose information about itself. Data is grouped into classes: the operating system, running processes, services, the BIOS. The older cmdlet is `Get-WmiObject`. It only exists in Windows PowerShell 5.1, and PowerShell 7 uses `Get-CimInstance` instead:

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
```

`systeminfo` and `ver` give the same facts from a normal command prompt.

### Local and remote access (section 1)

Local access means using the machine itself. Remote access goes over the network, and for a full Windows desktop that usually means RDP (Remote Desktop Protocol) on TCP port 3389. Windows has `mstsc.exe` as its client. From Linux the usual client is FreeRDP:

```bash
xfreerdp /v:203.0.113.10 /u:alice /p:'example-password'
```

I tried the Linux side in a Debian 13 container against xrdp, an RDP server for Linux, since there is no Windows in the container:

| What I tried | What happened |
|---|---|
| `xfreerdp` | Not found. FreeRDP 3 renamed the command to `xfreerdp3` |
| `nmap -sV -p3389` | Reported "Microsoft Terminal Service" and OS Windows, for a Linux box. An open 3389 is a hint, not proof |
| Connecting without extra options | A certificate name mismatch warning, then it waited for me to accept |
| Adding `/cert:ignore` | Connected, with a lot of harmless `[WARN]` lines |

Lab servers use self-signed certificates, which is why the warning shows up. On a real network the same warning can mean someone is intercepting the connection, so `/cert:ignore` belongs in labs only.

## How it connects

| Track | Link |
|---|---|
| CJCA module 4 | Section 25 covered remote desktop protocols from the Linux side (X11, VNC, xrdp) |
| CJCA module 5 | Bash scripts run on the Linux attack box that connects to Windows targets |

[Back to the module list](../README.md)
