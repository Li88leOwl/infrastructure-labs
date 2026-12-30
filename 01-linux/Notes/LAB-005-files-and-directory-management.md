# LAB-005 — Files and Directory Management

Date: 29–30 December 2026 (brief introduction on 15 December)  
Environment: Debian 13 on WSL2  
Status: Initial learning and guided practice complete; Day 2 assessment complete; reinforcement required.

This instructor-reviewed notebook is compiled from my classroom explanations and terminal evidence, with corrections clearly incorporated. I should review it and add my own independent explanation before committing.

## What I learned

A directory is a special file whose entries associate names with filesystem objects (inode numbers on conventional Linux filesystems). A regular file contains data. An inode holds metadata and information needed to locate contents, not its filename.

- `mkdir -p` creates missing parent directories and tolerates an existing directory. A single nested path has slash separators, not argument-separating spaces.
- `touch` creates an empty file if missing; on an existing file it updates timestamps by default rather than clearing contents.
- `ls -li` displays inode number, file type/mode, link count, owner, group, size, modification time and name.
- A rename within the same filesystem changes directory entries without creating a new inode for the moved object. A cross-filesystem move can be implemented as copy followed by removal instead.
- `cp source destination` creates a separate file when the destination is new. An existing destination may be overwritten or refer to the same file; verify paths before copying.
- `rm` removes a directory entry. Unlinking the last hard link does not free a file still held by open references.

## Hard links and symbolic links

| Property | Hard link | Symbolic link |
|---|---|---|
| Creation | `ln target link` | `ln -s target link` |
| References | Existing inode | Pathname |
| Inode | Shared with other names for that file | Separate inode |
| Target hard link count | Increases | Unchanged |
| Target pathname disappears | Other hard-link names remain usable | Link may become dangling |
| Name recreated with a different inode | Existing hard link still references its original object | Future path resolution can reach the new file |
| Different filesystem | Not allowed | Allowed, if target path resolves |
| Directory targets | Generally not allowed for ordinary hard links | Allowed |

Hard-link names are peers, not independent copies. A change to the shared file's contents through one name is visible through another. Replacing a directory entry with a new file is different from editing its existing inode.

A relative symbolic link target is interpreted relative to the directory containing the link, not the calling shell's current directory. A dangling link still exists as a filesystem object even though opening it normally fails. A symbolic link does not bypass permissions.

An inode number is unique for existing objects within a filesystem, not across all filesystems and not across time. Device ID plus inode number identifies a live filesystem object in the usual Linux context. After all links and open references are released, the inode and allocated storage can become available for reuse; deletion does not guarantee immediate data overwriting.

### My explanation (paraphrased from submitted answers)

I predicted a rename would retain inode 2974. Copying created an independent inode. A hard link is not an independent copy, so changes to the shared contents can be seen through both names. Inode 2974 was later reused after its original names were removed. A symbolic link can find another file under the same name, because it stores the pathname, not the original inode. I initially confused the target replacement behaviour and need to recall it independently again.

### Operational examples

- A log may disappear from directory listings while remaining open through a running application's file descriptor. Storage is reclaimed only after there are no remaining hard links or open references. Confirm the cause before arranging an approved service reload/restart; do not blindly stop production processes.
- A stable `current` symlink can reference separate versioned releases. A rollback can redirect that link to the previous release if still available, but a full rollback may require service reloads, database migration handling and compatibility verification.
- A hard link is unsuitable as an independent backup before in-place edits.

## Metadata and timestamps

`stat file` reports file metadata. The WSL experiment showed:

| Timestamp | Meaning |
|---|---|
| atime | Last data access, subject to mount policy (e.g. relatime/noatime) |
| mtime | Last content modification |
| ctime | Last inode status change, e.g. permissions, ownership, link count or content modification; not creation time |
| btime | Birth/creation time, where supported |

Changing mode from 0644 to 0600 updated only ctime in our evidence. Appending data with `>>` updated mtime and ctime. Timestamp differences alone do not prove the identity or intent of an actor or the exact change; correlate with audit logs, permissions, configuration history and change approvals.

## Logical size, allocated storage and inode capacity

GNU `stat` reports Blocks in 512-byte units by default on this Linux system. IO Block is the preferred I/O transfer size, not the multiplier for Blocks.

Actual file size changed from 16 to 36 bytes while Blocks remained 8 (8 × 512 = 4096 bytes). The extra data fit into already allocated storage. Allocation varies by filesystem and features such as sparse files, inline data and compression; metadata and shared blocks can complicate accounting.

Hypothetical 1,000,000 files × 36 bytes = 36 MB logical content, but at 4096 allocated bytes each, 4.096 GB allocated file storage, excluding additional metadata. Monitor inode consumption as well as disk capacity.

- `df -h .` reports human-readable capacity of the filesystem containing the current directory.
- `df -i .` reports inode capacity on that filesystem.
- On a filesystem with exhausted inode capacity, creating a new independent file may fail even when free data blocks remain. Existing hard-link creation does not require a new file inode but can still fail for other reasons (directory space, permissions, link limits).

## Search, pipelines and command boundaries

| Command | Purpose |
|---|---|
| `find . -type f -name "*.txt"` | Discover regular files ending in .txt recursively |
| `find . -type l -name "*.txt"` | Discover symbolic links with that name pattern (default: do not follow links) |
| `grep "ERROR" application.log` | Find matching case-sensitive lines in a file |
| `grep -i "error" application.log` | Match without regard to letter case (not filename case) |
| `find . -type f -name "*.txt" \| wc -l` | Count output lines for ordinary filenames |
| `grep -i "error" application.log \| wc -l` | Count matching lines, not total pattern occurrences |
| `command -v python3` | Inspect how the shell resolves a command, without running it |

A pipe connects standard output (file descriptor 1) of one complete command to standard input (descriptor 0) of another. Standard error normally remains separate. `&&` conditionally runs the second command only when the first exits successfully. `;` separates commands regardless of the first result. Pipeline status is normally the last command's status in Bash; a count of zero does not alone prove that a search succeeded. Whitespace separates command arguments, and quoted wildcard patterns prevent the shell expanding them before find sees them. Backticks typed literally are command substitution; Markdown inline backticks in a chat are not necessarily literal shell syntax.

Counting find output with wc -l assumes paths do not contain newlines; robust arbitrary-filename counting is a later topic.

## Safe operation

Discover → inspect → verify scope/authorisation → execute → validate. Never infer that a file is expendable merely from its extension. Preview recursive searches before considering destructive actions; no destructive recursive search was executed in this lab. Check the utility, options, exact path and syntax.

## What I still need to reinforce

- Symlink resolution when a pathname is recreated with a different inode.
- Calculate allocated bytes using Blocks × 512.
- Apply exact requested paths to commands; check filename spelling and starting directory.
- Explain root cause, investigation and safe next step in incident scenarios, not just the likely resource.
- Continue practicing shell composition, pipe placement and exit statuses.

## References to consult

Suggested local manuals (not a claim of completed reading): `man 1 stat`, `man 7 inode`, `man 7 symlink`, `man 1 ln`, `man 1 find`, `man 1 grep`, `man 1 df`, `man 1 bash`.

See [practical evidence](../Labs/LAB-005-practical-file-management.md), [Day 2 assessment](../Assessments/LAB-005-assessment.md) and [pipeline troubleshooting](../../Troubleshooting/TRB-006-shell-pipeline-errors.md).
