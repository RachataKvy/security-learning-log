# Module 7: Introduction to Windows Command Line

| Status | Area | Updated |
|---|---|---|
| Done, all 23 sections | Foundations | 2026-12-15 |

## Sections

How CMD and PowerShell differ, and connecting to Windows targets over SSH; Command Prompt basics: opening it, the prompt, internal and external commands, help and history; where to find help on Windows and the Linux equivalents; moving around with `cd`, `dir` and `tree`; making, copying, moving and deleting files and folders, and redirecting output; enumerating a host's system, network, domain and user details; finding files by name and by content, and comparing them; environment variables and where they are stored; listing, controlling and reconfiguring services; scheduled tasks; how CMD and PowerShell differ, PowerShell help, cmdlets, aliases and history; modules, where PowerShell finds them, loading them and the execution policy; local and domain users and groups; working with files and folders in PowerShell; objects, filtering pipelines and searching for content; services in PowerShell and remote commands over WinRM; reading and changing the registry from PowerShell; reading and filtering the Windows event logs; Windows network protocols, the networking cmdlets and remote management; writing scripts and building a module; a closing skills assessment that chains tasks across two Windows hosts; where to practise next.

## Key concepts (my words)

### CMD and PowerShell, and reaching the targets (section 1)

Windows ships two shells. CMD (`cmd.exe`) comes from the MS-DOS line and handles batch commands. PowerShell arrived in 2006 and is built on .NET. Its commands pass objects to each other, it has cmdlets and aliases, it has a scripting editor, and version 7 (`pwsh`) also runs on Linux. From PowerShell you can type most CMD-style commands directly. Going the other way, CMD needs the cmdlet wrapped in `powershell`, as in `powershell Get-Process`.

The module's comparison undersells CMD a little, so I noted three corrections from outside the module. CMD does have pipes and redirection, as in `dir | find "txt"`, but only text flows through them. It can chain commands with `&`, `&&` and `||`. It can define short names with `doskey`, though these work differently from PowerShell aliases. The gap that matters is objects versus text.

The labs for this module are command line only, so the targets are reached over SSH instead of Remote Desktop. Windows has shipped an OpenSSH server since Windows 10 1809, and it drops you into CMD by default. I rehearsed the connection side in a Debian container against a local test account. Two things there are worth knowing before the first lab. If the host key isn't known yet, a scripted login through `sshpass` fails with exit code 6 and prints nothing. And when a lab box is rebuilt on the same IP address, SSH refuses to connect and prints a warning:

```shell-session
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
...
Offending ED25519 key in /root/.ssh/known_hosts:1
exit code: 255
```

`ssh-keygen -R <address>` removes the stale key and the next login works. On a real network that same warning is what a man-in-the-middle looks like, so it should be checked before being cleared.

### Command Prompt basics (section 2)

CMD is Windows' default command interpreter. You can open it at the machine from the Run box, the Start menu, or by typing `cmd` into Explorer's address bar, which starts it in that folder. Remotely, you can reach it through SSH, WinRM or PsExec. Telnet also works but sends everything, passwords included, as plain text. `where cmd` and `echo %ComSpec%` both print where the program itself lives.

The prompt shows the current drive and folder, and a session normally starts in the user's profile folder. An elevated window says "Administrator" in its title bar.

There are two kinds of commands, and the error message for a typo names both: "not recognized as an internal or external command". Internal commands such as `dir`, `cd`, `echo` and `cls` are built into `cmd.exe`. External ones such as `netstat`, `whoami` and `ping` are separate programs that CMD finds through the `PATH` variable. That split also explains the help system. `help` lists only the internal commands, so asking it about an external program gets nowhere, while the program's own `/?` switch works for anything.

| Key or command | Does |
|---|---|
| Up and down arrows | Step through earlier commands |
| Function keys | Show or repeat this window's history (section 3) |
| `doskey /history` | Print the same history |
| Tab | Complete a file or folder name |
| Ctrl+C | Stop the running command |
| `cls` | Clear the screen |

CMD's history lasts only as long as the window, unlike PowerShell, which keeps a history file on disk.

From outside the module: an old recovery trick, also used by attackers, swaps the Sticky Keys or Ease of Access program for a copy of CMD while Windows is offline. Pressing Shift five times at the logon screen then opens a command prompt running as SYSTEM, with no password (MITRE ATT&CK T1546.008). Full-disk encryption such as BitLocker blocks it, because the offline disk can't be edited.

### Getting help (section 3)

Section 2 covered the mechanics of CMD's help. This section is about working out where to look. A shell's built-in commands document themselves through the shell's own help command. Separate programs answer to a switch on their own command line, which in CMD is `/?`, so `netstat /?` prints netstat's options. For anything longer, Microsoft's online "Windows commands" reference has the full write-up.

Linux follows the same pattern, which made the CMD side easier to remember. I checked it in a Debian container. Bash also has a `help` command that covers only its built-ins, and `cd` is one of them:

```shell-session
$ type cd ls
cd is a shell builtin
ls is hashed (/usr/bin/ls)
$ help cd | head -2
cd: cd [-L|[-P [-e]] [-@]] [dir]
    Change the shell working directory.
$ ls --help | head -2
Usage: ls [OPTION]... [FILE]...
List information about the FILEs (the current directory by default).
```

One surprise from that run: the plain `debian:13` image doesn't include the program that reads Linux's full manuals until you install its package. I expected the manuals themselves to be stripped, as on some minimal images, but they were there the whole time.

CMD also keeps a history of what you've typed in the current window. The arrow keys step through it, one function key pops it up as a list you can pick from, and `doskey /history` prints it as text. It's gone once the window closes.

### Finding your way around (section 4)

Navigation in CMD comes down to three questions: where am I, what's here, and what's underneath. The prompt already shows the current folder, and the module covers a command that prints it. `cd <path>` moves you. `cd ..` goes up one level and `cd \` jumps to the root of the drive. A full (absolute) path starts at a drive letter, as in `C:\Users\Public`. A relative path starts from wherever you are, as in `..\Public`.

CMD keeps a separate current folder for each drive. So `cd D:\data` while you're on C: changes D:'s remembered folder but leaves you on C:. The `/d` switch, or typing `D:` first, actually moves you there. Paths with spaces need quotes, as in `cd "C:\Program Files"`.

`dir` lists a folder. Its switches are worth learning: `/a` shows hidden and system files, `/s` walks into subfolders, and `/b` prints bare names, which suits scripts. `tree` draws the folder structure from where you are. It shows folders only unless you add a switch for files, and `tree /?` lists the switches. On a large drive the output scrolls past quickly, so piping it through `more` gives one screen at a time.

From outside the module, the folders worth a look first on a Windows host are:

| Folder | Why |
|---|---|
| `%USERPROFILE%` | The user's Desktop, Documents and Downloads |
| `%APPDATA%` | Per-user application data, including browser profiles |
| `%TEMP%` and `C:\Windows\Temp` | Writable by users, so tools and installer leftovers end up there |
| `C:\Users\Public` | Readable and writable by every user |
| `%ProgramFiles%` | Installed software and its versions |

Coming from Linux, two habits will catch you out. CMD's `cd` with no argument doesn't take you home. And Windows `tree` hides files by default, while Linux `tree` shows them.

### Files and folders (section 5)

This section is about changing things on disk. Folders are made with `md` and removed with `rd`. `rd` refuses a folder that still has something in it until you add `/S`, and nothing deleted from the command line goes to the recycle bin. `move` relocates a folder or file. `ren` only renames, so changing folders needs `move`.

Copying a whole folder tree takes one of two tools. `xcopy` is older and still shipped. `robocopy` is the one admins reach for: it retries on errors, keeps timestamps and can mirror a folder. Mirror mode also deletes files at the destination that aren't in the source, so a dry run that only lists what would change is worth doing first. In scripts, robocopy's exit codes are unusual: low numbers mean success with different amounts copied, and only 8 and above mean failure.

For files, `more` pages through text one screen at a time, and the module shows another built-in that prints a whole file at once. `echo` with `>` writes a new file or overwrites an old one, and `>>` appends. `fsutil file createNew` makes an empty file of an exact size, which helps when testing upload limits. `copy` copies single files, and `del` deletes them. Read-only and hidden files need extra switches before `del` will touch them.

The operators carry over from Linux with small differences. `>` overwrites and `>>` appends. `<` feeds a file in and `|` pipes output to the next command. `&` runs two commands one after the other, `&&` runs the second only if the first worked, and `||` runs it only if the first failed.

| CMD | Linux equivalent |
|---|---|
| `ren draft.txt final.txt` | `mv draft.txt final.txt` |
| `rd /S /Q old` | `rm -rf old` |
| `copy a.txt b.txt` | `cp a.txt b.txt` |
| `move a.txt archive\` | `mv a.txt archive/` |
| `del /F notes.txt` | `rm -f notes.txt` |
| `robocopy src dst /MIR` | `rsync -a --delete src/ dst/` |

### Gathering system information (section 6)

After getting a shell, the first job is enumeration: collecting facts about the host before deciding anything. The module sorts those facts into four groups, and I found it easiest to remember them as a map.

```mermaid
flowchart LR
    H["Host enumeration"] --> G["General system<br/>name, OS, version, patches"]
    H --> N["Networking<br/>addresses, interfaces, subnets,<br/>DNS, neighbours, shares, firewall"]
    H --> D["Domain<br/>domain or workgroup, logon server"]
    H --> U["Users<br/>accounts, groups, environment,<br/>tasks, services, security tools"]
```

Three questions keep the work focused. What can I learn about this host? What other systems does it talk to? Which accounts do I have, and what can they reach? A command that answers none of them can usually wait. Each extra command is also one more entry in someone's logs.

General system facts come from a single built-in that prints a long summary of the machine. The patch list and OS build in that summary matter most, because a missing update can mean a known way to escalate. The domain line separates a standalone workgroup machine from one joined to Active Directory.

For the network side, `ipconfig /all` adds DNS servers and the DNS suffix to the basic address view, and the suffix often gives away the domain name. `arp -a` lists machines the host has talked to recently. `route print` shows which subnets are reachable. A host with two adapters on different subnets is worth noting, since it may be the only way into the second network.

For the user side, `whoami /priv` and `whoami /groups` show what the current token can do and which groups it belongs to. A privilege marked "Disabled" is still held by the account. `net user` and `net localgroup administrators` show the other accounts and who has admin rights. Running tasks, scheduled tasks and services, including any antivirus, finish the picture.

One practical point from outside the module: endpoint detection tools watch for bursts of `net` commands, so a couple of broad commands are quieter than many narrow ones.

| Group | CMD examples | PowerShell | Linux |
|---|---|---|---|
| Networking | `ipconfig /all`, `arp -a`, `route print` | `Get-NetIPConfiguration`, `Get-NetNeighbor` | `ip a`, `ip neigh`, `ip route` |
| Domain | `echo %USERDOMAIN%`, `echo %LOGONSERVER%` | `$env:USERDOMAIN` | `realm list` |
| Users | `whoami /priv`, `net localgroup administrators` | `Get-LocalGroupMember Administrators` | `id`, `sudo -l` |
| Tasks and services | `tasklist /svc`, `schtasks /query`, `sc query` | `Get-Process`, `Get-ScheduledTask`, `Get-CimInstance Win32_Service` | `ps aux`, `crontab -l`, `systemctl` |

### Finding files (section 7)

Searching splits into two jobs. Sometimes you know a file's name or extension and need its location. Other times you know a word that should be inside it, such as a username or "password", and need the file that holds it.

```mermaid
flowchart LR
    K{"What do I know?"} -->|"name or extension"| N["Search by name<br/>where, dir /s /b"]
    K -->|"text inside"| T["Search by content<br/>find, plus a regex tool"]
    N --> F["Candidate files"]
    T --> F
    F --> C["Compare or sort<br/>comp, fc, sort"]
```

`where` looks for a program in the current folder and in every folder listed in `%PATH%`, which is how CMD decides what runs when you type a name. It also has a switch for walking a whole folder tree, and it accepts wildcards: `*` stands for any run of characters and `?` for exactly one. `dir /s /b *.log` from section 4 does a similar job and prints full paths.

CMD's `find` searches text inside files, which is different from Linux `find`. It wants the search string in double quotes and has the usual switches for ignoring case, counting matches, numbering lines and inverting the match. It also works on piped output, so `tasklist | find /I "chrome"` filters a long list down to one program. When a plain string is not enough, the module shows a second built-in that takes regular expressions and can search subfolders. Its regex support is small: character classes, `.`, `*`, and line anchors work, while `+`, `{n}` and alternation do not. Separating words with a space means "any of these". PowerShell's `Select-String` covers the rest.

Recursive searches across a whole drive produce a lot of "Access is denied" noise from folders the user can't read. Adding `2>nul` hides those errors so the real matches stand out.

Three smaller tools work on what you find. `comp` compares two files byte by byte, which answers "are these identical?". `fc` compares them line by line and prints the lines that differ, much like `diff`. `sort` orders lines and can drop duplicates.

| Job | CMD | Linux |
|---|---|---|
| Where does a program live | `where python` | `which python` |
| Text in one file | `find /I "timeout" app.config` | `grep -iF "timeout" app.config` |
| Hide permission errors | `2>nul` | `2>/dev/null` |
| Are two files identical | `comp a.bin b.bin` | `cmp a.bin b.bin` |
| What changed between two files | `fc /N old.ini new.ini` | `diff old.ini new.ini` |
| Sorted, no duplicates | `sort /unique names.txt` | `sort -u names.txt` |

### Environment variables (section 8)

Environment variables are named values that Windows and programs read to find things: where Windows is installed, which folders hold programs, who is logged in, where temporary files go. CMD reads one by wrapping the name in percent signs, as in `echo %USERPROFILE%`. Names ignore case.

The module groups variables by how far they reach, and separately by where they are stored. Storage comes in three kinds. Machine variables live in the HKLM part of the registry, apply to every user and need an admin to change. User variables live in the logged-on user's branch and follow one account. Process variables exist only in memory for one running program and whatever it starts, and they disappear when it closes.

```mermaid
flowchart LR
    M["Machine<br/>all users, admin to change"] --> P["A new shell gets<br/>a copy of both"]
    U["User<br/>one account"] --> P
    P --> C["Programs it starts<br/>inherit the copy"]
```

`set` lists every variable in the current shell, and `set NAME=value` changes one for that window only. `setx NAME value` saves it to the registry, but the window you typed it in keeps the old value; only new windows pick it up. Adding `/m` targets the machine level. `setx` also cuts values at 1024 characters. That makes it a bad way to extend a long PATH, which is better edited in the System Properties dialog or with PowerShell.

From a security point of view, a single `set` shows the user, the domain, the logon server and every profile path, and sometimes a secret that someone stored in a variable. PATH matters too. If a folder early in PATH is writable by a normal user, a program launched by name could pick up a planted file first.

| Job | CMD | PowerShell | Linux |
|---|---|---|---|
| Read one | `echo %TEMP%` | `$env:TEMP` | `echo $TMPDIR` |
| List all | `set` | `Get-ChildItem Env:` | `env` |
| Set for this session | `set PROJ=alpha` | `$env:PROJ = "alpha"` | `export PROJ=alpha` |
| Set for good | `setx PROJ alpha` | `[Environment]::SetEnvironmentVariable("PROJ","alpha","User")` | line in `~/.bashrc` |
| Remove for this session | `set PROJ=` | `Remove-Item Env:PROJ` | `unset PROJ` |

### Managing services (section 9)

Services are background programs that Windows starts and supervises through the Service Control Manager, often under the SYSTEM account. My module 6 notes cover what they are. This section is about controlling them from the command line: listing them, reading their configuration, starting and stopping them, and changing how they start.

```mermaid
flowchart LR
    L["List what runs"] --> R["Read one service's config<br/>program path, account, start type"]
    R --> P{"Allowed to change it?"}
    P -->|"yes"| C["Start, stop, disable,<br/>change its program"]
    P -->|"no"| D["Access denied:<br/>note it and move on"]
    C --> V["Query again to confirm"]
```

A service has two names. The short service name, like `Spooler`, is what command-line tools expect. The display name, like "Print Spooler", is what the Services console shows. Passing the display name to a tool that wants the short one gives a "service does not exist" error, which looks more serious than it is.

Several commands list services, and each shows a different slice. `tasklist /svc` maps processes to the services inside them, which matters because many services share one `svchost.exe`. `net start` prints the display names of running services only. PowerShell's own service cmdlets come later in the module.

Stopping and reconfiguring services is where security comes in. Turning off a security product needs admin rights, and Defender usually refuses even then because of tamper protection. On the other side, a service whose program path or configuration a normal user can change is a well-known privilege escalation path. Whatever program the service points to runs with the service's account the next time it starts. Defenders watch for new services being created and for changes to existing ones for the same reason.

The states and start types are worth knowing by name. A running service moves through "stop pending" to "stopped". Start types are automatic (at boot), manual (on demand) and disabled. Delayed automatic exists too.

| Job | Windows (PowerShell) | Linux (systemd) |
|---|---|---|
| List services with their program path | `Get-CimInstance Win32_Service \| Select-Object Name, State, PathName` | `systemctl list-units --type=service` |
| Restart one | `Restart-Service Spooler` | `systemctl restart cups` |
| Don't start at boot | `Set-Service Spooler -StartupType Disabled` | `systemctl disable cups` |

### Scheduled tasks (section 10)

A scheduled task is a job that the Task Scheduler service runs for you when a trigger fires. Admins use them for backups, updates and clean-up. Each task has three parts. The trigger says when it runs. The action says what program or script it starts. The principal says which account it runs as.

```mermaid
flowchart LR
    T["Trigger<br/>time, start-up, idle, event"] --> S["Task Scheduler"]
    S --> A["Action<br/>program or script"]
    P["Principal<br/>account it runs as"] --> A
```

`schtasks` is the command-line tool and `taskschd.msc` is the GUI. Tasks are organised in folders, much like files, so a task's full name includes its folder path. The verbose list view shows the program each task starts, the account it runs as, the next run time and the result of the last run, where 0 means success. That makes it a quick way to see what a host does on its own.

From the defending side, tasks that start scripts from folders any user can write to, or that appeared recently without a change request, deserve a closer look. Windows can log task creation in the Security log when auditing is enabled, and the Task Scheduler has its own operational log.

| Job | Windows | Linux |
|---|---|---|
| List jobs | `schtasks /query /fo LIST /v` | `crontab -l`, `systemctl list-timers` |
| Daily job at 02:00 | `schtasks /create /tn "Cleanup" /tr "C:\scripts\cleanup.bat" /sc daily /st 02:00` | `0 2 * * * /opt/scripts/cleanup.sh` in crontab |
| Run once now | `schtasks /run /tn "Cleanup"` | run the script directly |
| Remove | `schtasks /delete /tn "Cleanup" /f` | delete the crontab line |

### CMD and PowerShell compared (section 11)

This section starts the PowerShell half of the module. Both shells take commands, but CMD passes plain text from one command to the next, while PowerShell passes .NET objects. An object keeps its fields (properties) such as a file's size or a service's status, so you can filter and sort on them directly instead of cutting text by column.

```mermaid
flowchart LR
    subgraph CMD["CMD: text"]
        C1["dir"] -->|"lines of text"| C2["findstr"]
    end
    subgraph PS["PowerShell: objects"]
        P1["Get-ChildItem"] -->|"file objects"| P2["Where-Object Length -gt 1MB"]
        P2 --> P3["Select-Object Name, Length"]
    end
```

| | CMD | PowerShell |
|---|---|---|
| Data between commands | Text | .NET objects |
| Command names | Short tools such as `dir` and `sc` | Cmdlets named Verb-Noun, such as `Get-ChildItem` |
| Runs the other shell's commands | Needs `powershell <cmdlet>` | Most CMD commands work as they are |
| Scripts | `.bat` and `.cmd` files | `.ps1` scripts, functions and modules |
| History | Lost when the window closes | Session history plus a per-user history file |

PowerShell's help system is the `Get-Help` cmdlet. `Get-Help Get-ChildItem -Examples` shows only the examples, `-Full` shows everything, and `-Online` opens Microsoft's page in a browser. Windows ships with partial help, so a short help page usually means `Update-Help` hasn't been run yet. `Get-Command -Verb Get` or `Get-Command -Noun Service` finds cmdlets when you only remember part of a name.

Cmdlet names are not case-sensitive and Tab completes them. Most common cmdlets have aliases that match older habits, so `dir` and `ls` both run `Get-ChildItem` on Windows. `Get-Alias` lists them and `Set-Alias` adds one for the current window.

| Cmdlet | Familiar alias | Does |
|---|---|---|
| `Set-Location C:\Temp` | `cd` | Changes folder |
| `Get-ChildItem -Force` | `dir`, `ls` | Lists files, including hidden ones |
| `Get-Command -Noun Service` | `gcm` | Finds cmdlets by name part |
| `Get-History` | `h` | Shows this session's commands |
| `Clear-Host` | `cls` | Clears the screen |

The PSReadLine module, which handles typing in the PowerShell console, also saves every command to a history file in the user's profile. `(Get-PSReadLineOption).HistorySavePath` shows where it is. For a defender that file is a record of what was typed. It can also hold a password someone typed on the command line, which makes it worth checking on a host you are assessing. PSReadLine also gives the console shortcuts such as Ctrl+R to search history, Ctrl+L to clear the screen and Tab to cycle through completions.

My Linux lab couldn't run PowerShell for this section, so the examples above come from Microsoft's documentation and were not run by me.

### Cmdlets and modules (section 12)

A cmdlet is one small PowerShell command named Verb-Noun. A module is a package of cmdlets, functions and aliases that you load into a session, and it is how PowerShell gets new abilities. The simplest module is a single `.psm1` file of functions inside a folder with the same name. A `.psd1` manifest can sit next to it to describe the version, the author and what the module exports, and compiled modules ship as `.dll` files.

```mermaid
flowchart LR
    R["Online module repository"] -->|"install"| D["Module folder in a<br/>PSModulePath folder"]
    F["Module folder copied by hand"] -->|"Import-Module by path"| S
    D -->|"Import-Module, or auto-load<br/>on first use"| S["Loaded in this session"]
    S -->|"Get-Command -Module"| C["Its commands"]
```

PowerShell looks for installed modules in the folders listed in `$env:PSModulePath`: one for the current user, one for all users and one for the built-in modules. A module in one of those folders loads by itself the first time you call one of its commands. A module somewhere else, such as a folder on the Desktop, needs `Import-Module` with its path. `Get-Command -Module Name` then lists what it added, and `Remove-Module` unloads it again without deleting the files.

| Job | Command |
|---|---|
| Where PowerShell looks for modules | `$env:PSModulePath -split ';'` |
| Load a module from a folder | `Import-Module .\Tools\Tools.psd1` |
| List what it provides | `Get-Command -Module Tools` |
| Reload after editing it | `Import-Module Tools -Force` |
| Unload it | `Remove-Module Tools` |

Loading a script module counts as running a script, so the execution policy can block it. `Set-ExecutionPolicy Bypass -Scope Process` relaxes it for the open window only and needs no admin rights. Microsoft describes the execution policy as a guard against running scripts by accident, and any user can bypass it for their own session, so it does not stop an attacker.

Microsoft runs an online repository of community modules called the PowerShell Gallery. Its cmdlets can search it, install a module for the current user only, or save a module to a folder without installing it. Anyone can publish there, so it is worth checking the author and reading the code before installing, the same care you would take with any package manager.

The module also listed tools that admins and penetration testers use often, from Active Directory administration modules to collectors that map an Active Directory domain as a graph. On the defending side, PowerShell's script block and module logging record what was loaded and run, which is how such tools get noticed.

| PowerShell | Linux equivalent |
|---|---|
| Module | Package or library |
| Online module repository | Debian archive, PyPI |
| `$env:PSModulePath` | `$PATH`, `PYTHONPATH` |
| `Import-Module` | `source` in Bash, `import` in Python |

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Users and groups (section 13)

Windows keeps accounts in two places. Local accounts live in the machine's own SAM database and only work on that machine. Domain accounts live in the domain's central directory on the domain controllers and work on every machine that has joined the domain. Groups collect accounts so a permission is granted once to the group instead of to each person.

```mermaid
flowchart TB
    subgraph Host["One Windows host"]
        SAM["SAM: local accounts"] --> LG["Local groups<br/>Administrators, Users, Remote Desktop Users"]
    end
    subgraph Domain["Domain"]
        DC["Domain controllers<br/>central directory"] --> DU["Domain users"]
        DC --> DG["Domain groups"]
    end
    DG -->|"added to local groups<br/>when a host joins"| LG
    DU -->|"log on to joined hosts"| Host
```

| Group | Why it matters |
|---|---|
| Administrators | Full control of the machine, so its member list is the first thing to check |
| Remote Desktop Users | Can log on over RDP |
| Backup Operators | Can read any file for backups, which is a known route to more privilege |
| Remote Management Users | Can use WinRM without being an admin |

Each account also has a security identifier (SID). The built-in Administrator always ends in 500, and accounts people create start at 1000.

PowerShell has a built-in module for local accounts and a separate module for domain accounts, which comes with Microsoft's Remote Server Administration Tools. Both follow the Verb-Noun pattern, so creating, changing and removing work the same way.

| Job | Local | Domain |
|---|---|---|
| Create a user | `New-LocalUser -Name "lab01" -Password (Read-Host -AsSecureString)` | `New-ADUser -Name "Lab 01" -SamAccountName lab01 -AccountPassword (Read-Host -AsSecureString) -Enabled $true` |
| Change a field | `Set-LocalUser -Name "lab01" -Description "Test account"` | `Set-ADUser -Identity lab01 -Office "Bangkok"` |
| See group members | `Get-LocalGroupMember -Group "Administrators"` | `Get-ADGroupMember -Identity "Domain Admins"` |
| Add to a group | `Add-LocalGroupMember -Group "Remote Desktop Users" -Member "lab01"` | `Add-ADGroupMember -Identity "HelpDesk" -Members lab01` |

Two details catch people out. Passwords must be passed as a SecureString, so a plain text password is refused. Domain lookups by `-Identity` expect the logon name, while a search on a field such as the first name or email goes through `-Filter`, and fields outside the default set need `-Properties`.

From the security side, listing users and group members is one of the first things an attacker does on a new host (MITRE ATT&CK T1087), and creating an account is a common way to keep access (T1136). Windows logs both, for example event 4720 when a user is created and 4732 when someone is added to a local group.

| Windows | Linux equivalent |
|---|---|
| SAM database | `/etc/passwd` and `/etc/shadow` |
| `New-LocalUser` | `useradd -m` then `passwd` |
| `Get-LocalGroupMember` | `getent group sudo` |
| `Add-LocalGroupMember` | `usermod -aG sudo user` |

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Files and folders in PowerShell (section 14)

PowerShell calls files and folders items, and reaches them through providers. The same item cmdlets work on the file system, the registry (`HKLM:`), environment variables (`Env:`) and certificates (`Cert:`), which is why the names are generic, such as `Copy-Item` instead of a file-only copy command.

```mermaid
flowchart LR
    I["Item on disk"] -->|"Copy-Item, Move-Item, Rename-Item"| I2["Changed item"]
    I -->|"Set-Content overwrites<br/>Add-Content appends"| I
    I -->|"Remove-Item"| X["Gone, no Recycle Bin"]
    I -->|"Test-Path"| T["True or False"]
```

| Job | PowerShell | Bash habit |
|---|---|---|
| Make a folder | `mkdir C:\Lab\Reports` (a built-in function) | `mkdir -p` |
| Write a file, replacing it | `Set-Content C:\Lab\log.txt "start"` | `echo start > log.txt` |
| Append a line | `Add-Content C:\Lab\log.txt "done"` | `echo done >> log.txt` |
| Empty a file but keep it | `Clear-Content C:\Lab\log.txt` | `: > log.txt` |
| Copy a folder tree | `Copy-Item C:\Lab C:\Backup -Recurse` | `cp -r` |
| Rename | `Rename-Item log.txt old-log.txt` | `mv` |
| Delete a folder tree | `Remove-Item C:\Backup -Recurse -Force` | `rm -rf` |
| Check a path exists | `Test-Path C:\Lab\log.txt` | `[ -e log.txt ]` |
| Compare two lists | `Compare-Object $before $after` | `diff before.txt after.txt` |

Most of these have short aliases that match CMD and Linux habits (`copy`, `cp`, `ren`, `del`, `rm`), but the aliases only rename the cmdlet. Linux-style flags such as `rm -rf` still fail because the real parameters are `-Recurse` and `-Force`. Hidden files only appear in a folder listing with `-Force`, and `Compare-Object` prints nothing when both sides match, with `<=` and `=>` marking which side a line came from.

One more trap: Windows PowerShell 5.1 writes UTF-16 text by default when you redirect with `>`, so a file made on Windows can look broken in Linux tools. Passing `-Encoding utf8` avoids it.

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Finding and filtering (section 15)

Because PowerShell passes objects, searching means asking questions about an object's fields instead of matching text. Each object comes from a class, which works like a blueprint for that kind of thing. A service object carries data such as `Name`, `Status` and `StartType`, and it also has actions you can call on it, such as `.Stop()` or `.Refresh()`. `Select-Object -Property *` prints every field an object has, which is the quickest way to see what you can filter on.

```mermaid
flowchart LR
    G["Get-Process<br/>every process object"] --> W["Where-Object<br/>keep the ones that match"]
    W --> S["Select-Object<br/>keep some fields"]
    S --> O["Sort-Object<br/>order them"]
    O --> F["Format-Table<br/>display, always last"]
```

| Cmdlet | Job | Example |
|---|---|---|
| `Where-Object` | Keep objects that match | `Get-Process \| Where-Object { $_.WorkingSet -gt 200MB }` |
| `Select-Object` | Keep some fields, or the first few objects | `Get-Process \| Select-Object Name, Id -First 5` |
| `Sort-Object` | Order by a field | `Get-Process \| Sort-Object CPU -Descending` |
| `Group-Object` | Count per value | `Get-ChildItem \| Group-Object Extension` |
| `Select-String` | Search text inside files, like `grep` | `Select-String -Path *.log -Pattern 'error'` |

Inside a `Where-Object` block, `$_` stands for the object currently passing through. Short conditions can drop the braces: `Get-ScheduledTask | where State -eq 'Disabled'`.

| Operator | Means | Example |
|---|---|---|
| `-eq`, `-ne` | Equal, not equal (case-insensitive) | `Status -eq 'Running'` |
| `-gt`, `-lt` | Greater, less | `Length -gt 1MB` |
| `-like` | Wildcard match, needs `*` for partial matches | `Name -like '*backup*'` |
| `-match` | Regular expression | `Name -match '^web[0-9]+$'` |
| `-contains`, `-in` | A list holds a value | `'a','b' -contains 'a'` |

On a host you are assessing, the same pattern finds interesting files: list a user's folder and its subfolders, keep only some file types, hide the access-denied errors, then search inside the files with `Select-String`. Good places to look are a user's `AppData` folder, hidden folders in their profile that may hold SSH or VPN keys, the PowerShell history file from section 11, the clipboard (`Get-Clipboard`) and the scheduled tasks from section 10. The same filtering also shows which security products run, for example services whose display name mentions an antivirus product.

| Trap | Why |
|---|---|
| `Format-Table` in the middle breaks the next command | It outputs display data, not the original objects |
| `-like 'backup'` finds nothing | Without `*` it has to match the whole value |
| Hidden files are missing | Add `-Force` |
| `Select-String` misses text with dots or brackets | The pattern is a regex; add `-SimpleMatch` for plain text |

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Services in PowerShell (section 16)

Section 9 handled services with the CMD tool. PowerShell has its own set of cmdlets that all share the noun `Service`, so `Get-Command -Noun Service` lists the whole family: listing, starting, stopping, restarting, pausing, changing the startup type and creating a new service. Changing a service's state or configuration needs an elevated window.

```mermaid
flowchart LR
    L["List and filter services"] --> D{"What to change?"}
    D -->|"state"| S["start, stop, restart"]
    D -->|"configuration"| C["Set-Service -StartupType"]
    D -->|"another host"| R["PowerShell remoting over WinRM"]
```

A service has a short name and a longer display name, and the cmdlets accept either with `-Name` or `-DisplayName`. The service objects don't include the program path or the log-on account in Windows PowerShell 5.1, so `Get-CimInstance Win32_Service` is the better source when you need those two fields.

| Job | Example |
|---|---|
| Restart a service | `Restart-Service Spooler` |
| Stop it from starting at boot | `Set-Service -Name Spooler -StartupType Disabled` |
| Program path and account | `Get-CimInstance Win32_Service -Filter "Name='Spooler'" \| Select-Object Name, PathName, StartName` |
| Open a shell on another host | `Enter-PSSession -ComputerName SRV01`, then `Exit-PSSession` |

Running commands on other machines goes through PowerShell remoting, which uses WinRM on ports 5985 (HTTP) and 5986 (HTTPS). It needs WinRM enabled on the target, which Windows Server does by default, and an account in Administrators or Remote Management Users. The older `-ComputerName` parameter on some cmdlets used RPC instead and was dropped in PowerShell 7.

From the security side, tamper protection stops even an administrator from switching off Microsoft Defender's service, which is exactly what attackers try first (MITRE ATT&CK T1562.001). Installing a new service is a common way to keep access or gain SYSTEM rights (T1543.003), and Windows logs it as System event 7045. Remote commands over WinRM (T1021.006) show up in PowerShell script block logging on the target.

| PowerShell | systemd |
|---|---|
| `Restart-Service X` | `systemctl restart X` |
| `Set-Service X -StartupType Disabled` | `systemctl disable X` |
| `Enter-PSSession -ComputerName H` | `ssh H` |

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### The registry in PowerShell (section 17)

Module 6 introduced the registry through `regedit` and `reg.exe`. PowerShell reaches the same tree through its Registry provider, which mounts the machine hive as the `HKLM:` drive (plus one for the logged-on user's branch), so the item cmdlets from section 14 work on keys the way they work on folders. Any other root key is reachable through a provider path such as `Registry::HKEY_USERS`.

The part that tripped me up in reading is that keys and values are handled by different cmdlets. `Get-ChildItem` lists the subkeys under a key, and the settings themselves come from `Get-ItemProperty`, which treats each value as a property of the key.

```mermaid
flowchart LR
    A["New-Item: create a key"] --> B["New-ItemProperty: add a value"]
    B --> C["Get-ItemProperty: read it back"]
    C --> D["Set-ItemProperty: change it"]
    D --> E["Remove-ItemProperty or Remove-Item: clean up"]
```

| Job | Example (made-up key) |
|---|---|
| List what is under a key | `Get-ChildItem HKLM:\SOFTWARE\Microsoft` |
| Read one value | `Get-ItemPropertyValue 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -Name ProductName` |
| Create a key | `New-Item 'Registry::HKEY_CURRENT_USER\Software\DemoTool'` |
| Add a number value | `New-ItemProperty -Path 'Registry::HKEY_CURRENT_USER\Software\DemoTool' -Name Retries -Value 3 -PropertyType DWord` |
| Remove the key | `Remove-Item 'Registry::HKEY_CURRENT_USER\Software\DemoTool' -Recurse` |

A few things to watch. The drive name needs its colon, otherwise PowerShell looks for a folder of that name in the current directory. `New-ItemProperty` without `-PropertyType` stores a string even when the value is a number. `New-Item -Force` on a key that already exists replaces it and drops its values. Writing under the machine hive needs an elevated window. There is no undo, so `reg export` a key before you change it.

On the security side, the logon `Run` keys are the classic persistence spot (MITRE ATT&CK T1547.001), and admins sometimes leave auto logon passwords or saved session details in the registry, which is why searching it for credentials has its own technique ID (T1552.002). For defenders, Sysmon events 12 to 14 record registry changes.

Linux has no single registry. Machine settings live in text files under `/etc` and per user settings under `~/.config`, so the closest equivalent of a registry search is a recursive `grep` over those folders.

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### The Windows event log (section 18)

Windows writes what happens on a machine into event logs: the System log for Windows itself and its services, the Security log for audited actions such as logons, the Application log for installed programs, the Setup log for installation events, and Forwarded Events for logs collected from other hosts. Every event carries the same fields, including the log it went to, the time, an event ID that identifies the kind of event, the source that wrote it, a level from critical down to verbose, the user and the computer. The logs are `.evtx` files under `C:\Windows\System32\winevt\Logs`.

```mermaid
flowchart LR
    S["A service, app or the kernel"] -->|"writes an event"| L["System, Security, Application, Setup log"]
    L --> F[".evtx files"]
    L --> C["A central collector"]
    F --> Q["Event Viewer, wevtutil, Get-WinEvent"]
```

In PowerShell the tool is `Get-WinEvent`. The older `Get-EventLog` only reads the classic logs and is gone in PowerShell 7. The habit worth building is filtering with `-FilterHashtable`, which lets the event log service do the work, instead of pulling the whole log and piping it through `Where-Object`.

| Job | Example |
|---|---|
| List logs with their sizes | `Get-WinEvent -ListLog * \| Select-Object LogName, RecordCount` |
| Newest events in one log | `Get-WinEvent -LogName Application -MaxEvents 5` |
| Only errors in the last day | `Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddDays(-1)}` |
| New services installed | `Get-WinEvent -FilterHashtable @{LogName='System'; ID=7045}` |
| See the full message | add `\| Format-List TimeCreated, Id, Message` |

Reading the Security log needs an elevated window or membership in the Event Log Readers group. When nothing matches, `Get-WinEvent` raises an error rather than returning an empty result, so scripts add `-ErrorAction SilentlyContinue`. A failed logon event is stored at the Information level, because the failure is marked as an audit keyword and the level stays the same.

For defenders, a handful of IDs cover a lot of ground: 4624 and 4625 for logons, 4688 for new processes, 4720 for new accounts, 7045 for new services, 4104 for PowerShell script blocks and 1102 for a cleared Security log. Clearing logs to hide activity is MITRE ATT&CK T1070.001, and the clear itself is logged. On Linux, `journalctl` with `-u`, `-p` and `--since` does the same filtering on the systemd journal.

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Networking from the command line (section 19)

A Windows network runs on a familiar set of protocols, and knowing their ports is most of what you need to read a scan of a Windows host.

| Protocol | Used for | Port |
|---|---|---|
| SMB | File and printer sharing, authentication between hosts | TCP 445 |
| NetBIOS name service | Old fallback name lookup | UDP 137 |
| LLMNR | Fallback name lookup on the local link | UDP 5355 |
| DNS | Names to addresses | 53 |
| LDAP | Querying a directory such as Active Directory | 389, 636 |
| Kerberos | Ticket based domain authentication | 88 |
| HTTP and HTTPS | Web traffic | 80, 443 |
| WinRM | Remote management and PowerShell remoting | 5985, 5986 |
| RDP | Remote desktop | 3389 |
| SSH | Encrypted shell and file transfer | 22 |

The two fallback lookups are the part attackers care about. When DNS can't resolve a name, Windows asks the whole local network, and any machine can answer. A tool that answers first receives the client's NTLM authentication, which can then be cracked or relayed (MITRE ATT&CK T1557.001). Turning off LLMNR and NetBIOS over TCP/IP by Group Policy closes that gap.

```mermaid
flowchart TD
    C["Client looks up a name"] --> D{"DNS answers?"}
    D -->|"yes"| OK["Connects to the real host"]
    D -->|"no"| B["Asks the local network by multicast or broadcast"]
    B --> R["Any host can reply, including an attacker"]
```

PowerShell's networking cmdlets come from the `NetTCPIP` and `NetAdapter` modules and replace the older `ipconfig`, `arp`, `route` and `netsh` tools. They share nouns such as `NetAdapter`, `NetIPInterface`, `NetRoute` and `NetNeighbor`, so `Get-Command -Module NetTCPIP` is a quick way to see them all.

| Job | Example |
|---|---|
| Adapter status and MAC | `Get-NetAdapter` |
| Address, gateway and DNS in one view | `Get-NetIPConfiguration` |
| ARP cache | `Get-NetNeighbor -AddressFamily IPv4` |
| Route table | `Get-NetRoute -AddressFamily IPv4` |
| Test one TCP port | `Test-NetConnection 203.0.113.10 -Port 445` |
| Listening ports | `Get-NetTCPConnection -State Listen` |
| Bounce an adapter | `Restart-NetAdapter -Name Ethernet0` |

Changing an address follows a set order: turn DHCP off with `Set-NetIPInterface`, add the static address with `New-NetIPAddress`, then set DNS with `Set-DnsClientServerAddress`. Doing this on the adapter you are connected through cuts your own session. `Test-NetConnection` can report a failed ping while the port test succeeds, since many hosts block ICMP.

For remote management, PowerShell remoting runs over WinRM. Once it is set up on the target, `Test-WSMan` confirms the listener, and `Enter-PSSession` opens a remote prompt. Outside a domain, or when connecting by IP address, authentication falls back to NTLM and the client has to list the target in its `TrustedHosts` setting. Windows can also run an OpenSSH server as an optional feature.

| PowerShell | Linux |
|---|---|
| `Get-NetNeighbor` | `ip neigh` |
| `Get-NetRoute` | `ip route` |
| `Test-NetConnection host -Port 22` | `nc -zv host 22` |
| `Get-NetTCPConnection -State Listen` | `ss -tlnp` |

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Scripts and modules (section 21)

A `.ps1` script runs top to bottom when you call it. Once a few functions are worth keeping, they go into a script module (`.psm1`) with a manifest (`.psd1`) that records the version, the author and which functions the module makes public. The module lives in a folder with the same name inside one of the `PSModulePath` folders, so `Import-Module` and auto-loading can find it.

```mermaid
flowchart TD
    A["Folder named after the module, in a PSModulePath folder"] --> B["Manifest: New-ModuleManifest"]
    B --> C["Script module: functions with comment-based help"]
    C --> D["Export-ModuleMember: choose what is public"]
    D --> E["Import-Module, then Get-Help on the function"]
```

A small example of my own, a module called `DiskTools` with one function:

```powershell
function Get-DiskReport {
    <#
    .SYNOPSIS
    Lists fixed drives with free space in GB.
    .EXAMPLE
    Get-DiskReport | Where-Object FreeGB -lt 10
    #>
    [CmdletBinding()]
    param()
    Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" | ForEach-Object {
        [PSCustomObject]@{ Drive = $_.DeviceID; FreeGB = [math]::Round($_.FreeSpace / 1GB, 1) }
    }
}
Export-ModuleMember -Function Get-DiskReport
```

The manifest's `RootModule` has to name the `.psm1`, otherwise the module imports without any functions. Help written as a comment block inside the function shows up in `Get-Help`. After editing the module, `Import-Module -Force` reloads it, because PowerShell keeps the old copy in the session. Functions should return objects so the caller can filter and sort them, which `Write-Host` output does not allow.

For automation, a script can run on a schedule through `Register-ScheduledTask`, across many machines with remoting, and `Start-Transcript` keeps a record of what ran. The same features matter for security: a scheduled script that a normal user can edit but SYSTEM runs is a path to higher privileges, and a module folder a normal user can write to lets them replace code that others import. Script block logging and signed scripts under an `AllSigned` policy are the usual defences.

In Bash terms, a module is close to a file of functions loaded with `source`, and a scheduled task is close to a cron job.

These examples come from Microsoft's documentation; my Linux lab couldn't run PowerShell.

### Skills assessment (section 22)

The module ends with a series of tasks that build on each other, so one wrong answer stops you from going further. Most of the earlier sections come back: reading files and hidden files, searching folder trees, counting users, reading the registry, querying Active Directory, sorting command output and reading the event log. Some tasks sit on a second machine that you can only reach from inside the first one. Windows ships its own `ssh.exe`, so you can connect onward straight from the first host's shell.

```mermaid
flowchart LR
    A["My attack box"] -->|"ssh"| B["First Windows host"]
    B -->|"ssh again, from inside"| C["Internal server"]
    C --> D{"hostname shows the right machine?"}
    D -->|"no"| B
    D -->|"yes"| E["Start working"]
```

What I took from it:

| Lesson | Why it matters |
|---|---|
| Run `hostname` after every hop | I once ran a correct query on the wrong machine. The output looked fine, but it described a different host |
| Read event timelines, not only totals | An account with the most failed logons (event 4625) overall isn't always the one under attack. Password guessing shows up as one account failing dozens of times within a few minutes |
| Look at what a module exports | `Get-Module` lists what is loaded, and the `ExportedCommands` property shows the functions it adds. `(Get-Command <name>).Definition` lets you read a function's code before you run it |
| Search Active Directory by property | `Get-ADUser -Filter "Department -eq 'Sales'"` finds users when you only know one of their attributes |
| Use the registry when a tool is blocked | A low-privilege user may be refused by `systeminfo`, but much of the same information can be read from the registry or WMI |

### Where to go next (section 23)

The last section is a reading list with no questions. The skills in this module are everyday work for a junior pentester or sysadmin, and they only become automatic with practice on real Windows machines. These are the resources it points to, plus how I plan to use them:

| Resource | Why I'd use it |
|---|---|
| Two more HTB Academy modules: Setting Up, and Introduction to Active Directory | Building my own Windows hosts, and learning AD, which shows up in nearly every company network |
| The Intro to Red Team track and Starting Point on the main HTB platform | Guided Windows practice on lab machines |
| Retired boxes Blue, Return and Support | Each one links back to this module: an unpatched SMB service, abusing a service from a privileged group, and enumerating Active Directory |
| IppSec's video index | Searchable by tool or technique, not only by box name |
| Talks on attackers' use of PowerShell, and the UnderTheWire wargame | Seeing the attacker side and practising PowerShell in a game |
| Blogs: 0xdf, Microsoft Learn, Black Hills Information Security, SANS | Write-ups and longer explanations of CMD and PowerShell |

My plan is to keep going through the CJCA path in order and pick up Blue on a free weekend, since it builds on the SMB material from module 6. Return and Support make more sense after the Metasploit and enumeration modules. The event log hunting from the assessment comes back in the path's Windows Event Logs module.

## How it connects

| Track | Link |
|---|---|
| CJCA module 6 | Windows Fundamentals introduced CMD, PowerShell, cmdlets, aliases and the execution policy; this module goes deeper into both shells |
| CJCA module 5 | The Bash scripting habits (variables, loops, conditions) carry over to batch files and PowerShell scripts |

[Back to the module list](../README.md)
