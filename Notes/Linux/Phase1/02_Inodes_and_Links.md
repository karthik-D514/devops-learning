# 02. Inodes, Hard Links & Symbolic Links

> [!NOTE]
> In Linux, a **filename is NOT the file**. A directory is simply a lookup table mapping **human filenames** to **Inode numbers**, and the Inode points to the real data blocks on disk.

---

## How Linux Actually Stores a File

```
+------------------------+       +-------------------------------+       +---------------------+
|   Directory Entry      |       |   Inode #40182                |       |   Disk Data Blocks  |
|   (Name -> Number)     |       |   (Metadata — NO FILENAME!)   |       |   (Actual Bytes)    |
|                        |       |                               |       |                     |
|  "app.log" ───points──┼──────>│  • Owner: root (UID 0)        │──pts─>│  [Log Line 1...]    |
|                        |       │  • Permissions: 644           │       │  [Log Line 2...]    |
|                        |       │  • Size: 30 GB                │       │  [Log Line 3...]    |
|                        |       │  • Link Count: 1              │       │                     |
|                        |       │  • Timestamps (mtime/ctime)   │       |                     |
+------------------------+       +-------------------------------+       +---------------------+
```

### Real-World Analogy: A Book's Table of Contents
- **Filename** = A chapter title in the Table of Contents.
- **Inode** = The **page number & catalog entry** telling you where the text lives and who owns it.
- **Data Blocks** = The actual printed words on those pages.

Notice a crucial detail: **The Inode does NOT store the filename.** Only the parent directory stores the filename!

---

## Hard Links vs. Symbolic Links (Symlinks)

```
HARD LINK (Two names -> SAME Inode):
  file_a.txt ──┐
               ├──> [ Inode #40182 ] ──> [ Data Blocks ]
  file_b.txt ──┘    (Link Count = 2)

SYMBOLIC LINK (Pointer file -> Path String):
  shortcut.txt ──> [ Inode #99104 ] ──> stores text "/path/to/file_a.txt"
                                               │
                                               └──> resolves to [ Inode #40182 ]
```

| Feature | Hard Link (`ln target link`) | Symbolic / Soft Link (`ln -s target link`) |
| :--- | :--- | :--- |
| **Inode Number** | **Identical** inode as original file | **Brand-new** independent inode |
| **Target Deleted?** | Data **survives**! Link count drops `2 → 1`. | Link **breaks** ("dangling symlink"). |
| **Cross Partitions / Disks?** | **NO** (`Invalid cross-device link`). | **YES!** Can link across any mount point. |
| **Link to Directories?** | **NO** (Forbidden by Linux kernel). | **YES!** Used everywhere (e.g. `systemd` `.wants/`). |
| **File Size** | Same size as target (points to same data). | Tiny (just the character length of target path). |

### Why Two Kernel Bans Exist on Hard Links:
1. **Why can't hard links cross partitions?**
   Each mounted partition has its own independent Inode table (`Inode #100` on `/var` is a totally different file from `Inode #100` on `/opt`).
2. **Why can't users hard-link directories?**
   If `/dir/a` hard-linked back to `/dir`, tools like `find`, `du`, `tar`, and `fsck` would fall into an **infinite circular loop** and crash.

---

## Production Incident #1: Inode Exhaustion ("No Space Left", Yet 45GB Free!)

### The Symptom
An application fails to create files with `No space left on device`, yet `df -h` shows `55% Used (45GB Free)`.

### Why It Happens
When a filesystem is formatted, it allocates a **fixed maximum number of inodes**. If a buggy script or mail queue creates **millions of 0-byte or 1KB files**, you run out of inodes even though gigabytes of data blocks sit empty!

### How to Diagnose & Fix
```bash
# 1. Check Inode utilization (Look at IUse%)
df -i

# 2. Find which directory holds millions of tiny files
find /var -xdev -printf "%h\n" | sort | uniq -c | sort -n | tail -10

# 3. Clean up the offending directory (use find, NOT 'rm *' which crashes arg limits)
find /var/spool/clientmqueue -type f -delete
```

---

## Production Incident #2: Deleted 30GB File Still Consuming Disk

### The Symptom
Someone runs `rm -f /var/log/app.log` (30GB) to free space. `ls` confirms the file is gone, yet `df -h` still shows **100% Full**!

### Why It Happens
`rm` only unlinks the directory entry (`Link Count: 1 → 0`). **The Linux kernel does NOT free disk data blocks until:**
$$\text{Link Count} = 0 \quad \text{AND} \quad \text{Open File Descriptors} = 0$$

If the application is still running and holding an open file descriptor to that deleted log, the 30GB remains trapped on disk!

### How to Reclaim Space With ZERO Downtime
> [!TIP]
> Do **not** blindly kill the production process if you can truncate its open descriptor safely!

```bash
# 1. Find deleted files still held open by running processes
lsof +L1
# Example output: java   1234  appuser   4w   REG  ...  32212254720  /var/log/app.log (deleted)

# 2. Truncate that specific open file descriptor via /proc/<PID>/fd/<FD>
> /proc/1234/fd/4

# 3. Verify disk space immediately dropped
df -h
```

---

## Essential Command Cheat Sheet

```bash
# Inspect a file's Inode number and Link Count
ls -li /etc/hosts
stat /etc/hosts

# Create a Hard Link vs Symbolic Link
ln original.txt hardlink.txt
ln -s /full/path/to/original.txt symlink.txt

# Find ALL hard links sharing the same inode as a file
find / -samefile /etc/hosts 2>/dev/null
find / -inum 40182 2>/dev/null

# Find broken (dangling) symbolic links
find /etc -xtype l
```
