# Module 8: Web Requests

| Status | Area | Updated |
|---|---|---|
| Done, all 8 sections | Foundations | 2026-12-16 |

## Sections

What HTTP is, the parts of a URL, how a browser gets from a typed name to a rendered page, and sending requests with `curl`; HTTPS, the TLS handshake, the redirect from HTTP and how `curl` handles certificates; the parts of a request and a response, read with `curl -v`, by hand with `nc`, and in the browser's developer tools; the five groups of headers and setting them with curl; request methods and status codes; GET with query strings and Basic authentication, and repeating a page's request with curl; POST, form logins, session cookies and JSON bodies; CRUD operations on a REST API.

## Key concepts (my words)

All examples below ran in a throwaway Debian 13 container against a small test server I wrote. The name `shop.example.com` points at 127.0.0.1 inside that container, so no real site was contacted.

### HTTP, URLs and curl (section 1)

HTTP is the protocol most web traffic uses. A client such as a browser or `curl` sends a request for a resource (a page, an image, a file), and the server sends back a response with a status and the content. Plain HTTP listens on port 80 by default and travels as readable text.

A URL tells the client where that resource is. This is my own example URL broken into its parts:

```
http://alice:secret@shop.example.com:8080/orders.php?id=7&view=full#totals
```

| Part | In my example | What it does |
|---|---|---|
| Scheme | `http://` | Which protocol to speak |
| User info | `alice:secret@` | Optional credentials, rarely used |
| Host | `shop.example.com` | Name or IP of the server |
| Port | `:8080` | Optional; defaults to 80 for http and 443 for https |
| Path | `/orders.php` | Which resource; defaults to `/` |
| Query string | `?id=7&view=full` | Parameters as `name=value` pairs joined by `&` |
| Fragment | `#totals` | A position inside the page, used by the browser and never sent to the server |

Before any HTTP is sent, the name has to become an IP address. The computer checks its own cache and its hosts file first (`/etc/hosts` on Linux) and only asks a DNS server if those don't know the name. Then it connects to that IP and asks for the path.

```mermaid
sequenceDiagram
    participant B as Browser or curl
    participant H as Cache and hosts file
    participant D as DNS server
    participant W as Web server
    B->>H: Do I know shop.example.com?
    alt found locally
        H-->>B: IP address
    else not found
        B->>D: Where is shop.example.com?
        D-->>B: IP address
    end
    B->>W: GET / HTTP/1.1
    W-->>B: HTTP/1.1 200 OK and the page
```

`curl` sends requests from the command line and prints the raw response instead of rendering it. The options I used most:

| Option | Does |
|---|---|
| (none) | Prints the response body |
| `-O` | Saves to a file named after the remote file |
| `-o name` | Saves to a file with the name you give |
| `-s` | Hides the progress meter and error text |
| `-i` | Shows the response headers and the body |
| `-I` | Shows the headers only, using a HEAD request |
| `-v` | Shows the full request and response, prefixed with `>` and `<` |
| `-h` | Short help; `--help all` lists every option |

The verbose view was the most useful. It showed that the fragment never leaves the client, and that putting `user:password@` in a URL turns into an `Authorization: Basic` header, which is only Base64 and decodes straight back to the password. The output below is trimmed to the request:

```shell-session
$ curl -sv 'http://alice:secret@shop.example.com:8080/orders.php?id=7&view=full#totals' -o /dev/null
* Server auth using Basic with user 'alice'
> GET /orders.php?id=7&view=full HTTP/1.1
> Host: shop.example.com:8080
> Authorization: Basic YWxpY2U6c2VjcmV0
> User-Agent: curl/8.14.1
> Accept: */*
```

Things that caught me out when I tried edge cases:

| What I ran | What happened | Lesson |
|---|---|---|
| A URL with `&` and no quotes | The shell cut the URL at `&`, ran curl in the background and treated the rest as a separate command | Always put URLs in single quotes |
| A request for a missing page | curl printed the 404 body and still exited with 0 | Add `-f` in scripts so HTTP errors give a non zero exit code |
| A page that redirects | curl printed the short redirect body and stopped | Add `-L` to follow redirects |
| Square brackets in a query | curl sent one request per value in the range | curl treats `[1-2]` as a pattern; `-g` turns that off |
| `-O` on a URL ending in `/` | curl 8.14 saved it as `curl_response` | Give a name with `-o` when the URL has no file name |
| `-v` with output redirected to a file | Only the body went into the file | The verbose lines go to stderr |

### HTTPS (section 2)

HTTPS is ordinary HTTP carried inside TLS. TLS encrypts the traffic, stops it being changed on the way, and proves the server's identity with a certificate. The default port is 443.

To see the difference for myself, I sniffed the same request (with a username and password in a Basic auth header) on the loopback interface with `tcpdump`. Over HTTP the capture showed the request line, the `Authorization` header and the page. Over HTTPS the header and the page were gone from the capture, but the host name `shop.example.com` still showed up once. The client sends it unencrypted in the first handshake message (the SNI field) so the server can pick the right certificate. HTTPS hides what you send, but an observer can still tell which site you went to.

A typical visit goes like this:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /login over plain http, port 80
    S-->>C: 301 Moved Permanently, Location https://...
    C->>S: TLS Client hello
    S-->>C: Server hello and certificate
    Note over C: Is the certificate trusted, for this name, in date?
    C->>S: Encrypted GET /login
    S-->>C: Encrypted 200 OK and the page
```

That first plain HTTP request is the weak point. Someone in the middle can answer it themselves and keep the victim on plain HTTP while they talk HTTPS to the real site, which is called a downgrade attack. HSTS, a response header that tells the browser to use only HTTPS for that site from then on, closes the gap.

`curl` speaks HTTPS on its own and checks the certificate. My test server used a self-signed certificate, so curl refused with exit code 60. The options that matter:

| Option | Does |
|---|---|
| `-k` | Skips the certificate check. The traffic is still encrypted, but you can no longer be sure who is on the other end |
| `--cacert file` | Trusts one specific certificate and keeps every other check (my addition, the cleaner fix) |
| `-L` | Follows the redirect from http to https |
| `-v` | Prints the handshake steps and the certificate's subject, issuer and dates |

Edge cases from the run:

| What I ran | What happened |
|---|---|
| `-L` on a redirect to a self-signed HTTPS page | The redirect was followed, then exit 60 at the certificate check. `-Lk` worked |
| `https://` against a plain HTTP port | Exit 35, "wrong version number" |
| `http://` against an HTTPS port | Exit 56, connection reset |
| `-v` together with `-k` | Still printed that the certificate was self-signed, "continuing anyway" |

### Requests and responses (section 3)

In HTTP/1.x a request and a response have the same shape: a first line, some `Name: value` header lines, an empty line, and then an optional body.

| | First line | Then |
|---|---|---|
| Request | Method, path, version, as in `GET /index.html HTTP/1.1` | Headers such as `Host` and `User-Agent`, an empty line, a body if data is being sent |
| Response | Version, status code, reason, as in `HTTP/1.1 200 OK` | Headers such as `Content-Type` and `Server`, an empty line, the page or file itself |

I installed Apache in a test container and watched one exchange with `curl -v`. Lines starting with `>` were sent and lines starting with `<` were received:

```shell-session
$ curl -v http://shop.example.com/
> GET / HTTP/1.1
> Host: shop.example.com
> User-Agent: curl/8.14.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: Apache/2.4.72 (Debian)
< Content-Length: 22
< Content-Type: text/html
<
<h1>Example Shop</h1>
```

(I trimmed a few response headers.) The `Server` header names the software and its exact version, which helps anyone looking for a known vulnerability. Setting `ServerTokens Prod` in Apache cut it down to just `Server: Apache` in my test.

Since HTTP/1.1 is plain text, I could also type the request myself and pipe it into `nc`. That made the format rules obvious, because breaking them got clear errors from Apache:

| What I sent | Apache answered |
|---|---|
| A correct request with CRLF line endings | `200 OK` and the page |
| HTTP/1.1 without a `Host` header | `400 Bad Request` |
| Lines ending in `\n` only | `400 Bad Request` |
| The method in lowercase (`get`) | `501 Not Implemented`, because methods are case sensitive |
| Headers with no empty line after them | Nothing, the server kept waiting |

In a browser, the same information is in the developer tools: open them with F12, go to the Network tab and reload. Each row is one request, and clicking it shows the request and response headers and the body. A web proxy such as Burp Suite or OWASP ZAP goes one step further and can stop a request and change it before it is sent.

### Headers (section 4)

Headers are the `Name: value` lines between the first line and the empty line. They describe everything about a message except the content itself. They fall into five groups:

| Group | Examples | About |
|---|---|---|
| General | `Date`, `Connection` | The message itself, in either direction |
| Entity | `Content-Type`, `Content-Length`, `Content-Encoding` | The body: its format, size and compression |
| Request | `Host`, `User-Agent`, `Referer`, `Accept`, `Cookie`, `Authorization` | Who is asking, from where, and with what credentials |
| Response | `Server`, `Set-Cookie`, `WWW-Authenticate` | The server, cookies to store, which login it wants |
| Security | `Content-Security-Policy`, `Strict-Transport-Security`, `Referrer-Policy` | Rules the browser must follow for this site |

For any header not covered here, the [MDN HTTP headers reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) has a page for each one with its syntax and examples.

On my Apache test server I added the security headers and a cookie with `mod_headers`, and protected one folder with a password. A request to that folder came back `401 Unauthorized` with `WWW-Authenticate: Basic realm="Admin area"`, and `curl -u` got through. Compression showed up in the entity headers: the same text file arrived as 3,351 bytes plain and as 218 bytes once curl asked for gzip with `--compressed`.

curl can set any request header with `-H`, and it has shortcuts for the common ones:

| Option | Sets |
|---|---|
| `-H 'Name: value'` | Any header, and it can be repeated |
| `-A` | `User-Agent` |
| `-e` | `Referer` |
| `-b` | `Cookie`, from `name=value` text or from a cookie file |
| `-c` | Saves cookies the server sets into a file (my addition) |
| `-u` | `Authorization` for Basic auth |

A page usually triggers many requests. After the HTML, the browser fetches styles, scripts and images, and scripts can make more requests while the page is open. curl doesn't run JavaScript, so on a test page whose script loaded a text file, the text never appeared in curl's output. The browser's Network tab lists every one of those requests, and each row's Response tab shows what came back. Once you know a URL, curl can request it directly.

Edge cases from the run:

| What I ran | What happened |
|---|---|
| `-H 'User-Agent:'` with nothing after the colon | curl left the header out completely |
| `-H 'X-Empty;'` | curl sent the header with an empty value |
| `-H 'Host: other.example.net'` | The server saw the new host name, which is how you reach another site on the same IP |
| `-b 'nofile'` with no `=` | No cookie was sent, because curl read it as a file name |
| A cookie file saved with `-c` | The HttpOnly cookie sat on a line starting `#HttpOnly_`, which looks like a comment but still works with `-b` |

### Methods and status codes (section 5)

The method is the first word of the request line. Browsers mostly use `GET` (fetch something, with any extra data in the query string) and `POST` (send data in the body, such as a login form or a file). The others are `HEAD` (headers only, handy to check a file's size), `PUT` (create or replace a resource), `DELETE` (remove one), `OPTIONS` (ask which methods are accepted) and `PATCH` (change part of a resource). MDN has the [full list of methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods).

On a normal static file, my Apache test server accepted `GET`, `HEAD` and `POST` and answered `PUT`, `DELETE` and `PATCH` with `405 Method Not Allowed` plus an `Allow: GET,POST,OPTIONS,HEAD` header. Then I switched on WebDAV for one folder without any login, to see why open `PUT` and `DELETE` are dangerous:

```shell-session
PUT /uploads/evil.txt          -> 201
GET it                         -> uploaded by anyone
PUT again (overwrite)          -> 204
DELETE /uploads/evil.txt       -> 204
GET it after delete            -> 404
```

Anyone could create, overwrite and delete files there. Oddly, an `OPTIONS` request to that folder did not list `PUT` even though it worked, so the `Allow` header is only a hint.

The status code is the three digit number in the response's first line, and its first digit gives the class:

```mermaid
flowchart LR
    R["Status code"] --> A["1xx information"]
    R --> B["2xx success"]
    R --> C["3xx redirect"]
    R --> D["4xx problem with the request"]
    R --> E["5xx problem on the server"]
```

I made Apache produce each common code so I could see it for real:

| Code | How I triggered it |
|---|---|
| `100 Continue` | curl asked for it on its own before sending a 2 MB POST |
| `200 OK` | A normal `GET` |
| `201 Created`, `204 No Content` | WebDAV `PUT` of a new file, then an overwrite and a `DELETE` |
| `301`, `302` | `Redirect` rules; both came with a `Location` header |
| `400 Bad Request` | A hand typed request with the wrong line endings |
| `401 Unauthorized` | A folder behind Basic auth |
| `403 Forbidden` | A folder set to deny everyone |
| `404 Not Found` | A path that doesn't exist |
| `405 Method Not Allowed` | `PUT` on a static file |
| `500 Internal Server Error` | One invalid line in a `.htaccess` file |

MDN also lists [every status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status).

In curl, `-X` sets the method, `-d` sends a body and switches to `POST`, and `-I` sends `HEAD`. Things that surprised me:

| What I ran | What happened |
|---|---|
| `-X HEAD` | curl waited for a body that never came, gave up after 5 seconds with exit code 18, and printed a warning to use `-I` |
| `-X GET -d 'q=1'` | curl sent a GET with a form body attached |
| `-L -d 'u=a'` on a URL that answers `302` | The first request was POST, the followed one was GET. curl, like browsers, switches to GET after a 301, 302 or 303 |
| A request for a missing page | The 404 came with a full HTML error page that named the Apache version |

### GET and Basic authentication (section 6)

Opening a page sends a GET for the page and then one for each image, script and style it uses. Extra input such as a search term rides in the query string, so it ends up in the address bar, the browser history and the server's logs.

Some sites put everything behind HTTP Basic authentication, where the browser shows its own login box instead of a form on the page. My test server answered an anonymous request with `401 Unauthorized` and `WWW-Authenticate: Basic realm="Access denied"`. After that the client has to send an `Authorization: Basic` header on every request, and curl can do that in three ways:

| Way | Example |
|---|---|
| `-u` | `curl -u 'alice:s3cret:pass' http://shop.example.com:8080/` |
| In the URL | `curl 'http://alice:s3cret:pass@shop.example.com:8080/'` |
| The header itself | `curl -H 'Authorization: Basic YWxpY2U6czNjcmV0OnBhc3M=' http://shop.example.com:8080/` |

All three sent the same header, and `base64 -d` turned it straight back into `alice:s3cret:pass`.

When a page does its work with a script, the request it sends doesn't appear in the address bar. The Network tab in the browser's developer tools shows it as its own row with the full URL and headers, and "Copy as cURL" turns it into a command. On my test page the search box sent a GET with the search term as a query parameter, and repeating that request with curl gave the same results without the browser. `curl -G -d 'name=value'` builds the query string for you while keeping the method as GET.

| What I ran | What happened |
|---|---|
| A space inside a query value | curl refused the URL with exit code 3. `%20` or `-G --data-urlencode` fixed it |
| An `@` inside a password in the URL | Exit code 3 again, because curl couldn't tell where the user info ends. `-u` avoids it |
| A password containing `:` with `-u` | Worked, because curl splits user and password at the first colon |
| An empty search value | Returned every record, which is worth trying on any search endpoint |
| The parameter name with a capital letter | The server ignored it, since parameter names are case sensitive there |

### POST, sessions and JSON (section 7)

POST carries its data in the body rather than the URL. That keeps passwords and form fields out of the address bar, history and logs, removes the length limit URLs have, and lets the body be any format, including files.

A login form sends its fields as `username=...&password=...` with the type `application/x-www-form-urlencoded`. On my test server a correct login came back as a `302` redirect with a `Set-Cookie` header holding a session ID. After that, the cookie is what proves who you are, so anyone holding it is logged in as you. curl can carry the session three ways: save it with `-c jar.txt` and send it with `-b jar.txt`, pass `-b 'name=value'`, or write the `Cookie` header with `-H`. In the browser the same cookie can be read and changed under Storage (Firefox) or Application (Chrome) in the developer tools.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /login with username and password in the body
    S-->>C: 302 and Set-Cookie with a session ID
    C->>S: Later requests carry Cookie with that ID
    S-->>C: Treated as the logged in user
```

Many pages send JSON from a script instead of a form. To repeat such a request with curl you need the session cookie, the JSON body after `-d`, and the header `Content-Type: application/json`. Newer curl versions have `--json`, which sets the body and the header in one go.

Mistakes I made on purpose to see what happens:

| What I ran | What happened |
|---|---|
| The JSON body placed after `-X POST` with no `-d` | curl treated the JSON as a second URL and rejected it, then sent the POST with an empty body. The exit code was still 0, so the mistake was easy to miss |
| A JSON body with `-d` but no content type header | The server refused it, because `-d` labels the body as form data |
| JSON written with single quotes inside | Invalid JSON. JSON needs double quotes, so wrap the whole body in single quotes for the shell |
| A shell variable inside a single quoted body | It was sent literally as `$T`. Double quotes with escaped inner quotes, or a body file with `-d @file`, solved it |
| `-L` straight after the login | The session was lost on the redirect and the login page came back. Adding `-b ''` turned on curl's cookie handling and the redirect kept the session |

### CRUD APIs (section 8)

An API lets programs talk to an application directly, usually in JSON instead of HTML. A REST API puts the resource in the URL and uses the method to say what to do with it, which covers the four basic operations on stored data (CRUD):

| Operation | Method | On my test API |
|---|---|---|
| Create | `POST` | A new city from a JSON body, answered with `201` |
| Read | `GET` | One city, or every city whose name contains the text |
| Update | `PUT` replaces a record, `PATCH` changes part of it | A rename removed the old name and added the new one |
| Delete | `DELETE` | Answered `204`, and the city was gone |

I built a small city API in a container to try each one with `curl -X`, plus `jq` to read the JSON (`jq -r '.[].city_name'` lists just the names). The API also used `409 Conflict` when a city already existed and `404` when updating or deleting one that didn't.

| What I ran | What happened |
|---|---|
| `PUT` with only the name in the body | The other field was wiped, because PUT replaces the whole record. `PATCH` changed one field and left the rest |
| A city name with a space in the URL | curl exit code 3 until I wrote it as `%20` |
| A JSON body without the content type header | Rejected, same as with POST |
| `DELETE` | Immediate and permanent. Reading the record first is the only backup |
| `jq` on an empty result | Printed `null` and still exited 0, so scripts should check for it |

An API with no access control lets anyone change or delete its data with a single request. Real APIs check a session or a token on every call.

## How it connects

| Track | Link |
|---|---|
| CJCA module 7 | PowerShell's `Invoke-WebRequest` did the same job on Windows; this module uses `curl`, which also ships with Windows as `curl.exe` |
| CJCA module 4 | The hosts file, quoting and exit codes come from Linux Fundamentals |
| AoC 2026 | [Day 15](../../advent-of-cyber-2026/day-15.md) read an `Authorization: Basic` header out of a packet capture; here I watched curl create one |
| ISC2 CC | Ports, protocols and DNS (Domain 4); encryption and certificates (Domain 5) |
| Next | Module 9, Introduction to Web Applications, builds on these requests |

[Back to the module list](../README.md)
