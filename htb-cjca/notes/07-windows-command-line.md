# Module 7: Introduction to Windows Command Line

| Status | Area | Updated |
|---|---|---|
| In progress, 1 of 23 sections | Foundations | 2026-12-14 |

## Sections

How CMD and PowerShell differ, and connecting to Windows targets over SSH.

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

## How it connects

| Track | Link |
|---|---|
| CJCA module 6 | Windows Fundamentals introduced CMD, PowerShell, cmdlets, aliases and the execution policy; this module goes deeper into both shells |
| CJCA module 5 | The Bash scripting habits (variables, loops, conditions) carry over to batch files and PowerShell scripts |

[Back to the module list](../README.md)
