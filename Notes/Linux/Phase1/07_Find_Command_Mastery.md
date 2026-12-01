# 07. The `find` Command Mastery

> [!NOTE]
> Unlike `locate` (which queries a stale pre-built index database), `find` crawls the live filesystem in real-time and lets you execute bulk actions (`-exec`, `-delete`) on exact matches.

---

## The Golden Formula

```bash
find  [WHERE_TO_SEARCH]  [CRITERIA_FILTERS]  [ACTION_TO_TAKE]
```
- Default `WHERE` = `.` (current directory)
- Default `ACTION` = `-print` (display matching paths)

---

## 1. Filtering Criteria You Use Daily

| Category | Flag | Meaning | Example |
| :--- | :--- | :--- | :--- |
| **Name** | `-name` / `-iname` | Case-sensitive vs case-insensitive glob | `find /etc -iname "*nginx*"` |
| **Type** | `-type f / d / l / s` | Regular file / Directory / Symlink / Socket | `find /var -type d -name "log*"` |
| **Size** | `-size +100M / -50k` | Greater (`+`) or Less (`-`) than size (`c`, `k`, `M`, `G`) | `find /var -type f -size +500M` |
| **Time (Days)** | `-mtime +30 / -7` | Modified **>30 days ago** (`+`) vs **within 7 days** (`-`) | `find /var/log -name "*.log" -mtime +30` |
| **Time (Mins)** | `-mmin -60` | Modified **within the last 60 minutes** | `find /etc -type f -mmin -60` |
| **Permissions** | `-perm -4000` | Bitmask match (`-` checks AT LEAST bit set) | `find / -type f -perm -4000 2>/dev/null` |
| **Orphans** | `-nouser` / `-nogroup` | Files owned by deleted UIDs/GIDs | `find /home -nouser` |
| **Empty** | `-empty` | Zero-byte files or empty directories | `find /tmp -type f -empty` |

---

## 2. The 3 Classic `find` Traps

### Trap #1: `-perm 4000` vs. `-perm -4000`
- `find /usr/bin -perm 4000`: Searches for files with **EXACT permissions `4000`** (`---S------` with NO read/write/execute for anyone) $\rightarrow$ returns **almost nothing**!
- `find /usr/bin -perm -4000`: The minus sign means **"at least the SUID bit is set"** (matches `4755`, `4711`, etc.) $\rightarrow$ returns `/usr/bin/passwd`, `sudo`, `su`!

### Trap #2: `+` vs. `-` on Time (`-mtime` / `-mmin`)
Think of `+` as **"older than (+ more days ago)"** and `-` as **"newer than (- fewer days ago)"**:
```
Now <--------- (-7: within last 7 days) --------- 7 days ago --------- (+30: older than 30 days) ---------> Past
```

### Trap #3: Unquoted Wildcards (`-name *.log`)
Always wrap globs in quotes (`-name "*.log"`). Without quotes, bash expands `*.log` against files in your *current working directory* before `find` even launches, causing syntax errors or wrong results!

---

## 3. Taking Action (`-exec` and `-delete`)

### Syntax of `-exec`:
```bash
find /path [criteria] -exec COMMAND {} \;
```
- **`{}`** = Placeholder replaced with each matched file path.
- **`\;`** = Terminates the `-exec` command (runs once per file). Using `+` instead of `\;` batches all filenames into fewer command invocations (`chmod +x f1 f2 f3`).

```bash
# 1. Dry-run preview BEFORE deleting!
find /var/log/app -type f -name "*.log" -mtime +30

# 2. Delete safely after verifying output
find /var/log/app -type f -name "*.log" -mtime +30 -delete

# 3. Compress old logs older than 30 days
find /var/log/archive -type f -name "*.log" -mtime +30 -exec gzip {} \;

# 4. Fix web folder permissions cleanly (dirs 755, files 644)
find /var/www/html -type d -exec chmod 755 {} +
find /var/www/html -type f -exec chmod 644 {} +

# 5. Locate massive files during a disk-full outage
find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
```

> [!TIP]
> Add **`-xdev`** when searching `/` during a disk alert so `find` stays on the root filesystem and skips crawling `/proc`, `/sys`, or slow NFS network mounts!
