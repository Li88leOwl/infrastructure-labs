# LAB-004 — Practical: Filesystem Inspection and Navigation

Date: 7–15 December 2026  
Environment: Debian GNU/Linux 13 on WSL2  
Status: Guided practical complete; independent reproduction incomplete.

## Objective

Identify Linux directory roles, navigate between directories, interpret directory and device permissions, and distinguish live kernel information from persistent logs.

## Environment setup

Use the regular Debian WSL account. No root privileges or modifications are required for these inspection exercises. Workplace hostnames, Windows account paths and Linux usernames have been replaced/redacted. Outputs are selected from the learner's submitted terminal evidence; they are not fresh executions.

## Commands I executed

### 1. Filesystem hierarchy and identity

```bash
ls /
ls /home
ls /root
ls -ld /home /root /usr
whoami
echo $HOME
id
grep '^sudo:' /etc/group
```

Observed: `/home` and `/usr` mode `drwxr-xr-x`; `/root` mode `drwx------` and listing denied. Home directory mode `drwx------` owned by the regular account. UID/GID 1000, seven listed groups including primary, six supplementary. See notes for account-record details.

### 2. Configuration, variable data and temporary directories

```bash
ls /etc
cat /etc/hostname
ls /var
ls -lh /var/log
ls -ld /tmp /var/tmp
```

Hostname successfully read (redacted). `/var` included backups, cache, lib, log, spool and tmp. Log listing included current and rotated `alternatives.log`, `dpkg.log`, `apt`, `journal` and `wtmp`. Rotation history is useful; a rotation policy was not inspected. Both temporary directories showed `drwxrwxrwt`.

### 3. Inspect live process and device information

```bash
ls /proc
cat /proc/1/comm
sleep 120 & echo $!
ls -ld /proc/$!
ls /sys
ls /sys/class/net
ls /dev
ls -l /dev/sda /dev/tty /dev/null
ls -l /dev/sda /dev/sdb /dev/sdc /dev/sdd
lsblk
```

Selected process evidence:

```text
systemd
[2] 1531
1531
dr-xr-xr-x 9 labuser labuser 0 Dec 9 14:57 /proc/1531
[2]+  Done                    sleep 120
```

The output confirms the job ran and later completed; the learner did not submit a second listing of the PID directory after it exited.

Network classes: `eth0 lo`.

```text
crw-rw-rw- 1 root root 1, 3 Dec 9 09:29 /dev/null
brw-rw---- 1 root disk 8, 0 Dec 9 09:29 /dev/sda
crw-rw-rw- 1 root tty  5, 0 Dec 9 09:29 /dev/tty
```

```text
NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda    8:0    0 356.9M  1 disk
sdb    8:16   0 159.4M  1 disk
sdc    8:32   0     2G  0 disk [SWAP]
sdd    8:48   0     1T  0 disk /mnt/wslg/distro
```

No partitions shown. These are guest-visible devices, not proof of actual host disk count or available physical capacity. Do not write to raw disks or change device permissions.

### 4. Boot and distribution

```bash
ls -lah /boot
uname -r
cat /proc/sys/kernel/osrelease
cat /etc/os-release
```

`/boot` contained only `.` and `..`. Both kernel inspection commands returned `6.18.33.2-microsoft-standard-WSL2`. Distribution output showed Debian 13 (trixie), full version 13.8.

### 5. Final navigation sequence (15 December)

| Task | Recorded evidence |
|---|---|
| Identify current location | `pwd` -> `/mnt/c/Users/[redacted]` |
| Go to Linux home | `cd /home` then `pwd` -> `/home`; corrected to `cd ~`, prompt showed `~`. |
| Navigate relatively to logs | `cd ../../var/log` -> prompt showed `/var/log`. |
| Inspect log directory contents | `ls -lah` -> total 84K, current/rotated logs and directory entries. |
| Inspect other directory entries without leaving logs | After a hint, `ls -ld /tmp /var/tmp /root` -> permissions shown below. |

```text
drwx------ 4 root root 4096 Oct 22 11:47 /root
drwxrwxrwt 4 root root   80 Dec 15 11:35 /tmp
drwxrwxrwt 3 root root 4096 Dec 15 11:35 /var/tmp
```

The second and third tasks did not include the requested follow-up `pwd`; prompts indicate location but are not separate command verification.

## Expected result

Absolute paths work from any current directory provided permissions allow access. Relative paths are resolved from the current directory. Listing absolute directory operands leaves the working directory unchanged. Procfs reflects live processes; device nodes identify kernel-managed interfaces. Kernel release and distro identification are independent.

## Actual result

The classroom exercises reached each directory, displayed the requested metadata after correction, and confirmed the WSL2 kernel/distro distinction. The final practical had 3/5 independently recalled tasks by the classroom rubric, with two guided. Missing explicit working-directory verification and post-exit procfs verification remain open.

## Errors and troubleshooting

- `ls -ld /tmp/var/tmp` failed: two intended paths had been combined into one.
- `pid` was not a shell command; `$!` provides the last background job PID.
- `sleep 120 &; echo $!` failed: `&` already terminates the background command.
- `cd /home` reaches the parent of the home directory, not the user's own home.
- `cat/tmp` was not the correct syntax or tool for directory metadata.

See [TRB-005](../../Troubleshooting/TRB-005-linux-path-navigation.md).

## What I learned

Read-only Linux inspection provides operational evidence. Logs and device access require careful permission controls. A filesystem location can be virtual or mounted; not every directory represents stored files on a physical drive.

## Independent reproduction

- [ ] Reproduced all tasks without notes
- [x] Needs revision

Next review: short independent recall at the next approved session; Day 14 target 20 December 2026. Unfinished checks: verify each navigation step with `pwd`; use a stored PID to inspect procfs both before and after a short sleep exits.
