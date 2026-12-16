# Day 15: Network traffic analysis with Wireshark

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-16 | Network security and traffic analysis | Wireshark |

## What it covered

Network traffic analysis means reading the packets that crossed a network to work out what happened. The room was an introduction to Wireshark on a saved capture file. It covered display filters for HTTP and for the requested URI, using Follow Stream to read a whole conversation as text, and pulling login details out of an HTTP Authorization header. That last part shows why credentials sent over plain HTTP are readable by anyone who can capture the traffic.

## From capture to credentials

```mermaid
flowchart LR
    A[Capture file<br/>thousands of packets] --> B[Display filter: http<br/>only web traffic]
    B --> C[Filter on http.request.uri<br/>the page of interest]
    C --> D[Follow HTTP stream<br/>whole request and response]
    D --> E[Read headers and body]
    E --> F{Authorization:<br/>Basic header?}
    F -- yes --> G[Base64 decode<br/>username:password]
    F -- no --> H[Check the body,<br/>cookies, form fields]
```

The general workflow is to cut the noise first, then read one conversation in full.

## What I learned

| Idea | Short version |
|---|---|
| Capture file | A `.pcap` or `.pcapng` file holding every recorded packet, shown one per row and split into layers (Ethernet, IP, TCP, HTTP) |
| Display filter | Hides packets that don't match; nothing is removed from the file |
| `http` | Keeps only HTTP traffic, which turns thousands of rows into a few |
| `http.request.uri` | Filters on the path the client asked for, combined with `contains` or `==` |
| Follow Stream | Puts one conversation back together and shows request and response as plain text |
| Authorization header | With Basic authentication the client sends `username:password` encoded in Base64 |
| Base64 | An encoding, not encryption. One decode step turns it back into the password |
| The lesson | Plain HTTP exposes headers and bodies to anyone on the path; HTTPS hides them |

### Filter cheat sheet

These are my own generic examples, not the room's values.

| Filter | Shows |
|---|---|
| `http` | HTTP packets only |
| `http.request` | Requests, without the responses |
| `http.request.method == "POST"` | Form submissions and other POSTs |
| `http.request.uri contains "login"` | Requests whose path includes "login" |
| `http.authorization` | Packets that carry an Authorization header |
| `ip.addr == 192.0.2.10` | Traffic to or from one host |

A Basic auth header looks like this (made-up example):

```
Authorization: Basic YWxpY2U6ZXhhbXBsZQ==
```

Decoding the value gives `alice:example`, with no key needed.

## Background: defences

This section is background I added after the room.

| Defence | Why it helps |
|---|---|
| HTTPS on every page, with HSTS | Encrypts headers and bodies and stops the browser falling back to HTTP |
| Never use Basic auth without TLS | Base64 offers no protection on its own |
| Replace clear text protocols (FTP, Telnet, POP3 without TLS) | They leak credentials the same way |
| Session tokens with short lifetimes | A captured token stops working quickly |

Related references: CWE 319 (Cleartext Transmission of Sensitive Information), OWASP Top 10 A02 Cryptographic Failures, and MITRE ATT&CK T1040 (Network Sniffing).

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 7](day-07.md) explained HTTP requests and headers; this day showed them on the wire. [Day 13](day-13.md) is where a SOC analyst would reach for a capture to confirm an alert. |
| HTB CJCA | The next module, Web Requests, covers the same requests and headers from the client side |
| ISC2 CC | Network security (Domain 4) and protecting data in transit (Domain 5) |
| Automotive and OT | CAN and many industrial protocols such as Modbus/TCP also travel in clear text, and Wireshark reads them too. ISO/SAE 21434 and IEC 62443 both ask for data in transit to be protected. |

[Back to the day list](README.md)
