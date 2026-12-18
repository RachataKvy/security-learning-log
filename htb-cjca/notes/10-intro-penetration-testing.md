# Module 10: Introduction to Penetration Testing

| Status | Area | Updated |
|---|---|---|
| Done, all 21 sections | Offensive | 2026-12-18 |

## Sections

Sections 1 to 21 cover what a penetration test is, the types of test, its benefits, compliance and ethics, how it differs from a vulnerability assessment, how a test is structured and prepared, the skills and methodologies behind it, and seven testing domains (web apps, networks, cloud, physical, social engineering, mobile and reverse engineering). The last three sections are about using the results and working as a tester. All 21 are theory; the reverse engineering notes include a small demo I ran on my own program.

## Key concepts (my words)

All examples on this page run in a throwaway Debian 13 container against small stand-in machines I build there, using `example.com` names and documentation IP ranges. No real host is scanned or contacted.

### What a penetration test is (sections 1 to 3)

A penetration test is an attack on an organisation's systems that the organisation has asked for and signed off. It runs inside an agreed scope and time window and ends with a report of what was found and how to fix it.

Tests are described in two ways. The first is how much the tester knows at the start:

| Type | Tester starts with | Good for |
|---|---|---|
| Black box | Almost nothing | Seeing what an outsider can find |
| Grey box | Some access or documents | A balance of realism and coverage |
| White box | Full access, code and diagrams | The most coverage per hour |

The second is where the tester starts: from the internet (external) or from inside the network (internal). A test can cover one or more domains: web applications, networks, cloud, physical sites, wireless, mobile apps and people.

### Why organisations test (sections 4 and 5)

A test shows which weaknesses can really be used and what they lead to, which helps a team decide what to fix first. It also checks whether the defenders noticed the attack. Many standards expect regular testing, PCI DSS for card payments being the clearest example. Passing a compliance check is a minimum, so a good scope follows the real risk.

### Ethics and permission (section 6)

The tools are the same ones criminals use. The difference is written permission from someone who has the authority to give it, and staying inside the agreed scope. Client data stays confidential, nothing outside the scope gets touched, and a serious finding is reported straight away. In Thailand, access without permission is an offence under the Computer Crime Act, whatever the intent.

### Penetration test or vulnerability assessment (section 7)

| | Vulnerability assessment | Penetration test |
|---|---|---|
| Aim | List known weaknesses | Prove which ones can be exploited and what they give an attacker |
| Method | Mostly automated scanning | Manual work and chaining weaknesses together |
| Result | A rated list | An attack story with evidence and business impact |

### How a test runs (sections 8 and 9)

```mermaid
flowchart LR
    A[Agree scope and rules] --> B[Reconnaissance]
    B --> C[Scanning and enumeration]
    C --> D[Vulnerability analysis]
    D --> E[Exploitation]
    E --> F[Post exploitation]
    F -->|new position| B
    F --> G[Report]
```

Nothing technical starts before the paperwork: a contract, a non disclosure agreement, a written scope, rules of engagement (testing hours, banned techniques, what to do if something breaks), a signed authorisation letter, and contacts for emergencies. Systems hosted by third parties may need their own permission.

### Skills and methodologies (sections 10 and 11)

A tester needs networking, Linux and Windows, web technologies, scripting, and the ability to write a clear report, since the report is what the client actually receives. Published methodologies keep tests consistent and complete:

| Framework | Used for |
|---|---|
| PTES | A general process from pre engagement to reporting |
| NIST SP 800-115 | A government guide to planning and running technical tests |
| OSSTMM | Measurable testing across people, physical, wireless and networks |
| OWASP Web Security Testing Guide and Top 10 | Web applications |
| MITRE ATT&CK | Describing real attacker techniques |

### Testing domains (sections 12 to 15)

| Domain | What gets tested | Typical findings |
|---|---|---|
| Web applications | Inputs, logins, sessions, access between users, business logic | Injection, broken access control, weak sessions |
| Networks | Live hosts, open ports, service versions, movement between segments | Old services, weak protocols, reused passwords |
| Cloud | The customer's own identities, storage, network rules and machines | Public storage, over broad permissions, leaked keys |
| Physical | Doors, badges, staff behaviour, discarded documents | Tailgating, weak locks, unlocked screens |

Cloud testing follows the shared responsibility model. The provider secures its platform and the customer secures what they build on it, so a customer's test covers only the customer's own setup, within the provider's published testing policy. Physical testers carry their signed authorisation letter, because a guard or the police may stop them.

### Social engineering (section 16)

Social engineering tests people and processes. The tester tries to get staff to hand over information, passwords or access through email (phishing), phone calls (vishing), text messages (smishing), a made up role (pretexting) or a tempting object such as a USB stick left in the car park. These tricks lean on authority, urgency, fear and the wish to be helpful.

A test of this kind needs explicit sign off in the scope, often from HR and legal as well, because real employees are involved. The usual flow is to gather public information about the company, build a believable story, run the campaign and record who clicked, who handed over details and who reported it. The report gives rates and weak processes, such as a helpdesk that resets passwords without a callback. Naming individual employees helps nobody, and the reported rate matters as much as the click rate, because it shows whether people know where to send a suspicious message.

| Channel | Example lure | What it measures |
|---|---|---|
| Email | A shared document link that asks for a login on a test domain | Clicks, entered passwords, reports to security |
| Phone | A caller posing as IT asking for a one time code | Whether staff verify the caller |
| In person | A visitor claiming to be from a contractor | Door and visitor procedures |

### Mobile security testing (section 17)

Mobile testing looks at an Android or iOS app from three sides: what it keeps on the phone, how it talks to its servers, and what the server accepts from it. OWASP publishes a standard for what to check (MASVS) and a guide for how to check it (MASTG), and both are the usual reference in a mobile report.

Static analysis means unpacking the app file and reading it without running it, looking at its permissions, its exposed components and any keys or passwords left in the code. Dynamic analysis means running the app on a rooted test phone or an emulator, watching which files it writes, and sending its traffic through an intercepting proxy. Apps that pin their server certificate block that proxy, so testers on a test device often have to switch pinning off first.

| What gets checked | A common finding |
|---|---|
| Data stored on the device | Session tokens saved in a plain text file |
| Network traffic | The app accepts any certificate |
| Platform features | An exposed screen another app can open directly |
| The code itself | Debug builds shipped, or secrets in the package |
| The backend API | The server trusts a price or user ID sent by the app |

The last row matters most in practice. Whatever the app checks on the phone can be changed by the person holding it, so the real controls have to sit on the server.

### Reverse engineering (section 18)

Reverse engineering is working out what a program does from the compiled file, with no source code. Testers use it on desktop clients, mobile apps, firmware and malware samples, usually to find secrets left in the code, checks that can be skipped, or private protocols.

Static analysis reads the file without running it: `file` names the format and CPU, `strings` lists readable text, and a disassembler or decompiler such as Ghidra turns machine code back into assembly or C like pseudocode. Dynamic analysis runs the program, inside an isolated VM if it is untrusted, under a debugger such as gdb so each step can be watched.

I tried this on a small login program I wrote myself, with the password compared in the code. `strings` printed the password straight away. Running `strip` removed the function names but left the password text in place, so stripping a binary hides very little. Reading the disassembly also needs the right CPU in mind: my container runs on ARM64, where a function call is written `bl`, so searching for the x86 `call` instruction found nothing.

### Using the results (section 19)

A test ends in a report, and the report is only worth something if the client acts on it. It usually has a short summary for management, a description of the scope and method, and one entry per finding with its severity, evidence, impact and fix. The client then ranks the findings by severity and by what each system means to the business, gives every finding an owner and a deadline, and fixes the cause rather than the single example the tester found. A retest confirms the fixes, and repeated findings point to habits that need changing, such as missing input validation across a whole codebase. The report itself is sensitive, since it lists exactly how to break in.

### A tester's working week (section 20)

Hands on testing is only part of the job. A tester also prepares access and plans before the window opens, keeps detailed notes and screenshots of every step while testing, tells the client contact straight away about anything critical, and spends a large share of the time writing and reviewing the report. Between projects the time goes into learning new techniques and tools.

### The profession (section 21)

| Stage | Typical work |
|---|---|
| Junior | Parts of a test under a senior's guidance |
| Tester or consultant | Full tests, reports and client contact |
| Senior or lead | Scoping, reviewing other testers' reports, mentoring |
| Specialist | One area in depth, such as web, cloud, Active Directory, hardware or industrial systems |

Common routes in are IT administration or security operations work, entry level certifications followed by practitioner ones, and a public portfolio of write ups and lab work. Clear writing, ethics and steady learning count as much as technical skill.

## How it connects

- Builds on [module 9, Introduction to Web Applications](09-intro-web-applications.md): the web bugs from there are among the first things a test looks for.
- The Linux, Windows, scripting and web modules (4 to 9) are the skills section 10 lists.
- Next is module 11, Pentest in a Nutshell.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
