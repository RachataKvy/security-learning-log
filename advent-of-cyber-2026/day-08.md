# Day 8: Directory brute-forcing with Gobuster

**Skill area:** Web reconnaissance | **Tools:** Gobuster

## What it was about

Finding pages and folders on a website that nothing links to, by guessing their names from a wordlist.

## What I learned

- **Gobuster** sends one request for each word in a wordlist and reports which paths exist, based on the HTTP status code that comes back.
- The options I used:
  - `-u`: the target URL
  - `-w`: the wordlist to guess from
  - `-x`: extensions to try as well, so a word like `backup` is also tried as `backup.php` or `backup.txt`
- **"Not linked" doesn't mean "hidden".** If a file is on the server and its name can be guessed, someone will find it.
- It's noisy: every guess is a request in the server's logs, so it should only ever be used on systems you have permission to test.

## Where it fits

- HTB CJCA: Introduction to Web Applications and Footprinting
- ISC2 CC: security operations (this is what reconnaissance looks like from the defender's side)

[Back to the day list](README.md)
