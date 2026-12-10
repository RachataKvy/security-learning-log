# Module 4: Linux Fundamentals

| Status | Area | Updated |
|---|---|---|
| In progress, 10 of 30 sections | Foundations | 2026-12-10 |

## Sections so far

Linux structure (history, philosophy, components, architecture, file system hierarchy), distributions, the shell and its prompt, getting help with `man`, system information, navigation, working with files and directories, editing files, and finding files.

## Key concepts (my words)

### How Linux is layered

```mermaid
flowchart TB
    U["Me, typing commands"] --> S["Shell<br/>(bash, zsh...)"]
    S --> A["System utilities and apps<br/>(ls, find, vim...)"]
    A --> K["Kernel<br/>manages memory, processes and files"]
    S --> K
    K --> H["Hardware<br/>CPU, RAM, disk, network"]
```

### Where things live

Everything hangs off `/`, and knowing which folder holds what is half of finding anything.

| Folder | Holds |
|---|---|
| `/etc` | Configuration, including the list of users |
| `/var` | Data that changes: mailboxes, logs, caches |
| `/home` | One folder per user |
| `/bin`, `/usr/bin` | Programs |
| `/tmp` | Temporary files that anyone can write |
| `/root` | The root user's home |

### One user, one line

Each account is a line in `/etc/passwd` with seven fields separated by colons:

```text
alice:x:1001:1001:Alice:/home/alice:/bin/bash
```

| Field | Meaning |
|---|---|
| `alice` | Username |
| `x` | The password hash is kept in `/etc/shadow` instead |
| `1001` / `1001` | User ID and group ID |
| `Alice` | Comment, often the full name |
| `/home/alice` | Home folder |
| `/bin/bash` | The shell the user gets at login |

### Three ways to find a file

| Tool | How it searches | Best for |
|---|---|---|
| `which` | Only the folders in `$PATH` | The full path of a program |
| `find` | Walks the real file system | Exact filters on type, name, date, size and owner |
| `locate` | A prebuilt index of file names | Fast lookups, though new files can be missing until the index is rebuilt |

`find` has a lot of options, but they combine nicely. A few I now reach for:

| Option | Filters by |
|---|---|
| `-type f` / `-type d` | Files or folders |
| `-name "*.log"` | Name pattern |
| `-newermt 2024-01-01` | Changed after a date |
| `-size +1M` | Bigger than a size (`-` for smaller) |
| `2>/dev/null` | Hides the "Permission denied" noise (a shell redirect, not a `find` option) |

### vim

My first time in vim. It has modes, which is what makes it feel strange at the start.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Insert: i or A
    Insert --> Normal: Esc
    Normal --> Command: colon
    Command --> Normal: Enter
```

I worked through the first two chapters of `vimtutor` (moving, deleting, inserting, undo). It's slow for now, but I can see how it gets fast.

### Small things that were new to me

- `ls -i` prints a file's inode number, the ID of the record that stores its details.
- `man` and `--help` answer most "how do I..." questions before a web search does.

## How it connects

| Track | Link |
|---|---|
| Later CJCA modules | Bash scripting next; Footprinting and Nmap use these commands constantly |
| ISC2 CC | Access control: users, IDs, root vs normal accounts |
| Home lab | Every container in my Proxmox lab runs Linux |

[Back to the module list](../README.md)
