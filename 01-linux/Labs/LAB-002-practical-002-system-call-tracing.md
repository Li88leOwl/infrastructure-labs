# LAB-002 — Practical 002: System call tracing

Date: 3 December 2026; interpretation reinforcement completed 4 December
Environment: Debian 13.5 on WSL 2, x86-64
Status: Practised with guidance; independent reproduction pending

## Objective
Observe a real system call and distinguish its arguments, return value and the program's exit status.

## Environment setup and troubleshooting
The learner initially tried `strace --version`; Bash reported command not found. `dpkg -s strace` reported that the package was not installed. The instructor supplied `sudo apt update` and `sudo apt install strace`, conditional on workplace authorisation. Installation logs were not submitted, but the subsequent `strace --version` output confirmed version 6.13 ran successfully. No claim is made about the exact installation transaction. Package installation modifies protected system directories and metadata; sudo is not a malware verification mechanism.

## Commands I executed

```bash
strace -e trace=write /usr/bin/echo "Hello Kernel"
```

`-e trace=write` limits the observed system calls to writes. The absolute path selects the external echo program instead of Bash's built-in echo. No sudo is needed to trace this newly launched process.

## Expected result
A successful write of the message plus newline to standard output, followed by successful process termination.

## Actual result

```text
write(1, "Hello Kernel\n", 13Hello Kernel
)          = 13
+++ exited with 0 +++
```

The trace (normally stderr) and program output (stdout) interleaved in the terminal. Normalised trace for interpretation: `write(1, "Hello Kernel\n", 13) = 13`.

| Part | Meaning |
|---|---|
| `write` | System call requesting output |
| `1` | File descriptor, normally stdout |
| Buffer | Hello Kernel plus newline |
| `13` argument | Requested byte count |
| `= 13` | Bytes actually written |
| Exit `0` | Program reported successful termination |

## What I learned
A file descriptor is a process-local number identifying an open I/O resource; conventional descriptors are 0 (stdin), 1 (stdout), 2 (stderr). They may be redirected and do not encode success or failure. A successful write can display an error message. A failed write normally appears in strace as `-1` plus an error name. Return values must be interpreted according to the particular system call; not all system calls use the same convention.

The learner initially identified stderr but incorrectly inferred that an even descriptor or error message meant the write failed. On 4 December, selected the correct interpretation of a successful write followed by process exit 1 after guidance. In the later recall question, independently distinguished successful write and application failure, but did not specifically identify descriptor 2 as stderr and confused process with processor. Keep descriptor meanings in revision.

## Independent reproduction
- [ ] Reproduced without notes
- [x] Needs revision (descriptor meanings and trace interpretation)

Next review: 5 December (targeted reinforcement); Day 4 from 3 December: 6 December.
