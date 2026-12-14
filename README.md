# pwn-notes

Personal notes on Linux, security research, and CTF writeups. Currently deep diving into low-level systems through pwn.college.

## Contents

| File | Topic |
|------|-------|
| [linux-basics.md](linux-basics.md) | Linux CLI fundamentals |
| [redirection-piping.md](redirection-piping.md) | Redirection & piping |
| [path-hijacking-permissions.md](path-hijacking-permissions.md) | PATH hijacking & file permissions |
| [ownership-groups-suid.md](ownership-groups-suid.md) | File ownership, groups & SUID |
| [os-architecture-secure-boot.md](os-architecture-secure-boot.md) | OS architecture & secure boot |
| [processes-jobs.md](processes-jobs.md) | Processes, signals, fg/bg & exit codes |
| [x86-assembly-basics.md](x86-assembly-basics.md) | x86-64 assembly, registers, syscalls & build flow |
| [memory-dereferencing.md](memory-dereferencing.md) | RAM layout, virtual memory & dereferencing |
| [stack-heap-registers.md](stack-heap-registers.md) | Stack, heap, rsp, push/pop & program arguments |
| [hex-negative-numbers.md](hex-negative-numbers.md) | Hex, binary conversion & two's complement |
| [gdb-introspection.md](gdb-introspection.md) | objdump, strace & GDB for runtime analysis |
| [control-flow-comparisons.md](control-flow-comparisons.md) | cmp, jumps, loops, arrays of pointers & full examples |
| [shared-libraries-abi.md](shared-libraries-abi.md) | Shared libraries (.so), call mechanics, ABI & register shuffle |
| [abi-functions-syscalls.md](abi-functions-syscalls.md) | ABI rules, library wrappers vs raw syscall, caller/callee-saved & stack LIFO |
| [little-endian-sign-extension.md](little-endian-sign-extension.md) | Little-endian byte order, reading hex in Ghidra & sign extension (movsx/movsxd) |
| [syscall-read-write-file.md](syscall-read-write-file.md) | Chained syscalls: open → read → write → exit with register flow |
| [stack-frame-access.md](stack-frame-access.md) | Stack direction, caller frame access, stale data recovery (`[rsp ± offset]`) |
| [stack-rsp-rbp-clearing.md](stack-rsp-rbp-clearing.md) | `rsp` vs `rbp`, lazy deletion, manual loop & `rep stosq` stack clearing |
| [stack-scratch-distinct-bytes.md](stack-scratch-distinct-bytes.md) | Stack as 256-byte lookup table, counting distinct bytes, `movzx` & clear-scan-count pattern |
| [argv-envp-stack-layout.md](argv-envp-stack-layout.md) | `argc`/`argv`/`envp` layout at startup, `FOO=xxx` stack shifting, gdb vs shell address mismatch |
| [reverse-eng-binary-format.md](reverse-eng-binary-format.md) | Binary file format parsing, magic number vs version, `__attribute__((packed))`, GDB→Python `struct.pack` table |
| [binary-patching.md](binary-patching.md) | ELF binary patching: NOP, flip jumps, patch comparisons, hardcoded strings, `.find()` gotcha |
| [buffer-overflow-stack-frame.md](buffer-overflow-stack-frame.md) | Stack frame lifecycle, buffer overflow offset calc, canary, little-endian, exploit workflow |
