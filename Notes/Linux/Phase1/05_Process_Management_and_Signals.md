# 05. Process Management, States, Signals & Load Average

> [!NOTE]
> Every container, microservice, and cron job in production is a **Linux process**. Understanding process states (`D`, `Z`, `R`), signals (`SIGTERM` vs `SIGKILL`), and Load Average prevents blind `kill -9` panics during outages.

---

## 1. Program vs. Process vs. Thread vs. Daemon

### Real-World Analogy: A Restaurant
```
• Program : The printed Recipe Book sitting on a shelf (binary on disk: /usr/bin/python3).
• Process : An active Kitchen cooking that recipe (allocated RAM, PID, file descriptors).
• Thread  : Multiple Chefs inside the same kitchen sharing the exact same counters & ingredients.
• Daemon  : A background Dishwasher running 24/7 with no customer-facing terminal (TTY = ?).
```

### How Processes Are Born (`fork` + `exec` + `PID 1`)
1. `fork()`: Parent clones itself into a child process.
2. `execve()`: Child replaces its memory image with the new program binary.
3. **PID 1 (`systemd`)**: Launched directly by the kernel at boot; ancestor of every process on the host (`pstree -p`).

---

## 2. The 5 Process States (`ps aux` / `top`)

| Code | State | What It Means | Can `kill -9` Stop It? |
| :---: | :--- | :--- | :---: |
| **`R`** | Running / Runnable | Actively on CPU or waiting in CPU run queue. | ✅ Yes |
| **`S`** | Interruptible Sleep | Waiting on network socket, keystroke, or timer. Wakes on signals. | ✅ Yes |
| **`D`** | **Uninterruptible Sleep** | Parked in kernel awaiting **disk / NFS / hardware I/O**. | ❌ **NO! Signal waits until I/O returns** |
| **`T`** | Stopped / Traced | Paused via `Ctrl+Z` (`SIGTSTP`) or `SIGSTOP`. | ✅ Yes |
| **`Z`** | **Zombie (`<defunct>`)** | Already dead (0 CPU, 0 RAM); entry waits for parent `wait()`. | ❌ **NO! Already dead** |

---

## 3. Zombie vs. Orphan Processes

```mermaid
flowchart LR
    subgraph ORPHAN["Orphan Process (Harmless)"]
        O1["Parent crashes / exits first"] --> O2["Child still ALIVE"]
        O2 --> O3["Kernel re-parents to PID 1 (systemd)"]
        O3 --> O4["systemd cleanly reaps on exit"]
    end
    subgraph ZOMBIE["Zombie Process (&lt;defunct&gt;)"]
        Z1["Child finishes & dies"] --> Z2["Parent alive, forgets wait()"]
        Z2 --> Z3["0 CPU, 0 RAM, holds PID slot"]
        Z3 --> Z4["Thousands exhaust pid_max!"]
    end
```

### How to Handle Zombies Safely in Production
- **1–2 zombies?** Harmless—they use zero CPU and zero RAM.
- **Thousands of zombies?** They exhaust `/proc/sys/kernel/pid_max` (~32,768), blocking new SSH logins and commands (`fork: retry: Resource temporarily unavailable`).
- **Resolution (never blindly kill critical parents without checking impact!):**
  1. Find the Parent PID: `ps -o pid,ppid,state,cmd | grep defunct`
  2. Nudge the parent first: `kill -CHLD <PPID>`
  3. If buggy/hung, gracefully restart the parent service (`systemctl restart <parent>`). When parent dies, PID 1 adopts and immediately reaps all zombies.

---

## 4. The Classic Load Average Trap (`Load = 42`, `CPU = 4%`)

> [!IMPORTANT]
> **Myth:** Load Average = CPU usage.
> **Linux Reality:**
> $$\text{Linux Load Average} = (\text{Runnable processes in } R) + (\text{Uninterruptible I/O processes in } D)$$

When Load Average spikes to **42** while CPU is **96% idle**, dozens of worker threads are frozen in **`D` state** awaiting a dead disk or hung NFS mount. Customers get **`504 Gateway Timeout`** even though CPU looks clean!

### How to Diagnose `D`-State Hangs
```bash
# 1. List D-state PIDs and their exact Kernel Wait Channel (wchan)
ps -eo pid,stat,wchan:25,cmd | grep " D "

# 2. Inspect exact kernel function & stack where PID is frozen
cat /proc/<PID>/wchan      # e.g. 'nfs_wait_bit' or 'io_schedule'
cat /proc/<PID>/stack

# 3. Read the Kernel Ring Buffer for disk/NFS/OOM hardware errors
dmesg -T | tail -40
dmesg -T | grep -iE 'nfs|scsi|error|oom|killed process'

# 4. If stuck on an unresponsive NFS share, force-lazy unmount
umount -f -l /mnt/stuck_share
```

---

## 5. Signals, Job Control & Priority (`nice`)

### The 6 Essential Signals
| # | Signal | Behavior | Catchable? | Production Use Case |
| :---: | :--- | :--- | :---: | :--- |
| **`1`** | `SIGHUP` | Hangup / Reload config | Yes | Hot-reload Nginx/Prometheus without dropping connections (`systemctl reload`) |
| **`2`** | `SIGINT` | Keyboard interrupt (`Ctrl+C`) | Yes | Stop foreground terminal commands |
| **`9`** | `SIGKILL` | Instant kernel kill | **NO** | Emergency last resort only (risks half-written files/DB corruption) |
| **`15`** | `SIGTERM` | Graceful shutdown (default `kill`) | Yes | **Always try first!** Allows cleanup, DB close, buffer flush |
| **`18`** | `SIGCONT` | Resume paused process | Yes | Resume background/frozen batch jobs |
| **`19`** | `SIGSTOP` | Freeze process in RAM | **NO** | Pause CPU-heavy job during business hours without losing progress |

### Surviving SSH Disconnects (`SIGHUP`)
When SSH drops, bash sends `SIGHUP` to foreground/background shell jobs, killing them.
- **Before starting:** `nohup ./backup.sh > backup.log 2>&1 &` (or run inside `tmux` / `screen`!)
- **Already running in foreground?** Rescue it in 3 steps:
  1. `Ctrl + Z` *(pauses job)*
  2. `bg %1` *(resumes in background)*
  3. `disown -h %1` *(removes from shell's SIGHUP list so logout won't kill it)*

### CPU Priority: `nice` and `renice`
- Scale runs from **`-20` (highest priority / greedy)** through **`0` (default)** to **`+19` (lowest priority / polite)**.
- **Security rule:** Regular users can ONLY increase nice values (`0` $\rightarrow$ `+19`); **only `root`** can assign negative nice values (`-20`).

```bash
nice -n 19 tar -czf backup.tar.gz /data    # Launch heavy backup politely
renice +15 -p 8820                          # Lower priority of running PID 8820
```
