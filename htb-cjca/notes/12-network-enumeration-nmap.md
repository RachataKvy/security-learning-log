# Module 12: Network Enumeration with Nmap

| Status | Area | Updated |
|---|---|---|
| Done, all 12 sections | Offensive | 2026-12-21 |

## Sections

The module has three chapters: an introduction to Nmap, host enumeration, and getting past security measures such as firewalls and intrusion detection. Done so far: the introduction chapter (sections 1 and 2), covering what enumeration is, why tools alone are not enough, what Nmap does, SYN versus connect scans and the six port states. Host enumeration has started with host discovery (section 3) and port scanning techniques (section 4) and saving results in Nmap's output formats (section 5) service and version detection (section 6) the Nmap Scripting Engine (section 7) and scan performance (section 8), which finishes the host enumeration chapter. The last chapter, on security measures, has started with firewalls and IDS/IPS (section 9) and all three hands on labs against a protected target (sections 10 to 12). Module complete.

## Key concepts (my words)

Any example on this page runs in a throwaway Debian 13 container against small stand in machines I build there, using `example.com` names and documentation IP ranges. No real host is scanned or contacted, and nothing here solves a section.

### Enumeration (section 1)

Enumeration means talking to each service on a target and collecting everything it gives away: what the service is, its version and settings, user names, hostnames, comments left in pages. Scanning tells you which ports are open. Enumeration tells you what is behind them. The more you collect, the more ways in you can see, and most of what turns up comes from settings someone left open or forgot about.

| Step | Question it answers | Touches the target |
|---|---|---|
| Passive recon | What is public already? | No |
| Scanning | Which hosts are up, which ports are open? | Lightly |
| Enumeration | What exactly runs on each port and what does it reveal? | Yes, interactively |
| Vulnerability assessment | Which of those details are weaknesses? | Yes |

```mermaid
flowchart TD
    A["Scan: which ports are open?"] --> B["Identify: which service and version?"]
    B --> C["Interact by hand: banner, login, pages"]
    C --> D{"New information?"}
    D -->|"hostname, user, path, version"| E["Note it, add new targets"]
    E --> A
    D -->|"nothing new"| F["Move to vulnerability assessment"]
```

A scanner is where you start. It sends standard probes and guesses from the replies, so an unusual service on an unusual port can slip past it or get a vague label. I built a stand in host at 203.0.113.10 with a web server on port 80 and an FTP style service on port 4505, then scanned it from a second container (Nmap 7.95, real output):

```shell-session
$ nmap 203.0.113.10
PORT   STATE SERVICE
80/tcp open  http

$ nmap -p- 203.0.113.10
PORT     STATE SERVICE
80/tcp   open  http
4505/tcp open  unknown

$ nmap -sV -p 80,4505 203.0.113.10
PORT     STATE SERVICE VERSION
80/tcp   open  http    ExampleWeb/1.4
4505/tcp open  ftp

$ (printf 'USER anonymous\r\n'; sleep 2) | ncat -w 3 203.0.113.10 4505
220 files.example.com FTP service (ExampleFTPd 2.3) ready
331 Password required for anonymous
```

The default scan never saw port 4505. A full port scan found it, version detection guessed the protocol but not the product, and reading the banner by hand gave the product, version and a hostname.

| Trap from the run | Why |
|---|---|
| Plain `nmap` missed the service on 4505 | Without `-p` it checks only the 1000 most common ports |
| `-sV` showed `ftp` with an empty version column | It matched the protocol, not the product. The raw banner sits in the long fingerprint dump it prints |
| `printf ... \| ncat host port` printed nothing | Ncat quits as soon as its piped input ends, before the server answers. Keeping input open for a moment fixes it |
| `ncat --recv-only` hung until the timeout | It waits for the server to close the connection, which an FTP style service never does on its own |
| A port with nothing listening showed `closed` | The host replied with a reset. `filtered` would mean no reply at all, usually a firewall |

### Introduction to Nmap (section 2)

Nmap is a free, open source network scanner. It finds which hosts are up, which ports are open, what service and version sits on each port, what OS the host probably runs, and whether a firewall is filtering the traffic. Its scripting engine (NSE, scripts written in Lua) adds deeper checks on top. A command has the shape `nmap <scan types> <options> <target>`, where the target can be an address, a range, a CIDR block or a hostname.

```mermaid
flowchart LR
    A["Host discovery"] --> B["Port scanning"]
    B --> C["Service and version detection"]
    C --> D["OS detection"]
    D --> E["Scripting engine"]
```

Run as root, Nmap defaults to a SYN scan. It sends a SYN, and a SYN-ACK back means open. It never completes the handshake, so it is called half open. Without root it can't craft raw packets, so it falls back to a connect scan, which completes the handshake through the operating system and is more likely to show up in the service's own logs.

```mermaid
sequenceDiagram
    participant S as Scanner
    participant T as Target port
    S->>T: SYN
    alt open
        T-->>S: SYN-ACK
        S->>T: RST from the scanner's kernel
    else closed
        T-->>S: RST
    else filtered
        Note over T: dropped, no reply
    end
```

| Port state | Meaning |
|---|---|
| open | Something accepts connections or answers |
| closed | Reachable, nothing listening |
| filtered | No answer, usually a firewall, so Nmap can't tell |
| unfiltered | Reachable but open or closed is unknown (ACK scan only) |
| open\|filtered | No reply where an open port might also stay silent (UDP and some odd TCP scans) |
| closed\|filtered | Closed or filtered (idle scan only) |

To see all of these I set up a stand in host with one open web port, one port with a real listener behind a firewall drop rule, one dropped port with nothing behind it and one plain closed port, plus three UDP ports. Real output from Nmap 7.95, run as root:

```shell-session
$ nmap -p 22,80,443,8080 --reason 203.0.113.10
PORT     STATE    SERVICE    REASON
22/tcp   closed   ssh        reset ttl 64
80/tcp   open     http       syn-ack ttl 64
443/tcp  filtered https      no-response
8080/tcp filtered http-proxy no-response

$ nmap -sA -p 22,80,443,8080 --reason 203.0.113.10
PORT     STATE      SERVICE    REASON
22/tcp   unfiltered ssh        reset ttl 64
80/tcp   unfiltered http       reset ttl 64
443/tcp  filtered   https      no-response
8080/tcp filtered   http-proxy no-response

$ nmap -sU -p 161,162,500 --reason 203.0.113.10
PORT    STATE         SERVICE  REASON
161/udp open          snmp     udp-response ttl 64
162/udp closed        snmptrap port-unreach ttl 64
500/udp open|filtered isakmp   no-response
```

| Trap from the run | Why |
|---|---|
| The same `nmap` command gave `reset` as root and `conn-refused` as a normal user | Root gets a SYN scan, a normal user silently gets a connect scan. `--reason` shows which one ran |
| `-sS` or `-sU` as a normal user stops with "requires root privileges" | Raw packets need root, so these scans are usually run with `sudo` |
| Port 443 had a real service and still showed `filtered`, same as the empty port 8080 | A drop rule hides open and closed ports alike |
| The ACK scan marked ports 22 and 80 both `unfiltered` | It only learns whether packets get through, so it maps firewall rules and can't find open ports |
| UDP 500 came back `open\|filtered` | Many UDP services stay silent on an empty probe, so no reply proves nothing |
| `--packet-trace` showed the SYN and the SYN-ACK but no reset | The reset comes from the scanner's own kernel, which Nmap doesn't log |

### Host discovery (section 3)

Before scanning ports, find out which addresses actually have a machine behind them. Port scanning every address in a range spends most of its time on empty IPs. `-sn` tells Nmap to stop after this step, `-sL` only lists the targets without sending anything, and `-Pn` skips discovery and treats every address as up.

What Nmap sends depends on who runs it and where the target is:

```mermaid
flowchart TD
    A["nmap -sn target"] --> B{"Running as root?"}
    B -->|"no"| C["TCP connect to 80 and 443"]
    B -->|"yes"| D{"Same local Ethernet segment?"}
    D -->|"yes"| E["ARP request"]
    D -->|"no"| F["ICMP echo, TCP SYN 443, TCP ACK 80, ICMP timestamp"]
    C --> G{"Any reply?"}
    E --> G
    F --> G
    G -->|"yes"| H["Up"]
    G -->|"no"| I["Treated as down and skipped, unless -Pn"]
```

The Nmap book's chapter on host discovery strategies measured how many responsive internet hosts each probe finds. ICMP echo alone found about 62% of them, and combining echo, an ACK to 80, a SYN to 443 and a timestamp request raised that to about 89%. Its advice, in short: mix ICMP with both SYN and ACK probes, include a high port because many firewalls only guard the low ones, pick ports used by different kinds of systems, and accept that every extra probe costs time and adds some false positives.

I built four stand in hosts on one Docker network: a normal one, one that drops ICMP, one that drops every new connection and ICMP, and one address with nothing on it. Real output from Nmap 7.95:

```shell-session
$ nmap -sn --reason 203.0.113.0/28 | grep "Host is"           # root, same segment
Host is up, received arp-response
Host is up, received arp-response
Host is up, received arp-response

$ nmap -sn --disable-arp-ping --reason 203.0.113.0/28 | grep -E "report|Host is"
Nmap scan report for 203.0.113.10
Host is up, received echo-reply ttl 64
Nmap scan report for 203.0.113.11
Host is up, received reset ttl 64

$ nmap -p 22,80 --disable-arp-ping 203.0.113.12
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
$ nmap -Pn -p 22,80 --disable-arp-ping 203.0.113.12
PORT   STATE    SERVICE
22/tcp filtered ssh
80/tcp filtered http
```

(Trimmed to the four test hosts, .10 to .13. The scans covered the whole /28, so the gateway and the scanner also answered. Hostnames and latency figures removed.)

| Trap from the run | Why |
|---|---|
| On the local segment even the host that drops everything showed as up | Root uses ARP there, and ARP sits below IP, so the host's firewall never sees it. Over a VPN to a remote lab you are not on the same segment, so the IP probes apply |
| An ICMP echo only scan missed the host that blocks ICMP | One probe type is not enough |
| The ICMP blocking host still came back up, by `reset` | A TCP probe hit a closed port, and a reset proves something is there |
| A normal port scan of the fully firewalled host printed only "Host seems down" | No discovery probe got an answer, so Nmap never scanned its ports. `-Pn` forces the scan |
| The scanner's own address and the network gateway showed up in the sweep | They are live addresses in the range too, so leave them out when counting hosts |
| Saving with `-oA` gives three files (normal, grepable, XML) | The grepable one is easy to turn into a target list for `-iL` |

### Host and port scanning (section 4)

With the live hosts known, port scanning asks each one which ports are open, then what runs behind them. Nmap has many scan techniques, and each one reads the replies differently. The table is my summary of the Nmap reference guide's page on scan techniques.

| Scan | Sends | Open | Closed | Filtered | Open\|filtered |
|---|---|---|---|---|---|
| `-sS` SYN | SYN | SYN-ACK | RST | No reply after a retry, or an ICMP unreachable | |
| `-sT` connect | A full connection through the OS | Connected | Refused | Timeout | |
| `-sU` UDP | UDP packet | Any UDP reply | ICMP port unreachable | Other ICMP unreachable codes | No reply |
| `-sN` `-sF` `-sX` | No flags, FIN, or FIN+PSH+URG | | RST | ICMP unreachable | No reply |
| `-sA` ACK | ACK | Never says open. A RST means "unfiltered" whether the port is open or closed. | | No reply | |

Only one TCP scan type runs at a time, but a UDP scan can be added to it. FIN, NULL and Xmas scans rely on RFC 793 behaviour that Windows and many network devices don't follow, so on those systems every port looks closed. UDP is slow because open ports often stay silent and many systems limit how fast they send ICMP errors.

```mermaid
flowchart TD
    A["SYN sent to a port"] --> B{"What comes back?"}
    B -->|"SYN-ACK"| O["open"]
    B -->|"RST"| C["closed, or a firewall faking a reset"]
    B -->|"ICMP unreachable"| F1["filtered, answered quickly by a REJECT rule"]
    B -->|"nothing after a retry"| F2["filtered, slow, a DROP rule"]
```

To see the firewall cases, I put four rules on a stand in host: DROP on one port, REJECT with an ICMP port unreachable on another, REJECT with a TCP reset on a third, and REJECT with an admin prohibited message on a fourth. Real output from Nmap 7.95:

```shell-session
$ nmap -p 22,25,80,139,445,3306,8443 --reason 203.0.113.10
PORT     STATE    SERVICE      REASON
22/tcp   open     ssh          syn-ack ttl 64
25/tcp   open     smtp         syn-ack ttl 64
80/tcp   open     http         syn-ack ttl 64
139/tcp  closed   netbios-ssn  reset ttl 64
445/tcp  filtered microsoft-ds port-unreach ttl 64
3306/tcp filtered mysql        no-response
8443/tcp filtered https-alt    admin-prohibited ttl 64

$ nmap -sU --top-ports=100 203.0.113.10
Not shown: 99 closed udp ports (port-unreach)
161/udp open  snmp
Nmap done: 1 IP address (1 host up) scanned in 101.16 seconds
```

| Trap from the run | Why |
|---|---|
| The DROP port took about 2 seconds to scan and the REJECT ports about 0.05 seconds | With no answer, Nmap retries and waits. A reject answers at once |
| Port 139 showed `closed` although a service listened there | The firewall rule sent a TCP reset, which looks exactly like a closed port |
| The two ICMP rejects gave different reasons, `port-unreach` and `admin-prohibited` | The ICMP code is a hint that a firewall answered and what kind of rule it was |
| Port 3306 had a listener and still showed `filtered` | A DROP rule hides whatever is behind it |
| A FIN scan showed the open ports as `open\|filtered` and a closed one as `closed` | Linux follows RFC 793. Windows would answer with resets everywhere |
| A UDP scan of 100 ports on one host took 101 seconds | Linux sends roughly one ICMP port unreachable per second, and each closed port needed one |

### Saving the results (section 5)

Every scan is worth saving. The results go into the report, they can be compared with a later scan, and a long scan shouldn't have to run twice.

| Option | Format | Good for |
|---|---|---|
| `-oN file` | Normal, the same as the screen | Reading and pasting into notes |
| `-oG file` | Grepable, one line per host | Quick `grep` and `cut` work |
| `-oX file` | XML | Other tools, and HTML reports |
| `-oA name` | All three at once, as `name.nmap`, `name.gnmap` and `name.xml` | A good default on every scan |

```mermaid
flowchart LR
    A["nmap -oA name"] --> N["name.nmap, to read"]
    A --> G["name.gnmap, to grep"]
    A --> X["name.xml"]
    X --> H["xsltproc turns it into an HTML report"]
```

On a stand in host with four open ports and one dropped port, a full scan with `-oA` gave three files. The grepable one puts every port of a host on a single line, so pulling the open ports into a list for the next scan takes one pipeline:

```shell-session
$ grep -oE "[0-9]+/open" target.gnmap | cut -d/ -f1 | paste -sd,
22,80,8080,40000
$ xsltproc target.xml -o target.html
```

| Trap from the run | Why |
|---|---|
| The HTML report listed four ports while the scan found five | The report hides filtered and closed ports until you click the toggle above the table |
| A plain `sort` put 8080 after 40000 | It compares text, so `sort -n` is needed for port numbers |
| Writing `-oN` to the same file twice kept only the second scan | Nmap overwrites unless you add `--append-output` |
| `-oA scans/name` failed with "No such file or directory" | Nmap doesn't create folders |
| The XML pointed to a stylesheet under `/usr/share/nmap` | On a machine without Nmap the browser can't style it. Convert it where Nmap is installed, or scan with `--webxml` |

### Service enumeration (section 6)

Knowing a port is open isn't enough. The exact application and version is what links it to known weaknesses. `-sV` first connects and waits for a greeting, since many services talk first. It matches that against its signature database and sends further probes if nothing matched. When no signature fits, it prints the service name with a `?` and dumps everything it received in an `SF-Port` fingerprint block.

| Option | Meaning |
|---|---|
| `-sV` | Version detection on open ports |
| `--version-intensity 0` to `9` | How many probes to try. The default is 7 |
| `-v` | Print open ports as they are found |
| `--stats-every=5s` | Progress and time left on long scans. Pressing Space during a scan also works |

I gave a stand in host an SMTP service with a three line greeting, an SSH service and a custom service Nmap had never seen. Real output from Nmap 7.95, next to what the service actually sent:

```shell-session
$ nmap -sV -p 25,2222,9999 203.0.113.10
PORT     STATE SERVICE VERSION
25/tcp   open  smtp    Postfix smtpd
2222/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.5 (Ubuntu Linux; protocol 2.0)
9999/tcp open  abyss?
Service Info: Host: -mail.example.com; OS: Linux; CPE: cpe:/o:linux:linux_kernel

$ ncat -nv 203.0.113.10 25
Ncat: Connected to 203.0.113.10:25.
220-mail.example.com ESMTP Postfix (Ubuntu)
220-Note: nightly backups go to db01.example.com
220 Ready
```

| Trap from the run | Why |
|---|---|
| `-sV` dropped "(Ubuntu)" and the whole second greeting line | It prints the fields its signature extracts, not the full banner |
| The hostname came out as `-mail.example.com` | The dash that marks a continued SMTP line leaked into the parsed name |
| The custom service was labelled `abyss?` | No signature matched, so the name is only a guess from the port number. The real text sat in the fingerprint dump, written as hex escapes such as `\x20` for a space |
| A packet capture showed two connections to the port for one `-sV` run | One from the SYN scan and one from version detection, which completes a real connection the service can log |

Reading the banner yourself with `ncat`, or capturing the traffic with `tcpdump` while Nmap runs, shows what the summary line leaves out.

### Nmap Scripting Engine (section 7)

The scripting engine runs small Lua scripts during a scan to go past ports and versions: reading page titles, listing what a mail server supports, checking for known vulnerabilities, guessing logins. Nmap 7.95 ships 609 of them, and each belongs to one or more categories.

| Category | Scripts in 7.95 | Idea |
|---|---|---|
| safe | 348 | Shouldn't crash or overload anything |
| discovery | 313 | Learn more about the service or network |
| intrusive | 216 | Could crash a service or look like an attack |
| default | 126 | What `-sC` runs |
| vuln | 105 | Checks for specific known vulnerabilities |
| brute | 75 | Credential guessing |
| version, broadcast, exploit, auth, external, dos, malware, fuzzer | 3 to 47 each | Narrower jobs. `external` sends data to third party services |

| Command | Runs |
|---|---|
| `-sC` | The default category |
| `--script name` | One script, or a comma separated list |
| `--script category` | Every script in a category |
| `--script "http-* and safe"` | A boolean mix of names and categories |
| `--script-args key=value` | Arguments for a script |
| `--script-help name` | What a script does and its categories |
| `-A` | Version detection, OS detection, default scripts and traceroute together |

Against a stand in mail and web server, real output from Nmap 7.95:

```shell-session
$ nmap --script-help smtp-commands
smtp-commands
Categories: default discovery safe
https://nmap.org/nsedoc/scripts/smtp-commands.html
  Attempts to use EHLO and HELP to gather the Extended commands supported by an
  SMTP server.

$ nmap -sC -p 25 203.0.113.10
PORT   STATE SERVICE
25/tcp open  smtp
|_smtp-commands: mail.example.com, PIPELINING, SIZE 10240000, VRFY, ETRN, 8BITMIME

$ nmap --script http-robots -p 80 203.0.113.10
NSE: failed to initialize the script engine:
/usr/bin/../share/nmap/nse_main.lua:829: 'http-robots' did not match a category, filename, or directory
```

| Trap from the run | Why |
|---|---|
| The `vuln` category took 521 seconds on just two ports | It runs about a hundred scripts, and some crawl the whole web site. Keep it to chosen ports |
| `vuln` called the toy web server "LIKELY VULNERABLE" to Slowloris | That check only sees that slow connections stay open. A "likely" result needs checking by hand, and the check itself puts load on the target |
| A misspelled script name stopped the whole scan | The real script name ends in `.txt`. Check names with `--script-help` or by listing the scripts folder |
| `-A` guessed the OS as Linux or a MikroTik router | With only two open ports OS detection has little to compare, so it returns a range of guesses |
| A user enumeration script reported no accounts | My stand in rejected every name, so the script was right. Checking the server's answers by hand settles it |

Intrusive, brute force, exploit and denial of service scripts belong only in tests where the scope allows them.

### Performance (section 8)

Speed and accuracy pull against each other. Nmap adjusts its timing to the network by itself, and its options let you override that. Timing templates set many values at once. `-T0` and `-T1` exist for slipping past intrusion detection and are extremely slow. `-T2` goes easy on the target. `-T3` is the default. `-T4` suits a fast, reliable network and is what the Nmap book recommends there. `-T5` trades accuracy for speed. Underneath, the main settings are how long to wait for a reply (the RTT timeouts), how many times to resend (`--max-retries`, default 10) and how many packets per second to send (`--min-rate`, `--max-rate`). Time values take `ms`, `s`, `m` or `h` suffixes.

| Template | Max RTT timeout | Max retries | Delay between probes |
|---|---|---|---|
| `-T0` paranoid | 5 min | 10 | 5 min |
| `-T1` sneaky | 15 s | 10 | 15 s |
| `-T2` polite | 10 s | 10 | 0.4 s |
| `-T3` normal | 10 s | 10 | none |
| `-T4` aggressive | 1250 ms | 6 | none |
| `-T5` insane | 300 ms | 2 | none |

(From Table 6.3 in the Nmap book, trimmed to three rows.)

I slowed a stand in host's link to 100 ms of delay with 5% packet loss and scanned ports 1 to 10000, where six were open, with different settings. Real results from Nmap 7.95:

| Options | Open ports found | Time |
|---|---|---|
| default | 6 of 6 | 150 s |
| `-T4` | 6 of 6 | 96 s |
| `-T5` | 6 of 6 | 91 s |
| `--min-rate 300` | 6 of 6 | 35 s |
| `--min-rate 5000` | 6 of 6 | 2.6 s |
| `-T4 --max-retries 0` | 6 of 6 | 8.5 s |
| RTT timeout fixed at 50 ms | 6 of 6 | 1567 s |

| Trap from the run | Why |
|---|---|
| Setting the timeout to 50 ms, below the real 100 ms round trip, made the scan ten times slower than the default | Every reply arrived after Nmap had given up, so it counted as lost and was sent again. Measure the round trip first and keep the timeout well above it |
| `--min-rate 5000` found everything in under three seconds | Here waiting was the bottleneck, not bandwidth. Over a VPN or a slow link a high rate drops packets, so check against a slower scan |
| Zero retries still found all six ports | With six ports and 5% loss the odds were good this time. Across many hosts it will miss some |
| `-T5` was only a little faster than `-T4` | Both still wait on a slow link. Rate settings made the real difference |

### Firewall and IDS/IPS evasion (section 9)

A firewall decides which packets pass. An intrusion detection system (IDS) watches traffic and raises alerts on patterns such as scans. An intrusion prevention system (IPS) sits in the path and acts on them, usually by blocking the source address. The first job in a test is to recognise which of these sits in front of a host, because each one changes how the results should be read.

| What the scan shows | Likely cause |
|---|---|
| `closed` with a reset | Reachable, nothing listening |
| `filtered` with no response | A rule drops the packet |
| `filtered` with an ICMP unreachable | A rule rejects the packet, and the ICMP code hints at which kind |
| SYN scan `filtered` but ACK scan `unfiltered` | A stateful firewall that blocks new connections only |
| Open ports turning `filtered` part way through, or the host going silent | An IPS has blocked your address |

Nmap's reference guide also documents options for testing whether filters and detection really work, such as fragmenting probes, adding decoy sources, choosing the source port and padding packets. They belong only in tests whose rules of engagement allow them. Often the client wants their detection tested, and being caught is then a finding worth reporting.

I built a simple IPS on a stand in host with iptables: any address opening more than 15 new connections within 10 seconds is logged and blocked for a minute. Real output from Nmap 7.95:

```shell-session
$ nmap -p 22,80,443 203.0.113.10
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https

$ nmap -p 1-1000 --reason 203.0.113.10
Not shown: 830 closed tcp ports (reset), 167 filtered tcp ports (no-response)
PORT    STATE SERVICE REASON
22/tcp  open  ssh     syn-ack ttl 64
80/tcp  open  http    syn-ack ttl 64
443/tcp open  https   syn-ack ttl 64
```

| What the run showed | Why |
|---|---|
| Three ports went through untouched | A short, targeted scan stays under a rate based threshold |
| The 1000 port scan took over five minutes instead of a few seconds | After each block every probe was dropped, and Nmap kept retrying and waiting |
| 167 ports showed `filtered` though no rule covers them | They were probed while the scanner was blocked, so closed ports looked filtered |
| The open ports were still found | The block lasted a minute and Nmap's retries reached them afterwards |
| The target logged the scanner's address, three blocks and over a thousand dropped packets | A fast scan is loud, and the defender can see exactly who sent it |

### Firewall and IDS/IPS lab, easy (section 10)

The first of three hands on labs against a target behind a firewall and an IDS/IPS. What I took from it is a habit more than a trick. Against a watched host, every extra probe is a chance to raise an alert or get blocked, so the quiet approach wins:

| Habit | Why |
|---|---|
| Decide what you need to learn before scanning | One question usually needs one or two ports, not a thousand |
| Skip steps that add packets without adding answers | Host discovery and DNS lookups can be turned off when you already know the target |
| Prefer information the services give away over noisy guessing | Version strings and banners often say more than OS fingerprinting, at a fraction of the traffic |
| Use `--reason` | It tells you whether an answer came from the service or from the firewall |
| Go slower and narrower the moment results turn odd | Sudden `filtered` ports or silence usually mean you were blocked (section 9) |

### Firewall and IDS/IPS lab, medium (section 11)

The second lab. The takeaway is that the transport protocol is part of the question. A service you can't find may just be answering on a protocol you didn't scan.

| Point | Why it matters |
|---|---|
| Most scans default to TCP | A service that lives on UDP looks closed or filtered to a TCP scan, so it seems absent |
| Pick the protocol the service actually uses | Some common services are UDP first, and need a UDP scan before anything else works |
| Version detection carries protocol aware probes | Once you scan the right port and protocol, it can read details a bare port scan never shows |
| Firewalls often trust traffic by its source port | Choosing a source port a firewall expects can let a probe through a filter, which is the chapter's recurring idea |
| Keep it to one port on a watched target | The same quiet habit as the easy lab |

### Firewall and IDS/IPS lab, hard (section 12)

The last lab pulls the whole chapter together: read the version of a service the firewall is hiding. The chain of reasoning was the lesson.

| Step | What it showed |
|---|---|
| A service sat on an unusual high port, found with a full scan | Don't assume the common ports are the whole picture |
| Version detection reported the port open but printed no version | The handshake finished, yet the firewall dropped the data that carries the version. That points at a source based filter, not a scan setting |
| The firewall allowed traffic only from a particular trusted source port | Found by watching the port flip between filtered and open as the source port changed |
| Connecting from that source port failed with "address already in use" | This was a problem on my own machine, not the target: a local DNS resolver already held that port |
| Binding the connection's source to my VPN interface address solved it | Using a free local address for the same source port sidestepped the resolver, with nothing stopped |

The takeaways worth keeping:

- An open port with no version from a version scan is a sign the data is filtered even when the handshake is not. Think about the source port, not the scan type.
- You find a trusted source port by watching the port state change as you vary it.
- A bind error that says "address already in use" is about your own host. Listing what holds the port, then binding your source to a different local address, is a clean way around a loopback only service.

This was section 12, the last one, so the Network Enumeration with Nmap module is complete.

## How it connects

- Builds on the recon and scope ideas from [module 10](10-intro-penetration-testing.md) and the passive recon in Advent of Cyber 2026 [day 5](../../advent-of-cyber-2026/day-05.md).
- Goes deeper into the scanning step from [module 11, Pentest in a Nutshell](11-pentest-in-a-nutshell.md), where Nmap found the services on both targets.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
