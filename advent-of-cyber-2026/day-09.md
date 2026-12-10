# Day 9: IDOR (Insecure Direct Object Reference)

**Skill area:** Web access control | **Tools:** browser

## What it was about

How a website can expose someone else's private data when you change a value in the web address, such as an ID number.

## What I learned

- Many sites put a reference to the data in the URL, for example an account or order number.
- If the server doesn't check that the logged-in user is allowed to see that record, changing the number shows another person's data. That's an **IDOR**.
- **The bug isn't the number in the URL, it's the missing permission check on the server.** The real fix is to check authorization on every request. Random-looking IDs only make guessing harder.
- IDOR is a type of **Broken Access Control**, the top category in the OWASP Top 10.

## Where it fits

- HTB CJCA: Introduction to Web Applications
- ISC2 CC: identity and access management (authentication vs authorization, least privilege)

[Back to the day list](README.md)
