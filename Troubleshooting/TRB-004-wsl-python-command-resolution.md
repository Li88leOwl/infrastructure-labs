# TRB-004 — Python command resolution in WSL

Date: 3 December 2026
Environment: Debian 13.5, WSL 2 on Windows
Status: Diagnosed; native Linux Python availability remains unresolved

## Symptom
`command -v python3` produced no output. The learner needed guidance to recall the command syntax.

## Investigation and evidence

```bash
command -v python3; echo $?
```
```text
1
```

Bash could not resolve the command in the current environment. This alone does not prove Python is absent everywhere or even that no native executable exists outside PATH.

```bash
command -v python.exe
```
```text
/mnt/c/Python314/python.exe
```

The learner reported exit status 0 for the Windows executable lookup. Execution test:

```bash
python.exe --version
```
```text
Python 3.14.5
```

## Diagnosis
The Windows Python executable is accessible from Debian through WSL interoperability. Bash resolves `python.exe` through a Windows directory appended to PATH. The Windows executable runs as a Windows process, managed by the Windows NT kernel. The native `python3` command was not resolved. No package-database check for Python was performed, so a missing native installation has not been established.

## Resolution
No installation or configuration changes were required for the diagnostic objective. Do not change PATH or install native Python simply to make this result disappear. Native Python provisioning is a separate task if needed and authorised.

## Lessons
- Command resolution and successful execution are separate checks.
- `command -v` reports how the shell resolves a name; `--version` attempts execution.
- Host software and guest software are distinct.
- Preserve the exit status immediately after the command under investigation.

Next review: 5 December — independently recall `command -v` and explain PATH order.
