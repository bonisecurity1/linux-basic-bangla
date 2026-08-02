# Module 01: Introduction to Linux

<div align="center">

## 🐧 Linux-এর সাথে প্রথম পরিচয়

### সহজ ভাষায় Linux, Unix, Open Source, Kernel ও Linux Architecture

**Course:** Linux Basic  
**Module:** 01  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

এই মডিউলে আমরা Linux সম্পর্কে একেবারে শুরু থেকে জানব। Linux কী, কেন তৈরি হয়েছিল, কোথায় ব্যবহার করা হয়, Linux Kernel কীভাবে কাজ করে, Linux এবং Unix-এর মধ্যে পার্থক্য কী, Open Source বলতে কী বোঝায়—এসব বিষয় সহজ ভাষায় আলোচনা করা হবে।

এই অধ্যায়টি এমনভাবে লেখা হয়েছে যেন—

- নতুন শিক্ষার্থী Linux সম্পর্কে প্রথম ধারণা নিতে পারে
- IT Student মূল ধারণাগুলো পরিষ্কারভাবে বুঝতে পারে
- System Administrator Linux-এর ভিতরের গঠন বুঝতে পারে
- Cybersecurity ও DevOps শিক্ষার্থী ভবিষ্যৎ কোর্সের ভিত্তি তৈরি করতে পারে
- Interview প্রস্তুতির জন্য গুরুত্বপূর্ণ প্রশ্ন ও উত্তর শিখতে পারে

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Linux কী তা নিজের ভাষায় ব্যাখ্যা করতে পারবেন
- Operating System-এর কাজ বুঝতে পারবেন
- Linux-এর ইতিহাসের গুরুত্বপূর্ণ ধাপগুলো জানতে পারবেন
- Unix ও Linux-এর পার্থক্য বুঝতে পারবেন
- Open Source Software কী তা ব্যাখ্যা করতে পারবেন
- Linux Kernel-এর কাজ বুঝতে পারবেন
- Linux System Architecture চিনতে পারবেন
- Desktop Linux ও Server Linux-এর পার্থক্য জানতে পারবেন
- Linux-এর সুবিধা ও সীমাবদ্ধতা বুঝতে পারবেন
- Linux-ভিত্তিক Career সম্পর্কে প্রাথমিক ধারণা পাবেন

---

# 1. Operating System কী?

Linux বোঝার আগে Operating System বা OS কী, তা জানা প্রয়োজন।

**Operating System** হলো এমন একটি System Software, যা Computer-এর Hardware এবং User/Application-এর মধ্যে যোগাযোগ তৈরি করে।

সহজভাবে বললে—

> Operating System হলো Computer-এর Manager।

আপনি যখন Computer-এ কোনো Software চালান, File Save করেন, Internet ব্যবহার করেন অথবা Printer দিয়ে Print করেন—Operating System সেই কাজগুলো পরিচালনা করে।

## Operating System-এর প্রধান কাজ

Operating System সাধারণত নিচের কাজগুলো করে—

1. CPU পরিচালনা করা
2. RAM বা Memory পরিচালনা করা
3. File ও Folder পরিচালনা করা
4. Disk এবং Storage পরিচালনা করা
5. Keyboard, Mouse, Printer, Network Card ইত্যাদি Device পরিচালনা করা
6. User Account ও Permission নিয়ন্ত্রণ করা
7. Application চালানোর Environment তৈরি করা
8. System Security বজায় রাখা

## উদাহরণ

জনপ্রিয় Operating System—

- Microsoft Windows
- Linux
- macOS
- Android
- iOS
- Unix

## সহজ উদাহরণ

ধরুন একটি Restaurant আছে।

- Customer হলো User
- Waiter হলো Application
- Kitchen হলো Hardware
- Manager হলো Operating System

Customer সরাসরি Kitchen-এ গিয়ে খাবার তৈরি করে না। সে Waiter-কে Order দেয়। Waiter সেই Order Manager এবং Kitchen-এর মাধ্যমে সম্পন্ন করে।

ঠিক একইভাবে User সরাসরি CPU, RAM বা Disk নিয়ন্ত্রণ করে না। Operating System এই কাজগুলো পরিচালনা করে।

---

# 2. Linux কী?

**Linux** হলো একটি Free এবং Open Source Operating System Family, যা Linux Kernel-এর ওপর ভিত্তি করে তৈরি।

প্রযুক্তিগতভাবে Linux বলতে মূলত **Linux Kernel** বোঝায়। তবে সাধারণভাবে Linux বললে আমরা Linux Kernel-এর সঙ্গে বিভিন্ন Software, Command, Library এবং Tools মিলিয়ে তৈরি সম্পূর্ণ Operating System বুঝি।

উদাহরণ—

- Ubuntu
- Debian
- Fedora
- Rocky Linux
- AlmaLinux
- Red Hat Enterprise Linux
- Linux Mint
- Kali Linux
- Arch Linux

এগুলো প্রত্যেকটি Linux Distribution বা Linux Distro।

## Linux-এর সহজ সংজ্ঞা

> Linux হলো একটি নিরাপদ, স্থিতিশীল, শক্তিশালী এবং Open Source Operating System, যা Desktop, Server, Cloud, Mobile, Network Device এবং Supercomputer-এ ব্যবহার করা হয়।

## Linux কি শুধুই Command Line?

না।

Linux দুইভাবে ব্যবহার করা যায়—

### 1. Graphical User Interface বা GUI

যেখানে Mouse, Window, Icon এবং Menu ব্যবহার করা হয়।

উদাহরণ—

- Ubuntu Desktop
- Linux Mint
- Fedora Workstation

### 2. Command Line Interface বা CLI

যেখানে Terminal-এ Command লিখে কাজ করা হয়।

উদাহরণ—

```bash
pwd
ls
cd
mkdir
```

Server Environment-এ সাধারণত CLI বেশি ব্যবহার করা হয়, কারণ এটি দ্রুত, কম Resource ব্যবহার করে এবং Remote Administration-এর জন্য সুবিধাজনক।

---

# 3. Linux নামটি কীভাবে এসেছে?

Linux নামটি এসেছে এর Creator **Linus Torvalds**-এর নাম এবং Unix শব্দের সমন্বয় থেকে।

সাধারণভাবে বলা হয়—

```text
Linus + Unix = Linux
```

তবে Linux নামটি প্রথমে Linus Torvalds নিজে ব্যবহার করতে চাননি। তিনি Project-এর নাম দিতে চেয়েছিলেন **Freax**।

Freax শব্দটি এসেছে—

- Free
- Freak
- Unix

পরে FTP Server-এর Administrator Ari Lemmke Project Directory-এর নাম Linux রাখেন। এরপর Linux নামটিই জনপ্রিয় হয়ে যায়।

---

# 4. Linux-এর ইতিহাস

Linux-এর ইতিহাস বুঝতে হলে Unix-এর ইতিহাস থেকে শুরু করতে হবে।

## 4.1 Unix-এর শুরু

১৯৬০-এর দশকের শেষ দিকে Bell Labs-এ Ken Thompson, Dennis Ritchie এবং তাদের সহকর্মীরা Unix Operating System তৈরি করেন।

Unix-এর গুরুত্বপূর্ণ বৈশিষ্ট্য ছিল—

- Multiuser
- Multitasking
- Portable
- Stable
- Powerful Command Line
- Hierarchical File System

Unix প্রথমে Assembly Language-এ তৈরি হয়েছিল। পরে Dennis Ritchie-এর তৈরি C Programming Language ব্যবহার করে Unix পুনরায় লেখা হয়। ফলে এটি বিভিন্ন Hardware Platform-এ ব্যবহার করা সহজ হয়।

## 4.2 GNU Project

১৯৮৩ সালে Richard Stallman **GNU Project** শুরু করেন।

GNU-এর পূর্ণরূপ—

> GNU's Not Unix

GNU Project-এর উদ্দেশ্য ছিল একটি সম্পূর্ণ Free Unix-like Operating System তৈরি করা।

GNU Project অনেক গুরুত্বপূর্ণ Software তৈরি করে—

- Bash Shell
- GCC Compiler
- GNU Core Utilities
- GNU Debugger
- Text Processing Tools
- File Management Commands

কিন্তু GNU Project-এর একটি সম্পূর্ণ কার্যকর Kernel তখনও প্রস্তুত ছিল না।

## 4.3 Linux Kernel-এর জন্ম

১৯৯১ সালে Finland-এর University Student **Linus Torvalds** নিজের Personal Computer-এর জন্য একটি Unix-like Kernel তৈরি শুরু করেন।

তিনি Minix Operating System ব্যবহার করতেন, কিন্তু Minix-এর কিছু সীমাবদ্ধতা তার পছন্দ হয়নি। তাই তিনি নিজের Kernel তৈরি করেন।

১৯৯১ সালের ২৫ আগস্ট তিনি একটি Online Newsgroup-এ Project সম্পর্কে ঘোষণা দেন।

প্রথম Linux Kernel Version ছিল—

```text
Linux 0.01
```

## 4.4 GNU এবং Linux একসঙ্গে

Linux Kernel এবং GNU Tools একত্রিত হয়ে একটি সম্পূর্ণ Operating System তৈরি করে।

এ কারণে অনেকেই সম্পূর্ণ System-কে—

```text
GNU/Linux
```

বলে থাকেন।

প্রায়োগিকভাবে সাধারণ ব্যবহারকারীরা একে শুধু Linux বলে।

## 4.5 Linux-এর বিকাশ

Linux দ্রুত জনপ্রিয় হয়, কারণ—

- Source Code উন্মুক্ত ছিল
- Developer-রা Code পরিবর্তন করতে পারত
- Community Contribution সম্ভব ছিল
- বিভিন্ন Hardware-এ চালানো যেত
- Server-এর জন্য এটি Stable ছিল
- License Fee প্রয়োজন হতো না

বর্তমানে Linux ব্যবহার করা হয়—

- Web Server
- Cloud Platform
- Android Phone
- Router
- Firewall
- Smart TV
- IoT Device
- Supercomputer
- Cybersecurity Lab
- DevOps Environment
- Container Platform
- Enterprise Data Center

---

# 5. Linux কি Unix?

Linux এবং Unix দেখতে ও ব্যবহারে অনেকটা একই ধরনের। কিন্তু Linux আসল Unix Code ব্যবহার করে তৈরি হয়নি।

Linux হলো—

> Unix-like Operating System

অর্থাৎ Linux Unix-এর ধারণা, Command Style, File System Structure এবং Design Philosophy অনুসরণ করে, কিন্তু এটি আলাদা Codebase দিয়ে তৈরি।

## Unix-এর উদাহরণ

- AIX
- HP-UX
- Solaris
- BSD Family
- macOS-এর Unix Foundation

## Linux-এর উদাহরণ

- Ubuntu
- Debian
- Fedora
- Red Hat Enterprise Linux
- Rocky Linux
- Arch Linux

---

# 6. Unix এবং Linux-এর পার্থক্য

| বিষয় | Unix | Linux |
|---|---|---|
| উৎপত্তি | Bell Labs-এ তৈরি | Linus Torvalds তৈরি করেন |
| Source Code | অধিকাংশ Version Proprietary | Open Source |
| খরচ | অনেক Commercial Unix-এর License Fee আছে | অধিকাংশ Linux Distribution Free |
| Hardware Support | নির্দিষ্ট Hardware Platform-এ বেশি ব্যবহৃত | বিভিন্ন Hardware Platform-এ ব্যবহার করা যায় |
| Community | Vendor-কেন্দ্রিক | বড় Global Community |
| ব্যবহার | Enterprise ও Legacy System | Server, Cloud, Desktop, Mobile, IoT, Security |
| Customization | সীমিত হতে পারে | অত্যন্ত বেশি |
| Distribution | Vendor-specific Version | অনেক Distribution আছে |
| Update | Vendor Control | Community বা Vendor Control |
| জনপ্রিয়তা | নির্দিষ্ট Enterprise Sector | প্রায় সব IT Sector |

## গুরুত্বপূর্ণ কথা

সব Unix-like System Linux নয়।

উদাহরণ—

- FreeBSD Linux নয়
- macOS Linux নয়
- Solaris Linux নয়

তবে এগুলো Unix বা Unix-like System।

---

# 7. Open Source Software কী?

**Open Source Software** হলো এমন Software, যার Source Code ব্যবহারকারীদের জন্য উন্মুক্ত থাকে এবং License-এর শর্ত অনুযায়ী দেখা, পরিবর্তন, ব্যবহার ও বিতরণ করা যায়।

## Source Code কী?

Source Code হলো Programmer-এর লেখা মানুষের বোঝার উপযোগী Code, যা দিয়ে Software তৈরি করা হয়।

উদাহরণ—

```c
#include <stdio.h>

int main() {
    printf("Hello Linux\n");
    return 0;
}
```

এটি একটি সাধারণ C Program-এর Source Code।

## Open Source-এর সুবিধা

- Code দেখা যায়
- Security Review করা যায়
- Bug Fix করা যায়
- নিজের প্রয়োজন অনুযায়ী পরিবর্তন করা যায়
- Community Contribution সম্ভব
- Vendor Lock-in কমে
- শেখার সুযোগ বেশি
- Innovation দ্রুত হয়

## Open Source মানেই কি সবসময় Free?

না।

Open Source Software-এর Source Code উন্মুক্ত থাকে। কিন্তু কোনো Company Support, Training, Hosting বা Enterprise Service-এর জন্য অর্থ নিতে পারে।

উদাহরণ—

Red Hat Enterprise Linux-এর Source Open Source হলেও Enterprise Support Subscription Paid হতে পারে।

## Free Software এবং Open Source

Free Software-এর ক্ষেত্রে “Free” বলতে শুধু Price নয়, Freedom বোঝায়।

Free Software-এর মূল Freedom—

1. Software চালানোর স্বাধীনতা
2. Source Code দেখার স্বাধীনতা
3. Software পরিবর্তনের স্বাধীনতা
4. পরিবর্তিত Software বিতরণের স্বাধীনতা

---

# 8. Linux License

Linux Kernel প্রধানত **GNU General Public License Version 2**, সংক্ষেপে **GPLv2**, License-এর অধীনে প্রকাশিত।

GPL License-এর গুরুত্বপূর্ণ ধারণা—

- Source Code ব্যবহার করা যায়
- পরিবর্তন করা যায়
- বিতরণ করা যায়
- পরিবর্তিত Version বিতরণ করলে License-এর শর্ত মানতে হয়
- Derivative Work-এর Source Code উপলভ্য রাখতে হতে পারে

## সহজ উদাহরণ

ধরুন আপনি Linux Kernel-এর Code পরিবর্তন করে একটি Product তৈরি করলেন এবং সেটি বিতরণ করলেন। সেক্ষেত্রে GPL License-এর নিয়ম অনুযায়ী সংশ্লিষ্ট Source Code প্রকাশের বাধ্যবাধকতা থাকতে পারে।

---

# 9. Linux Kernel কী?

**Kernel** হলো Operating System-এর মূল অংশ।

Kernel Hardware এবং Software-এর মধ্যে Bridge হিসেবে কাজ করে।

সহজ ভাষায়—

> Kernel হলো Operating System-এর Engine।

Application সরাসরি Hardware-এর সঙ্গে যোগাযোগ করে না। Kernel-এর মাধ্যমে যোগাযোগ করে।

## উদাহরণ

আপনি একটি File Save করলেন।

ঘটনাটি সাধারণভাবে এভাবে ঘটে—

```text
Application
   ↓
System Call
   ↓
Linux Kernel
   ↓
File System Driver
   ↓
Storage Device
```

## Kernel-এর প্রধান কাজ

### 1. Process Management

Kernel নির্ধারণ করে—

- কোন Process কখন CPU ব্যবহার করবে
- কত সময় CPU ব্যবহার করবে
- কোন Process বন্ধ হবে
- কোন Process অপেক্ষা করবে

### 2. Memory Management

Kernel RAM পরিচালনা করে।

এটি নির্ধারণ করে—

- কোন Process কত Memory পাবে
- কোন Memory Area ব্যবহার করা যাবে
- Virtual Memory কীভাবে ব্যবহার হবে
- প্রয়োজন হলে Swap কীভাবে ব্যবহার হবে

### 3. Device Management

Keyboard, Mouse, Disk, Network Card, USB Device ইত্যাদির সঙ্গে Device Driver-এর মাধ্যমে যোগাযোগ করে।

### 4. File System Management

File কোথায় থাকবে, কীভাবে পড়া হবে, Permission কী হবে—এসব পরিচালনা করে।

### 5. Network Management

Network Packet পাঠানো, গ্রহণ করা, Routing এবং Network Protocol পরিচালনায় Kernel গুরুত্বপূর্ণ ভূমিকা রাখে।

### 6. Security and Access Control

Kernel User Permission, Process Isolation এবং Hardware Access নিয়ন্ত্রণ করে।

---

# 10. Kernel Space এবং User Space

Linux System সাধারণত দুইটি প্রধান অংশে ভাগ করা যায়—

## 10.1 Kernel Space

Kernel Space হলো Protected Memory Area, যেখানে Kernel এবং Device Driver কাজ করে।

এখানে সরাসরি সাধারণ Application কাজ করতে পারে না।

## 10.2 User Space

User Space-এ সাধারণ Application এবং Command চলে।

উদাহরণ—

- Bash
- Firefox
- Nginx
- Apache
- Python
- MySQL
- Text Editor

## কেন আলাদা করা হয়েছে?

Security এবং Stability-এর জন্য।

কোনো সাধারণ Application Crash করলেও পুরো Kernel Crash না করার জন্য User Space আলাদা রাখা হয়।

## উদাহরণ

Firefox বন্ধ হয়ে গেলে সাধারণত পুরো Linux System বন্ধ হয়ে যায় না। কারণ Firefox User Space-এ চলে।

---

# 11. System Call কী?

Application যখন Kernel-এর কোনো Service ব্যবহার করতে চায়, তখন **System Call** ব্যবহার করে।

উদাহরণ—

- File Open করা
- File Read করা
- Process তৈরি করা
- Memory Allocate করা
- Network Connection তৈরি করা

কিছু পরিচিত System Call—

- `open()`
- `read()`
- `write()`
- `fork()`
- `exec()`
- `close()`

## সহজ উদাহরণ

আপনি Terminal-এ লিখলেন—

```bash
cat file.txt
```

`cat` Command File পড়ার জন্য Kernel-এর `open()` এবং `read()`-এর মতো System Call ব্যবহার করে।

---

# 12. Linux Kernel-এর ধরন

Linux Kernel-কে সাধারণত **Monolithic Kernel** বলা হয়।

Monolithic Kernel-এ Process Management, Memory Management, File System, Network Stack এবং Device Driver-এর বড় অংশ Kernel Space-এ কাজ করে।

তবে Linux Modular।

অর্থাৎ প্রয়োজন অনুযায়ী Kernel Module Load বা Unload করা যায়।

## Kernel Module কী?

Kernel Module হলো এমন Code, যা System Reboot না করেও Kernel-এ যোগ বা বাদ দেওয়া যায়।

উদাহরণ—

- Network Driver
- File System Driver
- USB Driver

### Kernel Module দেখার Command

```bash
lsmod
```

### Module Information

```bash
modinfo module_name
```

---

# 13. Linux Distribution কী?

Linux Kernel একা একটি সম্পূর্ণ ব্যবহারযোগ্য Operating System নয়।

Kernel-এর সঙ্গে আরও প্রয়োজন—

- Shell
- Command
- Library
- Package Manager
- Installer
- Desktop Environment
- System Tools
- Application
- Documentation

এসব একত্রিত করে যে সম্পূর্ণ Operating System তৈরি করা হয়, তাকে **Linux Distribution** বলা হয়।

## উদাহরণ

- Ubuntu
- Debian
- Fedora
- Linux Mint
- Red Hat Enterprise Linux
- Rocky Linux
- AlmaLinux
- Kali Linux
- Arch Linux

## সহজ সূত্র

```text
Linux Distribution =
Linux Kernel
+ GNU Tools
+ Libraries
+ Package Manager
+ System Utilities
+ Applications
```

---

# 14. Linux Distribution কেন এত বেশি?

Linux Open Source হওয়ায় বিভিন্ন Organization ও Community নিজেদের প্রয়োজন অনুযায়ী আলাদা Distribution তৈরি করতে পারে।

কেউ Desktop User-এর জন্য তৈরি করে।

কেউ Server-এর জন্য তৈরি করে।

কেউ Cybersecurity Testing-এর জন্য তৈরি করে।

কেউ Minimal System-এর জন্য তৈরি করে।

## কিছু Distribution এবং ব্যবহার

| Distribution | সাধারণ ব্যবহার |
|---|---|
| Ubuntu | Desktop, Server, Cloud, Beginner Learning |
| Debian | Stable Server, Base Distribution |
| Fedora | Latest Technology, Developer Workstation |
| RHEL | Enterprise Server |
| Rocky Linux | Enterprise Server |
| AlmaLinux | Enterprise Server |
| Linux Mint | Beginner Desktop User |
| Kali Linux | Penetration Testing ও Security Lab |
| Arch Linux | Advanced User ও Customization |
| Alpine Linux | Container ও Minimal Environment |

---

# 15. Linux System Architecture

Linux System Architecture ধাপে ধাপে বুঝলে Linux-এর গঠন পরিষ্কার হয়।

<div align="center">

![Linux Architecture Diagram](../../Assets/Images/linux_architecture_diagram.png)

</div>

```text
+-------------------------------------+
|              Users                  |
+-------------------------------------+
|     Applications and Utilities      |
+-------------------------------------+
|       Shell and System Tools        |
+-------------------------------------+
|       System Libraries              |
+-------------------------------------+
|          Linux Kernel               |
+-------------------------------------+
|             Hardware                |
+-------------------------------------+
```

এখন প্রতিটি Layer বুঝি।

---

## 15.1 Hardware Layer

Hardware হলো Physical Component।

উদাহরণ—

- CPU
- RAM
- Hard Disk
- SSD
- Network Card
- Keyboard
- Mouse
- Monitor
- USB Device

---

## 15.2 Linux Kernel

Kernel Hardware Resource পরিচালনা করে।

এটি—

- CPU Schedule করে
- Memory Manage করে
- Device Driver নিয়ন্ত্রণ করে
- File System Manage করে
- Network Stack চালায়
- Security Enforcement করে

---

## 15.3 System Libraries

System Library Application-কে Kernel Service ব্যবহার করতে সাহায্য করে।

উদাহরণ—

```text
glibc
```

Application অনেক সময় সরাসরি System Call না করে Library Function ব্যবহার করে।

---

## 15.4 Shell

Shell হলো User এবং Operating System-এর মধ্যে Command Interpreter।

User Command লিখে Shell-কে দেয়। Shell Command বিশ্লেষণ করে এবং প্রয়োজন অনুযায়ী Program চালায়।

জনপ্রিয় Shell—

- Bash
- Zsh
- Fish
- Ksh
- Dash

Linux-এ সবচেয়ে পরিচিত Shell হলো Bash।

Bash-এর পূর্ণরূপ—

> Bourne Again Shell

---

## 15.5 System Utilities

System Utility হলো দৈনন্দিন System Operation-এর Tool।

উদাহরণ—

- `ls`
- `cp`
- `mv`
- `rm`
- `ps`
- `top`
- `ip`
- `systemctl`

---

## 15.6 Applications

User-এর প্রয়োজনীয় Software।

উদাহরণ—

- Firefox
- LibreOffice
- Nginx
- Apache
- MySQL
- Docker
- VS Code
- GIMP

---

# 16. Linux Shell কী?

Shell User-এর Command গ্রহণ করে এবং System-কে কাজ করতে নির্দেশ দেয়।

## Shell-এর কাজ

- Command পড়া
- Command বিশ্লেষণ করা
- Program চালানো
- Variable পরিচালনা করা
- Script চালানো
- Input/Output Redirect করা
- Pipe ব্যবহার করা

## উদাহরণ

```bash
echo "Hello Linux"
```

Output—

```text
Hello Linux
```

আরেকটি উদাহরণ—

```bash
ls -l /home
```

এখানে—

- `ls` হলো Command
- `-l` হলো Option
- `/home` হলো Argument

---

# 17. Linux File System-এর মূল ধারণা

Linux-এ সবকিছু একটি Single Directory Tree-এর মধ্যে সাজানো থাকে।

সবচেয়ে উপরের Directory—

```text
/
```

একে Root Directory বলা হয়।

Windows-এর মতো `C:` বা `D:` Drive Letter Linux-এ সাধারণত ব্যবহার করা হয় না।

Linux-এ Disk, Partition, USB Drive ইত্যাদি File System Tree-এর নির্দিষ্ট Directory-তে Mount করা হয়।

## গুরুত্বপূর্ণ Directory

| Directory | কাজ |
|---|---|
| `/` | Root Directory |
| `/home` | সাধারণ User-এর Home Directory |
| `/root` | Root User-এর Home Directory |
| `/etc` | Configuration File |
| `/var` | Log, Cache এবং পরিবর্তনশীল Data |
| `/tmp` | Temporary File |
| `/usr` | Application ও Shared Resource |
| `/bin` | Essential Command |
| `/sbin` | System Administration Command |
| `/boot` | Boot File ও Kernel |
| `/dev` | Device File |
| `/proc` | Process ও Kernel Information |
| `/opt` | Optional Software |

---

# 18. Linux-এ Everything is a File ধারণা

Linux-এর একটি গুরুত্বপূর্ণ Design Philosophy হলো—

> Everything is a File

এর মানে সবকিছু বাস্তবে সাধারণ File নয়, কিন্তু অনেক Resource-কে File-এর মতো Access করা যায়।

উদাহরণ—

- Regular File
- Directory
- Device
- Process Information
- Network Interface Information
- Pipe
- Socket

## উদাহরণ

Disk Device—

```text
/dev/sda
```

Terminal Device—

```text
/dev/tty
```

CPU Information—

```text
/proc/cpuinfo
```

Command—

```bash
cat /proc/cpuinfo
```

---

# 19. Linux Multiuser System কী?

Linux একটি Multiuser Operating System।

অর্থাৎ একই System একাধিক User ব্যবহার করতে পারে।

প্রতিটি User-এর থাকতে পারে—

- আলাদা Username
- আলাদা Password
- আলাদা Home Directory
- আলাদা Permission
- আলাদা Process

## উদাহরণ

একটি Linux Server-এ থাকতে পারে—

```text
admin
developer
backup
database
webuser
```

প্রতিটি User-এর Access Level আলাদা হতে পারে।

---

# 20. Linux Multitasking System কী?

Linux একই সময়ে একাধিক Process চালাতে পারে।

উদাহরণ—

একই সঙ্গে—

- Web Server চলছে
- Database চলছে
- User SSH দিয়ে Login করেছে
- Backup চলছে
- Log লেখা হচ্ছে
- Monitoring Tool চলছে

Linux Kernel CPU Time ভাগ করে প্রতিটি Process-কে চালায়।

---

# 21. Linux কোথায় ব্যবহার করা হয়?

Linux প্রায় সব ধরনের আধুনিক Technology Environment-এ ব্যবহার করা হয়।

## 21.1 Web Server

অনেক Website Linux Server-এ Host করা হয়।

সাধারণ Software—

- Apache
- Nginx
- PHP
- MySQL
- PostgreSQL

## 21.2 Cloud Computing

Linux Cloud Platform-এর প্রধান Operating System।

উদাহরণ—

- AWS EC2
- Microsoft Azure VM
- Google Cloud VM
- DigitalOcean
- OpenStack

## 21.3 DevOps

DevOps-এর অনেক Tool Linux-কেন্দ্রিক।

উদাহরণ—

- Docker
- Kubernetes
- Jenkins
- Ansible
- Terraform
- GitLab Runner

## 21.4 Cybersecurity

Cybersecurity Professional-রা Linux ব্যবহার করে—

- Log Analysis
- Penetration Testing
- Malware Analysis
- Digital Forensics
- Network Analysis
- Threat Hunting
- Security Monitoring

## 21.5 Android

Android Operating System Linux Kernel ব্যবহার করে।

Android Linux Distribution নয়, তবে এর নিচের স্তরে Linux Kernel রয়েছে।

## 21.6 Network Device

অনেক Router, Firewall, Switch এবং Network Appliance Linux-ভিত্তিক।

## 21.7 Embedded System এবং IoT

Linux ব্যবহার করা হয়—

- Smart TV
- Camera
- Car System
- Industrial Device
- Raspberry Pi
- Home Automation Device

## 21.8 Supercomputer

বিশ্বের অধিকাংশ Supercomputer Linux ব্যবহার করে, কারণ Linux—

- Highly Customizable
- Stable
- Scalable
- High Performance
- Hardware Friendly

---

# 22. Desktop Linux কী?

Desktop Linux সাধারণ User-এর Personal Computer বা Laptop-এ ব্যবহারের জন্য তৈরি।

Desktop Linux-এ সাধারণত থাকে—

- Graphical Desktop
- File Manager
- Web Browser
- Office Application
- Media Player
- Software Center
- Settings Application

## জনপ্রিয় Desktop Environment

- GNOME
- KDE Plasma
- XFCE
- Cinnamon
- MATE

## জনপ্রিয় Desktop Distribution

- Ubuntu Desktop
- Linux Mint
- Fedora Workstation
- Zorin OS
- Pop!_OS

---

# 23. Server Linux কী?

Server Linux এমন Linux System, যা Client-কে Service প্রদান করে।

উদাহরণ—

- Web Server
- Database Server
- File Server
- DNS Server
- Mail Server
- Application Server
- Backup Server
- Monitoring Server

Server Linux-এ অনেক সময় Graphical Interface থাকে না।

কারণ—

- কম RAM লাগে
- কম CPU লাগে
- Attack Surface কমে
- Remote Administration সহজ
- Automation করা সহজ

## সাধারণ Server Distribution

- Ubuntu Server
- Debian
- Red Hat Enterprise Linux
- Rocky Linux
- AlmaLinux
- SUSE Linux Enterprise Server

---

# 24. Desktop Linux ও Server Linux-এর পার্থক্য

| বিষয় | Desktop Linux | Server Linux |
|---|---|---|
| মূল ব্যবহার | Personal Computer | Service Hosting |
| Interface | সাধারণত GUI | সাধারণত CLI |
| Resource Usage | তুলনামূলক বেশি | তুলনামূলক কম |
| User | Individual User | Multiple Client/User |
| Software | Browser, Office, Media | Web, Database, DNS, Container |
| Management | Local GUI | SSH ও Automation |
| Security | User-focused | Service ও Network-focused |
| Availability | সাধারণ ব্যবহার | 24/7 Operation |

---

# 25. Linux-এর প্রধান বৈশিষ্ট্য

## 25.1 Open Source

Linux-এর Source Code উন্মুক্ত।

## 25.2 Multiuser

একাধিক User একই System ব্যবহার করতে পারে।

## 25.3 Multitasking

একই সময়ে একাধিক Process চালাতে পারে।

## 25.4 Portable

বিভিন্ন Hardware Architecture-এ Linux চালানো যায়।

উদাহরণ—

- x86
- x86_64
- ARM
- PowerPC
- RISC-V

## 25.5 Stable

Linux দীর্ঘ সময় Reboot ছাড়াই চলতে পারে।

## 25.6 Secure

Linux-এ User Permission, Process Isolation, Firewall, Access Control এবং Security Module রয়েছে।

## 25.7 Customizable

Kernel থেকে Desktop পর্যন্ত প্রায় সবকিছু Customize করা যায়।

## 25.8 Scriptable

Shell Script এবং Automation Tool দিয়ে কাজ Automation করা যায়।

## 25.9 Network Friendly

Linux Network Service ও Server Operation-এর জন্য অত্যন্ত শক্তিশালী।

---

# 26. Linux-এর সুবিধা

## 26.1 বিনামূল্যে ব্যবহার

অধিকাংশ Linux Distribution Free।

## 26.2 কম Resource ব্যবহার

অনেক Linux Distribution পুরোনো Hardware-এও ভালো চলে।

## 26.3 Stability

Server Environment-এ Linux অত্যন্ত Stable।

## 26.4 Security

Linux-এর Permission Model শক্তিশালী।

## 26.5 Customization

প্রয়োজন অনুযায়ী System পরিবর্তন করা যায়।

## 26.6 Automation

Bash, Python, Ansible ইত্যাদি দিয়ে Automation করা সহজ।

## 26.7 Server ও Cloud Support

Cloud ও Server Platform-এ Linux খুব জনপ্রিয়।

## 26.8 Community Support

Linux-এর বড় Community রয়েছে।

## 26.9 Learning Opportunity

Source Code ও System Internals শেখার সুযোগ পাওয়া যায়।

## 26.10 Vendor Independence

একটি Vendor-এর ওপর সম্পূর্ণ নির্ভর করতে হয় না।

---

# 27. Linux-এর সীমাবদ্ধতা

Linux শক্তিশালী হলেও কিছু সীমাবদ্ধতা আছে।

## 27.1 Learning Curve

নতুন User-এর জন্য Command Line শুরুতে কঠিন মনে হতে পারে।

## 27.2 Software Compatibility

কিছু Commercial Software Linux-এর Native Version দেয় না।

উদাহরণ—

- কিছু Adobe Application
- কিছু Industry-specific Software
- কিছু Proprietary Accounting Software

## 27.3 Gaming Compatibility

Linux Gaming অনেক উন্নত হয়েছে, কিন্তু সব Game Native Support দেয় না।

## 27.4 Hardware Driver

কিছু নতুন বা Proprietary Hardware-এর Driver Support সীমিত হতে পারে।

## 27.5 Distribution Difference

এক Distribution-এর Command অন্য Distribution-এ ভিন্ন হতে পারে।

উদাহরণ—

Ubuntu—

```bash
sudo apt install nginx
```

Rocky Linux—

```bash
sudo dnf install nginx
```

## 27.6 Professional Support

Community Support Free হলেও Enterprise Support-এর জন্য Subscription লাগতে পারে।

---

# 28. Linux কেন শেখা উচিত?

Linux শেখা গুরুত্বপূর্ণ, কারণ—

- Server-এর বড় অংশ Linux-ভিত্তিক
- Cloud Environment-এ Linux গুরুত্বপূর্ণ
- DevOps Tool Linux-এ বেশি ব্যবহৃত
- Cybersecurity Professional-দের Linux জানতে হয়
- Network Device Linux-ভিত্তিক হতে পারে
- Automation-এর জন্য Linux শক্তিশালী
- Docker ও Kubernetes Linux Concept-এর ওপর নির্ভর করে
- Programming ও Development Environment হিসেবে জনপ্রিয়
- System Administration Career-এর ভিত্তি
- Open Source Technology বুঝতে সাহায্য করে

---

# 29. Linux Career Opportunities

Linux জানা থাকলে বিভিন্ন Career Path-এ যাওয়া যায়।

## 29.1 Linux System Administrator

কাজ—

- User Management
- Package Management
- Service Management
- Server Monitoring
- Backup
- Troubleshooting
- Security Configuration

## 29.2 DevOps Engineer

কাজ—

- CI/CD
- Automation
- Docker
- Kubernetes
- Infrastructure as Code
- Monitoring

## 29.3 Cloud Engineer

কাজ—

- Cloud VM
- Network
- Storage
- IAM
- Linux Server
- Automation

## 29.4 SOC Analyst

কাজ—

- Log Analysis
- Alert Validation
- Incident Investigation
- Linux Security Monitoring
- IOC Hunting

## 29.5 Security Engineer

কাজ—

- Server Hardening
- Vulnerability Management
- Security Tool Deployment
- Access Control
- Incident Response

## 29.6 Network Engineer

কাজ—

- Linux-based Network Tool
- Firewall
- VPN
- DNS
- Proxy
- Packet Analysis

## 29.7 Site Reliability Engineer

কাজ—

- Availability
- Reliability
- Automation
- Monitoring
- Incident Management
- Performance

## 29.8 Database Administrator

অনেক Database Linux Server-এ চলে।

উদাহরণ—

- MySQL
- PostgreSQL
- Oracle Database
- MariaDB

---

# 30. Linux ব্যবহার করতে কী জানা দরকার?

Linux শেখার জন্য শুরুতে খুব বেশি Programming জানা প্রয়োজন নেই।

যা দরকার—

- Computer-এর Basic ধারণা
- File ও Folder সম্পর্কে ধারণা
- শেখার আগ্রহ
- নিয়মিত Practice
- ভুল করতে ভয় না পাওয়া
- Command লিখে Test করার মানসিকতা

---

# 31. প্রথম Linux Command

Linux Terminal খুলে নিচের Command চালাতে পারেন।

## বর্তমান User দেখুন

```bash
whoami
```

## System Hostname দেখুন

```bash
hostname
```

## বর্তমান Date ও Time

```bash
date
```

## Kernel Information

```bash
uname -a
```

## Distribution Information

```bash
cat /etc/os-release
```

## বর্তমান Directory

```bash
pwd
```

## Directory Content

```bash
ls
```

---

# 32. বাস্তব উদাহরণ: একটি Command কীভাবে কাজ করে?

ধরুন আপনি Command দিলেন—

```bash
ls /home
```

এখন ধাপে ধাপে কী হয়?

1. Bash Shell Command গ্রহণ করে
2. Shell `ls` Program খুঁজে বের করে
3. `ls` Program Kernel-এর কাছে `/home` Directory পড়ার অনুরোধ করে
4. Kernel File System থেকে Information নেয়
5. Permission Check করে
6. Result `ls` Program-কে দেয়
7. Terminal-এ Output দেখায়

এই ছোট Command-এর পেছনেও Shell, Program, Kernel, File System এবং Hardware একসঙ্গে কাজ করে।

---

# 33. বাস্তব উদাহরণ: Browser দিয়ে Website খোলা

আপনি Firefox-এ একটি Website খুললেন।

ধাপগুলো—

1. Firefox User Space-এ চলে
2. DNS Query পাঠায়
3. Kernel Network Stack Packet তৈরি করে
4. Network Card Driver Packet পাঠায়
5. Server থেকে Response আসে
6. Kernel Packet গ্রহণ করে
7. Firefox Data Process করে
8. Website Screen-এ দেখায়

এখানে Kernel Network, Memory, Process এবং Device Management—সবকিছু পরিচালনা করে।

---

# 34. Linux-এর Security Model-এর প্রাথমিক ধারণা

Linux Security-এর ভিত্তি হলো—

- User
- Group
- Permission
- Ownership
- Process Isolation
- Root Privilege
- Logging
- Firewall
- Security Module

## Root User

Root User হলো Linux-এর সর্বোচ্চ Privileged User।

Root প্রায় সব File ও Configuration পরিবর্তন করতে পারে।

তাই Root Access সতর্কভাবে ব্যবহার করতে হয়।

## সাধারণ নিয়ম

প্রতিদিনের কাজ Normal User দিয়ে করুন।

Administrative কাজের জন্য—

```bash
sudo command
```

ব্যবহার করুন।

---

# 35. Linux শেখার সঠিক পদ্ধতি

Linux শুধু পড়ে শেখা যায় না। Practice করতে হবে।

## ভালো Learning Method

```text
Read → Understand → Practice → Break → Fix → Repeat
```

## প্রতিদিন Practice করুন

- ৫টি Command
- ১টি নতুন Concept
- ১টি ছোট Lab
- ১টি Error Troubleshoot
- ১টি Note লিখুন

---

# 36. Beginner-দের সাধারণ ভুল

## 36.1 Command না বুঝে Copy করা

সমাধান—

Command চালানোর আগে `man` বা `--help` দেখুন।

```bash
ls --help
```

## 36.2 Root User দিয়ে সব কাজ করা

এটি ঝুঁকিপূর্ণ।

## 36.3 Backup না রাখা

Configuration পরিবর্তনের আগে Backup নিন।

```bash
cp config.conf config.conf.bak
```

## 36.4 Error Message না পড়া

Linux-এর Error Message সমস্যা সমাধানে গুরুত্বপূর্ণ।

## 36.5 Dangerous Command ব্যবহার

উদাহরণ—

```bash
rm -rf
```

এই ধরনের Command না বুঝে চালানো উচিত নয়।

---

# 37. Important Terms

| Term | অর্থ |
|---|---|
| Operating System | Hardware ও Software পরিচালনাকারী System Software |
| Linux | Linux Kernel-ভিত্তিক Operating System Family |
| Kernel | Operating System-এর মূল অংশ |
| Shell | Command Interpreter |
| Terminal | Command ব্যবহার করার Interface |
| Distribution | Kernel ও Tools দিয়ে তৈরি সম্পূর্ণ Linux OS |
| Open Source | উন্মুক্ত Source Code-সহ Software |
| Root | সর্বোচ্চ Privileged User |
| Process | Running Program |
| Service | Background-এ চলা Program |
| File System | File ও Directory সংগঠনের পদ্ধতি |
| Package | Installable Software Bundle |
| Repository | Software Package-এর সংগ্রহস্থল |
| CLI | Command Line Interface |
| GUI | Graphical User Interface |

---

# 38. Module Summary

এই মডিউলে আমরা শিখেছি—

- Operating System Computer-এর Resource পরিচালনা করে
- Linux একটি Free এবং Open Source Unix-like Operating System Family
- Linux Kernel ১৯৯১ সালে Linus Torvalds তৈরি করেন
- GNU Tools এবং Linux Kernel মিলে ব্যবহারযোগ্য GNU/Linux System তৈরি হয়
- Linux Unix নয়, তবে Unix-like
- Open Source Software-এর Source Code দেখা ও পরিবর্তন করা যায়
- Kernel CPU, Memory, Device, File System ও Network পরিচালনা করে
- Linux System-এ Kernel Space ও User Space রয়েছে
- Linux Distribution Kernel-এর সঙ্গে বিভিন্ন Tool ও Application নিয়ে তৈরি
- Linux Desktop, Server, Cloud, Cybersecurity, DevOps, Android ও IoT-তে ব্যবহৃত
- Linux Stable, Secure, Customizable এবং Automation-friendly
- Linux শেখা System Administration, Cloud, DevOps ও Cybersecurity Career-এর জন্য গুরুত্বপূর্ণ

---

# 39. Practice Tasks

নিচের কাজগুলো নিজে করার চেষ্টা করুন।

## Task 01

আপনার ভাষায় Operating System-এর সংজ্ঞা লিখুন।

## Task 02

Linux এবং Unix-এর অন্তত পাঁচটি পার্থক্য লিখুন।

## Task 03

তিনটি Linux Distribution-এর নাম এবং ব্যবহার লিখুন।

## Task 04

Kernel-এর পাঁচটি কাজ লিখুন।

## Task 05

নিচের Command চালিয়ে Output Note করুন—

```bash
whoami
hostname
date
uname -a
cat /etc/os-release
pwd
ls
```

## Task 06

Desktop Linux এবং Server Linux-এর পার্থক্য লিখুন।

## Task 07

Open Source Software-এর চারটি সুবিধা লিখুন।

---

# 40. Multiple Choice Questions

## MCQ 01

Linux Kernel-এর Creator কে?

A. Richard Stallman  
B. Dennis Ritchie  
C. Linus Torvalds  
D. Ken Thompson  

**সঠিক উত্তর:** C. Linus Torvalds

---

## MCQ 02

Linux প্রথম প্রকাশিত হয় কোন সালে?

A. ১৯৬৯  
B. ১৯৮৩  
C. ১৯৯১  
D. ২০০১  

**সঠিক উত্তর:** C. ১৯৯১

---

## MCQ 03

Linux মূলত কী?

A. একটি Browser  
B. একটি Kernel  
C. একটি Database  
D. একটি Programming Language  

**সঠিক উত্তর:** B. একটি Kernel

---

## MCQ 04

নিচের কোনটি Linux Distribution?

A. Ubuntu  
B. Microsoft Word  
C. Oracle Database  
D. Google Chrome  

**সঠিক উত্তর:** A. Ubuntu

---

## MCQ 05

GNU Project কে শুরু করেন?

A. Linus Torvalds  
B. Richard Stallman  
C. Bill Gates  
D. Steve Jobs  

**সঠিক উত্তর:** B. Richard Stallman

---

## MCQ 06

Kernel-এর প্রধান কাজ কোনটি?

A. শুধু Web Browsing  
B. Hardware Resource পরিচালনা  
C. শুধু Document লেখা  
D. শুধু Email পাঠানো  

**সঠিক উত্তর:** B. Hardware Resource পরিচালনা

---

## MCQ 07

নিচের কোনটি Linux-এর Root Directory?

A. `C:\`  
B. `/`  
C. `/home/root`  
D. `D:\`  

**সঠিক উত্তর:** B. `/`

---

## MCQ 08

Command Interpreter-কে কী বলা হয়?

A. Kernel  
B. Shell  
C. Driver  
D. Package  

**সঠিক উত্তর:** B. Shell

---

## MCQ 09

Linux-এ সর্বোচ্চ Privileged User কে?

A. Guest  
B. Admin  
C. Root  
D. Operator  

**সঠিক উত্তর:** C. Root

---

## MCQ 10

নিচের কোনটি Open Source-এর বৈশিষ্ট্য?

A. Source Code কখনও দেখা যায় না  
B. শুধু Vendor ব্যবহার করতে পারে  
C. License অনুযায়ী Source Code দেখা ও পরিবর্তন করা যায়  
D. এটি সবসময় Paid  

**সঠিক উত্তর:** C. License অনুযায়ী Source Code দেখা ও পরিবর্তন করা যায়

---

# 41. Interview Questions and Answers

## Interview Question 01: Linux কী?

**উত্তর:**  
Linux হলো Linux Kernel-এর ওপর ভিত্তি করে তৈরি একটি Free এবং Open Source Unix-like Operating System Family। এটি Server, Desktop, Cloud, Mobile, Network Device, IoT এবং Supercomputer-এ ব্যবহৃত হয়।

---

## Interview Question 02: Linux এবং Unix-এর মধ্যে পার্থক্য কী?

**উত্তর:**  
Unix Bell Labs-এ তৈরি একটি Operating System Family, যার অনেক Version Proprietary। Linux ১৯৯১ সালে Linus Torvalds তৈরি করেন এবং এটি Open Source। Linux Unix-এর মতো Design অনুসরণ করে, কিন্তু Unix-এর Original Source Code ব্যবহার করে তৈরি হয়নি।

---

## Interview Question 03: Linux Kernel কী?

**উত্তর:**  
Linux Kernel হলো Operating System-এর মূল অংশ, যা CPU, Memory, Process, Device, File System, Network এবং Security Resource পরিচালনা করে।

---

## Interview Question 04: Linux Distribution কী?

**উত্তর:**  
Linux Kernel-এর সঙ্গে GNU Tools, System Library, Package Manager, Installer, Utility এবং Application মিলিয়ে তৈরি সম্পূর্ণ Operating System-কে Linux Distribution বলা হয়। উদাহরণ: Ubuntu, Debian, Fedora এবং Rocky Linux।

---

## Interview Question 05: Open Source Software কী?

**উত্তর:**  
Open Source Software হলো এমন Software, যার Source Code License-এর শর্ত অনুযায়ী দেখা, ব্যবহার, পরিবর্তন এবং বিতরণ করা যায়।

---

## Interview Question 06: Shell কী?

**উত্তর:**  
Shell হলো একটি Command Interpreter, যা User-এর Command গ্রহণ করে, বিশ্লেষণ করে এবং Program বা Kernel Service ব্যবহার করে কাজ সম্পন্ন করে। Bash Linux-এর একটি জনপ্রিয় Shell।

---

## Interview Question 07: Kernel Space এবং User Space কী?

**উত্তর:**  
Kernel Space হলো Protected Memory Area, যেখানে Kernel ও Device Driver কাজ করে। User Space-এ সাধারণ Application এবং Command চলে। Security এবং Stability বজায় রাখার জন্য এই দুইটি অংশ আলাদা রাখা হয়।

---

## Interview Question 08: Linux Server-এ GUI কম ব্যবহার করা হয় কেন?

**উত্তর:**  
GUI বেশি RAM এবং CPU ব্যবহার করে। Server-এ CLI ব্যবহার করলে Resource কম লাগে, Attack Surface কমে, Remote Administration সহজ হয় এবং Automation করা সুবিধাজনক হয়।

---

## Interview Question 09: Root User কে?

**উত্তর:**  
Root User হলো Linux System-এর সর্বোচ্চ Privileged User। Root প্রায় সব File, Process ও Configuration পরিবর্তন করতে পারে। তাই Root Access খুব সতর্কভাবে ব্যবহার করতে হয়।

---

## Interview Question 10: Linux কেন Server-এর জন্য জনপ্রিয়?

**উত্তর:**  
Linux Stable, Secure, Lightweight, Customizable, Network-friendly এবং Automation-friendly। এটি দীর্ঘ সময় Reboot ছাড়া চলতে পারে এবং Web Server, Database, Cloud ও Container Platform-এর জন্য শক্তিশালী Support দেয়।

---

# 42. Final Review Questions

নিজে উত্তর দেওয়ার চেষ্টা করুন—

1. Operating System কী?
2. Linux নামটি কীভাবে এসেছে?
3. Linux Kernel কখন তৈরি হয়?
4. GNU Project-এর উদ্দেশ্য কী?
5. Linux কেন Unix-like?
6. Kernel-এর প্রধান পাঁচটি কাজ কী?
7. Linux Distribution কেন প্রয়োজন?
8. Desktop Linux ও Server Linux-এর পার্থক্য কী?
9. Open Source কেন গুরুত্বপূর্ণ?
10. Linux কোন কোন Career-এর জন্য প্রয়োজন?

---

# ✅ Module Completion Checklist

- [ ] Operating System-এর কাজ বুঝেছি
- [ ] Linux-এর সংজ্ঞা দিতে পারি
- [ ] Linux-এর ইতিহাস জানি
- [ ] Unix ও Linux-এর পার্থক্য বুঝি
- [ ] Open Source ধারণা বুঝি
- [ ] Kernel-এর কাজ ব্যাখ্যা করতে পারি
- [ ] Linux Architecture বুঝি
- [ ] Linux Distribution কী জানি
- [ ] Desktop ও Server Linux-এর পার্থক্য জানি
- [ ] Linux-এর সুবিধা ও সীমাবদ্ধতা জানি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practice Task সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 02: Linux Distributions

পরবর্তী মডিউলে আমরা শিখব—

- Linux Distribution কীভাবে তৈরি হয়
- Debian, Ubuntu, Fedora, RHEL, Rocky Linux ও AlmaLinux
- Rolling Release ও Fixed Release
- Package Manager-এর পার্থক্য
- Desktop, Server ও Security Distribution
- নিজের জন্য সঠিক Linux Distribution নির্বাচন

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [Next Module ⏩](../02_module/02_module.md)

</div>
