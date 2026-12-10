# Day 7: Web fundamentals

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-08 | Web basics | Browser |

## What it covered

How a web page is put together, and how it gets from a server to my browser.

## The three languages of a page

| Language | Its job | Example |
|---|---|---|
| HTML | Structure | `<html>` wraps the page, `<head>` holds information about it, `<body>` holds what you see |
| CSS | Look | `h1 { color: red; }` turns every top heading red |
| JavaScript | Behaviour | Code that runs when you click, type or load the page |

Keeping them separate makes a site easier to read and to change.

## What happens when I open a URL

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS
    participant S as Web server
    B->>D: What is the IP address of example.com?
    D-->>B: 203.0.113.10
    B->>S: Connect to 203.0.113.10
    B->>S: HTTP request: GET /index.html (headers include User-Agent)
    S-->>B: HTTP response: status, headers, then the page
```

The browser first turns the domain name into an IP address, then connects to it and asks for the page.

## HTTP methods and headers

| Method | Used to |
|---|---|
| `GET` | Fetch a page or some data |
| `POST` | Send data, like a filled-in form |
| `DELETE` | Remove something |

Both the request and the response carry headers. `User-Agent` is a request header that tells the server which browser or app is asking.

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Web Requests, Introduction to Web Applications |
| ISC2 CC | Networking domain: DNS, HTTP and HTTPS, the TCP/IP model |

[Back to the day list](README.md)
