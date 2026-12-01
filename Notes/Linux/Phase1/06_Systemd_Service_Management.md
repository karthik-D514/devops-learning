# 06. `systemd` & Service Supervision

> [!NOTE]
> `systemd` is **PID 1**—the master init system spawned by the kernel. It resolves dependencies, launches services in parallel at boot, restarts crashed daemons, and captures all stdout/stderr into `journald`.

---

## 1. Unit Types & Directory Precedence

Everything `systemd` manages is a **Unit**: `.service` (daemons), `.target` (boot milestones), `.timer` (scheduled runs), `.socket` (on-demand activation), `.mount` (filesystems).

| Directory | Priority | Owner | Rule |
| :--- | :---: | :--- | :--- |
| **`/etc/systemd/system/`** | **HIGHEST** | Sysadmin | Place custom `.service` files and overrides here! |
| `/run/systemd/system/` | Medium | Runtime | Ephemeral units created in memory during runtime |
| **`/usr/lib/systemd/system/`** | **LOWEST** | `dnf` / `apt` | **NEVER edit vendor files here!** Package updates overwrite them. |

> [!TIP]
> To customize a vendor service safely without touching `/usr/lib/systemd/system/`, run:
> `sudo systemctl edit nginx` $\rightarrow$ creates `/etc/systemd/system/nginx.service.d/override.conf`.

---

## 2. Anatomy of a `.service` Unit File

Think of the three sections as three roles in a company:
- **`[Unit]` (The Diplomat):** Description, ordering, dependencies, and crash rate limits.
- **`[Service]` (The Foreman):** User, working directory, binary command, reload, and restart policy.
- **`[Install]` (The Registrar):** Which boot target symlink enables this service on startup.

```ini
[Unit]
Description=Log Monitoring Service
After=network.target postgresql.service
Requires=postgresql.service
StartLimitBurst=3
StartLimitIntervalSec=60s

[Service]
Type=simple
User=logmon
Group=logmon
WorkingDirectory=/opt/logmon
ExecStart=/usr/bin/python3 /opt/logmon/monitor.py
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

### `After=` vs. `Wants=` vs. `Requires=`

| Directive | Controls | If Target Unit Fails |
| :--- | :--- | :--- |
| **`After=`** | **Start order ONLY** (wait until target starts) | Your service **still tries to start** |
| **`Wants=`** | **Soft dependency** (try starting target too) | Your service **starts anyway** |
| **`Requires=`** | **Hard dependency** (must stay alive together) | Your service **fails/stops immediately** |

> **Classic Bug:** App works manually (`systemctl start`), but fails at boot with DB connection refused $\rightarrow$ missing `After=postgresql.service` and `Requires=postgresql.service`.

---

## 3. Boot Symlinks: `enable` vs `start` vs `mask`

- `systemctl start app`: Starts process **now** in RAM (does NOT persist across reboot).
- `systemctl enable app`: Creates a symlink in `/etc/systemd/system/multi-user.target.wants/app.service` so it starts **on future reboots** (does NOT start right now!).
- `systemctl enable --now app`: **Both at once.**
- `systemctl disable app`: Deletes the boot symlink (service can still be started manually!).
- **`systemctl mask app`**: Symlinks `/etc/systemd/system/app.service -> /dev/null`, making it **impossible to start** manually, at boot, or as a dependency. Reverse with `systemctl unmask app`.

---

## 4. Top Production Failures & Exact Fixes

### Failure 1: `status=203/EXEC`
```text
Process: 2436 ExecStart=/usr/local/bin/logmon (code=exited, status=203/EXEC)
```
- **Cause:** Binary path in `ExecStart=` does not exist OR lacks `+x` execute permissions for the configured `User=`.
- **Fix:** Verify exact path (`ls -l`), use interpreter paths (`/usr/bin/python3 /opt/.../script.py`), fix permissions, run `systemctl daemon-reload && systemctl restart <svc>`.

### Failure 2: `Active: failed (Result: start-limit-hit)`
- **Cause:** Service crashed more than `StartLimitBurst` times inside the window; `systemd` locked it to save CPU. Plain `systemctl start` refuses to run!
- **Fix:**
  ```bash
  systemctl reset-failed myapp    # Clears the lock counter first!
  systemctl start myapp
  ```

### Failure 3: Edits Ignored After Modifying `.service`
- **Cause:** `systemd` caches unit files in memory.
- **Fix:** Always run `systemctl daemon-reload` after any unit file edit, then `systemctl restart <svc>`.

---

## Essential Command Cheat Sheet

```bash
# Control & Inspection
systemctl enable --now myapp
systemctl reload myapp                 # Hot reload config (SIGHUP)
systemctl status myapp                 # State, Main PID, memory, CGroup tree, recent logs
systemctl is-active myapp              # active / inactive
systemctl is-enabled myapp             # enabled / disabled / masked

# Unit Changes & Failure Recovery
systemctl daemon-reload                # MANDATORY after editing any .service file
systemctl reset-failed myapp           # Unlocks start-limit-hit

# Crash Debugging with journalctl
journalctl -u myapp -xe                # Jump to end with error explanations
journalctl -u myapp -f                 # Follow live stdout/stderr
journalctl -p err -b                   # All OS errors since current boot

# Boot Targets (Runlevels)
systemctl get-default                  # multi-user.target (CLI) vs graphical.target (GUI)
systemctl isolate rescue.target        # Drop to single-user maintenance mode
```
