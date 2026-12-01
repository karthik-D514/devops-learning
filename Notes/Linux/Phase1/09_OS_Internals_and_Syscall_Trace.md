# 09. OS Internals, Virtual Memory & `strace` Syscall Triage

> [!NOTE]
> Applications run in restricted **User Space** and cannot touch disks, network cards, or memory directly. Every file open, socket send, or process spawn crosses into **Kernel Space** via a **System Call (`syscall`)**—which you can watch live using `strace`.

---

## 1. User Space vs. Kernel Space

```
+-------------------------------------------------------------+
|  USER SPACE (Ring 3 — Restricted)                           |
|  bash, python3, nginx, java                                 |
|  • Crashes kill ONLY that process (segfault).               |
|  • Must ask kernel via syscalls: openat(), read(), fork().  |
+-----------------------------┬-------------------------------+
                              │  System Call Trap (syscall)
                              ▼
+-------------------------------------------------------------+
|  KERNEL SPACE (Ring 0 — Full Hardware Authority)            |
|  Linux Kernel: VFS, Scheduler, Memory Paging, Net Stack     |
|  • Direct access to CPU, DRAM, NVMe, NIC hardware.          |
|  • Fatal error here = Kernel Panic (entire OS halts).       |
+-------------------------------------------------------------+
```

### Shell vs. Terminal vs. Terminal Emulator
- **Terminal Emulator:** The GUI window (Windows Terminal, GNOME Terminal, PuTTY) that renders characters on screen and sends keystrokes.
- **Shell (`bash`, `zsh`):** The command-line interpreter reading your text, expanding variables/wildcards, searching `$PATH`, and launching programs via `fork()` + `execve()`.

---

## 2. Virtual Memory, Pages & Swap Mechanics

- Every running process receives its own isolated **Virtual Address Space** (divided into 4KB **Pages**), preventing App A from reading App B's passwords in RAM.
- The CPU's **MMU** (Memory Management Unit) maps Virtual Pages $\leftrightarrow$ Physical RAM **Frames**.
- **Page Fault:** Accessing a virtual page not yet in RAM (or swapped out) triggers a minor/major page fault so the kernel loads it transparently.
- **Swap Thrashing:** When RAM fills up and active pages constantly bounce between RAM and slow disk swap (`vmstat` shows heavy `si`/`so`), latency spikes 1000x before the **OOM Killer** steps in.

---

## 3. Tracing Command Execution (Typing `awk` in Bash)

1. Terminal sends keystrokes (`awk ...`) via PTY to `bash`.
2. `bash` tokenizes input, expands quotes/globs/variables, and skips aliases/builtins if none match.
3. `bash` scans directories in **`$PATH`** (`/usr/local/bin:/usr/bin:...`) to locate `/usr/bin/awk`.
4. `bash` calls **`fork()`** to clone a child shell, then **`execve("/usr/bin/awk", ...)`** to overwrite memory with the `awk` binary.
5. Dynamic linker (`ld-linux.so`) loads shared libraries (`libc.so`).
6. `awk` opens target files via **`openat()`** + **`read()`** syscalls, writes stdout via **`write()`**, and calls **`exit_group(0)`** so `bash` prints the next prompt.

---

## 4. `strace`: Finding Hidden Errors in Seconds

When a compiled binary crashes with a vague message like *"Error: No such file or directory"* or hangs indefinitely without writing logs, **`strace`** prints every syscall the program sends to the kernel!

### Real-World Example: Binary Fails Without Naming Missing File
```bash
# Trace ONLY file-related syscalls and filter for failures (ENOENT = missing, EACCES = perms)
strace -f -e trace=file /opt/app/mybinary 2>&1 | grep -E 'ENOENT|EACCES'

# Example output reveals the secret hardcoded path!
# openat(AT_FDCWD, "/etc/mybinary/license.key", O_RDONLY) = -1 ENOENT (No such file or directory)
```

### Useful `strace` Patterns
```bash
# 1. Summarize syscall time & error counts for a slow command
strace -c ls /var/log

# 2. Attach to a live frozen process (press Ctrl+C to detach safely)
strace -p <PID>

# 3. Trace only network socket activity (connect, sendto, recvfrom)
strace -f -e trace=network curl -s https://example.com >/dev/null
```

> [!WARNING]
> `strace` attaches via `ptrace`, pausing the traced process briefly on every syscall—use sparingly on ultra-high-throughput production databases!
