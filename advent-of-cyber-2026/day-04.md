# Day 4: Linux command line basics

| Date | Skill area | Tools |
|---|---|---|
| Done by 2026-12-10 | Linux | Terminal |

## What it covered

Basic Linux commands for finding out about a machine: what it runs, how long it has been on, how much memory and disk it has, and whether a service is working.

## Commands I picked up

| Command | What it shows |
|---|---|
| `uptime -p` | How long the machine has been running, in plain words such as `up 3 hours, 12 minutes` |
| `lsb_release -a` | Which Linux distribution and version this is, with its codename |
| `free -h` | Memory (RAM) used and free, in human-readable units like `Gi` and `Mi` |
| `df -h` | Disk space used and free on each mounted drive, also human-readable |
| `systemctl status <service>` | Whether a service is running, whether it starts at boot, and its latest log lines |

`uptime -p` and `lsb_release -a` were the two I found most interesting, because they answer "how long has this box been up?" and "what am I logged into?" in one line each. The `-h` flag on `free` and `df` saves converting bytes in my head.

## Pipes and less

```mermaid
flowchart LR
    A["systemctl status ssh (long output)"] -- "pipe" --> B["less: scroll one screen at a time"]
```

The pipe `|` sends the output of one command into the next one instead of to the screen. Piping a long output into `less` lets me scroll through it and quit with `q`, instead of watching it fly past:

```bash
systemctl status ssh | less
```

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Linux Fundamentals (the module I'm working through now) |
| ISC2 CC | Security operations (knowing what runs on a system) |

[Back to the day list](README.md)
