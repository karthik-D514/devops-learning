# 03. Linux Permissions, umask & Special Bits (SUID, SGID, Sticky)

> [!NOTE]
> Every file and directory in Linux evaluates access in strict order: **Owner (`u`) $\rightarrow$ Group (`g`) $\rightarrow$ Others (`o`)**. The first matching category wins—even if Group has more access than Owner!

---

## 1. Standard Permissions: Files vs. Directories

A single permission bit (`r`, `w`, `x`) means something **completely different** on a directory than on a regular file:

| Bit | Value | On a Regular File | On a Directory |
| :---: | :---: | :--- | :--- |
| **`r`** | `4` | Read file contents (`cat`, `less`) | List filenames inside (`ls`) — **NOT sizes or metadata!** |
| **`w`** | `2` | Modify file contents | Create, delete, or rename files inside *(requires `x` too!)* |
| **`x`** | `1` | Execute as a program/script | **Enter (`cd`) and inspect file inodes (`ls -l`)** |

> [!WARNING]
> **Two Classic Permission Traps:**
> 1. **Directory has `r` (`400`) but no `x`:** `ls` shows filenames, but `ls -l` shows `???` and `cat dir/file` fails with `Permission Denied`.
> 2. **User owns file (`rw-`, `644`) inside a read-only folder (`r-x`, `555`):** Text editors like `vim` fail to save or create backups because creating/renaming files requires **`w` on the parent directory**!

### Octal Reference Table
Add `r=4`, `w=2`, `x=1`:

| Octal | Binary | Symbolic | Typical Use Case |
| :---: | :---: | :---: | :--- |
| **`0`** | `000` | `---` | No access |
| **`4`** | `100` | `r--` | Read-only configs |
| **`5`** | `101` | `r-x` | Read + Execute (scripts/dirs for group/others) |
| **`6`** | `110` | `rw-` | Read + Write (standard text files) |
| **`7`** | `111` | `rwx` | Full control (owner on scripts/dirs) |

---

## 2. `chown` & `chmod` Syntax Rules

Target path **always comes last**:

```bash
chmod 750 /opt/app                  # rwxr-x---
chmod 640 /opt/app/config.yml       # rw-r-----

chown alice:devops /data/file.txt   # Change both owner and group
chown alice /data/file.txt          # Change owner only
chown :devops /data/file.txt        # Change group only
chown -R deploy:devs /var/www/app   # Recursive change on directory tree
```

---

## 3. `umask` (Default Permissions Filter)

When Linux creates a brand-new file or directory, it starts from a maximum base permission and **subtracts the `umask`**:
- **New File Base:** `666` (`rw-rw-rw-` — Linux never auto-grants execute `x` to new files for security)
- **New Directory Base:** `777` (`rwxrwxrwx`)

```
Example: umask = 027 (common hardened server setting)

New File:      666  (rw-rw-rw-)
             - 027  (----w-rwx)  [bitwise AND NOT]
             -----
               640  (rw-r-----)

New Directory: 777  (rwxrwxrwx)
             - 027  (----w-rwx)
             -----
               750  (rwxr-x---)
```

> **Careful with Odd Digits in umask (e.g. `027`):** Since files never start with `x` (`6 = rw-`), masking `7` (`rwx`) on a file removes `r`, `w`, and `x`, leaving `0` (`---`), NOT `-1`! Always do bitwise subtraction (`~mask & base`).

---

## 4. Special Permissions (SUID, SGID, Sticky Bit)

Special permissions occupy the **leading 4th octal digit**:

```
   4 / 2 / 1       7       5       5
  [ Special ]   [Owner] [Group] [Others]
```

| Bit | Value | Symbolic | Slot Modified | What It Does | Real-World Example |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **SUID** | **`4000`** | `u+s` | Owner `x` (`rws`) | Binary runs with **file owner's privileges** instead of caller's. | **`/usr/bin/passwd`** (lets users update root-owned `/etc/shadow`) |
| **SGID** | **`2000`** | `g+s` | Group `x` (`rws`) | On **dirs**: new files inherit **directory's group**, not creator's primary group. | Shared team folders (`/data/devops` $\rightarrow$ `chmod 2775`) |
| **Sticky** | **`1000`** | `+t` | Other `x` (`rwt`) | On world-writable **dirs**: ONLY file owner or `root` can delete/rename files. | **`/tmp`** (`drwxrwxrwt`) |

### Real-World Analogy: The Shared Office Fridge (Sticky Bit)
Everyone in the office has permission to put their lunchbox inside `/tmp` (`777`). Without the Sticky Bit, Bob could throw away Alice's lunchbox. With the **Sticky Bit (`1777`)**, everyone can add food, **but you can only throw away your own lunchbox**.

### The Lowercase `s`/`t` vs. Uppercase `S`/`T` Trap

| Display | Meaning | Working? |
| :---: | :--- | :---: |
| **`s`** / **`t`** (lowercase) | Special bit is set **AND** underlying `x` execute bit is present. | ✅ Functional |
| **`S`** / **`T`** (UPPERCASE) | Special bit is set, **BUT underlying `x` execute bit is MISSING!** | ⚠️ Broken (`chmod u+x` needed!) |

```bash
# Example: Binary displays -rwSr-xr-x (broken SUID because owner lacks 'x')
chmod u+x /usr/local/bin/mytool   # Fixes to -rwsr-xr-x
```

---

## Security & Audit Cheat Sheet

```bash
# Verify /usr/bin/passwd (SUID) vs /etc/passwd (plain text file)
ls -l /usr/bin/passwd /etc/passwd

# Verify Sticky Bit on /tmp
ls -ld /tmp

# Configure a collaborative team folder with SGID inheritance
mkdir -p /data/eng
chown :eng /data/eng
chmod 2775 /data/eng

# Security scan: Find all SUID binaries on the host
find / -type f -perm -4000 2>/dev/null
```
