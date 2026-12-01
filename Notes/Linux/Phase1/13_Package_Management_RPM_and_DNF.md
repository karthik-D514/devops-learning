# 13. Package Management: `rpm` Forensics & `dnf` Rollbacks

> [!NOTE]
> Think of **`rpm`** as the low-level package installer/inspector (like extracting and checking a single `.msi` or `.exe`), while **`dnf`** (successor to `yum`) is the smart dependency solver that talks to remote repositories and tracks full transaction history.

---

## 1. `rpm` Query Forensics (Read-Only Inspection)

Even when you install packages with `dnf`, **`rpm -q`** is essential for auditing binaries and security scripts:

| Command | Question It Answers | Example |
| :--- | :--- | :--- |
| **`rpm -qa`** | List **all** installed packages | `rpm -qa \| grep -i nginx` |
| **`rpm -qf <file>`** | **Which package owns this file/binary?** | `rpm -qf /usr/sbin/ss` $\rightarrow$ `iproute` |
| **`rpm -ql <pkg>`** | **What files** did this package install (configs, units, binaries)? | `rpm -ql nginx` |
| **`rpm -qc <pkg>`** | Show **only configuration files** belonging to a package | `rpm -qc openssh-server` |
| **`rpm -qR <pkg>`** | What **dependencies** does this package require? | `rpm -qR nginx` |
| **`rpm -qi <pkg>`** | Package metadata (version, release, build date, description) | `rpm -qi kernel` |
| **`rpm -q --scripts <pkg>`** | Audit **pre/post install shell scripts** inside an RPM (security!) | `rpm -q --scripts nginx` |
| **`rpm -V <pkg>`** | **Verify integrity**: detect if any package file/permission was tampered with | `rpm -V openssh-server` |

> [!TIP]
> **Finding which package provides a missing command** (before installing it!):
> `dnf provides */nslookup` $\rightarrow$ reveals `bind-utils`!

---

## 2. Repositories & EPEL (`/etc/yum.repos.d/`)

Repositories are defined as `.repo` files in `/etc/yum.repos.d/`. On RHEL/Rocky Linux, many popular DevOps utilities (`htop`, `jq`, `ansible`, `nginx` extras) live in **EPEL** (*Extra Packages for Enterprise Linux*).

```bash
# List active enabled repositories
dnf repolist

# Enable EPEL repository on Rocky / RHEL 9
sudo dnf install -y epel-release
```

### Anatomy of a Custom `.repo` File (`/etc/yum.repos.d/local.repo`)
```ini
[local-baseos]
name=Local Offline BaseOS Repo
baseurl=file:///mnt/iso/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```
- Always keep **`gpgcheck=1`** enabled in production to reject tampered or unsigned RPM packages!

---

## 3. Safe Upgrades & Rollbacks (`dnf history`)

One of `dnf`'s biggest production superpowers is **transaction tracking**. If an overnight `dnf update` breaks an application dependency, you can inspect and **roll back the exact transaction**:

```bash
# 1. List recent package transactions with IDs
sudo dnf history list

# Output example:
# ID | Command line          | Date and time    | Action(s) | Altered
# 14 | update openssl nginx  | ...              | Upgrade   | 4

# 2. Inspect exact packages & versions changed in Transaction #14
sudo dnf history info 14

# 3. Roll back Transaction #14 cleanly (downgrades/removes exact changes)
sudo dnf history undo 14
```

> [!WARNING]
> Rolling back major core libraries (`glibc`, `kernel`, `systemd`) or transactions where old RPM versions were removed from remote mirrors can fail if cached old packages are unavailable—always snapshot cloud VMs (`az snapshot` / LVM snapshot) before major OS upgrades!

---

## Quick Production Cheat Sheet

```bash
# Install local downloaded RPM while auto-resolving dependencies from repos
sudo dnf install ./custom-app-1.2.rpm

# Check only security advisories pending
sudo dnf updateinfo list security

# Apply ONLY security patches (minimal blast radius)
sudo dnf upgrade --security -y

# Clear stale repository metadata cache if repo sync errors occur
sudo dnf clean all && sudo dnf makecache
```
