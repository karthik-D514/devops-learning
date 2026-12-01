# 08. Linux Boot Process, GRUB2 & Disaster Recovery (`rd.break`)

> [!NOTE]
> Knowing the 5 sequential boot stages lets you diagnose whether a dead server failed in Firmware, Bootloader, Kernel, `initramfs` drivers, or `systemd` `/etc/fstab`—and recover root access safely via `rd.break`.

---

## The 5-Stage Boot Sequence

```mermaid
flowchart TD
    S1["1. Hardware & Firmware<br>Power PWR_OK -> POST -> BIOS (MBR) or UEFI (/boot/efi)"]
    S2["2. Bootloader (GRUB2)<br>Reads grub.cfg / BLS entries -> Loads vmlinuz & initramfs into RAM"]
    S3["3. Linux Kernel (vmlinuz)<br>Decompresses in RAM -> 64-bit Long Mode -> Virtual Memory & Drivers"]
    S4["4. Initramfs & Root Pivot<br>Loads LVM/RAID/NVMe modules -> Mounts real / at /sysroot (ro) -> switch_root"]
    S5["5. systemd (PID 1)<br>Reads /etc/fstab -> Remounts / (rw) -> Starts units -> multi-user.target"]
    S1 --> S2 --> S3 --> S4 --> S5
```

---

## 1. Stage-by-Stage Breakdown & Analogies

### Stage 1: Hardware, POST & Firmware (BIOS vs UEFI)
When voltage stabilizes (`PWR_OK`), the CPU fetches its first instruction from ROM at the **Reset Vector (`0xFFFFFFF0`)** and runs **POST** (Power-On Self-Test) using CPU cache (**Cache-As-RAM**) before calibrating physical DRAM sticks.

| Feature | Legacy BIOS | Modern UEFI (RHEL 8/9 Standard) |
| :--- | :--- | :--- |
| **Partition Table** | **MBR** (max **2 TB**, 4 primary partitions) | **GPT** (Zettabytes capacity, 128+ partitions) |
| **Bootloader Location** | First 512 bytes of disk (**Sector 0**) | FAT32 **EFI System Partition (`/boot/efi`)** |
| **Security** | None | **Secure Boot** verifies signed bootloaders/kernels |

### Stage 2: GRUB2 Bootloader
GRUB2 reads `/boot/grub2/grub.cfg` (and **BLS** kernel snippets under `/boot/loader/entries/` in RHEL 8/9), shows the OS menu, and loads **two critical files** from `/boot` into RAM:
1. **`vmlinuz`**: The compressed Linux kernel binary.
2. **`initramfs`**: A temporary compressed mini-root filesystem containing storage drivers.

### Stage 3 & Stage 4: Kernel & `initramfs` (The Chicken-and-Egg Problem)
- **The Problem:** Modern root disks live on **LVM**, **Software RAID**, or **LUKS encryption**. Drivers (`.ko` modules) to read LVM live inside `/lib/modules/` *on the hard drive*—which the kernel cannot read yet!
- **The Solution:** GRUB2 loaded `initramfs` directly into RAM. The kernel boots into `initramfs`, loads LVM/NVMe/RAID modules, mounts the real hard drive to **`/sysroot`** (read-only), and executes **`switch_root`**.
- **Why `switch_root` instead of `chroot`?** `chroot` leaves the 30–80MB temporary RAM disk consuming memory forever; `switch_root` deletes the RAM disk, reclaims memory, pivots `/sysroot` to permanent `/`, and executes `/sbin/init`.

### Stage 5: `systemd` (PID 1)
`systemd` parses `/etc/fstab`, runs `fsck` checks, remounts `/` as **Read-Write (`rw`)**, starts services concurrently via unit dependencies, reaches `multi-user.target` (CLI) or `graphical.target` (GUI), and launches `getty` login prompts.

---

## 2. Stage Verification Matrix

| Stage | Failure Symptoms | Live Verification Command |
| :--- | :--- | :--- |
| **1. Firmware** | Black screen, beep codes, *"No bootable device"* | `[ -d /sys/firmware/efi ] && echo UEFI \|\| echo BIOS` |
| **2. GRUB2** | Drops to `grub>` prompt or missing `grub.cfg` | `cat /proc/cmdline` & `grubby --info=ALL` |
| **3. Kernel** | `Kernel panic - not syncing: VFS: Unable to mount root fs` | `uname -r` & `dmesg \| head -n 30` |
| **4. Initramfs** | Drops into `dracut:/#` shell (`/dev/mapper/...` missing) | `lsinitrd /boot/initramfs-$(uname -r).img \| grep lvm` |
| **5. systemd** | Drops to *"Welcome to emergency mode!"* | `systemctl is-system-running` & `systemd-analyze blame` |

---

## 3. Disaster Recovery Drills

### Drill A: Resetting Forgotten Root Password via `rd.break` (RHEL 9 + SELinux)
> [!CAUTION]
> Inside `chroot /sysroot`, SELinux is inactive—so `passwd root` recreates `/etc/shadow` **without an SELinux label**! Without `touch /.autorelabel`, SELinux in Enforcing mode will block EVERY login after reboot!

```bash
# 1. Reboot VM -> At GRUB menu, press 'e' on the kernel entry
# 2. Go to end of the 'linux' line, append: rd.break
# 3. Press Ctrl + X to boot into initramfs emergency shell

mount -o remount,rw /sysroot     # 4. Remount real disk Read-Write
chroot /sysroot                  # 5. Enter real root environment
passwd root                      # 6. Set new password
touch /.autorelabel              # 7. CRITICAL: Force SELinux relabel on next boot!
exit                             # 8. Exit chroot
exit                             # 9. Exit initramfs -> auto-relabels & boots
```

### Drill B: Fixing `emergency.target` (`/etc/fstab` Failure)
```bash
# After logging in with root password in emergency mode:
journalctl -xb | grep -i mount   # 1. Spot which UUID/device failed to mount
mount -o remount,rw /            # 2. Make / writable
vi /etc/fstab                    # 3. Fix typo or comment out broken share
mount -a                         # 4. MUST pass cleanly with 0 errors before reboot!
systemctl reboot
```

### Drill C: Pinning a Stable Kernel & Rebuilding Corrupt `initramfs`
```bash
grubby --info=ALL
grubby --set-default /boot/vmlinuz-<stable-version>

# Rebuild initramfs if missing drivers or VFS Kernel Panic occurs:
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
```
