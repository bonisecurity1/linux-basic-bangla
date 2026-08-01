# Module 03: Linux Installation

<div align="center">

## 🐧 Linux Installation: শুরু থেকে সম্পূর্ণ সেটআপ

### ISO Download, Checksum, BIOS/UEFI, Bootable USB, Virtual Machine, Partitioning ও Ubuntu Installation

**Course:** Linux Basic  
**Module:** 03  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

এই মডিউলে আমরা Linux Install করার সম্পূর্ণ প্রক্রিয়া শিখব। একজন নতুন শিক্ষার্থী যেন নিরাপদভাবে Physical Computer বা Virtual Machine-এ Linux Install করতে পারে, সেইভাবে ধাপে ধাপে সব বিষয় ব্যাখ্যা করা হয়েছে।

এই অধ্যায়ে আলোচনা করা হবে—

- Linux Install করার আগে কী কী প্রস্তুতি প্রয়োজন
- সঠিক Distribution ও Version নির্বাচন
- Official Website থেকে ISO Download
- SHA256 Checksum Verification
- BIOS এবং UEFI-এর পার্থক্য
- Legacy Boot ও Secure Boot
- Bootable USB তৈরি
- VirtualBox ও VMware-এ Virtual Machine তৈরি
- Ubuntu Desktop ও Ubuntu Server Install
- Disk Partition, Root, Home, EFI ও Swap
- Dual Boot-এর ঝুঁকি ও সতর্কতা
- Installation-এর পর প্রয়োজনীয় Configuration
- Common Installation Problem ও Troubleshooting

> **গুরুত্বপূর্ণ সতর্কতা:** Physical Disk-এ ভুল Partition নির্বাচন করলে গুরুত্বপূর্ণ Data মুছে যেতে পারে। গুরুত্বপূর্ণ File-এর Backup না নিয়ে কখনো Installation শুরু করবেন না।

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Linux Installation Method চিনতে পারবেন
- Official Source থেকে ISO Download করতে পারবেন
- ISO Checksum Verify করতে পারবেন
- BIOS, UEFI, Legacy Boot ও Secure Boot বুঝতে পারবেন
- Bootable USB তৈরি করতে পারবেন
- VirtualBox বা VMware-এ Virtual Machine তৈরি করতে পারবেন
- Linux Disk Partition সম্পর্কে প্রাথমিক ধারণা পাবেন
- Root, Home, EFI ও Swap Partition বুঝতে পারবেন
- Ubuntu Desktop Install করতে পারবেন
- Ubuntu Server Install-এর ধাপ বুঝতে পারবেন
- Installation-এর পর Update ও Basic Configuration করতে পারবেন
- Common Boot ও Installation Error Troubleshoot করতে পারবেন

---

# 1. Linux Install করার পদ্ধতি

Linux বিভিন্নভাবে ব্যবহার বা Install করা যায়।

প্রধান পদ্ধতি—

1. Virtual Machine Installation
2. Physical Computer-এ Full Installation
3. Windows-এর সঙ্গে Dual Boot
4. Live USB Mode
5. Windows Subsystem for Linux বা WSL
6. Cloud Virtual Machine
7. Container Environment

---

# 2. Beginner-এর জন্য কোন পদ্ধতি ভালো?

নতুন শিক্ষার্থীর জন্য সবচেয়ে নিরাপদ পদ্ধতি—

> **Virtual Machine-এ Linux Install করা**

কারণ—

- Main Operating System নষ্ট হওয়ার ঝুঁকি নেই
- Disk Partition-এর ভুলে Personal Data মুছে যাবে না
- Snapshot নেওয়া যায়
- Error হলে নতুন করে VM তৈরি করা যায়
- এক Computer-এ একাধিক Linux Distribution চালানো যায়
- Networking ও Server Lab তৈরি করা যায়

## Recommended Learning Setup

```text
Host Operating System: Windows 10/11
Virtualization Software: VirtualBox বা VMware
Guest Operating System: Ubuntu Desktop LTS
RAM: 4 GB বা বেশি
CPU: 2 Core বা বেশি
Virtual Disk: 30 GB বা বেশি
```

---

# 3. Host OS এবং Guest OS কী?

Virtual Machine ব্যবহার করার সময় দুইটি গুরুত্বপূর্ণ Term আছে।

## Host Operating System

যে মূল Operating System-এর ওপর Virtualization Software চলে।

উদাহরণ—

- Windows 11
- macOS
- Linux

## Guest Operating System

Virtual Machine-এর ভেতরে যে Operating System Install করা হয়।

উদাহরণ—

- Ubuntu
- Debian
- Rocky Linux
- Kali Linux

## উদাহরণ

```text
Windows 11       = Host OS
VirtualBox       = Virtualization Software
Ubuntu Linux     = Guest OS
```

---

# 4. Linux Install করার আগে প্রয়োজনীয় প্রস্তুতি

Installation শুরু করার আগে নিচের Checklist অনুসরণ করুন।

## Hardware Requirement Check

- 64-bit Processor
- Minimum 4 GB RAM
- Minimum 25–30 GB Free Disk Space
- USB Port, যদি Bootable USB ব্যবহার করেন
- Stable Internet Connection
- Laptop হলে Charger

## Software Requirement

- Linux ISO File
- VirtualBox বা VMware
- Bootable USB Tool
- Checksum Verification Tool

## নিরাপত্তা প্রস্তুতি

- Important File Backup
- Windows Recovery Key সংরক্ষণ
- BitLocker Status Check
- Current Partition Layout Note করা
- Official ISO Download
- Checksum Verify
- Laptop Power Connection নিশ্চিত করা

---

# 5. System Architecture কী?

Linux ISO Download করার সময় Architecture নির্বাচন করতে হয়।

সবচেয়ে প্রচলিত Architecture—

- `amd64`
- `x86_64`
- `arm64`
- `aarch64`

## amd64 এবং x86_64

এই দুইটি নাম সাধারণ 64-bit Intel ও AMD Processor-এর জন্য ব্যবহৃত হয়।

বেশিরভাগ Desktop ও Laptop-এর জন্য—

```text
amd64 অথবা x86_64
```

ISO নির্বাচন করতে হবে।

## ARM64

ARM Processor-এর জন্য ব্যবহৃত হয়।

উদাহরণ—

- Raspberry Pi
- ARM Server
- কিছু Chromebook
- Apple Silicon-এর নির্দিষ্ট Virtualization Setup

---

# 6. Windows-এ Architecture Check

Windows PowerShell খুলে—

```powershell
systeminfo | findstr /B /C:"System Type"
```

অথবা—

```powershell
$env:PROCESSOR_ARCHITECTURE
```

সাধারণ Output—

```text
AMD64
```

এর অর্থ System 64-bit Architecture ব্যবহার করছে।

---

# 7. Linux-এ Architecture Check

Linux Terminal-এ—

```bash
uname -m
```

সম্ভাব্য Output—

```text
x86_64
```

অথবা—

```text
aarch64
```

---

# 8. Linux ISO File কী?

ISO File হলো একটি Complete Disk Image, যার মধ্যে Operating System Install করার প্রয়োজনীয় File থাকে।

ISO ব্যবহার করে—

- Virtual Machine Install করা যায়
- Bootable USB তৈরি করা যায়
- Live Linux চালানো যায়
- Physical Computer-এ Linux Install করা যায়

## ISO File Extension

```text
.iso
```

উদাহরণ—

```text
ubuntu-desktop-amd64.iso
```

---

# 9. ISO কোথা থেকে Download করবেন?

সবসময় Distribution-এর Official Website থেকে ISO Download করুন।

Unofficial Source থেকে ISO Download করলে ঝুঁকি—

- Malware থাকতে পারে
- Modified Installer হতে পারে
- Backdoor থাকতে পারে
- Corrupted File হতে পারে
- Outdated Version হতে পারে

## Download-এর সময় যাচাই করুন

- Distribution Name
- Version
- Architecture
- Desktop বা Server Edition
- LTS বা Non-LTS
- File Size
- Checksum

---

# 10. Desktop ISO এবং Server ISO

## Desktop ISO

Desktop Environment, GUI এবং সাধারণ Application থাকে।

সাধারণত থাকে—

- Browser
- File Manager
- Terminal
- Settings
- Graphical Installer

## Server ISO

Server Administration-এর জন্য তৈরি।

সাধারণত—

- GUI থাকে না
- CLI-based Installation
- Resource কম লাগে
- Server Package নির্বাচন করা যায়
- SSH Setup Option থাকে

## Beginner-এর জন্য

প্রথমে Ubuntu Desktop Install করলে Linux ব্যবহার বুঝতে সহজ হয়।

তারপর Ubuntu Server বা Rocky Linux Server শেখা ভালো।

---

# 11. LTS Version নির্বাচন

Production, Learning এবং Stable Environment-এর জন্য সাধারণত LTS Version ভালো।

LTS-এর সুবিধা—

- দীর্ঘ Security Support
- Stable Package
- বড় Community Support
- বেশি Documentation
- কম Upgrade চাপ
- Server ও Lab-এর জন্য উপযোগী

---

# 12. Checksum কী?

Checksum হলো File-এর Digital Fingerprint।

Download করা ISO File Official File-এর সঙ্গে একই কি না যাচাই করতে Checksum ব্যবহার করা হয়।

সাধারণ Algorithm—

- SHA256
- SHA512

## কেন Checksum Verify করবেন?

- Download Corrupt হয়েছে কি না
- File পরিবর্তন করা হয়েছে কি না
- ভুল File Download হয়েছে কি না
- Transmission Error হয়েছে কি না

---

# 13. Windows-এ SHA256 Verify

PowerShell খুলে—

```powershell
Get-FileHash .\ubuntu.iso -Algorithm SHA256
```

উদাহরণ Output—

```text
Algorithm : SHA256
Hash      : A1B2C3D4...
Path      : C:\Users\User\Downloads\ubuntu.iso
```

এই Hash Official Website-এর SHA256 Value-এর সঙ্গে মিলাতে হবে।

## Command Prompt ব্যবহার

```cmd
certutil -hashfile ubuntu.iso SHA256
```

---

# 14. Linux-এ SHA256 Verify

```bash
sha256sum ubuntu.iso
```

উদাহরণ—

```text
a1b2c3d4...  ubuntu.iso
```

Official Checksum-এর সঙ্গে Character-by-character মিলিয়ে দেখুন।

---

# 15. Checksum না মিললে কী করবেন?

Checksum না মিললে—

1. ISO ব্যবহার করবেন না
2. File Delete করুন
3. Official Website থেকে আবার Download করুন
4. Stable Network ব্যবহার করুন
5. আবার Checksum Verify করুন
6. সম্ভব হলে Digital Signature-ও Verify করুন

---

# 16. BIOS কী?

BIOS-এর পূর্ণরূপ—

> Basic Input/Output System

Computer চালু হলে BIOS Hardware Check করে এবং Bootable Device থেকে Operating System চালু করে।

BIOS-এর কাজ—

- Power-On Self-Test
- CPU ও RAM Check
- Storage Detect
- Keyboard Detect
- Boot Device নির্বাচন
- Operating System Loader চালু করা

---

# 17. UEFI কী?

UEFI-এর পূর্ণরূপ—

> Unified Extensible Firmware Interface

UEFI হলো BIOS-এর আধুনিক বিকল্প।

## UEFI-এর সুবিধা

- বড় Disk Support
- GPT Partition Support
- Faster Boot
- Secure Boot
- Graphical Firmware Interface
- Improved Security
- Better Hardware Support

বর্তমান অধিকাংশ Computer UEFI ব্যবহার করে।

---

# 18. BIOS এবং UEFI-এর পার্থক্য

| বিষয় | BIOS | UEFI |
|---|---|---|
| Technology | পুরোনো | আধুনিক |
| Partition Style | MBR | GPT |
| Disk Size Support | সীমিত | বড় Disk Support |
| Boot Speed | তুলনামূলক ধীর | দ্রুত |
| Secure Boot | নেই | আছে |
| Interface | Text-based | Text বা Graphical |
| Boot Partition | MBR Boot Code | EFI System Partition |

---

# 19. Legacy Boot কী?

Legacy Boot পুরোনো BIOS-compatible Boot Mode।

কিছু UEFI Computer-এ Legacy বা CSM Mode পাওয়া যায়।

নতুন Installation-এর জন্য সাধারণত—

```text
UEFI + GPT
```

ব্যবহার করা ভালো।

একই Computer-এ Windows UEFI Mode-এ Install থাকলে Linux-ও UEFI Mode-এ Install করা উচিত।

---

# 20. Secure Boot কী?

Secure Boot UEFI-এর একটি Security Feature।

এটি Boot-এর সময় Trusted Digital Signature-যুক্ত Bootloader চালাতে সাহায্য করে।

## Secure Boot Disable করতে হবে কি?

সবসময় নয়।

Ubuntu-এর মতো অনেক Distribution Secure Boot Support করে।

তবে কিছু ক্ষেত্রে—

- Third-party Driver
- Custom Kernel Module
- পুরোনো Distribution
- কিছু Virtualization Setup

এর কারণে Secure Boot সমস্যা করতে পারে।

সমস্যা না হলে Secure Boot Enable রাখা ভালো।

---

# 21. BIOS/UEFI Setup-এ প্রবেশ

Computer চালুর সময় Manufacturer অনুযায়ী একটি Key চাপতে হয়।

সাধারণ Key—

- `F2`
- `Delete`
- `F10`
- `F12`
- `Esc`

## সতর্কতা

Firmware Setting না বুঝে পরিবর্তন করবেন না।

বিশেষ করে—

- SATA Mode
- TPM
- Secure Boot Key
- Storage Controller
- CPU Voltage

---

# 22. Boot Menu কী?

Boot Menu থেকে নির্দিষ্ট Boot Device নির্বাচন করা যায়।

উদাহরণ—

- Internal SSD
- USB Drive
- DVD
- Network Boot

Boot Menu Key সাধারণত—

- `F12`
- `F9`
- `Esc`
- `F11`

Manufacturer অনুযায়ী ভিন্ন হতে পারে।

---

# 23. Virtualization Technology কী?

Virtual Machine চালাতে Processor-এর Hardware Virtualization Feature প্রয়োজন।

Intel-এর ক্ষেত্রে—

```text
Intel VT-x
```

AMD-এর ক্ষেত্রে—

```text
AMD-V বা SVM
```

এই Feature BIOS/UEFI-তে Enable থাকতে হয়।

---

# 24. Windows-এ Virtualization Check

Task Manager খুলুন—

```text
Task Manager → Performance → CPU
```

নিচে দেখুন—

```text
Virtualization: Enabled
```

যদি Disabled থাকে, BIOS/UEFI থেকে Enable করতে হতে পারে।

---

# 25. Bootable USB কী?

Bootable USB হলো এমন USB Drive, যেখান থেকে Computer Boot করে Operating System Installer চালাতে পারে।

শুধু ISO File Copy করলেই সবসময় Bootable USB তৈরি হয় না।

Special Tool দিয়ে ISO Write করতে হয়।

---

# 26. Bootable USB তৈরির Tools

Windows—

- Rufus
- balenaEtcher
- Ventoy

Linux—

- Startup Disk Creator
- GNOME Disks
- `dd`
- Ventoy

macOS—

- balenaEtcher
- `dd`

---

# 27. Bootable USB তৈরির আগে সতর্কতা

Bootable USB তৈরি করলে USB-এর Data মুছে যেতে পারে।

আগে—

- USB-এর সব File Backup নিন
- সঠিক USB নির্বাচন করুন
- ISO Checksum Verify করুন
- Laptop Charger Connect করুন
- Process শেষ না হওয়া পর্যন্ত USB খুলবেন না

---

# 28. Rufus দিয়ে Bootable USB তৈরি

সাধারণ ধাপ—

1. Rufus খুলুন
2. Device থেকে সঠিক USB নির্বাচন করুন
3. Boot Selection-এ Linux ISO নির্বাচন করুন
4. Partition Scheme নির্বাচন করুন
5. UEFI System হলে GPT নির্বাচন করুন
6. পুরোনো BIOS হলে MBR প্রয়োজন হতে পারে
7. File System সাধারণত Tool নিজে নির্বাচন করবে
8. Start চাপুন
9. Warning Confirm করুন
10. Process শেষ হওয়া পর্যন্ত অপেক্ষা করুন

## সাধারণ নির্বাচন

```text
Partition Scheme: GPT
Target System: UEFI
```

নতুন Computer-এর জন্য সাধারণত উপযুক্ত।

---

# 29. Ventoy কী?

Ventoy USB-তে একাধিক ISO রেখে Boot করার সুবিধা দেয়।

প্রথমে Ventoy USB-তে Install করতে হয়। এরপর ISO File USB-তে Copy করলেই Boot Menu থেকে ISO নির্বাচন করা যায়।

## সুবিধা

- একাধিক ISO
- বারবার USB Format প্রয়োজন নেই
- Linux, Windows ও Utility ISO রাখা যায়
- Lab Environment-এর জন্য সুবিধাজনক

---

# 30. Linux `dd` Command দিয়ে Bootable USB

> **সতর্কতা:** ভুল Disk নির্বাচন করলে পুরো Disk-এর Data মুছে যেতে পারে।

USB Device শনাক্ত করুন—

```bash
lsblk
```

ISO Write—

```bash
sudo dd if=linux.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

এখানে `/dev/sdX` সঠিক USB Device দিয়ে পরিবর্তন করতে হবে।

Partition যেমন `/dev/sdb1` নয়, সাধারণত পুরো Device `/dev/sdb` ব্যবহার করা হয়।

---

# 31. Live USB Mode

Live Mode-এ Linux Install না করেই USB থেকে চালানো যায়।

## Live Mode-এর ব্যবহার

- Linux Test
- Hardware Compatibility Check
- Internet Test
- Display ও Audio Check
- Data Recovery
- Troubleshooting
- Disk Partition Review

## সীমাবদ্ধতা

- Performance কম হতে পারে
- Restart-এর পর Change হারাতে পারে
- USB Speed-এর ওপর নির্ভর করে
- Full Installation-এর মতো নয়

---

# 32. Physical Installation বনাম Virtual Machine

| বিষয় | Physical Installation | Virtual Machine |
|---|---|---|
| Performance | বেশি | তুলনামূলক কম |
| Hardware Access | সরাসরি | Virtualized |
| Risk | Disk Data Loss হতে পারে | কম |
| Snapshot | সাধারণত নেই | আছে |
| Beginner-friendly | মাঝারি | বেশি |
| Hardware Testing | বাস্তব | সীমিত |
| Multiple OS | Dual Boot প্রয়োজন | সহজ |
| Lab Reset | কঠিন | সহজ |

---

# 33. VirtualBox কী?

VirtualBox একটি Virtualization Software, যার মাধ্যমে একটি Physical Computer-এর ভেতরে একাধিক Virtual Machine চালানো যায়।

## VirtualBox-এর ব্যবহার

- Linux Learning
- Server Lab
- Networking Lab
- Cybersecurity Lab
- Software Testing
- Multi-OS Practice

---

# 34. Virtual Machine তৈরির আগে Resource Planning

Host Computer-এর সব Resource VM-কে দেওয়া যাবে না।

উদাহরণ—

Host Computer:

```text
RAM: 8 GB
CPU: 4 Core
Storage: 256 GB
```

Ubuntu Desktop VM-এর জন্য—

```text
RAM: 4 GB
CPU: 2 Core
Disk: 30 GB
```

Host-এর জন্য পর্যাপ্ত RAM ও CPU রেখে দিতে হবে।

---

# 35. Ubuntu Desktop VM Recommended Settings

```text
Name: Ubuntu-Desktop
Type: Linux
Version: Ubuntu 64-bit
RAM: 4096 MB
CPU: 2
Disk: 30–40 GB
Disk Type: VDI
Allocation: Dynamically Allocated
Network: NAT
Display Memory: 128 MB
```

---

# 36. Ubuntu Server VM Recommended Settings

```text
Name: Ubuntu-Server
Type: Linux
Version: Ubuntu 64-bit
RAM: 2048–4096 MB
CPU: 2
Disk: 25–40 GB
Network: NAT অথবা Bridged
```

---

# 37. Dynamically Allocated Disk কী?

Dynamically Allocated Virtual Disk প্রয়োজন অনুযায়ী ধীরে ধীরে Physical Storage ব্যবহার করে।

উদাহরণ—

Virtual Disk Maximum 40 GB হলেও শুরুতে হয়তো 3–5 GB ব্যবহার করবে।

## সুবিধা

- Physical Storage কম ব্যবহার
- Lab-এর জন্য ভালো
- দ্রুত তৈরি হয়

## সীমাবদ্ধতা

- Performance Fixed Disk-এর তুলনায় কিছুটা কম হতে পারে
- Host Disk পূর্ণ হলে VM সমস্যা করবে

---

# 38. Fixed Size Virtual Disk

Fixed Size Disk শুরুতেই সম্পূর্ণ Space Reserve করে।

## সুবিধা

- Predictable Storage
- কিছু ক্ষেত্রে ভালো Performance

## সীমাবদ্ধতা

- তৈরি হতে বেশি সময়
- শুরুতেই বেশি Disk Space ব্যবহার

Beginner Lab-এর জন্য Dynamically Allocated Disk যথেষ্ট।

---

# 39. VirtualBox-এ নতুন VM তৈরির ধাপ

1. VirtualBox খুলুন
2. `New` নির্বাচন করুন
3. VM Name দিন
4. Linux ISO নির্বাচন করুন
5. Type: Linux
6. Version: Ubuntu 64-bit
7. RAM নির্ধারণ করুন
8. CPU Core নির্ধারণ করুন
9. Virtual Hard Disk তৈরি করুন
10. Disk Size নির্বাচন করুন
11. VM Settings Review করুন
12. Start করুন

---

# 40. VM-এ ISO Attach

যদি ISO আগে Attach না করা থাকে—

```text
VM Settings
→ Storage
→ Optical Drive
→ Choose a disk file
→ Linux ISO নির্বাচন
```

তারপর VM Start করুন।

---

# 41. VirtualBox Network Mode

## NAT

VM Internet ব্যবহার করতে পারে, কিন্তু বাইরের Device সরাসরি VM-এ পৌঁছাতে পারে না।

Beginner-এর জন্য ভালো।

## Bridged Adapter

VM Network-এ আলাদা Device-এর মতো IP পায়।

Server ও Network Lab-এর জন্য উপযোগী।

## Host-only Adapter

VM ও Host-এর মধ্যে Private Network তৈরি হয়।

## Internal Network

শুধু VM-গুলোর মধ্যে যোগাযোগ হয়।

---

# 42. NAT এবং Bridged-এর পার্থক্য

| বিষয় | NAT | Bridged |
|---|---|---|
| Internet | হ্যাঁ | হ্যাঁ |
| LAN IP | Virtual NAT IP | Router থেকে বাস্তব LAN IP |
| Security | তুলনামূলক Isolation | Network-এ দৃশ্যমান |
| Beginner | উপযুক্ত | Intermediate |
| Server Access | Port Forwarding লাগতে পারে | সরাসরি Access সম্ভব |
| Lab Use | Basic Learning | Server/Network Lab |

---

# 43. Snapshot কী?

Snapshot VM-এর নির্দিষ্ট সময়ের State Save করে।

Snapshot-এ থাকতে পারে—

- Disk State
- VM Configuration
- Memory State

## Snapshot নেওয়ার সময়

- Major Update-এর আগে
- Configuration Change-এর আগে
- Security Lab-এর আগে
- Risky Experiment-এর আগে
- Software Install-এর আগে

## উদাহরণ Snapshot Name

```text
Clean-Install
Before-Apache
Before-Network-Lab
```

---

# 44. Ubuntu Installer শুরু

VM বা Bootable USB থেকে Boot করার পর সাধারণত দুইটি Option দেখা যায়—

- Try Ubuntu
- Install Ubuntu

## Try Ubuntu

Install না করে Live Mode-এ ব্যবহার।

## Install Ubuntu

Disk-এ Ubuntu Install শুরু।

Physical Computer হলে প্রথমে `Try Ubuntu` দিয়ে Hardware Test করা ভালো।

---

# 45. Language নির্বাচন

Installer Language নির্বাচন করুন।

Linux System শেখার জন্য Interface English রাখা উপকারী।

কারণ—

- Error Message English-এ পাওয়া যায়
- Documentation-এর সঙ্গে মিল থাকে
- Command ও Setting খুঁজে পাওয়া সহজ
- Professional Environment-এ English বেশি ব্যবহৃত

বাংলা Keyboard পরে Add করা যায়।

---

# 46. Keyboard Layout নির্বাচন

সাধারণত—

```text
English (US)
```

ব্যবহার করা হয়।

Keyboard Test Box-এ কিছু Character লিখে যাচাই করুন।

বিশেষ করে—

```text
@  "  /  \  :  ;
```

---

# 47. Network Connection

Installation-এর সময় Internet থাকলে—

- Update Download করা যায়
- Driver Download হতে পারে
- Third-party Software পাওয়া যায়
- Time Zone Detect হয়

তবে Internet ছাড়া Installation করা সম্ভব।

---

# 48. Normal Installation এবং Minimal Installation

## Normal Installation

সাধারণ Application Install হয়—

- Browser
- Office Software
- Utility
- Media Tool

## Minimal Installation

শুধু প্রয়োজনীয় Desktop ও Basic Tool Install হয়।

## নির্বাচন

Beginner Desktop-এর জন্য Normal Installation সহজ।

Low-resource VM হলে Minimal Installation ভালো হতে পারে।

---

# 49. Third-party Software Option

Installer-এ Graphics, Wi-Fi Hardware এবং Additional Media Format-এর জন্য Third-party Software Install Option থাকতে পারে।

এটি নির্বাচন করলে কিছু Proprietary Driver ও Codec Install হতে পারে।

## কখন নির্বাচন করবেন?

- NVIDIA Graphics
- বিশেষ Wi-Fi Adapter
- Media Codec প্রয়োজন
- Hardware Compatibility প্রয়োজন

License ও Organization Policy বিবেচনা করতে হবে।

---

# 50. Installation Type

Ubuntu Installer সাধারণত কয়েকটি Option দেয়—

- Erase disk and install Ubuntu
- Install alongside another Operating System
- Manual Installation বা Something else

## Virtual Machine-এর ক্ষেত্রে

`Erase disk and install Ubuntu` নিরাপদ, কারণ এটি শুধু Virtual Disk মুছবে।

## Physical Computer-এর ক্ষেত্রে

এই Option পুরো নির্বাচিত Disk-এর Data মুছে ফেলতে পারে।

সঠিক Disk নিশ্চিত না হয়ে Continue করবেন না।

---

# 51. Disk এবং Partition কী?

## Disk

Physical বা Virtual Storage Device।

উদাহরণ—

- HDD
- SSD
- NVMe
- Virtual Disk

## Partition

একটি Disk-এর Logical অংশ।

একটি Disk-কে একাধিক Partition-এ ভাগ করা যায়।

উদাহরণ—

```text
Disk: 500 GB

Partition 1: EFI
Partition 2: Windows
Partition 3: Linux Root
Partition 4: Linux Home
Partition 5: Swap
```

---

# 52. MBR এবং GPT

## MBR

পুরোনো Partition Style।

সীমাবদ্ধতা—

- প্রায় 2 TB Disk Limit
- সাধারণত 4 Primary Partition
- Legacy BIOS-এর সঙ্গে ব্যবহৃত

## GPT

আধুনিক Partition Style।

সুবিধা—

- বড় Disk Support
- বেশি Partition
- Backup Partition Table
- UEFI Support
- বেশি Reliability

নতুন System-এর জন্য GPT ভালো।

---

# 53. Linux Partition Naming

SATA বা USB Disk—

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

NVMe Partition—

```text
/dev/nvme0n1p1
/dev/nvme0n1p2
```

> Device Name মুখস্থ করার চেয়ে Size, Model ও Existing Partition দেখে সঠিক Disk শনাক্ত করা গুরুত্বপূর্ণ।

---

# 54. Root Partition `/`

Root Partition হলো Linux File System-এর প্রধান Partition।

Mount Point—

```text
/
```

এর মধ্যে থাকে—

- System File
- Application
- Configuration
- User Data, যদি আলাদা `/home` না থাকে
- Log
- Library

## Recommended Size

Basic Desktop VM-এর জন্য—

```text
25–40 GB
```

Production Requirement অনুযায়ী বেশি লাগতে পারে।

---

# 55. Home Partition `/home`

User-এর Personal File ও Configuration সাধারণত `/home`-এ থাকে।

উদাহরণ—

```text
/home/boni
/home/student
```

আলাদা `/home` Partition-এর সুবিধা—

- OS Reinstall-এর সময় User Data আলাদা রাখা যায়
- User Storage Limit Manage সহজ
- Backup Plan সহজ

Beginner VM-এ আলাদা `/home` বাধ্যতামূলক নয়।

---

# 56. EFI System Partition

UEFI System-এ EFI System Partition বা ESP প্রয়োজন।

সাধারণ বৈশিষ্ট্য—

```text
File System: FAT32
Mount Point: /boot/efi
Size: সাধারণত 300–1024 MB
Flag: EFI System Partition
```

Windows-এর সঙ্গে Dual Boot হলে Existing EFI Partition পুনরায় ব্যবহার করা যায়, কিন্তু Format করা উচিত নয়।

---

# 57. `/boot` Partition

`/boot` Directory-তে থাকে—

- Kernel Image
- Initial RAM File System
- Bootloader File

সাধারণ Desktop Installation-এ আলাদা `/boot` Partition সবসময় প্রয়োজন হয় না।

Encryption, Special Storage বা Enterprise Design-এ আলাদা `/boot` ব্যবহার হতে পারে।

---

# 58. Swap কী?

Swap Disk-এর এমন Space, যা RAM-এর বিকল্প বা সহায়ক হিসেবে ব্যবহার করা হয়।

RAM কম হলে Inactive Data Swap-এ যেতে পারে।

## Swap-এর ব্যবহার

- Memory Pressure
- Hibernation
- Large Application
- System Stability

## Swap Partition বনাম Swap File

Linux-এ Swap দুইভাবে হতে পারে—

- Swap Partition
- Swap File

বর্তমান Ubuntu সাধারণত Swap File ব্যবহার করতে পারে।

---

# 59. Swap Size কত হবে?

একটি Universal Rule নেই।

এটি নির্ভর করে—

- RAM Size
- Hibernation ব্যবহার
- Workload
- Server Role
- Storage Availability

সাধারণ Lab Guideline—

| RAM | সাধারণ Swap |
|---:|---:|
| 2 GB | 2–4 GB |
| 4 GB | 2–4 GB |
| 8 GB | 2–4 GB |
| 16 GB+ | Workload অনুযায়ী |

Hibernation-এর জন্য সাধারণত RAM-এর সমান বা বেশি Swap প্রয়োজন হতে পারে।

---

# 60. File System কী?

File System Disk-এ File ও Directory কীভাবে সংরক্ষণ হবে তা নির্ধারণ করে।

Linux-এর জনপ্রিয় File System—

- ext4
- XFS
- Btrfs
- ZFS
- FAT32

## ext4

Desktop ও General Linux System-এ বহুল ব্যবহৃত।

## XFS

RHEL-based Server Environment-এ জনপ্রিয়।

## Btrfs

Snapshot ও Advanced Feature Support করে।

## FAT32

EFI System Partition ও Portable Device-এ ব্যবহৃত।

---

# 61. Automatic Partitioning

Automatic Partitioning Installer নিজে প্রয়োজনীয় Partition তৈরি করে।

## সুবিধা

- Beginner-friendly
- দ্রুত
- ভুলের ঝুঁকি কম
- VM-এর জন্য উপযুক্ত

## সীমাবদ্ধতা

- Custom Layout পাওয়া যায় না
- Enterprise Requirement পূরণ নাও করতে পারে

Basic Course-এর জন্য VM-এ Automatic Partitioning যথেষ্ট।

---

# 62. Manual Partitioning

Manual Partitioning-এ User নিজে Partition Size, File System ও Mount Point নির্বাচন করে।

## কখন প্রয়োজন?

- Dual Boot
- Separate `/home`
- Custom Swap
- Server Storage Design
- Encryption Layout
- Existing Partition Preserve
- Multiple Disk

## ঝুঁকি

ভুল Partition Format করলে Data Loss হতে পারে।

---

# 63. Beginner VM Partition Example

30 GB Virtual Disk-এর জন্য—

```text
EFI: 512 MB, FAT32, /boot/efi
Root: Remaining Space, ext4, /
Swap: Swap File
```

Legacy BIOS VM হলে EFI Partition প্রয়োজন নাও হতে পারে।

---

# 64. Server Partition Example

একটি Learning Server-এর উদাহরণ—

```text
/boot      1 GB
/          20 GB
/var       10 GB
/home      5 GB
swap       2–4 GB
```

এটি শুধু Example। বাস্তব Server-এর Partition Workload অনুযায়ী Design করতে হয়।

Web Server-এ `/var` বেশি লাগতে পারে।

Database Server-এ Database Storage আলাদা Volume-এ রাখা হতে পারে।

---

# 65. LVM কী?

LVM-এর পূর্ণরূপ—

> Logical Volume Manager

LVM Physical Disk ও Partition-এর ওপর Flexible Storage Layer দেয়।

## LVM-এর সুবিধা

- Logical Volume Resize
- Multiple Disk Combine
- Snapshot
- Flexible Storage Management
- Server Environment-এ সুবিধাজনক

## Basic Components

```text
Physical Volume → Volume Group → Logical Volume
```

Beginner-এর জন্য LVM Concept জানা ভালো, কিন্তু প্রথম Desktop Installation-এ বাধ্যতামূলক নয়।

---

# 66. Disk Encryption

Linux Installation-এর সময় Full Disk Encryption Option থাকতে পারে।

সাধারণত LUKS ব্যবহার করা হয়।

## সুবিধা

- Device হারালে Data Protection
- Offline Disk Access কঠিন
- Laptop Security উন্নত

## সতর্কতা

- Password হারালে Data Recovery কঠিন
- Boot-এর সময় Password লাগতে পারে
- Recovery Key নিরাপদে রাখতে হবে
- Backup অবশ্যই প্রয়োজন

---

# 67. Dual Boot কী?

একই Computer-এ দুইটি Operating System Install করে Boot-এর সময় একটি নির্বাচন করাকে Dual Boot বলা হয়।

উদাহরণ—

```text
Windows 11 + Ubuntu Linux
```

## সুবিধা

- Linux Native Performance
- Windows Software ব্যবহার
- Hardware Direct Access
- আলাদা Environment

## ঝুঁকি

- Partition ভুলে Data Loss
- Bootloader Problem
- Windows Update Boot Order পরিবর্তন
- BitLocker Recovery Prompt
- Fast Startup Conflict
- Time Difference
- Shared Disk Error

---

# 68. Dual Boot-এর আগে Checklist

- Full Backup
- Windows Recovery Drive
- BitLocker Recovery Key Save
- Disk Health Check
- Free Space তৈরি
- Windows Fast Startup Disable
- UEFI Mode Confirm
- Secure Boot Compatibility Check
- Existing EFI Partition শনাক্ত
- Official ISO ও Checksum Verify
- Power Connection নিশ্চিত

---

# 69. Windows থেকে Free Space তৈরি

Windows Disk Management ব্যবহার করে Existing Partition Shrink করা যায়।

সাধারণ ধাপ—

1. Disk Management খুলুন
2. Windows Partition নির্বাচন করুন
3. `Shrink Volume` নির্বাচন করুন
4. Linux-এর জন্য Space নির্ধারণ করুন
5. Space Unallocated রাখুন

Linux Installer-এ এই Unallocated Space ব্যবহার করা যাবে।

> Windows Partition Linux Installer দিয়ে Resize করার চেয়ে Windows-এর ভেতর থেকে Shrink করা তুলনামূলক নিরাপদ।

---

# 70. Fast Startup কেন Disable করা হয়?

Windows Fast Startup Hybrid Shutdown ব্যবহার করে।

এটি Enabled থাকলে Windows Partition সম্পূর্ণভাবে Unmount নাও হতে পারে।

Linux থেকে সেই Partition Access করলে File System Risk হতে পারে।

Windows Power Options থেকে Fast Startup Disable করা যায়।

---

# 71. BitLocker কেন গুরুত্বপূর্ণ?

BitLocker Windows Disk Encryption Feature।

Partition পরিবর্তন বা Boot Configuration Change-এর পর Recovery Key চাইতে পারে।

Dual Boot-এর আগে—

- BitLocker Status Check করুন
- Recovery Key Save করুন
- Organization Policy বুঝুন
- প্রয়োজন হলে Administrator-এর সঙ্গে কথা বলুন

---

# 72. Time Zone নির্বাচন

Installer Location অনুযায়ী Time Zone নির্বাচন করুন।

বাংলাদেশের জন্য—

```text
Asia/Dhaka
```

সঠিক Time Zone হলে—

- Log Time সঠিক হবে
- Update Schedule সঠিক হবে
- Authentication ও Certificate সমস্যা কমবে
- Incident Investigation সহজ হবে

---

# 73. User Account তৈরি

Installer-এ সাধারণত নিচের তথ্য দিতে হয়—

- Full Name
- Computer Name
- Username
- Password

## ভালো Username

```text
boni
student
linuxadmin
```

## এড়িয়ে চলুন

- Space
- অপ্রয়োজনীয় Special Character
- খুব দীর্ঘ Username
- Password-এর অংশ

---

# 74. Hostname কী?

Hostname হলো Network-এ Computer-এর নাম।

উদাহরণ—

```text
linux-lab
ubuntu-desktop
web-server-01
```

## ভালো Hostname Rule

- ছোট অক্ষর
- Number ব্যবহার করা যায়
- Hyphen ব্যবহার করা যায়
- Space ব্যবহার নয়
- কাজ বুঝে নাম

উদাহরণ—

```text
lab-ubuntu-01
```

---

# 75. Strong Password তৈরি

ভালো Password—

- দীর্ঘ
- Unique
- Uppercase
- Lowercase
- Number
- Special Character
- ব্যক্তিগত তথ্য ছাড়া

উদাহরণ Pattern—

```text
Three-Random-Words-Number-Symbol
```

Actual Password Course File-এ লিখে রাখা উচিত নয়।

---

# 76. Automatic Login বনাম Password Login

## Automatic Login

Password ছাড়া Desktop Login হয়।

Lab VM-এর জন্য সুবিধাজনক, কিন্তু Security কম।

## Password Login

প্রতিবার Password লাগে।

Professional ও Shared Environment-এর জন্য ভালো।

---

# 77. Installation শুরু হওয়ার পর

Installer সাধারণত—

- Partition তৈরি করে
- File System Format করে
- System File Copy করে
- Package Install করে
- User তৈরি করে
- Bootloader Install করে
- Configuration তৈরি করে

Installation চলাকালে—

- Computer বন্ধ করবেন না
- USB খুলবেন না
- Laptop Charger Disconnect করবেন না
- VM Force Stop করবেন না

---

# 78. GRUB কী?

GRUB-এর পূর্ণরূপ—

> GRand Unified Bootloader

GRUB Linux Kernel Load করে এবং Boot Menu প্রদান করতে পারে।

Dual Boot-এ GRUB থেকে Windows ও Linux নির্বাচন করা যায়।

GRUB সাধারণত—

- Kernel নির্বাচন
- Recovery Mode
- Boot Option
- Multiple OS Menu

প্রদান করে।

---

# 79. Installation শেষ হলে

Installer Restart চাইবে।

Physical Computer হলে—

1. Restart করুন
2. প্রয়োজন হলে USB খুলুন
3. Enter চাপুন
4. Disk থেকে Boot হতে দিন

Virtual Machine হলে ISO Virtual Optical Drive থেকে Automatically Eject হতে পারে। না হলে Manually Remove করুন।

---

# 80. প্রথম Login

প্রথম Login-এর পর যাচাই করুন—

- Desktop Load হচ্ছে কি না
- Keyboard কাজ করছে কি না
- Network Connected কি না
- Audio কাজ করছে কি না
- Display Resolution সঠিক কি না
- Date ও Time সঠিক কি না
- Storage Detect হয়েছে কি না

---

# 81. Operating System Information Check

```bash
cat /etc/os-release
```

Kernel Version—

```bash
uname -r
```

Architecture—

```bash
uname -m
```

Hostname—

```bash
hostnamectl
```

---

# 82. Internet Connection Check

IP Address—

```bash
ip addr
```

Default Route—

```bash
ip route
```

Connectivity—

```bash
ping -c 4 8.8.8.8
```

DNS Test—

```bash
ping -c 4 google.com
```

## Analysis

- IP Ping কাজ করে, Domain Ping কাজ করে না → DNS Problem হতে পারে
- কোনো Ping কাজ করে না → Network বা Route Problem হতে পারে

---

# 83. System Update

Ubuntu/Debian—

```bash
sudo apt update
sudo apt upgrade
```

Fedora/Rocky/AlmaLinux—

```bash
sudo dnf update
```

Arch Linux—

```bash
sudo pacman -Syu
```

## কেন Update করবেন?

- Security Patch
- Bug Fix
- Driver Update
- Package Improvement
- Stability

---

# 84. Reboot প্রয়োজন কি না

Ubuntu/Debian-এ Reboot প্রয়োজন কি না দেখার জন্য—

```bash
test -f /var/run/reboot-required && echo "Reboot required"
```

Kernel Update হলে Reboot প্রয়োজন হতে পারে।

---

# 85. Time Zone Check

```bash
timedatectl
```

বাংলাদেশ Time Zone Set—

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

তারপর—

```bash
date
```

---

# 86. Hostname পরিবর্তন

```bash
sudo hostnamectl set-hostname linux-lab
```

যাচাই—

```bash
hostnamectl
```

Production System-এ Hostname পরিবর্তনের আগে Naming Policy অনুসরণ করতে হবে।

---

# 87. Basic Package Install

Ubuntu Desktop Lab-এর জন্য—

```bash
sudo apt install curl wget tree vim git
```

প্রতিটি Package-এর কাজ—

- `curl` — URL থেকে Data Transfer
- `wget` — File Download
- `tree` — Directory Tree
- `vim` — Text Editor
- `git` — Version Control

---

# 88. VirtualBox Guest Additions

Guest Additions VM Experience উন্নত করে।

সুবিধা—

- Better Display Resolution
- Shared Clipboard
- Drag and Drop
- Shared Folder
- Mouse Integration
- Time Synchronization

Ubuntu-তে প্রয়োজনীয় Package—

```bash
sudo apt install build-essential dkms linux-headers-$(uname -r)
```

এরপর VirtualBox Menu থেকে Guest Additions ISO Insert করে Install করা যায়।

> Package ও Procedure VirtualBox Version অনুযায়ী পরিবর্তিত হতে পারে।

---

# 89. VMware Tools

Ubuntu-তে Open VM Tools ব্যবহার করা যায়।

Desktop—

```bash
sudo apt install open-vm-tools open-vm-tools-desktop
```

Server—

```bash
sudo apt install open-vm-tools
```

তারপর Reboot—

```bash
sudo reboot
```

---

# 90. Shared Clipboard Security

Shared Clipboard সুবিধাজনক হলেও Security Lab-এ Risk তৈরি করতে পারে।

বিশেষ করে—

- Malware Analysis
- Suspicious Script
- Untrusted Lab
- Sensitive Password

এই ধরনের Environment-এ Shared Clipboard Disable রাখা ভালো।

---

# 91. VM Snapshot নেওয়া

Clean Installation ও Update শেষ হলে Snapshot নিন।

Snapshot Name—

```text
Ubuntu-Clean-Install
```

Description—

```text
Fresh Ubuntu installation, fully updated, basic tools installed.
```

এরপর Lab Error হলে Snapshot Restore করা যাবে।

---

# 92. Ubuntu Server Installation Overview

Ubuntu Server Installer সাধারণত Text-based Interface ব্যবহার করে।

প্রধান ধাপ—

1. Language নির্বাচন
2. Keyboard Layout
3. Network Configuration
4. Proxy, প্রয়োজন হলে
5. Mirror নির্বাচন
6. Storage Layout
7. User Profile
8. SSH Server নির্বাচন
9. Optional Server Package
10. Installation
11. Reboot

---

# 93. Server Network Configuration

Ubuntu Server Installer DHCP দিয়ে Automatic IP নিতে পারে।

Production Server-এ Static IP প্রয়োজন হতে পারে।

Static Configuration-এর জন্য প্রয়োজন—

- IP Address
- Subnet
- Gateway
- DNS Server

উদাহরণ—

```text
IP Address: 192.168.10.20
Subnet: 192.168.10.0/24
Gateway: 192.168.10.1
DNS: 192.168.10.1, 1.1.1.1
```

Random Value ব্যবহার না করে Network Administrator-এর অনুমোদিত Value ব্যবহার করতে হবে।

---

# 94. OpenSSH Server

Ubuntu Server Installer-এ OpenSSH Server Install Option থাকতে পারে।

SSH দিয়ে Remote Login করা যায়।

## Install

```bash
sudo apt install openssh-server
```

## Status

```bash
sudo systemctl status ssh
```

## IP দেখুন

```bash
ip addr
```

## Remote Connection

```bash
ssh username@server-ip
```

---

# 95. Root Login

Ubuntu সাধারণত Direct Root Login Disable রাখে।

Administrative Command—

```bash
sudo command
```

Root Shell—

```bash
sudo -i
```

কাজ শেষ হলে—

```bash
exit
```

Daily Work Root হিসেবে করা উচিত নয়।

---

# 96. Installation Log

Installation সমস্যা হলে Log গুরুত্বপূর্ণ।

Ubuntu Installer ও System Log Location Version অনুযায়ী ভিন্ন হতে পারে।

Installed System-এ—

```bash
journalctl -b
```

Boot Error—

```bash
journalctl -b -p err
```

Kernel Message—

```bash
dmesg
```

---

# 97. Common Problem: 64-bit Option নেই

VirtualBox-এ শুধু 32-bit Option দেখা গেলে কারণ হতে পারে—

- Hardware Virtualization Disabled
- Hypervisor Conflict
- পুরোনো Processor
- VirtualBox Configuration Problem

## করণীয়

1. BIOS/UEFI-তে VT-x বা AMD-V Enable
2. Task Manager-এ Virtualization Check
3. VirtualBox Update
4. Host Reboot
5. Hypervisor Setting Review

---

# 98. Common Problem: VM খুব ধীর

সম্ভাব্য কারণ—

- RAM কম
- CPU Core কম
- Host Disk Slow
- Host-এর RAM পূর্ণ
- অনেক VM একসঙ্গে চলছে
- Hardware Virtualization Disabled
- Display Setting ভুল

## করণীয়

- VM RAM 4 GB করুন
- CPU 2 Core দিন
- Host Application বন্ধ করুন
- SSD ব্যবহার করুন
- Guest Additions Install করুন
- Snapshot অতিরিক্ত হলে Manage করুন

---

# 99. Common Problem: ISO Boot হচ্ছে না

সম্ভাব্য কারণ—

- ISO Corrupt
- ISO Attach হয়নি
- Boot Order ভুল
- Wrong Architecture
- Bootable USB ভুলভাবে তৈরি
- UEFI/Legacy Mismatch

## করণীয়

1. Checksum Verify
2. ISO Reattach
3. Optical Drive First Boot
4. Correct Architecture Download
5. USB Recreate
6. UEFI Setting Check

---

# 100. Common Problem: No Bootable Medium

VirtualBox Message—

```text
No bootable medium found
```

এর অর্থ VM Boot করার মতো ISO বা Installed OS পাচ্ছে না।

## সমাধান

```text
Settings → Storage → Optical Drive → ISO Attach
```

তারপর VM Restart করুন।

---

# 101. Common Problem: Black Screen

সম্ভাব্য কারণ—

- Display Controller
- Graphics Memory
- 3D Acceleration
- ISO Problem
- Driver Issue
- Secure Boot Conflict
- Hardware Compatibility

## VM-এ করণীয়

- Display Memory বাড়ান
- Graphics Controller পরিবর্তন করুন
- 3D Acceleration Disable বা Enable করে Test
- ISO Verify
- VM Recreate

---

# 102. Common Problem: USB Boot হচ্ছে না

সম্ভাব্য কারণ—

- USB Boot Order নিচে
- Wrong Partition Scheme
- Secure Boot Compatibility
- USB Port Problem
- ISO Corrupt
- USB Write অসম্পূর্ণ

## করণীয়

- Boot Menu থেকে USB নির্বাচন
- UEFI হলে GPT ব্যবহার
- অন্য USB Port Test
- Checksum Verify
- Rufus দিয়ে Recreate
- USB Device Health Check

---

# 103. Common Problem: Installation Freeze

সম্ভাব্য কারণ—

- Bad ISO
- Faulty USB
- RAM Error
- Storage Error
- Graphics Issue
- Power Problem

## করণীয়

- ISO Checksum Verify
- অন্য USB ব্যবহার
- Safe Graphics Mode Test
- Memory Test
- Disk Health Check
- Laptop Charger Connect

---

# 104. Common Problem: Wi-Fi দেখা যাচ্ছে না

সম্ভাব্য কারণ—

- Driver নেই
- Unsupported Adapter
- Airplane Mode
- Hardware Switch Off
- Firmware Package প্রয়োজন

## Basic Check

```bash
ip link
```

Network Device—

```bash
lspci | grep -i network
```

USB Adapter হলে—

```bash
lsusb
```

---

# 105. Common Problem: Disk দেখা যাচ্ছে না

সম্ভাব্য কারণ—

- RAID/VMD Mode
- Storage Controller Driver
- BIOS SATA Setting
- Disk Failure
- VM Disk তৈরি হয়নি
- Encryption

## সতর্কতা

Production বা Windows System-এ SATA/RAID Setting পরিবর্তন করলে Existing OS Boot নাও করতে পারে।

না বুঝে AHCI/RAID পরিবর্তন করবেন না।

---

# 106. Common Problem: GRUB Menu নেই

Single OS হলে GRUB Menu Hidden থাকতে পারে।

Dual Boot-এ Windows Detect না হলে—

```bash
sudo update-grub
```

তবে আগে নিশ্চিত করুন Windows Partition ও EFI Entry ঠিক আছে।

Bootloader Repair করার আগে Backup ও Recovery Option প্রস্তুত রাখুন।

---

# 107. Common Problem: Windows সরাসরি Boot হচ্ছে

সম্ভাব্য কারণ—

- UEFI Boot Order Windows-first
- GRUB Entry পরিবর্তিত
- Windows Update Boot Order বদলেছে
- Linux Bootloader Install হয়নি

## করণীয়

- UEFI Boot Menu Check
- Ubuntu Entry নির্বাচন
- Boot Order পরিবর্তন
- Live USB থেকে Boot Repair
- EFI Partition Verify

---

# 108. Common Problem: Emergency Mode

Linux Emergency Mode-এ গেলে সম্ভাব্য কারণ—

- ভুল `/etc/fstab`
- Missing Disk
- File System Error
- Mount Failure
- Storage Corruption

## Log Check

```bash
journalctl -xb
```

Disk ও Mount Check—

```bash
lsblk
cat /etc/fstab
```

---

# 109. Installation Security Best Practices

- Official ISO ব্যবহার
- Checksum Verify
- Strong Password
- Auto Login Disable
- Full Disk Encryption বিবেচনা
- System Update
- Unnecessary Service Install না করা
- Root Login এড়িয়ে চলা
- Firewall Status Check
- Backup রাখা
- Recovery Key নিরাপদে রাখা
- Default User Name Guessable না রাখা

---

# 110. UFW Firewall Check

Ubuntu-তে—

```bash
sudo ufw status
```

Enable—

```bash
sudo ufw enable
```

> Remote Server-এ Firewall Enable করার আগে SSH Rule Allow করতে হবে, নাহলে Remote Access বন্ধ হয়ে যেতে পারে।

SSH Allow—

```bash
sudo ufw allow OpenSSH
```

---

# 111. Installation Documentation

Professional Practice হিসেবে নিচের তথ্য লিখে রাখুন—

```text
Distribution:
Version:
Architecture:
Installation Date:
Hostname:
Username:
IP Configuration:
Disk Layout:
File System:
Virtualization Platform:
CPU:
RAM:
Disk Size:
Network Mode:
Checksum Verified:
Snapshot Name:
Notes:
```

Password Document-এ Plain Text-এ লিখবেন না।

---

# 112. Example Installation Record

```text
Distribution: Ubuntu Desktop LTS
Architecture: amd64
Hostname: lab-ubuntu-01
Username: student
RAM: 4 GB
CPU: 2 Core
Disk: 40 GB Dynamic
Network: NAT
File System: ext4
Time Zone: Asia/Dhaka
Checksum Verified: Yes
Snapshot: Ubuntu-Clean-Install
```

---

# 113. Practical Lab 01: ISO Verification

## Objective

Download করা ISO সঠিক কি না Verify করা।

## Steps

Windows—

```powershell
Get-FileHash .\linux.iso -Algorithm SHA256
```

Linux—

```bash
sha256sum linux.iso
```

## Expected Result

Generated Hash Official SHA256 Hash-এর সঙ্গে মিলবে।

---

# 114. Practical Lab 02: Ubuntu Desktop VM

## Objective

VirtualBox-এ Ubuntu Desktop Install করা।

## Configuration

```text
RAM: 4 GB
CPU: 2
Disk: 30 GB Dynamic
Network: NAT
```

## Tasks

- VM তৈরি
- ISO Attach
- Ubuntu Install
- User তৈরি
- Time Zone নির্বাচন
- Restart
- First Login

---

# 115. Practical Lab 03: Post-install Verification

নিচের Command চালান—

```bash
whoami
hostname
cat /etc/os-release
uname -r
uname -m
ip addr
ip route
df -h
free -h
timedatectl
```

Output একটি Note File-এ লিখুন।

---

# 116. Practical Lab 04: System Update

Ubuntu/Debian—

```bash
sudo apt update
sudo apt upgrade
```

তারপর—

```bash
apt list --upgradable
```

প্রয়োজনে Reboot—

```bash
sudo reboot
```

---

# 117. Practical Lab 05: Basic Tools

```bash
sudo apt install tree curl wget vim git
```

Verification—

```bash
tree --version
curl --version
git --version
```

---

# 118. Practical Lab 06: Snapshot

Snapshot নিন—

```text
Name: Ubuntu-Clean-Updated
Description: Clean Ubuntu installation with updates and basic tools.
```

তারপর একটি Test File তৈরি করুন—

```bash
touch snapshot-test.txt
```

Snapshot Restore করে File আছে কি না দেখুন।

---

# 119. Practical Lab 07: Ubuntu Server

একটি নতুন VM তৈরি করুন—

```text
RAM: 2 GB
CPU: 2
Disk: 25 GB
Network: NAT
```

Tasks—

- Ubuntu Server Install
- OpenSSH নির্বাচন
- User তৈরি
- IP Check
- SSH Service Check

---

# 120. Practice Tasks

## Task 01

BIOS ও UEFI-এর পাঁচটি পার্থক্য লিখুন।

## Task 02

ISO Checksum Verify করার কারণ লিখুন।

## Task 03

VirtualBox-এ Ubuntu VM তৈরি করুন।

## Task 04

NAT ও Bridged Network-এর পার্থক্য লিখুন।

## Task 05

Root, Home, EFI ও Swap-এর কাজ লিখুন।

## Task 06

Fixed ও Dynamically Allocated Disk তুলনা করুন।

## Task 07

Dual Boot-এর পাঁচটি ঝুঁকি লিখুন।

## Task 08

Installation-এর পর System Update করুন।

## Task 09

Ubuntu Clean Install Snapshot নিন।

## Task 10

Installation Documentation তৈরি করুন।

---

# 121. Important Terms

| Term | অর্থ |
|---|---|
| ISO | Operating System Installation Image |
| Checksum | File Integrity যাচাইয়ের Digital Fingerprint |
| BIOS | পুরোনো Firmware Interface |
| UEFI | আধুনিক Firmware Interface |
| Secure Boot | Trusted Bootloader যাচাই ব্যবস্থা |
| Legacy Boot | পুরোনো BIOS-compatible Boot Mode |
| Host OS | Virtualization Software চালানো মূল OS |
| Guest OS | Virtual Machine-এর ভেতরের OS |
| VM | Software-based Virtual Computer |
| Hypervisor | Virtual Machine পরিচালনাকারী Software |
| GPT | আধুনিক Partition Table |
| MBR | পুরোনো Partition Table |
| Partition | Disk-এর Logical অংশ |
| Mount Point | File System Tree-তে Partition-এর অবস্থান |
| Root Partition | Linux-এর প্রধান `/` File System |
| EFI Partition | UEFI Boot File রাখার Partition |
| Swap | RAM-এর সহায়ক Disk Space |
| GRUB | Linux Bootloader |
| LVM | Flexible Logical Storage Management |
| Snapshot | VM-এর Saved State |
| Dual Boot | একই Computer-এ একাধিক OS |
| Live USB | Install ছাড়া USB থেকে Linux চালানো |

---

# 122. Module Summary

এই মডিউলে আমরা শিখেছি—

- Beginner-এর জন্য Virtual Machine নিরাপদ Learning Method
- Linux Install করতে সঠিক ISO ও Architecture নির্বাচন করতে হয়
- Official Source থেকে ISO Download করা উচিত
- SHA256 Checksum ISO Integrity Verify করে
- UEFI আধুনিক এবং GPT Support করে
- Secure Boot Trusted Bootloader যাচাই করে
- Rufus, Ventoy ও Etcher দিয়ে Bootable USB তৈরি করা যায়
- VirtualBox ও VMware Linux Lab-এর জন্য ব্যবহার করা যায়
- NAT Beginner-এর জন্য, Bridged Server Lab-এর জন্য উপযোগী
- Root Partition `/` Linux-এর প্রধান File System
- EFI Partition UEFI Boot-এর জন্য প্রয়োজন
- Swap RAM-এর সহায়ক হিসেবে কাজ করে
- Automatic Partitioning Beginner-এর জন্য সহজ
- Dual Boot-এর আগে Backup ও Recovery Key প্রয়োজন
- Installation-এর পর Update, Time Zone, Network ও Hostname Verify করতে হয়
- Snapshot Lab Recovery সহজ করে
- Common Boot Error Log ও Configuration দেখে Troubleshoot করা যায়

---

# 123. Multiple Choice Questions

## MCQ 01

Beginner-এর জন্য Linux শেখার সবচেয়ে নিরাপদ Installation Method কোনটি?

A. Production Server  
B. Virtual Machine  
C. Primary Disk Format  
D. BIOS Update  

**সঠিক উত্তর:** B. Virtual Machine

---

## MCQ 02

ISO File-এর Integrity যাচাই করতে কী ব্যবহার করা হয়?

A. Hostname  
B. Checksum  
C. Username  
D. Partition Label  

**সঠিক উত্তর:** B. Checksum

---

## MCQ 03

নতুন Computer-এ সাধারণত কোন Firmware ব্যবহৃত হয়?

A. UEFI  
B. DOS  
C. FTP  
D. SSH  

**সঠিক উত্তর:** A. UEFI

---

## MCQ 04

Linux Root Partition-এর Mount Point কোনটি?

A. `/root/user`  
B. `/`  
C. `/disk`  
D. `C:\`  

**সঠিক উত্তর:** B. `/`

---

## MCQ 05

UEFI System-এ Boot File সাধারণত কোথায় থাকে?

A. Swap Partition  
B. EFI System Partition  
C. Home Partition  
D. Temporary Partition  

**সঠিক উত্তর:** B. EFI System Partition

---

## MCQ 06

VirtualBox-এর কোন Network Mode Beginner-এর জন্য সাধারণত সহজ?

A. NAT  
B. Internal Network  
C. No Network  
D. Serial Network  

**সঠিক উত্তর:** A. NAT

---

## MCQ 07

VM-এর নির্দিষ্ট State Save করাকে কী বলে?

A. Partition  
B. Snapshot  
C. Repository  
D. Package  

**সঠিক উত্তর:** B. Snapshot

---

## MCQ 08

GRUB কী?

A. Text Editor  
B. Bootloader  
C. Package Manager  
D. Firewall  

**সঠিক উত্তর:** B. Bootloader

---

## MCQ 09

Swap-এর প্রধান কাজ কী?

A. User তৈরি করা  
B. RAM-এর সহায়ক Storage হিসেবে কাজ করা  
C. Internet Speed বাড়ানো  
D. BIOS Update করা  

**সঠিক উত্তর:** B. RAM-এর সহায়ক Storage হিসেবে কাজ করা

---

## MCQ 10

Physical Installation-এর আগে সবচেয়ে গুরুত্বপূর্ণ কাজ কোনটি?

A. Wallpaper পরিবর্তন  
B. Important Data Backup  
C. Browser Install  
D. Username Delete  

**সঠিক উত্তর:** B. Important Data Backup

---

# 124. Interview Questions and Answers

## Interview Question 01: Linux ISO কী?

**উত্তর:**  
Linux ISO হলো একটি Disk Image File, যার মধ্যে Linux Operating System Install বা Live Mode-এ চালানোর প্রয়োজনীয় File থাকে। এটি Virtual Machine, Bootable USB বা DVD-এর মাধ্যমে ব্যবহার করা যায়।

---

## Interview Question 02: ISO Checksum কেন Verify করা হয়?

**উত্তর:**  
Checksum Verify করে নিশ্চিত হওয়া যায় যে Download করা ISO Corrupt, অসম্পূর্ণ বা পরিবর্তিত হয়নি। Generated SHA256 Hash Official Hash-এর সঙ্গে মিললে File Integrity নিশ্চিত হয়।

---

## Interview Question 03: BIOS এবং UEFI-এর পার্থক্য কী?

**উত্তর:**  
BIOS পুরোনো Firmware Interface এবং সাধারণত MBR ব্যবহার করে। UEFI আধুনিক, GPT ও বড় Disk Support করে, দ্রুত Boot দেয় এবং Secure Boot Feature প্রদান করে।

---

## Interview Question 04: Host OS এবং Guest OS কী?

**উত্তর:**  
Host OS হলো Physical Computer-এর মূল Operating System, যেখানে Virtualization Software চলে। Guest OS হলো Virtual Machine-এর ভেতরে Install করা Operating System।

---

## Interview Question 05: NAT ও Bridged Network-এর পার্থক্য কী?

**উত্তর:**  
NAT Mode-এ VM Host-এর মাধ্যমে Internet ব্যবহার করে এবং সাধারণত LAN থেকে সরাসরি Access করা যায় না। Bridged Mode-এ VM Network-এর আলাদা Device হিসেবে Router থেকে নিজস্ব LAN IP পায়।

---

## Interview Question 06: Root Partition কী?

**উত্তর:**  
Root Partition-এর Mount Point `/`। এটি Linux File System-এর প্রধান অংশ, যেখানে System File, Configuration, Application, Library এবং অন্যান্য Directory থাকে।

---

## Interview Question 07: Swap কী?

**উত্তর:**  
Swap হলো Disk-এর একটি Area বা File, যা RAM-এর সহায়ক হিসেবে ব্যবহৃত হয়। Memory Pressure হলে Inactive Data Swap-এ রাখা যেতে পারে। Hibernation-এর ক্ষেত্রেও Swap প্রয়োজন হতে পারে।

---

## Interview Question 08: GRUB কী কাজ করে?

**উত্তর:**  
GRUB একটি Bootloader। এটি Linux Kernel Load করে, Boot Option প্রদান করে এবং Dual Boot System-এ একাধিক Operating System নির্বাচন করার Menu দেখাতে পারে।

---

## Interview Question 09: Dual Boot-এর প্রধান ঝুঁকি কী?

**উত্তর:**  
ভুল Partition নির্বাচন করে Data Loss, Bootloader Error, BitLocker Recovery Prompt, Windows Update-এর পর Boot Order পরিবর্তন এবং File System Conflict হতে পারে। তাই Backup ও Recovery Plan প্রয়োজন।

---

## Interview Question 10: Installation-এর পর প্রথমে কী কী যাচাই করবেন?

**উত্তর:**  
Distribution Version, Kernel, Hostname, IP Address, Internet, Date-Time, Disk Usage, Memory, Update Status, Driver, Display, Audio এবং Security Update যাচাই করা উচিত।

---

# 125. Final Review Questions

1. Virtual Machine কেন Beginner-এর জন্য নিরাপদ?
2. ISO Checksum কীভাবে Verify করবেন?
3. BIOS ও UEFI-এর পার্থক্য কী?
4. Secure Boot কী?
5. GPT ও MBR-এর পার্থক্য কী?
6. Root, Home, EFI ও Swap-এর কাজ কী?
7. NAT ও Bridged Network কোথায় ব্যবহার করবেন?
8. Snapshot কেন গুরুত্বপূর্ণ?
9. Dual Boot-এর আগে কী প্রস্তুতি প্রয়োজন?
10. Installation-এর পর কী কী Configuration করবেন?

---

# ✅ Module Completion Checklist

- [ ] Linux Installation Method বুঝেছি
- [ ] সঠিক ISO নির্বাচন করতে পারি
- [ ] SHA256 Checksum Verify করতে পারি
- [ ] BIOS ও UEFI-এর পার্থক্য জানি
- [ ] Secure Boot-এর কাজ বুঝি
- [ ] Bootable USB তৈরির প্রক্রিয়া জানি
- [ ] VirtualBox-এ VM তৈরি করতে পারি
- [ ] NAT ও Bridged Network বুঝি
- [ ] Root, EFI, Home ও Swap Partition বুঝি
- [ ] Ubuntu Desktop Install করতে পারি
- [ ] Ubuntu Server Installation Flow জানি
- [ ] Installation-এর পর Update করতে পারি
- [ ] Snapshot নিতে পারি
- [ ] Common Installation Error Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 04: Linux Desktop Environment

পরবর্তী মডিউলে আমরা শিখব—

- Desktop Environment কী
- GNOME, KDE Plasma, XFCE ও Cinnamon
- Linux Desktop Interface
- Application Menu
- File Manager
- System Settings
- Software Center
- Terminal খোলা
- Keyboard Shortcut
- Shutdown, Restart, Logout ও Lock
- Desktop Environment নির্বাচন

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../02_module/02_module.md) | [Next Module ⏩](../04_module/04_module.md)

</div>
