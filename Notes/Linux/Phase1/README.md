# Phase 1 — Linux Core & Systems Internals (Detailed Notes)

Visual, beginner-friendly study guides covering every topic in Phase 1, complete with architecture diagrams, real-world analogies, production failure scenarios, and command cheat sheets.

| # | Guide | Key Topics Covered |
| :---: | :--- | :--- |
| **01** | [Filesystem Hierarchy Standard (FHS)](./01_Filesystem_Hierarchy_FHS.md) | `/`, `/etc`, `/usr`, `/opt`, `/usr/local`, `/var/log`, `/tmp` vs `/var/tmp`, `tmpfs`, `findmnt` |
| **02** | [Inodes, Hard Links & Symlinks](./02_Inodes_and_Links.md) | Directory entries vs inodes, `df -i`, `lsof +L1`, `/proc/<PID>/fd/`, cross-device & directory link bans |
| **03** | [Permissions, `umask` & Special Bits](./03_Permissions_and_Special_Bits.md) | File vs directory `r/w/x`, octal math, `chown`, `umask`, SUID (`4000`), SGID (`2000`), Sticky (`1000`), `s/S` |
| **04** | [Users, Groups & `sudo` / `visudo`](./04_Users_Groups_and_Sudoers.md) | `/etc/passwd`, `/etc/shadow`, `/etc/skel`, `usermod -aG`, UID 0, `su` vs `su -` vs `sudo -i`, `/etc/sudoers.d/` |
| **05** | [Process Management, Signals & Load](./05_Process_Management_and_Signals.md) | Program/Process/Thread/Daemon, `R/S/D/T/Z`, Load = `R+D`, `/proc/PID/wchan`, `dmesg`, zombies, signals, `nohup`/`disown`, `nice` |
| **06** | [`systemd` & Service Supervision](./06_Systemd_Service_Management.md) | Unit hierarchy, `[Unit]/[Service]/[Install]`, `After`/`Wants`/`Requires`, `enable` symlinks, `mask`, `203/EXEC`, `start-limit-hit` |
| **07** | [The `find` Command Mastery](./07_Find_Command_Mastery.md) | `-name`/`-iname` quoting, `-type`, `-size`, `-mtime`/`-mmin` (`+` vs `-`), `-perm -4000`, `-exec` & `-delete` |
| **08** | [Boot Process, GRUB2 & `rd.break`](./08_Linux_Boot_Process_and_GRUB2.md) | 5 boot stages, BIOS/MBR vs UEFI/GPT, `vmlinuz`, `initramfs`, `switch_root`, `grubby`, `rd.break`, `fstab` emergency recovery |
| **09** | [OS Internals & `strace` Syscall Triage](./09_OS_Internals_and_Syscall_Trace.md) | User vs Kernel space, virtual memory & paging, shell vs terminal, 16-step command trace, `strace -e trace=file` |
| **10** | [Scheduling: `cron`, `anacron`, `at` & Timers](./10_Scheduling_Cron_Anacron_Timers.md) | `crontab` syntax, silent `$PATH`/stderr/`%` traps, `anacron`, `at`, `systemd` `.timer` (`Persistent=true`, `RandomizedDelaySec=`) |
| **11** | [Logging: `journald`, `rsyslog` & `logrotate`](./11_Logging_Rsyslog_and_Logrotate.md) | `/var/log/` tour, persistent `journald`, `rsyslog` `facility.priority`, `logrotate` & `copytruncate` vs `postrotate` |
| **12** | [Text Processing: `grep`, `sed` & `awk`](./12_Text_Processing_Grep_Sed_Awk.md) | Extended regex, config comment stripping, `sed -i.bak`, `awk` field parsing (`$NF`), associative arrays, SSH/5xx slicing |
| **13** | [Package Management: `rpm` & `dnf`](./13_Package_Management_RPM_and_DNF.md) | `rpm -qf/-ql/-qR/--scripts/-V`, EPEL & `.repo` files, `dnf provides`, `dnf history undo` rollbacks |
