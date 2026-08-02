# Module 04: Linux Desktop Environment

<div align="center">

## 🖥️ Linux Desktop Environment

### GNOME, KDE Plasma, XFCE, Cinnamon, File Manager, Settings, Software Center ও Desktop ব্যবহার

**Course:** Linux Basic  
**Module:** 04  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux শুধু Command Line দিয়ে ব্যবহার করতে হয়—এটি একটি সাধারণ ভুল ধারণা। Linux-এ শক্তিশালী Graphical User Interface বা GUI রয়েছে, যা Desktop Environment-এর মাধ্যমে ব্যবহার করা যায়।

এই মডিউলে আমরা শিখব—

- Desktop Environment কী
- GUI, Window Manager এবং Display Manager
- GNOME, KDE Plasma, XFCE, Cinnamon, MATE ও LXQt
- Desktop Panel, Dock, Workspace এবং Notification
- File Manager ব্যবহার
- System Settings পরিবর্তন
- Software Center ব্যবহার
- Terminal খোলা
- Keyboard Shortcut
- User Session, Lock, Logout, Restart ও Shutdown
- Desktop Customization
- Common Desktop Problem ও Troubleshooting

এই অধ্যায়টি এমনভাবে সাজানো হয়েছে যেন নতুন User Linux Desktop সহজে ব্যবহার করতে পারে এবং একই সঙ্গে System Administrator বা Technical Student Desktop Environment-এর Core Concept-ও বুঝতে পারে।

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Desktop Environment কী তা ব্যাখ্যা করতে পারবেন
- GUI ও CLI-এর পার্থক্য বুঝতে পারবেন
- Desktop Environment, Window Manager ও Display Manager আলাদা করতে পারবেন
- GNOME, KDE Plasma, XFCE ও Cinnamon-এর বৈশিষ্ট্য তুলনা করতে পারবেন
- Linux Desktop Navigation করতে পারবেন
- File Manager দিয়ে File ও Folder Manage করতে পারবেন
- System Settings পরিবর্তন করতে পারবেন
- Software Center দিয়ে Software Install ও Remove করতে পারবেন
- Terminal খুলে Basic Command ব্যবহার করতে পারবেন
- Workspace ও Keyboard Shortcut ব্যবহার করতে পারবেন
- Lock, Logout, Restart ও Shutdown করতে পারবেন
- Common Desktop Problem Troubleshoot করতে পারবেন

---

# 1. GUI কী?

GUI-এর পূর্ণরূপ—

> Graphical User Interface

GUI এমন একটি Interface যেখানে User Mouse, Icon, Menu, Button, Window এবং Graphical Element ব্যবহার করে Computer পরিচালনা করে।

উদাহরণ—

- File Manager
- Start Menu বা Application Menu
- Desktop Icon
- Settings Window
- Browser Window
- Taskbar বা Panel

## GUI-এর সুবিধা

- Beginner-friendly
- Visual Navigation
- Drag and Drop
- Multiple Window ব্যবহার সহজ
- File Management সহজ
- Settings পরিবর্তন সহজ
- কম Command মনে রাখতে হয়

## GUI-এর সীমাবদ্ধতা

- বেশি RAM ও CPU ব্যবহার করে
- Server-এ সবসময় প্রয়োজন হয় না
- Remote Connection-এ ধীর হতে পারে
- Automation-এর জন্য CLI বেশি কার্যকর
- সব Advanced Setting GUI-তে পাওয়া যায় না

---

# 2. CLI কী?

CLI-এর পূর্ণরূপ—

> Command Line Interface

CLI-তে User Text Command লিখে System পরিচালনা করে।

উদাহরণ—

```bash
pwd
ls
mkdir test
```

## CLI-এর সুবিধা

- দ্রুত
- কম Resource ব্যবহার
- Remote Administration সহজ
- Automation করা যায়
- Server-এর জন্য উপযোগী
- Advanced Control পাওয়া যায়

## CLI-এর সীমাবদ্ধতা

- Beginner-এর জন্য শুরুতে কঠিন
- Command মনে রাখতে হয়
- Typing Error হতে পারে
- Dangerous Command ভুলভাবে চালালে ক্ষতি হতে পারে

---

# 3. GUI এবং CLI-এর পার্থক্য

| বিষয় | GUI | CLI |
|---|---|---|
| ব্যবহার | Mouse, Icon, Menu | Text Command |
| শেখা | সহজ | তুলনামূলক কঠিন |
| Resource | বেশি | কম |
| Automation | সীমিত | শক্তিশালী |
| Server Use | কম | বেশি |
| Remote Use | ধীর হতে পারে | খুব কার্যকর |
| Control | User-friendly | Advanced |
| Speed | কাজভেদে ধীর | দ্রুত |

## গুরুত্বপূর্ণ কথা

Professional Linux User সাধারণত GUI ও CLI—দুটিই ব্যবহার করে।

---

# 4. Desktop Environment কী?

Desktop Environment বা DE হলো Linux-এর সম্পূর্ণ Graphical Working Environment।

এতে সাধারণত থাকে—

- Desktop
- Panel
- Dock
- Application Menu
- Window Decoration
- File Manager
- System Settings
- Notification System
- Lock Screen
- Login Session
- Default Application
- Workspace

## সহজ উদাহরণ

ধরুন একটি Office Building আছে।

- Building Structure = Linux System
- Room Layout = Desktop Environment
- Door ও Window Control = Window Manager
- Reception Login = Display Manager
- File Cabinet = File Manager
- Control Room = System Settings

---

# 5. Desktop Environment-এর প্রধান অংশ

একটি Desktop Environment সাধারণত কয়েকটি Component নিয়ে তৈরি।

## 5.1 Desktop Shell

User Interface-এর মূল অংশ।

উদাহরণ—

- Top Bar
- Dock
- Application Overview
- Workspace
- Notification

## 5.2 Window Manager

Window কোথায় থাকবে, Size কত হবে, Move বা Resize কীভাবে হবে—তা নিয়ন্ত্রণ করে।

## 5.3 File Manager

File ও Folder Graphically Manage করতে সাহায্য করে।

## 5.4 Settings Application

Display, Network, Sound, User, Keyboard, Mouse ইত্যাদি Configure করা যায়।

## 5.5 Default Applications

Browser, Text Editor, Image Viewer, Terminal ইত্যাদি।

---

# 6. Window Manager কী?

Window Manager Application Window-এর Behaviour ও Appearance নিয়ন্ত্রণ করে।

এটি নির্ধারণ করে—

- Window Move
- Resize
- Minimize
- Maximize
- Close
- Focus
- Border
- Title Bar
- Virtual Desktop

## উদাহরণ

| Desktop Environment | Window Manager |
|---|---|
| GNOME | Mutter |
| KDE Plasma | KWin |
| XFCE | Xfwm |
| Cinnamon | Muffin |
| MATE | Marco |

---

# 7. Display Manager কী?

Display Manager হলো Graphical Login Screen।

Computer Boot হওয়ার পর Username ও Password দিয়ে Login করার Interface Display Manager প্রদান করে।

## জনপ্রিয় Display Manager

- GDM — GNOME
- SDDM — KDE Plasma
- LightDM — XFCE, Cinnamon ও Lightweight Desktop
- LXDM — LXDE

## Display Manager-এর কাজ

- Graphical Login
- User নির্বাচন
- Session নির্বাচন
- Desktop Environment নির্বাচন
- Password Authentication
- Login Session শুরু

---

# 8. Display Server কী?

Display Server Graphical Application এবং Display Hardware-এর মধ্যে যোগাযোগ তৈরি করে।

Linux-এ প্রধান দুইটি Display Protocol—

- X11 বা Xorg
- Wayland

---

# 9. X11 কী?

X11 Linux-এর ঐতিহ্যবাহী Graphical Display System।

## বৈশিষ্ট্য

- দীর্ঘদিন ব্যবহৃত
- ভালো Software Compatibility
- Network Transparency
- পুরোনো Application Support
- Mature Ecosystem

## সীমাবদ্ধতা

- Security Model পুরোনো
- Modern Display Feature Handle জটিল
- High DPI ও Touch Support কম উন্নত হতে পারে

---

# 10. Wayland কী?

Wayland আধুনিক Display Protocol।

## সুবিধা

- উন্নত Security
- Smooth Graphics
- Better Touch Support
- Modern Display Handling
- কম Architecture Complexity
- Improved Multi-monitor Experience

## সীমাবদ্ধতা

- কিছু পুরোনো Application Compatibility Issue
- কিছু Remote Desktop Tool-এর সীমাবদ্ধতা
- কিছু Graphics Driver-এর সমস্যা হতে পারে

বর্তমান অনেক Distribution Wayland Default হিসেবে ব্যবহার করে।

---

# 11. Desktop Environment কেন আলাদা?

Linux Open Source হওয়ায় বিভিন্ন Community ও Organization নিজেদের Design Philosophy অনুযায়ী Desktop Environment তৈরি করেছে।

ভিন্ন Desktop Environment-এর উদ্দেশ্য—

- সহজ ব্যবহার
- কম Resource
- বেশি Customization
- Windows-এর মতো Experience
- macOS-এর মতো Workflow
- Touch-friendly Interface
- Enterprise Stability

---

# 12. GNOME Desktop Environment

GNOME Linux-এর সবচেয়ে জনপ্রিয় Desktop Environment-গুলোর একটি।

Ubuntu, Fedora এবং অনেক Distribution GNOME ব্যবহার করে।

## GNOME-এর বৈশিষ্ট্য

- Clean Interface
- Modern Design
- Activities Overview
- Workspace-based Workflow
- Touch Support
- Wayland Support
- Simple Settings
- Extension Support

## GNOME-এর প্রধান অংশ

- Top Bar
- Activities
- Application Grid
- Dash বা Dock
- Workspace
- Quick Settings
- Notification
- GNOME Files
- GNOME Settings

---

# 13. GNOME Activities Overview

Activities Overview থেকে—

- Running Application দেখা
- Application Search
- Workspace পরিবর্তন
- নতুন Application চালু
- Window Move

সাধারণত `Super` Key চাপলে Activities Overview খোলে।

`Super` Key অনেক Keyboard-এ Windows Logo Key।

---

# 14. GNOME Files

GNOME-এর Default File Manager-এর নাম—

```text
Files
```

এর পুরোনো বা Technical নাম—

```text
Nautilus
```

GNOME Files দিয়ে—

- Folder Browse
- File Copy
- Move
- Rename
- Delete
- Search
- Bookmark
- Network Location Access
- USB Drive Mount

করা যায়।

---

# 15. GNOME-এর সুবিধা ও সীমাবদ্ধতা

## সুবিধা

- Beginner-friendly
- Clean Design
- Touch Support
- Fedora ও Ubuntu-তে ভালো Integration
- Modern Security
- Large Community

## সীমাবদ্ধতা

- RAM Usage তুলনামূলক বেশি
- Default Customization সীমিত মনে হতে পারে
- Traditional Desktop User-এর কাছে Workflow ভিন্ন লাগতে পারে
- Extension Update Compatibility সমস্যা হতে পারে

---

# 16. KDE Plasma

KDE Plasma একটি Modern এবং Highly Customizable Desktop Environment।

এটি Traditional Desktop Layout এবং Advanced Customization-এর জন্য জনপ্রিয়।

## বৈশিষ্ট্য

- Windows-এর মতো Default Layout
- Highly Customizable
- Low-to-moderate Resource Usage
- Powerful Settings
- Widget Support
- Advanced Window Management
- KDE Connect
- Modern Visual Effect

---

# 17. KDE Plasma-এর প্রধান অংশ

- Application Launcher
- Panel
- System Tray
- Task Manager
- Desktop Widget
- Virtual Desktop
- System Settings
- Dolphin File Manager
- KRunner Search

---

# 18. Dolphin File Manager

KDE Plasma-এর Default File Manager—

```text
Dolphin
```

Dolphin-এর সুবিধা—

- Split View
- Tab
- Preview
- Network Location
- Integrated Terminal
- Powerful Search
- Custom Toolbar
- File Tag

---

# 19. KRunner কী?

KRunner KDE Plasma-এর Quick Search ও Command Launcher।

সাধারণ Shortcut—

```text
Alt + Space
```

KRunner দিয়ে—

- Application খুলতে
- File Search করতে
- Calculator ব্যবহার করতে
- Command চালাতে
- Unit Convert করতে

পারা যায়।

---

# 20. KDE Plasma-এর সুবিধা ও সীমাবদ্ধতা

## সুবিধা

- অনেক Customization
- Traditional Layout
- Advanced User-এর জন্য শক্তিশালী
- Dolphin File Manager উন্নত
- Multi-monitor Support ভালো
- সুন্দর Visual Effect

## সীমাবদ্ধতা

- Settings বেশি হওয়ায় Beginner Confused হতে পারে
- অতিরিক্ত Customization করলে Interface জটিল হতে পারে
- কিছু Theme বা Widget Stability কমাতে পারে

---

# 21. XFCE Desktop Environment

XFCE একটি Lightweight, Stable এবং Traditional Desktop Environment।

Low-resource Computer ও Virtual Machine-এর জন্য এটি জনপ্রিয়।

## বৈশিষ্ট্য

- কম RAM ব্যবহার
- Fast
- Stable
- Simple Layout
- Traditional Panel
- ভালো Customization
- পুরোনো Hardware-এ কার্যকর

## XFCE ব্যবহারকারী Distribution

- Xubuntu
- Linux Mint XFCE
- Kali Linux-এর কিছু Edition
- Manjaro XFCE

---

# 22. Thunar File Manager

XFCE-এর Default File Manager—

```text
Thunar
```

Thunar—

- Lightweight
- Fast
- Simple
- Bulk Rename Support
- Custom Action
- USB Device Support

প্রদান করে।

---

# 23. XFCE-এর সুবিধা ও সীমাবদ্ধতা

## সুবিধা

- কম Resource
- Fast Performance
- Stable
- VM-এর জন্য ভালো
- Old Hardware Support
- Traditional Desktop

## সীমাবদ্ধতা

- Modern Animation কম
- Default Look সাধারণ
- কিছু Advanced Feature আলাদা Tool দিয়ে করতে হয়

---

# 24. Cinnamon Desktop Environment

Cinnamon Linux Mint-এর প্রধান Desktop Environment।

Windows থেকে Linux-এ আসা User-এর জন্য এটি খুব পরিচিত Workflow দেয়।

## বৈশিষ্ট্য

- Traditional Desktop
- Start Menu-এর মতো Application Menu
- Bottom Panel
- System Tray
- Easy Customization
- Beginner-friendly
- Modern Effect

## Default File Manager

```text
Nemo
```

---

# 25. Cinnamon-এর সুবিধা ও সীমাবদ্ধতা

## সুবিধা

- Windows User-এর জন্য পরিচিত
- Beginner-friendly
- ভালো Customization
- Stable
- Linux Mint-এর সঙ্গে ভালো Integration

## সীমাবদ্ধতা

- XFCE-এর তুলনায় Resource বেশি লাগে
- অন্য Distribution-এ Integration ভিন্ন হতে পারে
- Heavy Visual Effect Low-end Hardware-এ ধীর হতে পারে

---

# 26. MATE Desktop Environment

MATE হলো Traditional GNOME 2 Style Desktop Environment-এর Continuation।

## বৈশিষ্ট্য

- Traditional Layout
- Lightweight
- Stable
- Familiar Menu
- Panel-based Interface
- Older Hardware Support

## Default File Manager

```text
Caja
```

---

# 27. LXQt Desktop Environment

LXQt একটি Lightweight Qt-based Desktop Environment।

## বৈশিষ্ট্য

- Very Low Resource
- Fast
- Simple
- Old Hardware Friendly
- Virtual Machine Friendly

Lubuntu সাধারণত LXQt ব্যবহার করে।

---

# 28. Desktop Environment তুলনা

| Desktop | Resource Usage | Customization | Beginner-friendly | Best Use |
|---|---|---|---|---|
| GNOME | বেশি | মাঝারি | হ্যাঁ | Modern Desktop |
| KDE Plasma | মাঝারি | খুব বেশি | হ্যাঁ | Custom Desktop |
| XFCE | কম | ভালো | হ্যাঁ | Low-resource System |
| Cinnamon | মাঝারি | ভালো | খুব ভালো | Windows User |
| MATE | কম | ভালো | হ্যাঁ | Traditional Desktop |
| LXQt | খুব কম | মাঝারি | হ্যাঁ | Old Hardware |

---

# 29. কোন Desktop Environment নির্বাচন করবেন?

## Modern ও Clean Interface

```text
GNOME
```

## Windows-এর মতো Interface

```text
Cinnamon বা KDE Plasma
```

## বেশি Customization

```text
KDE Plasma
```

## পুরোনো Computer

```text
XFCE, MATE বা LXQt
```

## Virtual Machine

```text
XFCE বা LXQt
```

## Touch Device

```text
GNOME
```

---

# 30. Linux Desktop-এর সাধারণ অংশ

যেকোনো Desktop Environment-এ সাধারণত থাকে—

- Desktop Area
- Panel
- Application Menu
- System Tray
- Clock
- Notification Area
- Workspace
- Window Control
- File Manager
- Settings
- Lock Screen

---

# 31. Application Menu

Application Menu থেকে Installed Software Category অনুযায়ী দেখা যায়।

সাধারণ Category—

- Accessories
- Internet
- Office
- Graphics
- Sound and Video
- System Tools
- Settings
- Development

## Application Search

Application Menu খুলে Name লিখুন।

উদাহরণ—

```text
Terminal
Files
Settings
Firefox
```

---

# 32. Panel কী?

Panel হলো Screen-এর উপরে, নিচে বা পাশে থাকা Bar।

এতে থাকতে পারে—

- Application Menu
- Running Application
- Clock
- Network
- Sound
- Battery
- User Menu
- Notification
- Workspace Switcher

---

# 33. Dock কী?

Dock হলো Frequently Used Application ও Running Application-এর Shortcut Area।

উদাহরণ—

- Firefox
- Files
- Terminal
- Software Center
- Settings

Application Icon-এ Right-click করে Dock-এ Pin করা যায়।

---

# 34. System Tray কী?

System Tray-তে Background Application ও System Status দেখায়।

উদাহরণ—

- Network
- Sound
- Battery
- Bluetooth
- VPN
- Update
- Cloud Sync

---

# 35. Notification System

Application ও System Event-এর Message Notification Area-তে দেখা যায়।

উদাহরণ—

- Software Update
- Battery Low
- Network Connected
- Download Complete
- Calendar Reminder
- Security Warning

## সতর্কতা

অজানা Software-এর Notification থেকে Link Click করার আগে Source যাচাই করুন।

---

# 36. Workspace কী?

Workspace হলো Virtual Desktop।

একই Monitor-এ একাধিক আলাদা Working Area ব্যবহার করা যায়।

উদাহরণ—

```text
Workspace 1: Browser
Workspace 2: Terminal
Workspace 3: Documentation
Workspace 4: Communication
```

## সুবিধা

- Window Organization
- Focus বাড়ে
- Multitasking সহজ
- Screen Clutter কমে

---

# 37. Workspace ব্যবহার

GNOME-এ `Super` Key চাপলে Workspace দেখা যায়।

অনেক Desktop-এ Shortcut—

```text
Ctrl + Alt + Left
Ctrl + Alt + Right
```

তবে Distribution ও Desktop অনুযায়ী Shortcut ভিন্ন হতে পারে।

---

# 38. Window Control

প্রতিটি Application Window-এ সাধারণত থাকে—

- Minimize
- Maximize
- Restore
- Close
- Move
- Resize

## Window Switch

```text
Alt + Tab
```

Running Application-এর মধ্যে Switch করতে ব্যবহৃত হয়।

---

# 39. Window Snap

Window Screen-এর একপাশে Drag করলে Half-screen Layout হতে পারে।

Shortcut অনেক Desktop-এ—

```text
Super + Left
Super + Right
```

এটি দুইটি Application পাশাপাশি ব্যবহারে সুবিধাজনক।

---

# 40. File Manager কী?

File Manager Graphically File ও Directory Manage করতে সাহায্য করে।

প্রধান File Manager—

| Desktop | File Manager |
|---|---|
| GNOME | Files/Nautilus |
| KDE Plasma | Dolphin |
| XFCE | Thunar |
| Cinnamon | Nemo |
| MATE | Caja |
| LXQt | PCManFM-Qt |

---

# 41. File Manager-এর সাধারণ কাজ

- Folder Open
- File Open
- New Folder
- Copy
- Cut
- Paste
- Rename
- Delete
- Search
- Sort
- Hidden File দেখা
- Properties দেখা
- Permission দেখা
- USB Drive Access

---

# 42. New Folder তৈরি

File Manager-এ—

```text
Right-click → New Folder
```

Name দিন—

```text
Linux-Lab
```

Terminal-এ একই কাজ—

```bash
mkdir Linux-Lab
```

---

# 43. File Copy, Move ও Rename

## Copy

```text
Right-click → Copy → Destination → Paste
```

Shortcut—

```text
Ctrl + C
Ctrl + V
```

## Move

```text
Ctrl + X
Ctrl + V
```

## Rename

অনেক File Manager-এ—

```text
F2
```

---

# 44. File Delete

সাধারণ Delete করলে File Trash-এ যায়।

Shortcut—

```text
Delete
```

Permanent Delete—

```text
Shift + Delete
```

> Permanent Delete করার আগে নিশ্চিত হন। Trash থেকে সাধারণত Restore করা যায়, কিন্তু Permanent Delete সহজে ফেরত পাওয়া যায় না।

---

# 45. Trash কী?

Trash Delete করা File সাময়িকভাবে রাখে।

এখান থেকে—

- Restore
- Permanently Delete
- Empty Trash

করা যায়।

## সতর্কতা

Sensitive File শুধু Trash-এ পাঠালেই Securely Erase হয় না।

---

# 46. Hidden File

Linux-এ যে File বা Folder-এর Name Dot `.` দিয়ে শুরু হয়, সেটি Hidden।

উদাহরণ—

```text
.bashrc
.config
.local
.ssh
```

File Manager-এ Hidden File দেখার Shortcut—

```text
Ctrl + H
```

Terminal-এ—

```bash
ls -a
```

---

# 47. File Properties

File-এর ওপর Right-click করে `Properties` খুললে দেখা যায়—

- Name
- Type
- Size
- Location
- Modified Time
- Owner
- Group
- Permission

---

# 48. File Permission GUI থেকে দেখা

Properties-এর `Permissions` Tab-এ দেখা যেতে পারে—

- Owner
- Group
- Read
- Write
- Execute

Permission পরিবর্তনের আগে এর Security Impact বুঝতে হবে।

সব File-এ Full Permission দেওয়া নিরাপদ নয়।

---

# 49. Mount এবং Unmount

USB Drive Insert করলে File Manager-এ Device দেখা যায়।

Open করলে সাধারণত Automatically Mount হয়।

Safe Remove করার আগে—

```text
Eject বা Unmount
```

করতে হবে।

## কেন?

Data Write সম্পূর্ণ না হলে USB সরাসরি খুললে File Corrupt হতে পারে।

---

# 50. Network Location

File Manager দিয়ে Remote Server Access করা যায়।

Common Protocol—

- SMB
- SFTP
- FTP
- WebDAV

উদাহরণ—

```text
sftp://user@server-ip
```

Authentication ছাড়া অজানা Network Share Access করা উচিত নয়।

---

# 51. System Settings

System Settings থেকে Linux Desktop-এর Hardware ও User Configuration পরিবর্তন করা যায়।

সাধারণ Section—

- Network
- Wi-Fi
- Bluetooth
- Display
- Sound
- Power
- Keyboard
- Mouse
- Touchpad
- Users
- Date & Time
- Privacy
- Appearance
- Accessibility
- Notifications
- Sharing

---

# 52. Display Settings

Display Settings থেকে—

- Resolution
- Refresh Rate
- Orientation
- Scale
- Primary Monitor
- Multi-monitor Position
- Night Light

পরিবর্তন করা যায়।

## Resolution কী?

Screen-এ কত Pixel দেখাবে।

উদাহরণ—

```text
1920 × 1080
```

---

# 53. Display Scale

High-resolution Screen-এ Text ছোট হলে Scale বাড়ানো যায়।

উদাহরণ—

```text
100%
125%
150%
200%
```

Scale পরিবর্তনের পর কিছু Application Restart লাগতে পারে।

---

# 54. Multi-monitor Setup

একাধিক Monitor থাকলে—

- Extend
- Mirror
- Primary Display
- Position
- Rotation

Configure করা যায়।

## Extend

প্রতিটি Monitor আলাদা Working Area।

## Mirror

সব Monitor-এ একই Screen।

---

# 55. Sound Settings

Sound Settings থেকে—

- Output Device
- Input Device
- Volume
- Microphone
- Application Volume
- Balance

পরিবর্তন করা যায়।

## Basic Command Check

Audio Device—

```bash
pactl list short sinks
```

কিছু System-এ PipeWire ব্যবহার হলেও `pactl` Compatibility Tool কাজ করতে পারে।

---

# 56. Network Settings

Network Settings থেকে—

- Wi-Fi Connect
- Wired Network
- VPN
- Proxy
- IP Address
- DNS
- Default Route

Configure করা যায়।

## DHCP

Automatic IP Configuration।

## Static IP

Manual IP Configuration।

Beginner Desktop-এ সাধারণত DHCP যথেষ্ট।

---

# 57. Wi-Fi Connect

সাধারণ ধাপ—

1. Network Icon Click
2. Wi-Fi Enable
3. Network Name নির্বাচন
4. Password দিন
5. Connect

## Security

Open Wi-Fi ব্যবহার করলে Sensitive Login ও Data Transfer এড়িয়ে চলুন।

---

# 58. Bluetooth Settings

Bluetooth দিয়ে—

- Headphone
- Keyboard
- Mouse
- Phone
- Speaker

Connect করা যায়।

Pairing-এর আগে Device Name যাচাই করুন।

---

# 59. Power Settings

Power Settings থেকে—

- Screen Blank Time
- Automatic Suspend
- Power Mode
- Battery Percentage
- Lid Close Action
- Power Button Action

Configure করা যায়।

## Laptop-এর জন্য

Battery Saving দরকার হলে Power Saver Mode ব্যবহার করা যায়।

---

# 60. Keyboard Settings

Keyboard Settings থেকে—

- Layout
- Language
- Repeat Speed
- Shortcut
- Input Source

পরিবর্তন করা যায়।

## Bangla Keyboard

Input Source-এ Bangla Layout Add করা যায়।

উদাহরণ—

- Bangla
- Avro/Phonetic, যদি Package Support থাকে
- Probhat

---

# 61. Mouse ও Touchpad Settings

Configure করা যায়—

- Pointer Speed
- Natural Scrolling
- Tap to Click
- Two-finger Scroll
- Right-click Method
- Touchpad Disable

---

# 62. User Settings

User Settings থেকে—

- User Name
- Account Type
- Password
- Profile Picture
- Automatic Login

পরিবর্তন করা যায়।

Administrative User Change করতে Authentication প্রয়োজন।

---

# 63. Standard User এবং Administrator

## Standard User

সাধারণ কাজ করতে পারে, কিন্তু System-wide Change সীমিত।

## Administrator

`sudo` ব্যবহার করে Administrative Task করতে পারে।

Daily Work-এর জন্য Standard Privilege ব্যবহার নিরাপদ।

---

# 64. Date ও Time Settings

সঠিক Date ও Time গুরুত্বপূর্ণ।

কারণ—

- Log Analysis
- SSL Certificate
- Authentication
- Update
- Email
- Incident Investigation

বাংলাদেশ Time Zone—

```text
Asia/Dhaka
```

Command—

```bash
timedatectl
```

---

# 65. Appearance Settings

Appearance থেকে—

- Light Mode
- Dark Mode
- Wallpaper
- Accent
- Icon Size
- Dock Position

পরিবর্তন করা যায়।

## সতর্কতা

Unofficial Theme ও Extension Install করার আগে Source যাচাই করুন।

---

# 66. Accessibility

Accessibility Feature—

- Screen Reader
- High Contrast
- Large Text
- Zoom
- On-screen Keyboard
- Visual Alert
- Sticky Key
- Mouse Key

সব User-এর জন্য Technology ব্যবহার সহজ করতে এগুলো গুরুত্বপূর্ণ।

---

# 67. Software Center কী?

Software Center হলো Graphical Package Installation Tool।

Distribution অনুযায়ী নাম ভিন্ন হতে পারে—

- Ubuntu App Center
- GNOME Software
- KDE Discover
- Linux Mint Software Manager

---

# 68. Software Center-এর কাজ

- Application Search
- Install
- Remove
- Update
- Category Browse
- Screenshot দেখা
- Description দেখা
- Review দেখা
- Permission Information দেখা

---

# 69. Software Install করার নিরাপদ পদ্ধতি

Software Install-এর Preferred Order—

1. Official Distribution Repository
2. Official Vendor Repository
3. Verified Flatpak
4. Verified Snap
5. Official `.deb` বা `.rpm`
6. Source Build, যদি প্রয়োজন ও বুঝে করা হয়

Unknown Website থেকে Random Installer Download করা ঝুঁকিপূর্ণ।

---

# 70. Native Package কী?

Distribution-এর নিজস্ব Package Format।

উদাহরণ—

- Ubuntu/Debian — `.deb`
- Fedora/RHEL — `.rpm`

Native Package System-এর সঙ্গে ভালো Integration দেয়।

---

# 71. Snap কী?

Snap একটি Universal Package Format, যা Canonical তৈরি করেছে।

## সুবিধা

- Dependency Bundle
- Auto Update
- Sandboxing
- বিভিন্ন Distribution-এ ব্যবহার

## সীমাবদ্ধতা

- Package Size বড় হতে পারে
- Startup ধীর হতে পারে
- Central Store নির্ভরতা

---

# 72. Flatpak কী?

Flatpak Linux Desktop Application Distribution-এর একটি Universal Format।

## সুবিধা

- Sandboxing
- Cross-distribution
- Modern Desktop App
- Flathub Repository
- Permission Control

## সতর্কতা

Install করার আগে Publisher, Permission ও Source যাচাই করুন।

---

# 73. AppImage কী?

AppImage একটি Portable Application Format।

অনেক ক্ষেত্রে Install ছাড়াই File Executable করে চালানো যায়।

উদাহরণ—

```bash
chmod +x application.AppImage
./application.AppImage
```

Unknown AppImage চালানোর আগে Source যাচাই করুন।

---

# 74. Software Remove

Software Center থেকে—

```text
Installed → Application → Remove
```

Terminal-এ Ubuntu/Debian—

```bash
sudo apt remove package-name
```

Configuration-সহ Remove—

```bash
sudo apt purge package-name
```

---

# 75. Software Update

Graphical Update Tool বা Terminal ব্যবহার করা যায়।

Ubuntu/Debian—

```bash
sudo apt update
sudo apt upgrade
```

Fedora—

```bash
sudo dnf upgrade
```

System Update নিয়মিত করা Security-এর জন্য গুরুত্বপূর্ণ।

---

# 76. Terminal কী?

Terminal হলো CLI ব্যবহার করার Graphical Application।

Desktop Environment অনুযায়ী Terminal Application—

- GNOME Terminal
- Konsole
- XFCE Terminal
- Tilix
- Alacritty
- Kitty

---

# 77. Terminal খোলার পদ্ধতি

সাধারণ Shortcut—

```text
Ctrl + Alt + T
```

অন্য পদ্ধতি—

- Application Menu-তে Terminal Search
- File Manager থেকে Open in Terminal
- Desktop Right-click, কিছু DE-তে

---

# 78. Terminal Prompt বোঝা

উদাহরণ—

```text
boni@linux-lab:~$
```

এখানে—

- `boni` = Username
- `linux-lab` = Hostname
- `~` = Home Directory
- `$` = Normal User

Root Prompt সাধারণত—

```text
#
```

---

# 79. GUI ও Terminal একসঙ্গে ব্যবহার

উদাহরণ—

1. File Manager-এ Folder Open করুন
2. Right-click করুন
3. `Open in Terminal`
4. Command চালান—

```bash
pwd
ls
```

এতে GUI Location ও CLI Path-এর সম্পর্ক বুঝতে সুবিধা হয়।

---

# 80. Common Keyboard Shortcuts

| Shortcut | কাজ |
|---|---|
| `Ctrl + Alt + T` | Terminal খোলা |
| `Alt + Tab` | Window Switch |
| `Ctrl + C` | Copy |
| `Ctrl + X` | Cut |
| `Ctrl + V` | Paste |
| `Ctrl + Z` | Undo |
| `Ctrl + A` | Select All |
| `Ctrl + S` | Save |
| `Ctrl + F` | Search |
| `Ctrl + H` | Hidden File Show/Hide |
| `Super` | Application Overview |
| `Super + L` | Lock Screen |
| `PrtSc` | Screenshot |
| `Alt + F4` | Window Close |

Shortcut Desktop ও Application অনুযায়ী ভিন্ন হতে পারে।

---

# 81. Screenshot নেওয়া

`PrtSc` Key পুরো Screen Capture করতে পারে।

অনেক Desktop-এ—

```text
Shift + PrtSc
```

Area Select করতে ব্যবহৃত হয়।

GNOME Screenshot Tool থেকে—

- Full Screen
- Window
- Selection
- Screen Recording

করা যায়।

## Security

Screenshot Share করার আগে—

- Password
- Email
- IP Address
- Personal File
- Confidential Data

Hide করুন।

---

# 82. Lock Screen

Computer ছেড়ে গেলে Lock করা উচিত।

Shortcut—

```text
Super + L
```

অথবা—

```text
Ctrl + Alt + L
```

Distribution অনুযায়ী ভিন্ন হতে পারে।

---

# 83. Logout কী?

Logout করলে Current User Session বন্ধ হয়, কিন্তু Computer চালু থাকে।

Logout-এর আগে Unsaved Work Save করুন।

---

# 84. Switch User

এক User Session বন্ধ না করে অন্য User Login করতে পারে।

## ব্যবহার

- Shared Computer
- Administrator Support
- Multiuser Lab

## সতর্কতা

একাধিক Active Session RAM বেশি ব্যবহার করতে পারে।

---

# 85. Suspend কী?

Suspend System State RAM-এ রেখে Low-power Mode-এ যায়।

## সুবিধা

- দ্রুত Resume
- Power Save

## সীমাবদ্ধতা

- Battery শেষ হলে Session হারাতে পারে
- কিছু Hardware Resume Problem করতে পারে

---

# 86. Hibernate কী?

Hibernate System State Disk-এর Swap Area-তে Save করে Computer বন্ধ করে।

## সুবিধা

- Power ব্যবহার প্রায় নেই
- Session Restore

## সীমাবদ্ধতা

- পর্যাপ্ত Swap প্রয়োজন
- সব Distribution-এ Default Enabled নয়
- Encryption ও Driver-এর সঙ্গে সমস্যা হতে পারে

---

# 87. Restart

Restart Operating System বন্ধ করে আবার চালু করে।

GUI থেকে Power Menu ব্যবহার করা যায়।

Terminal—

```bash
sudo reboot
```

---

# 88. Shutdown

System নিরাপদভাবে বন্ধ করে।

Terminal—

```bash
sudo shutdown now
```

অথবা—

```bash
sudo poweroff
```

Power Button ধরে Force Shutdown শুধু System Hang হলে শেষ উপায় হিসেবে ব্যবহার করা উচিত।

---

# 89. Shutdown এবং Force Power Off-এর পার্থক্য

## Normal Shutdown

- Process বন্ধ করে
- Data Save করে
- File System Unmount করে
- Service Stop করে

## Force Power Off

- Data Loss হতে পারে
- File System Corrupt হতে পারে
- Database Damage হতে পারে
- Unsaved Work হারায়

---

# 90. Default Application

কোন File Type কোন Application দিয়ে খুলবে, তা Default Application নির্ধারণ করে।

উদাহরণ—

- Web Link → Firefox
- Text File → Text Editor
- PDF → Document Viewer
- Image → Image Viewer

Properties বা Settings থেকে Default App পরিবর্তন করা যায়।

---

# 91. MIME Type কী?

MIME Type File-এর Content Type বোঝায়।

উদাহরণ—

```text
text/plain
image/png
application/pdf
```

Linux Desktop MIME Type অনুযায়ী Default Application নির্বাচন করতে পারে।

Command—

```bash
file filename
```

---

# 92. Desktop Customization

Customize করা যায়—

- Wallpaper
- Theme
- Icon
- Cursor
- Font
- Panel
- Dock
- Shortcut
- Workspace
- Window Effect

## Best Practice

একসঙ্গে অনেক পরিবর্তন না করে ধাপে ধাপে করুন।

---

# 93. GNOME Extensions

GNOME Extension Desktop Feature বাড়ায়।

উদাহরণ—

- Dash to Dock
- Clipboard Indicator
- System Monitor
- User Theme

## ঝুঁকি

- Version Compatibility
- Performance Issue
- Security Risk
- Login Problem

Trusted Source ছাড়া Extension Install করবেন না।

---

# 94. KDE Widgets

KDE Plasma Widget দিয়ে—

- Clock
- CPU Monitor
- Network Monitor
- Weather
- Notes
- Launcher

যোগ করা যায়।

অতিরিক্ত Widget Resource ও Stability প্রভাবিত করতে পারে।

---

# 95. Theme Install Security

Unknown Theme Package-এর মধ্যে Malicious Script থাকতে পারে।

Theme Install-এর আগে—

- Source যাচাই
- Community Review
- File Content
- Installation Script
- Permission

পরীক্ষা করুন।

---

# 96. Desktop Environment Install

একই Linux System-এ একাধিক Desktop Environment Install করা যায়।

Ubuntu-তে উদাহরণ—

```bash
sudo apt install xubuntu-desktop
```

অথবা—

```bash
sudo apt install kubuntu-desktop
```

## সতর্কতা

একাধিক Desktop Environment Install করলে—

- Duplicate Application
- Settings Conflict
- Display Manager নির্বাচন
- Theme Conflict
- বেশি Disk Usage

হতে পারে।

Beginner-এর জন্য আলাদা VM ব্যবহার করা সহজ।

---

# 97. Login Screen থেকে Session নির্বাচন

একাধিক Desktop Environment থাকলে Login Screen-এ Gear বা Session Menu থেকে Desktop নির্বাচন করা যায়।

উদাহরণ—

- Ubuntu
- GNOME on Xorg
- Plasma
- XFCE Session

---

# 98. Desktop Environment শনাক্ত করা

Terminal-এ—

```bash
echo $XDG_CURRENT_DESKTOP
```

উদাহরণ Output—

```text
GNOME
```

Session Type—

```bash
echo $XDG_SESSION_TYPE
```

Output—

```text
wayland
```

অথবা—

```text
x11
```

---

# 99. Display Manager Status

GNOME System-এ—

```bash
systemctl status gdm
```

KDE System-এ—

```bash
systemctl status sddm
```

LightDM System-এ—

```bash
systemctl status lightdm
```

---

# 100. Graphical Target কী?

systemd-এ Graphical Desktop Boot-এর Target—

```text
graphical.target
```

Default Target দেখুন—

```bash
systemctl get-default
```

Graphical Target Set—

```bash
sudo systemctl set-default graphical.target
```

CLI Target—

```text
multi-user.target
```

---

# 101. Desktop Slow হলে কারণ

- RAM কম
- CPU Usage বেশি
- Disk Slow
- অনেক Startup Application
- Heavy Extension
- Graphics Driver Problem
- Storage Full
- Update Pending
- Swap Excessive
- Background Process

---

# 102. Desktop Performance Check

Memory—

```bash
free -h
```

CPU ও Process—

```bash
top
```

Disk Space—

```bash
df -h
```

Load—

```bash
uptime
```

---

# 103. Startup Application Manage

Login-এর সময় স্বয়ংক্রিয়ভাবে চালু হওয়া Application Startup Application।

অপ্রয়োজনীয় Startup App Disable করলে Login দ্রুত হতে পারে।

তবে Security Agent, Backup Agent বা Organization Tool Disable করবেন না।

---

# 104. Application Hang হলে

GUI থেকে Window Close চেষ্টা করুন।

না হলে System Monitor দিয়ে Process End করা যায়।

Terminal—

```bash
ps aux
```

Process খুঁজুন—

```bash
pgrep application-name
```

Terminate—

```bash
kill PID
```

Force Kill শেষ উপায়—

```bash
kill -9 PID
```

---

# 105. Desktop Freeze হলে

প্রথমে অপেক্ষা করুন।

তারপর—

1. `Alt + F2` বা Application Switch চেষ্টা
2. `Ctrl + Alt + T` দিয়ে Terminal
3. TTY-তে যান
4. Problem Process বন্ধ করুন
5. প্রয়োজন হলে Reboot

TTY Shortcut—

```text
Ctrl + Alt + F3
```

Graphical Session-এ ফিরে আসার Key Distribution অনুযায়ী ভিন্ন হতে পারে।

---

# 106. TTY কী?

TTY হলো Text-based Virtual Console।

GUI কাজ না করলেও TTY-তে Login করে System Troubleshoot করা যায়।

Command—

```bash
who
top
systemctl status display-manager
journalctl -b
```

---

# 107. Login Loop সমস্যা

Password দেওয়ার পর আবার Login Screen-এ ফিরে এলে Login Loop হতে পারে।

সম্ভাব্য কারণ—

- Home Directory Permission
- Disk Full
- Broken Desktop Configuration
- Display Manager Problem
- Graphics Driver
- `.Xauthority` Problem
- Session Package Error

## Basic Check

Disk—

```bash
df -h
```

Home Permission—

```bash
ls -ld ~
```

Log—

```bash
journalctl -b -p err
```

---

# 108. Black Screen সমস্যা

সম্ভাব্য কারণ—

- Graphics Driver
- Display Manager
- Wrong Session
- Wayland Compatibility
- Monitor Configuration
- Update Failure

## Basic Troubleshooting

TTY-তে Login করুন।

Display Manager Status—

```bash
systemctl status display-manager
```

Restart—

```bash
sudo systemctl restart display-manager
```

> Restart করলে Current Graphical Session বন্ধ হতে পারে। Unsaved Work হারাতে পারে।

---

# 109. Screen Resolution ভুল

সম্ভাব্য কারণ—

- Graphics Driver
- VirtualBox Guest Additions নেই
- VMware Tools নেই
- Display Server Issue
- Monitor Detection Problem

VM হলে Guest Additions বা VMware Tools Install করুন।

Display Information—

```bash
xrandr
```

`xrandr` সাধারণত X11 Session-এ বেশি কার্যকর।

---

# 110. Sound কাজ না করলে

Check করুন—

- Mute আছে কি না
- সঠিক Output Device
- Application Volume
- Bluetooth Profile
- Cable
- Service

Audio Device—

```bash
pactl list short sinks
```

Service ও Log—

```bash
systemctl --user status pipewire
```

---

# 111. Wi-Fi Icon নেই

সম্ভাব্য কারণ—

- NetworkManager বন্ধ
- Driver Problem
- Airplane Mode
- Hardware Disabled
- Desktop Applet Missing

Status—

```bash
systemctl status NetworkManager
```

Device—

```bash
nmcli device
```

---

# 112. File Manager USB দেখাচ্ছে না

Check করুন—

```bash
lsblk
```

Kernel Message—

```bash
dmesg | tail
```

Device Detect হলেও Mount না হলে File System বা Permission Problem হতে পারে।

---

# 113. Software Center কাজ না করলে

সম্ভাব্য কারণ—

- Internet Problem
- Repository Update Problem
- Package Manager Lock
- Cache Problem
- Background Update চলছে

Ubuntu/Debian-এ—

```bash
sudo apt update
```

Error Message পড়ে Problem শনাক্ত করুন।

---

# 114. Package Manager Lock

একই সময়ে দুইটি Package Manager চললে Lock Error হতে পারে।

উদাহরণ—

- Software Center Update চলছে
- Terminal থেকে `apt` চালানো হয়েছে

কিছুক্ষণ অপেক্ষা করুন।

Random Lock File Delete করা উচিত নয়, কারণ Package Database Corrupt হতে পারে।

---

# 115. Desktop Security Best Practices

- Screen Lock ব্যবহার
- Strong Password
- Auto Login Disable
- Unknown Extension Install না করা
- Official Repository ব্যবহার
- System Update
- Browser Update
- Public Wi-Fi-তে সতর্কতা
- USB Device যাচাই
- Sensitive Screenshot Share না করা
- Backup রাখা
- Standard User ব্যবহার

---

# 116. Privacy Settings

Privacy Settings থেকে—

- Location Service
- Recent File
- Screen Lock
- Camera
- Microphone
- Application Permission
- Usage History

Manage করা যায়।

প্রয়োজন ছাড়া Permission Disable রাখা ভালো।

---

# 117. Screen Lock Timeout

Short Timeout Security বাড়ায়।

উদাহরণ—

```text
5 বা 10 মিনিট
```

Shared Office বা Public Environment-এ Automatic Lock Enable রাখা উচিত।

---

# 118. Browser Password ও Desktop Keyring

Linux Desktop-এ Password ও Secret সংরক্ষণের জন্য Keyring বা Wallet ব্যবহার হতে পারে।

উদাহরণ—

- GNOME Keyring
- KDE Wallet

এগুলো—

- Wi-Fi Password
- Application Secret
- SSH Key Passphrase
- Browser Credential

সংরক্ষণ করতে পারে।

---

# 119. Keyring Password

সাধারণত Login Password-এর সঙ্গে Keyring Unlock হয়।

Login Password পরিবর্তন করলে কখনও Keyring Password আলাদা হয়ে যেতে পারে।

Unknown Popup-এ Password দেওয়ার আগে Application যাচাই করুন।

---

# 120. Backup গুরুত্বপূর্ণ কেন?

Desktop User-এর গুরুত্বপূর্ণ Data সাধারণত `/home` Directory-তে থাকে।

Backup করুন—

- Documents
- Pictures
- Projects
- SSH Keys
- Browser Bookmark
- Configuration
- Study Notes

Backup শুধু একই Disk-এর অন্য Folder-এ রাখলে যথেষ্ট নয়।

---

# 121. Practical Lab 01: Desktop শনাক্ত করুন

Terminal খুলে—

```bash
echo $XDG_CURRENT_DESKTOP
echo $XDG_SESSION_TYPE
```

নিচের তথ্য লিখুন—

- Desktop Environment
- Session Type
- Distribution
- Kernel Version

---

# 122. Practical Lab 02: Desktop Navigation

Tasks—

1. Application Menu খুলুন
2. Firefox চালু করুন
3. File Manager খুলুন
4. Settings খুলুন
5. Terminal খুলুন
6. `Alt + Tab` ব্যবহার করুন
7. দুইটি Workspace ব্যবহার করুন

---

# 123. Practical Lab 03: File Manager

নিজের Home Directory-তে—

1. `Linux-Lab` Folder তৈরি
2. `notes.txt` File তৈরি
3. File Copy
4. File Rename
5. Hidden File দেখুন
6. Trash-এ পাঠান
7. Restore করুন

Terminal দিয়ে Verify—

```bash
ls -la
```

---

# 124. Practical Lab 04: System Settings

নিচের Setting Review করুন—

- Display Resolution
- Time Zone
- Keyboard Layout
- Sound Output
- Network
- Power
- Screen Lock

Security বা Network Setting পরিবর্তনের আগে Current Value Note করুন।

---

# 125. Practical Lab 05: Software Center

Official Software Center থেকে একটি Safe Application Install করুন।

উদাহরণ—

```text
GIMP
VLC
LibreOffice
```

তারপর—

- Application চালান
- Version দেখুন
- Remove করুন

---

# 126. Practical Lab 06: Terminal ও GUI

File Manager-এ একটি Folder খুলে `Open in Terminal` করুন।

Command—

```bash
pwd
ls -la
touch terminal-file.txt
```

File Manager-এ নতুন File দেখা যাচ্ছে কি না যাচাই করুন।

---

# 127. Practical Lab 07: Workspace

Workspace সাজান—

```text
Workspace 1: Browser
Workspace 2: Terminal
Workspace 3: File Manager
```

Keyboard দিয়ে Workspace Switch করুন।

---

# 128. Practical Lab 08: Lock ও Session

অনুশীলন করুন—

- Screen Lock
- Unlock
- Switch User, যদি Test User থাকে
- Logout
- Login

Unsaved Work আগে Save করুন।

---

# 129. Practice Tasks

## Task 01

GUI ও CLI-এর পাঁচটি পার্থক্য লিখুন।

## Task 02

Desktop Environment, Window Manager ও Display Manager-এর পার্থক্য লিখুন।

## Task 03

GNOME, KDE Plasma, XFCE ও Cinnamon তুলনা করুন।

## Task 04

আপনার System-এর Desktop Environment শনাক্ত করুন।

## Task 05

File Manager দিয়ে Hidden File দেখুন।

## Task 06

একটি USB Drive Safe Unmount করুন।

## Task 07

Software Center থেকে Application Install করুন।

## Task 08

তিনটি Workspace তৈরি ও ব্যবহার করুন।

## Task 09

Display, Sound ও Power Setting Review করুন।

## Task 10

Desktop Slow হলে কীভাবে Troubleshoot করবেন লিখুন।

---

# 130. Important Terms

| Term | অর্থ |
|---|---|
| GUI | Graphical User Interface |
| CLI | Command Line Interface |
| Desktop Environment | সম্পূর্ণ Graphical Working Environment |
| Window Manager | Window Position ও Behaviour নিয়ন্ত্রণ করে |
| Display Manager | Graphical Login Screen |
| Display Server | Application ও Display Hardware-এর যোগাযোগ |
| X11 | পুরোনো Graphical Display System |
| Wayland | আধুনিক Display Protocol |
| Panel | Application ও System Status Bar |
| Dock | Application Shortcut Area |
| Workspace | Virtual Desktop |
| File Manager | File ও Folder Manage করার GUI Tool |
| System Tray | Background App ও Status Area |
| Software Center | Graphical Software Management Tool |
| Flatpak | Universal Desktop Package Format |
| Snap | Universal Package Format |
| AppImage | Portable Linux Application Format |
| TTY | Text-based Virtual Console |
| Keyring | Password ও Secret Storage |
| Suspend | RAM-এ Session রেখে Low-power Mode |
| Hibernate | Disk-এ Session Save করে Power Off |

---

# 131. Module Summary

এই মডিউলে আমরা শিখেছি—

- GUI Graphical Interface এবং CLI Text Command Interface
- Desktop Environment সম্পূর্ণ Graphical Working Environment দেয়
- Window Manager Window পরিচালনা করে
- Display Manager Graphical Login Screen দেয়
- X11 পুরোনো এবং Wayland আধুনিক Display Protocol
- GNOME Clean ও Modern
- KDE Plasma Highly Customizable
- XFCE Lightweight
- Cinnamon Windows User-এর জন্য পরিচিত
- File Manager দিয়ে File, Folder ও USB Manage করা যায়
- System Settings দিয়ে Display, Network, Sound, User ও Power Configure করা যায়
- Software Center দিয়ে Application Install ও Remove করা যায়
- Workspace Multitasking সহজ করে
- Terminal GUI-এর সঙ্গে ব্যবহার করা যায়
- Lock, Logout, Suspend, Restart ও Shutdown-এর কাজ আলাদা
- Desktop Slow, Black Screen, Login Loop ও Sound Problem Log ও Command দিয়ে Troubleshoot করা যায়
- Desktop Security-এর জন্য Screen Lock, Update ও Trusted Software Source জরুরি

---

# 132. Multiple Choice Questions

## MCQ 01

Desktop Environment কী?

A. শুধু Kernel  
B. সম্পূর্ণ Graphical Working Environment  
C. শুধু Package Manager  
D. শুধু Terminal  

**সঠিক উত্তর:** B. সম্পূর্ণ Graphical Working Environment

---

## MCQ 02

GNOME-এর Default File Manager কোনটি?

A. Dolphin  
B. Thunar  
C. Files/Nautilus  
D. Nemo  

**সঠিক উত্তর:** C. Files/Nautilus

---

## MCQ 03

KDE Plasma-এর Default File Manager কোনটি?

A. Dolphin  
B. Caja  
C. Files  
D. Thunar  

**সঠিক উত্তর:** A. Dolphin

---

## MCQ 04

Low-resource Computer-এর জন্য কোন Desktop ভালো?

A. XFCE  
B. Heavy 3D Desktop  
C. শুধু Browser  
D. BIOS  

**সঠিক উত্তর:** A. XFCE

---

## MCQ 05

Graphical Login Screen প্রদান করে কোন Component?

A. Package Manager  
B. Display Manager  
C. Text Editor  
D. Bootloader  

**সঠিক উত্তর:** B. Display Manager

---

## MCQ 06

Hidden File দেখার সাধারণ Shortcut কোনটি?

A. `Ctrl + H`  
B. `Ctrl + P`  
C. `Alt + F4`  
D. `Ctrl + S`  

**সঠিক উত্তর:** A. `Ctrl + H`

---

## MCQ 07

Running Window-এর মধ্যে Switch করতে কোন Shortcut ব্যবহৃত হয়?

A. `Ctrl + C`  
B. `Alt + Tab`  
C. `Ctrl + H`  
D. `Shift + Delete`  

**সঠিক উত্তর:** B. `Alt + Tab`

---

## MCQ 08

Virtual Desktop-কে কী বলা হয়?

A. Repository  
B. Workspace  
C. Partition  
D. Package  

**সঠিক উত্তর:** B. Workspace

---

## MCQ 09

USB Drive খুলে ফেলার আগে কী করা উচিত?

A. Format  
B. Eject বা Unmount  
C. Password Change  
D. Reboot  

**সঠিক উত্তর:** B. Eject বা Unmount

---

## MCQ 10

Desktop Environment শনাক্ত করার Command কোনটি?

A. `echo $XDG_CURRENT_DESKTOP`  
B. `rm -rf /`  
C. `passwd`  
D. `df -h`  

**সঠিক উত্তর:** A. `echo $XDG_CURRENT_DESKTOP`

---

# 133. Interview Questions and Answers

## Interview Question 01: Desktop Environment কী?

**উত্তর:**  
Desktop Environment হলো Linux-এর সম্পূর্ণ Graphical Working Environment। এতে Window Manager, Panel, Application Menu, File Manager, System Settings, Notification এবং Default Application থাকে।

---

## Interview Question 02: Desktop Environment এবং Window Manager-এর পার্থক্য কী?

**উত্তর:**  
Window Manager শুধু Application Window-এর Position, Size, Focus ও Decoration নিয়ন্ত্রণ করে। Desktop Environment Window Manager-এর পাশাপাশি File Manager, Panel, Settings, Menu ও অন্যান্য Graphical Tool প্রদান করে।

---

## Interview Question 03: Display Manager কী?

**উত্তর:**  
Display Manager হলো Graphical Login Service। এটি User Authentication, Session Selection এবং Desktop Environment চালু করার কাজ করে। উদাহরণ: GDM, SDDM ও LightDM।

---

## Interview Question 04: X11 এবং Wayland-এর পার্থক্য কী?

**উত্তর:**  
X11 পুরোনো ও Mature Display System, যার Application Compatibility ভালো। Wayland আধুনিক, বেশি Secure এবং Modern Graphics ও Touch Support উন্নত করে, তবে কিছু পুরোনো Application ও Remote Tool-এর Compatibility Issue থাকতে পারে।

---

## Interview Question 05: GNOME এবং KDE Plasma-এর মধ্যে পার্থক্য কী?

**উত্তর:**  
GNOME Clean, Simple এবং Workflow-focused। KDE Plasma Traditional Desktop Layout ও অনেক Customization দেয়। GNOME Beginner ও Touch User-এর জন্য ভালো, KDE Power User ও Customization পছন্দ করা User-এর জন্য উপযোগী।

---

## Interview Question 06: XFCE কোথায় ব্যবহার করা ভালো?

**উত্তর:**  
XFCE Low-resource Computer, পুরোনো Hardware, Virtual Machine এবং Fast Stable Desktop প্রয়োজন এমন Environment-এ ভালো। এটি কম RAM ও CPU ব্যবহার করে।

---

## Interview Question 07: Workspace কী?

**উত্তর:**  
Workspace হলো Virtual Desktop, যা একই Monitor-এ একাধিক আলাদা Working Area তৈরি করে। এর মাধ্যমে Browser, Terminal ও Documentation আলাদা Workspace-এ সাজানো যায়।

---

## Interview Question 08: Linux-এ Hidden File কীভাবে শনাক্ত করা হয়?

**উত্তর:**  
যে File বা Directory-এর নাম Dot `.` দিয়ে শুরু হয়, সেটি Hidden। GUI-তে `Ctrl + H` এবং Terminal-এ `ls -a` দিয়ে Hidden File দেখা যায়।

---

## Interview Question 09: Graphical Desktop Slow হলে কীভাবে Troubleshoot করবেন?

**উত্তর:**  
প্রথমে CPU, Memory, Disk Space, Startup Application, Extension, Graphics Driver ও Background Process Check করব। `top`, `free -h`, `df -h`, `uptime` এবং System Log ব্যবহার করে কারণ শনাক্ত করব।

---

## Interview Question 10: Normal Shutdown কেন গুরুত্বপূর্ণ?

**উত্তর:**  
Normal Shutdown চলমান Process বন্ধ করে, Data Flush করে, File System Unmount করে এবং Service নিরাপদভাবে Stop করে। Force Power Off করলে Data Loss ও File System Corruption হতে পারে।

---

# 134. Final Review Questions

1. GUI ও CLI-এর পার্থক্য কী?
2. Desktop Environment কী কী Component নিয়ে তৈরি?
3. Window Manager কী কাজ করে?
4. Display Manager কী?
5. GNOME, KDE Plasma ও XFCE-এর পার্থক্য কী?
6. Workspace কেন ব্যবহার করা হয়?
7. Hidden File কীভাবে দেখবেন?
8. USB Drive Safe Remove কেন জরুরি?
9. Desktop Slow হলে কী Check করবেন?
10. Screen Lock কেন গুরুত্বপূর্ণ?

---

# ✅ Module Completion Checklist

- [ ] GUI ও CLI-এর পার্থক্য বুঝি
- [ ] Desktop Environment ব্যাখ্যা করতে পারি
- [ ] Window Manager ও Display Manager আলাদা করতে পারি
- [ ] GNOME-এর Basic ব্যবহার জানি
- [ ] KDE Plasma-এর বৈশিষ্ট্য জানি
- [ ] XFCE ও Cinnamon-এর ব্যবহার বুঝি
- [ ] Application Menu ও Panel ব্যবহার করতে পারি
- [ ] Workspace ব্যবহার করতে পারি
- [ ] File Manager দিয়ে File Manage করতে পারি
- [ ] Hidden File দেখতে পারি
- [ ] USB Drive Safe Unmount করতে পারি
- [ ] System Settings পরিবর্তন করতে পারি
- [ ] Software Center ব্যবহার করতে পারি
- [ ] Terminal খুলতে পারি
- [ ] Lock, Logout, Restart ও Shutdown করতে পারি
- [ ] Common Desktop Problem Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 05: Terminal and Shell Basics

পরবর্তী মডিউলে আমরা শিখব—

- Terminal কী
- Shell কী
- Bash Shell
- Command Structure
- Command, Option ও Argument
- Command Prompt
- Root ও Normal User
- Command History
- Tab Completion
- Keyboard Shortcut
- `man`, `help` ও `--help`
- Basic Linux Command

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../03_module/03_module.md) | [Next Module ⏩](../05_module/05_module.md)

</div>
