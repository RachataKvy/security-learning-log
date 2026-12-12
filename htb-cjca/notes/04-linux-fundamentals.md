# Module 4: Linux Fundamentals

| Status | Area | Updated |
|---|---|---|
| Done, all 30 sections | Foundations | 2026-12-12 |

## Sections

Linux structure (history, philosophy, components, architecture, file system hierarchy), distributions, the shell and its prompt, getting help with `man`, system information, navigation, working with files and directories, editing files, finding files, file descriptors with redirection and pipes, filtering text with `grep`, `cut`, `tr`, `awk`, `sed` and friends, regular expressions, file permissions, user and package management, services and processes, scheduling tasks, network services, working with web services, backups with rsync, file systems, mounting and swap, containers with Docker and LXC, network configuration and hardening with SELinux, AppArmor and TCP Wrappers, remote desktop protocols (X11, XDMCP, VNC, RDP), hardening a Linux system, firewalls with iptables, system logs, how Solaris differs from Linux, and shell shortcuts.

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

### Three streams and where they go

Every command has three data streams, and each has a number, its file descriptor:

| Number | Stream | Carries | Goes to by default |
|---|---|---|---|
| 0 | stdin | Input | Comes from the keyboard |
| 1 | stdout | Normal output | The screen |
| 2 | stderr | Output about errors | The screen |

```mermaid
flowchart LR
    IN["Keyboard, or a file"] -- "0 stdin" --> C["Command"]
    C -- "1 stdout" --> OUT["Screen, or a file"]
    C -- "2 stderr" --> ERR["Screen, a file, or /dev/null"]
```

Redirection points a stream somewhere else:

| Syntax | Does |
|---|---|
| `< file` | Feed a file in as stdin |
| `> file` | Send stdout to a file, replacing what was there |
| `>> file` | Send stdout to a file, adding to the end |
| `2> file` | Send stderr to a file |
| `2>/dev/null` | Throw the errors away |
| `> out.txt 2> err.txt` | Results and errors into separate files |

### Pipes, grep and counting

A pipe `|` hands one command's stdout to the next command as its stdin. Two tools I now chain all the time:

| Tool | Does | Example |
|---|---|---|
| `grep` | Keeps only lines that match a pattern; `^` means "starts with" | `grep "^root" /etc/passwd` |
| `wc -l` | Counts lines | `ls /etc \| wc -l` counts the entries in `/etc` |

```mermaid
flowchart LR
    A["command<br/>(prints a list)"] -- "pipe" --> B["grep<br/>(keeps matching lines)"] -- "pipe" --> C["wc -l<br/>(counts them)"] --> N["one number"]
```

The lesson I'll remember: before counting a command's output, look at what it prints. Many tools add header lines or list items in states I don't want, and a raw line count includes them. Filter with `grep` first, then count.

### Filtering text

Each of these tools does one small job, and pipes chain them into something useful.

| Tool | Job | Example |
|---|---|---|
| `more`, `less` | Page through long output (`less` can scroll back and search with `/`) | `less /etc/passwd` |
| `head`, `tail` | First or last lines (10 by default) | `tail -n 5 /var/log/syslog` |
| `sort` | Sort lines (`-n` numeric, `-r` reverse) | `sort names.txt` |
| `grep` | Keep matching lines; `-v` keeps the lines that don't match | `grep -v nologin /etc/passwd` |
| `cut` | Pick fields, given a separator | `cut -d":" -f1 /etc/passwd` |
| `tr` | Swap one character for another | `tr ":" ","` |
| `column -t` | Line output up as a table | `... \| column -t` |
| `awk` | Work with fields; `$NF` is the last one | `awk -F":" '{print $1, $NF}' /etc/passwd` |
| `sed` | Find and replace in a stream | `sed 's/old/new/g'` |
| `wc` | Count lines (`-l`), words (`-w`) or bytes (`-c`) | `... \| wc -l` |

Using the `alice` line from above, a typical chain:

```mermaid
flowchart LR
    F["/etc/passwd"] --> G["grep -v nologin<br/>drop service accounts"]
    G --> C["cut -d':' -f1,7<br/>keep name and shell"]
    C --> T["tr ':' ','"]
    T --> O["alice,/bin/bash"]
```

```text
$ grep -v nologin /etc/passwd | cut -d":" -f1,7 | tr ":" ","
alice,/bin/bash
```

Two things I picked up: filter with `grep` before `cut`, while the whole line is still there to match against; and `sed` matches text rather than whole words, so replacing `bin` also changes `sbin`.

### Regular expressions

A regular expression describes text with a pattern instead of spelling it out. `grep -E` uses the extended form, where `|`, `()`, `{}` and `+` work without backslashes.

| Pattern | Means | Example |
|---|---|---|
| `^` / `$` | Start / end of the line | `grep -E "^#"` finds comment lines |
| `[0-9]`, `[a-z]` | Any one character from a set | `[0-9]{1,3}` = one to three digits |
| `{n,m}` | Repeat the thing before n to m times | `a{2}` = `aa` |
| `(...)` | Group part of a pattern | `(ab)+` = `ab`, `abab`... |
| `a\|b` | OR: either one | `grep -E "(root\|admin)"` |
| `a.*b` | AND, in order: `a`, then anything, then `b` | `grep -E "^Password.*yes"` |
| `\b` | Word boundary | `\bPermit` = a word that starts with Permit |

A config file is the natural place to practise this. To see only the settings that are switched on, drop comment lines and empty lines:

```text
$ grep -v "^#" /etc/ssh/sshd_config | grep -v "^$"
```

Things that caught me out: `grep -v "#"` still keeps blank lines, and `grep "Key"` also matches `HostKey`, while `grep -w "Key"` only matches `Key` as a word on its own.

### File permissions

`ls -l` shows who may do what, in three groups of three letters: owner, group, everyone else.

```text
-rwxr-xr--  1  alice  staff  8  Dec 11 13:17  run.sh
 owner rwx | group r-x | others r--
```

| Letter | Number | On a file | On a folder |
|---|---|---|---|
| `r` | 4 | Read it | List the names inside |
| `w` | 2 | Change it | Create, delete and rename inside |
| `x` | 1 | Run it | Enter it with `cd` and reach the files |

`chmod` changes them with letters (`chmod a+r run.sh`, `chmod u-x run.sh`) or numbers, adding up 4, 2 and 1 for each group: `chmod 754 run.sh` = `rwx r-x r--`. `chown alice:staff run.sh` changes the owner and group.

Three special bits sit in front of the normal ones:

| Bit | Number | Looks like | Effect |
|---|---|---|---|
| SUID | 4 | `-rwsr-xr-x` | The program runs with its **owner's** rights (`passwd` runs as root so it can update the password file) |
| SGID | 2 | `-rwxr-sr-x` | Runs with the file's group rights; on a folder, new files take the folder's group |
| Sticky | 1 | `drwxrwxrwt` | In a shared folder like `/tmp`, only a file's owner can delete it |

A capital `S` or `T` means the bit is set but the `x` under it isn't.

From the security side, SUID programs owned by root matter most. If one of them can be made to start a shell or write files, any user can become root, so `find / -perm -4000 -type f 2>/dev/null` is one of the first checks for privilege escalation.

### Users and `/etc/shadow`

`sudo` runs one command as root and asks for **your** password (you must be allowed in the sudoers list). `su` switches to another user's whole shell and asks for **their** password. Accounts are managed with `useradd -m -s /bin/bash`, `passwd`, `usermod -aG <group>` (the `-a` matters: without it the user loses every other group), `userdel -r`, `addgroup` and `delgroup`.

Password hashes live in `/etc/shadow`, which only root can read, unlike `/etc/passwd`. The second field is the hash, and its prefix names the algorithm:

| Prefix | Algorithm |
|---|---|
| `$y$` | yescrypt, today's Debian and Ubuntu default |
| `$6$` | SHA-512 crypt |
| `$1$` | MD5 crypt, old and weak |
| `*` or `!` | No password login; `!` in front of a hash = locked account |

### Packages

| Tool | What it does |
|---|---|
| `dpkg` | Installs one `.deb` file, but doesn't fetch what it depends on |
| `apt` | Downloads from signed repositories and resolves dependencies, then hands the files to `dpkg` |
| `snap`, `pip`, `gem` | App bundles, Python packages, Ruby packages |
| `git clone` | Copies a project (often a tool or wordlist) from a repository |

Seeing `dpkg -i` stop with "dependency problems" and `apt install -f` fix it showed me the difference between the two levels better than any definition.

### Services, processes and jobs

A service (daemon) is a program that runs in the background, managed by `systemd`, which is always process 1.

| Want to | Command |
|---|---|
| Start, stop, restart | `systemctl start\|stop\|restart ssh` |
| See status and recent logs | `systemctl status ssh`, `journalctl -u ssh` |
| Start at boot or not | `systemctl enable\|disable ssh` (add `--now` to also start or stop it now) |
| Find processes | `ps aux \| grep ssh`; `ps -o pid,ppid,cmd` shows each process's parent |

`kill` sends a signal: 15 (SIGTERM, the default) asks a program to finish and clean up; 9 (SIGKILL) ends it at once and can't be ignored. `Ctrl+C` sends 2 (SIGINT), `Ctrl+Z` pauses a job, `bg` and `fg` move it between background and foreground, and `cmd &` starts it in the background.

| Separator | Next command runs |
|---|---|
| `;` | Always |
| `&&` | Only if the last one succeeded |
| `\|\|` | Only if the last one failed |

### Scheduling tasks

Two ways to run something on a schedule:

**systemd timers** need two files with the same name: `name.timer` says when (`OnBootSec=3min`, `OnUnitActiveSec=1h`, or a clock time with `OnCalendar=`), and `name.service` says what (`ExecStart=/path/to/script.sh`). Then `systemctl daemon-reload` and `systemctl enable --now name.timer`. `systemctl list-timers` shows when each one runs next, and every run is logged in `journalctl -u name`.

**cron** is one line per job, five time fields and a command, edited with `crontab -e`:

```text
minute  hour  day-of-month  month  day-of-week   command
0       */6   *             *      *             /opt/update.sh     → every 6 hours
0       0     *             *      0             /opt/backup.sh     → midnight every Sunday
```

| | systemd timer | cron |
|---|---|---|
| Setup | Two files and a reload | One line |
| Logs | Automatic, in the journal | Only that it ran, unless you redirect output |
| Missed while powered off | Can catch up (`Persistent=true`) | Skipped |
| "10 minutes after boot" | Yes | Only `@reboot` |

From the security side, scheduled jobs that run as root are worth checking on any box: if one runs a script that a normal user can edit, that user can get root.

### Network services

| Service | Port | What it does | Config I now know |
|---|---|---|---|
| SSH | 22 | Encrypted remote login | `/etc/ssh/sshd_config`; keys in `~/.ssh/authorized_keys` |
| NFS | 2049 | Shares a folder that clients mount like a local disk | `/etc/exports` (`ro`/`rw`, `root_squash`) |
| Apache | 80 / 443 | Web server | `/var/www/html`, `/etc/apache2/ports.conf` |
| `python3 -m http.server` | 8000 by default | One-command web server for the current folder | `--directory`, `--bind` |
| OpenVPN | 1194 | Encrypted tunnel into another network (`tun0`) | `.ovpn` client files, `/etc/openvpn/` |

Things that stuck with me:

- SSH with a key: `ssh-keygen`, put the `.pub` into the server's `authorized_keys`, and the private key must be `600` or SSH refuses to use it.
- NFS option `no_root_squash` lets a client's root stay root on the share, which is why it's a classic misconfiguration to look for. `showmount -e <host>` lists what a server shares.
- `curl -I` on a web server often shows its software and version in the `Server:` header, free information for anyone scanning it.
- `ssh` reads standard input, so in a script it can swallow the lines meant for later commands; `ssh -n` stops that.

### curl vs wget, and one-line web servers

| | `curl` | `wget` |
|---|---|---|
| By default | Prints the response on screen | Saves it to a file |
| Headers only | `-I` | `-S --spider` |
| Whole request and reply | `-v` | `-d` |
| Strength | Testing web apps and APIs (any method, custom headers) | Downloading, resuming (`-c`), whole sites (`-r`) |

`curl -s -o /dev/null -w "%{http_code}\n" URL` prints just the status code, a handy one-line health check.

Three ways to serve the current folder over HTTP without installing a full web server:

| Command | Note |
|---|---|
| `python3 -m http.server 8000` | Built into Python |
| `php -S 127.0.0.1:8080` | Also runs `.php` files; listens only where you tell it |
| `http-server -p 8080` (after `npm install -g http-server`) | Node.js; listens on every interface by default |

All three are for testing and moving files around in a lab, not for running a real website.

### Backups with rsync

`rsync -av SOURCE user@backup-server:/path/` copies a folder to another machine over SSH, and later runs send only what changed. Swap source and destination to restore.

| Option | Does |
|---|---|
| `-a` | Keeps permissions, owners, timestamps (archive mode) |
| `-z` | Compresses during the transfer |
| `--delete` | Removes files from the backup that are gone from the source |
| `--backup --backup-dir=DIR` | Moves replaced or deleted files into `DIR` instead of losing them |
| `-n` | Dry run: shows what would happen |
| `-c` | Compares by checksum instead of size and time |

`rsync -av folder dest/` copies the folder itself; `rsync -av folder/ dest/` copies only what's inside it.

To automate it: an SSH key (`ssh-keygen`, then `ssh-copy-id` once) so no password is needed, a small script that runs rsync and logs the result, and a cron line such as `0 * * * * /path/to/backup.sh`.

What I learned by testing it: by default rsync treats a file as unchanged if its size and modification time match, so an edit that keeps both the same can be skipped. A backup is only proven by restoring from it.

### File systems, mounting and swap

| File system | In one line |
|---|---|
| ext2 / ext3 / ext4 | The Linux family; ext3 added a journal for crash recovery, ext4 is today's usual default |
| Btrfs | Snapshots and checksums on data |
| XFS | Big files and disks; grows but can't shrink |
| NTFS | Windows' file system, readable and writable from Linux |

Every file has an **inode** holding its owner, permissions, size and where its data is; the name lives in the folder. A **hard link** is a second name for the same inode, so the data survives if the first name is deleted. A **symbolic link** only stores a path, so it breaks when the target goes away. I checked both with `ls -li`.

Partitions get a file system with `mkfs`, are attached to a folder with `mount`, and listed with `df -hT`, `findmnt` or `lsblk`. `/etc/fstab` mounts them at boot (best by `UUID=`), and `mount -a` tests a new line before a reboot does. `umount` refuses with "target is busy" while anything, even my own shell, is inside the folder.

**Swap** is disk space used when RAM runs out: `mkswap` then `swapon` for a partition or a `600`-permission file. Hibernation needs swap at least as large as RAM.

### Containers: Docker and LXC

A container is an app plus everything it needs, isolated from the rest of the system but sharing the host's kernel. That makes it far lighter than a virtual machine, which boots its own kernel. Two kernel features do the isolating: **namespaces** give the container its own view of processes, network and hostname, and **cgroups** cap how much CPU and memory it can use.

```mermaid
flowchart LR
    DF["Dockerfile"] -->|"docker build"| IMG["Image"]
    HUB["Docker Hub"] -->|"docker pull"| IMG
    IMG -->|"docker run"| C1["Container"]
    IMG -->|"docker run"| C2["Container"]
```

| | Docker | LXC |
|---|---|---|
| Runs | One application per container | A whole small Linux system with its own init |
| Built from | A Dockerfile, as a layered image | A template, as a root file system folder |
| Commands | `docker build`, `run`, `ps`, `exec`, `stop`, `rm` | `lxc-create`, `lxc-start`, `lxc-attach`, `lxc-stop`, `lxc-destroy` |
| Where I've met it | Colima on my Mac | Every "CT" in my Proxmox home lab |

I built a small Apache image and ran it with `-p 8081:80`. Inside, `ps` showed Apache's launcher as PID 1 and nothing from the host, which is the PID namespace at work. In LXC, PID 1 was a real `init` with a logger and a login terminal.

Two things I hit while testing:

- `docker stop` left the container with exit code 137 (128 + 9, SIGKILL). Docker sends SIGTERM first and kills after 10 seconds if PID 1 doesn't exit; a shell script as PID 1 most likely didn't pass the signal on.
- LXC refused to start until it could load the AppArmor profile it generates for each container, which tied straight into the next section.

| Container risk | What helps |
|---|---|
| One container uses all the CPU or RAM | cgroup limits |
| Root in a privileged container is root on the host | Unprivileged containers (user namespaces) |
| Membership of the `docker` group | Treat it like `sudo`: it can mount the host's whole disk |

### Network configuration and hardening

`ip` replaces the older `ifconfig` and `route`:

| Task | Command |
|---|---|
| Show addresses | `ip -br addr` |
| Bring an interface up or down | `ip link set eth0 up` |
| Add an address | `ip addr add 203.0.113.20/24 dev eth0` |
| Default gateway | `ip route add default via 203.0.113.1` |

Those changes disappear at reboot. On Debian a static address goes in `/etc/network/interfaces`; Ubuntu uses netplan. DNS servers end up in `/etc/resolv.conf`.

| Access control model | Who decides | Linux example |
|---|---|---|
| DAC (discretionary) | The file's owner | `chmod`, `chown` |
| MAC (mandatory) | A system policy that even root's processes follow | SELinux, AppArmor |
| RBAC (role based) | The user's role | Groups and `sudo` rules |

For troubleshooting I worked down the stack: `ip addr` and `ip route` (do I have an address and a gateway), `ping`, `traceroute`, `nslookup`, then `ss -tulnp` on the server and `nmap` from outside, and `tcpdump` to see the traffic itself. Watching one `curl` request in `tcpdump` showed the SYN, SYN-ACK, ACK handshake and then the HTTP `GET` and `200 OK`. My `traceroute` showed `* * *` after the first hop while `ping` worked fine: the VM's network just didn't return the replies traceroute needs, so stars mean "no answer", not "broken here".

| | SELinux | AppArmor | TCP Wrappers |
|---|---|---|---|
| Works on | Labels on every file, process and port | Paths, in one profile per program | Service name plus client address |
| Default on | RHEL, Fedora, Rocky | Ubuntu, Debian | Nothing by default now |
| Key files and tools | `getenforce`, `ls -Z`, `semanage`, `ausearch` | `aa-status`, `aa-enforce`, `/etc/apparmor.d/` | `/etc/hosts.allow`, `/etc/hosts.deny`, `tcpdmatch` |

TCP Wrappers check `hosts.allow` first, then `hosts.deny`, and allow anything that matches neither. They only work for programs built with `libwrap`. On Debian 13, `ldd` showed `vsftpd` and `inetd` use it and `sshd` doesn't (OpenSSH removed support in version 6.7), so an `sshd:` rule does nothing on a current system.

The section ends with ten optional SELinux, AppArmor and TCP Wrappers exercises. I've written myself a step-by-step plan to do them on lab VMs.

### Remote desktop: X11, XDMCP, VNC and RDP

| Protocol | Port | Encrypted by itself? | Where it's used |
|---|---|---|---|
| RDP | TCP 3389 | Yes | Windows; `xrdp` serves it from Linux, `xfreerdp` and Remmina are Linux clients |
| VNC (RFB protocol) | TCP 5900 + display number | No | Cross-platform; TigerVNC, TightVNC, RealVNC, UltraVNC |
| X11 | TCP 6000 + display number | No | Linux and Unix graphical programs |
| XDMCP | UDP 177 | No | Old way to get a whole graphical login from a Unix server |

The **X server** is the part that owns the screen, keyboard and mouse, so it runs on the machine you sit at, and remote programs are its clients. Display `:1` means port 6001 and VNC display `:1` means port 5901.

In my lab I started an X server listening on TCP and checked it from a second container. With access control on, the client was refused. After `xhost +` on the server, the client could list every window and take a full screenshot with `xwd`, without any password. `xhost -` locked it again. My first try failed in an instructive way: an X server resets its access list when its last client disconnects, and `xhost` itself was the only client, so the setting vanished straight away.

The safe pattern for both X11 and VNC is to keep the port off the network and go through SSH:

| Goal | Command |
|---|---|
| Show a remote program's window on my screen | `X11Forwarding yes` in `sshd_config`, then `ssh -X user@host program` |
| Reach a VNC desktop that only listens on the server's localhost | `ssh -L 5901:127.0.0.1:5901 -N -f -l user host`, then point the viewer at `localhost:5901` |

```mermaid
sequenceDiagram
    participant V as VNC viewer (my machine)
    participant C as ssh client (my machine, :5901)
    participant S as sshd (server, :22)
    participant X as VNC server (server, 127.0.0.1:5901)
    V->>C: connect localhost:5901
    C->>S: inside the encrypted SSH connection
    S->>X: delivered to 127.0.0.1:5901
    X-->>V: screen updates come back the same way
```

With TigerVNC started as `vncserver :1 -localhost yes`, nmap from the client saw 5901 as closed. Through the tunnel, the same scan against the client's own localhost found `VNC (protocol 3.8)`, and the server's first bytes were `RFB 003.008`. Through SSH forwarding, a program started on the server reported a `DISPLAY` of `localhost:10.0` and the client's screen size, and its window showed up on the client. TigerVNC on Debian 13 keeps its files in `~/.config/tigervnc/` instead of `~/.vnc/`. nmap reported `xrdp` on 3389 as "Microsoft Terminal Service", so that scan alone doesn't reveal a Linux host.

### Hardening a Linux system

Most break-ins use bugs that already have a fix, so updating comes first: `sudo apt update && sudo apt dist-upgrade`. A freshly pulled `debian:13` container image already had 7 security updates waiting (libc and OpenSSL among them), because images are frozen when they're built.

| Setting | How I'd do it on Debian |
|---|---|
| Remove unneeded services, and anything with plaintext logins (Telnet, FTP, rsh) | `ss -tulnp` to see what listens, `apt purge` |
| NTP on, syslog running | `timedatectl`, `systemctl status rsyslog` |
| One account per person, `sudo` by least privilege | `useradd` per user, narrow `sudoers` rules |
| SSH keys only, no root login | `PasswordAuthentication no`, `PermitRootLogin no` |
| Strong passwords | `pam_pwquality` (`minlen`, required digits, capitals, symbols) |
| Password aging, no reuse | `chage -M 90 -m 1 -W 14 alice`, `pam_pwhistory remember=5` |
| Lock accounts after failed logins | `pam_faillock` with `deny = 3`, `unlock_time = 600` |
| Remove unneeded SUID/SGID bits | `find / -perm -4000`, then `chmod u-s` |

I tested the password and lockout settings with two test users. Weak passwords were refused with a reason for each rule, an old password was refused as "already used", and after three wrong passwords even the right one was refused until `faillock --reset`. Two side effects showed up straight away. `chage -m 1` stopped a same-day password change. A lockout rule also lets anyone lock a real user out on purpose, so the unlock time should stay short.

SELinux and AppArmor limit what a hacked service can still do, because they check what the program is meant to do, not only which user runs it. TCP Wrappers limit who can connect to a wrapped service in the first place.

### Firewalls with iptables

The kernel's Netfilter does the filtering; `iptables` writes the rules (on current Debian it's a front end for nftables). A rule is a chain plus matches plus a target, and rules are checked top to bottom until the first match. If nothing matches, the chain's policy decides.

| Table | For | Chains |
|---|---|---|
| filter | Allow or block | INPUT, OUTPUT, FORWARD |
| nat | Rewrite addresses and ports | PREROUTING, POSTROUTING, INPUT, OUTPUT |
| mangle | Change other header fields, set marks | All five |
| raw | Skip connection tracking | PREROUTING, OUTPUT |

```mermaid
flowchart LR
    IN(["Packet in"]) --> PRE["PREROUTING"]
    PRE --> R{"For this host?"}
    R -->|Yes| INP["INPUT"] --> P["Local process"] --> OUT["OUTPUT"]
    R -->|No| FWD["FORWARD"]
    OUT --> POST["POSTROUTING"]
    FWD --> POST
    POST --> LEAVE(["Packet out"])
```

| Target | Does |
|---|---|
| ACCEPT / DROP / REJECT | Let through / discard silently / discard and tell the sender |
| LOG | Write to the kernel log, then carry on to the next rule |
| SNAT / DNAT / MASQUERADE | Rewrite the source / destination / source with a dynamic IP |
| REDIRECT | Send to another port on this host |
| MARK | Tag the packet for later rules or routing |

I compared the targets from a second container:

| Rule | curl from the client | nmap says |
|---|---|---|
| none | `200` at once | open |
| DROP | no answer, waited the full 5 s timeout | filtered |
| REJECT (ICMP) | failed at once | filtered |
| REJECT with `tcp-reset` | failed at once | closed |

With a TCP reset, the port looks exactly like one where nothing listens. A `nat` REDIRECT from port 80 to 9090 made a request to port 80 succeed even though nothing listened there. A LOG rule counted its match but wrote nothing, because the kernel ignores LOG rules inside a container's network namespace by default. Rules vanish at reboot unless saved with `iptables-save`.

I then did the section's ten exercises on the Pwnbox: blocking and allowing by port, IP and protocol, a custom chain, and deleting and listing rules. Using addresses like `127.0.0.2` as the source (`curl --interface`) let me test the IP rules without a second machine.

### System logs

Logs live in `/var/log/`. Two systems collect them: **rsyslog** writes plain text files, and **systemd-journald** keeps a binary journal you read with `journalctl`. Debian 12 and 13 ship with the journal only, so `auth.log` and `syslog` only appear after installing rsyslog.

| Kind | Debian / Ubuntu | RHEL / CentOS | What it records |
|---|---|---|---|
| Kernel | `kern.log`, `dmesg`, `journalctl -k` | `messages`, `dmesg` | Hardware, drivers, kernel errors, firewall LOG lines |
| System | `syslog` | `messages` | Services starting and stopping, cron, general activity |
| Authentication | `auth.log` | `secure` | SSH logins, failed passwords, `sudo`, `su`, user changes |
| Application | `/var/log/apache2/`, `/var/log/mysql/`... | Same | Each program's own requests and errors |
| Security | `fail2ban.log`, `ufw.log`, `audit/audit.log` | Same | Bans, blocked traffic, SELinux denials |

To see what these look like in practice, I ran SSH, Apache and fail2ban in one container and "attacked" it from another. `auth.log` told the whole story: three wrong passwords, then a successful login from the same IP within ten seconds. Next came `sudo cat /etc/shadow`, which sudo logged with the full command, and then a try with a username that doesn't exist (`Invalid user admin`).

The Apache access log showed one line per request:

```text
203.0.113.7 - - [12/Dec/2026:04:16:06 +0000] "GET /backup.zip HTTP/1.1" 404 466 "-" "gobuster/3.6"
```

| Field | Means |
|---|---|
| `203.0.113.7` | Client IP |
| `[12/Dec/2026:04:16:06 +0000]` | Time |
| `"GET /backup.zip HTTP/1.1"` | Method, path, protocol |
| `404` | Status code |
| `466` | Bytes sent |
| `"gobuster/3.6"` | User agent (the scanner named itself) |

A SQL injection in the URL shows up encoded (`admin%27%20OR%201%3D1`), but form data sent by POST isn't logged at all. fail2ban, set to ban after 3 failures, banned my client the moment it started, because it read back the failures already in `auth.log`. After that, SSH from the client was refused while the web server still answered, since the ban only covered port 22.

| Command | Use |
|---|---|
| `tail -f` | Watch a log live |
| `grep "Failed password" auth.log \| grep -oE "from [0-9.]+" \| sort \| uniq -c` | Failed logins per IP |
| `journalctl -u ssh`, `-k`, `-f`, `--since "1 hour ago"`, `-p err` | Journal by service, kernel, live, time, priority |
| `last`, `lastb` | Successful and failed logins |

logrotate renames, compresses and deletes old logs; Debian keeps 14 days of Apache logs by default.

### Solaris compared with Linux

Theory only for this section. Solaris is a certified Unix from Sun Microsystems, owned by Oracle since 2010 (now Solaris 11.4). It's proprietary, runs on SPARC and x86, and still shows up in large, old enterprise systems. Linux is Unix-like: same ideas, but a kernel written from scratch and open source.

Solaris is known for ZFS (file system with snapshots and checksums), Zones (containers, years before Docker), SMF (service manager, like systemd), DTrace (live tracing) and built-in RBAC, where even root is a role.

Everyday commands are the same; administration commands differ:

| Task | Linux | Solaris |
|---|---|---|
| System info | `uname -a` | `uname -a` (shows `SunOS 5.11` for Solaris 11), `showrev -a` on Solaris 10 |
| Install a package | `apt-get install apache2` | `pkgadd -d SUNWapchr` (Solaris 10), `pkg install` (Solaris 11) |
| NFS share | `/etc/exports` | `share -F nfs -o rw /export/home` |
| Files a process has open | `lsof -c apache2` | `pfiles <PID>` |
| Trace system calls | `strace` | `truss` |
| Services | `systemctl` | `svcs`, `svcadm` |
| Main system log | `/var/log/syslog`, `journalctl` | `/var/adm/messages` |
| Containers | Docker, LXC | Zones (`zoneadm`, `zlogin`) |

One thing I double-checked: `find / -perm -4000` (with the dash) finds every file with the SUID bit set on both systems, while `-perm 4000` without the dash only matches files whose permissions are exactly `4000`.

### Shell shortcuts

| Keys | Does |
|---|---|
| `TAB` (twice for a list) | Complete file names, commands and options |
| `Ctrl + A` / `Ctrl + E` | Jump to the start / end of the line |
| `Alt + B` / `Alt + F`, `Ctrl + ←` / `→` | Move back / forward one word |
| `Ctrl + U` / `Ctrl + K` | Erase to the start / end of the line |
| `Ctrl + W` | Erase the word before the cursor |
| `Ctrl + Y` | Paste back what was just erased |
| `Ctrl + C` | Stop the running command (SIGINT) |
| `Ctrl + Z` | Pause it (SIGTSTP); `fg` or `bg` to continue |
| `Ctrl + D` | End of input (EOF); on an empty line it logs out |
| `Ctrl + L` | Clear the screen |
| `Ctrl + R`, `↑` / `↓` | Search / step through command history |

On my Mac, `Option + B` and `Option + F` only work after turning on "Use Option as Meta key" in Terminal's settings, and `Ctrl + ←` / `→` switch desktops instead of moving the cursor. On the Pwnbox everything works as listed. My favourite is `Ctrl + U`, then another command, then `Ctrl + Y`: it parks a half-typed command and brings it back.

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
| Home lab | Every container in my Proxmox lab runs Linux, and they're LXC containers |

[Back to the module list](../README.md)
