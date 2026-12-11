# Day 10: SQL injection and parameterised queries

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-11 | Web injection | Browser |

## What it covered

How a login form can be bypassed with `' OR 1=1 -- ` when the site builds its SQL query by pasting user input into the query text, what the `--` sequence is, and how parameterised queries stop the attack.

## How the bypass works

A login check that is open to injection looks like this on the server:

```sql
SELECT * FROM users WHERE username = '<input>' AND password = '<input>'
```

Typing `admin' OR 1=1 -- ` as the username turns it into:

```sql
SELECT * FROM users WHERE username = 'admin' OR 1=1 -- ' AND password = 'x'
```

```mermaid
flowchart LR
    I["Username field:<br/>admin' OR 1=1 -- "] --> B{"How does the server<br/>build the query?"}
    B -->|"Pastes input into the SQL text"| V["Quote closes the string,<br/>OR 1=1 is always true,<br/>-- comments out the password check"]
    V --> L["A row comes back:<br/>logged in"]
    B -->|"Parameterised query"| S["Input stays a plain value:<br/>no user has that name"]
    S --> F["Login fails"]
```

| Piece | What it does |
|---|---|
| `'` | Closes the username string early, so what follows is read as SQL |
| `OR 1=1` | A condition that is always true, so every row matches |
| `-- ` | Starts a comment, so the rest of the line (the password check) is ignored |

## The `--` sequence

`--` is the SQL single-line comment, sometimes called the double-dash comment. The database ignores everything after it to the end of the line.

| Comment style | Syntax | Works in |
|---|---|---|
| Single-line | `-- ` | Standard SQL: MySQL, PostgreSQL, SQL Server, SQLite, Oracle |
| Hash | `#` | MySQL and MariaDB |
| Block | `/* ... */` | Nearly every database |

MySQL only treats `--` as a comment when whitespace follows it, which is why payloads are often written `-- -` or `--+` (in a URL, `+` decodes to a space).

## The fix: parameterised queries

```python
# Open to injection: input becomes part of the SQL code
db.execute(f"SELECT * FROM users WHERE username = '{u}' AND password = '{p}'")

# Parameterised: the query and the values are sent separately
db.execute("SELECT * FROM users WHERE username = ? AND password = ?", (u, p))
```

The database parses the query before it sees the values, so a `'` in the input is just a character inside the username. The injected login above searches for a user literally named `admin' OR 1=1 -- ` and finds nobody.

| Defence | Effect |
|---|---|
| Parameterised queries (prepared statements) | Stops the injection |
| An ORM used normally | Uses parameters underneath; raw-SQL helpers can still be injected |
| Filtering characters such as `'` | Partial, often bypassed |
| Least-privilege database account | Limits the damage after an injection, does not prevent it |

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Introduction to Web Applications (front end, back end and databases) |
| OWASP Top 10 | Injection: A03 in the 2021 list, A05 in the 2025 list |

[Back to the day list](README.md)
