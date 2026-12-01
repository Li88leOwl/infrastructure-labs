# TRB-001 — WSL Password Recovery

Date: 1 December 2026  
Environment: Windows PowerShell and Debian WSL 2  
Status: Resolved (learner confirmed successful verification)

## Objective

Restore access to authorised administrative commands after forgetting a local Debian user's password, without reinstalling the distribution. Understand the distinction between the Windows management plane, Linux user accounts and effective privileges.

## Symptoms

The learner attempted `sudo su` and entered an incorrect password three times. The terminal returned the following error (account and machine identifiers omitted):

```text
[sudo] password for <linux-user>:
Sorry, try again.
[sudo] password for <linux-user>:
Sorry, try again.
[sudo] password for <linux-user>:
sudo: 3 incorrect password attempts
```

The immediate issue was failed sudo authentication. The learner indicated the password had been forgotten; the exact underlying reason for the rejected entries was not separately investigated.

## Troubleshooting steps

### 1. Identify the distribution

Initial attempt: `wsl -l -v` returned `command not found` from the Linux environment. WSL management commands are Windows executables, not native Linux commands.

Run from Windows PowerShell:

```powershell
wsl -l -v
```

Actual result:

```text
  NAME              STATE           VERSION
* docker-desktop    Stopped         2
  Debian            Running         2
```

`-l` lists distributions; `-v` shows detailed information. The asterisk indicates the default distribution. Here `docker-desktop` is the default, so Debian must be specified explicitly. Both listed distributions use WSL 2.

An alternative from a WSL shell is `wsl.exe -l -v` if Windows interoperability and PATH settings allow it; this alternative was suggested but not verified in the session.

### 2. Launch Debian as root

From Windows PowerShell:

```powershell
wsl -d Debian -u root
```

`-d` selects a distribution; `-u` selects the Linux user. WSL lets the controlling Windows account launch its distribution as root. This is a WSL-specific management capability, not an ordinary remote Linux login. The learner confirmed the root prompt appeared. A `#` prompt is a convention; `whoami` is a more reliable identity check.

### 3. Reset the local user password

From the authorised root session, substitute the actual local username for `YOUR_LINUX_USER`:

```bash
passwd YOUR_LINUX_USER
```

Enter and confirm a new password at the prompts. The terminal normally displays no characters while typing. Do not put a real password in a command, screenshot, chat or GitHub file.

`passwd` changes account passwords. A privileged administrator can generally reset a local user's password without knowing the old one; ordinary users normally need their existing password to change it. External identity providers, PAM configuration or special account policies may behave differently.

### 4. Exit root and verify

```bash
exit
```

From PowerShell, replacing the placeholder with the local username:

```powershell
wsl -d Debian -u YOUR_LINUX_USER
```

From the regular Debian session:

```bash
whoami
sudo whoami
```

Expected result: the first command displays the regular username; the second displays `root` when sudo authorises the command with its usual default target. The learner confirmed that the commands behaved as expected. Raw verification output was not provided; this record is based on that confirmation, not an independently captured transcript.

## Command reference

| Command | Purpose |
|---|---|
| `wsl -l -v` | List WSL distributions and their state/version. |
| `wsl -d Debian -u root` | Launch the selected WSL distribution as root. |
| `passwd USERNAME` | Change/reset a local account password as authorised. |
| `exit` | Leave the current shell. |
| `whoami` | Display the effective username. |
| `sudo whoami` | Run the identity command using sudo's authorised target user. |
| `sudo su` | Start `su` through sudo; normally opens a root shell if authorised. Not needed for this recovery or `lscpu`. |

## Security implications

- WSL root recovery is specific to the controlling Windows account and WSL management mechanism. It does not bypass remote server authentication.
- A regular Linux user without the current password or authorised administrative access cannot normally use `passwd` alone to recover a forgotten local password.
- On physical servers, virtual machines and cloud instances, use the authorised recovery mechanism for the environment and follow organisational policy.
- `sudo` applies the authorised target identity to a command; it does not permanently change the identity of the current shell. It may not prompt for a password on every invocation due to configuration or cached authentication.
- Prefer the least privilege needed for each task; avoid remaining in a root shell unnecessarily. Protect management-plane accounts, recovery mechanisms and credentials.
- Disk encryption can protect data at rest against certain unauthorised offline access; it is not a universal defence against an already authorised host administrator.

## What I learned

Learner reasoning: without the necessary privileges and access to infrastructure management, password recovery is not straightforward. `sudo` can execute commands under a more privileged identity; the expected output of `sudo whoami` is `root` under the default target configuration.

Instructor clarification: authorisation and authentication differ. Administrative recovery is not inherently malicious privilege escalation; it is legitimate when performed under the proper authority. Root is the privileged Linux account, not the Windows account itself.

## Independent reproduction

- [x] Identified Debian from PowerShell output.
- [x] Entered Debian root session (learner confirmation).
- [x] Password recovery and identity verification succeeded (learner confirmation).
- [ ] Explain the recovery steps and security boundary without notes.

Do not reset a working password merely for repetition; a verbal walkthrough or disposable lab environment is sufficient.

Next review: 2 December 2026.
