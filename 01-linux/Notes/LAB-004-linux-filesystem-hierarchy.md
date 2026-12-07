# LAB-004 — Linux Filesystem Hierarchy

Date started: 7 December 2026  
Status: **In progress — instructor-compiled draft for learner review**  
Environment: Debian on WSL2; identifying account names and workplace paths anonymised.

## What I covered

- `/` is the root of the Linux filesystem tree. `/root` is the root user's home directory, not the root of the entire filesystem.
- `/home` normally contains regular users' home directories. `/usr` contains installed software and related resources. `/mnt/c` exposes the Windows C: drive in this WSL environment.
- Absolute paths start at `/`; relative paths are interpreted from the current working directory. `ls /` lists the root directory without changing the working directory. `cd ..` moves to the parent directory.
- `ls -ld` displays the directory entry itself in long format. The first character identifies the file type; the next nine characters describe owner, group and other permissions. For a directory, read permits listing names, write permits changing entries (normally with execute), and execute permits traversal/search.
- A user account is distinct from its home directory. `/etc/passwd` contains local account records; `/etc/group` contains local group records. Deleting a home directory does not by itself delete the account.
- UID is a numeric user identifier. File ownership is associated with numeric IDs, not merely the displayed username. GID identifies a group. A user has a primary group and may have supplementary groups.
- Least privilege means giving users only the access necessary for their responsibilities. Unrestricted sudo increases the potential impact of account compromise.

## Practical evidence

Commands and observations below are from the classroom, with usernames replaced by `labuser` and output shortened where indicated. They are not newly executed results.

```bash
ls /
ls /home
ls /root
ls -ld /home /root /usr
```

Observed root entries included `bin boot dev etc home init lib lib64 lost+found media mnt opt proc root run sbin srv sys tmp usr var`. `/home` was listable; `/root` returned permission denied for the regular account. Directory permission fields observed: `/home` and `/usr` `drwxr-xr-x`; `/root` `drwx------`. The regular user cannot create files directly in the root-owned `/usr` directory under these permissions. Other access mechanisms, such as ACLs or capabilities, can affect effective permissions.

```bash
pwd
cd ..
whoami
echo $HOME
ls -ld "$HOME"
```

Observed navigation from `/usr` to `/`. The full requested `/home` to user-home navigation sequence was not submitted. The user's home directory was `/home/labuser` (anonymised) with mode `drwx------`. The `$HOME` form above is the portable equivalent of the literal path used during the exercise.

```bash
grep '^labuser:' /etc/passwd
id
grep '^sudo:' /etc/group
```

Anonymised account record: `labuser:x:1000:1000::/home/labuser:/bin/bash`. The original first grep attempt had a username typo and returned no output; its exit status was not checked. A corrected lookup returned the account record. A separate root lookup using `$(whoami)` returned `root:x:0:0:root:/root:/bin/bash`.

Anonymised `id` output:

```text
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users)
```

Seven listed groups including the primary group means six supplementary groups in this output. The `sudo` group record was `sudo:x:27:labuser`. The `x` is a password placeholder, not the actual group password hash; shadow group information is stored separately in `/etc/gshadow` on this system. Removing a user from the sudo group can revoke group-based privileges depending on sudo configuration and refreshed session credentials. No account or permission changes were performed in this exercise.

## Corrections and knowledge gaps

- Directory read and traversal permission do not imply write permission.
- Count supplementary groups separately from the primary group.
- The `x` in the group record is a placeholder, not the stored password hash.
- Recheck the exit status of a grep lookup with no match; not independently assessed today.

## Remaining work

Inspect and explain `/etc`, `/var`, `/tmp`, `/boot`, `/proc`, `/sys`, `/dev` and other relevant directories. Practise complete absolute/relative navigation. Finish LAB-004 practical evidence and assess recall without notes. Detailed file permissions and user/group administration will be revisited in LAB-006 and LAB-007.

No independent LAB-004 retention score has been assigned. The weekly assessment on 7 December covered LAB-001 through LAB-003 only.
