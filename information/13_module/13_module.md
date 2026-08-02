# Module 13: User and Group Management

<div align="center">

## 👥 Linux User and Group Management

### UID, GID, `/etc/passwd`, `/etc/shadow`, `useradd`, `usermod`, `userdel`, Group, Password ও `sudo`

**Course:** Linux Basic  
**Module:** 13  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux একটি Multiuser Operating System। একটি System-এ Human User, Service Account, Application Account এবং Administrative User থাকতে পারে। সঠিক User ও Group Management না থাকলে Unauthorized Access, Wrong Ownership এবং Security Risk তৈরি হয়।

এই মডিউলে আমরা শিখব—

- Linux User Account কী
- UID ও GID
- Root, Regular ও System User
- `/etc/passwd`, `/etc/shadow`, `/etc/group`
- `useradd` ও `adduser`
- `usermod`, `userdel`
- `groupadd`, `groupmod`, `groupdel`
- Primary ও Supplementary Group
- Password Management
- Account Lock, Unlock ও Expiry
- `sudo` Access
- Safe User Lifecycle Management

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- Linux User ও Group Model বুঝতে পারবেন
- UID/GID শনাক্ত করতে পারবেন
- User Database File পড়তে পারবেন
- User ও Group তৈরি, পরিবর্তন ও Delete করতে পারবেন
- Password ও Account Expiry Manage করতে পারবেন
- `sudo` Access নিরাপদভাবে দিতে পারবেন
- Common User Management Error Troubleshoot করতে পারবেন

---

# 1. Linux User Account কী?

User Account হলো Linux System-এ একটি Identity।

প্রতিটি User-এর সাধারণত থাকে—

- Username
- UID
- Primary GID
- Home Directory
- Login Shell
- Password Information
- Group Membership

---

# 2. User-এর ধরন

## Root User

```text
Username: root
UID: 0
```

সর্বোচ্চ Privilege।

## Regular User

মানুষের Daily Login ও কাজের জন্য।

## System User

Service বা Application চালানোর জন্য।

উদাহরণ—

```text
www-data
nginx
mysql
postgres
```

---

# 3. UID কী?

UID-এর পূর্ণরূপ—

> User Identifier

Linux Username-এর বদলে Numeric UID দিয়ে Ownership ও Process Identity পরিচালনা করে।

Current UID—

```bash
id -u
```

---

# 4. GID কী?

GID-এর পূর্ণরূপ—

> Group Identifier

Current Primary GID—

```bash
id -g
```

সব Group—

```bash
id
```

---

# 5. `/etc/passwd`

User Account Information থাকে।

```bash
cat /etc/passwd
```

একটি Entry—

```text
boni:x:1000:1000:Boni User:/home/boni:/bin/bash
```

Field—

1. Username
2. Password Placeholder
3. UID
4. Primary GID
5. Comment/GECOS
6. Home Directory
7. Login Shell

---

# 6. `/etc/shadow`

Password Hash ও Expiry Information থাকে।

```bash
sudo cat /etc/shadow
```

এটি Sensitive File।

সাধারণ User Read করতে পারে না।

---

# 7. `/etc/group`

Group Information—

```bash
cat /etc/group
```

Entry—

```text
developers:x:1005:boni,rahim
```

Field—

1. Group Name
2. Password Placeholder
3. GID
4. Member List

---

# 8. User Information দেখা

```bash
id username
```

```bash
getent passwd username
```

```bash
getent group groupname
```

---

# 9. Logged-in User

```bash
who
```

```bash
w
```

```bash
users
```

---

# 10. `useradd`

User তৈরি—

```bash
sudo useradd username
```

Home Directoryসহ—

```bash
sudo useradd -m username
```

Bash Shellসহ—

```bash
sudo useradd -m -s /bin/bash username
```

---

# 11. `adduser`

Debian/Ubuntu-তে Interactive Wrapper—

```bash
sudo adduser username
```

এটি সাধারণত—

- Home Directory তৈরি
- Password Prompt
- User Information
- Default Group

Handle করে।

---

# 12. `useradd` বনাম `adduser`

| বিষয় | `useradd` | `adduser` |
|---|---|---|
| ধরন | Low-level Command | Friendly Wrapper |
| Interactive | সাধারণত না | হ্যাঁ |
| Portability | বেশি | Distribution-dependent |
| Automation | ভালো | Manual Setup-এ সহজ |

---

# 13. User তৈরি Verify

```bash
id username
getent passwd username
ls -ld /home/username
```

---

# 14. Password Set

```bash
sudo passwd username
```

নিজের Password—

```bash
passwd
```

---

# 15. Strong Password

ভালো Password—

- দীর্ঘ
- Unique
- সহজে Guess করা যায় না
- Personal Information ছাড়া
- Reused নয়

Production Environment-এ Organization Policy অনুসরণ করুন।

---

# 16. Primary Group

User-এর Default Group।

Check—

```bash
id username
```

---

# 17. Supplementary Group

অতিরিক্ত Group Membership।

উদাহরণ—

```text
sudo
developers
docker
```

---

# 18. Group তৈরি

```bash
sudo groupadd developers
```

Custom GID—

```bash
sudo groupadd -g 1050 developers
```

---

# 19. User-কে Group-এ যোগ

```bash
sudo usermod -aG developers username
```

খুব গুরুত্বপূর্ণ—

- `-a` = Append
- `-G` = Supplementary Groups

`-a` বাদ দিলে Existing Supplementary Group হারাতে পারে।

---

# 20. Group Membership Verify

```bash
id username
groups username
getent group developers
```

---

# 21. Group Change Apply

Existing Login Session নতুন Group সঙ্গে সঙ্গে নাও পেতে পারে।

সমাধান—

- Logout/Login
- New SSH Session
- `newgrp groupname`

---

# 22. Primary Group পরিবর্তন

```bash
sudo usermod -g developers username
```

---

# 23. Supplementary Group Set

```bash
sudo usermod -G developers,admins username
```

এটি Existing Supplementary Group Replace করতে পারে।

সতর্ক থাকুন।

---

# 24. Group থেকে User Remove

Debian/Ubuntu—

```bash
sudo deluser username groupname
```

Portable Approach—

```bash
sudo gpasswd -d username groupname
```

---

# 25. `gpasswd`

Group Administration—

```bash
sudo gpasswd -a username developers
sudo gpasswd -d username developers
```

---

# 26. User Comment পরিবর্তন

```bash
sudo usermod -c "Full Name" username
```

---

# 27. Login Shell পরিবর্তন

```bash
sudo usermod -s /bin/bash username
```

User নিজে—

```bash
chsh
```

Allowed Shell—

```bash
cat /etc/shells
```

---

# 28. Home Directory পরিবর্তন

```bash
sudo usermod -d /new/home username
```

Existing Data Moveসহ—

```bash
sudo usermod -d /new/home -m username
```

User Login থাকলে Operation না করাই ভালো।

---

# 29. Username পরিবর্তন

```bash
sudo usermod -l newname oldname
```

Home Directory ও Ownership আলাদাভাবে Review করতে হবে।

---

# 30. User Lock

```bash
sudo usermod -L username
```

অথবা—

```bash
sudo passwd -l username
```

---

# 31. User Unlock

```bash
sudo usermod -U username
```

অথবা—

```bash
sudo passwd -u username
```

---

# 32. Account Expiry

```bash
sudo usermod -e 2026-12-31 username
```

Expiry Remove—

```bash
sudo usermod -e "" username
```

---

# 33. Password Expiry Information

```bash
sudo chage -l username
```

---

# 34. Password Maximum Age

```bash
sudo chage -M 90 username
```

Minimum Age—

```bash
sudo chage -m 1 username
```

Warning Days—

```bash
sudo chage -W 7 username
```

---

# 35. Force Password Change

```bash
sudo chage -d 0 username
```

পরবর্তী Login-এ Password Change চাইবে।

---

# 36. Non-login Service Account

```bash
sudo useradd -r -s /usr/sbin/nologin serviceuser
```

Distribution অনুযায়ী `nologin` Path ভিন্ন হতে পারে।

Check—

```bash
command -v nologin
```

---

# 37. `/bin/false` বনাম `nologin`

দুটিই Interactive Login বন্ধ করতে পারে।

`nologin` User-friendly Message দিতে পারে এবং Service Account-এর জন্য বেশি পরিষ্কার।

---

# 38. User Delete

```bash
sudo userdel username
```

Home Directoryসহ—

```bash
sudo userdel -r username
```

> User Data Backup ছাড়া `-r` ব্যবহার করবেন না।

---

# 39. User Delete-এর আগে Checklist

- User এখনও Employee/Service Owner কি না
- Active Process আছে কি না
- Login Session আছে কি না
- File Ownership কোথায় আছে
- Mail/Crontab আছে কি না
- Backup নেওয়া হয়েছে কি না
- Access Revocation Approved কি না

---

# 40. User Process দেখুন

```bash
ps -u username
```

Login—

```bash
who
```

---

# 41. User-owned File খুঁজুন

```bash
sudo find /home /srv /var -user username 2>/dev/null
```

Production-এ Scope সীমিত রাখুন।

---

# 42. Group-owned File খুঁজুন

```bash
sudo find /srv -group developers 2>/dev/null
```

---

# 43. User Delete-এর পর Orphan File

Numeric UID Ownership দেখা যেতে পারে।

```bash
find /path -nouser
```

Group—

```bash
find /path -nogroup
```

---

# 44. Group Rename

```bash
sudo groupmod -n newgroup oldgroup
```

---

# 45. Group Delete

```bash
sudo groupdel groupname
```

Primary Group হিসেবে ব্যবহৃত হলে আগে User Review করুন।

---

# 46. `sudo` কী?

`sudo` Authorized User-কে Elevated Privilege-এ নির্দিষ্ট Command চালাতে দেয়।

Check—

```bash
sudo -l
```

---

# 47. Ubuntu/Debian sudo Group

```bash
sudo usermod -aG sudo username
```

---

# 48. RHEL-based wheel Group

```bash
sudo usermod -aG wheel username
```

Distribution Policy Verify করুন।

---

# 49. `visudo`

Sudoers Edit—

```bash
sudo visudo
```

Direct `/etc/sudoers` Edit করবেন না।

---

# 50. Sudoers Drop-in

```bash
sudo visudo -f /etc/sudoers.d/username
```

উদাহরণ—

```text
username ALL=(ALL:ALL) ALL
```

---

# 51. Least Privilege Sudo

সব Command না দিয়ে নির্দিষ্ট Command Allow করা ভালো।

উদাহরণ Concept—

```text
operator ALL=(root) /usr/bin/systemctl status nginx
```

Exact Command Path ও Arguments Carefully Design করতে হয়।

---

# 52. Passwordless Sudo Risk

```text
NOPASSWD:
```

Automation-এ দরকার হতে পারে, কিন্তু Privilege Escalation Risk বাড়াতে পারে।

---

# 53. `su`

অন্য User Switch—

```bash
su - username
```

Root—

```bash
su -
```

---

# 54. `sudo -i`

Root Login Shell—

```bash
sudo -i
```

কাজ শেষে—

```bash
exit
```

---

# 55. `sudo -u`

অন্য User হিসেবে Command—

```bash
sudo -u username whoami
```

Service Account Test-এ কাজে লাগে।

---

# 56. Login History

```bash
last
```

Failed Login—

```bash
sudo lastb
```

সব Distribution-এ Log Availability একই নয়।

---

# 57. Last Login

```bash
lastlog
```

নির্দিষ্ট User—

```bash
lastlog -u username
```

---

# 58. User Creation Default

```bash
useradd -D
```

Default Base Directory, Shell ইত্যাদি দেখাতে পারে।

---

# 59. `/etc/skel`

নতুন User-এর Home-এ Default File Copy হয়।

```bash
ls -la /etc/skel
```

---

# 60. User Home Permission

```bash
ls -ld /home/username
```

Sensitive Environment-এ সাধারণত Restricted Permission প্রয়োজন।

---

# 61. Duplicate UID Risk

দুই Username একই UID হলে একই Ownership Privilege পেতে পারে।

Check—

```bash
cut -d: -f3 /etc/passwd | sort | uniq -d
```

---

# 62. UID 0 Account Check

```bash
awk -F: '$3==0 {print $1}' /etc/passwd
```

সাধারণত শুধু `root` থাকা উচিত।

---

# 63. Login-capable User Check

```bash
awk -F: '$7 !~ /(nologin|false)$/ {print $1, $3, $7}' /etc/passwd
```

Review প্রয়োজন; সব Listed Account Human User নয়।

---

# 64. Locked Account Check

```bash
sudo passwd -S username
```

Distribution অনুযায়ী Output Format ভিন্ন হতে পারে।

---

# 65. Passwordless Account Check

`/etc/shadow` খুব Sensitive। Authorized Audit ছাড়া Access করবেন না।

---

# 66. Shared Account এড়িয়ে চলুন

একই Account বহু Person ব্যবহার করলে—

- Accountability কমে
- Password Share হয়
- Audit দুর্বল হয়
- Access Revocation কঠিন হয়

প্রত্যেক Person-এর Unique Account থাকা উচিত।

---

# 67. Offboarding Workflow

1. Account Lock
2. Active Session Terminate
3. SSH Key Revoke
4. Sudo Access Remove
5. Group Access Remove
6. Data Ownership Transfer
7. Backup
8. Account Delete বা Archive
9. Documentation

---

# 68. Active Session Terminate

```bash
sudo loginctl terminate-user username
```

অথবা Process Review করে Controlled Action নিতে হয়।

---

# 69. User Crontab

```bash
sudo crontab -u username -l
```

---

# 70. SSH Key Review

```bash
sudo ls -la /home/username/.ssh
```

Authorized Keys—

```bash
sudo cat /home/username/.ssh/authorized_keys
```

Sensitive Information Handle করুন।

---

# 71. Common Error: User Exists

```text
useradd: user already exists
```

Check—

```bash
getent passwd username
```

---

# 72. Common Error: Group Exists

```bash
getent group groupname
```

---

# 73. Common Error: User Not in sudoers

Group Membership ও Sudoers Check করুন—

```bash
id username
sudo -l -U username
```

---

# 74. Common Error: Group Change Apply হয়নি

Logout/Login বা New Session প্রয়োজন।

---

# 75. Common Error: Home Directory Missing

```bash
getent passwd username
ls -ld /home/username
```

Create ও Ownership—

```bash
sudo mkdir -p /home/username
sudo chown username:username /home/username
```

Policy অনুযায়ী Permission দিন।

---

# 76. Common Error: Wrong Home Ownership

```bash
sudo chown -R username:group /home/username
```

Recursive Change-এর আগে Content ও Group Verify করুন।

---

# 77. Common Error: Login Shell Invalid

```bash
getent passwd username
cat /etc/shells
```

---

# 78. Common Error: User Delete Busy

User Process ও Session বন্ধ করতে হবে।

```bash
ps -u username
who
```

---

# 79. Security Best Practices

- Unique User Account
- Least Privilege
- Strong Password
- MFA, যেখানে সম্ভব
- Direct Root Login Disable
- Service Account-এ No Login
- Regular Access Review
- Immediate Offboarding
- SSH Key Rotation
- Sudo Audit
- Dormant Account Disable

---

# 80. Practical Lab 01: User Information

```bash
whoami
id
groups
getent passwd "$USER"
```

---

# 81. Practical Lab 02: Test Group

```bash
sudo groupadd linuxlab
getent group linuxlab
```

Lab শেষে Delete করতে পারেন।

---

# 82. Practical Lab 03: Test User

```bash
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
id labuser
```

---

# 83. Practical Lab 04: Group Membership

```bash
sudo usermod -aG linuxlab labuser
id labuser
```

---

# 84. Practical Lab 05: Account Expiry

```bash
sudo chage -M 30 -W 7 labuser
sudo chage -l labuser
```

---

# 85. Practical Lab 06: Lock ও Unlock

```bash
sudo passwd -l labuser
sudo passwd -S labuser
sudo passwd -u labuser
```

---

# 86. Practical Lab 07: Service User

```bash
sudo useradd -r -s /usr/sbin/nologin labservice
getent passwd labservice
```

Path না থাকলে `command -v nologin` দেখুন।

---

# 87. Practical Lab 08: Sudo Review

```bash
sudo -l
```

নিজের Allowed Command Review করুন।

---

# 88. Practical Lab 09: UID 0 Audit

```bash
awk -F: '$3==0 {print $1, $3}' /etc/passwd
```

---

# 89. Practical Lab 10: Cleanup

```bash
sudo userdel -r labuser
sudo userdel labservice
sudo groupdel linuxlab
```

Delete-এর আগে Lab Account নিশ্চিত করুন।

---

# 90. Practice Tasks

1. UID ও GID ব্যাখ্যা করুন।
2. `/etc/passwd`-এর সাতটি Field লিখুন।
3. `useradd` ও `adduser` তুলনা করুন।
4. User-কে Supplementary Group-এ যোগ করুন।
5. User Lock ও Unlock করুন।
6. Password Expiry Set করুন।
7. Non-login Service Account তৈরি করুন।
8. `sudo -l` Output ব্যাখ্যা করুন।
9. UID 0 Account Audit করুন।
10. Offboarding Checklist লিখুন।

---

# 91. Important Terms

| Term | অর্থ |
|---|---|
| UID | User Identifier |
| GID | Group Identifier |
| Primary Group | User-এর Default Group |
| Supplementary Group | অতিরিক্ত Group |
| Root User | UID 0 Privileged User |
| System User | Service/Application Account |
| `useradd` | User তৈরি |
| `usermod` | User পরিবর্তন |
| `userdel` | User Delete |
| `groupadd` | Group তৈরি |
| `passwd` | Password Manage |
| `chage` | Password Age Manage |
| `sudo` | Authorized Elevated Command |
| `visudo` | Sudoers Safe Editor |
| Account Lock | Login Disable |
| Account Expiry | নির্দিষ্ট Date-এর পর Account Disable |
| `/etc/skel` | New Home Template |
| Offboarding | User Access Revocation Process |
| Shared Account | বহু Person-এর Common Account |
| Least Privilege | প্রয়োজনমতো সীমিত Access |

---

# 92. Module Summary

- Linux User Numeric UID দিয়ে শনাক্ত হয়
- Group Numeric GID দিয়ে শনাক্ত হয়
- `/etc/passwd` Account তথ্য রাখে
- `/etc/shadow` Password Hash ও Expiry রাখে
- `/etc/group` Group তথ্য রাখে
- `useradd` ও `adduser` User তৈরি করে
- `usermod -aG` Supplementary Group যোগ করে
- `passwd`, `chage` Password ও Expiry Manage করে
- Service Account-এ `nologin` ব্যবহার করা যায়
- User Delete-এর আগে Process, File, Key ও Backup Review জরুরি
- `sudo` Least Privilege অনুযায়ী Configure করা উচিত
- Shared Account এড়িয়ে Unique Account ব্যবহার করা উচিত
- Offboarding দ্রুত ও Documented হওয়া উচিত

---

# 93. Multiple Choice Questions

## MCQ 01
Root User-এর UID কত?  
A. 0  B. 1  C. 1000  D. 65534  
**সঠিক উত্তর:** A. 0

## MCQ 02
User Account Information কোন File-এ থাকে?  
A. `/etc/passwd`  B. `/etc/files`  C. `/var/user`  D. `/home/passwd`  
**সঠিক উত্তর:** A. `/etc/passwd`

## MCQ 03
Password Hash কোথায় থাকে?  
A. `/etc/group`  B. `/etc/shadow`  C. `/etc/hosts`  D. `/etc/profile`  
**সঠিক উত্তর:** B. `/etc/shadow`

## MCQ 04
Home Directoryসহ User তৈরির Option কোনটি?  
A. `useradd -m`  B. `useradd -r`  C. `useradd -L`  D. `useradd -x`  
**সঠিক উত্তর:** A. `useradd -m`

## MCQ 05
User-কে Group-এ নিরাপদে Append করতে কোন Syntax?  
A. `usermod -aG group user`  B. `usermod -G user group`  C. `groupadd user`  D. `chmod group user`  
**সঠিক উত্তর:** A. `usermod -aG group user`

## MCQ 06
Password Age দেখার Command কোনটি?  
A. `chage -l user`  B. `passwd -d`  C. `groupmod`  D. `who -l`  
**সঠিক উত্তর:** A. `chage -l user`

## MCQ 07
User Lock করতে কোন Command ব্যবহার করা যায়?  
A. `passwd -l user`  B. `passwd -u user`  C. `useradd user`  D. `groups user`  
**সঠিক উত্তর:** A. `passwd -l user`

## MCQ 08
Sudoers নিরাপদভাবে Edit করতে কোন Tool?  
A. `visudo`  B. `vim /etc/passwd`  C. `cat`  D. `tail`  
**সঠিক উত্তর:** A. `visudo`

## MCQ 09
Service Account-এর Login বন্ধ করতে কোন Shell উপযোগী?  
A. `nologin`  B. `bash`  C. `zsh`  D. `fish`  
**সঠিক উত্তর:** A. `nologin`

## MCQ 10
User Delete-এর আগে কী জরুরি?  
A. Backup ও Ownership Review  B. Disk Format  C. Kernel Upgrade  D. Firewall Disable  
**সঠিক উত্তর:** A. Backup ও Ownership Review

---

# 94. Interview Questions and Answers

## 1. UID ও GID কী?
UID User-এর Numeric Identity এবং GID Group-এর Numeric Identity। Linux Ownership ও Process Security Numeric ID দিয়ে পরিচালনা করে।

## 2. `/etc/passwd` ও `/etc/shadow`-এর পার্থক্য কী?
`/etc/passwd` Public Account Metadata রাখে; `/etc/shadow` Restricted Password Hash ও Expiry Information রাখে।

## 3. Primary ও Supplementary Group কী?
Primary Group নতুন File-এর Default Group হতে পারে। Supplementary Group অতিরিক্ত Resource Access দেয়।

## 4. `usermod -aG`-এ `-a` কেন জরুরি?
`-a` Existing Supplementary Group রেখে নতুন Group Append করে। এটি বাদ দিলে Group List Replace হতে পারে।

## 5. System User কী?
Service বা Application চালানোর জন্য তৈরি Non-human Account। সাধারণত Limited Privilege ও Non-login Shell থাকে।

## 6. Account Lock ও Delete-এর পার্থক্য কী?
Lock Login বন্ধ করে কিন্তু Account ও Data রাখে। Delete Account Entry সরিয়ে দেয় এবং `-r` দিলে Home Data-ও মুছে যেতে পারে।

## 7. `chage` কী কাজ করে?
Password minimum/maximum age, warning period, last change ও account expiry Manage করে।

## 8. `sudo` কেন `su`-এর চেয়ে ভালো হতে পারে?
`sudo` নির্দিষ্ট Command ও User-এর জন্য Controlled Privilege ও Audit দেয়; `su` পূর্ণ Shell Access দিতে পারে।

## 9. Offboarding-এ কী কী করবেন?
Account Lock, Session Terminate, Key/Sudo/Group Remove, Data Transfer, Backup, Documentation এবং প্রয়োজন হলে Delete।

## 10. Shared Account কেন ঝুঁকিপূর্ণ?
Accountability কমে, Password Share হয়, Audit দুর্বল হয় এবং Individual Access Revocation কঠিন হয়।

---

# ✅ Module Completion Checklist

- [ ] UID ও GID বুঝি
- [ ] `/etc/passwd`, `/etc/shadow`, `/etc/group` পড়তে পারি
- [ ] User ও Group তৈরি করতে পারি
- [ ] Supplementary Group Manage করতে পারি
- [ ] Password Set ও Expiry Manage করতে পারি
- [ ] Account Lock/Unlock করতে পারি
- [ ] Service Account তৈরি করতে পারি
- [ ] `sudo` Access Review করতে পারি
- [ ] User Delete-এর Risk বুঝি
- [ ] Offboarding Workflow জানি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 14: Linux Package Management

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../12_module/12_module.md) | [Next Module ⏩](../14_module/14_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../12_module/12_module.md) | [Next Module ⏩](../14_module/14_module.md)

</div>
