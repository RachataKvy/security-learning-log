# Module 9: Introduction to Web Applications

| Status | Area | Updated |
|---|---|---|
| Done, all 17 sections | Foundations | 2026-12-17 |

## Sections

What a web application is and how it differs from a static website and from an installed app; how web apps are distributed; why they are such a common target and how one flaw leads to another; hosting layouts from one server to many servers and databases, the three tiers, microservices, serverless, and flaws that come from the design itself; what lives in the front end and the back end, and how common developer habits map to the OWASP Top 10; HTML elements, the page tree and the DOM, and URL encoding; CSS rules, which rule wins, the box model and how CSS can still leak data; what JavaScript does in the browser, what it exposes and why the server must not trust it; finding secrets left in page source, comments, hidden fields and scripts; HTML injection and output encoding; the three kinds of cross-site scripting and how to stop them; cross site request forgery, SameSite cookies and CSRF tokens; back end servers, solution stacks and what their banners reveal; web servers and HTTP status codes; relational and NoSQL databases; frameworks, query parameters and SOAP versus REST APIs; the four common back end bugs (broken authentication and access control, file upload, command injection, SQL injection) and how each is fixed; looking up public vulnerabilities for the versions a site reveals, and scoring them with CVSS; a closing recap.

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

### How a web application is laid out (section 2)

A web app can be described three ways: the infrastructure it runs on (which machines, and which database it needs), the components it talks to, and the architecture that ties those components together.

The hosting layouts go from simple to resilient.

| Layout | Trade off |
|---|---|
| Clients talking to a server | The base of everything else |
| App and database on one server | Cheap and simple, but one breach or one outage takes everything on that box |
| Several app servers sharing one database | The data sits on its own server, but that database is still a single point of failure |
| Several app servers and several databases | Survives failures and limits what one breach reaches, at the cost of complexity and keeping data in sync |

I ran the last two layouts in a container with tiny Python app servers, SQLite files and a round robin load balancer. With one shared database, a note saved through one server was read back through the other. With a database per server and nothing copying between them, the same request returned the note on one call and an empty list on the next.

```shell-session
$ curl -s -d 'order 8' localhost:8090/
{"server": "web3", "saved": "order 8"}
$ curl -s localhost:8090/
{"server": "web4", "db": "/tmp/db4.db", "notes": []}
$ curl -s localhost:8090/
{"server": "web3", "db": "/tmp/db3.db", "notes": ["order 8"]}
```

Most designs split the app into three tiers.

```mermaid
flowchart TB
    P["Presentation: what the browser gets (HTML, CSS, JavaScript)"]
    A["Application: handles each request and decides what is allowed"]
    D["Data: stores and returns the data"]
    P <--> A <--> D
```

Behind the application tier there can be a web server, the app's own logic, databases, outside services such as payments or email, and links to the organisation's other systems. Two common ways to build that tier:

| Style | Idea | Why teams pick it |
|---|---|---|
| Microservices | Many small services, each doing one job, talking over APIs | Change, deploy and scale one part at a time; one failure doesn't stop everything |
| Serverless | Functions run on demand by a cloud provider | No servers to patch or scale yourself |

Some bugs come from the design rather than the code. To see one, I put three services behind a gateway that checked a token and who owned the data. The services behind it checked nothing, because only the gateway was supposed to call them.

```shell-session
$ curl -s -w '[%{http_code}]\n' -H 'Authorization: Bearer alice-token' localhost:7000/orders/1042
{"error": "not yours"}
[403]
$ curl -s -w '[%{http_code}]\n' localhost:7002/1042
{"orders": ["laptop"]}
[200]
```

Calling the orders service directly skipped every check, and `ss -ltn` showed it listening on all interfaces. Each service has to check access itself and stay off networks it doesn't need.

### Front end and back end (section 3)

The front end is the HTML, CSS and JavaScript that run in the user's browser. The whole of it is sent to the user, so anyone can read it. The back end is everything on the server that the user never sees.

| Back end piece | What it does | Examples |
|---|---|---|
| Server and operating system | Hosts everything else | Linux, Windows, containers |
| Web server | Accepts HTTP connections | Apache, NGINX, IIS |
| Database | Stores the app's data | MySQL, PostgreSQL, MSSQL, MongoDB |
| Framework | What the app's code is built with | Laravel, ASP.NET, Spring, Django, Express |

For a tester this split decides the approach. Front end code can be read directly. Back end code can only be studied through the requests it accepts and what its responses give away.

Many web bugs come from developers trusting the wrong side, skipping server checks, storing secrets badly or adding security at the end. Those habits line up with the OWASP Top 10 (2021):

| # | Category |
|---|---|
| A01 | Broken Access Control |
| A02 | Cryptographic Failures |
| A03 | Injection |
| A04 | Insecure Design |
| A05 | Security Misconfiguration |
| A06 | Vulnerable and Outdated Components |
| A07 | Identification and Authentication Failures |
| A08 | Software and Data Integrity Failures |
| A09 | Security Logging and Monitoring Failures |
| A10 | Server Side Request Forgery |

To see the client side problem, I built a sign up page whose form checks input in the browser. Version 1 of the API trusted those checks. Version 2 checked again on the server and stored passwords as salted scrypt hashes. Skipping the browser with curl:

```shell-session
$ curl -s -d 'username=<b>x</b>&age=-5&password=123' http://shop.example.com/api/v1/register
registered <b>x</b>
$ curl -s -w '[%{http_code}]\n' -d 'username=<b>x</b>&age=-5&password=123' http://shop.example.com/api/v2/register
bad username
[400]
$ sqlite3 -header -column /tmp/shop.db 'SELECT username, age, substr(password,1,40) AS password FROM users'
username  age  password
--------  ---  ----------------------------------------
<b>x</b>  -5   123
dave      30   correcthorse99
erin      31   scrypt$3abd277707393bccf70ec11342ed492e$
```

| What the run showed | Lesson |
|---|---|
| Version 1 stored a negative age, markup in the name and a three character password | Browser checks are for convenience; only server checks count |
| Version 1 kept passwords readable | Anyone who copies the database gets every password |
| A request for the server's own Python file returned 200 | The code was inside the folder being served (a misconfiguration) |
| The `Server` header named the exact Python version | Responses leak what the back end runs |
| An HTML comment I left in the page reached every visitor | Comments are part of what the user downloads |
| Arabic-Indic digits passed Python's `isdigit()` check | Validate against an exact pattern, then store the converted value |

### HTML, the page tree and URL encoding (section 4)

HTML gives a page its structure. It is made of elements written as tags, such as `<p>text</p>`, and an opening tag can carry attributes such as `href`, `id` (one unique element) or `class` (a group of elements). Comments like `<!-- note -->` don't show on screen, but every visitor downloads them.

Elements sit inside each other, so every page is a tree. I wrote a short page and printed its tree with Python's HTML parser:

```shell-session
$ python3 tree.py page.html
<html>
  <head>
    <title>
      'Example Shop'
  <body>
    <h1 id="top">
      'Welcome'
    <p class="intro">
      'Fresh'
      <b>
        'deals'
      'today.'
    <a href="/search?q=red shoes&size=42">
      'Search'
    <!-- staging copy lives at /old-shop/ -->
```

The browser builds this tree into the DOM, a live version that JavaScript can read and change. That is why the Elements tab in developer tools can differ from View Source. The first shows the page as scripts left it; the second shows what the server sent.

URLs only allow a small set of characters. Anything else, and anything with a job in the URL, is percent encoded as `%` plus the byte in hex. Non ASCII text becomes UTF-8 bytes first, so one Thai letter turns into three codes.

| Character | Encoded | Why |
|---|---|---|
| space | `%20` (or `+` in a query) | Not allowed in a URL |
| `&` | `%26` | Would start a new parameter |
| `#` | `%23` | Would start the fragment, which the browser never sends |
| `%` | `%25` | Starts an encoding itself |
| `é` | `%C3%A9` | Two UTF-8 bytes |
| `ก` | `%E0%B8%81` | Three UTF-8 bytes |

| What the run showed | Lesson |
|---|---|
| curl refused a URL with a raw space and sent nothing | Encode values, or let `--data-urlencode` do it |
| The server log showed `q=red&blue` with no `#top` | An unencoded `&` splits the value and the fragment stays in the client |
| `%253C` decoded once to `%3C` and twice to `<` | Filters that decode a different number of times than the app can be bypassed |
| Python's parser nested two `<p>` tags that a browser would close | Different parsers build different trees from the same broken HTML |
| `<P>` and `<B>` were read as `p` and `b` | Tag names ignore case, so naive filters miss mixed case tags |

### CSS (section 5)

CSS decides how the HTML looks. A rule is a selector followed by declarations in braces:

```css
p.note {
  color: green;
  font-size: 16px;
}
```

The selector picks elements by tag (`p`), class (`.note`), id (`#warn`), attribute (`input[name=token]`) or a mix. When several rules match one element, the browser uses `!important` first, then specificity (inline style beats an id, an id beats classes, classes beat tags), and only then the order in the file.

I loaded a test page in headless Chromium inside a container and read the styles the browser actually applied:

| Element | Rules that matched | Colour applied |
|---|---|---|
| `<p class="note">` | `p` black, `.note` blue, `p.note` green | green |
| `<p class="note" id="warn">` | the same plus `#warn` red | red |
| `<p class="note" style="color: orange">` | the same plus an inline style | orange |

A box I set to `width: 300px` with 10px padding and a 2px border measured 324px, because padding and border sit outside the content width unless `box-sizing: border-box` is set.

Frameworks such as Bootstrap and Tailwind supply ready made styles. Their class names (`btn btn-primary`, for example) also tell a tester which framework and often which version a site uses.

CSS has no logic, yet it still matters for security:

| Observation from the lab | Lesson |
|---|---|
| A paragraph hidden with `display: none` was still in the page source | Hiding something is not the same as removing it |
| A stylesheet with attribute selectors made the browser request `/leak?first=7` for an input whose value began with 7 | Injected CSS can leak values such as tokens with no JavaScript at all |
| My own debug script printed tag text with `insertAdjacentHTML` and the browser rendered it as a real heading | Inserting strings as HTML is HTML injection; text belongs in `textContent` |

### JavaScript (section 6)

JavaScript is the behaviour layer of the front end. It runs in the user's browser, reacts to clicks and typing, changes the DOM without a reload, and calls the back end for data with `fetch` (often called AJAX). The same language also runs on servers through Node.js. Most sites build on a framework or library such as React, Angular, Vue or jQuery, and the file names and versions they leave behind tell a tester what the site runs.

My lab page had an empty list that a script filled from a JSON file. The script was deliberately bad: it carried an API key, used `innerHTML` for one list and `textContent` for another, and hid an admin link with a variable set in the browser.

```shell-session
$ curl -s http://127.0.0.1:8000/ | grep -E 'list|safe'
  <ul id="list"></ul>
  <ul id="safe"></ul>

$ grep -E 'GET /(app|api)' srv.log | cut -d'"' -f2
GET /app.js HTTP/1.1
GET /api/products.json?key=demo-key-0000-not-real HTTP/1.1

$ curl -s -w '[%{http_code}]\n' http://127.0.0.1:8000/admin.html
<h1>Admin panel</h1><p>Refund any order</p>
[200]
```

| What the run showed | Lesson |
|---|---|
| curl saw empty lists, while headless Chromium's DOM had every product | Pages built by scripts need a browser or the Network tab to inspect |
| One product name carried an element with an error handler, and the page title changed when `innerHTML` inserted it | Writing data into the page as HTML lets it run code (DOM based XSS) |
| The `textContent` list showed the same name as harmless text | Insert data as text, never as markup |
| The API key showed up in `app.js` and in the request URL | Anything in front end code belongs to every visitor |
| Reading `app.js` revealed the API path | Script files map out the back end for a tester |
| The admin page answered 200 although the link was hidden | Hiding a link is not access control; the server has to check |

### Sensitive data in the front end (section 7)

Everything the browser receives is the user's copy: the HTML, its comments, hidden form fields and every script file. The browser just doesn't draw some of it. Developers leave test logins, notes, old paths and keys in those places, so reading the source of a page is one of the first checks in any web test. View Source (`Ctrl+U`), the developer tools and curl all show it.

I wrote a PHP login page with leftovers planted in it and pulled them out with a ten line script built on Python's HTML parser:

```shell-session
$ curl -s http://127.0.0.1:8000/login.php | python3 find.py
HIDDEN INPUT: {'type': 'hidden', 'name': 'debug', 'value': 'true'}
COMMENT: TODO: delete demo account before go-live: demo / Winter-Example-42
COMMENT: old reset page: /reset_v1.php
SCRIPT FILE: /login.js
```

| What the run showed | Lesson |
|---|---|
| `grep '<!--'` printed only the first line of a comment that spanned three lines | A parser or a full read beats a one line grep |
| Searching for the word "password" missed the leaked login, which the comment called a demo account | Read comments yourself; leaks rarely use the word you search for |
| A comment inside the PHP code never reached the browser | Only what the server sends can leak this way |
| The hidden `debug` field travelled with the form | Hidden fields are visible and editable by the user |
| The script file had its own comment with an override code | Open every script the page loads |

The fix is to strip comments in the build, keep credentials and internal paths out of anything the browser gets, and remove test accounts before going live.

### HTML injection (section 8)

HTML injection happens when input from a user is put into a page without being cleaned, so the browser treats it as markup. It can happen on the server (a template that prints the value straight into the HTML) or in the browser (a script that writes it with `innerHTML`). An attacker can deface the page, add links that look like part of the site, or draw a fake login form inside the real site. When the injected markup also runs JavaScript, the bug is called cross site scripting, the next section.

My test page greets the user with the `name` value from the URL twice: once through `innerHTML` (`#msg`) and once through `textContent` (`#safe`). A short script copies what a visitor would actually see in `#msg` into the page title, so headless Chromium can report it.

```shell-session
INPUT: <b>Alice</b>
<title>SEEN[Hello, Alice]</title>
<p id="msg">Hello, <b>Alice</b></p>
<p id="safe">Hello, &lt;b&gt;Alice&lt;/b&gt;</p>

INPUT: <h1 style="color:red">SITE HACKED</h1>
<title>SEEN[Hello, SITE HACKED]</title>
<p id="msg">Hello, <h1 style="color:red">SITE HACKED</h1></p>
<p id="safe">Hello, &lt;h1 style="color:red"&gt;SITE HACKED&lt;/h1&gt;</p>

INPUT: <script>document.title="ran"</script>
<title>SEEN[Hello,]</title>
<p id="msg">Hello, <script>document.title="ran"</script></p>
<p id="safe">Hello, &lt;script&gt;document.title="ran"&lt;/script&gt;</p>
```

| What the run showed | Lesson |
|---|---|
| Tags in the name became real bold text and a red heading | The page trusted input as markup |
| The same input through `textContent` stayed visible as text | Insert user data as text |
| A `<script>` block inserted by `innerHTML` did not run | Browsers skip those scripts, but other ways to run code exist, so this is no defence |
| A form pointing at an outside address appeared as a working login box | HTML injection alone is enough for phishing inside a trusted site |
| An unclosed tag was closed by the browser | Half a payload still works |
| PHP's `htmlspecialchars` printed the tags as text while a plain `echo` rendered them | Encode on output, on the server as well as in scripts |

### Cross-site scripting (section 9)

Cross-site scripting (XSS) is HTML injection where the injected markup runs JavaScript in the victim's browser, as if the site itself wrote it. That script runs with the victim's session, so it can read the page, read cookies that lack the `HttpOnly` flag, act as the user or draw a fake form. It comes in three forms:

| Type | Where the payload lives | Who it reaches |
|---|---|---|
| Reflected | In the request, echoed straight back in the response | Someone who opens a crafted link |
| Stored | Saved on the server (a comment, a profile) | Everyone who views that page |
| DOM based | The page's own script reads part of the URL and writes it into the page | Someone who opens a crafted link; the server never sees it |

I built one of each in a container and loaded them in headless Chromium. To keep the lab harmless, every payload only set the page title to a marker I read back, instead of touching a cookie or sending anything out.

```shell-session
=== Reflected: input echoed into the page body ===
<title>FIRED</title>        <- the stubbed alert ran, so the handler fired
You searched for: [image element with a failing source + onerror]   <- rendered as a real tag
Safe: [the same text, HTML-encoded]                                 <- shown as plain text

=== DOM based: value taken from the URL fragment ===
<title>FIRED</title>        <- fired again, server never involved
```

| What the run showed | Lesson |
|---|---|
| The marker fired in the reflected, attribute and DOM cases | Any place that reflects input unescaped can run script |
| The `Safe` line, printed with PHP `htmlspecialchars`, stayed text | Output encoding for the right context is the core fix |
| A broken image's `onerror` fired every time | Blocking only `<script>` is not enough; event handlers run too |
| A payload landing inside an attribute needed to close that attribute first | The break-out depends on where the input lands |

Defences stack: encode on output for the exact context, set session cookies `HttpOnly` so script can't read them, and a Content-Security-Policy that blocks inline and injected scripts. Frameworks that auto-escape, and using `textContent` instead of `innerHTML`, remove most of the sinks.

### Cross site request forgery (section 10)

Cross site request forgery (CSRF) gets a logged in user's browser to send a request the user never meant to send. A page on another site submits a hidden form or opens a link, the browser attaches the user's cookies on its own, and the target site carries out the action because the request looks authenticated. Unlike XSS, the attacker can't read the response. They can only cause the action, so the targets are things like changing an email address or a password.

A request is forgeable when it changes something, when cookies are the only proof of who sent it, and when every value in it can be guessed. The [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) puts the defences in this order:

| Defence | Idea |
|---|---|
| The framework's built in protection | Use it before writing your own |
| Synchronizer token | A random value per session placed in each form and checked on every state changing request |
| Signed double submit cookie | The stateless version, with the token tied to the session by an HMAC |
| Fetch Metadata and `Origin` | Reject state changing requests that the browser labels as cross site |
| `SameSite` cookies | Defence in depth, set explicitly |
| No state changes over GET | GET should only read |

It also warns that XSS on the same site can get past every one of these.

I built a toy account app and a second site in a container, both on 127.0.0.1 under different names, and let headless Chromium play the logged in user. The only change at stake was the display email of my own test account.

| Case | Cookie reached the app | Email changed |
|---|---|---|
| No `SameSite` attribute, cookie a few seconds old, cross site form POST | yes | yes |
| `SameSite=Lax`, cross site form POST | no | no |
| `SameSite=Lax`, cross site link to a GET that changes the email | yes | yes |
| `SameSite=Strict`, the same link | no | no |
| No attribute, cookie older than two minutes, cross site form POST | no | no |
| Fixed endpoint that checks a per session token, guessed token | yes | no |

| What the run showed | Lesson |
|---|---|
| Chromium treats a cookie with no attribute as Lax, but still sent a fresh one on a cross site POST | Chrome keeps a two minute grace period for such cookies, so set `SameSite` explicitly |
| `Lax` let the GET through | A GET that changes state stays open to CSRF |
| The token check refused the request even though the cookie arrived | The token is what actually stops the forgery |
| The app never saw a `Sec-Fetch-Site` header | Browsers send it only to secure origins, so plain http setups need the `Origin` fallback |

### Back end servers and solution stacks (section 11)

The back end server is the machine and operating system that run the web server, the database and the application code. It can be physical, a virtual machine or a container, in the cloud or on site. A solution stack is the set of parts that run together on it. [Wikipedia](https://en.wikipedia.org/wiki/Solution_stack) defines it as "a set of software subsystems or components needed to create a complete platform", and the common ones are named by their initials:

| Stack | Parts |
|---|---|
| LAMP | Linux, Apache, MySQL or MariaDB, PHP (or Perl, Python) |
| LEMP | Linux, nginx, MySQL or MariaDB, PHP |
| MAMP | macOS, Apache, MySQL or MariaDB, PHP |
| XAMPP | Cross platform bundle of Apache, MariaDB, PHP and Perl |
| MEAN, MERN | MongoDB, Express, Node.js, with Angular or React on the front |

For a tester the stack decides which default files, database syntax and known vulnerabilities are worth checking. I installed a real LAMP stack in a container (Apache 2.4.72, PHP 8.4.28, MariaDB 11.8.9) and looked at it from outside:

```shell-session
$ curl -sI http://127.0.0.1/ | grep -iE '^(server|x-powered-by)'
Server: Apache/2.4.72 (Debian)
X-Powered-By: PHP/8.4.28
```

After setting `ServerTokens Prod`, `ServerSignature Off` and `expose_php = Off`:

```shell-session
$ curl -sI http://127.0.0.1/ | grep -iE '^(server|x-powered-by)'
Server: Apache
```

| What the run showed | Lesson |
|---|---|
| Two headers and the 404 page named the web server, the language and their exact versions | Default installs announce their stack |
| After hardening, a `.php` page still answered | File extensions and behaviour give the stack away even without banners |
| The database listened on 127.0.0.1 only while Apache listened on every interface | The database should never face the network directly |

### Web servers and status codes (section 12)

A web server accepts HTTP and HTTPS connections, reads each request and sends back a response. It serves static files itself and passes dynamic work to the application code or to another server behind it. Apache (extended with modules), NGINX (light, and very common as a reverse proxy) and Microsoft's IIS on Windows Server are the big three.

Every response starts with a status code. The first digit gives the family: 1xx informational, 2xx success, 3xx redirect, 4xx client error, 5xx server error. I ran Apache 2.4.72 and nginx 1.26.3 side by side in a container and configured them to produce real codes:

| Code | Meaning | How I produced it |
|---|---|---|
| 200 | OK | A normal page |
| 301 | Moved Permanently | Asking for a folder without its trailing slash |
| 401 | Unauthorized | A folder behind Basic authentication, no credentials |
| 403 | Forbidden | An nginx location set to deny everyone |
| 404 | Not Found | A path that doesn't exist |
| 405 | Method Not Allowed | `DELETE` or `POST` on a static file, or a made up method |
| 500 | Internal Server Error | A PHP file calling a function that doesn't exist |
| 502 | Bad Gateway | nginx proxying to a port where nothing listens |

| What the run showed | Lesson |
|---|---|
| 401 and 403 look alike but mean different things | 401 asks who you are; 403 refuses whoever you are |
| A 502 came from a perfectly healthy nginx | A proxy sits in front, so there is a second server to learn about |
| The default 404 pages looked different on each server | Error pages fingerprint the server even when headers are trimmed |
| A made up method got 405 rather than 400 | Each server reacts to odd input in its own way |

### Databases (section 13)

The database keeps everything a web app has to remember. The back end code connects to it with its own account, sends queries and builds pages from the results. There are two broad families.

| | Relational (SQL) | Non relational (NoSQL) |
|---|---|---|
| Shape | Tables of rows and columns with a fixed schema | Key and value pairs, JSON documents, wide columns or graphs |
| Links | Primary and foreign keys joined in queries | Usually nested inside one record |
| Checks done by the database | Types, uniqueness, references | Few or none |
| Examples | MySQL, MariaDB, PostgreSQL, MSSQL, Oracle, SQLite | MongoDB, Redis, Cassandra, Elasticsearch, Neo4j |

I put the same users and posts into SQLite and into Redis inside a container.

```shell-session
sql> INSERT INTO users VALUES (3,'alice','Another Alice')
     ERROR: IntegrityError UNIQUE constraint failed: users.username
sql> INSERT INTO posts VALUES (4, 99, 'orphan post', '2026-12-09')
     ERROR: IntegrityError FOREIGN KEY constraint failed
redis> SET user:3 just some text, no structure at all
     OK
```

The same input `x' OR '1'='1` went into two versions of a lookup query:

```shell-session
sql> SELECT username FROM users WHERE username = 'x' OR '1'='1'
     ('alice',)
     ('bob',)
sql> SELECT username FROM users WHERE username = ? ("x' OR '1'='1",)
```

| What the run showed | Lesson |
|---|---|
| SQLite refused a duplicate name, a post for a user that doesn't exist and an unknown column | A schema catches bad data before it is stored |
| Redis stored plain text where JSON had been | With no schema, the application has to do the checking |
| Pasting input into the query string returned every user | That is SQL injection; placeholders keep input as data |
| SQLite stored a number in a text column and "not a date" in a date column, and enforced foreign keys only after `PRAGMA foreign_keys = ON` | Database rules vary by product and setting, so check what is really enforced |
| Redis had no password and stayed private only because it listened on 127.0.0.1 | Databases left open on the network are a classic source of leaks |

### Frameworks and APIs (section 14)

A web framework gives developers ready parts for the back end: URL routing, database access, sessions, templates and some built in protections. Laravel (PHP), Express (Node.js), Django (Python) and Rails (Ruby) are common, and their cookie names and error pages often reveal which one a site uses.

An API is a defined way for one program to ask another for data or an action. The simplest way to pass it arguments is a query string such as `?id=3`. Web APIs mostly come in two styles:

| | SOAP | REST |
|---|---|---|
| Format | XML envelope | Usually JSON |
| Where the action is named | Inside the XML body | URL path plus HTTP method |
| URLs | Often one endpoint for everything | One URL per resource |
| Contract | Strict, described in a WSDL file | Looser, often an OpenAPI document |

I wrote one small endpoint in each style with PHP and queried them with curl.

```shell-session
$ curl -s http://127.0.0.1:8000/api/users/2
{"name":"bob","role":"customer"}
$ curl -s -X DELETE http://127.0.0.1:8000/api/users/2
{"deleted":2}
$ curl -s -H 'Content-Type: text/xml' --data '<soap:Envelope ...><GetUser><id>3</id></GetUser>...' http://127.0.0.1:8000/soap.php
...<GetUserResponse><name>carol</name></GetUserResponse>...
```

| What the run showed | Lesson |
|---|---|
| The same parameter sent twice gave PHP's last value | Two layers can read different values from one request |
| A parameter sent as an array (`id[]=1`) crashed the script with a 500 | Unexpected types are a cheap way to find fragile code |
| An unknown id was echoed back into the error message as HTML | Error messages that repeat input are an injection point |
| Counting through ids, or calling the list endpoint, returned every user | Sequential ids without an ownership check leak data |
| `PUT` and `DELETE` worked with no login at all, while `PATCH` gave 405 | Test every method on every route, since write methods are often forgotten |

### Common back end vulnerabilities (section 15)

Front end bugs hurt other users in their browsers. Back end bugs hurt the server: its database, its files and its operating system. They nearly all start the same way, with the back end taking something the user sent and using it directly.

```mermaid
flowchart LR
    U["User input"] --> A{Where it ends up}
    A -->|"login or permission check"| B["Broken authentication<br/>or access control"]
    A -->|"saved as a file the server can run"| F[Malicious file upload]
    A -->|"inside a shell command"| C[Command injection]
    A -->|"inside an SQL query"| S[SQL injection]
```

| Bug | What goes wrong | OWASP Top 10 (2021) |
|---|---|---|
| Broken authentication | The app can be convinced I am another user | A07 |
| Broken access control | I am logged in as myself but can reach things my role should not | A01 |
| Malicious file upload | The upload check is fooled and the server later runs my file | A04 |
| Command injection | Shell characters in my input add commands of my own | A03 |
| SQL injection | Quotes and keywords in my input change the query | A03 |

I wrote a tiny PHP app with users alice, bob and carol, put each bug in on purpose, and tried it with curl. A few lines from the run:

```shell-session
$ curl -s --data-urlencode "username=carol' -- " -d 'password=x' http://127.0.0.1:8000/login.php
Welcome carol (role admin)
$ curl -s -b 'role=admin' http://127.0.0.1:8000/admin.php
Admin panel: 3 users, export button here
$ curl -s 'http://127.0.0.1:8000/ping.php?ip=127.0.0.1|id'
uid=0(root) gid=0(root) groups=0(root)
```

| What the run showed | Lesson |
|---|---|
| The classic always-true login (`' or '1'='1`) logged me in as the first row in the table, which was not the admin | An injected condition returns every row and the app picks one; naming a user and commenting out the rest is more precise |
| The same login payload against a prepared statement failed | Sending the query and the data separately is the real fix for SQL injection |
| A numeric parameter with no quotes was injectable too | SQL injection is about where input lands, not only about quote characters |
| Changing a role cookie opened the admin page | Roles kept on the client can be edited; keep them in the server session |
| An upload check that read only the Content-Type header let a `.php` file through, and the server ran it | The client writes that header; check extensions and contents on the server and store uploads where scripts cannot run |
| `;`, `&&`, a newline and `\|` each added a command after ping; `$( )` ran one inside its argument | Any shell metacharacter works; validating the input as an IP address and quoting it with `escapeshellarg` stopped all of them |
| An injected command changed what the rest of the developer's pipeline printed | Odd output is often the first sign an injection ran, and some injections print nothing at all |

### Public vulnerabilities and CVSS (section 16)

Section 15 covered bugs in an app's own code. Most sites also run shared code (the web server, a framework, plugins), and when a bug in shared code is disclosed it gets a CVE number such as `CVE-2021-44228`. Anyone still on the affected version is exposed, so a tester reads the versions a target reveals (headers, error pages, page source) and looks each one up in Exploit DB, the Rapid7 database or NVD. Bugs that allow remote code execution come first. Exploit code from the internet gets read before it is run, and only ever runs in a lab.

```mermaid
flowchart LR
    A["Versions the target reveals"] --> B["Search CVE and exploit databases"]
    B --> C{Known exploit for this version?}
    C -->|yes| D["Check it matches, test in a lab"]
    C -->|no| E["Look for bugs in the custom code"]
    B --> F["CVSS score: how severe"]
```

CVSS gives each vulnerability a 0 to 10 score from two halves: how easy it is to exploit (network or local, complexity, login needed, user click needed) and what it does to confidentiality, integrity and availability. Version 2 and version 3 use different rating bands:

| Rating | CVSS v2 | CVSS v3 |
|---|---|---|
| None | | 0.0 |
| Low | 0.0 to 3.9 | 0.1 to 3.9 |
| Medium | 4.0 to 6.9 | 4.0 to 6.9 |
| High | 7.0 to 10.0 | 7.0 to 8.9 |
| Critical | | 9.0 to 10.0 |

To understand the numbers I wrote a small calculator for the v2 and v3.1 base score formulas in the FIRST specifications. I checked it against scores NVD publishes, then changed one metric at a time on made-up vectors:

```shell-session
$ python3 cvss.py 'CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H' 'CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H' 'CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N' 'AV:N/AC:L/Au:N/C:C/I:C/A:C'
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H     ->  9.8 CRITICAL (impact 5.9, exploitability 3.9)
CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H     ->  7.2 HIGH     (impact 5.9, exploitability 1.2)
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N     ->  7.5 HIGH     (impact 3.6, exploitability 3.9)
AV:N/AC:L/Au:N/C:C/I:C/A:C                       -> 10.0 HIGH     (impact 10.0, exploitability 10.0)
```

| What the run showed | Lesson |
|---|---|
| Requiring an admin login dropped a 9.8 to 7.2 | Exploitability counts as much as damage |
| A read-only data leak still rated High | Confidentiality alone can be severe |
| The worst possible v2 vector is 10.0 and only "High" | Critical exists only from v3 on, so a score always needs its version |
| The same CVE often has a different score in v2 and v3, and NVD can list a second score from the vendor | Quote the version and the source with every score |
| NVD's API returned a metric block my parser did not expect and it crashed | Real data has more shapes than the documentation example |

### Wrap-up (section 17)

A short closing section with no exercise. Looking back, the module went from what a web app is, to what runs in the browser and how that breaks, to what runs on the server and how that breaks. Every bug in it, from leaked comments to SQL injection, comes back to the same rule: the server must not trust anything the client sends, including cookies, headers, uploaded files and the JavaScript that checked the input first.

| Sections | Bugs | Fixes I saw work |
|---|---|---|
| 7 to 10 | Data left in the page, HTML injection, XSS, CSRF | Keep secrets on the server, encode output, avoid `innerHTML` with input, CSRF tokens and SameSite cookies |
| 11 to 14 | Version leaks, unprotected API methods, guessable ids | Hide versions, check access on every route and method |
| 15 | Broken authentication and access control, file upload, command injection, SQL injection | Server side sessions, upload allow lists, input validation and quoting, prepared statements |
| 16 | Known vulnerabilities in shared components | Patch, and rank fixes by severity and by whether they are exploited |

## How it connects

- [AoC 2026 day 9](../../advent-of-cyber-2026/day-09.md) covered IDOR, which section 1 showed again in my own lab.
- Builds on [module 8, Web Requests](08-web-requests.md): the requests, headers and methods from there are how a browser talks to every web application in this module.
- Leads into module 10, Introduction to Penetration Testing, where these bugs become things to look for in a structured test.

<!-- Rules: no section answers, no copied module text or screenshots, nothing about the exam. -->
