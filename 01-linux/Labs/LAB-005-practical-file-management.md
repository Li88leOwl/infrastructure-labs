# LAB-005 — Practical: File Management and Filesystem Inspection

Date: 29 December 2026  
Environment: Debian on WSL2; regular user  
Status: Guided exercises completed; independent reproduction pending for the full practical.

## Objective

Observe file identity, directory entries, hard and symbolic links, timestamp changes, allocation and shell searching/counting using disposable lab files.

## Environment setup

```bash
mkdir -p ~/infrastructure-practice/lab005
cd ~/infrastructure-practice/lab005
pwd
```

Learner confirmed `/home/labuser/infrastructure-practice/lab005` (anonymised). All terminal evidence below is from the learner's submitted session, not a fresh execution. Identifying account names and workplace hostnames are redacted. Selected output is shortened.

## Commands I executed and observed results

### 1. File creation, rename and copy

```bash
touch report.txt
ls -li
mv report.txt backup.txt
ls -li
cp backup.txt copy.txt
ls -li
```

```text
2974 -rw-r--r-- 1 labuser labuser 0 Dec 29 11:41 report.txt
2974 -rw-r--r-- 1 labuser labuser 0 Dec 29 11:41 backup.txt
2975 -rw-r--r-- 1 labuser labuser 0 Dec 29 11:48 copy.txt
```

Observed: rename retained inode 2974; copy had separate inode 2975. Output above combines successive observations, not a single listing.

### 2. Hard link creation and removal

```bash
ln backup.txt alias.txt
ls -li
rm backup.txt
ls -li
rm alias.txt
ls -li
```

| Stage | Observed file names and inode/link count |
|---|---|
| After ln | alias.txt and backup.txt: 2974 / 2 each; copy.txt: 2975 / 1 (learner confirmed presence, omitted in pasted listing) |
| After rm backup.txt | alias.txt: 2974 / 1; copy.txt: 2975 / 1 |
| After rm alias.txt | copy.txt: 2975 / 1 only |

No open-file-descriptor retention experiment was executed. Storage reclamation of an open deleted log was discussed hypothetically.

### 3. Symbolic link, dangling path and inode reuse

```bash
ln -s copy.txt shortcut.txt
ls -li
mv copy.txt renamed.txt
ls -li
cat shortcut.txt
```

Initial symbolic link listing:

```text
2975 -rw-r--r-- 1 labuser labuser 0 Dec 29 11:48 copy.txt
2867 lrwxrwxrwx 1 labuser labuser 8 Dec 29 12:23 shortcut.txt -> copy.txt
```

The target's link count stayed 1. After the rename:

```text
2975 -rw-r--r-- 1 labuser labuser 0 Dec 29 11:48 renamed.txt
2867 lrwxrwxrwx 1 labuser labuser 8 Dec 29 12:23 shortcut.txt -> copy.txt
cat: shortcut.txt: No such file or directory
```

New target at the old pathname:

```bash
echo "I am a new file" > copy.txt
ls -li
cat shortcut.txt
```

```text
2974 -rw-r--r-- 1 labuser labuser 16 Dec 29 12:38 copy.txt
2975 -rw-r--r-- 1 labuser labuser  0 Dec 29 11:48 renamed.txt
2867 lrwxrwxrwx 1 labuser labuser  8 Dec 29 12:23 shortcut.txt -> copy.txt
I am a new file
```

The new file reused inode 2974; the symlink resolved the same pathname even though it now referenced a different inode than originally. `>` creates a file if absent or truncates an existing file before writing; it was used here on a disposable absent pathname.

### 4. Metadata inspection and timestamps

```bash
stat copy.txt
chmod 600 copy.txt
stat copy.txt
echo "Infrastructure Labs" >> copy.txt
stat copy.txt
```

Selected observed metadata (29 December, EAT; times shortened to milliseconds):

| Field | Initial | After chmod | After append |
|---|---|---|---|
| Inode | 2974 | 2974 | 2974 |
| Device | 8,48 | 8,48 | 8,48 |
| Links | 1 | 1 | 1 |
| Mode | 0644 | 0600 | 0600 |
| UID/GID | 1000/1000 | 1000/1000 | 1000/1000 |
| Size | 16 | 16 | 36 |
| Blocks / IO Block | 8 / 4096 | 8 / 4096 | 8 / 4096 |
| Access | 12:38:36.473 | 12:38:36.473 | 12:38:36.473 |
| Modify | 12:38:36.469 | 12:38:36.469 | 14:30:19.045 |
| Change | 12:38:36.469 | 14:28:00.657 | 14:30:19.045 |
| Birth | 12:38:36.469 | 12:38:36.469 | 12:38:36.469 |

As predicted, chmod changed ctime only; appending changed mtime and ctime. 8 × 512 = 4096 reported allocated bytes; preferred I/O size is not the reporting multiplier.

### 5. Capacity inspection

```bash
df -h .
df -i .
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd       1007G  680M  955G   1% /
Filesystem       Inodes IUsed    IFree IUse% Mounted on
/dev/sdd       67108864 11067 67097797    1% /
```

Actual inode use ≈ 0.0165%; df rounds displayed percentages. This is guest-visible WSL2 filesystem capacity, not proof of corresponding available host physical storage. No inode exhaustion was induced.

### 6. Search and pipelines

```bash
find . -type f -name "*.txt"
find . -type l -name "*.txt"
printf "Linux\nNetworking\nCloud\n"
printf "Linux\nNetworking\nCloud\n" | wc -l
find . -type f -name "*.txt" | wc -l
```

Observed results:

```text
./life.txt
./copy.txt
./renamed.txt
```

Symbolic-link search returned `./shortcut.txt`. The additional regular file life.txt appeared in the learner's listing; creation not documented. The standalone printf printed three lines. Both the printf and find counting pipelines returned `3` (the latter after guided syntax correction). The grep examples and the symlink-count pipeline were classroom command-construction exercises, not verified terminal executions. No find -delete command was executed.

## Expected result and actual result

The practical evidence confirmed inode preservation during rename, independent inode on copy, shared hard-link count, pathname-based symlink resolution and actual inode reuse, metadata timestamp differences, allocated vs logical size, and filtering/pipe counting. Errors in file-type filters and pipeline syntax required guidance.

## Errors and troubleshooting

See [TRB-006](../../Troubleshooting/TRB-006-shell-pipeline-errors.md). A blank result with `-type s` meant the socket filter matched no files in the workspace, not that find itself failed. The source command was incomplete when the pipe was placed between an option and its argument.

## What I learned

Observe the actual inode and link count instead of assuming that two filenames imply two files. Verify exact path and command boundaries. Preview any recursive operation before considering a modification.

## Independent reproduction

- [ ] Reproduced full practical without notes
- [x] Needs revision

Day 2 written assessment: 30 December, 17/25 fully correct at first attempt. Practical incident scenarios were hypothetical; they do not establish independent terminal execution. Elapsed terminal timestamps span several hours, with breaks; active study time was not measured.

Next review: 1 January 2027 (Day 4 target). Continue command drills and safe independent lab reproduction.
