# LAB-003 — Practical 001: Shell inspection and command execution

Date: 2026-12-02  
Environment: Debian 13.5, WSL 2, Bash  
Status: Six classroom exercises attempted; command resolution output incomplete; independent reproduction pending.

## Objective

Identify the current shell and configured login shell, inspect selected environment variables, resolve commands and interpret successful and failed exit statuses.

## Environment setup

Use the existing Debian terminal; no package installations, privilege escalation or configuration changes are required. Workplace identifiers and detailed Windows software paths are omitted from this public record.

## Commands I executed / actual results

### 1. Shell identification

Initial lowercase variable lookup returned empty. `echo "$0"` returned `-bash`. `getent passwd "$(whoami)"` returned a record with UID/GID 1000, home `/home/<user>`, shell `/bin/bash`. Lowercase `declare -p shell` returned `-bash: declare: shell: not found`. Corrected command:

```bash
echo "$SHELL"
```

Output: `/bin/bash`. The uppercase `declare -p SHELL` was suggested but no output was submitted.

### 2. Environment inspection

```bash
printenv HOME SHELL USER PATH
```

Observed HOME `/home/<user>`, SHELL `/bin/bash`, USER `<user>`. Redacted excerpt of PATH (not full output):

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/wsl/lib:/mnt/c/...
```

Windows paths and duplicates were present. No changes made.

### 3. Command resolution

```bash
command -v ls
```

```text
alias ls='ls --color=auto'
```

`command -v python3` was requested but output was not submitted. Absolute Python/PHP path examples were theory exercises, not verified installed executables.

### 4. Successful exit status

```bash
uname -r
echo $?
```

```text
6.18.33.2-microsoft-standard-WSL2
0
```

### 5. Failed exit status

```bash
ls /nonexistent-lab003-directory
echo $?
```

```text
ls: cannot access '/nonexistent-lab003-directory': No such file or directory
2
```

### 6. Command separation

Incorrect attempts (actual submitted output):

```text
$ ls /direcodo echo $?
ls: cannot access '/direcodo': No such file or directory
ls: cannot access 'echo': No such file or directory
ls: cannot access '2': No such file or directory
$ ls /direcodoo; $?
ls: cannot access '/direcodoo': No such file or directory
-bash: 2: command not found
```

Corrected execution:

```bash
ls /direcodoo; echo $?
```

```text
ls: cannot access '/direcodoo': No such file or directory
2
```

## Expected result

Shell path identified; exported variables shown; command resolution reported; successful `uname` returns zero; failed GNU `ls` with missing operand returns 2; semicolon permits sequential execution. The learner correctly predicted 127 for command not found; that final status was not measured separately.

## Errors and troubleshooting

See TRB-002 (case sensitivity) and TRB-003 (command separation). No system configuration changed.

## What I learned

Variable names are case-sensitive. A command may resolve to an alias. PATH search can be bypassed by specifying an executable path. `$?` is an expansion, not a print command. Spaces separate words; semicolons/newlines separate commands.

## Independent reproduction

- [ ] Reproduced without notes
- [x] Needs revision

Next review: Day 2 target 2026-12-03 (subject to approved sprint); reinforce at the 2026-12-04 checkpoint if needed.
