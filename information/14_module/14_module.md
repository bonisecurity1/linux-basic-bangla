# Module 14: Linux Package Management

<div align="center">

## 📦 Linux Package Management

### APT, DPKG, DNF, YUM, RPM, Repository, Update, Install, Remove ও Package Troubleshooting

**Course:** Linux Basic  
**Module:** 14  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux-এ Software সাধারণত Package Manager দিয়ে Install, Update ও Remove করা হয়। Package Manager Dependency, Repository, Version এবং Security Update Manage করে।

এই মডিউলে আমরা শিখব—

- Package ও Repository
- Dependency
- Debian Package System
- APT ও DPKG
- RHEL Package System
- DNF, YUM ও RPM
- Package Search, Install, Update, Remove
- Package Information ও File Ownership
- Repository Configuration
- Cache
- Broken Package Troubleshooting
- Safe Production Update Practice

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- Package Manager ও Repository বুঝতে পারবেন
- APT/DPKG এবং DNF/RPM ব্যবহার করতে পারবেন
- Software Search, Install, Update ও Remove করতে পারবেন
- Package File ও Installed File সম্পর্ক বুঝতে পারবেন
- Broken Dependency Troubleshoot করতে পারবেন
- Safe Update Workflow অনুসরণ করতে পারবেন

---

# 1. Package কী?

Package হলো Software, Metadata, Dependency ও Installation Instruction-এর Bundle।

উদাহরণ—

```text
nginx
curl
vim
openssh-server
```

---

# 2. Package Manager কী?

Package Manager—

- Package Search করে
- Download করে
- Dependency Resolve করে
- Install করে
- Update করে
- Remove করে
- Package Database রাখে

---

# 3. Repository কী?

Repository হলো Trusted Package Collection।

Repository-তে থাকে—

- Package File
- Version
- Metadata
- Dependency
- Signature

---

# 4. Dependency কী?

একটি Software চালাতে অন্য Library বা Package প্রয়োজন হলে সেটি Dependency।

Package Manager স্বয়ংক্রিয়ভাবে Dependency Install করতে পারে।

---

# 5. Package Family

| Distribution | Package Format | High-level Tool | Low-level Tool |
|---|---|---|---|
| Debian/Ubuntu | `.deb` | APT | dpkg |
| RHEL/Fedora/Rocky | `.rpm` | DNF/YUM | rpm |
| Arch | package archive | pacman | pacman |
| openSUSE | `.rpm` | zypper | rpm |
| Alpine | `.apk` | apk | apk |

---

# 6. Distribution শনাক্ত করুন

```bash
cat /etc/os-release
```

Package Manager—

```bash
command -v apt
command -v dnf
command -v yum
command -v pacman
```

---

# 7. APT কী?

APT-এর পূর্ণরূপ—

> Advanced Package Tool

Debian, Ubuntu ও তাদের Derivative-এ ব্যবহৃত হয়।

---

# 8. Package Index Update

```bash
sudo apt update
```

এটি Package Install করে না; Repository Metadata Refresh করে।

---

# 9. Installed Package Upgrade

```bash
sudo apt upgrade
```

---

# 10. Full Upgrade

```bash
sudo apt full-upgrade
```

Dependency পরিবর্তন ও Package Remove করতে পারে।

Production-এ Impact Review জরুরি।

---

# 11. Package Search

```bash
apt search nginx
```

---

# 12. Package Information

```bash
apt show nginx
```

---

# 13. Package Install

```bash
sudo apt install nginx
```

একাধিক—

```bash
sudo apt install curl wget git
```

---

# 14. নির্দিষ্ট Version

```bash
sudo apt install package=version
```

Available Version—

```bash
apt-cache policy package
```

---

# 15. Package Remove

```bash
sudo apt remove nginx
```

Configuration কিছু থাকতে পারে।

---

# 16. Purge

```bash
sudo apt purge nginx
```

Package-এর System Configuration-ও Remove করতে পারে।

User Data সবসময় Remove নাও হতে পারে।

---

# 17. Auto Remove

```bash
sudo apt autoremove
```

Unused Dependency Remove করে।

List Review না করে Production-এ Confirm করবেন না।

---

# 18. Package List

Installed—

```bash
apt list --installed
```

Upgradeable—

```bash
apt list --upgradable
```

---

# 19. Package Status

```bash
dpkg -l nginx
```

---

# 20. DPKG কী?

`.deb` Package-এর Low-level Tool।

Install Local File—

```bash
sudo dpkg -i package.deb
```

Dependency Resolve নাও করতে পারে।

---

# 21. Local DEB Install Preferred

```bash
sudo apt install ./package.deb
```

APT Dependency Resolve করতে পারে।

---

# 22. DPKG Package List

```bash
dpkg -l
```

---

# 23. Package-এর File List

```bash
dpkg -L nginx
```

---

# 24. কোন Package File Install করেছে

```bash
dpkg -S /usr/bin/curl
```

---

# 25. Broken Dependency Fix

```bash
sudo apt --fix-broken install
```

---

# 26. Reconfigure Package

```bash
sudo dpkg-reconfigure package
```

---

# 27. APT Cache

```bash
sudo apt clean
```

সব Downloaded Package Cache Remove।

```bash
sudo apt autoclean
```

পুরোনো Cache Remove করতে পারে।

---

# 28. APT Repository File

প্রধান Location—

```text
/etc/apt/sources.list
/etc/apt/sources.list.d/
```

---

# 29. Repository Review

```bash
grep -Rhv '^[[:space:]]*#' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

---

# 30. Repository Security

শুধু Trusted Repository ব্যবহার করুন।

Risk—

- Malicious Package
- Supply-chain Attack
- Unsupported Version
- Signature Failure

---

# 31. Package Signature

Package Manager Repository Signature Verify করে।

Signature Error উপেক্ষা করে Install করা উচিত নয়।

---

# 32. DNF কী?

Fedora, RHEL, Rocky Linux, AlmaLinux-এ ব্যবহৃত High-level Package Manager।

---

# 33. DNF Metadata Refresh

```bash
sudo dnf makecache
```

---

# 34. DNF Check Update

```bash
dnf check-update
```

Exit Code বিশেষ হতে পারে; Update available হলে Non-zero Return করতে পারে।

---

# 35. DNF Upgrade

```bash
sudo dnf upgrade
```

---

# 36. DNF Search

```bash
dnf search nginx
```

---

# 37. DNF Info

```bash
dnf info nginx
```

---

# 38. DNF Install

```bash
sudo dnf install nginx
```

---

# 39. DNF Remove

```bash
sudo dnf remove nginx
```

---

# 40. DNF Autoremove

```bash
sudo dnf autoremove
```

Review জরুরি।

---

# 41. Installed Package

```bash
dnf list installed
```

---

# 42. Package Provides

```bash
dnf provides /usr/bin/curl
```

---

# 43. RPM কী?

`.rpm` Package-এর Low-level Tool।

Install—

```bash
sudo rpm -ivh package.rpm
```

Upgrade—

```bash
sudo rpm -Uvh package.rpm
```

High-level Dependency Management-এর জন্য DNF ভালো।

---

# 44. RPM Query

```bash
rpm -q nginx
```

সব Installed—

```bash
rpm -qa
```

---

# 45. RPM File List

```bash
rpm -ql nginx
```

---

# 46. File Owner Package

```bash
rpm -qf /usr/bin/curl
```

---

# 47. Verify Package

```bash
rpm -V nginx
```

Package-managed File Change Review করতে পারে।

---

# 48. YUM

পুরোনো RHEL-based System-এ YUM ব্যবহৃত হয়।

অনেক Modern System-এ `yum` DNF-এর Compatibility Wrapper।

---

# 49. Package Group

DNF—

```bash
dnf group list
sudo dnf group install "Development Tools"
```

APT-এ Meta-package বা `tasksel` ব্যবহার হতে পারে।

---

# 50. Snap

```bash
snap list
sudo snap install package
sudo snap remove package
```

---

# 51. Flatpak

```bash
flatpak list
flatpak search app
flatpak install remote app-id
flatpak uninstall app-id
```

Desktop Application-এর জন্য বেশি ব্যবহৃত।

---

# 52. Package Version

APT—

```bash
apt-cache policy nginx
```

RPM—

```bash
rpm -q nginx
```

DNF—

```bash
dnf info installed nginx
```

---

# 53. Service Install-এর পর

Package Install মানেই Service Running—এমন নয়।

Check—

```bash
systemctl status service
```

Enable—

```bash
sudo systemctl enable --now service
```

Service Management পরের Module-এ বিস্তারিত।

---

# 54. Update ও Upgrade পার্থক্য

APT Context—

- `apt update` = Metadata Refresh
- `apt upgrade` = Installed Package Upgrade

---

# 55. Security Update

Distribution-specific Tool/Repository ব্যবহৃত হয়।

Production-এ Security Update দ্রুত হলেও Change Management প্রয়োজন।

---

# 56. Kernel Update

Kernel Update-এর পর Reboot প্রয়োজন হতে পারে।

Current Kernel—

```bash
uname -r
```

---

# 57. Reboot Required Ubuntu

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required
```

---

# 58. Package Pin/Hold

APT Hold—

```bash
sudo apt-mark hold package
```

Unhold—

```bash
sudo apt-mark unhold package
```

List—

```bash
apt-mark showhold
```

---

# 59. DNF Version Lock

Plugin প্রয়োজন হতে পারে।

```bash
sudo dnf versionlock add package
```

Environment অনুযায়ী Support যাচাই করুন।

---

# 60. Package Downgrade

APT—

```bash
sudo apt install package=older-version
```

DNF—

```bash
sudo dnf downgrade package
```

Dependency ও Data Compatibility Review জরুরি।

---

# 61. Package Configuration Backup

Upgrade-এর আগে—

```bash
sudo cp -a /etc/service "/etc/service.backup-$(date +%Y%m%d-%H%M%S)"
```

---

# 62. Dry Run APT

```bash
apt-get -s upgrade
```

Simulation Result Review করুন।

---

# 63. DNF Transaction Review

DNF Confirmation-এর আগে Install/Remove List দেখায়।

History—

```bash
dnf history
```

---

# 64. DNF History Info

```bash
dnf history info ID
```

Undo Support থাকলেও সব Transaction নিরাপদে Rollback নাও হতে পারে।

---

# 65. APT History Log

```text
/var/log/apt/history.log
/var/log/dpkg.log
```

---

# 66. DNF Log

```text
/var/log/dnf.log
```

---

# 67. Package Lock Error

APT Error—

```text
Could not get lock
```

কারণ অন্য Package Manager চলছে।

Check—

```bash
ps aux | grep -E 'apt|dpkg'
```

Random Lock File Delete করবেন না।

---

# 68. Interrupted DPKG

```bash
sudo dpkg --configure -a
```

তারপর—

```bash
sudo apt --fix-broken install
```

---

# 69. Repository 404

সম্ভাব্য কারণ—

- EOL Distribution
- Wrong Repository
- Mirror সমস্যা
- Version Codename ভুল

---

# 70. GPG Signature Error

System Time, Key, Repository Authenticity ও Network Check করুন।

Bypass করবেন না।

---

# 71. Package Not Found

```bash
apt search package
dnf search package
```

Repository Enabled কি না দেখুন।

---

# 72. Architecture Mismatch

```bash
dpkg --print-architecture
uname -m
```

RPM—

```bash
rpm --eval '%{_arch}'
```

---

# 73. Disk Space Check

```bash
df -h
df -i
```

Package Install-এর আগে `/`, `/var`, `/boot` Space গুরুত্বপূর্ণ।

---

# 74. `/boot` Full

পুরোনো Kernel Package জমলে Update Fail হতে পারে।

Manually File Delete নয়; Package Manager দিয়ে Remove করুন।

---

# 75. Production Update Workflow

1. Asset ও Version Inventory
2. Security/Change Review
3. Backup/Snapshot
4. Dependency Review
5. Maintenance Window
6. Update
7. Reboot, যদি প্রয়োজন
8. Service Test
9. Log Review
10. Rollback Plan

---

# 76. Unattended Upgrade

Automatic Security Update সুবিধাজনক, কিন্তু Production Policy ও Testing প্রয়োজন।

---

# 77. Package Source Trust

Unknown `.deb`, `.rpm`, Script Installer বা `curl | bash` এড়িয়ে চলুন।

---

# 78. Source Build

Source থেকে Install করলে Package Manager Tracking কমে যেতে পারে।

Prefer—

- Distribution Repository
- Official Vendor Repository
- Proper Package

---

# 79. Practical Lab 01: OS ও Package Manager

```bash
cat /etc/os-release
command -v apt
command -v dnf
```

---

# 80. Practical Lab 02: Search

APT—

```bash
apt search tree
apt show tree
```

DNF—

```bash
dnf search tree
dnf info tree
```

---

# 81. Practical Lab 03: Install

নিজের Distribution অনুযায়ী—

```bash
sudo apt install tree
```

অথবা—

```bash
sudo dnf install tree
```

---

# 82. Practical Lab 04: Verify

```bash
tree --version
command -v tree
```

---

# 83. Practical Lab 05: Package Files

APT—

```bash
dpkg -L tree | head
```

RPM—

```bash
rpm -ql tree | head
```

---

# 84. Practical Lab 06: File Owner Package

```bash
command -v tree
```

APT—

```bash
dpkg -S "$(command -v tree)"
```

RPM—

```bash
rpm -qf "$(command -v tree)"
```

---

# 85. Practical Lab 07: Upgrade Preview

APT—

```bash
apt list --upgradable
apt-get -s upgrade
```

DNF—

```bash
dnf check-update
```

---

# 86. Practical Lab 08: History

APT—

```bash
tail -n 20 /var/log/apt/history.log
```

DNF—

```bash
dnf history
```

---

# 87. Practical Lab 09: Remove

```bash
sudo apt remove tree
```

অথবা—

```bash
sudo dnf remove tree
```

---

# 88. Practical Lab 10: Cache Review

APT—

```bash
du -sh /var/cache/apt/archives 2>/dev/null
```

DNF—

```bash
du -sh /var/cache/dnf 2>/dev/null
```

---

# 89. Practice Tasks

1. Package, Repository ও Dependency ব্যাখ্যা করুন।
2. APT ও DPKG তুলনা করুন।
3. DNF ও RPM তুলনা করুন।
4. Package Search ও Info দেখুন।
5. Package Install ও Verify করুন।
6. Package File List দেখুন।
7. কোন Package একটি Binary দিয়েছে তা বের করুন।
8. Upgrade Preview করুন।
9. Package History দেখুন।
10. Production Update Checklist লিখুন।

---

# 90. Module Summary

- Package Manager Software Lifecycle Manage করে
- Repository Trusted Package Source
- APT/DPKG Debian Family-তে ব্যবহৃত
- DNF/RPM RHEL Family-তে ব্যবহৃত
- High-level Tool Dependency Resolve করে
- `apt update` Metadata Refresh করে
- `apt upgrade` Package Upgrade করে
- `apt remove` ও `purge` আলাদা
- `dnf history` Transaction Review করে
- Unknown Repository ও Signature Bypass ঝুঁকিপূর্ণ
- Package Lock File Random Delete করা উচিত নয়
- Production Update-এর আগে Backup, Preview ও Maintenance Window জরুরি

---

# 91. Multiple Choice Questions

## MCQ 01
Debian Package Extension কোনটি?  
A. `.deb`  B. `.rpm`  C. `.apk`  D. `.exe`  
**সঠিক উত্তর:** A. `.deb`

## MCQ 02
APT Metadata Refresh Command কোনটি?  
A. `apt update`  B. `apt install`  C. `apt remove`  D. `apt clean`  
**সঠিক উত্তর:** A. `apt update`

## MCQ 03
Local DEB Dependencyসহ Install-এর ভালো Command?  
A. `apt install ./file.deb`  B. `cat file.deb`  C. `rpm -i`  D. `chmod file.deb`  
**সঠিক উত্তর:** A. `apt install ./file.deb`

## MCQ 04
RHEL Family High-level Package Manager কোনটি?  
A. DNF  B. APT  C. pacman  D. apk  
**সঠিক উত্তর:** A. DNF

## MCQ 05
RPM Package Query Command?  
A. `rpm -q package`  B. `rpm -d package`  C. `rpm -c package`  D. `rpm -x package`  
**সঠিক উত্তর:** A. `rpm -q package`

## MCQ 06
APT Package ও Configuration Remove করতে?  
A. `apt purge`  B. `apt show`  C. `apt search`  D. `apt list`  
**সঠিক উত্তর:** A. `apt purge`

## MCQ 07
Unused Dependency Remove?  
A. `apt autoremove`  B. `apt update`  C. `apt policy`  D. `apt mark`  
**সঠিক উত্তর:** A. `apt autoremove`

## MCQ 08
Package Lock Error হলে কী করবেন?  
A. Running Package Process Check  B. Lock File Random Delete  C. Reboot Force  D. Disk Format  
**সঠিক উত্তর:** A. Running Package Process Check

## MCQ 09
Package Signature Error হলে?  
A. Repository ও Key Verify  B. Signature Disable  C. Root Delete  D. Firewall বন্ধ  
**সঠিক উত্তর:** A. Repository ও Key Verify

## MCQ 10
Production Update-এর আগে কী জরুরি?  
A. Backup ও Impact Review  B. Password Share  C. Logs Delete  D. SELinux Disable  
**সঠিক উত্তর:** A. Backup ও Impact Review

---

# 92. Interview Questions and Answers

## 1. Package Manager কী?
Software Search, Dependency Resolve, Install, Update, Remove ও Package Database পরিচালনা করে।

## 2. Repository কী?
Signed Package ও Metadata-এর Trusted Source।

## 3. APT ও DPKG-এর পার্থক্য কী?
APT High-level Dependency-aware Tool; DPKG Low-level `.deb` Package Tool।

## 4. DNF ও RPM-এর পার্থক্য কী?
DNF Repository ও Dependency Manage করে; RPM Local Package Query/Install-এর Low-level Tool।

## 5. `apt update` ও `apt upgrade`-এর পার্থক্য কী?
প্রথমটি Package Index Refresh করে, দ্বিতীয়টি Installed Package Upgrade করে।

## 6. Remove ও Purge-এর পার্থক্য কী?
Remove Package সরায় কিন্তু কিছু System Config রাখতে পারে; Purge Config-ও Remove করে।

## 7. Broken Package কীভাবে Fix করবেন?
`dpkg --configure -a`, `apt --fix-broken install`, Repository ও Disk Space Review।

## 8. Package File কোন Package দিয়েছে কীভাবে জানবেন?
Debian-এ `dpkg -S path`, RPM-এ `rpm -qf path`।

## 9. Package Hold কেন ব্যবহার হয়?
নির্দিষ্ট Version Upgrade ঠেকাতে, Compatibility বা Change Control-এর জন্য।

## 10. Production Update Best Practice কী?
Inventory, Backup, Preview, Maintenance Window, Update, Reboot, Service Test, Log Review ও Rollback।

---

# ✅ Module Completion Checklist

- [ ] Package ও Repository বুঝি
- [ ] APT/DPKG ব্যবহার করতে পারি
- [ ] DNF/RPM-এর Basic জানি
- [ ] Search, Install, Remove করতে পারি
- [ ] Package File List দেখতে পারি
- [ ] Upgrade Preview করতে পারি
- [ ] Broken Dependency Troubleshoot করতে পারি
- [ ] Signature ও Repository Risk বুঝি
- [ ] Production Update Workflow জানি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 15: Process Management

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../13_module/13_module.md) | [Next Module ⏩](../15_module/15_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../13_module/13_module.md) | [Next Module ⏩](../15_module/15_module.md)

</div>
