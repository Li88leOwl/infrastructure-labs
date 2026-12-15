# TRB-005 — Linux Path and Navigation Errors

Date: 7–15 December 2026  
Environment: Debian 13 / WSL2  
Status: Resolved with guidance; independent reproduction pending.

## Symptoms and diagnosis

| Observed command or symptom | Diagnosis | Corrected approach |
|---|---|---|
| ls -ld /tmp/var and ls -ld /tmp/var/tmp returned No such file or directory. | The slash describes a nested directory. These two intended paths are separate operands. | `ls -ld /tmp /var/tmp` |
| cd /home reached /home rather than the learner's home. | /home is the parent of normal user home directories. | `cd ~` or `cd "$HOME"`, then `pwd` |
| cd ~ /var/log | cd expects one destination, not two. | `cd /var/log` (absolute) or a correctly constructed relative path. |
| cd ../../..var/log | Missing slash after the last parent component. | From /home/student/projects use `cd ../../../var/log`. |
| cat/tmp offered for directory inspection | Missing command/operand separator and wrong tool for the task. | `ls -ld /tmp /var/tmp /root` |
| Account lookup with misspelled username returned blank. | grep matched no account line with that exact name. | Correct the username or use `grep "^$(whoami):" /etc/passwd`; check exit status immediately. |

WSL launched in a Windows-mounted working directory, not in the Linux home. Always check `pwd`; do not infer the current location from the system or distribution name.

## Related process-inspection correction

The attempt `sleep 120 &; echo $!` returned a Bash syntax error because `&` ends the background command and an additional separator is unnecessary. `pid` returned command not found. Corrected command `sleep 120 & echo $!` returned PID 1531; `ls -ld /proc/$!` displayed the directory. `$!` is the most recently started background job's PID, whereas `$?` expands to the last command's status. The job subsequently completed; a post-exit procfs listing was not submitted.

## Verification

Actual successful retry:
```bash
ls -ld /tmp /var/tmp
cd ~
cd ../../var/log
ls -lah
ls -ld /tmp /var/tmp /root
```

The relative path above assumes a home under /home; it worked in the learner's environment. Prompt evidence showed the target location. Recheck with `pwd` after each navigation step on the next practice session.

## Prevention

- Identify the starting location using pwd.
- Begin absolute paths with /; count each .. component for relative paths.
- Separate independent operands with spaces, and commands with appropriate shell separators.
- Use ls -ld for directory-entry metadata; avoid sudo for inspection unless genuinely needed.
- Use command exit status immediately after commands when troubleshooting; a grep no-match exit code is normally 1, while errors are distinct. The original no-match status was not checked.
- In public documentation, redact employer hostname and account identifiers.

## Learning outcome

A path is a location in the filesystem namespace, not a command. Filesystem navigation errors can look similar but have different causes: syntax, location, spelling or permissions.
