# Day 7: Web fundamentals

**Skill area:** Web basics | **Tools:** browser

## What it was about

How a web page is built, and how it gets from a server to my browser.

## What I learned

- **Three languages, three jobs.** HTML is the structure (`<html>` wraps the page, `<head>` holds information about it, `<body>` holds what you see). CSS is the look, e.g. `h1 { color: red; }`. JavaScript is the behaviour: what happens when you click or type. Keeping them separate makes a site easier to read and change.
- **Opening a URL takes three steps.** The browser resolves the domain name to an IP address (DNS), connects to that address, then asks for the page with an HTTP request and gets an HTTP response back.
- **HTTP methods say what you want:** `GET` to fetch, `POST` to send data such as a form, `DELETE` to remove something.
- **Headers carry extra information** in both directions: `User-Agent` in the request says which browser or app is asking, and the response has its own headers from the server.

## Where it fits

- HTB CJCA: Web Requests and Introduction to Web Applications
- ISC2 CC: networking domain (DNS, HTTP/HTTPS, the TCP/IP model)

[Back to the day list](README.md)
