# LAB-002 — Practical 001: Kernel, Distribution and Module Inspection

Date: 2026-12-01  
Environment: Debian GNU/Linux 13.5 (trixie), WSL 2, x86-64  
Status: Completed with instructor guidance; independent reproduction pending

## Objective

Identify the running kernel and distribution independently, inspect loaded modules and interpret module dependencies without modifying the system.

## Environment setup

Open the existing Debian WSL 2 terminal. No installation or elevated permissions were required. The original shell prompt, machine name, account name and Windows path have been omitted for privacy.

## Commands I executed

```bash
uname -r
cat /etc/os-release
lsmod
```

`uname -r` prints the running kernel release; `cat` displays the contents of the distribution identification file; `lsmod` displays currently loaded modules.

## Expected result

A kernel release string, distribution metadata, and a table of loaded modules showing their names, sizes and reference/dependency information. Kernel and distribution versions need not match.

## Actual result

### Exercise 1 — Kernel release

```text
6.18.33.2-microsoft-standard-WSL2
```

This identifies the running Microsoft-customized WSL 2 Linux kernel. The upstream-style portion is `6.18.33`; the remaining identifiers are vendor-specific.

### Exercise 2 — Distribution identification

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.5
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

Debian 13.5 is the distribution point release, not the kernel version.

### Exercise 3 — Loaded modules

```text
Module                  Size  Used by
intel_rapl_msr         16384  0
intel_rapl_common      40960  1 intel_rapl_msr
kvm_intel             368640  0
kvm                  1003520  1 kvm_intel
irqbypass              16384  1 kvm
battery                20480  0
ac                     16384  0
sch_fq_codel           16384  1
autofs4                45056  0
br_netfilter           28672  0
bridge                286720  1 br_netfilter
stp                    12288  1 bridge
llc                    12288  2 bridge,stp
ip_tables              28672  0
tun                    53248  0
```

15 modules were listed. `Size` is the reported module size in bytes; `Used by` includes a reference count and named dependent modules where available. The output is a snapshot, not a complete hardware inventory.

| Module | Function (summary) |
|---|---|
| intel_rapl_msr | Intel power/energy monitoring via model-specific registers |
| intel_rapl_common | Shared RAPL support |
| kvm_intel | Intel-specific KVM support |
| kvm | Core kernel virtualisation support |
| irqbypass | Interrupt bypass support |
| battery | Battery information |
| ac | AC adapter information |
| sch_fq_codel | Network queuing discipline |
| autofs4 | Automatic filesystem mounting |
| br_netfilter | Bridge packet filtering integration |
| bridge | Network bridging |
| stp | Spanning Tree Protocol support |
| llc | Logical Link Control support |
| ip_tables | IPv4 iptables framework |
| tun | Virtual TUN/TAP network interface support |

The module listing demonstrates the dependency chain `kvm_intel -> kvm -> irqbypass` (arrow means depends on). The presence of KVM modules does not establish that a VM is running within WSL. A zero reference count does not prove a module is safe to unload. Built-in functionality does not appear in `lsmod`.

## Errors and troubleshooting

No command errors observed. All three commands were read-only. No kernel module was loaded or removed. System-call tracing was not performed.

## What I learned

- The running kernel and distribution are independently identified and versioned.
- WSL 2 supplies a Linux kernel to the Debian environment.
- Kernel modules extend functionality, but not every driver is a loaded module.
- Inspecting a module list is different from changing kernel state.

## Independent reproduction

- [ ] Reproduced without notes
- [x] Needs revision (independent reproduction not yet tested)

Next review: 2026-12-02.
