# LAB-005 — Day 2 Assessment

Date: 30 December 2026  
Day 1: 29 December 2026 (main teaching; brief intro 15 Dec)  
Duration: not measured  
Closed book: classroom recall; no independent proctoring of notes or terminal use.  
Target: 80% strict first-attempt recall across all 25 questions.

Each question is one point only when its requested parts were independently correct, with partial and guided replies unscored. Theory multiple choice counts as the question's original format; follow-up hints do not count as independent. Wording and answers below are paraphrased from the session, including diagnostic distinctions agreed with the learner.

## Section I — Theory (10 questions)

| # | Topic | First response / correction | Point |
|---|---|---|---:|
| 1 | Rename within filesystem | C: directory entry changes, inode remains. | 1 |
| 2 | Hard-link backup | B: same inode, not independent contents. | 1 |
| 3 | Recreated symlink target | B (permanently broken) initially; recalled target pathname after hint but initially said deleted file, corrected to new file. | 0 |
| 4 | Deleted open log | C: application has an open reference. | 1 |
| 5 | Ownership changes | D: ctime; applies to broader inode status changes too. | 1 |
| 6 | Same inode number across filesystems | C: possible; not same underlying object. | 1 |
| 7 | Inode exhaustion despite free space | B: independent file creation may fail. | 1 |
| 8 | stat Blocks:8 | D (32768), then B (512); corrected to 8×512=4096. Alternate exercise 16×512=8192 correct after teaching. | 0 |
| 9 | Pipeline data transfer | B: stdout → stdin, not exit status. | 1 |
| 10 | Safe recursive investigation | C: discover, inspect and validate before deletion. | 1 |

**Theory: 8/10 (80%).**

## Section II — Command fluency (10 questions)

Correct commands below are explanations of the expected solution, not newly executed terminal evidence.

| # | Task | First response | Correction / diagnosis | Point |
|---|---|---|---|---:|
| 1 | Nested home directory | `mkdir -p ~/infrastructure/networking/lab001` | Correct. | 1 |
| 2 | /opt/application/releases/v2 → /var/log, relative | `cd ../../../../var/log` | Correct. | 1 |
| 3 | Resolve python3 | `command -v python3` | Correct. | 1 |
| 4 | Inodes of filesystem containing /var/log | `df -i` | Correct utility/options; missing requested scope. Guided retry `df -i /var/log`. | 0 |
| 5 | Recursive regular .log files under /var/log | `find . -type f -name "*.log"` | Correct search mechanics; wrong starting path. Guided retry `find /var/log -type f -name "*.log"`. | 0 |
| 6 | Count timeout lines ignoring case | `grep -i "timeout" /var/log/application.log \| wc -l` | Correct. | 1 |
| 7 | Hard link + inode list | `ln prodcution.conf production-backup.conf`; `ls -li` | Correct utilities and link type; filename typo. Corrected spelling. Chat inline-code formatting was not intended as literal Bash backticks, so not penalised. | 0 |
| 8 | Symbolic link | `ln -s production.conf current.conf` | Correct. | 1 |
| 9 | sshd_config metadata | `stat /etc/ssh/sshd_config` | Correct. | 1 |
| 10 | Copy, rename, inspect | `cp config.txt config-test.txt`; `mv config-test.txt config-uat.txt`; `ls -li` | Correct. | 1 |

**Command accuracy: 7/10 (70%). Command utility recognition: 10/10 (100%).** All three command misses were specificity or spelling issues: two scope/path problems and one typo, not selection of the wrong utility. Recognition is diagnostic, not extra credit in the official score. The learner identified path and spelling precision as major issues; an estimated 25% was conversational, not a measured rate. Precisely three of ten command tasks required correction.

## Section III — Practical troubleshooting (5 hypothetical incidents)

| # | Scenario | First response / correction | Point |
|---|---|---|---:|
| 1 | Reports fail, 100% inodes, 38% disk | Inode saturation correctly diagnosed; investigation plan omitted until prompted, then identified /var/log. Also check temp/cache/report directories on affected filesystem and count entries safely. | 0 |
| 2 | Deleted 40 GB log, 98% capacity remains used | Still referenced correctly suspected; needed prompt to explain closing the open reference. Open file descriptor, no links and final open reference released. | 0 |
| 3 | Release-v2 bug, v1 intact | Redirect to previous pathname (current → release-v1). Correct. Service and database handling remain separate production concerns. | 1 |
| 4 | ctime newer than mtime, suspected unauthorised edit | Ownership change suggested; possible but not certain; omitted evidence requirement until prompted, then cited logs. Timestamps cannot establish specific action, actor or intent. | 0 |
| 5 | Hard-link backup fails after direct editing | Both names reference original inode; independent copy using cp production.conf backup.conf. Correct for a new destination. Verify destination is not existing hard link, preserve needed metadata safely. | 1 |

**Troubleshooting: 2/5 (40%).** Three diagnoses were plausible or partially correct but the full response needed a prompt. These were written hypothetical situations, not independent live server work.

## Final result

| Component | Strict independent score |
|---|---:|
| Theory | 8/10 |
| Command fluency | 7/10 |
| Practical troubleshooting | 2/5 |
| Total | **17/25 (68%)** |

Target not reached overall. Learning and guided practical completed; independent mastery not claimed. Strong command utility recognition and improvement over same-day drills are genuine but should be retested. The two theory gaps were symlink replacement and allocation calculations. Command precision and investigative completeness are separate reinforcement categories.

## Topics to revisit

- Symlink resolution after the target path disappears and is recreated.
- stat Blocks × 512, distinct from I/O block size.
- Exact starting directory, filename and requested scope; command → options → path → syntax.
- Incident diagnosis → evidence → safe investigation → validation; don't assume the cause or delete/restart production resources blindly.
- Earlier open knowledge gaps remain (exit status, sticky bit, untested OS/CPU topics).

Spaced review targets: Day 4 1 Jan 2027; Day 7 4 Jan; Day 14 11 Jan; Day 30 27 Jan. Day 2 completed 30 Dec. These are targets, not new calendar bookings; command reminders already exist through 3 January, with Sunday review before approving the next weekly plan.
