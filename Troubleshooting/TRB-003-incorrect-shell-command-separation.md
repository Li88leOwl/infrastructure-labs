# TRB-003 — Incorrect Shell Command Separation

Date: 2026-12-02  
Environment: Debian 13.5 / WSL 2 / Bash  
Status: Resolved after guided practice

## Symptom

The learner intended to inspect a failed `ls` command's exit status on the same line but received additional missing-file errors and then a command-not-found error.

## Investigation

```text
$ ls /direcodo echo $?
ls: cannot access '/direcodo': No such file or directory
ls: cannot access 'echo': No such file or directory
ls: cannot access '2': No such file or directory
$ ls /direcodoo; $?
ls: cannot access '/direcodoo': No such file or directory
-bash: 2: command not found
```

In the first case, the shell expanded `$?` to the previous status (2) and passed `echo` and `2` as additional operands to `ls`. In the second, `;` correctly separated commands, but the shell tried to execute the expanded value `2` as a command.

## Root cause

Confusion between word separation, command separation and parameter expansion. `$?` retrieves a value but does not print it on its own.

## Resolution and verification

```bash
ls /direcodoo; echo $?
```

```text
ls: cannot access '/direcodoo': No such file or directory
2
```

The learner independently answered that the command-not-found error would return 127; that status was not separately executed and measured.

## Lesson

Use a newline or `;` to separate commands; `echo $?` prints the immediately preceding status. Interpret status values in the context of the command. No changes to files or system configuration were necessary.
