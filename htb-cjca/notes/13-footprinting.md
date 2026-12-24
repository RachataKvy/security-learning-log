# Module 13: Footprinting

| Status | Area | Updated |
|---|---|---|
| In progress, 18 of 21 sections | Offensive | 2026-12-24 |

## Sections

Footprinting is the deep enumeration of a target's services: finding every host, service and version exposed, and the small misconfigurations in each one, so that later steps have somewhere to start. The module has five chapters: an introduction, infrastructure based enumeration, host based enumeration (the large one, covering DNS, SMB, NFS, SMTP, databases and more), remote management protocols, and a skills assessment. Done so far: the two introduction sections on enumeration principles and methodology, and the infrastructure chapter: domain information, cloud resources and staff (sections 3 to 5). Host based enumeration has started with FTP, SMB, NFS, DNS, SMTP, IMAP/POP3, SNMP, MySQL, MSSQL, Oracle TNS and IPMI (sections 6 to 16), and the remote management chapter covers the Linux protocols SSH, Rsync and the R-services, and the Windows protocols RDP, WinRM and WMI (sections 17 and 18).

## Key concepts (my words)

Any example on this page runs against throwaway services I build in local Debian containers, using `example.com` names and documentation IP ranges (203.0.113.0/24). No real host is contacted, and nothing here solves a section.

### Enumeration principles (section 1)

Enumeration means collecting everything you can about a target: hosts, domains, services, versions, users and settings. Footprinting is doing that carefully, one service at a time. The goal is to understand what each system is for and how the parts connect, because that points to the likely mistake faster than trying exploits at random.

| Habit | Why |
|---|---|
| Look past the first result | An open port is only the start. Behind it are versions, settings, users and links to other systems |
| Note what is missing | A filtered port, a host that should answer and doesn't, or a service with no banner is information too |
| Ask the same questions every time | For each thing I find: why is it there, what does it tell me about the setup, and how could I use it. Then the same for each thing I expected and didn't find: why is it hidden, and what does the gap suggest |
| Stuck means a gap in understanding | Usually the missing piece is how the technology works. Go back, read up on the service and ask it more before reaching for an exploit |
| Passive before active | Public sources (search engines, certificate logs, DNS, the company site) can't be seen by the target. Scans and service queries can, so they need scope and permission |

### Enumeration methodology (section 2)

A methodology is a fixed order of steps, so every test covers the same ground and someone else could repeat it. Footprinting works from the outside in, roughly in these layers:

```mermaid
flowchart TD
    A[What the company exposes on the internet<br/>domains, IP ranges, cloud] --> B[What filters the edge<br/>firewall, WAF, VPN]
    B --> C[Services on each host<br/>ports, versions, banners]
    C --> D[What the services do with data]
    D --> E[Users, groups and rights]
    E --> F[The host's own OS and configuration]
    C -. new host or domain found .-> A
```

The layers come in three pairs. The outer two (what is exposed and what guards the edge) are infrastructure based enumeration, mostly done from outside with public sources. The middle two (the services and what they do) are host based enumeration, done by talking to each service, and most of this module lives there. The inner two (users and rights, then the OS itself) are OS based enumeration, which needs access to the machine first and overlaps with privilege escalation. The same idea appears in PTES (intelligence gathering), NIST SP 800-115 (target identification and analysis) and MITRE ATT&CK's Reconnaissance tactic.

### Domain information (section 3)

The first outside layer is the company's internet presence: which domains and subdomains it uses, where they point, and which outside services it depends on. As much as possible this is done passively, from public sources, so nothing reaches the company's own machines.

| Source | What it gives |
|---|---|
| The company website | What the company does and which services its infrastructure has to support |
| Certificate transparency logs (searchable on crt.sh) | Every public TLS certificate issued for the domain, so old and forgotten subdomains show up too |
| DNS A and AAAA records | The IP behind each name, which shows whether the company hosts it or a cloud, CDN or SaaS provider does. Third party hosts are usually outside the scope |
| MX, NS and TXT records | Who runs mail and DNS. SPF lines and domain verification tokens in TXT name the outside services the company uses |

```mermaid
flowchart LR
    A[Main domain] --> B[Certificate log<br/>every name ever certified]
    B --> C[Clean the list<br/>split, lower case, drop wildcards, unique]
    C --> D[Resolve each name]
    D --> E{Who owns the IP?}
    E -- the company --> F[Candidate for host based enumeration]
    E -- cloud, CDN or SaaS --> G[Check scope first]
    A --> H[MX and TXT records<br/>mail and SaaS providers]
```

I practised on a made-up certificate log and a local DNS server for `example.com` in a Debian container. Things the run showed:

| Trap | What happened |
|---|---|
| Overlapping certificates | 7 certificates listed 11 names, but only 8 were unique hosts |
| `jq` without `-r` | A certificate with several names printed as one quoted string with a literal `\n` in it |
| Case | `VPN.example.com` and `vpn.example.com` both survive `sort -u` unless the list is lower cased first |
| Expired certificates | Hosts whose certificates had expired still resolved, so every name needs checking |
| Shared IPs | Several names on one IP point to virtual hosts, which may each be a different site |
| `dig ANY` | Returned only the records of the exact name, so `_dmarc.example.com` needed its own query. Many real DNS providers also answer ANY with almost nothing (RFC 8482) |

### Cloud resources (section 4)

Companies keep a lot of files in cloud storage: S3 buckets on AWS, Blob Storage on Azure and Cloud Storage on GCP. The provider secures the platform, but the company sets the permissions, and storage left readable to anyone can be listed and downloaded by anyone. Finding it is still passive work.

| Way to find it | What it is |
|---|---|
| The host list from section 3 | Names that point at `s3.amazonaws.com`, `blob.core.windows.net` or `storage.googleapis.com` give the storage name directly |
| Search engine operators | `inurl:` limits results to URLs containing a word and `intext:` to pages containing one, so pairing the company name with a storage domain finds indexed files in its storage |
| Domain lookup sites | Show headers, WHOIS, DNS and certificate details for a domain in one place. One of them also reported whether Cloudflare protects the site, which is a gateway layer finding picked up while looking at the outer layer |
| Open bucket search engines | Index storage that is already open on all three providers and let you filter by file type |

```mermaid
flowchart LR
    A[Host list] --> B{Points at a<br/>storage domain?}
    B -- yes --> C[Storage name]
    D[Search engine operators] --> C
    C --> E[Open bucket search engine<br/>which files are exposed]
    F[Domain lookup site] --> G[Cloudflare in front<br/>note for the gateway layer]
```

From my own run, sorting a made-up `example.com` host list by provider: newer S3 addresses carry the region (`name.s3.eu-west-1.amazonaws.com`), so a pattern for only the older form missed half the S3 names. GCP addresses keep the bucket name in the path, so DNS alone doesn't reveal it. A CDN such as CloudFront often sits in front of an S3 bucket, while a hosted shop on a SaaS platform is a third party and out of scope.

Finding a bucket is passive, but downloading what is in it means touching someone else's data. On a real test that needs the client to confirm the bucket is theirs and in scope.

### Staff (section 5)

A company's employees publish a lot about its infrastructure without meaning any harm. Job adverts have to name the stack being hired for, profiles on professional networks list skills, tools and certifications, and developers share code publicly. All of it can be read without touching the company's systems.

| Source | What it tends to show |
|---|---|
| Job adverts | Languages, frameworks, databases, cloud platform, single sign-on, VPN vendor, now and then a version number |
| Employee profiles | Roles and team sizes, which security products the team runs (a gateway layer finding), who the admins are |
| Public code | Real configuration files, internal hostnames, and sometimes secrets that were committed by mistake |

I tried it on made-up data in a Debian container. A seven line job advert I wrote for a fictional company named 21 technologies, including the VPN vendor, the single sign-on provider and one version number for a legacy app server. In a throwaway git repo, a settings file with a hard-coded key was fixed in a later commit to read from environment variables. The current file looked clean, but `git log -p` and `git grep` across all commits still showed the old key and an internal database hostname, and the commit metadata showed the author's name and email format.

| Lesson | Detail |
|---|---|
| Deleting a secret is not removing it | Every clone carries the full history. A leaked secret has to be rotated |
| Versions are rare but valuable | When an advert mentions one, check it against known vulnerabilities |
| Keep it about the company | Collect only what the test needs. Contacting staff is social engineering and needs its own scope, and personal data falls under privacy law (PDPA in Thailand) |

### FTP (section 6)

FTP moves files over TCP and is old enough that its basic form encrypts nothing, passwords included. It uses two connections. The control channel on port 21 carries commands and numeric replies, and a separate data channel opens for each listing or file.

| Mode | Who opens the data connection | Effect |
|---|---|---|
| Active | The server connects back to the client | Often blocked by the client's firewall or NAT |
| Passive | The client connects to a high port the server announces | Works through most client firewalls |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as FTP server
    C->>S: control connection, port 21
    S-->>C: 220 and a banner
    C->>S: login
    S-->>C: 230 accepted or 530 refused
    C->>S: PASV
    S-->>C: 227 with an address and port
    C->>S: data connection to that port
    S-->>C: listing or file
```

Server settings decide how exposed it is. In vsftpd the ones to review first are `anonymous_enable` (login without an account), `anon_upload_enable` (strangers can write files) and `chroot_local_user` (keeps users inside their own folder).

I ran vsftpd 3.0.5 in a Debian container with weak settings on purpose:

| What I saw | Lesson |
|---|---|
| I replaced the banner with my own text, and the server's status reply still gave the exact version | Hiding the banner doesn't hide the version, and a banner is only text an admin typed |
| A recursive listing returned just the top level, without an error | vsftpd ignores the option by default, so a short listing can mislead |
| Files starting with a dot were missing from a normal listing | Ask for all files |
| Uploads worked in one folder and failed in another | Folder permissions still apply after the server setting allows writing |
| A username and password were readable in a packet capture | Use SFTP or FTPS for anything that matters |
| The passive reply ended in `156,65` | The port is 156 × 256 + 65 = 40001 |

TFTP is a separate, simpler protocol on UDP 69 with no login and no directory listing, suited only to trusted local networks.

### SMB (section 7)

SMB is the protocol Windows uses to share files and printers, on TCP 445 and the older TCP 139. Samba provides it on Linux. A null session is a connection with an empty username and password, and a server that accepts one may reveal its shares, users, domain and folder paths.

| Tool | Good for |
|---|---|
| `nmap -sV -sC` | Telling Samba from Windows and checking message signing |
| `smbmap` | Listing shares together with the access I have to each |
| `smbclient` | Browsing and copying files. `-c` runs commands without an interactive session |
| `rpcclient` | Asking the server about itself, its domain, users and shares. `-c` takes several queries separated by semicolons |

```mermaid
flowchart LR
    A[Null session accepted?] -- yes --> B[Shares and permissions]
    A -- yes --> C[Domain, users, paths]
    A -- no --> D[Need credentials]
    B --> E[Files that guests can read or write]
```

I ran Samba in a Debian container with weak settings on purpose:

| What I saw | Lesson |
|---|---|
| A share with `browseable = no` was missing from every listing but opened when I asked for it by name | Hidden is not protected |
| Paths came back in Windows style (`C:\srv\...`) from a Linux server | Convert them before using them |
| nmap reported only the major version of Samba | That is too vague to match against known vulnerabilities |
| A listed share refused to open | Seeing a share and reading it are separate permissions |
| Setting `restrict anonymous = 2` and `map to guest = Never` made the same queries fail with access denied | Two settings stopped the null session queries I had used |

### NFS (section 8)

NFS is the Linux and Unix way to share folders over a network. A shared folder is called an export, and a client mounts it so that it looks like a local folder. Version 4 needs only port 2049. Version 3 also uses port 111 to tell clients where its helper services are.

With the common default setting there is no password. The server checks the client's IP address and then trusts the user number (UID) that the client sends.

| Export option | Effect |
|---|---|
| `ro` / `rw` | Read only, or read and write |
| `root_squash` | Root on the client becomes an unprivileged user. This is the default |
| `no_root_squash` | Root on the client stays root on the share |
| `sec=krb5p` | Uses Kerberos logins and encryption |

```mermaid
flowchart LR
    A[Client IP allowed?] -- no --> B[Mount refused]
    A -- yes --> C[Server reads the UID sent by the client]
    C --> D{UID 0 and root_squash?}
    D -- yes --> E[Treated as nobody]
    D -- no --> F[Treated as that UID]
```

I ran an NFS server and a client in two Debian containers:

| What I saw | Lesson |
|---|---|
| Root was refused on a private folder, but a local user created with the owner's UID could read it | `root_squash` limits root only. It does not prove who the user is |
| Mounting the server's root over version 4 showed every export I was allowed to use | One mount can replace several |
| With version 4 only and port 111 closed, `showmount` failed but mounting still worked | A failed `showmount` does not mean nothing is shared |
| `showmount` also listed an export meant for one other address | The list reveals which machines are trusted |
| With `no_root_squash`, a file stayed owned by root and kept its SUID bit | This setting can turn a small foothold into root access |
| Opening files hung just after a server restart | Version 4 waits through a grace period, 90 seconds by default |

To defend it: export to single addresses, use `ro` where possible, avoid `no_root_squash`, use Kerberos, and keep the ports off the internet.

### DNS (section 9)

DNS turns names into addresses. A server is in charge of one or more zones, and a zone can hand part of its names to a child zone with its own settings. Port 53 is used over UDP for normal questions and over TCP for zone transfers.

A zone transfer (AXFR) copies a whole zone to a second name server. When a server allows it for anyone, one request reveals every name and address in that zone.

```mermaid
flowchart LR
    A[Ask for the name servers] --> B[Try a zone transfer]
    B -- allowed --> C[List of names]
    C --> D[Try each child zone too]
    B -- refused --> E[Guess names from a wordlist]
    D -- refused --> E
```

I ran BIND in a Debian container with three `example.com` zones, one of them closed to transfers:

| What I saw | Lesson |
|---|---|
| The parent zone listed its child zones but none of the hosts inside them | Each child zone has to be asked separately |
| Two zones allowed the transfer and the third refused, on the same server | The setting is per zone, so test them all |
| The closed zone still answered questions about single names | A wordlist can find hosts that a transfer won't show |
| A short wordlist missed a host that a longer one found | An empty result can be the fault of the list |
| Leaving out the server address gave no answer | For internal names, the question has to go to the right server |
| `allow-transfer { none; }` stopped the transfer | In practice, allow only the second name server |

### SMTP (section 10)

SMTP sends mail, from a user to a server and between servers. Port 25 is for server to server traffic, and 587 and 465 are for users who log in. Reading mail is a separate job for IMAP or POP3.

The first line a server sends is its banner, which may name the software. A server can also give away usernames, because some commands get a different reply for a real user than for an unknown one.

| Reply code | Meaning in RFC 5321 |
|---|---|
| 220 | Service ready |
| 250 | Action completed |
| 252 | The server can't verify the user, but will accept the message and try to deliver it |
| 421 | The server is closing the connection |
| 502 | Command not implemented |
| 550 | Mailbox unavailable |

```mermaid
flowchart LR
    A[Ask about a made-up name] --> C{Same reply?}
    B[Ask about a likely name] --> C
    C -- no --> D[The server reveals users]
    C -- yes --> E[The reply proves nothing]
```

I ran Postfix in a Debian container with two test users on `example.com`:

| What I saw | Lesson |
|---|---|
| Real users got 252 and a made-up name got 550 | The difference between the replies is the evidence |
| With the server's user check switched off, the made-up name got 252 too | A 252 alone doesn't prove that a user exists |
| Replies slowed down after 10 wrong names, and the server closed the connection after 20 | A real name late in the list can be missed |
| An Nmap script reported no accounts while manual checks showed them | Confirm an empty result by hand |
| With `VRFY` turned off, the recipient check still told real and unknown users apart | Turning off one command doesn't hide the users |
| The server accepted a message with an invented sender and no login | SMTP doesn't check senders by itself, which is why SPF, DKIM and DMARC exist |
| Trusting every network turned the server into an open relay | Relay only for known networks or logged-in users |

### IMAP and POP3 (section 11)

IMAP and POP3 are for reading mail, the opposite of SMTP. IMAP keeps messages on the server and is used on ports 143 and 993. POP3 usually downloads and removes them, on ports 110 and 995. In each pair the higher port is TLS from the start.

The useful first step needs no login. Connecting to the TLS port shows the server's certificate, and its organisation field and hostnames are readable straight away:

```
echo | openssl s_client -connect <server>:993 | openssl x509 -noout -subject -ext subjectAltName
```

I ran this against a self-signed certificate in a container and read back the organisation (`O=`) and the hostnames (`CN=` and the subject alternative names). A certificate is sent before authentication, so this information is exposed to anyone who connects, which is a good reason not to put sensitive internal names in a public certificate.

With a valid username and password, a mail client such as curl can list mailboxes and read messages. Finding those credentials is a separate step and not something this page covers.

| What I saw | Lesson |
|---|---|
| The certificate gave the organisation and hostnames with no login | Read it first on the TLS port |
| The `O=` field and the `CN=`/SAN fields hold different things | One is the organisation, the others are hostnames |

### SNMP (section 12)

SNMP is used to monitor and manage network devices. Values are named by OIDs, dotted numbers like `1.3.6.1.2.1.1.1.0`, and queries use UDP port 161. Versions 1 and 2c authenticate with a community string that travels in clear text; version 3 adds real logins and encryption.

The community string is effectively a password, and `public` and `private` are common defaults. With a read community, a walk of the tree can reveal the admin contact, the software and version, the hostname, the running processes with their command lines, and even the output of scripts an admin has attached with the `extend` directive.

```
snmpwalk -v2c -c <community> <server>
```

I ran Net-SNMP in a container with a read community and a small script attached:

| What I saw | Lesson |
|---|---|
| A wrong community returned a timeout, not an error | Silence can mean a wrong string, not a closed port |
| The contact, version and hostname came straight out of the system branch | Basic device facts need no special access once you have the community |
| A running process showed its full command line | Monitoring data leaks what the host is doing |
| An attached script's output was readable over SNMP | A script result can be read with no shell on the box, so don't expose sensitive ones |
| Versions 1 and 2c send the community in clear text | Prefer v3, and keep 161 off untrusted networks |

### MySQL (section 13)

MySQL is a relational database that listens on TCP port 3306. MariaDB is a fork that uses the same protocol, so the same client talks to both. Websites often keep their users, emails and password hashes in one of them.

A server holds databases, a database holds tables, and a table has columns and rows. Exploring one follows that order:

```mermaid
flowchart LR
    A[Server] --> B[Databases]
    B --> C[Tables]
    C --> D[Columns]
    D --> E[Rows]
```

I ran MySQL 8.4 in a container with a small `library` database and a read-only account that had a weak password:

```sql
SHOW GRANTS;
SELECT town FROM library.members WHERE name LIKE '%Niran%';
```

| What I saw | Lesson |
|---|---|
| Nmap read the exact version with no login | The server sends its version in the first packet, so patching matters more than hiding it |
| An Nmap script listed ten valid usernames, and nine of them didn't exist | Confirm a script's result with a real login |
| Another script found no empty passwords, although one account had one | It tries only a couple of names, so an empty result covers only those |
| The client refused a self-signed certificate before it tried the password | A TLS error says nothing about the credentials |
| A wrong password, an unknown user and a user limited to localhost all got the same error | "Access denied" doesn't tell you which part was wrong |
| The database list left out what the account had no rights to | A short list may only reflect the account's rights |
| The read-only account could read a password stored as plain text | Read access is enough for a leak, so applications should store password hashes |
| The same account was refused when it tried to drop a table | Limited rights reduce the damage from a stolen login |

To protect a server, keep port 3306 on localhost or an internal network, give each application its own account with few rights, and tie that account to a known host.

### MSSQL (section 14)

Microsoft SQL Server is a relational database that listens on TCP port 1433. A helper service on UDP 1434 tells clients which instances are running. It accepts two kinds of account:

| Kind of login | Where the account lives |
|---|---|
| Windows authentication | Windows or Active Directory |
| SQL Server authentication | Inside the database server, such as the built-in `sa` admin |

A client has to use the right mode for the account, so a correct password can still fail. Every server also comes with system databases: `master` for logins and settings, `model` as a template, `msdb` for scheduled jobs and `tempdb` for temporary data.

I ran Azure SQL Edge, which uses the SQL Server 2019 engine, in a container with two databases of my own and a login that could read one of them. It runs on Linux, so I didn't test Windows authentication itself.

| What I saw | Lesson |
|---|---|
| The server put its own name in its messages, even when a login failed | A machine name shouldn't give away what the machine is for |
| Several Nmap scripts crashed while version detection worked | A crashed script says nothing about the target, so use a second tool |
| The login could see the name of a database it wasn't allowed to open | Database names can leak information too |
| Double quotes around text gave an "invalid column" error | T-SQL uses single quotes for text |
| `HOST_NAME()` returned the client's name | Check what a function reports before trusting its result |
| `xp_cmdshell`, which runs system commands, was off even for the admin | Leave it off, because an admin login could otherwise control the whole host |

To protect a server, prefer Windows authentication, disable `sa`, run the service under an account with few rights, and keep port 1433 on the internal network.

### Oracle TNS (section 15)

Oracle databases talk over a network layer called TNS. A client connects to the listener on TCP port 1521, says which database it wants, and the listener passes it on. So reaching an Oracle database takes two steps: find the listener, then find a name it will accept.

A database can be named two ways. A SID names one instance, and a service name names a service the listener publishes. Using the wrong kind gives two different errors, and both of them confirm the listener is running. A modern server wraps a container database around one or more pluggable databases, and the application data sits in a pluggable one.

I ran Oracle Database Free in a container with a low-rights account and tested how it answers:

```sql
SELECT username FROM all_users WHERE oracle_maintained = 'N';
```

| What I saw | Lesson |
|---|---|
| A wrong service name and a wrong SID gave different errors, both proving the listener was up | An error message can confirm a service exists before any password is tried |
| Nmap labelled the listener "unauthorized" | That is the listener refusing a remote status query, which is a hardening setting, not a locked database |
| Nmap's built-in name list missed the real database name | A tool's default wordlist can be out of date, so a current list finds more |
| The same password failed in the wrong case, but the username worked in any case | Oracle passwords are case-sensitive and unquoted names are not |
| A locked account returned its own distinct error | Different errors for "wrong password" and "locked" let someone confirm which usernames are real |
| A normal account could browse the catalog but not the table that holds password hashes | Reading the stored hashes needs a high-privilege role |

To protect it, restrict the listener to local administration, use strong passwords with lockout, remove sample accounts, and keep port 1521 off untrusted networks.

## Tools I got comfortable with

- Filled in as the module goes.

### IPMI (section 16)

IPMI (Intelligent Platform Management Interface) lets administrators manage a server out of band, through a small dedicated controller called a BMC (baseboard management controller). The BMC runs on standby power, so it works even when the server's operating system is off. Vendor versions include HP iLO, Dell iDRAC and Supermicro IPMI, and it listens on UDP port 623.

A BMC can power the machine on and off, open a remote console, mount virtual media and update firmware, so whoever controls the BMC effectively controls the host.

IPMI version 2.0 has a well-known weakness in its RAKP authentication (CVE-2013-4786): the controller returns a salted hash of a valid user's password to any client that asks, before the login finishes. Anyone who can reach UDP 623 can collect that hash for a known username and try to crack it offline with a wordlist. BMCs are also often left on vendor default credentials.

I did not lab this one. Testing IPMI needs a real BMC, and pointing the tools at anything else would be wrong, so this section is written from documentation and the protocol's published weakness.

| Point | Why it matters |
|---|---|
| The controller runs even when the OS is off | You cannot turn it off from inside the operating system, so it needs its own protection |
| Controlling the BMC means controlling the host | Power, console and firmware are all in reach |
| RAKP hands out a password hash before the login finishes | Reaching the port is enough to start cracking offline, so network isolation matters, not just a strong password |
| Vendor default credentials are common | A known factory account can skip the cracking entirely |

To protect it, put BMCs on a separate management network that users and the internet cannot reach, change the default credentials, use long unique passwords because the hash is crackable, and keep the firmware patched.

### Linux remote management protocols (section 17)

This section grouped three ways to reach a Linux host remotely: SSH, Rsync and the old R-services. They sit at very different points on the safety scale.

SSH listens on TCP port 22 and is encrypted, so the enumeration that helps is reading its version banner and the algorithms it offers. A banner grab returns a line like `SSH-2.0-OpenSSH_10.0 Debian-7`, and a tool such as ssh-audit lists the key exchange, ciphers and MACs and flags the weak or deprecated ones. The distribution suffix on the banner maps to a package version, so the patch level leaks even when someone trims the version number.

Rsync listens on TCP port 873 and copies files by sending only the differences. In daemon mode it publishes named shares called modules. The frequent mistake is a module left readable with no authentication, so anyone can list and download its files, and sometimes write to it. The native client lists modules and then their contents:

```
rsync -av --list-only rsync://example.com/
rsync -av --list-only rsync://example.com/<module>/
```

The R-services (rcp, rsh, rexec, rlogin, on TCP ports 512 to 514) are the 1980s Berkeley remote tools. They send data in clear text and authenticate by trust rather than passwords, through `/etc/hosts.equiv` and a user's `~/.rhosts`. An entry that names a host and user grants access with no password, and a wildcard entry trusts anyone from anywhere. They are rare on a modern network, and a real finding when present.

I ran SSH and Rsync in a container and enumerated them with the tools above. I did not run the R-services, because current Debian no longer ships their packages, so I wrote that part from documentation.

| What I saw | Lesson |
|---|---|
| An Nmap script for listing rsync modules returned nothing, while the rsync client listed them | Confirm a service with its native client when a script is silent |
| The SSH banner carried a distribution and package suffix | Hiding the version number alone does not hide the patch level |
| The rsync daemon served a module with no login | An anonymous module is a free file listing, and sometimes a free upload |
| The R-services packages would not install on current Debian | A protocol dropped from the repos is a warning sign when you still meet it live |

To protect a host, drop the R-services in favour of SSH, use key-based SSH with root login disabled, and require authentication on rsync modules while keeping port 873 on an internal network.

### Windows remote management protocols (section 18)

The Windows counterpart of the previous section. Three services let an administrator manage a Windows host, and let an attacker use it once a credential is in hand.

RDP, the Remote Desktop Protocol, listens on TCP port 3389 and gives a full graphical desktop. Before any login it reveals the hostname, the domain or workgroup and the OS build over NTLM, so a single scripted query returns a useful profile of the machine. Whether it requires Network Level Authentication before the session starts is itself worth recording.

WinRM, Windows Remote Management, listens on TCP 5985 for HTTP and 5986 for HTTPS. It is Microsoft's build of the WS-Management standard and it carries remote PowerShell, so a working login usually means command execution.

WMI, Windows Management Instrumentation, works over RPC starting on TCP port 135. It can read almost any system property and run commands, which is why it is a common way to execute code once credentials are known.

I did not lab this section. These are Windows services with no target to point at, a Windows host cannot be stood up in the Linux container I use, and the client tools must only touch an authorised machine. So it is written from documentation.

| Point | Why it matters |
|---|---|
| RDP leaks host, domain and OS build before login | A scan profiles the machine with no credential at all |
| WinRM carries remote PowerShell | One valid login often turns into full command execution |
| WMI runs commands over RPC | Code execution that leaves less of an obvious trace than a new service |
| All three lean on a valid credential | They are low-risk until a password leaks, then high-risk, which is why the weak-credential findings earlier in the module matter |

To protect a host, keep RDP off the internet and behind a VPN with Network Level Authentication on, restrict WinRM and WMI to a management network and to the accounts that need them, prefer WinRM over HTTPS, and watch for logons from unexpected machines.

## How it connects

- Follows [module 12, Network Enumeration with Nmap](12-network-enumeration-nmap.md): Nmap finds the open ports, footprinting is what you do with each service behind them.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
