# 11. System Logging: `journald`, `rsyslog` & `logrotate`

> [!NOTE]
> Unbounded logs filling `/var` are one of the most frequent causes of Linux production outages. Every engineer must know how to keep `journald` persistent, route logs with `rsyslog`, and rotate safely with `logrotate`.

---

## 1. The RHEL / Linux Logging Architecture

```mermaid
flowchart LR
    APPS["Apps & Daemons<br>(stdout/stderr)"] --> JOURNALD["systemd-journald<br>(Binary indexed journal)"]
    KERNEL["Kernel Ring Buffer<br>(dmesg)"] --> JOURNALD
    JOURNALD -->|"Forwards events"| RSYSLOG["rsyslogd<br>(Text log files)"]
    RSYSLOG --> VARLOG["/var/log/messages<br>/var/log/secure<br>/var/log/cron"]
    LOGROTATE["logrotate (daily timer)"] -->|"Rotates & compresses"| VARLOG
```

### Tour of Critical `/var/log/` Files (RHEL / Rocky Linux)
| Path | What Gets Logged Here | When You Check It |
| :--- | :--- | :--- |
| **`/var/log/messages`** | General OS, systemd, and service messages | System crashes, service issues |
| **`/var/log/secure`** | **SSH logins, failed passwords, `sudo` attempts** | Security audits, brute-force SSH, sudo rejections |
| **`/var/log/cron`** | Cron & anacron execution triggers | Verifying whether a scheduled cron fired |
| **`/var/log/audit/audit.log`** | **SELinux AVC denials** & kernel security audits | Diagnosing SELinux Permission Denied blocks |
| **`/var/log/dnf.log`** | Package installs, updates, and removals | Checking recent package changes |

---

## 2. Making `systemd-journald` Persistent & Bounded

By default on some systems, `journald` writes to RAM (`/run/log/journal`), meaning **all logs vanish on reboot**!

### Fix in `/etc/systemd/journald.conf`:
```ini
[Journal]
Storage=persistent
SystemMaxUse=500M
```
Then restart:
```bash
sudo systemctl restart systemd-journald
```

### Essential `journalctl` Filters
```bash
journalctl -u nginx -xe                 # Crash details + explanations for nginx
journalctl -u nginx -f                  # Live stream (tail -f equivalent)
journalctl -p err -b                    # Only ERROR and worse from current boot
journalctl -b -1                        # Inspect logs from the PREVIOUS crashed boot!
journalctl --since "2026-10-24 14:00" --until "15:00"
journalctl --disk-usage                 # Check journal disk footprint
```

---

## 3. Custom Routing with `rsyslog`

`rsyslog` classifies logs using **`facility.priority`** rules inside `/etc/rsyslog.d/*.conf`:

- **Facilities (Who sent it):** `authpriv` (security), `cron`, `kern`, `mail`, `local0`–`local7` (custom apps).
- **Priorities (Severity — lowest to highest):** `debug`, `info`, `notice`, `warning`, `err`, `crit`, `alert`, `emerg`.

```bash
# Route all local6 logs (info and above) to a dedicated file:
echo "local6.*    /var/log/custom_app.log" | sudo tee /etc/rsyslog.d/custom_app.conf
sudo systemctl restart rsyslog

# Test immediately from CLI using logger:
logger -p local6.info "Deployment completed successfully"
tail -n 5 /var/log/custom_app.log
```

---

## 4. `logrotate` & The Open File Descriptor Trap

### Real-World Analogy: Photocopy & Wipe the Whiteboard (`copytruncate`)
Suppose a Python worker opens `/var/log/worker.log` (**Inode #500**) and keeps writing to it without supporting `SIGHUP`:
- If `logrotate` simply renames `worker.log` $\rightarrow$ `worker.log.1`, the Python worker **still holds Inode #500 open** and keeps writing new logs into `worker.log.1` instead of a fresh `worker.log`!
- **`copytruncate`** solves this: it **copies** the current whiteboard (`worker.log` $\rightarrow$ `worker.log.1`), then **erases the whiteboard in place** (`truncate` to 0 bytes) so the worker keeps writing cleanly to Inode #500!

### Complete Production `/etc/logrotate.d/worker` Example
```text
/var/log/worker/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

| Directive | Meaning |
| :--- | :--- |
| `daily` | Rotate once per day (or use `size 100M`) |
| `rotate 14` | Keep 14 historical rotated logs before deleting oldest |
| `compress` / `delaycompress` | Gzip old logs (leave `.1` uncompressed for 1 cycle for easy reading) |
| `missingok` | Do not error if log file is missing |
| `notifempty` | Skip rotation if log file is 0 bytes |
| `copytruncate` | Copy & zero in-place for apps that cannot reopen logs on `SIGHUP` |
| `postrotate ... endscript` | Preferred over `copytruncate` for apps like Nginx (`kill -USR1` / `reload`) with zero lost lines |

### Dry-Run & Verification
```bash
# Always test syntax safely in debug mode (makes ZERO disk changes):
sudo logrotate -d /etc/logrotate.d/worker

# Force an immediate test rotation:
sudo logrotate -f /etc/logrotate.d/worker
```
