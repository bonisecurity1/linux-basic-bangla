# Module 18: Disk and Storage Management

<div align="center">

## 💾 Linux Disk and Storage Management

### Disk, Partition, File System, Mount, `lsblk`, `fdisk`, `mkfs`, `fstab`, Swap ও Storage Troubleshooting

**Course:** Linux Basic  
**Module:** 18  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Server-এ Disk Space, Partition, File System, Mount Point ও Swap সঠিকভাবে পরিচালনা করা অত্যন্ত গুরুত্বপূর্ণ। ভুল Device-এ Format বা Partition Command চালালে Data সম্পূর্ণ হারিয়ে যেতে পারে।

এই মডিউলে আমরা শিখব—

- Disk ও Partition
- Block Device
- `lsblk`, `blkid`, `fdisk`
- File System
- `mkfs`
- Mount ও Unmount
- `/etc/fstab`
- UUID
- Disk Usage
- Inode
- Swap
- File System Check
- Safe Storage Workflow
- Common Disk Problem

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- Disk, Partition ও File System-এর পার্থক্য বুঝতে পারবেন
- Block Device শনাক্ত করতে পারবেন
- Mount Point ও UUID বুঝতে পারবেন
- Temporary ও Permanent Mount করতে পারবেন
- Disk ও Inode Usage দেখতে পারবেন
- Swap Check ও Manage করতে পারবেন
- Common Storage Error Troubleshoot করতে পারবেন
- Destructive Command-এর Risk বুঝতে পারবেন

---

# 1. Disk কী?

Physical বা Virtual Storage Device।

উদাহরণ—

```text
HDD
SSD
NVMe
Virtual Disk
USB Drive
```

---

# 2. Block Device

Linux Disk-কে `/dev`-এ Block Device হিসেবে দেখায়।

উদাহরণ—

```text
/dev/sda
/dev/sdb
/dev/nvme0n1
```

---

# 3. Partition

Disk-এর Logical অংশ।

উদাহরণ—

```text
/dev/sda1
/dev/sda2
/dev/nvme0n1p1
```

---

# 4. File System

Partition বা Logical Volume-এর ওপর Data Structure।

উদাহরণ—

- ext4
- XFS
- Btrfs
- FAT32
- NTFS

---

# 5. Mount Point

File System Linux Directory Tree-এর যে Directory-তে যুক্ত হয়।

উদাহরণ—

```text
/
/home
/boot
/mnt/data
```

---

# 6. `lsblk`

Block Device Tree—

```bash
lsblk
```

Detailed—

```bash
lsblk -f
```

---

# 7. Safe Device Identification

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
```

Format-এর আগে Size, Model ও Serial Verify করুন।

---

# 8. `blkid`

UUID ও File System Type—

```bash
sudo blkid
```

---

# 9. `fdisk -l`

Partition Table—

```bash
sudo fdisk -l
```

---

# 10. `parted`

```bash
sudo parted -l
```

GPT/MBR ও Disk Layout দেখায়।

---

# 11. MBR ও GPT

## MBR

পুরোনো Partition Scheme, সীমাবদ্ধতা বেশি।

## GPT

Modern, Large Disk ও UEFI-এর জন্য Preferred।

---

# 12. Partition Tool Risk

`fdisk`, `parted`, `gdisk` দিয়ে ভুল Disk পরিবর্তন করলে Data Loss হতে পারে।

Lab Disk ছাড়া Practice করবেন না।

---

# 13. File System Type

```bash
df -T
```

বা—

```bash
lsblk -f
```

---

# 14. ext4

Stable, Journaling, General-purpose Linux File System।

---

# 15. XFS

Enterprise, Large File/System-এর জন্য জনপ্রিয়।

---

# 16. Btrfs

Snapshot, Compression, Subvolume ও Checksum Support করে।

---

# 17. FAT32

Wide Device Compatibility, কিন্তু 4 GB Single-file Limit ও Linux Permission সীমিত।

---

# 18. NTFS

Windows File System, Linux Read/Write Support করতে পারে।

---

# 19. File System তৈরি

ext4—

```bash
sudo mkfs.ext4 /dev/sdb1
```

XFS—

```bash
sudo mkfs.xfs /dev/sdb1
```

> এটি Existing Data ধ্বংস করে। Device 100% Verify ছাড়া চালাবেন না।

---

# 20. Label Set

ext4—

```bash
sudo e2label /dev/sdb1 DATA
```

XFS—

```bash
sudo xfs_admin -L DATA /dev/sdb1
```

---

# 21. Temporary Mount

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

---

# 22. Mount Verify

```bash
findmnt /mnt/data
df -h /mnt/data
```

---

# 23. Unmount

```bash
sudo umount /mnt/data
```

Command `umount`, `unmount` নয়।

---

# 24. Busy Mount

```text
target is busy
```

Check—

```bash
sudo lsof +D /mnt/data
sudo fuser -vm /mnt/data
```

---

# 25. Lazy Unmount

```bash
sudo umount -l /mnt/data
```

বিশেষ পরিস্থিতিতে; Risk বুঝে ব্যবহার করুন।

---

# 26. Force Unmount

```bash
sudo umount -f /mnt/data
```

Network File System-এ ব্যবহার হতে পারে, Data Risk আছে।

---

# 27. `/etc/fstab`

Boot-time Permanent Mount Configuration।

```bash
cat /etc/fstab
```

---

# 28. fstab Entry

```text
UUID=xxxx  /mnt/data  ext4  defaults  0  2
```

Field—

1. Device/UUID
2. Mount Point
3. File System
4. Options
5. Dump
6. fsck Order

---

# 29. UUID কেন?

`/dev/sdb1` নাম পরিবর্তিত হতে পারে। UUID Stable Identifier।

---

# 30. fstab Backup

```bash
sudo cp -a /etc/fstab "/etc/fstab.$(date +%Y%m%d-%H%M%S).bak"
```

---

# 31. fstab Test

```bash
sudo mount -a
```

Error থাকলে Reboot-এর আগে Fix করুন।

---

# 32. `findmnt --verify`

```bash
sudo findmnt --verify
```

fstab Syntax/Consistency Check করতে সাহায্য করে।

---

# 33. Common Mount Option

- defaults
- ro
- rw
- noexec
- nosuid
- nodev
- nofail
- _netdev

---

# 34. `noexec`

Mount থেকে Binary Execute সীমিত করে।

সব Script Execution পুরোপুরি Prevent নাও করতে পারে।

---

# 35. `nosuid`

SUID/SGID Effect Disable করে।

---

# 36. `nodev`

Device File Interpret করা বন্ধ করে।

---

# 37. `nofail`

Mount Fail হলেও Boot চালিয়ে যেতে সাহায্য করে।

Data-critical Mount-এ Policy বুঝে ব্যবহার করুন।

---

# 38. `_netdev`

Network File System-এর জন্য।

---

# 39. Disk Usage `df`

```bash
df -h
```

---

# 40. Inode Usage

```bash
df -i
```

Space থাকলেও Inode Full হলে File তৈরি হয় না।

---

# 41. Directory Usage `du`

```bash
du -sh /var
```

---

# 42. Largest Directory

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

---

# 43. `df` বনাম `du`

`df` File System Allocation দেখায়।

`du` Visible File Usage যোগ করে।

Deleted Open File থাকলে Difference হতে পারে।

---

# 44. Deleted Open File

```bash
sudo lsof +L1
```

---

# 45. Disk Full Workflow

```text
df -h
 ↓
df -i
 ↓
du
 ↓
lsof +L1
 ↓
Log/Cache/Temp Review
 ↓
Safe Cleanup
```

---

# 46. `/boot` Full

Kernel Update Fail হতে পারে।

Package Manager দিয়ে পুরোনো Kernel Remove করুন; Manual File Delete নয়।

---

# 47. Swap কী?

RAM Pressure হলে Disk-based Memory Area।

---

# 48. Swap দেখুন

```bash
swapon --show
free -h
```

---

# 49. Swap Partition

Partition Type Swap হতে পারে।

Enable—

```bash
sudo swapon /dev/sdb2
```

---

# 50. Swap File তৈরি

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

---

# 51. Swap Verify

```bash
swapon --show
free -h
```

---

# 52. Swap Permanent

`/etc/fstab` Entry—

```text
/swapfile none swap sw 0 0
```

---

# 53. Swap Disable

```bash
sudo swapoff /swapfile
```

RAM Capacity Check ছাড়া নয়।

---

# 54. Swappiness

```bash
sysctl vm.swappiness
```

Temporary—

```bash
sudo sysctl vm.swappiness=10
```

Workload অনুযায়ী Tuning।

---

# 55. File System Check

ext4—

```bash
sudo fsck /dev/sdb1
```

Unmounted File System-এ চালানো উচিত।

---

# 56. XFS Repair

```bash
sudo xfs_repair /dev/sdb1
```

Unmount প্রয়োজন।

---

# 57. Mounted Root File System

Root File System Repair সাধারণত Rescue/Recovery Mode-এ করতে হয়।

---

# 58. `dmesg` Disk Error

```bash
dmesg | grep -iE "error|I/O|disk|ext4|xfs"
```

---

# 59. SMART

Disk Health—

```bash
sudo smartctl -a /dev/sda
```

`smartmontools` Package প্রয়োজন।

---

# 60. NVMe Health

```bash
sudo nvme smart-log /dev/nvme0
```

`nvme-cli` প্রয়োজন।

---

# 61. Mount by Label

```text
LABEL=DATA /mnt/data ext4 defaults 0 2
```

---

# 62. Loop Mount

ISO Mount—

```bash
sudo mount -o loop image.iso /mnt/iso
```

---

# 63. Bind Mount

```bash
sudo mount --bind /source /destination
```

একই Directory Tree অন্য Path-এ দেখায়।

---

# 64. Read-only Mount

```bash
sudo mount -o ro /dev/sdb1 /mnt/data
```

---

# 65. Remount

```bash
sudo mount -o remount,ro /mnt/data
```

Open Write Operation থাকলে Risk।

---

# 66. LVM পরিচিতি

LVM Component—

- PV
- VG
- LV

Flexible Storage Management।

---

# 67. LVM View

```bash
sudo pvs
sudo vgs
sudo lvs
```

---

# 68. LVM Benefits

- Volume Resize
- Multiple Disk Combine
- Snapshot
- Flexible Allocation

---

# 69. RAID পরিচিতি

RAID Redundancy বা Performance-এর জন্য Multiple Disk ব্যবহার করে।

RAID Backup নয়।

---

# 70. RAID Level Basic

- RAID 0: Performance, No Redundancy
- RAID 1: Mirror
- RAID 5: Parity
- RAID 10: Mirror + Stripe

---

# 71. `mdadm`

Software RAID Manage করে।

Advanced Module Topic।

---

# 72. NFS Mount

```bash
sudo mount -t nfs server:/share /mnt/nfs
```

---

# 73. SMB Mount

```bash
sudo mount -t cifs //server/share /mnt/share -o credentials=/root/cred
```

Credential File Permission Restrictive হওয়া উচিত।

---

# 74. Network Mount Troubleshooting

- DNS
- Network
- Firewall
- Server Export
- Credential
- `_netdev`
- Timeout
- Permission

---

# 75. Common Error: No Space Left

```bash
df -h
df -i
```

---

# 76. Common Error: Read-only File System

```bash
findmnt
dmesg | tail
```

File System Error বা Mount Option হতে পারে।

---

# 77. Common Error: Wrong FS Type

```bash
lsblk -f
blkid
```

---

# 78. Common Error: Mount Point Does Not Exist

```bash
sudo mkdir -p /mnt/data
```

---

# 79. Common Error: Device Busy

```bash
lsof +D /mnt/data
fuser -vm /mnt/data
```

---

# 80. Common Error: fstab Boot Failure

Recovery Mode-এ fstab Fix করতে হতে পারে।

`nofail` সব Mount-এর সমাধান নয়।

---

# 81. Common Error: UUID Not Found

```bash
blkid
lsblk -f
```

Device পরিবর্তিত/Detached হতে পারে।

---

# 82. Safe Storage Workflow

1. Device Identify
2. Backup
3. Mount Check
4. Partition Table Record
5. Change Plan
6. Maintenance Window
7. Execute
8. Verify
9. fstab Test
10. Reboot Test

---

# 83. Destructive Command Warning

নিচের Command Data Destroy করতে পারে—

```bash
mkfs
fdisk
parted
wipefs
dd
```

Lab Device ছাড়া ব্যবহার করবেন না।

---

# 84. Practical Lab 01: Device View

```bash
lsblk
lsblk -f
```

---

# 85. Practical Lab 02: File System View

```bash
df -Th
findmnt
```

---

# 86. Practical Lab 03: UUID

```bash
sudo blkid
```

---

# 87. Practical Lab 04: Disk Usage

```bash
df -h
df -i
du -sh "$HOME"
```

---

# 88. Practical Lab 05: Largest Home Folder

```bash
du -h --max-depth=1 "$HOME" 2>/dev/null | sort -h
```

---

# 89. Practical Lab 06: Swap

```bash
swapon --show
free -h
sysctl vm.swappiness
```

---

# 90. Practical Lab 07: fstab Review

```bash
cat /etc/fstab
sudo findmnt --verify
```

---

# 91. Practical Lab 08: Mount Info

```bash
findmnt /
findmnt /home
```

---

# 92. Practical Lab 09: Deleted Open File

```bash
sudo lsof +L1
```

---

# 93. Practical Lab 10: Disk Error Log

```bash
journalctl -k -b | grep -iE "I/O error|filesystem|ext4|xfs|nvme|sda"
```

---

# 94. Practice Tasks

1. Disk, Partition ও File System তুলনা করুন।
2. `lsblk -f` Output ব্যাখ্যা করুন।
3. UUID কেন ব্যবহার হয়?
4. Temporary ও Permanent Mount তুলনা করুন।
5. fstab-এর ছয়টি Field লিখুন।
6. `df` ও `du` তুলনা করুন।
7. Inode Full কী?
8. Swap File তৈরির ধাপ লিখুন।
9. Disk Full Troubleshooting Flow লিখুন।
10. Destructive Storage Command-এর Safety Checklist লিখুন।

---

# 95. Module Summary

- Linux Disk `/dev` Block Device হিসেবে দেখা যায়
- Partition Disk-এর Logical অংশ
- File System Data Structure
- Mount Point Directory Tree-তে File System যুক্ত করে
- `lsblk`, `blkid`, `fdisk -l`, `findmnt` Storage View দেয়
- `mkfs` Destructive
- `/etc/fstab` Permanent Mount Configure করে
- UUID Device Name-এর চেয়ে Stable
- `df` File System Usage, `du` Directory Usage
- `df -i` Inode Usage দেখায়
- Swap RAM Pressure Handle করতে সাহায্য করে
- fsck/repair Unmounted File System-এ করা উচিত
- Storage Change-এর আগে Backup ও Device Verification অত্যন্ত জরুরি

---

# 96. Multiple Choice Questions

## MCQ 01
Block Device দেখার Command?  
A. `lsblk`  B. `lsuser`  C. `psblk`  D. `dfuser`  
**সঠিক উত্তর:** A. `lsblk`

## MCQ 02
UUID দেখার Command?  
A. `blkid`  B. `whoami`  C. `mountid`  D. `diskuid`  
**সঠিক উত্তর:** A. `blkid`

## MCQ 03
File System তৈরি করে?  
A. `mkfs`  B. `mkdir`  C. `touch`  D. `chmod`  
**সঠিক উত্তর:** A. `mkfs`

## MCQ 04
Permanent Mount Config?  
A. `/etc/fstab`  B. `/etc/passwd`  C. `/var/log`  D. `/proc/mount`  
**সঠিক উত্তর:** A. `/etc/fstab`

## MCQ 05
Mounted File System Usage?  
A. `df -h`  B. `du -h file`  C. `free -h`  D. `ps aux`  
**সঠিক উত্তর:** A. `df -h`

## MCQ 06
Inode Usage?  
A. `df -i`  B. `df -m`  C. `du -i`  D. `ls -i only`  
**সঠিক উত্তর:** A. `df -i`

## MCQ 07
Swap দেখার Command?  
A. `swapon --show`  B. `swaplist`  C. `df swap`  D. `ps swap`  
**সঠিক উত্তর:** A. `swapon --show`

## MCQ 08
Unmount Command?  
A. `umount`  B. `unmount`  C. `dismount`  D. `mount -x`  
**সঠিক উত্তর:** A. `umount`

## MCQ 09
fstab Test?  
A. `mount -a`  B. `mount -d`  C. `fstab -r`  D. `blkid -a`  
**সঠিক উত্তর:** A. `mount -a`

## MCQ 10
সবচেয়ে জরুরি Storage Safety?  
A. Device Verify ও Backup  B. Force Format  C. Random Mount  D. Logs Delete  
**সঠিক উত্তর:** A. Device Verify ও Backup

---

# 97. Interview Questions and Answers

## 1. Disk, Partition ও File System-এর পার্থক্য কী?
Disk Physical/Virtual Device, Partition Logical Section, File System Data Organization Structure।

## 2. Mount Point কী?
Directory Tree-এর যেখানে File System যুক্ত হয়।

## 3. UUID কেন fstab-এ ব্যবহার হয়?
Device Name পরিবর্তিত হলেও UUID সাধারণত Stable থাকে।

## 4. `df` ও `du`-এর পার্থক্য কী?
`df` File System Allocation, `du` Visible File/Directory Usage দেখায়।

## 5. Inode Full হলে কী হয়?
Free Space থাকলেও নতুন File তৈরি করা যায় না।

## 6. `mount -a` কেন ব্যবহার হয়?
fstab Entry Reboot ছাড়া Test ও Mount করতে।

## 7. Swap কী?
RAM কম হলে Memory Page Disk-এ রাখার Area।

## 8. fsck কখন চালাবেন?
সাধারণত Unmounted File System বা Recovery Mode-এ।

## 9. Deleted Open File কীভাবে Disk ধরে রাখে?
Process File Descriptor Open রাখে, তাই File Name Delete হলেও Block Release হয় না।

## 10. Storage Change-এর আগে কী করবেন?
Device Model/Serial/Size Verify, Backup, Layout Record, Maintenance Window, Rollback ও Validation Plan।

---

# ✅ Module Completion Checklist

- [ ] Disk ও Partition বুঝি
- [ ] `lsblk`, `blkid`, `findmnt` ব্যবহার করতে পারি
- [ ] File System Type বুঝি
- [ ] Mount/Unmount বুঝি
- [ ] fstab পড়তে পারি
- [ ] UUID বুঝি
- [ ] `df`, `du`, `df -i` ব্যবহার করতে পারি
- [ ] Swap Check করতে পারি
- [ ] Disk Full Troubleshoot করতে পারি
- [ ] Destructive Command Risk বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 19: Linux Networking Basics

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../17_module/17_module.md) | [Next Module ⏩](../19_module/19_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../17_module/17_module.md) | [Next Module ⏩](../19_module/19_module.md)

</div>
