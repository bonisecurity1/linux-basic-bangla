# Module 27: Linux Boot Process, GRUB and Recovery

<div align="center">

## 🚀 Linux Boot Process, GRUB and Recovery

### BIOS/UEFI, Bootloader, Kernel, initramfs, systemd, Rescue Mode, Emergency Mode ও Boot Troubleshooting

**Course:** Linux Basic  
**Module:** 27  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Boot Failure হলে Server সম্পূর্ণ Unavailable হতে পারে। Boot Process-এর প্রতিটি ধাপ বুঝলে GRUB, Kernel, initramfs, File System, fstab ও systemd সমস্যা শনাক্ত করা সহজ হয়।

এই মডিউলে আমরা শিখব—

- Power-on থেকে Login পর্যন্ত Boot Flow
- BIOS ও UEFI
- GPT ও EFI System Partition
- GRUB Bootloader
- Kernel ও initramfs
- systemd ও Target
- Boot Log
- Rescue ও Emergency Mode
- Single-user Recovery
- Broken fstab
- Kernel Boot সমস্যা
- GRUB Recovery
- Safe Recovery Practice

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- Linux Boot Process ধাপে ধাপে ব্যাখ্যা করতে পারবেন
- BIOS/UEFI ও GRUB-এর ভূমিকা বুঝতে পারবেন
- Kernel ও initramfs বুঝতে পারবেন
- Default Target দেখতে ও পরিবর্তন করতে পারবেন
- Boot Log Analyze করতে পারবেন
- Rescue/Emergency Mode-এর পার্থক্য বুঝতে পারবেন
- Common Boot Failure Troubleshoot করতে পারবেন
- Recovery Change নিরাপদভাবে করতে পারবেন

---

# 1. Linux Boot Flow

```text
Power On
   ↓
BIOS/UEFI
   ↓
Boot Device Selection
   ↓
GRUB/Bootloader
   ↓
Linux Kernel
   ↓
initramfs
   ↓
Root File System
   ↓
systemd (PID 1)
   ↓
Services/Target
   ↓
Login
```

---

# 2. BIOS কী?

Legacy Firmware।

কাজ—

- Hardware Initialize
- Boot Device খোঁজা
- Bootloader চালানো

---

# 3. UEFI কী?

Modern Firmware Standard।

বৈশিষ্ট্য—

- EFI System Partition
- GPT Support
- Secure Boot
- Faster/Structured Boot

---

# 4. BIOS নাকি UEFI?

```bash
test -d /sys/firmware/efi && echo UEFI || echo BIOS
```

---

# 5. EFI System Partition

সাধারণত FAT32 Partition।

Mount Point—

```text
/boot/efi
```

Check—

```bash
findmnt /boot/efi
```

---

# 6. Secure Boot

Signed Boot Component Verify করে।

Custom Kernel/Driver Compatibility সমস্যা হতে পারে।

---

# 7. Bootloader কী?

Kernel নির্বাচন ও Load করে।

Linux-এ Common—

```text
GRUB 2
```

---

# 8. GRUB Menu

Multiple Kernel, Recovery Mode ও Boot Option দেখাতে পারে।

---

# 9. GRUB Configuration

Debian/Ubuntu—

```text
/etc/default/grub
/boot/grub/grub.cfg
```

RHEL-based—

```text
/etc/default/grub
/boot/grub2/grub.cfg
/boot/efi/EFI/.../grub.cfg
```

Generated File সরাসরি Edit করবেন না।

---

# 10. GRUB Default Config

```bash
cat /etc/default/grub
```

---

# 11. GRUB Update Debian/Ubuntu

```bash
sudo update-grub
```

---

# 12. GRUB Generate RHEL-based

BIOS Example—

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

UEFI Path Distribution অনুযায়ী ভিন্ন।

---

# 13. Kernel কী?

Operating System-এর Core।

কাজ—

- CPU
- Memory
- Device
- Process
- File System
- Network

Manage করা।

---

# 14. Current Kernel

```bash
uname -r
```

---

# 15. Installed Kernel

Debian—

```bash
dpkg -l 'linux-image*'
```

RPM—

```bash
rpm -qa | grep '^kernel'
```

---

# 16. `/boot`

```bash
ls -lah /boot
```

সাধারণ File—

- vmlinuz
- initrd/initramfs
- System.map
- config
- grub

---

# 17. initramfs কী?

Temporary Early User Space।

Kernel-কে Root File System Mount করার আগে প্রয়োজনীয় Driver, LVM, RAID, Encryption ও Script দেয়।

---

# 18. initramfs File

Debian/Ubuntu—

```text
/boot/initrd.img-<version>
```

RHEL—

```text
/boot/initramfs-<version>.img
```

---

# 19. initramfs Rebuild Debian

```bash
sudo update-initramfs -u -k all
```

---

# 20. initramfs Rebuild RHEL

```bash
sudo dracut -f
```

Production-এ প্রয়োজন ও Kernel Version Verify করুন।

---

# 21. Root File System

Kernel/initramfs Root Device খুঁজে `/` Mount করে।

Root UUID ভুল হলে Boot Fail হতে পারে।

---

# 22. `/etc/fstab`

Additional File System Boot-এ Mount করে।

ভুল Entry Emergency Mode সৃষ্টি করতে পারে।

---

# 23. systemd PID 1

```bash
ps -p 1 -o pid,comm,args
```

---

# 24. Default Target

```bash
systemctl get-default
```

---

# 25. Common Target

- graphical.target
- multi-user.target
- rescue.target
- emergency.target

---

# 26. Multi-user Target

Text-based Multiuser System।

---

# 27. Graphical Target

GUIসহ Multiuser System।

---

# 28. Rescue Target

Basic System ও কিছু Serviceসহ Single-user Recovery Environment।

---

# 29. Emergency Target

খুব Minimal Environment।

Root File System Read-only হতে পারে।

---

# 30. Target Set

```bash
sudo systemctl set-default multi-user.target
```

GUI System-এ Impact Review করুন।

---

# 31. Temporary Target

```bash
sudo systemctl isolate multi-user.target
```

Current Service/GUI বন্ধ হতে পারে।

---

# 32. Boot Time

```bash
systemd-analyze
```

---

# 33. Slow Unit

```bash
systemd-analyze blame
```

---

# 34. Critical Chain

```bash
systemd-analyze critical-chain
```

---

# 35. Current Boot Log

```bash
journalctl -b
```

---

# 36. Previous Boot Log

```bash
journalctl -b -1
```

---

# 37. Boot Error

```bash
journalctl -b -p err
```

---

# 38. Kernel Boot Log

```bash
journalctl -k -b
```

---

# 39. Reboot History

```bash
last -x | head
```

---

# 40. Boot ID List

```bash
journalctl --list-boots
```

---

# 41. Kernel Command Line

```bash
cat /proc/cmdline
```

---

# 42. Common Kernel Parameter

- root=
- ro
- quiet
- splash
- single
- systemd.unit=
- nomodeset

---

# 43. Temporary GRUB Edit

GRUB Menu-তে `e` চাপলে Current Boot Entry Temporary Edit করা যায়।

Permanent নয়।

---

# 44. Rescue Boot Parameter

```text
systemd.unit=rescue.target
```

---

# 45. Emergency Boot Parameter

```text
systemd.unit=emergency.target
```

---

# 46. Single-user

কিছু System-এ `single` বা `1` Parameter Rescue Mode-এর মতো কাজ করতে পারে।

---

# 47. Root Password Recovery

Authorized System-এ Recovery Mode ব্যবহার করুন।

Physical/Console Access Security অত্যন্ত গুরুত্বপূর্ণ।

---

# 48. Recovery Security

যদি Untrusted User Console/Bootloader Access পায়, Password Reset করতে পারে।

Mitigation—

- Physical Security
- GRUB Password
- Disk Encryption
- Secure Boot
- BIOS/UEFI Password
- Disable External Boot

---

# 49. Read-only Root

Recovery Mode-এ Root Read-only হলে—

```bash
mount -o remount,rw /
```

Change শেষে Sync করুন।

---

# 50. Broken fstab Recovery

1. Emergency Shell
2. Root Read-write
3. fstab Backup
4. Wrong Entry Comment/Fix
5. `mount -a`
6. `findmnt --verify`
7. Reboot

---

# 51. fstab Backup

```bash
cp -a /etc/fstab /etc/fstab.recovery.bak
```

---

# 52. fstab Validate

```bash
mount -a
findmnt --verify
```

---

# 53. File System Error

Boot Log-এ—

```text
fsck required
filesystem error
I/O error
```

দেখা যেতে পারে।

---

# 54. fsck Safety

Mounted File System-এ সাধারণত `fsck` চালাবেন না।

Recovery/Unmounted অবস্থায় চালান।

---

# 55. `/boot` Full

Kernel Update ও initramfs তৈরি Fail করতে পারে।

Check—

```bash
df -h /boot
```

Package Manager দিয়ে পুরোনো Kernel Remove করুন।

---

# 56. Missing initramfs

Correct Kernel Version-এর জন্য Rebuild করতে হতে পারে।

---

# 57. Kernel Panic

Kernel গুরুতর Error-এর কারণে Continue করতে না পারলে Panic।

সম্ভাব্য কারণ—

- Root FS unavailable
- Driver
- Kernel Bug
- Hardware
- Corrupt initramfs
- Wrong Parameter

---

# 58. Previous Kernel Boot

GRUB Advanced Options থেকে পুরোনো Working Kernel Select করা যায়।

Mitigation হিসেবে কার্যকর।

---

# 59. GRUB Rescue Prompt

GRUB Module/Config/Partition খুঁজে না পেলে `grub rescue>` আসতে পারে।

Recovery Media ও `grub-install` প্রয়োজন হতে পারে।

---

# 60. GRUB Reinstall Debian Example

Booted Rescue Environment-এ—

```bash
sudo grub-install /dev/sda
sudo update-grub
```

Device ও BIOS/UEFI Mode 100% Verify করতে হবে।

---

# 61. UEFI GRUB Reinstall

Distribution, Mount Layout ও Package অনুযায়ী Command ভিন্ন।

Blind Command নয়।

---

# 62. Live ISO Recovery

Flow—

1. Live Media Boot
2. Disk Identify
3. Root Partition Mount
4. Bind `/dev`, `/proc`, `/sys`, `/run`
5. chroot
6. Fix
7. Unmount
8. Reboot

Advanced এবং Destructive Risk আছে।

---

# 63. chroot ধারণা

Mounted Linux Root-কে Temporary Root Environment হিসেবে ব্যবহার।

---

# 64. LVM Root

Recovery-তে LVM Activate—

```bash
sudo vgchange -ay
```

---

# 65. Encrypted Root

LUKS Unlock প্রয়োজন—

```bash
sudo cryptsetup open /dev/device cryptroot
```

Authorized Environment-এ।

---

# 66. Boot Service Failure

```bash
systemctl --failed
journalctl -b
```

Service Failure Boot Delay করতে পারে।

---

# 67. Network Wait Delay

`network-online.target` Dependency Boot Slow করতে পারে।

---

# 68. Mount Timeout

Unavailable Network/Disk Mount Boot Delay করে।

fstab-এ `nofail`, `_netdev`, timeout Option বিবেচনা করা যায়।

---

# 69. Emergency Mode কারণ

- Broken fstab
- Root FS Error
- Missing Device
- Critical Mount Failure
- initramfs Issue

---

# 70. Boot Troubleshooting Workflow

```text
Firmware
  ↓
Boot Device
  ↓
GRUB
  ↓
Kernel/initramfs
  ↓
Root File System
  ↓
fstab/Mount
  ↓
systemd Services
  ↓
Login
```

---

# 71. Evidence Before Reboot

যদি System এখনও চলে—

```bash
date
uptime
journalctl -b
systemctl --failed
df -h
lsblk -f
cat /etc/fstab
```

---

# 72. Recovery Change Documentation

- Original Error
- Boot Stage
- Evidence
- Backup
- Change
- Validation
- Reboot Result
- Prevention

---

# 73. Common Error: GRUB Menu নেই

Timeout Hidden হতে পারে।

Firmware Mode ও Config Check করুন।

---

# 74. Common Error: `unknown filesystem`

Wrong Partition, Unsupported FS বা Corruption।

---

# 75. Common Error: Root UUID Not Found

```bash
blkid
lsblk -f
cat /etc/fstab
cat /proc/cmdline
```

---

# 76. Common Error: Dependency Failed for Local File Systems

fstab Entry ও Device Availability Check করুন।

---

# 77. Common Error: Black Screen

- Graphics Driver
- Display Manager
- Kernel Mode Setting
- GUI Target

Text Console `Ctrl+Alt+F3` চেষ্টা করা যায়।

---

# 78. Common Error: Login Loop

Home Permission, Disk Full, Display Manager, Shell Profile Check।

---

# 79. Common Error: Read-only Root

Kernel File System Error-এর কারণে Remount Read-only করতে পারে।

Logs ও Storage Health Check করুন।

---

# 80. Common Error: Boot Slow

```bash
systemd-analyze blame
systemd-analyze critical-chain
```

---

# 81. Recovery Best Practices

- Backup
- Console Access
- Correct Device Verify
- Minimal Change
- Config Syntax Test
- Previous Kernel Keep
- Recovery Media
- Documentation
- Post-recovery Monitoring

---

# 82. Practical Lab 01: Firmware Mode

```bash
test -d /sys/firmware/efi && echo UEFI || echo BIOS
```

---

# 83. Practical Lab 02: Boot Files

```bash
ls -lah /boot
findmnt /boot
findmnt /boot/efi
```

---

# 84. Practical Lab 03: Kernel

```bash
uname -r
cat /proc/cmdline
```

---

# 85. Practical Lab 04: systemd

```bash
ps -p 1 -o pid,comm,args
systemctl get-default
```

---

# 86. Practical Lab 05: Boot Log

```bash
journalctl -b -p warning --no-pager | tail -n 50
```

---

# 87. Practical Lab 06: Boot Time

```bash
systemd-analyze
systemd-analyze blame | head
```

---

# 88. Practical Lab 07: Boot History

```bash
journalctl --list-boots
last -x | head
```

---

# 89. Practical Lab 08: fstab Validation

```bash
cat /etc/fstab
sudo findmnt --verify
```

---

# 90. Practical Lab 09: Storage Check

```bash
lsblk -f
df -h / /boot
```

---

# 91. Practical Lab 10: Recovery Plan

একটি Broken fstab Scenario-এর Recovery Steps লিখুন।

---

# 92. Practice Tasks

1. Linux Boot Flow লিখুন।
2. BIOS ও UEFI তুলনা করুন।
3. GRUB-এর ভূমিকা ব্যাখ্যা করুন।
4. Kernel ও initramfs তুলনা করুন।
5. Default Target দেখুন।
6. Current ও Previous Boot Log দেখুন।
7. Boot Slow Unit খুঁজুন।
8. Broken fstab Recovery লিখুন।
9. Kernel Panic-এর কারণ লিখুন।
10. Boot Recovery Checklist লিখুন।

---

# 93. Module Summary

- Boot Firmware থেকে শুরু হয়ে systemd/Login-এ শেষ হয়
- UEFI EFI System Partition ব্যবহার করে
- GRUB Kernel ও Boot Option Load করে
- Kernel Hardware ও Core Resource Manage করে
- initramfs Root File System Mount-এর আগে প্রয়োজনীয় Environment দেয়
- fstab Error Emergency Mode তৈরি করতে পারে
- `journalctl -b` Boot Log দেখায়
- `systemd-analyze` Boot Performance দেখায়
- Previous Kernel Boot গুরুত্বপূর্ণ Recovery Option
- Recovery Change-এর আগে Backup ও Device Verification জরুরি

---

# 94. Multiple Choice Questions

## MCQ 01

Modern Firmware Standard কোনটি?

A. UEFI  
B. FTP  
C. SMTP  
D. SSH  

**সঠিক উত্তর:** A. UEFI

---

## MCQ 02

Linux Bootloader সাধারণত কোনটি?

A. GRUB  
B. Bash  
C. Cron  
D. UFW  

**সঠিক উত্তর:** A. GRUB

---

## MCQ 03

Current Kernel দেখার Command?

A. `uname -r`  
B. `df -r`  
C. `ps -r`  
D. `grub -r`  

**সঠিক উত্তর:** A. `uname -r`

---

## MCQ 04

Current Boot Log?

A. `journalctl -b`  
B. `journalctl -u`  
C. `journalctl -f only`  
D. `bootctl log`  

**সঠিক উত্তর:** A. `journalctl -b`

---

## MCQ 05

Default Target দেখার Command?

A. `systemctl get-default`  
B. `systemctl showboot`  
C. `target -l`  
D. `grub target`  

**সঠিক উত্তর:** A. `systemctl get-default`

---

## MCQ 06

Minimal Recovery Target কোনটি?

A. emergency.target  
B. graphical.target  
C. printer.target  
D. network.target only  

**সঠিক উত্তর:** A. emergency.target

---

## MCQ 07

fstab Test-এর Command?

A. `mount -a`  
B. `mount -x`  
C. `fstab -t`  
D. `grub -a`  

**সঠিক উত্তর:** A. `mount -a`

---

## MCQ 08

Boot Slow Analysis Tool?

A. `systemd-analyze`  
B. `systemctl speed`  
C. `bootstat only`  
D. `topboot`  

**সঠিক উত্তর:** A. `systemd-analyze`

---

## MCQ 09

Kernel Panic কী?

A. Kernel Critical Failure  
B. User Logout  
C. Package Search  
D. Firewall Rule  

**সঠিক উত্তর:** A. Kernel Critical Failure

---

## MCQ 10

Recovery-এর আগে কী জরুরি?

A. Backup ও Correct Device Verification  
B. সব File Delete  
C. Firewall Disable  
D. Password Share  

**সঠিক উত্তর:** A. Backup ও Correct Device Verification

---

# 95. Interview Questions and Answers

## 1. Linux Boot Process কী?

Firmware Boot Device নির্বাচন করে, GRUB Kernel Load করে, initramfs Root Prepare করে, systemd Service চালায় এবং Login দেয়।

## 2. BIOS ও UEFI-এর পার্থক্য কী?

UEFI Modern, GPT, EFI Partition ও Secure Boot Support করে; BIOS Legacy।

## 3. GRUB কী?

Bootloader যা Kernel ও Boot Option নির্বাচন ও Load করে।

## 4. initramfs কী?

Root File System Mount-এর আগে Driver, LVM, RAID, Encryption ও Early Script-এর Temporary Environment।

## 5. Rescue ও Emergency Mode-এর পার্থক্য কী?

Rescue কিছু Basic Serviceসহ Recovery Environment; Emergency আরও Minimal।

## 6. Broken fstab কীভাবে Fix করবেন?

Emergency Shell, Root RW, Backup, Entry Fix, `mount -a`, `findmnt --verify`, Reboot।

## 7. Kernel Panic-এর কারণ কী হতে পারে?

Missing Root FS, Corrupt initramfs, Driver, Hardware, Kernel Bug বা Wrong Parameter।

## 8. Previous Kernel কেন রাখবেন?

New Kernel Fail করলে Working Kernel দিয়ে Boot ও Recovery করা যায়।

## 9. Boot Slow কীভাবে Analyze করবেন?

`systemd-analyze`, `blame`, `critical-chain`, Journal ও Failed Service Review করব।

## 10. Boot Recovery Security কেন গুরুত্বপূর্ণ?

Console/Bootloader Access দিয়ে Password Reset বা System Modify সম্ভব; Physical Security ও Encryption প্রয়োজন।

---

# ✅ Module Completion Checklist

- [ ] Boot Flow বুঝি
- [ ] BIOS/UEFI পার্থক্য জানি
- [ ] GRUB-এর ভূমিকা বুঝি
- [ ] Kernel ও initramfs বুঝি
- [ ] Target ও PID 1 বুঝি
- [ ] Boot Log দেখতে পারি
- [ ] Boot Performance Analyze করতে পারি
- [ ] Broken fstab Recovery জানি
- [ ] Common Boot Error Troubleshoot করতে পারি
- [ ] Recovery Security বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 28: Linux Basic Capstone Project

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../26_module/26_module.md) | [Next Module ⏩](../28_module/28_module.md)

</div>
