# Day 17: Digital forensics on files with command-line tools

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-18 | Digital forensics and file analysis | file, xxd, hexedit, exiftool, strings, binwalk, unzip |

## What it covered

File forensics means finding out what a file really is and what it carries, without trusting its name or extension. The room went through a set of Linux command-line tools, and each one answers a single question. `file` tells you the real type. `xxd` and `hexedit` show the raw bytes. `exiftool` reads the metadata, including GPS position. `strings` finds readable text hidden in binary data. `binwalk` finds files buried inside other files, and `unzip -P` opens a password-protected zip.

The exercise I liked most chained several of these tools together. Text hidden in one file gave a password, a scan of the same file showed an archive tucked inside it, and the password opened that archive to reveal the real content. One file had three layers.

## Peeling a file layer by layer

```mermaid
flowchart TD
    A[Suspicious file] --> B["file: what is it really?"]
    B --> C["xxd / hexedit: raw bytes"]
    C --> D["exiftool: metadata and GPS"]
    C --> E["strings: hidden readable text"]
    C --> F["binwalk: embedded files?"]
    F --> G[Hidden archive]
    E --> H[A password]
    G --> I[Open the archive with the password]
    H --> I
    I --> J[Real content]
```

## What I learned

| Tool | Question it answers | Short version |
|---|---|---|
| `file` | What type is this? | Reads the magic bytes at the start of the file, so a renamed file can't hide its real type |
| `xxd` | What are the raw bytes? | Hex dump with offsets and an ASCII column; good for headers and spotting a second file signature |
| `hexedit` | Can I change the bytes? | Same hex view, but editable, so a broken header can be inspected and fixed |
| `exiftool` | What metadata is inside? | Camera, software, timestamps, author and GPS. With the right output format the GPS position pastes straight into an online map |
| `strings` | Is there hidden text? | Prints every run of printable characters, which can include notes, URLs or passwords |
| `binwalk` | Is another file embedded? | Scans for known file signatures anywhere in the data and reports their offsets |
| `unzip -P` | How do I open a protected zip? | Takes the password as an option instead of prompting for it |

### Generic syntax

These are general forms with placeholder file names, not the room's files or values.

| Command | What it does |
|---|---|
| `file sample.bin` | Report the real file type |
| `xxd sample.bin \| head` | Show the first lines of the hex dump |
| `exiftool photo.jpg` | List all metadata |
| `exiftool -n -GPSPosition photo.jpg` | Print GPS as signed decimal degrees, the format map sites accept |
| `strings -n 8 sample.bin` | Print readable strings at least 8 characters long |
| `binwalk sample.bin` | List embedded file signatures and their offsets |
| `binwalk -e sample.bin` | Extract what it finds into a new folder |
| `unzip -P <password> archive.zip` | Extract a password-protected zip |

## Background: worth knowing

This section is background I added after the room.

| Topic | Note |
|---|---|
| Common magic bytes | JPEG `FF D8 FF`, PNG `89 50 4E 47`, zip `50 4B 03 04` ("PK"), PDF `25 50 44 46`, gzip `1F 8B` |
| Passwords on the command line | `unzip -P` leaves the password in shell history and the process list. Fine in a lab; in real work let `unzip` prompt for it |
| Location leaks | Phone photos often keep GPS in their metadata. `exiftool -all= photo.jpg` strips it before sharing |
| Evidence handling | Work on a copy and hash the original first (`sha256sum`) so you can show it was never changed |

Related references: MITRE ATT&CK T1027 (Obfuscated Files or Information) and T1027.003 (Steganography), and NIST SP 800-86 on forensic techniques in incident response.

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 15](day-15.md) was network forensics and [Day 16](day-16.md) was log forensics; this was the file side. [Day 14](day-14.md) covered malware, where these static checks come first. |
| HTB CJCA | Linux fundamentals: file handling, pipes and reading output from the shell |
| ISC2 CC | Incident response and evidence handling (Domain 2), data security and metadata leaks (Domain 5) |
| Automotive and OT | ECU firmware dumps are analysed the same way: `binwalk` finds the filesystems inside and `strings` finds keys and debug text. ISO/SAE 21434 and UN R155 expect manufacturers to be able to analyse security incidents. |

[Back to the day list](README.md)
