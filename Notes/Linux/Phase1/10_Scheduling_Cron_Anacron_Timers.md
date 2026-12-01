# 10. Task Scheduling: `cron`, `anacron`, `at` & `systemd` Timers

> [!NOTE]
> Linux offers four scheduling mechanisms depending on whether the task is recurring (`cron`), resilient to powered-off downtime (`anacron`), one-time (`at`), or modern service-integrated (`systemd.timer`).

---

## 1. Quick Comparison: Which Scheduler to Pick

| Tool | Best Use Case | Survives Server Power-Off? | Output / Logs |
| :--- | :--- | :---: | :--- |
| **`cron`** (`crond`) | Simple fixed recurring schedules on 24/7 servers | ❌ Skips missed runs | Email / manual file redirect (`/var/log/cron` logs triggers only) |
| **`anacron`** | Daily/weekly/monthly tasks on laptops/non-24x7 VMs | ✅ Catches up after boot | `/var/log/cron` |
| **`at`** (`atd`) | **One-time** future command (e.g. reboot at 02:00 AM tonight) | ✅ Runs ASAP if missed | Local mail / explicit log |
| **`systemd.timer`** | **Modern enterprise standard** — full dependency & journal integration | ✅ With `Persistent=true` | `journalctl -u <svc>` |

---

## 2. `crontab` Syntax Decoded

```
*   *   *   *   *   /full/path/to/command
│   │   │   │   │
│   │   │   │   └── Day of Week (0-7, Sun=0 or 7)
│   │   │   └────── Month (1-12)
│   │   └────────── Day of Month (1-31)
│   └────────────── Hour (0-23)
└────────────────── Minute (0-59)
```

### Common Schedule Patterns
| Expression | Meaning |
| :--- | :--- |
| `*/15 * * * *` | Every 15 minutes |
| `0 2 * * *` | Daily at 02:00 AM |
| `30 3 * * 1-5` | Weekdays (Mon–Fri) at 03:30 AM |
| `0 0 1 * *` | First day of every month at midnight |
| `@reboot` | Once immediately after system boot |

```bash
crontab -e          # Edit current user's crontab safely
crontab -l          # List current user's scheduled jobs
crontab -u bob -l   # List another user's crontab (as root)
```

---

## 3. Why Cron Jobs Fail Silently (The #1 Beginner Trap)

A script works perfectly when you run `./backup.sh` in your SSH terminal, yet **does nothing in `crontab`**!

| Silent Failure Cause | Why It Happens | Exact Fix |
| :--- | :--- | :--- |
| **1. Stripped `$PATH`** | Cron only sets `/usr/bin:/bin` (does NOT read `~/.bashrc` or `/usr/local/bin`!). | Use **full absolute paths** (`/usr/local/bin/aws`) OR set `PATH=...` at top of crontab. |
| **2. Relative Paths** | Cron starts in `$HOME`, not your script's directory. | Always `cd /opt/scripts` or use full paths inside scripts. |
| **3. Swallowed Errors (`stderr`)** | Without redirection, errors vanish if local mail isn't configured. | Append **`>> /var/log/backup.log 2>&1`** to every cron line! |
| **4. Unescaped `%` sign** | `date +%Y-%m-%d` breaks in crontabs because `%` means **newline** in cron! | Escape `\%` (`date +\%Y-\%m-\%d`) or put commands inside a `.sh` script. |
| **5. Missing `+x` or `cron.allow`** | Script lacks execute bit, or user blocked by `/etc/cron.deny`. | `chmod +x /opt/scripts/backup.sh` and check `/var/log/cron`. |

---

## 4. `at` (One-Time Jobs)

```bash
# Schedule a one-time maintenance script at 02:30 AM
echo "/opt/scripts/patch.sh >> /var/log/patch.log 2>&1" | at 02:30

atq          # List pending one-time jobs
atrm 3       # Cancel job ID 3
```

---

## 5. `systemd` Timers (Modern Replacement for Cron)

In modern RHEL/Ubuntu systems, `systemd` timers replace cron with clean dependency ordering, jitter (`RandomizedDelaySec`), missed-run catch-up (`Persistent=true`), and unified `journalctl` logging.

Every timer requires **two matching files** in `/etc/systemd/system/`:

### Step 1: The Worker Service (`cleanup.service`)
```ini
[Unit]
Description=Nightly Log Archive Cleanup

[Service]
Type=oneshot
User=appuser
ExecStart=/opt/scripts/cleanup.sh
```
*(Notice `Type=oneshot` — runs once and exits cleanly without `[Install]`!)*

### Step 2: The Timer Trigger (`cleanup.timer`)
```ini
[Unit]
Description=Run Cleanup Daily with Jitter

[Timer]
OnCalendar=daily
RandomizedDelaySec=10m
Persistent=true

[Install]
WantedBy=timers.target
```
- **`Persistent=true`**: If the VM was shut down at midnight, runs immediately upon next boot (just like `anacron`!).
- **`RandomizedDelaySec=10m`**: Prevents 500 VMs from hammering an NFS/DB server at `00:00:00` simultaneously ("thundering herd").

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cleanup.timer   # Enable the .timer, NOT the .service!
systemctl list-timers --all                 # Verify NEXT & LAST run timestamps
```
