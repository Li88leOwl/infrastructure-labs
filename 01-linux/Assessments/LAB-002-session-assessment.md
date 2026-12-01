# LAB-002 — Session Assessment

Date: 2026-12-01  
Duration: Extended beyond the planned 30 minutes; exact active study time not measured  
Closed book: Initial SMT/cache recall only; lesson assessments were guided or followed instruction  
Type: Formative assessment, not the weekly closed-book assessment

## Theory questions, my answers and corrections

### Pre-lesson revision

| Question | Learner response (paraphrased) | Evaluation |
|---|---|---|
| Are four cores with two hardware threads each equivalent to eight cores with one thread each? | Recalled shared resources and SMT; did not explicitly resolve performance comparison. | Partial; eight comparable physical cores generally provide more parallel execution capacity for suitable workloads. |
| What happens when SMT is disabled on four cores? | Logical CPU count decreases because a hardware thread is disabled. | Correct after clarification: one execution context per core is removed; physical cores unchanged. |
| Why does L1 cache deliver the same data faster than RAM? | Cache is closer to processing cores. | Correct main idea; also recall faster memory technology. |

### Lesson questions

| Topic | Learner response (paraphrased) | Correction / assessment |
|---|---|---|
| 1. Why restrict browser SSD access? | Data integrity. | Accepted; confidentiality and availability also threatened. |
| 2. Why should a calculator run in user space? | Privileged errors could disrupt the OS's resource management; compared it to unrestricted bank vault access. | Accepted; fault isolation protects system stability. |
| 3. Does a syscall grant access to another user's confidential file? | Permission is required; access is not automatically granted. | Correct. |
| 4. Does sudo put ordinary application code in kernel mode? | Selected B: stays in user mode with elevated OS permissions. | Correct multiple-choice response. |
| Follow-up: Should a Ring 3 malicious application execute a Ring 0-only instruction? | No, it could damage the system. | Correct outcome; CPU rejects the instruction regardless of intent. |
| 5. Are Debian and Ubuntu identical if their kernel releases match? | No; system libraries can differ. | Correct. |
| 6. Can a network card work without a compatible driver? | Yes, but only if the required driver is installed; suggested third-party drivers. | Accepted underlying concept after correction: no normal network communication without compatible driver. |
| 7. Why is a malicious kernel module particularly dangerous? | Kernel mode can execute highly privileged instructions; lower ring numbers mean higher privilege; could crash the entire system. | Accepted with corrections: user-space threats are not always mitigable and kernel compromise can be silent rather than a crash. |

## Practical exercises

- Identified kernel release with `uname -r`.
- Identified Debian distribution with `cat /etc/os-release`.
- Listed modules and discussed dependency information with `lsmod`.

All three executed successfully; independent reproduction pending.

## Knowledge gaps

- Explain SMT performance differences independently, not just logical CPU count.
- Recall why cache latency differs from memory capacity, including memory technology.
- Distinguish root permissions from CPU privilege levels without choices.
- Explain why CPU restrictions apply regardless of intent.
- Distinguish built-in drivers from loaded modules.
- Recognize silent kernel compromise and residual user-space risks.

## Topics to revisit

System-call tracing remains deferred. No shell internals were assessed. Next closed-book recall should cover the gaps above before further progression.

## Result

Seven of seven lesson topic groups addressed and accepted, some after instructor clarification. This is a completion count, not a 100% independent test score. Three of three practical exercises completed with guidance. No independent retention score assigned for LAB-002.

Next revision date: 2026-12-02. Further target dates: 2026-12-04, 2026-12-07, 2026-12-14, 2026-12-30 (Day 1 = 1 December). These are revision targets, not calendar events or approved future lessons.
