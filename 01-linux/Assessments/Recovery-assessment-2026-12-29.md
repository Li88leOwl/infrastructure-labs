# Recovery assessment — LAB-001 to LAB-004

Date: 29 December 2026  
Mode: closed-book classroom recall; unaided responses not externally proctored.  
Duration: not measured.  
Purpose: post-Christmas recovery before LAB-005.

One point per fully correct first response (as scored in the classroom); guided replies separate. Questions and answers paraphrased from the discussion.

| # | Topic | First attempt and outcome | Independent |
|---|---|---|---:|
| 1 | 4 cores × 2 hardware threads, 12 runnable threads | 8 logical CPUs and concurrency correct; CPU scheduling/context switching selected after multiple-choice follow-up. | 0 |
| 2 | L1 miss, L2 miss, L3 hit | Two misses, one hit, no RAM lookup needed for that requested data. | 1 |
| 3 | sudo and privilege rings | Ring 3 chosen, then explained root is OS-level privilege on requested follow-up; accepted as in classroom. | 1 |
| 4 | Module dependencies | kvm_intel → kvm → irqbypass correct. | 1 |
| 5 | write(2,...,14)=14; exit 1 | stderr, bytes written, successful syscall correct; exit 1 mistaken for application success. Corrected via comparison with exit 0. | 0 |
| 6 | PATH and command resolution | PHP 8.2 correct; absolute PHP 8.5 path correct; could not recall command -v even after hint. | 0 |
| 7 | Relative navigation /home/labuser/projects to /var/log | Missed a parent step and separator; correct answers after guided examples. Later same-day independent drill correct. | 0 |
| 8 | Historical crash: /proc vs /var/log | Chose retained logs; procfs only exposes live process information. | 1 |
| 9 | Sticky bit and file write/delete | Correct on modifying world-writable file; missed sticky bit for deletion, corrected after prompt. | 0 |
| 10 | Kernel and distro identity | uname -r and cat /etc/os-release correct. | 1 |

**Result: 5/10 (50%) fully correct independently; 9/10 (90%) correct after reinforcement.** This is the classroom scoring convention; partial/guided corrections are not independent retention.

## Same-day supplementary command drill

Not included in recovery score or 30 December assessment. Correct relative path recalled after repeated practice; command -v recalled without its operand, clarified; mkdir -p recalled but home/path composition required correction; df -i confused with dh -i; stat missing leading slash; grep pipeline had filename case error; find pipeline first wrong type then corrected; ln -s correctly recalled; copy command confused with touch/mv until final copy/rename/list sequence correctly constructed.

## Next review

Continue reinforcing exit status vs syscall result, sticky bit and path precision; specific command resolution retested successfully on 30 December. No claim that all earlier modules or OS topics were retested.
