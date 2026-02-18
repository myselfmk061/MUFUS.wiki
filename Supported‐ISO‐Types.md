# 💿 Supported ISO Types

Complete list of tested ISOs.

---

## ✅ Fully Supported

### Windows

| OS | Version | Status |
|----|---------|--------|
| Windows 11 | 23H2, 22H2 | ✅ Tested |
| Windows 10 | 22H2, 21H2 | ✅ Tested |
| Windows 8.1 | All | ✅ Tested |
| Windows 7 | SP1 | ✅ Tested |

**Auto-configured:** GPT + NTFS

---

### Linux - Ubuntu Family

| OS | Version | Status |
|----|---------|--------|
| Ubuntu | 22.04, 20.04 | ✅ Tested |
| Linux Mint | 21, 20 | ✅ Tested |
| Kubuntu | 22.04 | ✅ Tested |
| Xubuntu | 22.04 | ✅ Tested |

**Auto-configured:** MBR + FAT32

---

### Linux - Others

| OS | Version | Status |
|----|---------|--------|
| Fedora | 38, 37 | ✅ Tested |
| Debian | 11, 12 | ✅ Tested |
| Kali Linux | 2023.x | ✅ Tested |
| Pop!_OS | 22.04 | ✅ Tested |

**Auto-configured:** MBR + FAT32

---

### Utilities

| Tool | Status | Use |
|------|--------|-----|
| GParted Live | ✅ Works | Partition manager |
| SystemRescue | ✅ Works | Recovery |
| Clonezilla | ✅ Works | Disk cloning |
| Hiren's BootCD | ✅ Works | System tools |

---

## 🎯 Auto-Detection

**MUFUS detects ISO type automatically:**

| ISO Name Contains | Configured As |
|-------------------|---------------|
| "windows", "win10", "win11" | GPT + NTFS |
| "ubuntu", "linux", "mint" | MBR + FAT32 |
| "fedora", "debian", "kali" | MBR + FAT32 |
| File size > 4GB | GPT + NTFS |
| Others | MBR + FAT32 |

---

## 💡 Download Sources

**Official sources only!**

- **Windows:** [Microsoft](https://www.microsoft.com/software-download)
- **Ubuntu:** [Ubuntu.com](https://ubuntu.com/download)
- **Linux Mint:** [LinuxMint.com](https://linuxmint.com/download.php)
- **Fedora:** [GetFedora.org](https://getfedora.org/)

⚠️ Never download from unofficial sources!

---

## ❌ Not Supported

- Non-bootable ISOs
- Corrupted downloads
- macOS installers (use Mac tools)
- Some OEM recovery discs

---

## 🐛 Report Compatibility

**ISO not working?**

[Report here](https://github.com/myselfmk061/MUFUS/issues) with:
- ISO name and version
- Download source
- Error message

---

[← Back to Home](Home)