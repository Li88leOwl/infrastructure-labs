# TRB-006 — Incorrect shell pipeline placement and file search filters

Date: 29 December 2026  
Environment: Bash / Debian WSL2  
Status: Resolved with guidance; Day 2 pipeline command recalled independently.

## Symptoms (learner's submitted attempts)

```text
$ find -type | f -name ".txt"
find: missing argument to `-type'
-bash: f: command not found

$ find . -type | f -name "*.txt"
find: missing argument to `-type'
-bash: f: command not found

$ find . -type f -name | "*.txt"
find: missing argument to `-name'
-bash: *.txt: command not found
```

A separate `find . -type s -name "*.txt"` returned no matches. The learner expected symbolic links, but type s means socket; type l means symbolic link. In the first attempt above, ".txt" is the literal name, not the wildcard pattern "*.txt".

## Root cause

The shell interprets an unquoted pipe as a boundary between commands in a pipeline. Placing it between an option and its operand split the intended find command in two, leaving the left command incomplete and trying to execute the right-side operand as a program.

The learner also recalled `wc-l` without its required space; that is a different command name, not wc with option -l.

## Corrected approach

First confirm the search on its own, then connect its output to a complete second command.

```bash
find . -type f -name "*.txt"
find . -type f -name "*.txt" | wc -l
find . -type l -name "*.txt"
```

Actual results: three regular file paths, pipeline count 3, symlink path ./shortcut.txt. The correctly constructed symlink count pipeline was submitted in chat after a file-type hint but not executed in the terminal evidence.

## Verification and residual risk

On 30 December, learner independently wrote the grep pipeline:
```bash
grep -i "timeout" /var/log/application.log | wc -l
```

This was an assessment answer, not a live log search. A pipeline with a successful final count can mask an upstream error unless the pipeline's statuses are checked. Quoted filename patterns, exact starting path and correct flags matter. Counting newline-delimited paths assumes ordinary filenames. Never add destructive actions as a troubleshooting shortcut.

## Prevention

- Translate requirement into utility, options, operands, then pipeline.
- Use complete commands on either side of a pipe.
- Check scope (absolute path versus current directory), case, and spelling.
- Preview results before modifying them.
- Inspect error messages and exit status; don't treat empty output or count zero as proof of success.
