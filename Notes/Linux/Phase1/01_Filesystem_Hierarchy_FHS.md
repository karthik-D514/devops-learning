# 01. Linux Filesystem Hierarchy Standard (FHS)

> [!NOTE]
> Unlike Windows (`C:\`, `D:\`, `E:\`), Linux organizes every hard drive, USB stick, network share, and virtual kernel file under **one single inverted tree** starting at `/` (**root**).

---

## Visual Overview of the Tree

```mermaid
flowchart TD
    ROOT["/ (Root of Everything)"]
    ROOT --> BIN["/bin -> /usr/bin<br>Essential user commands"]
    ROOT --> SBIN["/sbin -> /usr/sbin<br>Admin / root commands"]
    ROOT --> ETC["/etc<br>Static config files"]
    ROOT --> USR["/usr<br>Installed apps & libraries"]
    ROOT --> VAR["/var<br>Variable growing data & logs"]
    ROOT --> OPT["/opt<br>3rd-party manual bundles"]
    ROOT --> TMP["/tmp<br>Short-lived temp files"]
    ROOT --> HOME["/home & /root<br>User & root home dirs"]
    ROOT --> PROC["/proc & /sys<br>Live kernel RAM views"]
    VAR --> VARLOG["/var/log<br>System & app logs"]
    VAR --> VARTMP["/var/tmp<br>Reboot-safe temp files"]
```

### Real-World Analogy: An Office Building
Think of Linux `/` as a **corporate office building**:
- **`/etc`** = The **rulebook cabinet** (configurations for how the building operates).
- **`/usr`** = The **approved software & tools closet** (installed by IT via `dnf`/`apt`).
- **`/opt`** = **Vendor contractor equipment** brought in independently (installed manually via `.tar.gz`, kept in its own self-contained box).
- **`/var/log`** = The **security guard's daily logbook** (keeps growing over time as events happen).
- **`/tmp`** = A **whiteboard wiped clean** at the end of the day (cleared on reboot).

---

## Complete Directory Reference

| Directory | Full Meaning | What Lives Here | Concrete Examples |
| :--- | :--- | :--- | :--- |
| **`/`** | Root directory | Top of the entire filesystem hierarchy. Never confuse with `/root`! | Everything branches from here |
| **`/etc`** | Editable Text Config | System-wide configuration files. Plain text, edited by admins. | `/etc/fstab`, `/etc/ssh/sshd_config`, `/etc/nginx/nginx.conf` |
| **`/bin`** | User Binaries | Essential user commands. (On RHEL 8/9, symlinked to `/usr/bin`). | `ls`, `cp`, `cat`, `grep`, `bash` |
| **`/sbin`** | System Binaries | Essential administrative binaries primarily for `root` (symlinked to `/usr/sbin`). | `fdisk`, `iptables`, `reboot`, `ip` |
| **`/usr`** | Unix System Resources | **Package-manager installed software**, libraries, docs. **NOT for user data or logs!** | `/usr/bin/python3`, `/usr/lib64/`, `/usr/share/doc/` |
| **`/usr/local`** | Locally Compiled Software | Software you compile manually from source (`./configure && make && make install`). | `/usr/local/bin/custom_tool` |
| **`/opt`** | Optional Software | Self-contained 3rd-party apps installed manually outside `dnf`/`apt`. | `/opt/datadog-agent/`, `/opt/google/chrome/` |
| **`/var`** | Variable Data | Files that **grow and change** during normal operation (logs, caches, mail queues). | `/var/log/`, `/var/cache/`, `/var/spool/` |
| **`/var/log`** | Log Files | Where every system daemon and application creates its log files/folders. | `/var/log/secure`, `/var/log/messages`, `/var/log/nginx/` |
| **`/tmp`** | Temporary Files | World-writable (`1777` Sticky Bit). Often mounted in RAM (`tmpfs`). Cleared on reboot. | Lock files, short-lived sockets, installer scratch |
| **`/var/tmp`** | Persistent Temp Files | Temporary files that **must survive a reboot** (retained ~30 days vs `/tmp` 10 days). | Large downloads, multi-reboot upgrade caches |
| **`/home`** | User Homes | Personal directories for standard users (`/home/alice`). | Dotfiles (`.bashrc`), user scripts |
| **`/root`** | Root's Home | Home directory exclusively for the `root` superuser. | `/root/.ssh/`, `/root/.bash_history` |
| **`/boot`** | Boot Files | Static files needed before the OS mounts `/` (Kernel `vmlinuz`, `initramfs`, GRUB2). | `/boot/vmlinuz-*`, `/boot/efi/` |
| **`/dev`** | Device Files | Special files representing hardware disks, terminals, and virtual devices. | `/dev/sda`, `/dev/nvme0n1`, `/dev/null`, `/dev/zero` |
| **`/proc`** | Process & Kernel Info | Virtual RAM filesystem (0 bytes on disk) exposing live kernel & PID metrics. | `/proc/cpuinfo`, `/proc/<PID>/status`, `/proc/cmdline` |

---

## Key Distinctions That Trip Up Beginners

### 1. `/usr` vs `/opt` vs `/usr/local`
- **Installed via `dnf install nginx`?** $\rightarrow$ Files go into **`/usr`** (`/usr/sbin/nginx`, `/usr/share/nginx/`).
- **Downloaded `agent.tar.gz` and extracted it?** $\rightarrow$ Keep it self-contained in **`/opt/agent/`**.
- **Downloaded source code and ran `make install`?** $\rightarrow$ Goes into **`/usr/local/`**.

### 2. `/var/log` vs `/usr`
Never store application logs in `/usr` or `/opt`. `/usr` can even be mounted read-only in hardened systems. Always configure services to log under **`/var/log/<appname>/`**.

### 3. `/tmp` vs `/var/tmp` & Separate Mounts
In modern Linux (`RHEL 9`, `Ubuntu`):
- `/tmp` is often a **`tmpfs`** (RAM-backed virtual filesystem). If `/tmp` hits 100% capacity while `/` still has 50GB free, check `findmnt /tmp` and `df -h /tmp`.
- Anything written to `/tmp` is wiped on reboot; use **`/var/tmp`** for temporary data that must survive a restart.

---

## Inspection Commands

```bash
# Check mounted filesystems, sizes, and types (spot separate /tmp, /var, /boot)
df -hT

# See exactly where /tmp is mounted and whether it is tmpfs (RAM)
findmnt /tmp

# Inspect symlinks on modern RHEL (/bin -> usr/bin, /sbin -> usr/sbin)
ls -ld /bin /sbin /lib /lib64

# Search for oversized temporary files filling /tmp
find /tmp -type f -size +50M -exec ls -lh {} \;
```

---

## Common Mistakes

> [!WARNING]
> - **Confusing `/` with `/root`:** `/` is the top of the entire filesystem. `/root` is just the root user's home folder.
> - **Putting logs directly inside `/var`:** Applications belong in subdirectories under **`/var/log/`**, not scattered directly in `/var/`.
> - **Storing critical installer caches in `/tmp` across reboots:** Use `/var/tmp` or `/opt` instead.
