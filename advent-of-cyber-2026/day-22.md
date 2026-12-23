# Day 22: Indirect prompt injection

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-23 | AI security | An AI assistant that reads outside content |

## What it covered

The dangers of indirect prompt injection: an attacker hides instructions inside content that an AI assistant will read later, such as a web page, an email or a document. The attacker never talks to the assistant. The victim asks a normal question, the assistant reads the planted text while answering, and may follow it.

## How a planted instruction reaches the model

```mermaid
sequenceDiagram
    participant X as Attacker
    participant D as Email, web page or file
    participant U as User
    participant A as AI assistant
    participant T as Tools (mail, files, web)
    X->>D: Hides an instruction in ordinary content
    U->>A: "Summarise my new messages"
    A->>D: Reads the content
    D-->>A: Real text + hidden instruction
    Note over A: Everything arrives as text,<br/>so data can be taken as a command
    A->>T: Acts on it with the user's access
    T-->>X: Private data leaves
    A-->>U: A summary that looks normal
```

## What I learned

| Idea | Short version |
|---|---|
| Where the attack comes from | Direct injection is typed into the chat by the attacker. Indirect injection arrives through content the assistant was asked to read |
| Who gets hurt | In direct injection the attacker is the user. In indirect injection the user is the victim and did nothing unusual |
| Why it works | The model receives its instructions and the content it reads as one stream of text, and has no reliable way to tell which parts are only data |
| Hard to spot | The text can be invisible to a person (white on white, tiny font, HTML comments, metadata) and still be read by the model |
| Access decides the damage | An assistant that can only chat may give a wrong answer. One that can read mail, open files, call APIs or run commands can leak data or take actions with the user's permissions |
| It scales | One poisoned page or shared document can reach every assistant that reads it |

## Background: when it becomes a data leak

This section and the next are background I added after the room. They aren't from the room.

Simon Willison's "lethal trifecta" is a quick way to judge an AI agent. If it has all three of these at once, planted text can turn into stolen data:

| Ingredient | Example |
|---|---|
| Access to private data | Inbox, internal files, customer records |
| Exposure to untrusted content | Incoming email, web pages, uploaded files |
| A way to send data out | Sending mail, loading a remote image or link, calling an API |

A real case is EchoLeak (CVE-2025-32711) in Microsoft 365 Copilot, found by Aim Security and made public in June 2025. A crafted email could make Copilot leak internal data without the user opening the email or clicking anything. Microsoft rated it critical (CVSS 9.3), fixed it on its own servers, and said it knew of no affected customers.

## Background: limiting the damage

The UK's NCSC argues that prompt injection may never be fully fixed the way parameterised queries fix SQL injection, so the design has to assume the model can be fooled.

| Defence | Effect |
|---|---|
| Least privilege for the assistant | It can only reach what the current task needs, so a hijacked one can do less |
| Remove one part of the trifecta | For example, no outbound requests while it handles untrusted content |
| Human approval for risky actions | A person confirms before mail is sent, data is deleted or money moves. The prompt has to show exactly what will happen |
| Mark and separate outside content | Helps the model treat it as data. Lowers the success rate without guaranteeing anything |
| Block automatic links and remote images in output | Closes a common way to smuggle data out |
| Enforce permissions in code | The rule holds whatever the model was talked into |
| Log every tool call | Gives defenders something to detect and investigate |

References: OWASP LLM01:2025 Prompt Injection and LLM06:2025 Excessive Agency, MITRE ATLAS AML.T0051.001 (indirect prompt injection), [NCSC on prompt injection and SQL injection](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection), and Greshake et al. 2023, the [paper on indirect prompt injection](https://arxiv.org/abs/2302.12173).

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 11](day-11.md) was the direct version, typed into the chat. [Day 10](day-10.md) (SQL injection) has the same mix-up of data and instructions, with a proper fix available. [Day 3](day-03.md) (phishing) also starts with a message from a stranger, aimed at a person |
| ISC2 CC | Domain 3 (access control: least privilege) |
| Automotive and OT | Voice assistants that read messages or web results in a car, and AI helpers that read logs or manuals in a plant, both take in untrusted text. Under ISO/SAE 21434 that input belongs in the threat analysis, and the assistant should stay away from safety functions |

[Back to the day list](README.md)
