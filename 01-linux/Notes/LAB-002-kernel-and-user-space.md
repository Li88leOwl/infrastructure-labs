# LAB-002 — Hardware, Kernel and User Space

Date: 2026-12-01  
Status: Understood and practised; independent retention pending  
Environment: Debian GNU/Linux 13.5 (trixie), WSL 2, x86-64

## What is it?

The kernel is the central component of a conventional operating system. It schedules CPU execution, manages memory, enforces protection, handles access to storage and networking, and provides services to programs. Hardware mechanisms assist the kernel in enforcing isolation. The kernel is not the entire operating system.

A Linux distribution supplies a usable environment around the Linux kernel: system libraries, utilities, shells, package management, configuration and services. Debian and Ubuntu may use the same kernel release while remaining different distributions.

## Why does it exist?

If applications could access all hardware and memory without restrictions, they could read confidential information, modify critical files, corrupt other applications or make the system unavailable. These risks correspond to confidentiality, integrity and availability (CIA).

Ordinary applications execute in user space with restricted access. Kernel space contains protected kernel code and data. Separation helps contain a typical application crash rather than allowing it to damage the whole operating system. This is fault isolation, not a guarantee against every failure or attack.

## How does it work?

### System calls

A system call is a controlled mechanism for a program to request a kernel service. Opening or reading a file, writing data and closing a file descriptor are examples (`open`/`openat`, `read`, `write`, `close`). A request does not grant authorization; the kernel applies relevant permission and security checks. An unauthorized request can fail with a permission error. Writes may be buffered before reaching persistent storage.

```text
User application -> system call -> kernel handler -> resource (if permitted)
User application <- result/error <- kernel handler
```

### CPU protection rings

On x86-64, protection rings represent processor privilege levels. Lower numbers mean higher privileges. Linux normally uses Ring 0 for kernel execution and Ring 3 for ordinary application execution. Rings 1 and 2 exist but are normally unused by Linux. User/kernel space describe protected execution environments and memory; user/kernel mode describe CPU privilege states.

A system call causes a controlled transition to kernel-mode code; after handling, the CPU returns to user mode. The application does not acquire arbitrary Ring 0 privileges. A Ring 3 attempt to execute a Ring 0-only instruction is rejected whether the program is legitimate or malicious. The CPU enforces privilege rules, not intentions.

Root is an OS-level identity/permission concept, not a CPU privilege ring. An ordinary application started through `sudo` (when configured to run as root) still runs its own code in user mode. Its requests to the kernel may have greater OS-level permissions. In WSL 2, guest kernel privilege remains subject to the virtualization boundary.

### Kernel and distribution versions

Observed kernel release: `6.18.33.2-microsoft-standard-WSL2`.

The conventional upstream stable version portion is `6.18.33`: major number, release series and stable patch level. Linux does not strictly follow Semantic Versioning; a major number change does not necessarily imply breaking changes. `.2` and the suffix are Microsoft-specific release identifiers; the precise build semantics were not independently verified in this record. Vendors use different suffixes and numbering schemes. A version string alone does not establish patch status because vendors may backport fixes.

Observed distribution: Debian GNU/Linux 13.5 (trixie), independently versioned from the running kernel. WSL 2 provides a Linux kernel in a managed virtual machine; the Debian user-space environment uses that kernel rather than necessarily booting Debian's usual packaged kernel.

### Device drivers and loadable kernel modules

Drivers allow the OS to communicate with devices. Working hardware does not guarantee OS usability: a compatible driver is required for normal operation. It may already be included in Linux or supplied separately; third-party installation is not inherently necessary.

A loadable kernel module (LKM) extends a running kernel, for example with device support, networking or filesystem functionality. Many drivers are modules; other drivers are built into the kernel. Not all modules are drivers. Compatible modules may be loaded without a restart, but loading/unloading can be restricted and dependencies matter.

`lsmod` lists loaded modules, not all available modules or built-in kernel functionality. A zero reference count alone does not establish that unloading is safe. On Windows, some drivers can also load dynamically; boot-dependent changes (such as enabling Hyper-V) or replacement of in-use system components may require restarting. Ordinary services usually do not.

## Real-world example

A browser requesting to save a PDF must operate through kernel-mediated services instead of unrestricted SSD access. A network card without compatible driver support may be unusable even if it is powered and physically functional. A malicious kernel module may operate with high privileges and undermine protections, modify data, hide activity or destabilize a server. It need not crash the system. User-space malware can still cause serious damage; isolation reduces risk but does not eliminate it.

## My explanation without notes

Recorded learner responses during the lesson (lightly paraphrased; not a separate closed-book test):

- Unrestricted storage access threatens data integrity.
- A fault in privileged application code could disrupt the OS's resource allocation, like unrestricted access to a bank vault.
- System calls do not automatically authorize access to a file.
- An application started with sudo still executes in user mode (selected B in multiple choice).
- The processor should reject a Ring 3 attempt to execute privileged instructions. Correction: the rule applies to all applications, not just malicious ones.
- Debian and Ubuntu may share a kernel but differ in system libraries and other user-space components.
- A network card needs compatible drivers; third-party drivers may be needed in some cases. Correction: without such a driver it cannot perform normal network communication.
- Kernel-mode code can execute privileged operations and threaten the entire system. Correction: compromise can be silent, and user-space threats are not always mitigable.

## What I still don't understand

Reinforce independently: root vs CPU privilege, universal privilege enforcement, built-in drivers vs LKMs, and silent kernel compromise. Practical system-call tracing was deferred. Shell internals were not taught in this session. Today's guided assessment is not a retention test.

## References

- [Linux kernel documentation](https://docs.kernel.org/)
- [Linux system calls manual](https://man7.org/linux/man-pages/man2/syscalls.2.html)
- [Microsoft WSL comparison](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)
- [Microsoft WSL 2 Linux kernel source](https://github.com/microsoft/WSL2-Linux-Kernel)
- Classroom discussion and observed terminal output, 1 December 2026.

References are suggested follow-up reading, not a claim that every page was consulted during the session.
