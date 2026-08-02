# Module 06: Linux File System

<div align="center">

## 📂 Linux File System Structure

### Root Directory, গুরুত্বপূর্ণ Directory, File Type, Path, Mount Point ও “Everything is a File”

**Course:** Linux Basic  
**Module:** 06  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux System বুঝতে হলে Linux File System সম্পর্কে পরিষ্কার ধারণা থাকা প্রয়োজন। Windows-এ সাধারণত `C:`, `D:` বা অন্য Drive Letter দেখা যায়। Linux-এ সব File, Directory, Disk, Device এবং Mounted Storage একটি Single Directory Tree-এর নিচে সাজানো থাকে।

এই Directory Tree-এর সবচেয়ে উপরের অংশ হলো—

```text
/
```

এটিকে **Root Directory** বলা হয়।

এই মডিউলে আমরা শিখব—

- Linux File System কী
- Root Directory `/`
- File System Hierarchy
- `/home`, `/root`, `/etc`, `/var`, `/tmp`
- `/usr`, `/bin`, `/sbin`, `/boot`
- `/dev`, `/proc`, `/sys`, `/run`, `/opt`, `/mnt`, `/media`
- Absolute Path ও Relative Path
- Hidden File
- Linux File Type
- Mount Point
- File System Type
- Inode
- Symbolic Link ও Hard Link-এর প্রাথমিক ধারণা
- “Everything is a File” Philosophy
- গুরুত্বপূর্ণ Security ও Troubleshooting Practice

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Linux File System ব্যাখ্যা করতে পারবেন
- Root Directory ও Root User-এর পার্থক্য বুঝতে পারবেন
- গুরুত্বপূর্ণ Linux Directory-এর কাজ বলতে পারবেন
- Absolute ও Relative Path ব্যবহার করতে পারবেন
- Hidden File শনাক্ত করতে পারবেন
- File Type দেখতে পারবেন
- Device File ও Virtual File System বুঝতে পারবেন
- Mount Point-এর ধারণা বুঝতে পারবেন
- `/proc`, `/sys` ও `/dev`-এর ভূমিকা বুঝতে পারবেন
- Symbolic Link ও Hard Link-এর Basic পার্থক্য বুঝতে পারবেন
- File System সম্পর্কিত সাধারণ সমস্যা Troubleshoot করতে পারবেন

---

# 1. File System কী?

File System হলো Storage Device-এ File এবং Directory কীভাবে সংরক্ষণ, সংগঠিত, খুঁজে বের এবং পরিচালনা করা হবে তার নিয়ম ও কাঠামো।

সহজভাবে—

> File System হলো Disk-এর ভিতরে Data সাজিয়ে রাখার পদ্ধতি।

File System পরিচালনা করে—

- File Name
- Directory Structure
- File Size
- Owner
- Permission
- Creation/Modification Time
- Data Location
- Free Space
- File Type
- Metadata

---

# 2. Linux File System কেন গুরুত্বপূর্ণ?

Linux-এ Configuration, User Data, Log, Software, Device Information এবং Running Process সম্পর্কিত তথ্য নির্দিষ্ট Directory-তে থাকে।

System Administrator-এর জন্য File System জানা জরুরি, কারণ—

- Configuration File খুঁজতে হয়
- Log Analysis করতে হয়
- Disk Usage দেখতে হয়
- Permission Manage করতে হয়
- Backup নিতে হয়
- Storage Mount করতে হয়
- Service Troubleshoot করতে হয়
- Security Investigation করতে হয়

---

# 3. Linux Directory Tree

Linux File System একটি Tree Structure অনুসরণ করে।

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

সব Directory Root Directory `/` থেকে শুরু হয়।

---

# 4. Root Directory `/`

Root Directory Linux File System-এর সর্বোচ্চ Directory।

```text
/
```

সব File, Directory, Disk এবং Mounted Storage এই Tree-এর কোনো না কোনো স্থানে থাকে।

## Root Directory List দেখুন

```bash
ls /
```

Detailed View—

```bash
ls -lah /
```

---

# 5. Root Directory এবং Root User

এই দুইটি এক নয়।

## Root Directory

```text
/
```

Linux File System-এর সর্বোচ্চ Directory।

## Root User

```text
root
```

Linux-এর সর্বোচ্চ Privileged User।

## Root User-এর Home Directory

```text
/root
```

---

# 6. File System Hierarchy Standard

Linux-এর Directory Structure সাধারণভাবে **Filesystem Hierarchy Standard**, সংক্ষেপে **FHS**, অনুসরণ করে।

FHS নির্ধারণ করে—

- কোন Directory-তে কী ধরনের File থাকবে
- Configuration কোথায় থাকবে
- Program কোথায় থাকবে
- Log কোথায় থাকবে
- User Data কোথায় থাকবে

সব Distribution সম্পূর্ণ একইভাবে FHS অনুসরণ নাও করতে পারে, তবে মূল Structure প্রায় একই।

---

# 7. `/home` Directory

সাধারণ User-এর Personal File ও Configuration `/home` Directory-তে থাকে।

উদাহরণ—

```text
/home/boni
/home/student
/home/admin
```

প্রতিটি User-এর Home Directory আলাদা।

## Home Directory-তে সাধারণ Folder

```text
Desktop
Documents
Downloads
Music
Pictures
Public
Templates
Videos
```

## Current User-এর Home

```bash
echo "$HOME"
```

## Home Directory-তে যান

```bash
cd ~
```

অথবা—

```bash
cd
```

---

# 8. `/root` Directory

`/root` হলো Root User-এর Home Directory।

```text
/root
```

সাধারণ User সাধারণত Permission ছাড়া `/root` Access করতে পারে না।

## Check

```bash
ls -ld /root
```

> `/root` এবং `/` এক নয়।

---

# 9. `/etc` Directory

`/etc` Directory-তে System-wide Configuration File থাকে।

উদাহরণ—

```text
/etc/passwd
/etc/group
/etc/hosts
/etc/hostname
/etc/fstab
/etc/ssh/
/etc/systemd/
```

## `/etc`-এর গুরুত্বপূর্ণ ব্যবহার

- User Configuration
- Network Configuration
- Service Configuration
- Boot Configuration
- Package Repository Configuration
- Security Policy
- Hostname ও Host Mapping

## Example

```bash
cat /etc/os-release
```

---

# 10. `/var` Directory

`/var` অর্থ Variable Data।

System চলার সময় যেসব Data পরিবর্তিত হয়, সেগুলো `/var`-এ থাকে।

উদাহরণ—

- Log
- Cache
- Queue
- Spool
- Database Data
- Web Content-এর কিছু অংশ
- Package State

## গুরুত্বপূর্ণ Subdirectory

```text
/var/log
/var/cache
/var/lib
/var/spool
/var/tmp
/var/www
```

---

# 11. `/var/log`

System ও Application Log সাধারণত এখানে থাকে।

```text
/var/log
```

উদাহরণ—

```text
/var/log/syslog
/var/log/messages
/var/log/auth.log
/var/log/secure
/var/log/nginx/
/var/log/apache2/
```

Distribution অনুযায়ী Log File-এর নাম ভিন্ন হতে পারে।

## দেখুন

```bash
ls -lah /var/log
```

---

# 12. `/var/lib`

Application-এর Persistent State Data থাকে।

উদাহরণ—

```text
/var/lib/mysql
/var/lib/postgresql
/var/lib/docker
/var/lib/dpkg
```

> `/var/lib` থেকে File Delete করার আগে Service ও Application Structure বুঝতে হবে।

---

# 13. `/var/cache`

Application Cache File থাকে।

Cache Delete করলে Application পুনরায় তৈরি করতে পারে, কিন্তু না বুঝে সব Cache Remove করা উচিত নয়।

```bash
du -sh /var/cache
```

---

# 14. `/var/spool`

Queue ও অপেক্ষমাণ কাজ থাকে।

উদাহরণ—

- Mail Queue
- Print Job
- Cron-related Data

---

# 15. `/tmp` Directory

Temporary File-এর জন্য ব্যবহৃত হয়।

```text
/tmp
```

অনেক System Reboot-এর সময় `/tmp` পরিষ্কার করতে পারে।

## বৈশিষ্ট্য

- সকল User ব্যবহার করতে পারে
- Temporary Data
- Application Runtime File
- Shared Location

## Permission দেখুন

```bash
ls -ld /tmp
```

সাধারণত Permission-এর শেষে Sticky Bit দেখা যায়—

```text
drwxrwxrwt
```

---

# 16. Sticky Bit কী?

Shared Directory-তে Sticky Bit থাকলে User অন্য User-এর File সাধারণত Delete করতে পারে না, যদিও Directory Writable।

`/tmp`-এ এটি গুরুত্বপূর্ণ।

Symbol—

```text
t
```

Numeric Value—

```text
1000
```

---

# 17. `/usr` Directory

`/usr`-এ User-space Program, Library, Documentation এবং Shared Data থাকে।

গুরুত্বপূর্ণ Subdirectory—

```text
/usr/bin
/usr/sbin
/usr/lib
/usr/share
/usr/local
```

---

# 18. `/usr/bin`

বেশিরভাগ সাধারণ User Command এখানে থাকে।

উদাহরণ—

```text
/usr/bin/ls
/usr/bin/date
/usr/bin/python3
/usr/bin/git
```

Command Path—

```bash
command -v ls
```

---

# 19. `/usr/sbin`

System Administration Command সাধারণত এখানে থাকে।

উদাহরণ—

```text
/usr/sbin/useradd
/usr/sbin/sshd
```

কিছু Command Normal User-এর PATH-এ নাও থাকতে পারে।

---

# 20. `/usr/lib`

Application ও System Library থাকে।

Architecture অনুযায়ী Directory Name ভিন্ন হতে পারে।

উদাহরণ—

```text
/usr/lib
/usr/lib64
/usr/lib/x86_64-linux-gnu
```

---

# 21. `/usr/share`

Architecture-independent Shared Data থাকে।

উদাহরণ—

- Documentation
- Icon
- Locale
- Manual Page
- Application Data

```text
/usr/share/doc
/usr/share/man
/usr/share/icons
```

---

# 22. `/usr/local`

Local Administrator বা Manually Installed Software-এর জন্য।

```text
/usr/local/bin
/usr/local/sbin
/usr/local/lib
```

Distribution Package Manager-এর File থেকে Local Software আলাদা রাখতে এটি ব্যবহার করা হয়।

---

# 23. `/bin` Directory

Essential User Command থাকে।

উদাহরণ—

```text
/bin/sh
/bin/bash
/bin/cp
/bin/mv
```

বর্তমান অনেক Distribution-এ `/bin` একটি Symbolic Link হতে পারে—

```text
/bin -> usr/bin
```

Check—

```bash
ls -ld /bin
```

---

# 24. `/sbin` Directory

Essential System Administration Command থাকে।

উদাহরণ—

```text
/sbin/fsck
/sbin/reboot
/sbin/ip
```

বর্তমান Distribution-এ `/sbin` `/usr/sbin`-এর Link হতে পারে।

---

# 25. `/boot` Directory

Boot Process-এর প্রয়োজনীয় File থাকে।

উদাহরণ—

- Linux Kernel
- initramfs
- Bootloader File
- GRUB Configuration

```text
/boot
/boot/grub
/boot/efi
```

## দেখুন

```bash
ls -lah /boot
```

> `/boot` থেকে File Manual Delete করলে System Boot নাও করতে পারে।

---

# 26. `/boot/efi`

UEFI System-এর EFI System Partition সাধারণত এখানে Mount হয়।

```text
/boot/efi
```

EFI Bootloader File এখানে থাকে।

Check—

```bash
findmnt /boot/efi
```

---

# 27. `/dev` Directory

`/dev`-এ Device File থাকে।

Linux Hardware ও Virtual Device-কে File-এর মতো Represent করে।

উদাহরণ—

```text
/dev/sda
/dev/nvme0n1
/dev/tty
/dev/null
/dev/random
/dev/zero
```

---

# 28. Disk Device File

SATA/SCSI Disk—

```text
/dev/sda
/dev/sdb
```

Partition—

```text
/dev/sda1
/dev/sda2
```

NVMe Disk—

```text
/dev/nvme0n1
```

Partition—

```text
/dev/nvme0n1p1
```

---

# 29. `/dev/null`

`/dev/null`-এ পাঠানো Data ফেলে দেওয়া হয়।

এটিকে অনেক সময়—

> Black Hole

বলা হয়।

উদাহরণ—

```bash
command > /dev/null
```

Output Screen-এ দেখাবে না।

---

# 30. `/dev/zero`

অসীম Zero Byte সরবরাহ করে।

Testing ও File Creation-এ ব্যবহার হতে পারে।

```bash
head -c 1M /dev/zero > zero-file.bin
```

---

# 31. `/dev/random` ও `/dev/urandom`

Random Data তৈরি করে।

```text
/dev/random
/dev/urandom
```

Security-sensitive কাজের জন্য Application ও Operating System-এর Recommended Cryptographic API ব্যবহার করা উচিত।

---

# 32. `/proc` Directory

`/proc` একটি Virtual File System।

এটি Physical Disk-এর সাধারণ File নয়। Kernel Running Process ও System Information এখানে File-এর মতো দেখায়।

উদাহরণ—

```text
/proc/cpuinfo
/proc/meminfo
/proc/uptime
/proc/version
```

---

# 33. CPU Information

```bash
cat /proc/cpuinfo
```

সংক্ষিপ্তভাবে—

```bash
lscpu
```

---

# 34. Memory Information

```bash
cat /proc/meminfo
```

সহজ Output—

```bash
free -h
```

---

# 35. Process Directory

প্রতিটি Running Process-এর জন্য `/proc`-এ PID Name-এর Directory থাকে।

উদাহরণ—

```text
/proc/1
/proc/1000
```

Current Shell PID—

```bash
echo $$
```

Current Shell Process Directory—

```bash
ls /proc/$$
```

---

# 36. `/sys` Directory

`/sys`-ও একটি Virtual File System।

এটি Kernel Device, Driver, Bus এবং Hardware সম্পর্কিত Structured Information দেয়।

উদাহরণ—

```text
/sys/class
/sys/block
/sys/devices
/sys/bus
```

---

# 37. `/proc` ও `/sys`-এর পার্থক্য

| বিষয় | `/proc` | `/sys` |
|---|---|---|
| প্রধান তথ্য | Process ও Kernel State | Device ও Driver Model |
| ধরন | Virtual File System | Virtual File System |
| Process PID | আছে | নেই |
| Hardware Structure | সীমিত | Structured |
| Example | `/proc/meminfo` | `/sys/class/net` |

---

# 38. `/run` Directory

Boot-এর পর Runtime Data থাকে।

উদাহরণ—

- PID File
- Socket
- Lock
- Runtime State
- User Session Data

```text
/run
/run/user
/run/lock
```

এটি সাধারণত Temporary File System এবং Reboot-এর পর পুনরায় তৈরি হয়।

---

# 39. `/opt` Directory

Optional বা Third-party Software Install করার জন্য ব্যবহৃত হয়।

উদাহরণ—

```text
/opt/application
/opt/vendor-product
```

Commercial বা Self-contained Software এখানে থাকতে পারে।

---

# 40. `/mnt` Directory

Temporary Manual Mount-এর জন্য ব্যবহৃত হয়।

উদাহরণ—

```bash
sudo mount /dev/sdb1 /mnt
```

Professional Environment-এ প্রয়োজন অনুযায়ী Custom Mount Point তৈরি করা যায়।

---

# 41. `/media` Directory

Removable Media Automatic Mount-এর জন্য ব্যবহৃত হয়।

উদাহরণ—

```text
/media/boni/USB_DRIVE
```

Desktop Environment USB Drive এখানে Mount করতে পারে।

---

# 42. `/srv` Directory

Service দ্বারা প্রদান করা Data রাখার জন্য।

উদাহরণ—

- FTP Data
- Web Service Data
- Repository Data

সব Distribution বা Organization এটি একইভাবে ব্যবহার করে না।

---

# 43. `/lost+found`

কিছু Linux File System-এর Root-এ `lost+found` Directory থাকে।

File System Check-এর সময় Recover হওয়া File Fragment এখানে রাখা হতে পারে।

এটি Manual File Storage-এর জন্য নয়।

---

# 44. Absolute Path

Root Directory `/` থেকে শুরু হওয়া Full Path হলো Absolute Path।

উদাহরণ—

```text
/home/boni/Documents/notes.txt
```

এটি Current Directory পরিবর্তন হলেও একই Location নির্দেশ করে।

---

# 45. Relative Path

Current Directory-এর তুলনায় Path লেখা হলে Relative Path।

ধরুন Current Directory—

```text
/home/boni
```

Relative Path—

```text
Documents/notes.txt
```

---

# 46. Absolute ও Relative Path তুলনা

| বিষয় | Absolute Path | Relative Path |
|---|---|---|
| শুরু | `/` | সাধারণত `/` নয় |
| নির্ভরতা | Current Directory-এর ওপর নয় | Current Directory-এর ওপর |
| উদাহরণ | `/etc/hosts` | `Documents/file.txt` |
| Script | Predictable | Context-dependent |
| দৈনন্দিন কাজ | দীর্ঘ হতে পারে | সংক্ষিপ্ত |

---

# 47. Current Directory `.`

Single Dot—

```text
.
```

Current Directory বোঝায়।

উদাহরণ—

```bash
ls .
```

Current Directory-এর Script—

```bash
./script.sh
```

---

# 48. Parent Directory `..`

Double Dot—

```text
..
```

Parent Directory বোঝায়।

উদাহরণ—

```bash
cd ..
```

দুই Level উপরে—

```bash
cd ../..
```

---

# 49. Home Directory `~`

Tilde—

```text
~
```

Current User-এর Home Directory বোঝায়।

উদাহরণ—

```bash
cd ~
ls ~/Documents
```

অন্য User-এর Home—

```bash
ls ~username
```

Permission থাকলে দেখা যাবে।

---

# 50. Previous Directory `-`

আগের Working Directory-তে ফিরে যেতে—

```bash
cd -
```

উদাহরণ—

```bash
cd /etc
cd /var/log
cd -
```

আবার `/etc`-এ ফিরবে।

---

# 51. Path Separator

Linux-এ Forward Slash `/` Path Separator।

```text
/home/boni/file.txt
```

Windows-এর Backslash `\` নয়।

---

# 52. Case Sensitivity

Linux Path Case-sensitive।

```text
/home/boni/Documents
/home/boni/documents
```

দুইটি আলাদা Directory হতে পারে।

---

# 53. Hidden File

Dot `.` দিয়ে শুরু হওয়া File বা Directory Hidden।

উদাহরণ—

```text
.bashrc
.profile
.ssh
.config
.local
```

## দেখুন

```bash
ls -a
```

Detailed—

```bash
ls -lah
```

---

# 54. Hidden File কেন ব্যবহার করা হয়?

সাধারণত User Configuration ও Application Setting লুকিয়ে রাখতে।

উদাহরণ—

```text
~/.bashrc
~/.config
~/.ssh
```

Hidden মানেই Secure নয়।

Permission সঠিক না হলে অন্য User Access করতে পারে।

---

# 55. File Extension

Linux File Type নির্ধারণে Extension বাধ্যতামূলক নয়।

উদাহরণ—

```text
script.sh
notes.txt
image.png
```

Extension User ও Application-এর জন্য সুবিধাজনক, কিন্তু Kernel শুধু Extension দেখে File Type নির্ধারণ করে না।

---

# 56. `file` Command

File Content Type শনাক্ত করতে—

```bash
file filename
```

উদাহরণ—

```bash
file /bin/ls
```

সম্ভাব্য Output—

```text
ELF 64-bit executable
```

---

# 57. Linux File Type

Linux-এ প্রধান File Type—

1. Regular File
2. Directory
3. Symbolic Link
4. Character Device
5. Block Device
6. Socket
7. Named Pipe

---

# 58. `ls -l`-এ File Type

```bash
ls -l
```

প্রথম Character File Type বোঝায়।

| Character | Type |
|---|---|
| `-` | Regular File |
| `d` | Directory |
| `l` | Symbolic Link |
| `c` | Character Device |
| `b` | Block Device |
| `s` | Socket |
| `p` | Named Pipe |

---

# 59. Regular File

সাধারণ Data File।

উদাহরণ—

- Text
- Image
- Binary
- Script
- Configuration
- Archive

`ls -l`-এ শুরু—

```text
-
```

---

# 60. Directory

অন্য File ও Directory-এর Reference রাখে।

`ls -l`-এ শুরু—

```text
d
```

উদাহরণ—

```text
drwxr-xr-x
```

---

# 61. Character Device

Data Character Stream হিসেবে Handle করে।

উদাহরণ—

```text
/dev/tty
/dev/null
```

`ls -l`-এ—

```text
c
```

---

# 62. Block Device

Data Block আকারে Handle করে।

উদাহরণ—

```text
/dev/sda
/dev/nvme0n1
```

`ls -l`-এ—

```text
b
```

---

# 63. Socket

Process Communication-এর জন্য ব্যবহৃত হয়।

উদাহরণ—

- Database Socket
- systemd Socket
- Application IPC

`ls -l`-এ—

```text
s
```

---

# 64. Named Pipe

Process-এর মধ্যে Data Flow-এর জন্য।

তৈরি—

```bash
mkfifo mypipe
```

`ls -l`-এ—

```text
p
```

---

# 65. Symbolic Link

Symbolic Link বা Symlink অন্য File বা Directory-এর Path নির্দেশ করে।

Windows Shortcut-এর সঙ্গে কিছুটা তুলনা করা যায়।

তৈরি—

```bash
ln -s target link-name
```

উদাহরণ—

```bash
ln -s /var/log system-logs
```

---

# 66. Symlink দেখুন

```bash
ls -l link-name
```

উদাহরণ—

```text
system-logs -> /var/log
```

---

# 67. Broken Symlink

Target Delete বা Move হলে Symlink Broken হয়।

Check—

```bash
file link-name
```

অথবা—

```bash
readlink link-name
```

---

# 68. Hard Link

Hard Link একই Inode-এর আরেকটি File Name।

তৈরি—

```bash
ln original.txt hardlink.txt
```

দুইটি Name একই Data নির্দেশ করে।

---

# 69. Symbolic Link ও Hard Link-এর পার্থক্য

| বিষয় | Symbolic Link | Hard Link |
|---|---|---|
| নির্দেশ করে | Path | Inode |
| Cross File System | সম্ভব | সাধারণত সম্ভব নয় |
| Directory Link | সম্ভব | সাধারণ User-এর জন্য সীমিত |
| Target Delete | Link Broken | Data থাকে |
| আলাদা Inode | হ্যাঁ | না |
| Command | `ln -s` | `ln` |

---

# 70. Inode কী?

Inode File-এর Metadata সংরক্ষণ করে।

Inode-এ থাকতে পারে—

- File Type
- Permission
- Owner
- Group
- Size
- Timestamp
- Data Block Location
- Link Count

File Name সাধারণত Directory Entry-তে থাকে, Inode-এর মধ্যে নয়।

---

# 71. Inode Number দেখুন

```bash
ls -li
```

Hard Link File-গুলোর Inode Number একই থাকে।

---

# 72. Inode পূর্ণ হলে কী হয়?

Disk-এ Free Space থাকলেও Inode শেষ হলে নতুন File তৈরি করা যায় না।

Check—

```bash
df -i
```

এটি অনেক ছোট File তৈরি হওয়া System-এ গুরুত্বপূর্ণ।

---

# 73. “Everything is a File”

Linux-এর একটি গুরুত্বপূর্ণ Philosophy—

> Everything is a File

এর অর্থ সবকিছু বাস্তবে Regular File নয়। বরং অনেক Resource File-like Interface দিয়ে Access করা যায়।

উদাহরণ—

- Disk → `/dev/sda`
- Terminal → `/dev/tty`
- Process Info → `/proc`
- Device Info → `/sys`
- Socket → File System Entry

---

# 74. Mount কী?

একটি File System-কে Linux Directory Tree-এর কোনো Directory-তে যুক্ত করাকে Mount বলা হয়।

যে Directory-তে যুক্ত হয়, সেটি Mount Point।

উদাহরণ—

```bash
sudo mount /dev/sdb1 /mnt
```

এখানে—

- `/dev/sdb1` = Device/Partition
- `/mnt` = Mount Point

---

# 75. Mounted File System দেখুন

```bash
mount
```

আরও পরিষ্কারভাবে—

```bash
findmnt
```

Disk ও Mount Point—

```bash
lsblk -f
```

---

# 76. Unmount

```bash
sudo umount /mnt
```

Command হলো `umount`, `unmount` নয়।

## সতর্কতা

File Open থাকলে Unmount ব্যর্থ হতে পারে।

---

# 77. Busy Mount Point

Error—

```text
target is busy
```

কারণ—

- Terminal সেই Directory-তে আছে
- File Open
- Process ব্যবহার করছে
- অন্য User Access করছে

Check—

```bash
lsof +D /mnt
```

অথবা—

```bash
fuser -vm /mnt
```

---

# 78. `/etc/fstab`

Boot-এর সময় কোন File System কোথায় Mount হবে তা `/etc/fstab` নির্ধারণ করতে পারে।

```text
/etc/fstab
```

View—

```bash
cat /etc/fstab
```

> ভুল `fstab` Entry System-কে Emergency Mode-এ পাঠাতে পারে। Edit করার আগে Backup নিন।

---

# 79. `fstab` Backup

```bash
sudo cp /etc/fstab /etc/fstab.bak
```

Configuration Test—

```bash
sudo mount -a
```

Error থাকলে Reboot-এর আগে ঠিক করুন।

---

# 80. UUID

Disk Device Name Boot-এর পর পরিবর্তিত হতে পারে। তাই `fstab`-এ UUID ব্যবহার করা হয়।

UUID দেখুন—

```bash
blkid
```

অথবা—

```bash
lsblk -f
```

---

# 81. File System Type

প্রধান Linux File System—

- ext4
- XFS
- Btrfs
- ZFS
- FAT32
- exFAT
- NTFS

---

# 82. ext4

Linux Desktop ও Server-এ বহুল ব্যবহৃত।

বৈশিষ্ট্য—

- Stable
- Journaling
- ভালো Performance
- Broad Support
- সহজ Recovery Tool

---

# 83. XFS

Enterprise ও RHEL-based System-এ জনপ্রিয়।

বৈশিষ্ট্য—

- Large File
- Large File System
- High Performance
- Journaling
- Online Grow

---

# 84. Btrfs

Advanced Feature সমৃদ্ধ।

বৈশিষ্ট্য—

- Snapshot
- Subvolume
- Checksum
- Compression
- Copy-on-write

সঠিক Administration Knowledge প্রয়োজন।

---

# 85. FAT32

বেশি Device Compatibility।

ব্যবহার—

- EFI System Partition
- USB Drive
- Camera Storage

সীমাবদ্ধতা—

- Single File Size প্রায় 4 GB Limit
- Linux Permission Model Support সীমিত

---

# 86. NTFS

Windows-এর প্রধান File System।

Linux NTFS Read/Write Support করতে পারে।

Dual Boot System-এ Windows Fast Startup Enabled থাকলে NTFS Access Risk হতে পারে।

---

# 87. File System দেখুন

```bash
df -T
```

অথবা—

```bash
lsblk -f
```

---

# 88. Disk Usage

Mounted File System Usage—

```bash
df -h
```

Directory Size—

```bash
du -sh directory-name
```

---

# 89. `df` এবং `du`-এর পার্থক্য

| Command | কাজ |
|---|---|
| `df` | File System-এর Used ও Free Space |
| `du` | File/Directory কত Space ব্যবহার করছে |

Deleted কিন্তু Open File থাকলে `df` ও `du` Result ভিন্ন হতে পারে।

---

# 90. Deleted কিন্তু Open File

Process কোনো File Open রেখে দিলে File Delete করলেও Disk Space Free নাও হতে পারে।

Check—

```bash
lsof +L1
```

সংশ্লিষ্ট Service Restart করলে Space Release হতে পারে।

Production-এ Impact বুঝে Action নিতে হবে।

---

# 91. File Metadata

File-এর Metadata দেখতে—

```bash
stat filename
```

এতে দেখা যায়—

- Size
- Inode
- Permission
- Owner
- Access Time
- Modify Time
- Change Time

---

# 92. Linux Timestamp

প্রধান Timestamp—

## atime

File শেষ Access Time।

## mtime

File Content শেষ Modify Time।

## ctime

Metadata বা Content Change Time।

## Birth Time

কিছু File System File Creation Time Support করে।

---

# 93. File Name Rules

Linux File Name-এ অনেক Character ব্যবহার করা যায়।

তবে এড়িয়ে চলা ভালো—

- Newline
- Control Character
- অতিরিক্ত Space
- Shell Special Character
- Leading Hyphen

Professional Naming—

```text
linux-notes.md
server_backup_2026-08-02.tar.gz
```

---

# 94. Leading Hyphen File

File Name যদি `-` দিয়ে শুরু হয়, Command Option হিসেবে ধরা হতে পারে।

উদাহরণ File—

```text
-file.txt
```

Access—

```bash
cat -- -file.txt
```

অথবা—

```bash
cat ./-file.txt
```

---

# 95. Special Character ও Quote

Space থাকলে—

```bash
cat "my notes.txt"
```

অথবা—

```bash
cat my\ notes.txt
```

Variable ব্যবহার করলে—

```bash
file="my notes.txt"
cat "$file"
```

---

# 96. File System Navigation Commands

```bash
pwd
ls
cd
tree
findmnt
lsblk
df
du
stat
file
```

---

# 97. Root File System নিরাপত্তা

নিচের Directory-তে না বুঝে File পরিবর্তন বা Delete করা উচিত নয়—

```text
/boot
/etc
/usr
/lib
/lib64
/bin
/sbin
/var/lib
```

ভুল পরিবর্তনে System Boot, Service বা Package Manager নষ্ট হতে পারে।

---

# 98. Configuration File Edit Best Practice

1. Original File পড়ুন
2. Backup নিন
3. Documentation পড়ুন
4. ছোট Change করুন
5. Syntax Test করুন
6. Service Reload করুন
7. Log Check করুন
8. Rollback Plan রাখুন

উদাহরণ—

```bash
sudo cp /etc/hosts /etc/hosts.bak
```

---

# 99. `/tmp` Security

`/tmp` Shared Directory।

সতর্কতা—

- Predictable File Name নয়
- Sensitive Data Plain Text নয়
- Permission যাচাই
- Symlink Attack সম্পর্কে সচেতনতা
- Temporary File Secure API ব্যবহার

---

# 100. `/home` Backup

User Data Backup-এর জন্য সাধারণত—

```text
/home
```

গুরুত্বপূর্ণ।

তবে System Configuration Backup-এর জন্য `/etc`-ও প্রয়োজন হতে পারে।

---

# 101. File System Traversal

একটি Example Path—

```text
/home/boni/Documents/linux/notes.md
```

Breakdown—

```text
/              Root
/home          Home Parent
/home/boni     User Home
Documents      Document Folder
linux          Course Folder
notes.md       File
```

---

# 102. Path Resolve

Real Path দেখুন—

```bash
realpath filename
```

Symlink Target Resolve—

```bash
readlink -f link-name
```

---

# 103. Directory Tree দেখুন

`tree` Install থাকলে—

```bash
tree /home/boni
```

Limited Depth—

```bash
tree -L 2 /home/boni
```

---

# 104. File System Information

```bash
df -Th
lsblk -f
findmnt
blkid
```

এই Command-গুলো একসঙ্গে Storage Overview দেয়।

---

# 105. Read-only File System Error

Error—

```text
Read-only file system
```

সম্ভাব্য কারণ—

- File System Error
- Disk Problem
- Read-only Mount
- Recovery Mode
- Hardware Failure

Check—

```bash
mount
dmesg | tail
findmnt
```

না বুঝে Force Remount করবেন না।

---

# 106. No Space Left on Device

Error—

```text
No space left on device
```

সম্ভাব্য কারণ—

- Disk Space Full
- Inode Full
- Log Growth
- Cache
- Deleted Open File

Check—

```bash
df -h
df -i
du -sh /var/* 2>/dev/null
lsof +L1
```

---

# 107. Permission Denied

Path Access করতে না পারলে—

```bash
namei -l /path/to/file
```

প্রতিটি Parent Directory-এর Permission দেখায়।

Basic Check—

```bash
ls -ld /path /path/to /path/to/file
```

---

# 108. File Not Found

Check—

```bash
pwd
ls -la
find . -name "filename"
```

Case Sensitivity যাচাই করুন।

---

# 109. Disk Device ভুল শনাক্তের ঝুঁকি

`/dev/sda`, `/dev/sdb` নাম সব System-এ একই Disk বোঝায় না।

Action-এর আগে—

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
```

দেখুন।

Format বা Partition Command চালানোর আগে Device Model ও Size যাচাই জরুরি।

---

# 110. Practical Lab 01: Root Directory Explore

```bash
cd /
pwd
ls -lah
```

নিচের Directory শনাক্ত করুন—

```text
home
etc
var
usr
dev
proc
sys
boot
```

---

# 111. Practical Lab 02: Important Directory

নিচের Command চালান—

```bash
ls -lah /home
ls -lah /etc | head
ls -lah /var/log | head
ls -lah /usr/bin | head
ls -lah /dev | head
```

প্রতিটি Directory-এর কাজ Note করুন।

---

# 112. Practical Lab 03: Absolute ও Relative Path

```bash
cd ~
mkdir -p Linux-Basic/Module06
cd Linux-Basic
```

Relative Path—

```bash
cd Module06
```

Absolute Path—

```bash
cd "$HOME/Linux-Basic/Module06"
```

---

# 113. Practical Lab 04: Hidden File

```bash
cd "$HOME/Linux-Basic/Module06"
touch .hidden-note
ls
ls -a
ls -lah
```

Normal `ls` এবং `ls -a` তুলনা করুন।

---

# 114. Practical Lab 05: File Type

```bash
touch regular.txt
mkdir testdir
ln -s regular.txt symbolic-link
mkfifo named-pipe
ls -l
file regular.txt
file testdir
file symbolic-link
```

প্রথম Character দেখে File Type লিখুন।

---

# 115. Practical Lab 06: Inode ও Hard Link

```bash
echo "Linux File System" > original.txt
ln original.txt hardlink.txt
ls -li original.txt hardlink.txt
```

দুইটি File-এর Inode Number তুলনা করুন।

---

# 116. Practical Lab 07: Symbolic Link

```bash
ln -s original.txt symlink.txt
ls -li original.txt symlink.txt
readlink symlink.txt
```

Original File Rename করে Symlink-এর Behaviour দেখুন।

---

# 117. Practical Lab 08: System Information Files

```bash
cat /proc/uptime
head /proc/cpuinfo
head /proc/meminfo
ls /sys/class/net
```

কোন তথ্য কোন Virtual File System থেকে এসেছে লিখুন।

---

# 118. Practical Lab 09: Storage Overview

```bash
lsblk -f
df -Th
findmnt
```

নিচের তথ্য লিখুন—

- Root Device
- Root File System Type
- Root Mount Point
- Disk Size
- Free Space

---

# 119. Practical Lab 10: Directory Size

```bash
du -sh "$HOME"
du -sh "$HOME"/* 2>/dev/null
```

Home Directory-তে কোন Folder বেশি Space ব্যবহার করছে দেখুন।

---

# 120. Practice Tasks

## Task 01

Root Directory এবং Root User-এর পার্থক্য লিখুন।

## Task 02

`/etc`, `/var`, `/usr`, `/dev` এবং `/proc`-এর কাজ লিখুন।

## Task 03

Absolute ও Relative Path-এর পাঁচটি Example লিখুন।

## Task 04

Hidden File তৈরি ও দেখুন।

## Task 05

সাতটি Linux File Type লিখুন।

## Task 06

Symbolic Link ও Hard Link তুলনা করুন।

## Task 07

আপনার Root File System-এর Type শনাক্ত করুন।

## Task 08

`df -h` ও `du -sh`-এর Output তুলনা করুন।

## Task 09

`/proc` থেকে CPU ও Memory Information দেখুন।

## Task 10

নিজের Home Directory-এর Backup Plan লিখুন।

---

# 121. Important Terms

| Term | অর্থ |
|---|---|
| File System | Storage-এ Data সংগঠনের পদ্ধতি |
| Root Directory | Linux Tree-এর সর্বোচ্চ `/` |
| FHS | Filesystem Hierarchy Standard |
| Absolute Path | `/` থেকে শুরু হওয়া Full Path |
| Relative Path | Current Directory-ভিত্তিক Path |
| Hidden File | Dot দিয়ে শুরু হওয়া File |
| Mount | File System-কে Directory Tree-তে যুক্ত করা |
| Mount Point | যেখানে File System যুক্ত হয় |
| Device File | Hardware/Virtual Device-এর File Interface |
| Virtual File System | Memory-generated File-like System |
| Inode | File Metadata Record |
| Symbolic Link | Path-based Link |
| Hard Link | Same Inode-এর অন্য Name |
| Block Device | Block-based Storage Device |
| Character Device | Character Stream Device |
| Socket | Process Communication Endpoint |
| Named Pipe | Process Data Channel |
| UUID | File System-এর Unique Identifier |
| ext4 | জনপ্রিয় Linux File System |
| XFS | Enterprise-grade File System |

---

# 122. Module Summary

এই মডিউলে আমরা শিখেছি—

- Linux File System একটি Single Directory Tree
- Root Directory `/` সব Path-এর শুরু
- `/home` সাধারণ User Data রাখে
- `/root` Root User-এর Home
- `/etc` Configuration রাখে
- `/var` পরিবর্তনশীল Data ও Log রাখে
- `/usr` Program, Library ও Shared Data রাখে
- `/boot` Boot File রাখে
- `/dev` Device File রাখে
- `/proc` Process ও Kernel Information দেখায়
- `/sys` Device ও Driver Information দেখায়
- `/run` Runtime Data রাখে
- Absolute Path `/` দিয়ে শুরু হয়
- Relative Path Current Directory-এর ওপর নির্ভর করে
- Dot দিয়ে শুরু হওয়া File Hidden
- Linux-এ Regular File, Directory, Link, Device, Socket ও Pipe রয়েছে
- Inode File Metadata রাখে
- Symbolic Link Path নির্দেশ করে
- Hard Link একই Inode Share করে
- Mount File System-কে Directory Tree-তে যুক্ত করে
- `df`, `du`, `lsblk` ও `findmnt` Storage Troubleshooting-এ গুরুত্বপূর্ণ

---

# 123. Multiple Choice Questions

## MCQ 01

Linux File System-এর সর্বোচ্চ Directory কোনটি?

A. `/root`  
B. `/home`  
C. `/`  
D. `/usr`  

**সঠিক উত্তর:** C. `/`

---

## MCQ 02

System Configuration File সাধারণত কোথায় থাকে?

A. `/etc`  
B. `/tmp`  
C. `/media`  
D. `/proc`  

**সঠিক উত্তর:** A. `/etc`

---

## MCQ 03

System Log সাধারণত কোন Directory-তে থাকে?

A. `/home/log`  
B. `/var/log`  
C. `/usr/log`  
D. `/dev/logs`  

**সঠিক উত্তর:** B. `/var/log`

---

## MCQ 04

Device File কোন Directory-তে থাকে?

A. `/dev`  
B. `/proc`  
C. `/etc`  
D. `/opt`  

**সঠিক উত্তর:** A. `/dev`

---

## MCQ 05

Process ও Kernel Information-এর Virtual File System কোনটি?

A. `/mnt`  
B. `/proc`  
C. `/media`  
D. `/srv`  

**সঠিক উত্তর:** B. `/proc`

---

## MCQ 06

Absolute Path কী দিয়ে শুরু হয়?

A. `~`  
B. `.`  
C. `/`  
D. `-`  

**সঠিক উত্তর:** C. `/`

---

## MCQ 07

Hidden File-এর Name সাধারণত কী দিয়ে শুরু হয়?

A. `#`  
B. `.`  
C. `/`  
D. `@`  

**সঠিক উত্তর:** B. `.`

---

## MCQ 08

`ls -l` Output-এ Directory কোন Character দিয়ে বোঝানো হয়?

A. `-`  
B. `l`  
C. `d`  
D. `b`  

**সঠিক উত্তর:** C. `d`

---

## MCQ 09

একটি File System-কে Directory Tree-তে যুক্ত করাকে কী বলে?

A. Copy  
B. Mount  
C. Link  
D. Boot  

**সঠিক উত্তর:** B. Mount

---

## MCQ 10

Inode Usage দেখার Command কোনটি?

A. `df -i`  
B. `pwd -i`  
C. `free -i`  
D. `mount -i`  

**সঠিক উত্তর:** A. `df -i`

---

# 124. Interview Questions and Answers

## Interview Question 01: Linux File System কী?

**উত্তর:**  
Linux File System হলো Storage Device-এ File, Directory ও Metadata সংগঠিত এবং পরিচালনা করার পদ্ধতি। Linux সব Storage ও Device-কে একটি Single Directory Tree-এর নিচে উপস্থাপন করে।

---

## Interview Question 02: Root Directory এবং Root User-এর পার্থক্য কী?

**উত্তর:**  
Root Directory `/` হলো Linux File System-এর সর্বোচ্চ Directory। Root User হলো Linux-এর সর্বোচ্চ Privileged User। Root User-এর Home Directory হলো `/root`।

---

## Interview Question 03: `/etc` এবং `/var`-এর কাজ কী?

**উত্তর:**  
`/etc`-এ System-wide Configuration File থাকে। `/var`-এ পরিবর্তনশীল Data যেমন Log, Cache, Queue, Database State ও Spool Data থাকে।

---

## Interview Question 04: `/proc` কী?

**উত্তর:**  
`/proc` একটি Virtual File System, যা Running Process এবং Kernel সম্পর্কিত Information File-এর মতো দেখায়। যেমন `/proc/cpuinfo`, `/proc/meminfo` এবং PID Directory।

---

## Interview Question 05: Absolute এবং Relative Path-এর পার্থক্য কী?

**উত্তর:**  
Absolute Path Root Directory `/` থেকে শুরু হয় এবং Current Directory-এর ওপর নির্ভর করে না। Relative Path Current Working Directory-এর তুলনায় লেখা হয়।

---

## Interview Question 06: Symbolic Link ও Hard Link-এর পার্থক্য কী?

**উত্তর:**  
Symbolic Link Target Path নির্দেশ করে এবং আলাদা Inode ব্যবহার করে। Target Delete হলে Link Broken হয়। Hard Link একই Inode Share করে এবং Original Name Delete হলেও Data থাকে যতক্ষণ অন্য Hard Link থাকে।

---

## Interview Question 07: Inode কী?

**উত্তর:**  
Inode হলো File System-এর Metadata Structure, যেখানে File Type, Permission, Owner, Size, Timestamp এবং Data Block Location থাকে। File Name Directory Entry-তে থাকে।

---

## Interview Question 08: Mount Point কী?

**উত্তর:**  
Linux Directory Tree-এর যে Directory-তে একটি File System যুক্ত করা হয়, তাকে Mount Point বলে। যেমন `/dev/sdb1` Partition `/mnt/data`-তে Mount হতে পারে।

---

## Interview Question 09: `df` ও `du`-এর পার্থক্য কী?

**উত্তর:**  
`df` Mounted File System-এর Used ও Free Space দেখায়। `du` নির্দিষ্ট File বা Directory কত Space ব্যবহার করছে তা দেখায়। Deleted কিন্তু Open File থাকলে দুটির Result ভিন্ন হতে পারে।

---

## Interview Question 10: Disk Space থাকা সত্ত্বেও নতুন File তৈরি না হলে কী Check করবেন?

**উত্তর:**  
`df -h` দিয়ে Space, `df -i` দিয়ে Inode, `lsof +L1` দিয়ে Deleted Open File এবং File System Read-only হয়েছে কি না Check করব।

---

# 125. Final Review Questions

1. Linux File System কী?
2. Root Directory কোনটি?
3. `/home` ও `/root`-এর পার্থক্য কী?
4. `/etc`, `/var` ও `/usr` কী কাজে ব্যবহৃত হয়?
5. `/dev`, `/proc` ও `/sys` কী?
6. Absolute ও Relative Path কী?
7. Linux-এর সাতটি File Type কী?
8. Inode কী?
9. Symbolic Link ও Hard Link-এর পার্থক্য কী?
10. Mount Point কী?

---

# ✅ Module Completion Checklist

- [ ] Linux File System ব্যাখ্যা করতে পারি
- [ ] Root Directory ও Root User আলাদা করতে পারি
- [ ] গুরুত্বপূর্ণ Directory-এর কাজ জানি
- [ ] `/etc`, `/var`, `/usr` ও `/home` বুঝি
- [ ] `/dev`, `/proc` ও `/sys` বুঝি
- [ ] Absolute ও Relative Path ব্যবহার করতে পারি
- [ ] Hidden File দেখতে পারি
- [ ] File Type শনাক্ত করতে পারি
- [ ] Inode-এর Basic ধারণা বুঝি
- [ ] Symbolic Link তৈরি করতে পারি
- [ ] Hard Link-এর Basic ব্যবহার জানি
- [ ] Mount Point বুঝি
- [ ] `lsblk`, `df`, `du` ও `findmnt` ব্যবহার করতে পারি
- [ ] Common File System Error Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 07: File and Directory Navigation

পরবর্তী মডিউলে আমরা শিখব—

- `pwd`
- `ls`
- `cd`
- Absolute ও Relative Navigation
- Parent ও Previous Directory
- Hidden File
- `tree`
- Wildcard
- Path Completion
- Safe Directory Navigation

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../05_module/05_module.md) | [Next Module ⏩](../07_module/07_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../05_module/05_module.md) | [Next Module ⏩](../07_module/07_module.md)

</div>
