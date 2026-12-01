# 04. Users, Groups, `su` vs `su -` & `sudo` / `visudo`

> [!NOTE]
> Proper identity isolation and least-privilege `sudo` rules are the foundation of Linux server security. Every production incident caused by `su` pollution or broken `/etc/sudoers.d/` files is 100% avoidable.

---

## 1. Identity Files on Disk

| File | Permissions | Who Can Read | Purpose & Colon-Separated Fields |
| :--- | :---: | :---: | :--- |
| **`/etc/passwd`** | `0644` | Everyone | User accounts: `username:x:UID:GID:comment:home_dir:login_shell` |
| **`/etc/shadow`** | `0000`/`0400` | `root` only | Encrypted password hashes (`$6$`/`$y$`), expiry dates, account lock status (`!` or `*`). |
| **`/etc/group`** | `0644` | Everyone | Group names, GIDs, and supplementary members: `group:x:GID:user1,user2` |
| **`/etc/skel/`** | `0755` | Everyone | Skeleton template copied into new home dirs (`useradd -m`), containing `.bash_profile` & `.bashrc`. |

> [!CAUTION]
> **UID 0 = Root:** Linux does not care what the username says—any row in `/etc/passwd` with **UID `0`** has unrestricted kernel superuser authority! Audit regularly with:
> `awk -F: '$3 == 0 {print $1}' /etc/passwd`

### Common User Management Pitfalls
- **Overwriting Groups (`usermod -G` vs `usermod -aG`):**
  Running `usermod -G devops alex` **removes** `alex` from all existing groups (`wheel`, `docker`)! **Always use `-aG` (append):**
  ```bash
  usermod -aG devops alex
  ```
- **Bare `-bash-4.2$` Prompt:**
  If a user was created without `-m` (`--create-home`) or their dotfiles were deleted, copy `/etc/skel/.bash*` into their home and fix ownership (`chown -R user:user /home/user`).
- **System / Service Accounts:**
  Daemons (like `nginx`, `logmon`) should NEVER have login shells or home directories:
  ```bash
  useradd --system --no-create-home --shell /sbin/nologin logmon
  ```

---

## 2. `su` vs. `su -` vs. `sudo -i` vs. `sudo -s`

```
+-------------------------------------------------------------------+
|  su (NO dash)   -> Root UID=0, BUT keeps caller's $HOME & $PWD!   |
|                    (Causes "Environment Pollution"!)              |
+-------------------------------------------------------------------+
|  su -           -> Full clean root login shell ($HOME=/root)      |
|                    (Requires ROOT password, NO audit log!)        |
+-------------------------------------------------------------------+
|  sudo -i        -> Enterprise standard: Full clean root login     |
|                    ($HOME=/root, uses YOUR password, audited!)    |
+-------------------------------------------------------------------+
|  sudo -s        -> Non-login root shell (keeps current $PWD)      |
+-------------------------------------------------------------------+
```

### The "Environment Pollution" Disaster (`su` without `-`)
1. `azureuser` runs `su` (no dash) and executes `pip install pandas`.
2. Because `$HOME` remained `/home/azureuser`, `pip` writes root-owned cache files inside `/home/azureuser/.cache/`.
3. Later, `azureuser` gets **`Permission Denied` in their own home directory**!
4. **Fix:** `chown -R azureuser:azureuser /home/azureuser` — and **never use bare `su`**.

---

## 3. Why Production Uses `sudo` & `visudo`

| Feature | `su -` | `sudo` |
| :--- | :--- | :--- |
| **Password Needed** | Requires sharing the **root password** | Uses **your own user password** |
| **Audit Trail** | Invisible after switching to root | Logs **user + timestamp + exact command** in `/var/log/secure` |
| **Granularity** | All-or-nothing root access | Can permit ONLY `systemctl reload nginx` |

### Why `visudo` Is Mandatory
Never open `/etc/sudoers` directly with `vim` or `nano`. A single typo breaks `sudo` system-wide, locking everyone out!
- `sudo visudo` **locks the file** against concurrent edits and **validates syntax before saving**.

---

## 4. The 4 Strict Rules of `/etc/sudoers.d/`

Instead of modifying `/etc/sudoers` directly, drop modular files in `/etc/sudoers.d/`. Sudo silently rejects or ignores files that break these rules:

| Rule | Broken Example | Valid Example | Why |
| :--- | :--- | :--- | :--- |
| **1. NO Dots (`.`) or `~` in filename** | `/etc/sudoers.d/app.conf` *(IGNORED!)* | `/etc/sudoers.d/app` | Prevents editor backups (`.bak`, `.swp`, `~`) from granting unintended privileges. |
| **2. Strict Mode `0440`** | `chmod 0664` *(CRASHES `sudo`!)* | `chmod 0440` (`root:root`) | Any group/world write permission breaks `sudo` globally for security. |
| **3. Edit via `visudo -f`** | `vim /etc/sudoers.d/app` | `sudo visudo -f /etc/sudoers.d/app` | Automatically validates syntax and sets `0440` permissions. |
| **4. Alphabetical Order** | — | `01-base`, `99-override` | Processed lexicographically; **later rules override earlier ones**. |

### Sudoers Syntax Breakdown
```text
WHO           WHERE = (RUN_AS)       COMMANDS
%wheel        ALL   = (ALL)          ALL
deployer      ALL   = (root)         NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```
- **`%groupname`** (leading `%`) = applies to a **group**.
- **`username`** (no `%`) = applies to a single **user**.
- Always specify **full absolute binary paths** (`/usr/bin/systemctl`), never bare commands.

---

## Quick Verification Commands

```bash
# Check what sudo commands your current user is allowed to run
sudo -l

# Validate /etc/sudoers and all /etc/sudoers.d/* drop-ins without risking lockout
sudo visudo -c

# Audit sudo usage & rejections on RHEL / Rocky Linux
sudo tail -n 30 /var/log/secure | grep sudo
```
