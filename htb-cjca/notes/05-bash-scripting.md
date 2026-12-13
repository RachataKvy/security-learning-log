# Module 5: Introduction to Bash Scripting

| Status | Area | Updated |
|---|---|---|
| Done, all 10 sections | Foundations | 2026-12-13 |

## Sections

What Bash is and how a script runs; conditional execution (shebang, `if` / `elif` / `else`, several conditions); special variables, variables and arrays; comparison operators; arithmetic; input and output (`read`, `case`, `tee`); loops (`for`, `while`, `until`, `break`, `continue`); branches with `case`; functions, `return` codes and `local`; debugging with `bash -x` and `-v`.

## Key concepts (my words)

### Bash and scripts

Bash (Bourne Again Shell) is the shell on most Linux systems and also a scripting language. A script is a file of shell commands with variables, conditions, loops and functions, read and run line by line with no compiling. Because Bash is on nearly every Linux server, a script runs on a target without installing anything, which is why it's worth knowing for security work.

| Way to run it | Needs | Note |
|---|---|---|
| `bash script.sh args` | Read permission | Always Bash |
| `sh script.sh args` | Read permission | On Debian `sh` is `dash`, so Bash-only syntax can fail |
| `./script.sh args` | `chmod +x` | Uses the interpreter in the first line, the shebang `#!/bin/bash` |

### The module's example: a network-range script

The module walks through a script that takes a domain name and:

```mermaid
flowchart TD
    A["./script.sh domain"] --> B{"Argument given?"}
    B -->|No| U["Print usage, exit 1"]
    B -->|Yes| C["host: domain → IP addresses"]
    C --> M["Menu: read the user's choice"]
    M --> D{"case"}
    D -->|1| NR["whois: the network range (CIDR) that owns each IP"]
    D -->|2| PH["ping hosts, count how many are up"]
    D -->|3| BOTH["both"]
```

It's a preview of the whole module: `if` and `[ $# -eq 0 ]` to check for an argument, `$0` and `$1`, command substitution (`ips=$(host ...)`), `for` and `while` loops, `((count++))`, `case`, functions, `read -p` for input, and `tee -a` to show output and save it at the same time.

### Running it in a lab

I didn't point it at the module's example domain. Its "all checks" option pings every address in the range `whois` returns, and that range is a /16: 65,536 addresses that belong to a hosting provider. So I built a stand-in in Docker. An 8-address network (written here as `198.51.100.0/29`) held a gateway and two containers. A local DNS name pointed at one container, and a three-line fake `whois` printed that range. The script ran unchanged.

Option 3 found 3 of 8 hosts up, exactly the gateway and the two containers, and took 15 seconds, mostly waiting on dead addresses. The run also showed three bugs:

| What happened | Why |
|---|---|
| "Ping discovered hosts" pinged nothing (`0 out of 0`) | The ping function reads a list that only the network-range function fills in |
| "All checks" pinged the whole range, not the host it found | Same list: it holds every address in the CIDR |
| Typing anything other than 1 to 3 didn't reach the exit branch | `"*"` in quotes only matches a literal asterisk; the catch-all is an unquoted `*` |

A version with those fixed, plus `ping -c 1 -W 1`, did the same 8-address check in 4 seconds. Lessons I'm keeping: test a script on something small before trusting it on something big, and know exactly how many addresses a range holds before sweeping it.

### Conditional execution (section 2)

The first line of a script, the shebang, names the interpreter that runs it when you start it as `./script.sh`: `#!/bin/bash` for Bash, `#!/bin/sh` for the system's POSIX shell (`dash` on Debian), `#!/usr/bin/env python3` for Python wherever it sits in `PATH`. Plenty of system tools are scripts: on Debian 13, `/usr/bin/zgrep` and `/usr/bin/which` both start with `#!/bin/sh`.

`if` picks what to run:

```bash
if [ "$value" -gt 10 ]; then
    echo "greater than 10"
elif [ "$value" -lt 10 ]; then
    echo "less than 10"
else
    echo "exactly 10"
fi
```

Only the first true branch runs, and `fi` closes the block. `[ ... ]` is the `test` command, so it needs spaces inside the brackets and its answer is an exit code (0 means true). Any command can be the condition, for example `if ping -c 1 host > /dev/null; then`.

| Several conditions | Example |
|---|---|
| AND | `[ "$a" -ge 1 ] && [ "$a" -le 100 ]` |
| OR | `[ "$a" -lt 1 ] \|\| [ "$a" -gt 100 ]` |
| NOT | `[ ! -f file ]` |
| Nesting | an `if` inside another `if` |

I ran a small script built like the one above in a Debian container with a few inputs. Numbers behaved. Then I passed `abc`:

```shell-session
$ ./if-elif.sh abc
abc is exactly 10.
./if-elif.sh: line 8: [: abc: integer expression expected
./if-elif.sh: line 11: [: abc: integer expression expected
```

Both number tests failed with an error, an error counts as false, and the script fell through to `else` and printed a wrong answer with confidence. `else` catches everything the earlier tests missed, including input nobody planned for, so a real script checks its input first: `if ! [[ "$value" =~ ^[0-9]+$ ]]; then echo "Not a number"; exit 1; fi`.

The section's exercise puts an `if` inside a `for` loop that base64-encodes a string again and again. I ran my solution on Linux and on the Mac and got two different numbers. GNU `base64` (Linux) wraps its output every 76 characters and BSD `base64` (macOS) doesn't, and over many rounds of encoding the extra newlines add up. HTB's exercises assume Linux, so I solve them on the Pwnbox or in a Linux container, never in the Mac terminal.

### Arguments, variables and arrays (section 3)

Bash sets some variables by itself when a script starts:

| Variable | Holds |
|---|---|
| `$#` | How many arguments were passed |
| `$0` | The script's name, as typed |
| `$1` … `$n` | One argument by position (`${10}` needs braces) |
| `"$@"` | All arguments, each kept whole |
| `"$*"` | All arguments joined into one string |
| `$$` | The script's process ID |
| `$?` | Exit status of the last command, 0 for success |

I ran a script that prints them, in a Debian container, with three arguments where the middle one had a space:

```shell-session
$ ./specials.sh one "two words" three
$# = 3
$1 = one   $2 = two words   $3 = three
$? after a failing ls = 2
--- "$@" keeps each argument whole:
  [one]  [two words]  [three]
--- $@ without quotes splits on spaces:
  [one]  [two]  [words]  [three]
```

So `"$@"` goes in quotes, always. And a failure isn't always 1: `ls` on a missing path returned 2, and a command that doesn't exist returns 127. A script should treat any non-zero `$?` as failure.

Assigning a variable takes no spaces around `=`. `domain = "example.com"` makes Bash look for a command called `domain`, and it fails with exit code 127.

Arrays go in parentheses, separated by spaces, and count from 0. Quotes decide what counts as one element (macOS Bash 3.2):

```shell-session
$ servers=("web1 web2" db1 mail1)
$ echo ${#servers[@]}
3
$ for i in "${!servers[@]}"; do echo "servers[$i] = ${servers[$i]}"; done
servers[0] = web1 web2
servers[1] = db1
servers[2] = mail1
```

`web1 web2` sits in one pair of quotes, so it's a single element. Other forms worth knowing: `${#arr[@]}` for the count, `arr+=(x)` to append, and `$arr` with no index, which gives only element 0.

### Comparison operators (section 4)

`[ ]` and `[[ ]]` are tests that return true or false for `if`. Which operator to use depends on what you compare:

| Comparing | Operators |
|---|---|
| Numbers | `-eq` `-ne` `-gt` `-lt` `-ge` `-le` |
| Text | `==` `!=`, `-z` (empty), `-n` (not empty) |
| Text against a pattern or regex | `[[ $x == *part* ]]`, `[[ $x =~ ^v[0-9]+$ ]]` |
| Files | `-e` exists, `-f` file, `-d` directory, `-L` link, `-s` not empty, `-r` `-w` `-x` permissions |
| Combining | `&&` `\|\|` `!` |

I ran each one in a Debian container. Three results surprised me:

| Test | Result | Why |
|---|---|---|
| `[[ "10" < "9" ]]` | true | `<` compares text, and `1` sorts before `9`. For numbers, `[ 10 -lt 9 ]` is false |
| `[ "inlane.example" == *example* ]` | false | Pattern matching only works in `[[ ]]`. Single brackets compared the literal text `*example*` |
| `[ "b" > "a" ]` | "true", plus a new empty file called `a` | In single brackets `>` is output redirection. What's left, `[ "b" ]`, is true because the string isn't empty |

The exercise asks for the last 20 characters of a long variable, and the usual tool for that, `echo $var | tail -c 20`, shows only 19. `echo` adds a newline at the end and `tail -c` counts it as one of the 20 bytes. `echo -n $var | tail -c 20` or `${var: -20}` gives the real last 20. The space in `${var: -20}` matters, because `${var:-20}` means "use 20 if var is empty".

### Arithmetic (section 5)

Bash does whole-number arithmetic inside `$(( ))`, which returns a value, and `(( ))`, which just does it. Variables inside don't need a `$`. Outside those brackets `+` is plain text: with `a=10` and `b=4`, `echo $a+$b` prints `10+4`, while `echo $((a+b))` prints `14`.

| Operator | Example | Result |
|---|---|---|
| `+` `-` `*` | `$((10 * 4))` | 40 |
| `/` | `$((10 / 4))` | 2, the decimals are dropped |
| `%` remainder | `$((10 % 4))` | 2 |
| `++` `--` | `((c++))` with `c=5` | c becomes 6 |
| `${#var}` length | `${#htb}` with `htb="HackTheBox"` | 10 |

Things I found by running edge cases in a Debian container:

| Input | Output | Why |
|---|---|---|
| `$((08 + 1))` | error, "value too great for base" | A leading zero means octal. `$((10#08 + 1))` forces base 10 and gives 9 |
| `$((10 / 0))` | error, "division by 0" | |
| `$((9223372036854775807 + 1))` | -9223372036854775808 | 64-bit integers wrap around with no warning |
| `echo $((c++))` with `c=5` | prints 5, then c is 6 | `c++` uses the value first, `++c` adds first |

The octal one is the one I expect to hit for real, because times and dates such as `08` and `09` arrive with leading zeros. For decimals, hand the sum to `awk` (`awk 'BEGIN{print 10/4}'` gives 2.5) or `bc`.

### Input and output (section 6)

`read -p "Select your option: " opt` prints a prompt and stores what the user types in `$opt`. A `case` statement then picks the matching branch:

```bash
case $opt in
        "1") option_one ;;
        "2") option_two ;;
        *) exit 0 ;;
esac
```

Each branch ends with `;;`, `*)` catches everything else, and `esac` closes the block. For "which of these values is it?" this reads better than a chain of `elif`.

For output, `tee` sends its input to the screen and to a file at the same time. `tee -a` appends, so results from several runs collect in one file. I built a small menu script with three harmless options that end in `| tee -a results.txt` and ran it four times in a Debian container (choices 1, 3, 2 and 9). `results.txt` ended up with the lines from the three valid runs, and choice 9 went to `*)` and wrote nothing.

The prompt "Select your option:" never appeared in those runs. I was piping the answers in, and `read -p` only shows its prompt when input comes from a terminal.

More I tested:

| Test | Result |
|---|---|
| `tee out.txt` run twice | Only the second line is left. Without `-a`, `tee` overwrites |
| `ls /nope \| tee err.txt` | The error shows on screen and `err.txt` is empty. `tee` only gets stdout |
| `ls /nope 2>&1 \| tee err.txt` | The error is in the file |
| `read p` with `C:\new\folder` | Stored as `C:newfolder`. `read -r` keeps the backslashes |
| `read -s`, `read -n 1`, `read -t 1` | Hidden input (passwords), one keypress, a time limit |

### Loops (section 7)

A loop repeats a block of commands. Bash has three kinds, and each one wraps its body in `do ... done`:

| Loop | Repeats | Good for |
|---|---|---|
| `for x in a b c` | once per item | a list of hosts or files, a range like `{1..5}` |
| `for ((i=0; i<3; i++))` | while the middle test holds | counting with a variable limit |
| `while [ test ]` | as long as the test is true | counters, reading a file line by line |
| `until [ test ]` | until the test becomes true | retrying something until it works |

`break` leaves the loop and `continue` jumps to the next round. `until [ $n -ge 3 ]` and `while [ $n -lt 3 ]` do the same thing, written from opposite sides.

```bash
for server in alpha bravo charlie; do echo "checking $server"; done

while read -r line; do
    echo "got: $line"
done < servers.txt
```

`while read -r ... < file` is the usual way to walk through a file one line at a time. `{0..20..5}` is a range with a step and gives `0 5 10 15 20`.

I ran edge cases in a Debian 13 container (Bash 5.2). These are the ones that surprised me:

| Test | Result |
|---|---|
| `n=3; for i in {1..$n}` | One round, and `i` is the literal text `{1..3}`. Braces expand before variables do, so use `$(seq 1 $n)` or a C-style loop |
| `{3..1}` and `seq 3 1` | The braces count down. `seq` prints nothing unless you give it a step of `-1` |
| `for f in *.log` with no log files | One round with `f` set to `*.log`. `shopt -s nullglob` makes the loop skip instead |
| `for x in "$list"` | One item. Without the quotes the list splits on spaces |
| `cmd \| while read ...` changing a counter | The counter is back to its old value after the loop, because the piped loop runs in a subshell. `done < <(cmd)` keeps it |
| A file whose last line has no newline | `while read` skips that line. `while read -r l \|\| [ -n "$l" ]` catches it |
| `break 2` inside two loops | Leaves both loops at once |
| `while` with nothing changing the test | Runs forever. `timeout 1` stopped it with exit code 124 |
| `c=0; ((c++))` | Exit status 1, since `((...))` reports 1 when the old value is 0. A script with `set -e` dies here; `((++c))` avoids it |

### Branches with case (section 8)

`case` checks one value against a list of patterns and runs the first branch that fits. It reads better than a long `elif` chain when the question is "which of these is it?".

```bash
case $action in
    start|run)   echo "starting" ;;
    stop)        echo "stopping" ;;
    *.conf)      echo "config file" ;;
    *)           echo "unknown action" ;;
esac
```

`|` means "or", the patterns use the same wildcards as file names (`*`, `?`, `[0-9]`), each branch ends with `;;`, and `esac` closes the block. Branches are tried from the top, so the catch-all `*)` belongs at the bottom.

Things I found by running edge cases in a Debian 13 container:

| Test | Result |
|---|---|
| `"*")` with quotes | Matches only a literal star. The quotes switch the wildcard off |
| `*)` as the first branch | Every branch below it is dead code |
| No branch matches and there is no `*)` | Nothing runs and the exit status is still 0 |
| `STOP` against `stop)` | No match. `case` is case-sensitive unless `shopt -s nocasematch` is on |
| `^[0-9]+$)` | No match. `case` patterns are globs, so regex belongs in `[[ $x =~ ... ]]` |
| Pattern kept in a variable, `p="*.sh"` | `$p)` acts as a wildcard, `"$p")` matches only the text `*.sh` |
| A branch without `;;` | Syntax error before anything runs |
| `shopt -s extglob` on the same line as a `+([0-9])` pattern | Syntax error. Bash reads the whole line before running `shopt`, so it needs its own line above |
| `;&` and `;;&` (Bash 4 and later) | `;&` runs the next branch without testing it. `;;&` keeps testing the remaining patterns |

### Functions (section 9)

A function is a named block of commands that the script can call as often as it likes. Bash accepts `function name { ... }` and `name() { ... }`, and the function has to be defined higher up in the file than the first call.

```bash
is_up() {
    if [ $# -lt 1 ]; then
        echo "no host given"
        return 1
    fi
    echo "checking $1"
    return 0
}

is_up "web01"
echo "status: $?"
msg=$(is_up "db01")
```

A function hands back two separate things. `return` sets a status code from 0 to 255 that you read with `$?` straight after the call (0 means it worked). Anything it prints with `echo` is its data, and `$(...)` captures that text into a variable. Inside the function, `$1` and `$#` refer to the function's own arguments, not the script's.

Edge cases I ran in a Debian 13 container:

| Test | Result |
|---|---|
| Setting a variable inside a function | It changes the global one. `local name=value` keeps it inside |
| Calling the function as `r=$(func)` when it sets a variable | The change is lost, because `$(...)` runs in a subshell |
| `return 300` and `return -1` | Status 44 and 255. The status is one byte, so real data should come back through `echo` |
| `return abc` | Error `numeric argument required`, status 2 |
| No `return` line | The status is whatever the last command returned |
| Calling before the definition | `command not found`, and the script keeps going |
| Reading `$?` twice | The second read shows 0, from the `echo` in between. Save it first with `rc=$?` |
| `exit` inside a function | Ends the whole script, where `return` would leave only the function |
| Passing `$@` without quotes | `"one two" three` arrives as 3 arguments. Quoted `"$@"` keeps 2 |

### Debugging (section 10)

Bash can show what it is doing while a script runs. `bash -x script.sh` prints every command after variables have been filled in, each line starting with `+` (and `++` for a command inside `$( )`). `bash -v script.sh` prints each line of the file as written, before it runs. `-xv` shows both, so each traced command sits under the source line it came from.

I wrote a small script that counts `.log` files in a folder. It reported 1 file for an empty folder, and `-x` showed why:

```shell-session
$ bash -x count.sh /tmp/empty
+ dir=/tmp/empty
+ total=0
+ for f in $dir/*.log
+ total=1
+ echo 'Found 1 log files in /tmp/empty'
Found 1 log files in /tmp/empty
```

The loop body ran once with no files present. The pattern matched nothing, so Bash kept it as plain text and looped over that. `shopt -s nullglob` fixes it.

Other things I checked in the same container:

| Test | Result |
|---|---|
| `bash -x script.sh 2>/dev/null` | No trace at all. The trace goes to stderr, so `2>trace.txt` saves it to a file |
| `set -x` and `set +x` inside a script | Only the lines between them are traced |
| `bash -n script.sh` | Checks the syntax without running anything, and reports the bad line |
| A script that stores a password, run with `-x` | The password is printed in the trace. Don't paste or log traces from scripts that handle secrets |
| `#!/bin/bash -x` as the first line | Traces when run as `./script.sh`, but not as `bash script.sh` |
| `PS4='+ line ${LINENO}: '` | Adds line numbers to the trace. As root, Bash ignores `PS4` from the environment, so set it inside the script before `set -x` |

## How it connects

| Track | Link |
|---|---|
| CJCA module 4 | Every command in the script (`grep`, `awk`, `cut`, `tr`, `tee`, redirection) comes from Linux Fundamentals |
| CJCA modules 12 and 13 | The script is a tiny version of footprinting (whois, ranges) and host discovery (`nmap -sn` does it better) |
| Home lab | Scripts like this will automate checks across my Proxmox containers |

[Back to the module list](../README.md)
