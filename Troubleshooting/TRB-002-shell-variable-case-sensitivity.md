# TRB-002 — Shell Variable Case Sensitivity

Date: 2026-12-02  
Environment: Debian 13.5 / WSL 2 / Bash  
Status: Resolved

## Symptom

Attempting to inspect the shell variable returned empty output. A later lowercase `declare` lookup returned `-bash: declare: shell: not found`.

## Investigation

`echo "$0"` returned `-bash`. `getent passwd "$(whoami)"` confirmed `/bin/bash` in the account's final field. This ruled out the initial assumption that no shell was available. Account identifiers have been anonymised in the public lab record.

## Root cause

The learner confirmed lowercase `shell` was used initially. Bash variable names are case-sensitive; `shell` and `SHELL` are distinct.

## Resolution and verification

```bash
echo "$SHELL"
```

Actual output: `/bin/bash`. No changes to user accounts or configuration were necessary.

## Lesson

Read error messages literally, verify spelling and capitalisation, and check existing state before changing configuration. `SHELL` normally identifies the configured login shell, not necessarily the currently running shell.
