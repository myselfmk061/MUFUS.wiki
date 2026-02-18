# 💿 Supported ISO Types

Complete list of tested and compatible operating systems.

---

## ✅ Fully Tested & Working

### Windows Operating Systems

| OS | Version | Status | Notes |
|----|---------|--------|-------|
| Windows 11 | 23H2, 22H2 And Others | ✅ Tested | GPT + NTFS auto-configured |
| Windows 10 | 22H2, 21H2, 20H2 | ✅ Tested | GPT + NTFS recommended |
| Windows 8.1 | All versions | ✅ Tested | MBR + NTFS works best |
| Windows 7 | SP1 | ✅ Tested | MBR + NTFS required |
| Windows Server | 2019, 2022 | ✅ Tested | GPT + NTFS |

**Download from:** [Microsoft Official](https://www.microsoft.com/software-download)

---

### Linux Distributions - Ubuntu Family

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| Ubuntu Desktop | 22.04, 20.04 | ✅ Tested | MBR + FAT32 auto-configured |
| Ubuntu Server | 22.04, 20.04 | ✅ Tested | MBR + FAT32 |
| Linux Mint | 21, 20 | ✅ Tested | MBR + FAT32 |
| Kubuntu | 22.04 | ✅ Tested | MBR + FAT32 |
| Xubuntu | 22.04 | ✅ Tested | MBR + FAT32 |
| Lubuntu | 22.04 | ✅ Tested | MBR + FAT32 |

**Download from:** [Ubuntu](https://ubuntu.com/download) | [Linux Mint](https://linuxmint.com/download.php)

---

### Linux Distributions - Red Hat Family

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| Fedora Workstation | 38, 37 | ✅ Tested | MBR + FAT32 |
| Fedora Server | 38 | ✅ Tested | MBR + FAT32 |
| CentOS Stream | 9 | ✅ Tested | MBR + FAT32 |
| Rocky Linux | 9, 8 | ✅ Tested | MBR + FAT32 |
| AlmaLinux | 9, 8 | ✅ Tested | MBR + FAT32 |

**Download from:** [Fedora](https://getfedora.org/) | [Rocky Linux](https://rockylinux.org/)

---

### Linux Distributions - Debian Family

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| Debian | 11 (Bullseye), 12 (Bookworm) | ✅ Tested | MBR + FAT32 |
| MX Linux | 21, 23 | ✅ Tested | MBR + FAT32 |
| Pop!_OS | 22.04 | ✅ Tested | GPT + FAT32 |
| elementary OS | 7 | ✅ Tested | GPT + FAT32 |

**Download from:** [Debian](https://www.debian.org/) | [Pop!_OS](https://pop.system76.com/)

---

### Security & Penetration Testing

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| Kali Linux | 2023.x | ✅ Tested | MBR + FAT32 |
| Parrot Security | 5.x | ✅ Tested | MBR + FAT32 |
| BackBox | 8 | ✅ Tested | MBR + FAT32 |

**Download from:** [Kali](https://www.kali.org/get-kali/)

---

### Utility & Rescue Disks

| Tool | Version | Status | Use Case |
|------|---------|--------|----------|
| GParted Live | Latest | ✅ Tested | Partition management |
| SystemRescue | Latest | ✅ Tested | System recovery |
| Clonezilla | Latest | ✅ Tested | Disk cloning |
| Hiren's BootCD PE | Latest | ✅ Tested | System tools |
| Ultimate Boot CD | 5.3.x | ✅ Tested | Diagnostics |

**Download from:** [GParted](https://gparted.org/livecd.php)

---

## ⚠️ Partially Supported

### May Require Manual Configuration

| OS/Tool | Status | Issue | Workaround |
|---------|--------|-------|------------|
| macOS Recovery | ⚠️ Experimental | APFS support | Use Mac's native tools |
| FreeBSD | ⚠️ Works | Manual settings | Use GPT + FAT32 |
| ChromeOS Flex | ⚠️ Works | Specific requirements | Follow official guide |

---

## ❌ Not Supported

### Won't Work (By Design)

- **Non-bootable ISOs** - Data discs, movies, etc.
- **Proprietary formats** - Some OEM recovery discs
- **Corrupted ISOs** - Incomplete downloads
- **Custom hybrid ISOs** - May need special tools

---

## 📊 Auto-Detection Matrix

**MUFUS automatically detects and configures:**

| ISO Contains | Detected As | Partition | File System |
|--------------|-------------|-----------|-------------|
| "windows", "win10", "win11" | Windows | GPT | NTFS |
| "ubuntu", "linux", "mint" | Linux | MBR | FAT32 |
| "fedora", "centos", "debian" | Linux | MBR | FAT32 |
| "kali", "parrot" | Security Linux | MBR | FAT32 |
| File size > 4GB | Large ISO | GPT | NTFS |
| Other | Generic | MBR | FAT32 |

---

## 💡 Tips for Best Compatibility

### For Windows ISOs: