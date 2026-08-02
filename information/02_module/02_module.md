# Module 02: Linux Distributions

<div align="center">

## 🐧 Linux Distribution বা Distro পরিচিতি

### সহজ ভাষায় Debian, Ubuntu, Fedora, RHEL, Rocky Linux, AlmaLinux, Arch Linux ও Kali Linux

**Course:** Linux Basic  
**Module:** 02  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Kernel একা একটি সম্পূর্ণ ব্যবহারযোগ্য Operating System নয়। Kernel-এর সঙ্গে Shell, Command, Library, Package Manager, Installer, Desktop Environment, Configuration Tool এবং Application যুক্ত করে একটি সম্পূর্ণ Linux Operating System তৈরি করা হয়। এই সম্পূর্ণ System-কে Linux Distribution বা সংক্ষেপে Linux Distro বলা হয়।

এই মডিউলে আমরা শিখব—

- Linux Distribution কী
- Linux Distribution কেন প্রয়োজন
- Distribution Family কী
- Debian-based, Red Hat-based এবং Arch-based Distribution
- Ubuntu, Debian, Fedora, RHEL, Rocky Linux, AlmaLinux, Linux Mint, Arch Linux ও Kali Linux
- Package Manager কী
- APT, DNF, YUM, Pacman এবং Zypper
- Stable, Rolling Release ও Fixed Release
- LTS Version কী
- Desktop, Server, Security ও Lightweight Distribution
- নিজের কাজের জন্য সঠিক Distribution নির্বাচন

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Linux Distribution-এর সংজ্ঞা দিতে পারবেন
- Kernel ও Distribution-এর পার্থক্য বুঝতে পারবেন
- Distribution Family ব্যাখ্যা করতে পারবেন
- Debian-based এবং Red Hat-based Distribution চিনতে পারবেন
- Package Manager-এর ভূমিকা বুঝতে পারবেন
- APT, DNF, YUM, Pacman এবং Zypper সম্পর্কে জানতে পারবেন
- LTS, Stable এবং Rolling Release বুঝতে পারবেন
- Desktop ও Server Distribution-এর পার্থক্য বুঝতে পারবেন
- Cybersecurity Distribution-এর ব্যবহার বুঝতে পারবেন
- নিজের প্রয়োজন অনুযায়ী Linux Distribution নির্বাচন করতে পারবেন

---

# 1. Linux Distribution কী?

Linux Distribution হলো Linux Kernel-এর সঙ্গে প্রয়োজনীয় System Software, Library, Command, Package Manager এবং Application যুক্ত করে তৈরি সম্পূর্ণ Operating System।

সহজ সূত্র—

```text
Linux Distribution =
Linux Kernel
+ GNU Tools
+ System Libraries
+ Shell
+ Package Manager
+ Installer
+ Configuration Tools
+ Applications
```

## সহজ উদাহরণ

ধরুন Linux Kernel হলো একটি গাড়ির Engine।

শুধু Engine দিয়ে গাড়ি চালানো যায় না। আরও প্রয়োজন—

- চাকা
- Steering
- Brake
- Seat
- Body
- Fuel System
- Dashboard

সবকিছু একত্রিত হলে সম্পূর্ণ গাড়ি তৈরি হয়।

একইভাবে Linux Kernel-এর সঙ্গে প্রয়োজনীয় Software ও Tools যুক্ত হলে Linux Distribution তৈরি হয়।

---

# 2. Kernel এবং Distribution-এর পার্থক্য

| বিষয় | Linux Kernel | Linux Distribution |
|---|---|---|
| কাজ | Hardware Resource পরিচালনা | সম্পূর্ণ Operating System প্রদান |
| অন্তর্ভুক্ত বিষয় | Process, Memory, Driver, Network, File System | Kernel, Shell, Package Manager, Tools, Application |
| ব্যবহারযোগ্যতা | একা সাধারণ User-এর জন্য যথেষ্ট নয় | Install করে সরাসরি ব্যবহার করা যায় |
| উদাহরণ | Linux Kernel 6.x | Ubuntu, Debian, Fedora |
| নিয়ন্ত্রণ | Kernel Developer Community | Community বা Company |

## উদাহরণ

Ubuntu একটি Linux Distribution।

Ubuntu-এর মধ্যে থাকে—

- Linux Kernel
- Bash Shell
- APT Package Manager
- systemd
- GNU Utilities
- Ubuntu Installer
- GNOME Desktop
- Network Tools
- Security Tools

---

# 3. Linux Distribution কেন প্রয়োজন?

সব User-এর প্রয়োজন এক নয়।

একজন Student-এর প্রয়োজন Desktop এবং Learning Tool।

একজন Server Administrator-এর প্রয়োজন Stability এবং Security।

একজন Cybersecurity Professional-এর প্রয়োজন Security Testing Tool।

একজন DevOps Engineer-এর প্রয়োজন Container, Automation ও Cloud Support।

এই ভিন্ন প্রয়োজনের জন্য বিভিন্ন Linux Distribution তৈরি করা হয়েছে।

## Distribution তৈরির কারণ

- আলাদা Target User
- আলাদা Package Manager
- আলাদা Desktop Environment
- আলাদা Release Model
- আলাদা Security Policy
- আলাদা Hardware Support
- আলাদা Software Collection
- আলাদা Enterprise Support
- আলাদা System Philosophy

---

# 4. Linux Distribution Family কী?

অনেক Linux Distribution অন্য একটি Distribution-এর ওপর ভিত্তি করে তৈরি হয়।

একই Parent Distribution থেকে তৈরি Distribution-গুলোর সমষ্টিকে Distribution Family বলা যায়।

প্রধান Linux Family—

1. Debian Family
2. Red Hat Family
3. Arch Family
4. SUSE Family
5. Gentoo Family
6. Independent Distribution

<div align="center">

![Linux Distribution Family Tree](../../Assets/Images/linux_distribution_family_tree.png)

</div>

---

# 5. Debian Family

Debian Linux বিশ্বের অন্যতম পুরোনো ও গুরুত্বপূর্ণ Linux Distribution।

Debian-এর ওপর ভিত্তি করে অনেক জনপ্রিয় Distribution তৈরি হয়েছে।

## Debian Family Tree

```text
Debian
├── Ubuntu
│   ├── Linux Mint
│   ├── Pop!_OS
│   ├── Zorin OS
│   └── Elementary OS
├── Kali Linux
├── Parrot OS
└── MX Linux
```

## Debian Family-এর বৈশিষ্ট্য

- Stable
- বড় Software Repository
- APT Package Manager
- `.deb` Package Format
- Server ও Desktop উভয়ের জন্য উপযোগী
- বড় Community
- Documentation সমৃদ্ধ

---

# 6. Debian Linux

**Debian** একটি Community-driven, Free এবং Stable Linux Distribution।

Debian ১৯৯৩ সালে Ian Murdock শুরু করেন।

## Debian-এর বৈশিষ্ট্য

- Stability-এর জন্য বিখ্যাত
- বড় Package Repository
- Server-এর জন্য জনপ্রিয়
- Free Software Policy অনুসরণ করে
- দীর্ঘমেয়াদি ব্যবহারযোগ্য
- অনেক Distribution-এর Parent

## Debian Release Branch

Debian সাধারণত তিনটি প্রধান Branch ব্যবহার করে—

### Stable

Production ও Server-এর জন্য উপযুক্ত।

### Testing

পরবর্তী Stable Version-এর Package থাকে।

### Unstable

নতুন Package দ্রুত পাওয়া যায়। এটি সাধারণত Developer ও Advanced User-এর জন্য।

Debian Unstable-এর Codename—

```text
Sid
```

## Package Manager

```bash
apt
apt-get
dpkg
```

## Package Install

```bash
sudo apt update
sudo apt install nginx
```

## কার জন্য উপযুক্ত?

- Server Administrator
- Intermediate Linux User
- Stable System প্রয়োজন এমন User
- Developer
- Learning Lab

---

# 7. Ubuntu Linux

Ubuntu হলো Debian-এর ওপর ভিত্তি করে তৈরি একটি জনপ্রিয় Linux Distribution।

Ubuntu তৈরি ও পরিচালনা করে Canonical।

Ubuntu Desktop, Server, Cloud এবং IoT Environment-এ ব্যবহৃত হয়।

## Ubuntu-এর বৈশিষ্ট্য

- Beginner-friendly
- সহজ Installer
- বড় Community
- ভালো Documentation
- Hardware Support ভালো
- Desktop ও Server Version আছে
- Cloud Platform-এ জনপ্রিয়
- LTS Release পাওয়া যায়

## Ubuntu Edition

- Ubuntu Desktop
- Ubuntu Server
- Ubuntu Core
- Ubuntu Cloud Image

## Ubuntu Flavour

Ubuntu-এর বিভিন্ন Desktop Environment-ভিত্তিক Version আছে।

- Kubuntu — KDE Plasma
- Xubuntu — XFCE
- Lubuntu — LXQt
- Ubuntu MATE — MATE
- Ubuntu Budgie — Budgie

## Package Manager

```bash
apt
apt-get
dpkg
snap
```

## Package Install

```bash
sudo apt update
sudo apt install apache2
```

## কার জন্য উপযুক্ত?

- Beginner
- Student
- Developer
- Server Administrator
- Cloud Engineer
- DevOps Engineer

---

# 8. Ubuntu LTS কী?

LTS-এর পূর্ণরূপ—

> Long Term Support

LTS Version দীর্ঘ সময় Security Update এবং Maintenance Support পায়।

Ubuntu সাধারণত প্রতি দুই বছর পর একটি LTS Version প্রকাশ করে।

## LTS Version-এর সুবিধা

- দীর্ঘ Support
- Stable Package
- Production Server-এর জন্য ভালো
- কম Upgrade প্রয়োজন
- Enterprise Environment-এ গ্রহণযোগ্য

## Non-LTS বা Interim Release

Interim Release-এ নতুন Feature দ্রুত পাওয়া যায়, কিন্তু Support সময় কম।

## কোনটি ব্যবহার করবেন?

Production এবং Learning-এর জন্য সাধারণত Ubuntu LTS ভালো নির্বাচন।

---

# 9. Linux Mint

Linux Mint সাধারণত Ubuntu-এর ওপর ভিত্তি করে তৈরি একটি Desktop-focused Linux Distribution।

এটি Windows থেকে Linux-এ আসা নতুন User-এর জন্য জনপ্রিয়।

## Linux Mint-এর বৈশিষ্ট্য

- Beginner-friendly
- Windows-এর মতো Desktop Experience
- Multimedia Support
- সহজ Software Manager
- Stable
- Low Learning Curve

## Desktop Edition

- Cinnamon
- MATE
- XFCE

## কার জন্য উপযুক্ত?

- Beginner
- Home User
- Windows থেকে Linux-এ আসা User
- পুরোনো Computer-এর User

---

# 10. Kali Linux

Kali Linux Debian-এর ওপর ভিত্তি করে তৈরি একটি Security-focused Linux Distribution।

এটি Offensive Security পরিচালনা করে।

## Kali Linux-এর ব্যবহার

- Penetration Testing
- Vulnerability Assessment
- Network Security Testing
- Digital Forensics
- Web Application Testing
- Wireless Security Testing
- Security Research

## Kali Linux-এর বৈশিষ্ট্য

- অনেক Security Tool Pre-installed
- Live Boot Support
- Virtual Machine Image
- ARM Support
- Forensics Mode
- Security Lab-এর জন্য উপযোগী

## গুরুত্বপূর্ণ সতর্কতা

Kali Linux সাধারণ Beginner Desktop Operating System হিসেবে তৈরি নয়।

এটি অনুমোদিত Security Testing ও Learning Lab-এর জন্য ব্যবহার করা উচিত।

## কার জন্য উপযুক্ত?

- Penetration Tester
- Security Researcher
- Cybersecurity Student
- Red Team Professional

---

# 11. Red Hat Family

Red Hat Family Enterprise Server, Data Center এবং Production Environment-এ অত্যন্ত জনপ্রিয়।

## Red Hat Family Tree

```text
Fedora
   ↓
CentOS Stream
   ↓
Red Hat Enterprise Linux
   ├── Rocky Linux
   └── AlmaLinux
```

এই Flow সম্পূর্ণ Parent-Child Model নয়; এটি Development ও Compatibility Relationship বোঝাতে ব্যবহৃত হয়েছে।

## Red Hat Family-এর বৈশিষ্ট্য

- Enterprise-focused
- RPM Package Format
- DNF বা YUM Package Manager
- SELinux Support
- Server ও Data Center-এ জনপ্রিয়
- Commercial Support পাওয়া যায়
- Certification Path শক্তিশালী

---

# 12. Fedora Linux

Fedora হলো একটি Community-driven Linux Distribution, যা Red Hat Sponsor করে।

Fedora-তে নতুন Technology দ্রুত যুক্ত হয়।

## Fedora-এর বৈশিষ্ট্য

- Latest Software
- Developer-friendly
- Modern Desktop
- New Linux Feature
- Strong Security
- SELinux Default
- Red Hat Ecosystem শেখার জন্য ভালো

## Fedora Edition

- Fedora Workstation
- Fedora Server
- Fedora IoT
- Fedora CoreOS

## Package Manager

```bash
dnf
rpm
```

## Package Install

```bash
sudo dnf install nginx
```

## কার জন্য উপযুক্ত?

- Developer
- Intermediate User
- Red Hat Technology Learner
- Modern Desktop User
- System Administrator

---

# 13. Red Hat Enterprise Linux

Red Hat Enterprise Linux বা RHEL একটি Commercial Enterprise Linux Distribution।

এটি Red Hat তৈরি ও Support করে।

## RHEL-এর বৈশিষ্ট্য

- Enterprise Stability
- Long-term Support
- Vendor Support
- Security Update
- Certification
- Enterprise Hardware Support
- Compliance Support
- Production Data Center-এর জন্য উপযোগী

## RHEL কোথায় ব্যবহৃত হয়?

- Bank
- Telecom
- Government
- Enterprise Data Center
- ERP Server
- Database Server
- Application Server
- Cloud Infrastructure

## Package Manager

```bash
dnf
yum
rpm
```

## কার জন্য উপযুক্ত?

- Enterprise System Administrator
- Production Server
- Corporate Data Center
- RHEL Certification Candidate

---

# 14. Rocky Linux

Rocky Linux একটি Community Enterprise Linux Distribution।

এটি RHEL-এর সঙ্গে Binary-compatible হওয়ার লক্ষ্য নিয়ে তৈরি।

Rocky Linux-এর নাম এসেছে CentOS-এর Co-founder Rocky McGaugh-এর নাম থেকে।

## Rocky Linux-এর বৈশিষ্ট্য

- Enterprise-focused
- RHEL-compatible
- Free
- Stable
- Long-term Support
- Server-এর জন্য উপযুক্ত
- Corporate Environment-এ ব্যবহারযোগ্য

## Package Manager

```bash
dnf
yum
rpm
```

## Package Install

```bash
sudo dnf install httpd
```

## কার জন্য উপযুক্ত?

- Server Administrator
- RHEL Practice
- Enterprise Lab
- Production Server
- Data Center

---

# 15. AlmaLinux

AlmaLinux একটি Free, Community-owned Enterprise Linux Distribution।

এটিও RHEL-compatible Environment দেওয়ার লক্ষ্য নিয়ে তৈরি।

## AlmaLinux-এর বৈশিষ্ট্য

- Enterprise Grade
- Stable
- RHEL-compatible
- Free
- Community-managed
- Cloud ও Hosting Environment-এ জনপ্রিয়
- Long-term Support

## Package Manager

```bash
dnf
yum
rpm
```

## কার জন্য উপযুক্ত?

- Hosting Provider
- Enterprise Server
- RHEL Alternative User
- System Administrator
- Cloud Server

---

# 16. CentOS কী?

CentOS আগে RHEL-এর Free Community Rebuild হিসেবে পরিচিত ছিল।

বর্তমানে CentOS Stream RHEL-এর Development Process-এর অংশ হিসেবে কাজ করে।

## CentOS Stream কী?

CentOS Stream হলো Fedora এবং RHEL-এর মাঝামাঝি একটি Continuous Delivery Distribution।

সহজ Flow—

```text
Fedora → CentOS Stream → RHEL
```

Fedora-তে নতুন Feature আগে আসে।

CentOS Stream-এ RHEL-এর পরবর্তী Update-এর Preview পাওয়া যায়।

RHEL-এ Enterprise-tested Package প্রকাশিত হয়।

## কার জন্য উপযুক্ত?

- RHEL Development Ecosystem শেখা
- Application Testing
- Red Hat Platform Development
- Future RHEL Change Test

---

# 17. RPM Package Format

Red Hat Family সাধারণত RPM Package Format ব্যবহার করে।

RPM-এর পূর্ণরূপ—

> RPM Package Manager

Package File সাধারণত `.rpm` Extension ব্যবহার করে।

## RPM Command

```bash
rpm -qa
```

Installed Package List দেখাবে।

```bash
rpm -q nginx
```

নির্দিষ্ট Package Install আছে কি না দেখাবে।

## DNF কেন প্রয়োজন?

`rpm` Low-level Package Tool।

DNF Dependency Resolve করে, Repository থেকে Package Download করে এবং Install করে।

---

# 18. DNF এবং YUM-এর পার্থক্য

YUM দীর্ঘ সময় Red Hat Family-এর জনপ্রিয় Package Manager ছিল।

নতুন RHEL-based System-এ DNF প্রধান Package Manager।

## DNF-এর সুবিধা

- দ্রুত Dependency Resolution
- উন্নত Performance
- Better API
- কম Memory Usage
- Modern Package Management

অনেক System-এ `yum` Command DNF-এর Compatibility Link হিসেবে কাজ করে।

## উদাহরণ

```bash
sudo dnf update
sudo dnf install nginx
sudo dnf remove nginx
sudo dnf search nginx
```

---

# 19. Arch Family

Arch Linux একটি Independent, Lightweight এবং Highly Customizable Linux Distribution।

Arch-এর ওপর ভিত্তি করে তৈরি Distribution—

```text
Arch Linux
├── Manjaro
├── EndeavourOS
└── Garuda Linux
```

## Arch Family-এর বৈশিষ্ট্য

- Rolling Release
- Latest Package
- Minimal Installation
- User Control বেশি
- Pacman Package Manager
- Arch User Repository
- Advanced User-এর জন্য উপযুক্ত

---

# 20. Arch Linux

Arch Linux “Keep It Simple” Philosophy অনুসরণ করে।

এটি সাধারণত Minimal Base System দেয়। User নিজের প্রয়োজন অনুযায়ী System তৈরি করে।

## Arch Linux-এর বৈশিষ্ট্য

- Rolling Release
- Latest Software
- Minimal
- Highly Customizable
- Excellent Documentation
- Manual Installation
- Advanced Learning

## Package Manager

```bash
pacman
```

## Package Install

```bash
sudo pacman -S nginx
```

## System Update

```bash
sudo pacman -Syu
```

## কার জন্য উপযুক্ত?

- Advanced User
- Linux Internals Learner
- Custom System Builder
- Latest Software User

---

# 21. Manjaro Linux

Manjaro Arch Linux-এর ওপর ভিত্তি করে তৈরি একটি User-friendly Distribution।

## Manjaro-এর বৈশিষ্ট্য

- Arch-based
- Graphical Installer
- Desktop-ready
- Rolling Release
- Hardware Detection
- Pacman Support
- Beginner-friendly Arch Experience

## সতর্কতা

Rolling Release হওয়ায় Update-এর আগে Documentation ও Community Notice দেখা ভালো।

---

# 22. SUSE Family

SUSE Family Enterprise Server ও Professional Environment-এ ব্যবহৃত হয়।

প্রধান Distribution—

- openSUSE Leap
- openSUSE Tumbleweed
- SUSE Linux Enterprise Server

## Package Manager

```bash
zypper
rpm
```

## Package Install

```bash
sudo zypper install nginx
```

---

# 23. openSUSE Leap

openSUSE Leap Stable Release Model ব্যবহার করে।

## বৈশিষ্ট্য

- Stable
- Enterprise Technology
- YaST Administration Tool
- Server ও Desktop Support
- Fixed Release

---

# 24. openSUSE Tumbleweed

Tumbleweed একটি Rolling Release Distribution।

## বৈশিষ্ট্য

- Latest Package
- Frequent Update
- Modern Kernel
- Developer-friendly
- Automated Testing

---

# 25. Independent Linux Distribution

সব Distribution অন্য Distribution-এর ওপর ভিত্তি করে তৈরি নয়।

কিছু Distribution Independent।

উদাহরণ—

- Arch Linux
- Gentoo
- Slackware
- Alpine Linux
- Solus

---

# 26. Alpine Linux

Alpine Linux একটি Lightweight এবং Security-focused Linux Distribution।

এটি Container Environment-এ খুব জনপ্রিয়।

## Alpine Linux-এর বৈশিষ্ট্য

- ছোট Image Size
- musl libc
- BusyBox
- Security-focused
- Container-friendly
- Fast Boot

## Package Manager

```bash
apk
```

## Package Install

```bash
apk add nginx
```

## কার জন্য উপযুক্ত?

- Docker Container
- Minimal Server
- Embedded Environment
- Security-focused Deployment

---

# 27. Gentoo Linux

Gentoo একটি Source-based Linux Distribution।

এখানে Package অনেক সময় Source Code থেকে Compile করা হয়।

## বৈশিষ্ট্য

- High Customization
- Source-based Package
- Performance Tuning
- Advanced User
- Portage Package Manager

## Package Manager

```bash
emerge
```

Gentoo Beginner-এর জন্য সাধারণত কঠিন।

---

# 28. Slackware Linux

Slackware সবচেয়ে পুরোনো সক্রিয় Linux Distribution-গুলোর একটি।

## বৈশিষ্ট্য

- Simple Design
- Unix-like Experience
- Manual Configuration
- Stable
- Advanced User-focused

---

# 29. Package কী?

Package হলো Software-এর Installable Bundle।

একটি Package-এর মধ্যে থাকতে পারে—

- Executable File
- Library
- Configuration File
- Documentation
- Dependency Information
- Installation Script
- Version Information

## উদাহরণ

Nginx Package Install করলে পাওয়া যেতে পারে—

- Nginx Binary
- Default Configuration
- Service File
- Documentation
- Log Directory

---

# 30. Package Manager কী?

Package Manager হলো এমন Tool, যা Software Install, Update, Remove এবং Manage করে।

## Package Manager-এর কাজ

- Repository Search
- Package Download
- Dependency Resolve
- Package Install
- Package Update
- Package Remove
- Version Tracking
- Security Update

## প্রধান Package Manager

| Distribution Family | Package Manager | Package Format |
|---|---|---|
| Debian/Ubuntu | APT, dpkg | `.deb` |
| RHEL/Fedora | DNF, YUM, RPM | `.rpm` |
| Arch | Pacman | Arch Package |
| SUSE | Zypper, RPM | `.rpm` |
| Alpine | APK | `.apk` |
| Gentoo | Portage/Emerge | Source-based |

---

# 31. Repository কী?

Repository হলো Software Package-এর Online বা Local সংগ্রহস্থল।

Package Manager Repository থেকে Package খুঁজে, Download এবং Install করে।

## Repository-এর সুবিধা

- Trusted Software Source
- Version Control
- Dependency Management
- Security Update
- Centralized Package Management
- Digital Signature Verification

## Ubuntu Repository Type

- Main
- Universe
- Restricted
- Multiverse

---

# 32. APT Package Manager

APT-এর পূর্ণরূপ—

> Advanced Package Tool

Debian ও Ubuntu Family-তে APT ব্যবহৃত হয়।

## Repository Update

```bash
sudo apt update
```

## Installed Package Upgrade

```bash
sudo apt upgrade
```

## Package Install

```bash
sudo apt install nginx
```

## Package Remove

```bash
sudo apt remove nginx
```

## Package Search

```bash
apt search nginx
```

## Package Information

```bash
apt show nginx
```

---

# 33. dpkg কী?

`dpkg` Debian Family-এর Low-level Package Tool।

এটি Local `.deb` Package Install বা Query করতে ব্যবহৃত হয়।

## Installed Package List

```bash
dpkg -l
```

## Local Package Install

```bash
sudo dpkg -i package.deb
```

## Package Remove

```bash
sudo dpkg -r package-name
```

APT সাধারণত Dependency ভালোভাবে Handle করে, কিন্তু `dpkg` Low-level Operation করে।

---

# 34. Pacman Package Manager

Pacman Arch Linux-এর Package Manager।

## Repository Update ও System Upgrade

```bash
sudo pacman -Syu
```

## Package Install

```bash
sudo pacman -S nginx
```

## Package Remove

```bash
sudo pacman -R nginx
```

## Package Search

```bash
pacman -Ss nginx
```

---

# 35. AUR কী?

AUR-এর পূর্ণরূপ—

> Arch User Repository

এটি Arch Community-maintained Build Script Repository।

AUR Official Package Repository নয়।

AUR Package ব্যবহার করার আগে Source ও Build Script Review করা উচিত।

---

# 36. Fixed Release কী?

Fixed Release Model-এ নির্দিষ্ট Version নির্দিষ্ট সময় পর প্রকাশিত হয়।

উদাহরণ—

- Ubuntu
- Debian Stable
- Fedora
- RHEL
- Rocky Linux
- AlmaLinux

## সুবিধা

- Predictable
- Stable
- Production-friendly
- Testing সহজ
- Support Lifecycle নির্ধারিত

## সীমাবদ্ধতা

- কিছু Package পুরোনো হতে পারে
- নতুন Feature পেতে Version Upgrade লাগতে পারে

---

# 37. Rolling Release কী?

Rolling Release Distribution-এ আলাদা বড় Version Upgrade-এর পরিবর্তে নিয়মিত Update-এর মাধ্যমে System নতুন থাকে।

উদাহরণ—

- Arch Linux
- Manjaro
- openSUSE Tumbleweed
- Gentoo

## সুবিধা

- Latest Package
- Latest Kernel
- নতুন Feature দ্রুত পাওয়া যায়
- বড় Version Reinstall কম

## সীমাবদ্ধতা

- Update Risk বেশি হতে পারে
- Compatibility Issue হতে পারে
- Regular Maintenance প্রয়োজন
- Production Server-এর জন্য সবসময় সেরা নয়

---

# 38. Stable, Testing এবং Unstable

## Stable

ভালোভাবে Tested এবং Production-এর জন্য উপযুক্ত।

## Testing

পরবর্তী Stable Version-এর Package থাকে।

## Unstable

নতুন Package দ্রুত আসে, কিন্তু Bug হওয়ার সম্ভাবনা বেশি।

## নির্বাচন

| ব্যবহার | উপযুক্ত Branch |
|---|---|
| Production Server | Stable |
| Desktop Testing | Testing |
| Development ও Package Test | Unstable |
| Beginner Learning | Stable বা LTS |

---

# 39. Distribution Versioning

Distribution Version বিভিন্নভাবে প্রকাশিত হয়।

## Date-based Version

Ubuntu সাধারণত Year.Month Format ব্যবহার করে।

উদাহরণ—

```text
24.04
```

এখানে—

- 24 = 2024
- 04 = April

## Major Version

RHEL-এর মতো Distribution Major Version ব্যবহার করে।

উদাহরণ—

```text
RHEL 9
```

## Codename

Distribution Version-এর Codename থাকতে পারে।

উদাহরণ—

- Ubuntu Jammy Jellyfish
- Debian Bookworm

---

# 40. End of Life বা EOL কী?

EOL-এর পূর্ণরূপ—

> End of Life

কোনো Distribution Version-এর Support Period শেষ হলে সেটি EOL হয়।

EOL হওয়ার পর সাধারণত—

- Security Update বন্ধ হয়
- Bug Fix বন্ধ হয়
- Official Support বন্ধ হয়
- Repository পরিবর্তিত হতে পারে

## কেন গুরুত্বপূর্ণ?

EOL System ব্যবহার করলে Security Risk বাড়ে।

Production System-এ Supported Version ব্যবহার করা উচিত।

---

# 41. Desktop Distribution কী?

Desktop Distribution সাধারণ User-এর Laptop ও Desktop-এর জন্য তৈরি।

এতে থাকে—

- GUI
- Browser
- File Manager
- Office Tool
- Multimedia Support
- Software Center

## উদাহরণ

- Ubuntu Desktop
- Linux Mint
- Fedora Workstation
- Zorin OS
- Pop!_OS

---

# 42. Server Distribution কী?

Server Distribution Service Hosting ও Data Center-এর জন্য তৈরি।

## বৈশিষ্ট্য

- Stability
- Security Update
- Long Support
- CLI Management
- Server Package
- Remote Administration
- Monitoring Support

## উদাহরণ

- Ubuntu Server
- Debian
- RHEL
- Rocky Linux
- AlmaLinux
- SUSE Linux Enterprise Server

---

# 43. Security Distribution কী?

Security Distribution Cybersecurity Testing, Research ও Forensics-এর জন্য তৈরি।

## উদাহরণ

- Kali Linux
- Parrot Security OS
- BlackArch
- Security Onion

## ব্যবহারের ধরন

- Penetration Testing
- Digital Forensics
- Network Monitoring
- Threat Hunting
- Malware Analysis
- Vulnerability Assessment

## নৈতিক ব্যবহার

Security Distribution শুধুমাত্র—

- নিজের Lab
- অনুমোদিত System
- Training Environment
- Professional Engagement

এ ব্যবহার করা উচিত।

---

# 44. Lightweight Distribution কী?

Lightweight Distribution কম RAM, CPU এবং Storage ব্যবহার করে।

## উদাহরণ

- Lubuntu
- Xubuntu
- Puppy Linux
- Alpine Linux
- AntiX
- Linux Lite

## কার জন্য?

- পুরোনো Computer
- Low-resource Virtual Machine
- Embedded Device
- Minimal Server
- Container

---

# 45. Live Linux কী?

Live Linux Install না করেও USB বা DVD থেকে চালানো যায়।

## সুবিধা

- Install-এর আগে Test
- Data Recovery
- Troubleshooting
- Security Lab
- Portable Environment

## উদাহরণ

Ubuntu Live USB, Kali Live USB।

## সীমাবদ্ধতা

Persistent Storage না থাকলে Restart-এর পর Data হারাতে পারে।

---

# 46. Linux ISO File কী?

ISO File হলো Operating System Installation Image।

ISO File ব্যবহার করে—

- Bootable USB তৈরি করা যায়
- Virtual Machine Install করা যায়
- DVD তৈরি করা যায়
- Live Environment চালানো যায়

## নিরাপত্তা

Official Website থেকে ISO Download করা উচিত।

Checksum Verify করা ভালো।

---

# 47. Checksum কী?

Checksum Download করা File পরিবর্তিত বা Corrupt হয়েছে কি না যাচাই করতে সাহায্য করে।

সাধারণ Checksum—

- SHA256
- SHA512

## Linux Command

```bash
sha256sum linux-image.iso
```

Output Official Website-এর Checksum-এর সঙ্গে মিলাতে হবে।

---

# 48. Distribution নির্বাচন করার আগে প্রশ্ন

নিজেকে নিচের প্রশ্নগুলো করুন—

1. আমি Beginner নাকি Advanced User?
2. Desktop নাকি Server ব্যবহার করব?
3. Stability নাকি Latest Software প্রয়োজন?
4. Enterprise Support প্রয়োজন কি?
5. আমার Hardware কতটা শক্তিশালী?
6. কোন Package Manager শিখতে চাই?
7. Cybersecurity Lab নাকি Daily Use?
8. Long-term Support দরকার কি?
9. Community Documentation কেমন?
10. Production Environment-এ ব্যবহার হবে কি?

---

# 49. কাজ অনুযায়ী Distribution নির্বাচন

## Beginner Desktop

প্রস্তাবিত—

- Ubuntu LTS
- Linux Mint
- Zorin OS

## Linux Learning

প্রস্তাবিত—

- Ubuntu
- Debian
- Fedora

## Server Administration

প্রস্তাবিত—

- Ubuntu Server LTS
- Debian
- Rocky Linux
- AlmaLinux
- RHEL

## Enterprise Career

প্রস্তাবিত—

- RHEL
- Rocky Linux
- AlmaLinux
- Fedora

## DevOps ও Cloud

প্রস্তাবিত—

- Ubuntu Server
- Debian
- Rocky Linux
- Amazon Linux

## Cybersecurity

প্রস্তাবিত—

- Ubuntu বা Debian দিয়ে Linux শেখা
- Kali Linux Security Lab-এর জন্য
- Security Onion Blue Team Lab-এর জন্য

## পুরোনো Computer

প্রস্তাবিত—

- Linux Mint XFCE
- Xubuntu
- Lubuntu
- AntiX

## Advanced Customization

প্রস্তাবিত—

- Arch Linux
- Gentoo

## Container

প্রস্তাবিত—

- Alpine Linux
- Debian Slim
- Ubuntu Minimal

---

# 50. Beginner-এর জন্য Kali Linux কি ভালো?

Daily Learning Operating System হিসেবে Kali Linux সাধারণত Beginner-এর জন্য সেরা নয়।

কারণ—

- এটি Security Testing-focused
- অনেক Tool Pre-installed
- Daily Desktop Learning-এর জন্য Optimized নয়
- ভুল Tool ব্যবহারে Security ও Legal Risk হতে পারে
- Basic Linux Concept শেখার আগে Tool Dependency তৈরি হতে পারে

Beginner-এর জন্য ভালো পথ—

```text
Ubuntu/Linux Mint
        ↓
Linux Command
        ↓
Networking
        ↓
Security Fundamentals
        ↓
Kali Linux Lab
```

---

# 51. Ubuntu এবং Kali Linux-এর তুলনা

| বিষয় | Ubuntu | Kali Linux |
|---|---|---|
| মূল উদ্দেশ্য | General Desktop, Server, Cloud | Security Testing |
| Beginner-friendly | হ্যাঁ | সীমিত |
| Daily Use | উপযুক্ত | Primary উদ্দেশ্য নয় |
| Security Tool | প্রয়োজন অনুযায়ী Install | অনেক Tool Pre-installed |
| Stability | LTS Version Stable | Rolling Model |
| Target User | সাধারণ User, Developer, Admin | Security Professional |

---

# 52. Ubuntu Server এবং Rocky Linux তুলনা

| বিষয় | Ubuntu Server | Rocky Linux |
|---|---|---|
| Family | Debian | Red Hat |
| Package Manager | APT | DNF |
| Package Format | `.deb` | `.rpm` |
| Learning Curve | Beginner-friendly | Enterprise-focused |
| Cloud Use | অত্যন্ত জনপ্রিয় | জনপ্রিয় |
| Enterprise Career | Ubuntu Ecosystem | RHEL Ecosystem |
| Configuration | Debian-style | Red Hat-style |
| Security Tool | AppArmor | SELinux |

---

# 53. AppArmor এবং SELinux

## AppArmor

Ubuntu ও SUSE Family-তে বেশি ব্যবহৃত একটি Mandatory Access Control System।

## SELinux

Red Hat Family-তে বেশি ব্যবহৃত Security Framework।

SELinux-এর পূর্ণরূপ—

> Security-Enhanced Linux

উভয়টি Application ও Process-এর Access সীমাবদ্ধ করতে সাহায্য করে।

---

# 54. Distribution Information দেখার Command

বর্তমান Distribution দেখতে—

```bash
cat /etc/os-release
```

উদাহরণ Output—

```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
ID_LIKE=debian
```

## Hostname ও OS Information

```bash
hostnamectl
```

## Kernel Version

```bash
uname -r
```

## Architecture

```bash
uname -m
```

---

# 55. Package Manager শনাক্ত করা

## APT আছে কি না

```bash
which apt
```

## DNF আছে কি না

```bash
which dnf
```

## Pacman আছে কি না

```bash
which pacman
```

## Zypper আছে কি না

```bash
which zypper
```

---

# 56. বাস্তব উদাহরণ: একই Software ভিন্ন Distribution-এ Install

Nginx Install করতে—

## Ubuntu/Debian

```bash
sudo apt update
sudo apt install nginx
```

## Fedora/Rocky/AlmaLinux

```bash
sudo dnf install nginx
```

## Arch Linux

```bash
sudo pacman -S nginx
```

## openSUSE

```bash
sudo zypper install nginx
```

## Alpine Linux

```bash
sudo apk add nginx
```

Software একই, কিন্তু Package Manager ও Command ভিন্ন।

---

# 57. Distribution পরিবর্তন করলে কী পরিবর্তিত হয়?

Distribution পরিবর্তন করলে নিচের বিষয়গুলো পরিবর্তিত হতে পারে—

- Package Manager
- Package Name
- Configuration File Location
- Default Firewall
- Default Security Framework
- Desktop Environment
- Service Name
- Release Cycle
- Repository
- Support Policy

## উদাহরণ: Apache Package Name

Ubuntu/Debian—

```text
apache2
```

RHEL/Rocky/AlmaLinux—

```text
httpd
```

---

# 58. Binary Compatibility কী?

Binary Compatibility বলতে বোঝায় একটি Distribution-এর জন্য Compile করা Software অন্য Compatible Distribution-এ একইভাবে চলতে পারে।

Rocky Linux ও AlmaLinux RHEL-এর সঙ্গে Compatibility বজায় রাখার চেষ্টা করে।

তবে Production Deployment-এর আগে সবসময় Application Vendor Support যাচাই করা উচিত।

---

# 59. Community Support এবং Commercial Support

## Community Support

- Forum
- Wiki
- Documentation
- Discussion Board
- Community Chat
- Issue Tracker

## Commercial Support

- Vendor Ticket
- SLA
- Certified Update
- Enterprise Consulting
- Phone Support
- Security Advisory
- Compliance Guidance

## উদাহরণ

Ubuntu Community Free Support দেয়।

Canonical Paid Ubuntu Pro Support দেয়।

Red Hat RHEL-এর জন্য Subscription Support দেয়।

---

# 60. Distribution নির্বাচন নিয়ে সাধারণ ভুল

## 60.1 শুধু সুন্দর Desktop দেখে নির্বাচন

শুধু Interface নয়, Support ও Package Availability-ও দেখতে হবে।

## 60.2 Beginner হয়েও Advanced Distribution নেওয়া

Arch বা Gentoo দিয়ে শুরু করলে শেখার গতি কমে যেতে পারে।

## 60.3 Production-এ Rolling Release ব্যবহার

Business Requirement না বুঝে Rolling Release Production-এ ব্যবহার ঝুঁকিপূর্ণ হতে পারে।

## 60.4 EOL Version ব্যবহার

Security Update বন্ধ হয়ে গেলে Risk বাড়ে।

## 60.5 Unofficial ISO Download

Malware বা Modified Image-এর ঝুঁকি থাকে।

## 60.6 Kali Linux-কে Daily OS ধরা

Security Tool Distribution এবং General Desktop Distribution-এর উদ্দেশ্য আলাদা।

---

# 61. Recommended Learning Path

## Phase 01: Basic Linux

```text
Ubuntu LTS বা Linux Mint
```

## Phase 02: Server Administration

```text
Ubuntu Server + Rocky Linux
```

## Phase 03: Enterprise Linux

```text
RHEL Ecosystem
```

## Phase 04: Advanced Linux

```text
Arch Linux বা Debian Minimal
```

## Phase 05: Security Lab

```text
Kali Linux + Security Onion
```

---

# 62. Practical Lab 01: Distribution Information

নিচের Command চালান—

```bash
cat /etc/os-release
uname -r
uname -m
hostnamectl
```

নিচের তথ্য লিখুন—

- Distribution Name
- Version
- Kernel Version
- Architecture
- Hostname

---

# 63. Practical Lab 02: Package Manager Identify

নিচের Command চালান—

```bash
which apt
which dnf
which yum
which pacman
which zypper
which apk
```

যে Command Path দেখাবে, সেটি আপনার System-এ পাওয়া গেছে।

---

# 64. Practical Lab 03: Package Search

Ubuntu/Debian হলে—

```bash
apt search tree
```

Fedora/Rocky হলে—

```bash
dnf search tree
```

Arch হলে—

```bash
pacman -Ss tree
```

---

# 65. Practical Lab 04: Package Install

Ubuntu/Debian—

```bash
sudo apt update
sudo apt install tree
```

Rocky/Fedora—

```bash
sudo dnf install tree
```

Install হওয়ার পর—

```bash
tree --version
```

---

# 66. Practical Lab 05: Distribution Comparison

একটি Table তৈরি করুন—

| বিষয় | Ubuntu | Rocky Linux | Kali Linux |
|---|---|---|---|
| Family | | | |
| Package Manager | | | |
| Primary Use | | | |
| Release Model | | | |
| Beginner-friendly | | | |

নিজে তথ্য পূরণ করুন।

---

# 67. Important Terms

| Term | অর্থ |
|---|---|
| Distribution | Kernel ও Software নিয়ে তৈরি সম্পূর্ণ Linux OS |
| Distro | Distribution-এর সংক্ষিপ্ত রূপ |
| Package | Installable Software Bundle |
| Repository | Package সংগ্রহস্থল |
| Package Manager | Software Install ও Update Tool |
| LTS | Long Term Support |
| Fixed Release | নির্দিষ্ট Version-ভিত্তিক Release |
| Rolling Release | Continuous Update Model |
| EOL | End of Life |
| Stable | ভালোভাবে Tested Release |
| Testing | পরবর্তী Stable-এর Candidate Package |
| Unstable | দ্রুত পরিবর্তনশীল নতুন Package |
| Binary Compatibility | Compile করা Software Compatibility |
| ISO | Operating System Installation Image |
| Checksum | File Integrity যাচাই করার Value |

---

# 68. Module Summary

এই মডিউলে আমরা শিখেছি—

- Linux Kernel একা সম্পূর্ণ Operating System নয়
- Kernel, GNU Tool, Package Manager ও Application মিলে Distribution তৈরি হয়
- Debian Family-তে Ubuntu, Linux Mint এবং Kali Linux রয়েছে
- Red Hat Family-তে Fedora, RHEL, Rocky Linux ও AlmaLinux গুরুত্বপূর্ণ
- Arch Linux Rolling Release এবং Highly Customizable
- SUSE Family Zypper Package Manager ব্যবহার করে
- Debian Family `.deb` এবং APT ব্যবহার করে
- Red Hat Family `.rpm` এবং DNF ব্যবহার করে
- Arch Linux Pacman ব্যবহার করে
- Fixed Release Stability দেয়
- Rolling Release Latest Software দেয়
- LTS Production ও Long-term Learning-এর জন্য ভালো
- EOL Version Security Risk তৈরি করে
- কাজ অনুযায়ী সঠিক Distribution নির্বাচন করা জরুরি
- Beginner-এর জন্য Ubuntu LTS বা Linux Mint ভালো
- Enterprise Linux শেখার জন্য Rocky Linux বা RHEL উপযোগী
- Security Lab-এর জন্য Kali Linux ব্যবহার করা যায়

---

# 69. Practice Tasks

## Task 01

Linux Distribution-এর সংজ্ঞা নিজের ভাষায় লিখুন।

## Task 02

Kernel ও Distribution-এর পাঁচটি পার্থক্য লিখুন।

## Task 03

Debian Family-এর পাঁচটি Distribution লিখুন।

## Task 04

Red Hat Family-এর চারটি Distribution লিখুন।

## Task 05

APT, DNF এবং Pacman-এর একটি করে Install Command লিখুন।

## Task 06

Fixed Release ও Rolling Release-এর পার্থক্য লিখুন।

## Task 07

নিজের জন্য একটি Distribution নির্বাচন করুন এবং কারণ লিখুন।

## Task 08

`/etc/os-release` File দেখে আপনার Distribution-এর তথ্য লিখুন।

## Task 09

LTS এবং EOL-এর অর্থ লিখুন।

## Task 10

Kali Linux কেন Beginner Daily OS হিসেবে সেরা নয়, ব্যাখ্যা করুন।

---

# 70. Multiple Choice Questions

## MCQ 01

Linux Distribution কী?

A. শুধু Linux Kernel  
B. Kernel ও প্রয়োজনীয় Software নিয়ে তৈরি সম্পূর্ণ OS  
C. শুধু একটি Shell  
D. শুধু Package Manager  

**সঠিক উত্তর:** B. Kernel ও প্রয়োজনীয় Software নিয়ে তৈরি সম্পূর্ণ OS

---

## MCQ 02

Ubuntu কোন Distribution-এর ওপর ভিত্তি করে তৈরি?

A. Fedora  
B. Debian  
C. Arch Linux  
D. SUSE  

**সঠিক উত্তর:** B. Debian

---

## MCQ 03

Red Hat Family-এর প্রধান Package Manager কোনটি?

A. APT  
B. Pacman  
C. DNF  
D. APK  

**সঠিক উত্তর:** C. DNF

---

## MCQ 04

Debian Family সাধারণত কোন Package Format ব্যবহার করে?

A. `.rpm`  
B. `.deb`  
C. `.exe`  
D. `.msi`  

**সঠিক উত্তর:** B. `.deb`

---

## MCQ 05

Arch Linux কোন Release Model ব্যবহার করে?

A. Fixed Release  
B. Rolling Release  
C. Annual Release  
D. No Release  

**সঠিক উত্তর:** B. Rolling Release

---

## MCQ 06

LTS-এর পূর্ণরূপ কী?

A. Linux Testing System  
B. Long Term Support  
C. Local Tool Service  
D. Latest Technology System  

**সঠিক উত্তর:** B. Long Term Support

---

## MCQ 07

Kali Linux-এর প্রধান উদ্দেশ্য কী?

A. Gaming  
B. Office Work  
C. Security Testing  
D. Accounting  

**সঠিক উত্তর:** C. Security Testing

---

## MCQ 08

Rocky Linux কোন Ecosystem-এর সঙ্গে সম্পর্কিত?

A. Arch  
B. Red Hat  
C. Debian  
D. Gentoo  

**সঠিক উত্তর:** B. Red Hat

---

## MCQ 09

Package Repository কী?

A. Hardware Driver  
B. Software Package-এর সংগ্রহস্থল  
C. User Account  
D. File System Partition  

**সঠিক উত্তর:** B. Software Package-এর সংগ্রহস্থল

---

## MCQ 10

EOL Version ব্যবহার করলে প্রধান ঝুঁকি কী?

A. Keyboard কাজ করবে না  
B. Security Update বন্ধ হতে পারে  
C. Monitor বড় হয়ে যাবে  
D. Internet Speed বাড়বে  

**সঠিক উত্তর:** B. Security Update বন্ধ হতে পারে

---

# 71. Interview Questions and Answers

## Interview Question 01: Linux Distribution কী?

**উত্তর:**  
Linux Kernel-এর সঙ্গে GNU Tools, System Library, Shell, Package Manager, Installer, Configuration Tool এবং Application যুক্ত করে তৈরি সম্পূর্ণ Operating System-কে Linux Distribution বলা হয়।

---

## Interview Question 02: Ubuntu এবং Debian-এর সম্পর্ক কী?

**উত্তর:**  
Ubuntu Debian-এর ওপর ভিত্তি করে তৈরি একটি Linux Distribution। Ubuntu Debian Package Format ও APT Package Manager ব্যবহার করে, তবে এর নিজস্ব Repository, Release Cycle, Installer এবং Support Policy রয়েছে।

---

## Interview Question 03: APT এবং DNF-এর মধ্যে পার্থক্য কী?

**উত্তর:**  
APT Debian ও Ubuntu Family-তে ব্যবহৃত হয় এবং সাধারণত `.deb` Package পরিচালনা করে। DNF Fedora, RHEL, Rocky Linux ও AlmaLinux Family-তে ব্যবহৃত হয় এবং `.rpm` Package পরিচালনা করে।

---

## Interview Question 04: Fixed Release এবং Rolling Release কী?

**উত্তর:**  
Fixed Release-এ নির্দিষ্ট Version নির্দিষ্ট সময় পর প্রকাশিত হয় এবং Stability বেশি থাকে। Rolling Release-এ নিয়মিত Update-এর মাধ্যমে System সবসময় নতুন থাকে, কিন্তু Update Risk তুলনামূলক বেশি হতে পারে।

---

## Interview Question 05: LTS Version কী?

**উত্তর:**  
LTS অর্থ Long Term Support। এই Version দীর্ঘ সময় Security Update, Bug Fix এবং Maintenance Support পায়। Production ও Stable Environment-এর জন্য LTS Version ভালো।

---

## Interview Question 06: Rocky Linux এবং RHEL-এর সম্পর্ক কী?

**উত্তর:**  
Rocky Linux একটি Community Enterprise Linux Distribution, যা RHEL-compatible Environment দেওয়ার লক্ষ্য নিয়ে তৈরি। এটি RHEL Ecosystem শেখা ও Enterprise Server চালানোর জন্য ব্যবহার করা যায়।

---

## Interview Question 07: Kali Linux কেন সাধারণ Desktop Distribution নয়?

**উত্তর:**  
Kali Linux Security Testing ও Penetration Testing-এর জন্য তৈরি। এতে অনেক Security Tool Pre-installed থাকে এবং এর Configuration Security Professional-এর কাজকে কেন্দ্র করে। তাই Beginner Daily Desktop Use-এর জন্য Ubuntu বা Linux Mint বেশি উপযোগী।

---

## Interview Question 08: Package Manager কী কাজ করে?

**উত্তর:**  
Package Manager Repository থেকে Software খোঁজে, Download করে, Dependency Resolve করে, Install, Update ও Remove করে এবং Package Version Track করে।

---

## Interview Question 09: EOL কী এবং কেন গুরুত্বপূর্ণ?

**উত্তর:**  
EOL অর্থ End of Life। কোনো Version EOL হলে Official Security Update ও Support বন্ধ হয়ে যায়। Production System-এ EOL Version ব্যবহার করলে Vulnerability ও Compliance Risk বাড়ে।

---

## Interview Question 10: Beginner-এর জন্য কোন Linux Distribution ভালো এবং কেন?

**উত্তর:**  
Ubuntu LTS বা Linux Mint Beginner-এর জন্য ভালো। এগুলোর Installer সহজ, Documentation বড়, Community Support শক্তিশালী, Hardware Support ভালো এবং Package Install করা সহজ।

---

# 72. Final Review Questions

1. Linux Distribution কী?
2. Kernel ও Distribution-এর পার্থক্য কী?
3. Debian Family-এর প্রধান Distribution কোনগুলো?
4. Red Hat Family-এর প্রধান Distribution কোনগুলো?
5. Ubuntu LTS কেন গুরুত্বপূর্ণ?
6. Package Manager কী?
7. APT ও DNF-এর পার্থক্য কী?
8. Rolling Release-এর সুবিধা ও ঝুঁকি কী?
9. EOL Version কেন ব্যবহার করা উচিত নয়?
10. নিজের কাজ অনুযায়ী Distribution কীভাবে নির্বাচন করবেন?

---

# ✅ Module Completion Checklist

- [ ] Linux Distribution-এর সংজ্ঞা দিতে পারি
- [ ] Kernel ও Distribution-এর পার্থক্য বুঝি
- [ ] Debian Family চিনতে পারি
- [ ] Red Hat Family চিনতে পারি
- [ ] Arch ও SUSE Family সম্পর্কে জানি
- [ ] Package Manager-এর কাজ বুঝি
- [ ] APT, DNF ও Pacman-এর Basic Command জানি
- [ ] LTS ও EOL বুঝি
- [ ] Fixed ও Rolling Release-এর পার্থক্য জানি
- [ ] Desktop, Server ও Security Distribution বুঝি
- [ ] নিজের জন্য Distribution নির্বাচন করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 03: Linux Installation

পরবর্তী মডিউলে আমরা শিখব—

- Linux Installation-এর প্রস্তুতি
- ISO File Download
- Checksum Verification
- BIOS ও UEFI
- Bootable USB তৈরি
- VirtualBox ও VMware
- Virtual Machine তৈরি
- Ubuntu Installation
- Disk Partition
- Root, Home ও Swap
- Installation-এর পর Basic Configuration

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../01_module/01_module.md) | [Next Module ⏩](../03_module/03_module.md)

</div>
