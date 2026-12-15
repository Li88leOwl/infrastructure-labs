# LAB-004 — Linux Filesystem Hierarchy

Date started: 7 December 2026  
Date completed: 15 December 2026  
Status: **Initial study and guided practical complete — independent retention needs revision; learner review pending**  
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

Observed navigation from `/usr` to `/`. The full requested `/home` to user-home navigation sequence was not submitted on 7 December; a later session reached the home directory using `cd ~`. The user's home directory was `/home/labuser` (anonymised) with mode `drwx------`. The `$HOME` form above is the portable equivalent of the literal path used during the exercise.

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

## What I covered subsequently (9–15 December)

| Path | Role | Observation or operational relevance |
|---|---|---|
| `/etc` | Host and system configuration | Account records, hostname, networking, SSH and sudo configuration. Unauthorised edits can break dependencies or weaken security. |
| `/var` | Variable data | Logs, caches, package state and spools. Growth can fill a filesystem. |
| `/var/log` | Log files | Current and rotated logs were visible. Historical records help diagnose incidents; retention and permissions matter. |
| `/tmp` | Short-lived temporary files | May be cleared on reboot or by policy. |
| `/var/tmp` | Longer-lived temporary files | Normally expected to survive reboots, but not permanent storage. |
| `/proc` | Virtual filesystem exposing process and kernel information | PID directories reflect live processes, not historical records. |
| `/sys` | Virtual filesystem exposing kernel device and driver representations | `/sys/class/net` showed `eth0` and `lo`. Devices may be virtual. |
| `/dev` | Device nodes and other device interfaces | Applications interact with devices through these interfaces; raw disk access is sensitive. |
| `/boot` | Boot-related files on conventional Linux installations | Empty apart from dot entries in this WSL2 distribution; does not prove absence of a running kernel. |
| `/mnt` | Mount locations | WSL presented Windows C: under `/mnt/c`. |

### Temporary directories and the sticky bit

Both `/tmp` and `/var/tmp` displayed `drwxrwxrwt`. Everyone may normally create entries, but the sticky bit restricts deletion/renaming of entries to the entry owner, directory owner or an appropriately privileged process. It does not itself prevent reading or modifying file contents; those depend on the file's permissions and other controls.

### Live kernel information versus historical evidence

`/proc/1/comm` returned `systemd`. The background command `sleep 120 & echo $!` returned a process ID, and the matching `/proc/PID` directory was visible while it ran. Once a process exits and is reaped, its directory disappears. A PID can be reused. Unlike logs, procfs is not a reliable historical audit trail. The shell reported the sleep job finished; post-exit directory inspection was not submitted.

### Devices, partitions and failure domains

- `c` indicates a character device, `b` a block device. Character devices expose byte-oriented interfaces; block devices expose block-oriented access. Examples: `/dev/tty`, `/dev/null` and `/dev/sda`.
- Major/minor numbers identify device types and instances for kernel handling. The four guest-visible disks had major 8 and minors 0, 16, 32, 48. In this traditional sd numbering range a hypothetical partition 2 on sdb would be `/dev/sdb2`, major 8, minor 18. This naming/numbering pattern is not universal, nor does a disk have three partitions by default.
- The submitted `lsblk` showed four guest-visible disks, no listed partitions. WSL2 virtual disks are not evidence of four physical host disks.
- Partitions are logical divisions of a disk. If the underlying disk fails, partitions on it can all become inaccessible. A backup on another physical disk reduces the shared failure risk; it is not sufficient protection against every failure, e.g. host compromise or site loss.

### WSL2 kernel versus distribution

The running kernel identified itself as `6.18.33.2-microsoft-standard-WSL2` via `uname -r` and `cat /proc/sys/kernel/osrelease`. The distro identified itself as Debian GNU/Linux 13 (trixie), full version 13.8, via `cat /etc/os-release` on 15 December. Microsoft supplies the WSL2 Linux kernel outside the distro's own `/boot`; distro libraries and user-space tooling can differ even if kernel versions match. A failed `uname` invocation alone is not proof of a missing kernel.

### My explanation without notes (paraphrased from my classroom answers; corrections above)

- Historical logs help trace incidents and identify earlier fixes; disk exhaustion makes subsequent logging unreliable.
- Procfs is insufficient for historical investigation because its process information disappears once the process terminates.
- Sysfs is a window into the kernel's representation of devices/drivers; dev provides interfaces applications use to interact with devices.
- I would put backups on a different physical disk to avoid a shared single point of failure.
- Deleting a home directory is not the same as deleting the user account.
- Sticky bit limits who can delete or rename entries in a shared directory.

## What I still need to reinforce

- Exact paths: `/var/log`, `/var/tmp`; relative paths using each `..` and slash precisely.
- Distinguish directory listing, traversal and modification permissions; sticky bit exceptions.
- UID/GID, supplementary group count, password placeholder; independently retest.
- Distinguish procfs, sysfs and device nodes without hints; reproduce the process disappearance check.
- Device naming and partition numbering; avoid assuming virtual/physical topology from names.
- Security: confidentiality = preventing unauthorised disclosure; integrity = preventing unauthorised or unintended alteration/destruction; availability = ensuring authorised access when needed.
- `uname -r` verifies kernel release; `/etc/os-release` identifies distribution.
- Detailed file permissions and user/group administration remain for later labs.

## References to consult

Local manuals: `man 7 hier`, `man 5 proc`, `man 5 passwd`, `man 5 group`, `man ls`, `man lsblk`, `man bash`. These are suggested references, not a record of pages already read.

See [practical evidence](../Labs/LAB-004-practical-filesystem-navigation.md), [session assessment](../Assessments/LAB-004-assessment.md) and [troubleshooting](../../Troubleshooting/TRB-005-linux-path-navigation.md). This notebook is a reviewed instructor compilation of the learner's own submitted explanations and terminal output, not a claim of independent mastery.
