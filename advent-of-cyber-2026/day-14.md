# Day 14: Malware types, info stealers and password managers

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-15 | Malware and endpoint security | A safe stand-in info stealer and a password manager, in the room's lab |

## What it covered

Malware is any program written to harm a computer or its user, whether by stealing data, spying, locking files or taking control. The room went through the myths that help malware succeed and the main types of malware. Then it looked closely at one type, the info stealer, and how it lifts the passwords people save in their web browser. A harmless stand-in info stealer showed the attack, and a password manager showed how to stop it.

## Browser store vs password manager

```mermaid
sequenceDiagram
    participant U as User
    participant M as Info stealer
    participant B as Browser password store
    participant OS as OS key service
    participant PM as Password manager vault
    participant A as Attacker server
    U->>M: Runs a fake installer or attachment
    M->>B: Reads the saved logins file
    B-->>M: Encrypted entries
    M->>OS: Asks for the key, as the same user
    OS-->>M: Key handed over, no prompt
    M->>A: Sends usernames, passwords, cookies
    M->>PM: Reads the vault file
    PM-->>M: Locked, encrypted data
    Note over M,PM: The key comes from the master password,<br/>which is not stored on disk
```

The browser does encrypt saved passwords. The catch is that the operating system unlocks them for any program running as the logged-in user, and malware the user ran is exactly that. A password manager's vault needs the master password, which the malware does not have.

## What I learned

| Idea | Short version |
|---|---|
| How malware gets in | Usually through the user: an attachment, a cracked or fake installer, a fake update prompt |
| Myths that help it | "My system doesn't get malware", "antivirus will catch it", "I'd notice", "I have nothing worth stealing" (my wording) |
| Info stealer | Grabs saved passwords, cookies and wallet files, sends them out, often in seconds |
| Why browser passwords fall | Encrypted with a key the OS gives to any process running as you |
| Why cookies matter | A stolen session cookie can skip both the password and MFA |
| Why a password manager holds | The vault key comes from a master password that is not on the disk |
| Its limit | An unlocked vault or a keylogger can still leak secrets, so lock it when idle |

### Malware types

The type list is my own summary of the common types.

| Type | What it does | Common way in |
|---|---|---|
| Virus | Attaches to other files and runs with them | Shared infected files |
| Worm | Spreads across networks by itself | Unpatched services |
| Trojan | Looks useful, hides a harmful payload | Fake or cracked downloads |
| Ransomware | Encrypts files and demands payment | Phishing, stolen remote logins |
| Spyware or keylogger | Watches activity and records keys | Bundled software |
| Info stealer | Takes saved credentials and cookies | Fake installers, malicious ads |
| Remote access trojan | Gives the attacker remote control | Trojans, phishing |
| Rootkit | Hides itself and other malware in the OS | Dropped after a foothold |

## Background: everyday habits and defences

This section is background I added after the room.

| Habit | Why it helps |
|---|---|
| Install software only from official sources | Fake and cracked installers are the main stealer route |
| Keep the OS and browser updated | Closes holes that worms and drive-by downloads use |
| Don't save passwords in the browser | Removes the easiest target |
| Use a password manager with auto-lock | Vault stays encrypted when not in use |
| Turn on MFA, or use passkeys | A stolen password alone stops being enough |
| Use a standard user account day to day | Limits what anything you run can change |

In MITRE ATT&CK terms the attack is T1555.003 (Credentials from Web Browsers) and T1539 (Steal Web Session Cookie), started by T1204 (User Execution).

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 2](day-02.md) introduced password managers; this day showed the attack they defend against. [Day 3](day-03.md) phishing is a common delivery route, and [Day 13](day-13.md) is how a SOC would spot it. |
| ISC2 CC | Malware and threats (Domain 4) and endpoint protection (Domain 5) |
| Automotive and OT | Engineering laptops hold diagnostic, portal and signing credentials. ISO/SAE 21434, UN R155 and IEC 62443 all expect those workstations to be protected. |

[Back to the day list](README.md)
