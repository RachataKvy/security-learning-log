# Module 7: Introduction to Windows Command Line

| Status | Area | Updated |
|---|---|---|
| In progress, 2 of 23 sections | Foundations | 2026-12-15 |

## Sections

How CMD and PowerShell differ, and connecting to Windows targets over SSH; Command Prompt basics: opening it, the prompt, internal and external commands, help and history.

## Key concepts (my words)

### CMD and PowerShell, and reaching the targets (section 1)

Windows ships two shells. CMD (`cmd.exe`) comes from the MS-DOS line and handles batch commands. PowerShell arrived in 2006 and is built on .NET. Its commands pass objects to each other, it has cmdlets and aliases, it has a scripting editor, and version 7 (`pwsh`) also runs on Linux. From PowerShell you can type most CMD-style commands directly. Going the other way, CMD needs the cmdlet wrapped in `powershell`, as in `powershell Get-Service`.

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

There are two kinds of commands, and the error message for a typo names both: "not recognized as an internal or external command". Internal commands such as `dir`, `cd`, `echo` and `cls` are built into `cmd.exe`. External ones such as `ipconfig`, `whoami` and `ping` are separate programs that CMD finds through the `PATH` variable. That split also explains the help system. `help` lists only the internal commands, so `help ipconfig` gets nowhere, while `ipconfig /?` works for any program.

| Key or command | Does |
|---|---|
| Up and down arrows | Step through earlier commands |
| F7 | Show this window's command history as a list |
| `doskey /history` | Print the same history |
| Tab | Complete a file or folder name |
| Ctrl+C | Stop the running command |
| `cls` | Clear the screen |

CMD's history lasts only as long as the window, unlike PowerShell, which keeps a history file on disk.

From outside the module: an old recovery trick, also used by attackers, swaps the Sticky Keys or Ease of Access program for a copy of CMD while Windows is offline. Pressing Shift five times at the logon screen then opens a command prompt running as SYSTEM, with no password (MITRE ATT&CK T1546.008). Full-disk encryption such as BitLocker blocks it, because the offline disk can't be edited.

## How it connects

| Track | Link |
|---|---|
| CJCA module 6 | Windows Fundamentals introduced CMD, PowerShell, cmdlets, aliases and the execution policy; this module goes deeper into both shells |
| CJCA module 5 | The Bash scripting habits (variables, loops, conditions) carry over to batch files and PowerShell scripts |

[Back to the module list](../README.md)
