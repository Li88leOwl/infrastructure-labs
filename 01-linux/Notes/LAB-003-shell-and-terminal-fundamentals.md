# LAB-003 — Shell and Terminal Fundamentals

Date: 2026-12-02  
Environment: Debian GNU/Linux 13.5 (trixie), WSL 2, Bash  
Status: Understood and practised with guidance; independent retention pending.

## What is it?

A terminal provides an input/output interface. A shell interprets commands and arranges their execution. The kernel manages system resources and provides services through system calls. An external program can request kernel services itself; the shell is not a mandatory intermediary for every system call.

Closing a terminal on a bare-metal Linux system does not normally shut down the operating system or kernel. It can end the associated shell and some processes. WSL has a separate managed VM lifecycle.

## Why does it exist?

Shells enable interactive administration, troubleshooting and automation without a graphical interface. They also provide mechanisms for configuration, command lookup and checking outcomes.

## How does it work?

### Shell identification

- `echo "$SHELL"`: normally reports the configured login shell if the variable is populated; it is not proof of the currently running shell.
- `echo "$0"`: in an interactive Bash session, shows the name used to invoke the shell. The observed `-bash` indicates a login-style invocation.
- `getent passwd "$(whoami)"`: retrieves the account record. The final field identifies the configured login shell. `$(...)` performs command substitution.
- `declare -p SHELL`: inspects a Bash variable's definition and attributes. The lowercase variant failed in this session.

The actual configured shell was `/bin/bash`. Variable names are case-sensitive. The initial empty output was caused by using lowercase `shell`.

### Commands, options and operands

| Example | Command | Option | Positional argument / operand |
|---|---|---|---|
| `cat /etc/os-release` | `cat` | None | `/etc/os-release` |
| `uname -r` | `uname` | `-r` | None |
| `ls -l /home` | `ls` | `-l` | `/home` |

`cat` (concatenate) outputs file contents, `uname -r` displays the running kernel release, and `ls -l` requests a long directory listing. Options are technically command-line arguments too; we distinguish them from positional operands. The full path `/etc/os-release` is a single argument.

### Environment variables

Environment variables are named values passed to processes as part of their environment. Shell variables are not necessarily exported to child processes. `printenv HOME SHELL USER PATH` reports the selected exported variables.

| Variable | Purpose |
|---|---|
| `HOME` | Home directory |
| `SHELL` | Usually configured login shell |
| `USER` | Username |
| `PATH` | Colon-separated executable search directories |

### PATH and command resolution

For a normal external command name without a slash, Bash searches PATH in order, subject to command resolution mechanisms such as aliases, functions, builtins and cached locations. WSL can append Windows PATH entries; this explains the observed `/mnt/c/...` entries. Duplicate entries were observed but not changed.

`command -v ls` returned `alias ls='ls --color=auto'`. An alias is a shell substitution, not an executable path. `command -v` reports how the shell resolves a name.

In the hypothetical Python example, `/usr/local/bin` precedes `/usr/bin`, so Python 3.14 at `/usr/local/bin/python3` is selected over Python 3.13 at `/usr/bin/python3`, under the stated assumptions. Use `/usr/bin/python3 --version` to select the latter directly. A path beginning with `/` is absolute. No directory change or PATH edit is required. The Python versions were examples, not actual machine findings.

### Exit statuses and command separation

| Status | Meaning |
|---|---|
| 0 | Success by convention |
| Nonzero | Failure or other command-specific outcome |
| 2 | In the observed GNU `ls` example, serious error accessing a missing operand |
| 126 | Command found but not executable |
| 127 | Command not found |

`$?` expands to the most recent command's exit status; `echo $?` displays it. Capture it immediately. A semicolon separates commands that run sequentially regardless of the first command's success in a normal interactive shell. Newlines can also separate commands.

`ls /direcodo echo $?` incorrectly passes three operands to `ls`. `ls /direcodoo; $?` expands the status to `2` and tries to run it as a command. `ls /direcodoo; echo $?` correctly prints the status. The subsequent status of a failed command lookup is normally 127 in Bash.

## Real-world example

An infrastructure engineer can use command resolution and PATH inspection to diagnose conflicting executable versions, and exit statuses to detect failed deployment steps. A successful command alone does not prove that the broader deployment is healthy.

## My explanation without notes

Initial classroom answers (learner's wording, lightly punctuated):

- Terminal: “the terminal is purely an app that sit in the middle used to check specs from the kernel.” Accepted that terminal closure does not stop the kernel; its broader purpose was clarified.
- Command syntax: “ls is the command which list and -l expounds on the list which is the command-line argument/option and /home being the directory which is the argument.” Correct after reinforcement.
- PATH search: selected `/usr/local/bin/python3` correctly, without initially stating the reason.
- Absolute path: supplied `/usr/bin/php --version` after the Python example was corrected.
- Exit status: independently recalled `127` for command not found.

## What I still don't understand / need to reinforce

- Options versus positional operands without examples.
- Selecting an exact executable by absolute path without hints.
- Shell expansion versus execution, and separating commands.
- Environment variable and shell identification commands independently.
- `command -v python3` output was requested but not supplied.
- LAB-002 system-call tracing (`strace`) remains outstanding.

## References

Local references to consult when revising: `man bash`, `help command`, `help declare`, `man printenv`, `man ls`, `man getent`. These are suggested references, not sources independently consulted during this session.
