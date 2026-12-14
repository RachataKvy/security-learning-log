# Module 6: Windows Fundamentals

| Status | Area | Updated |
|---|---|---|
| Done, all 15 sections | Foundations | 2026-12-14 |

## Sections

Windows versions and build numbers; reading system information through WMI; local and remote access, with RDP from Linux; the folder layout of the system drive and moving around it with `dir`, `tree` and `Get-Content`; FAT32 and NTFS, NTFS permissions and `icacls`; SMB shares and how share permissions combine with NTFS permissions; the registry, its root keys and value types; services, processes and the system processes every machine runs; service permissions and reading SDDL; interactive and non-interactive sessions; working through the GUI, RDP, CMD and PowerShell, with cmdlets, aliases, scripts and the execution policy; WMI, its classes and the tools that query it; the Microsoft Management Console and its snap-ins; running Linux on Windows with WSL; the Server Core and Desktop Experience install options; SIDs, SAM and LSA, UAC and the other built-in security features; a closing skills assessment that sets up a department share.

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

### Operating system structure (section 2)

Windows lives on the system drive, nearly always `C:\`. The folders at its root and what they are for:

| Folder | What it holds |
|---|---|
| `Program Files` | Installed programs. On 64-bit Windows these are the 64-bit ones |
| `Program Files (x86)` | 32-bit programs on 64-bit Windows |
| `ProgramData` | Hidden. Data that programs share across every user |
| `Users` | A profile folder per account, plus `Public` for shared files and `Default`, which is copied for each new account |
| `Users\<name>\AppData` | Hidden. Per-user program data, in `Roaming`, `Local` and `LocalLow` |
| `Windows` | The operating system |
| `Windows\System32` | Core system files and tools, and the registry hives under `config` |
| `Windows\SysWOW64` | The 32-bit versions of those system files |
| `PerfLogs` | Performance logs, usually empty |

The names in the last few rows run backwards. `System32` holds the 64-bit files and `SysWOW64` holds the 32-bit ones. WOW64 stands for "Windows 32-bit on Windows 64-bit", and Microsoft kept the old folder name so older software would still find it.

From a security point of view, user profiles, `AppData` and `ProgramData` are where saved settings and stray credentials tend to turn up. `System32\config` holds the registry hives, including the one with local password hashes.

To look around from the command line:

| cmd | PowerShell | Does |
|---|---|---|
| `dir C:\Users /a` | `Get-ChildItem C:\Users -Force` | List a folder, hidden items included |
| `dir /s /b *.log` | `Get-ChildItem -Recurse -Filter *.log` | Search every subfolder by name |
| `tree C:\Users` | | Show the folder tree. Folders only by default; `tree /?` shows the switch that adds files |
| `more notes.txt` | `Get-Content notes.txt` | Read a text file |

A few things to watch for. Hidden folders such as `ProgramData` and `AppData` don't show up in a plain `dir`. Paths with spaces need quotes, as in `"C:\Program Files (x86)"`. In PowerShell `dir` is an alias for `Get-ChildItem`, so the cmd switch `/a` doesn't work there and `-Force` does the same job.

### File systems and NTFS permissions (section 3)

The two file systems that matter on Windows today are FAT32 and NTFS. FAT32 works almost anywhere, from USB sticks and cameras to macOS and Linux, but it caps a single file just under 4 GB and has no permissions at all. NTFS is what Windows installs itself on. It keeps a journal so it can recover after a crash, and it stores an access control list (ACL) for every file and folder.

I checked the FAT32 limits on Linux with two disk images, one formatted FAT32 and one NTFS:

| Test | FAT32 | NTFS |
|---|---|---|
| Copy a 5 GB file | `File too large` | Copied |
| Copy a 4095 MB file, then a 4096 MB one | The first fits and the second fails | |
| `chmod 600` on a file | Returns success, but the file still shows `rwxr-xr-x` | |
| Open `Report.txt` as `report.txt` | Found. Case is kept but ignored | |
| Create `a:b.txt` | `Invalid argument` | |

NTFS has seven basic permissions: Full Control, Modify, List Folder Contents, Read and Execute, Write, Read and Traverse Folder. Full Control is the only one that lets a user change the permissions themselves or take ownership. A folder's permissions flow down to what is inside it unless inheritance is switched off, and an explicit Deny wins over an Allow.

`icacls` reads and edits these lists from the command line. Given just a path, it prints one line per user or group:

```text
C:\Shared EXAMPLE\alice:(OI)(CI)(M)
          BUILTIN\Administrators:(OI)(CI)(F)
          BUILTIN\Users:(RX)
```

The letters at the end are the access: `F` full, `M` modify, `RX` read and execute, `R` read, `W` write, `D` delete, `N` none. The bracketed flags before them describe inheritance. `(OI)` passes the entry to files, `(CI)` to subfolders, `(IO)` means it applies only to the contents and not the folder itself, and `(I)` marks an entry that was inherited from the parent. `/grant` adds rights, `/grant:r` replaces them, and `/deny`, `/remove` and `/reset` do what their names say. The [ss64 icacls page](https://ss64.com/nt/icacls.html) lists every option.

For security work the useful habit is to read the ACL for anything odd. An ordinary account with `(F)` or `(M)` on a folder that a service runs programs from can swap the program out, which is a well-known route to higher privileges.

### Share permissions and NTFS permissions (section 4)

Windows shares files, folders and printers over the network with SMB, which listens on TCP 445. A shared folder is guarded twice. The share permissions (Full Control, Change, Read) only apply when someone comes in over the network. The NTFS permissions from section 3 apply to everyone, including a person sitting at the machine or logged in over RDP. Someone reaching the folder over SMB needs both lists to say yes, so they end up with whichever is stricter. Share Read on top of NTFS Modify gives Read.

```mermaid
flowchart LR
    U["user over SMB"] --> S{"share permissions allow it?"}
    S -- no --> X["access denied"]
    S -- yes --> N{"NTFS permissions allow it?"}
    N -- no --> X
    N -- yes --> OK["access granted"]
    L["local or RDP user"] --> N
```

I tested this from the Linux side with a Samba server and the `smbclient` client in a Debian 13 container. Samba's `read only` setting stood in for the share permission and normal Linux file permissions stood in for NTFS:

| Setup | What happened |
|---|---|
| Share read only, folder writable by anyone | Upload refused with `NT_STATUS_ACCESS_DENIED` |
| Share writable, folder owned by root | Upload refused, same error |
| Both allow it | Upload worked |
| User left out of the share's allowed users | `tree connect failed: NT_STATUS_ACCESS_DENIED` before any file is touched |
| Wrong password | `NT_STATUS_LOGON_FAILURE` |
| Share name ending in `$` | Still listed by `smbclient -L` and opens by name |
| Anonymous `smbclient -L -N` | Share names listed, but no share would open |
| Share name with a space, not quoted | `NT_STATUS_BAD_NETWORK_NAME`. Quoting the whole path fixed it |
| TCP 445 dropped by the firewall | `NT_STATUS_IO_TIMEOUT` rather than a refusal |

Two of these matter for security. A `$` at the end of a share name only hides it from Explorer and `net view`, so it protects nothing. An anonymous session that can list share names hands an attacker a map of the server, which is why hardened servers restrict it.

On Windows itself, a folder is shared from its Properties dialog under Advanced Sharing, and its NTFS permissions live on the Security tab. `net share` lists every share, including the built-in admin shares `C$`, `ADMIN$` and `IPC$`. Computer Management shows who is connected and which files are open. Windows Defender Firewall keeps separate rules for the Domain, Private and Public network profiles, and the rule for inbound file sharing has to be on for SMB to get through. Windows also writes logons and share access to its event logs. Failed logons are event 4625, and a burst of them against one account is what password guessing looks like.

From a Linux machine, `smbclient -L <host> -U <user>` lists the shares, `smbclient '//<host>/<share>' -U <user>` opens one, and `mount -t cifs` (from the cifs-utils package) mounts it into the file tree like a local folder.

### The registry (section 5)

The registry is the database where Windows, its services and most programs keep their settings. It looks like a file system. Keys act as folders and can hold subkeys, and values act as files, each with a name, a data type and the data itself. You can browse it with `regedit`, script it with `reg.exe`, or treat it as a drive in PowerShell (`HKLM:\` and `HKCU:\`).

There are five root keys:

| Root key | What it holds |
|---|---|
| `HKEY_LOCAL_MACHINE` (HKLM) | Settings for the whole machine: hardware, drivers, services, installed software, security |
| `HKEY_CURRENT_USER` (HKCU) | Settings for whoever is logged on right now |
| `HKEY_USERS` (HKU) | One branch per loaded user profile, named by SID |
| `HKEY_CLASSES_ROOT` (HKCR) | File associations and COM classes, merged from the machine and user branches |
| `HKEY_CURRENT_CONFIG` (HKCC) | The current hardware profile |

The data lives in hive files. The machine hives (SAM, SECURITY, SYSTEM, SOFTWARE, DEFAULT) sit in `C:\Windows\System32\config`, and each user's own settings are in `NTUSER.DAT` in their profile folder.

```mermaid
flowchart TD
    R["Registry"] --> HKLM["HKLM: machine"]
    R --> HKU["HKU: loaded users"]
    R --> HKCR["HKCR: file types and COM"]
    R --> HKCC["HKCC: hardware profile"]
    HKU --> CU["HKCU: user logged on now"]
    HKLM --> SW["SOFTWARE"]
    SW --> V["value: name, type, data"]
```

The data types you meet most often:

| Type | Holds |
|---|---|
| `REG_SZ` | One string |
| `REG_EXPAND_SZ` | A string with `%variables%` that get filled in when it is read |
| `REG_MULTI_SZ` | A list of strings separated by null characters |
| `REG_DWORD` | A 32-bit number, displayed in hex |
| `REG_QWORD` | A 64-bit number |
| `REG_BINARY` | Raw bytes |

Reading and writing a value with `reg.exe` looks like this, using a made-up key:

```text
C:\> reg add HKCU\Software\ExampleApp /v Theme /t REG_SZ /d dark /f
C:\> reg add HKCU\Software\ExampleApp /v MaxItems /t REG_DWORD /d 255 /f
C:\> reg query HKCU\Software\ExampleApp

HKEY_CURRENT_USER\Software\ExampleApp
    Theme       REG_SZ       dark
    MaxItems    REG_DWORD    0xff
```

I wrote this part from Microsoft's documentation and didn't run it. A few details are easy to miss. Without `/f`, `reg add` stops to ask before overwriting, which hangs a script. Numbers come back in hex, so 255 shows as `0xff`. Changes under HKLM need an administrator shell. A 32-bit program on 64-bit Windows is quietly sent to a separate `WOW6432Node` branch. Some settings only take effect after a logoff or reboot. There is no undo, so `reg export` a key before changing it.

The registry matters for security in both directions. The `Run` and `RunOnce` keys start programs at logon and are the most common place for malware to persist. The `Services` key lists what every service runs, and a key an ordinary user can write to there leads to higher privileges. The SAM and SYSTEM hives together hold the local password hashes. Security policy switches live here too, so defenders log registry changes to catch someone adding a startup entry or turning a protection off.

### Services and processes (section 6)

A process is any running program, with its own PID, memory and the account it runs as. A service is a process that the Service Control Manager (`services.exe`) starts in the background, often at boot before anyone logs on, and usually under a built-in account such as LocalSystem, LocalService or NetworkService. Each service's settings live in the registry under `HKLM\SYSTEM\CurrentControlSet\Services`.

Every service carries three names, and tools show different ones:

| Field | Example | Where it shows up |
|---|---|---|
| Name | `Spooler` | `sc`, `Get-Service -Name`, the registry key |
| DisplayName | Print Spooler | `services.msc` |
| Executable (`PathName`) | `C:\Windows\System32\spoolsv.exe` | `sc qc`, `Win32_Service` |

The tools I noted, written from documentation rather than run:

| Command | Use |
|---|---|
| `services.msc` | The graphical list, with startup type and log-on account |
| `Get-Service` | Name, DisplayName and status |
| `Get-CimInstance Win32_Service` | Adds the executable path and the account (`StartName`) |
| `sc.exe query state= all` / `sc.exe qc <name>` | Query from cmd. The space after `=` is required, and in PowerShell `sc` alone means `Set-Content` |
| `tasklist /svc` | Which services share each `svchost.exe` |

A handful of system processes run on every Windows machine, and it helps to know them by sight:

```mermaid
flowchart TD
    SYS["System (PID 4)"] --> SMSS["smss.exe"]
    SMSS --> WININIT["wininit.exe"]
    SMSS --> WINLOGON["winlogon.exe"]
    WININIT --> SERVICES["services.exe"]
    WININIT --> LSASS["lsass.exe"]
    SERVICES --> SVCHOST["svchost.exe"]
    WINLOGON --> EXPLORER["explorer.exe"]
```

`lsass.exe` checks logons and keeps credentials in memory, which makes it the process attackers most want to dump and defenders most want to protect. `csrss.exe`, `wininit.exe` and `smss.exe` are critical enough that killing one crashes the machine.

Services are worth reading closely because so many run as LocalSystem. Windows' own services live under `C:\Windows`, so anything running from elsewhere was added later and deserves a second look. That second look has caveats, though. Defender updates its engine into `C:\ProgramData`, and a normal user may see an empty path for services whose details are restricted. The classic mistakes in third-party services are an executable that ordinary users can overwrite, a service whose permissions let anyone change its path, and an unquoted path with spaces in it, which Windows reads one word at a time and so may run a different program first. Sysinternals tools such as Process Explorer and Autoruns make this kind of review much faster.

### Service permissions (section 7)

Because services tend to run with high privileges, the question that matters is who else can control them. Three separate permission lists answer it. The service's own ACL decides who may query, start, stop, reconfigure or delete it (`sc.exe sdshow <name>`). The NTFS permissions on the executable decide who could overwrite the program itself (`icacls`, from section 3). The ACL on the service's registry key decides who could edit its settings directly (`Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<name>`).

The account a service runs as sets the stakes. LocalSystem is more powerful than an administrator. LocalService and NetworkService have roughly the rights of an ordinary user, and they differ in how they appear on the network. In `services.msc`, the Log On tab shows the account. The Recovery tab can be set to run a program whenever the service fails, which is worth checking when looking for persistence.

`sc.exe sdshow` prints the service ACL in SDDL, which looks like noise until it's split up. `D:` begins the DACL (who may do what) and `S:` begins the SACL (what gets audited). Each bracket is one entry in the form `(type;flags;rights;;;who)`, where the rights are two-letter codes:

| Code | Right | Code | Right |
|---|---|---|---|
| `CC` | Query config | `RP` | Start |
| `LC` | Query status | `WP` | Stop |
| `DC` | Change config | `SD` | Delete |
| `RC` | Read permissions | `WD` / `WO` | Change permissions / take ownership |

The common trustees are `AU` (authenticated users), `BA` (administrators), `SY` (LocalSystem) and `WD` (everyone). To practise, I wrote a short Python decoder and fed it a deliberately weak descriptor:

```text
DACL (who may do what)
  Allow LocalSystem           QueryConfig, QueryStatus, EnumDependents, Start, Stop, PauseContinue, Interrogate, UserDefinedControl, ReadControl
  Allow Administrators        QueryConfig, ChangeConfig, QueryStatus, EnumDependents, Start, Stop, PauseContinue, Interrogate, UserDefinedControl, Delete, ReadControl, WriteDAC, WriteOwner
  Allow Authenticated Users   QueryConfig, QueryStatus, EnumDependents, Start, Stop, ChangeConfig, Interrogate, ReadControl  <-- can reconfigure the service
```

The last line is the problem. Any logged-on user here holds Change config, Start and Stop, so they can point the service at a program of their own and restart it, and that program then runs as LocalSystem.

```mermaid
flowchart LR
    U["ordinary user"] --> Q{"change config right on the service?"}
    Q -- yes --> B["point the service at another program"]
    B --> R["stop and start it"]
    R --> S["program runs as the service account"]
    Q -- no --> E{"can overwrite the executable?"}
    E -- yes --> S
    E -- no --> X["no easy route"]
```

A few details trip people up. In PowerShell, `sc` means `Set-Content`, so the tool has to be called as `sc.exe`. Its options need a space after the equals sign (`start= auto`). `WD` means Everyone when it stands as the trustee and write DAC when it sits among the rights. A strict service ACL also doesn't help if the registry key behind it can be written.

### Sessions (section 8)

Everything that runs under one logon belongs to a session. An interactive session is one a person starts by entering credentials, whether at the keyboard, through `runas`, or over Remote Desktop. A non-interactive session belongs to Windows itself. Services and scheduled tasks run in one without anyone typing a password, and services live in session 0, which has no desktop.

Non-interactive work runs under three built-in accounts, the same ones that appear on a service's Log On tab in section 7:

| Account | On this machine | On the network |
|---|---|---|
| `NT AUTHORITY\SYSTEM` | Stronger than any administrator | Acts as the computer account |
| `NT AUTHORITY\LocalService` | About the same as a normal local user | Anonymous |
| `NT AUTHORITY\NetworkService` | About the same as a normal local user | Can make authenticated connections as the computer account |

`whoami /all` shows who you are and which privileges you hold, and `query user` lists who is logged on, including whether each session is at the console or over RDP.

Each logon also gets a type number in the Security log, which I added from outside the module because it's what defenders actually filter on. Type 2 is at the keyboard, 3 is over the network (an SMB share, say), 5 is a service starting, and 10 is Remote Desktop. Failed type 3 logons in bulk, or a type 10 logon at an odd hour, are typical alerts. On the attacking side, the usual goal of Windows privilege escalation is to get code running as SYSTEM, often through a weak service.

### Working with Windows: GUI, RDP, CMD and PowerShell (section 9)

You can drive Windows three ways. The GUI is the desktop, Settings and the admin consoles. Remote Desktop gives you that same desktop over the network on TCP 3389, which from Linux means `xfreerdp` (section 1). The command line is where repeatable work happens, and it comes in two flavours.

| | CMD | PowerShell |
|---|---|---|
| Program | `cmd.exe` | `powershell.exe` (5.1) or `pwsh.exe` (7) |
| What flows between commands | Text | .NET objects with properties |
| Own commands | Built-ins such as `dir`, `cd`, `echo` | Cmdlets, functions and aliases |
| Help | `command /?` | `Get-Help <cmdlet> -Examples` |
| Script files | `.bat`, `.cmd` | `.ps1` |

Both can run the usual `.exe` tools such as `ipconfig` and `netstat`.

PowerShell commands are called cmdlets and are named verb then noun: `Get-Process`, `Get-Service`, `Set-Location`. Because the verbs come from a fixed list, you can often guess a name and confirm it with `Get-Command *service*`. Objects make filtering easy. `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5` sorts on a real CPU property instead of cutting columns out of text.

An alias is a second name for a command, there so old habits still work. `ls` and `dir` both run `Get-ChildItem`, `cat` runs `Get-Content` and `cd` runs `Set-Location`. `Get-Alias` lists them, `Get-Alias -Definition Get-ChildItem` shows every alias for one command, and `Set-Alias -Name np -Value notepad.exe` makes a new one that lasts until the window closes. On a machine you don't know, the alias list is worth a look, since a planted alias can make a familiar name run something else. One old trap: in Windows PowerShell 5.1, `sc` is an alias for `Set-Content`, so the service tool from section 6 has to be typed as `sc.exe`.

Scripts run with `.\script.ps1`; PowerShell won't run a script from the current folder by its bare name. Dot-sourcing (`. .\script.ps1`) keeps its functions and variables loaded afterwards.

Whether a script may run at all is decided by the execution policy:

| Policy | Scripts that run |
|---|---|
| Restricted | None, typed commands only. Default on Windows desktops |
| AllSigned | Only signed scripts |
| RemoteSigned | Local scripts, plus downloaded scripts that are signed. Default on Windows Server |
| Unrestricted | All, with a warning for downloaded ones |
| Bypass | All, no warnings |
| Undefined | Nothing set here, so the next scope decides |

The policy can be set at five scopes, and the first one that isn't Undefined wins, in this order: MachinePolicy and UserPolicy (both from Group Policy), Process (this window only), CurrentUser, LocalMachine. Plain `Get-ExecutionPolicy` shows only the winner, while `Get-ExecutionPolicy -List` shows every scope. `Set-ExecutionPolicy Bypass -Scope Process` changes it for the current window and leaves the machine alone.

Microsoft is clear that the execution policy is a guard against running scripts by accident and does not protect anything. Pasting the code into the console or starting PowerShell with `-ExecutionPolicy Bypass` gets around it. What does help defenders is PowerShell logging: script block logging writes event 4104, which is one of the most useful sources for a SOC. I added that last point from outside the module.

### WMI, Windows Management Instrumentation (section 10)

Section 1 used WMI once to read the Windows version. This section is about WMI itself. It is the system Windows uses to describe and manage the whole machine, including hardware, the OS, processes, services and users. It works the same against the local computer or a remote one. It follows an industry standard called CIM.

| Part | Role |
|---|---|
| The WMI service (`Winmgmt`) | Runs WMI and answers queries |
| Providers | Small libraries that collect data from one kind of thing, such as disks or services |
| Classes | The shape of the data, for example `Win32_OperatingSystem`, `Win32_Process`, `Win32_BIOS` |
| Namespaces | Groups of classes; most everyday classes live in `root\cimv2` |
| Methods | Actions a class offers, such as creating a process or starting a service |
| Repository | The database on disk where WMI keeps its definitions |

There are three ways to ask WMI something. The oldest is `wmic`, a command-line tool that Microsoft has deprecated and switched off by default on newer Windows 11 builds, though many servers still have it. `Get-WmiObject` exists only in Windows PowerShell 5.1. `Get-CimInstance` is the current cmdlet and works in PowerShell 7 too. For example, `wmic computersystem get Name,Model` and `Get-CimInstance Win32_ComputerSystem | Select-Object Name,Model` return the same two fields. Adding `/node:<host>` to `wmic`, or `-ComputerName` to the cmdlets, sends the query to another machine.

One detail caught my attention: Windows has two different "serial numbers". The `SerialNumber` on `Win32_OperatingSystem` is the Windows product ID. The one on `Win32_BIOS` is the hardware serial burned into the firmware. They answer different questions, so it pays to check which class a query reads.

From outside the module: because WMI can start a process on another computer with just a valid login, attackers use it to move between machines (MITRE ATT&CK T1047). They also use WMI event subscriptions to relaunch their code whenever something happens on the system (T1546.003). Defenders watch for programs started by `wmiprvse.exe`, the process that serves WMI requests, and for the WMI events Sysmon records.

### The Microsoft Management Console (section 11)

The MMC (`mmc.exe`) starts as an empty window that you fill with admin tools called snap-ins. Many of the Windows admin screens from earlier sections are snap-ins underneath, including Services, Event Viewer, Disk Management, Local Users and Groups and Certificates. You add them through File, then Add/Remove Snap-in (Ctrl+M). Many snap-ins ask whether to manage the local computer or another one on the network, so a single console can look after several machines. Saving the window gives a `.msc` file that reopens with the same tools.

Windows ships ready-made consoles that open directly from Run. The ones I added to my notes from outside the module:

| Console | Opens |
|---|---|
| `compmgmt.msc` | Computer Management, which bundles services, event logs, shares, local users and disks in one window |
| `services.msc` | Services |
| `eventvwr.msc` | Event Viewer |
| `lusrmgr.msc` | Local Users and Groups (not on Home editions) |
| `taskschd.msc` | Task Scheduler |
| `certlm.msc` | The machine's certificate store |

MMC runs with the rights of whoever opened it, so most snap-ins need it started as administrator.

Also from outside the module: attackers misuse MMC in two known ways. Its COM object can run commands on a remote machine over DCOM (MITRE ATT&CK T1021.003), and a crafted `.msc` file opened by a victim can run code (T1218.014). Blocking `.msc` attachments and alerting on `mmc.exe` starting unusual programs cover both.

### Windows Subsystem for Linux (section 12)

WSL runs a real Linux distribution such as Ubuntu, Debian or Kali alongside Windows 10, Windows 11 or Windows Server 2019 and later. You don't have to manage a separate virtual machine or dual boot. The first version translated Linux system calls into Windows ones. WSL 2, the default now, runs an actual Linux kernel inside a small Hyper-V virtual machine, so almost everything works, Docker included.

| Task | Command |
|---|---|
| Turn WSL on and install a distro | `wsl --install` (as admin, then reboot) |
| List installed distros and their WSL version | `wsl -l -v` |
| Open a Linux shell | `wsl` or `bash` |
| Run one Linux command from PowerShell | `wsl uname -a` |
| Stop everything | `wsl --shutdown` |

The two sides can reach each other. Linux sees the Windows drives under `/mnt/c`, and Windows Explorer opens the Linux files at `\\wsl$\<distro>`. Windows programs run from Bash by their `.exe` name, and output pipes across, so `ipconfig.exe | grep IPv4` works inside WSL.

Two practical traps I noted from outside the module. Scripts saved on Windows often carry CRLF line endings and fail in Bash with a `^M` error until they are converted. A server started inside WSL 2 isn't visible to the rest of the network by default, because WSL 2 sits behind its own NAT.

Also from outside the module: an attacker who finds WSL on a machine can run Linux tools that Windows security software may not watch closely, and launching commands through `wsl.exe` or `bash.exe` can disguise what really ran (MITRE ATT&CK T1202).

### Server Core and Desktop Experience (section 13)

Windows Server installs in one of two forms. Desktop Experience is the full graphical version with a Start menu, Explorer and Server Manager. Server Core leaves the desktop out entirely. After logon you get a command prompt window and little else.

The split follows a simple rule. Anything that runs in a console is on both versions, which covers the command prompt, PowerShell, the registry editor, Task Manager and Remote Desktop. The graphical admin tools are Desktop Experience only. That means MMC and all the `.msc` consoles from section 11, Server Manager, Control Panel, Explorer and the web browser.

People pick Server Core because less installed software means a smaller attack surface, fewer updates and fewer reboots. Microsoft suggests it as the default for roles that support it, such as domain controllers, DNS servers and Hyper-V hosts. The cost is that every task needs the command line or a tool on another machine.

The management tools below are background I added from outside the module.

| Way to manage a Core server | How |
|---|---|
| `sconfig` | A text menu for the basics: name, domain, network, updates, Remote Desktop |
| PowerShell | Everything else, locally or through `Enter-PSSession` |
| MMC on another PC | Add a snap-in and point it at the server (section 11) |
| Windows Admin Center | A browser-based admin tool from Microsoft |

Since Server 2016 you can't convert between the two forms after installing, so the choice has to be made up front.

### Windows security basics (section 14)

Every user, group, computer and service that can be granted access is a security principal, and each one carries a SID (security identifier). Windows checks permissions against SIDs, not names, so renaming an account changes nothing while deleting and re-creating it produces a new SID and loses the old access. A local account SID looks like `S-1-5-21-<machine part>-<RID>`. The machine part is shared by every account on the computer, and the last number, the RID, picks out the account. RID 500 is always the built-in Administrator and ordinary accounts start at 1000. Some SIDs are the same on every Windows machine, such as `S-1-5-18` for SYSTEM and `S-1-5-32-544` for the local Administrators group. `whoami /user` prints your own SID.

I wrote a small Python script that splits a SID into these parts and ran it in a Debian container:

```shell-session
SID S-1-5-21-3623811015-3361044348-30300820-500
  revision      : 1
  authority     : 5  (NT Authority)
  21            : machine or domain account follows
  machine/domain: 3623811015-3361044348-30300820  (same for every account on this machine/domain)
  RID           : 500  -> built-in Administrator
```

Logons go through the LSA, which runs as `lsass.exe`. For a local account it checks the password against the SAM, the database that holds local users and their password hashes, and then builds an access token listing the user's SID, group SIDs and privileges. Every file, registry key and service compares that token with its own access list.

| Feature | What it does |
|---|---|
| UAC | Even an administrator works with a reduced token until a program asks for more and the user approves |
| Group Policy | Pushes settings such as password rules and firewall settings to users and machines |
| AppLocker | Allows only approved programs and scripts to run |
| Microsoft Defender | Built-in antivirus; `Get-MpComputerStatus` reports its state |
| Windows Update | Security patches; `Get-HotFix` lists installed ones |

From outside the module, the attacker's view of the same pieces: dumping SAM hashes or `lsass.exe` memory (MITRE ATT&CK T1003), switching off security tools (T1562.001), getting past UAC (T1548.002), and adding programs to the registry keys that run at logon to survive a reboot (T1547.001).

### Skills assessment (section 15)

The module ends with a hands-on task on a Windows machine that pulls together most of the earlier sections. I set up a department share the way an admin would. That meant a shared folder with a subfolder, a new local user, and a security group with the user in it. Then I gave the group its own share and NTFS permissions on both folders, in place of the defaults. Finally I read a service's details in PowerShell.

The lesson I took from it is about inheritance. Permissions passed down from the parent folder can't be removed one by one. You first turn inheritance off and keep a copy of the inherited entries, and only then can you replace them with the ones you want. Two points from earlier sections mattered here too. Over the network, the stricter of the share permission and the NTFS permission is the one that applies. And a user only picks up a new group membership at their next logon.

Everything I did through the GUI can also be scripted. That is background I added from outside the module: `New-LocalUser`, `New-LocalGroup` and `Add-LocalGroupMember` for the accounts, `New-SmbShare` and `Revoke-SmbShareAccess` for the share, and `icacls` with `/inheritance:d` and `/grant` for NTFS.

## How it connects

| Track | Link |
|---|---|
| CJCA module 4 | Section 25 covered remote desktop protocols from the Linux side (X11, VNC, xrdp) |
| CJCA module 5 | Bash scripts run on the Linux attack box that connects to Windows targets |

[Back to the module list](../README.md)
