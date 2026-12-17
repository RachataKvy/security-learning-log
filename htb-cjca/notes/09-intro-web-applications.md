# Module 9: Introduction to Web Applications

| Status | Area | Updated |
|---|---|---|
| In progress, 1 of 17 sections | Foundations | 2026-12-17 |

## Sections

What a web application is and how it differs from a static website and from an installed app; how web apps are distributed; why they are such a common target and how one flaw leads to another.

## Key concepts (my words)

All examples on this page run in a throwaway Debian 13 container against small test pages and servers I build there. Names like `shop.example.com` point at 127.0.0.1 inside that container, so no real site is contacted.

### What a web application is (section 1)

A web application is a program you use through the browser. The browser side (the front end: HTML, CSS and JavaScript) sends HTTP requests, and the server side (the back end: application code and a database) decides what to send back. Webmail, online banking and an online shop all work this way.

```mermaid
flowchart LR
    U[User] --> B["Browser, front end"]
    B -- "request + session cookie" --> W["Server code, back end"]
    W --> D[(Database)]
    W -- "page built for this user" --> B
```

| | Website | Web application |
|---|---|---|
| Content | Same static page for every visitor | Built for each user on each request |
| What you can do | Read | Log in, create, edit, delete, upload |
| Back end | Can be plain files | Code plus a database |
| Attack surface | Small | Every input, page and API |

Compared with an app installed on Windows, macOS or a phone, a web app needs no install, runs anywhere a browser does, and is updated once on the server for everyone. An installed app is faster and can use more of the device. Web apps are shipped either as open source projects anyone can host and read (WordPress is the best known) or as closed products run by a vendor (Shopify, for example).

Because almost every organisation exposes web apps to the internet, they are one of the most common ways in. One small bug often leads to a bigger one: leaked usernames feed a password attack on another login page, reading source code reveals a hidden feature, or an upload form that accepts any file type lets someone run their own code on the server. Testing should cover both logged out and logged in users, and the OWASP Web Security Testing Guide is the usual reference.

I built a small deliberately broken shop in a container to see two access control bugs for myself. In the first, any logged in user could read any other user's record by changing the number in the URL (an IDOR). In the second, the sign up form trusted a field saying what kind of account to create.

```shell-session
$ curl -s -b a.txt http://shop.example.com/api/v1/users/1042
{"name": "bob", "role": "customer", "address": "2 Example Rd"}

$ curl -s -b a.txt -w '[%{http_code}]\n' http://shop.example.com/api/v2/users/1042
not your account
[403]

$ curl -s -d 'username=mallory&password=example&account_type=admin' http://shop.example.com/register
created user 1044 with role admin
```

| What I saw | What it taught me |
|---|---|
| Alice's cookie returned Bob's record | Being logged in (authentication) is different from being allowed to see this object (authorisation) |
| The fixed v2 route answered 403 | The server has to check who owns each object, every time |
| A client chose its own admin role | The server must decide roles itself and ignore fields it never offered |
| A missing or non numeric ID crashed the handler | Bad input handling is a security problem too |
| Sending the field twice still made an admin | Which duplicate wins depends on the framework |
| The old v1 route still leaked after v2 was fixed | Every route and API version needs the same fix |

## How it connects

- [AoC 2026 day 9](../../advent-of-cyber-2026/day-09.md) covered IDOR, which section 1 showed again in my own lab.
- Builds on [module 8, Web Requests](08-web-requests.md): the requests, headers and methods from there are how a browser talks to every web application in this module.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
