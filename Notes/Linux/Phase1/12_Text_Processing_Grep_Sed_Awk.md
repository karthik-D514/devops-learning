# 12. Text Processing Mastery: `grep`, `sed` & `awk`

> [!NOTE]
> Together, **`grep`** (filter lines), **`sed`** (edit streams), and **`awk`** (slice & aggregate columns) are the highest-leverage daily tools for any DevOps or SRE engineer analyzing 500MB logs or automating config changes.

---

## Quick Mental Model: Pick the Right Tool

```
1. "Find lines matching a pattern"          ──> grep
2. "Find and replace / delete text inline"  ──> sed
3. "Extract columns, filter math, sum/count"──> awk
```

---

## 1. `grep` (Pattern Matching & Config Cleanup)

| Flag | Meaning | Common SRE Usage |
| :---: | :--- | :--- |
| **`-i`** | Case-insensitive | `grep -i "error" app.log` |
| **`-r`** | Recursive directory search | `grep -rn "Timeout" /etc/nginx/` |
| **`-n`** | Print line numbers | Pinpoint broken config line |
| **`-v`** | **Invert match** (exclude lines) | Strip comments & blank lines! |
| **`-E`** | Extended Regex (`+`, `?`, `\|`, `()`) | Match multiple keywords (`ERROR\|WARN`) |
| **`-c`** / **`-l`** | Count matches / Print filenames only | `grep -rl "10.0.1.5" /etc/` |
| **`-A 5 -B 2`** | Show 5 lines **After**, 2 **Before** | Read full stack traces around an error! |

### Essential Extended Regex Tokens (`grep -E`)
- `^` = Start of line (`^Port`)
- `$` = End of line (`^$` matches blank lines)
- `\s*` = Zero or more spaces/tabs
- `(A|B)` = Match A or B

```bash
# SRE Favorite: View an entire config file WITHOUT comments or empty lines!
grep -vE '^\s*(#|$)' /etc/ssh/sshd_config

# Show 10 lines after every "OutOfMemory" crash in logs
grep -A 10 "OutOfMemoryError" /var/log/app.log
```

---

## 2. `sed` (Stream Editor for Automated Config Edits)

Standard syntax:
```bash
sed 's/OLD_PATTERN/NEW_TEXT/g' file.txt
```
- `s` = Substitute
- `g` = Global (all occurrences per line, not just the first)
- **Delimiter trick:** Replacing file paths? Use `|` or `#` instead of `/` so you avoid ugly `\/` escaping (`sed 's|/old/path|/new/path|g'`).

> [!TIP]
> **Safe In-Place Editing (`-i.bak`):**
> Never run plain `sed -i` across production configs without testing stdout first—and use **`-i.bak`** to automatically create a rollback backup!

```bash
# 1. Preview changes safely on screen (does NOT modify file):
sed 's/^Timeout 30/Timeout 60/' /etc/httpd/conf/httpd.conf

# 2. Apply in-place across multiple configs while saving .bak backups:
sed -i.bak 's/^Timeout 30/Timeout 60/g' /etc/httpd/conf.d/*.conf

# 3. Print lines 100 through 150 of a huge file:
sed -n '100,150p' /var/log/messages

# 4. Delete all blank lines from a file:
sed -i '/^$/d' list.txt
```

---

## 3. `awk` (Column Extraction & Log Aggregation)

`awk` reads input line-by-line, automatically splits each line into fields (`$1`, `$2`, ..., `$NF` = last field), and runs:
```text
pattern { action }
```

| Built-in Variable | Meaning |
| :--- | :--- |
| `$0` | The entire current line |
| `$1`, `$2`, ... | Field 1, Field 2 (default delimiter = whitespace) |
| **`$NF`** | **Last field** on the line (`$(NF-3)` = 3rd field from the end!) |
| **`-F:`** | Custom field separator (e.g. `:` for `/etc/passwd` or `,` for CSV) |
| `NR` | Current line/record number |
| `BEGIN { } / END { }` | Runs once **before** reading lines / once **after** all lines finish |

### High-Value Production `awk` One-Liners

```bash
# 1. List all regular users (UID >= 1000) and their login shells from /etc/passwd:
awk -F: '$3 >= 1000 {print $1, $7}' /etc/passwd

# 2. Audit UID 0 accounts (who has root privilege?):
awk -F: '$3 == 0 {print $1}' /etc/passwd

# 3. Top 5 attacker IPs with failed SSH passwords in /var/log/secure:
awk '/Failed password/ {ip[$(NF-3)]++} END {for (k in ip) print ip[k], k}' /var/log/secure | sort -nr | head -5

# 4. Count HTTP 5xx errors grouped by endpoint URI from Nginx access log (status=$9, URI=$7):
awk '$9 ~ /^5[0-9][0-9]$/ {cnt[$7]++} END {for (u in cnt) print cnt[u], u}' /var/log/nginx/access.log | sort -nr

# 5. Sum total memory (RSS in MB) used by all nginx processes:
ps aux | awk '/[n]ginx/ {sum += $6} END {printf "Total Nginx RSS: %.2f MB\n", sum/1024}'
```

> **Pro Tip (`/[n]ginx/` trick):** Wrapping the first letter in brackets `[n]ginx` prevents `awk` or `grep` from matching its own command line inside `ps aux`!
