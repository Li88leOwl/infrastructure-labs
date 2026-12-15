# LAB-004 — Filesystem Hierarchy Assessment

Date: 15 December 2026  
Duration: not measured  
Closed book: classroom recall; no external notes or independent proctoring verified.  
Status: reviewed, not independently mastered.

## Theory questions and my answers

The following are paraphrases of the questions and learner responses, with instructor corrections. Each question receives one point only for independently correct understanding of the requested concept; partial answers and guided retries are not scored as independent.

| # | Topic | Learner response / correction | Independent |
|---|---|---|---|
| 1 | Configuration, logs, live processes, devices | Recalled /etc (typing error), /proc, /sys; /logs incorrect. Correct log location is /var/log. | 0 |
| 2 | /tmp vs /var/tmp | /var/tmp is longer-lived and expected to survive reboot; cleanup policy still applies. | 1 |
| 3 | Process exits and /proc | Identified process completion but needed a reminder that procfs is virtual and exposes live kernel information. | 0 |
| 4 | /sys vs /dev | Explained kernel representation of devices vs interfaces for interacting with devices. | 1 |
| 5 | Backup failure domain | Chose a separate physical disk to reduce shared disk failure risk. | 1 |
| 6 | Raw device permissions and CIA | Identified disclosure and disruption risks; integrity was confused with deduplication. Integrity concerns unauthorised or unintended data changes. | 0 |
| 7 | Empty /boot in WSL2 | Rejected conclusion of missing kernel, but used distro identification as proof. Correct kernel check: uname -r. | 0 |
| 8 | Absolute and parent navigation | cd /var/log correct; incorrectly said navigation outside current directory was impossible. Parent navigation clarified. | 0 |
| 9 | Relative navigation | Needed correction for upward steps and path separators from /home/student/projects to /var/log (cd ../../../var/log). Later correctly answered cd ../../etc from /var/log. | 0 |
| 10 | Account vs home directory | Correctly distinguished removal of home directory from removal of account record in /etc/passwd. | 1 |

Theory: **4/10 independently correct**. All topics subsequently reviewed; partial responses showed progress but need a fresh retry.

## Practical exercises

| # | Task | Observation | Independent |
|---|---|---|---|
| 1 | Identify current working directory | pwd correctly recalled and executed. | 1 |
| 2 | Move to own Linux home | Reached /home first; cd ~ after correction. Explicit pwd missing. | 0 |
| 3 | Relative navigation to /var/log | cd ../../var/log correct from home; prompt confirms target, explicit pwd omitted. | 1 |
| 4 | Detailed listing | ls -lah executed correctly. | 1 |
| 5 | Inspect /tmp, /var/tmp, /root without changing directory | Needed a hint before executing ls -ld with separate absolute operands. | 0 |

Practical: **3/5 independent by command-recall rubric**; this is not a strict pass on all verification requirements.

## Additional sticky bit question

The learner identified `t` and restricted deletion/renaming. Accepted 1/1 independently, with clarification that the entry owner, directory owner or privileged process can remove/rename an entry subject to other permissions. It does not make file contents read-only.

## Result

| Component | Independent |
|---|---:|
| Theory | 4/10 |
| Practical navigation | 3/5 |
| Sticky bit follow-up | 1/1 |
| **Total** | **8/16 (50%)** |

This is an instructor reconstruction of classroom recall, not a new quiz or official certification. Guided answers are not counted. The sticky bit follow-up is scored separately from the ten theory questions. Device numbering, group membership and exact procfs disappearance were not independently retested in this final assessment.

## Knowledge gaps and topics to revisit

1. Absolute vs relative paths: identify current directory, count parent steps, then use the actual path.
2. /proc vs persistent logs, /sys vs /dev, PID lifecycle, and device naming.
3. Kernel vs distribution identification on WSL2.
4. UID/GID, group counting, permission semantics and CIA triad.
5. Independently repeat the navigation sequence with explicit pwd checks; inspect a procfs process before and after exit.

## Next revision date

Next approved study session: short closed-book targeted recall. Day 14 target: 20 December 2026; Day 30: 5 January 2027. Do not mark topics retained until independent recall is demonstrated. No calendar events are created by this record.
