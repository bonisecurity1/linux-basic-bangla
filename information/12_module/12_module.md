# Module 12: File Permissions and Ownership

<div align="center">

## 🔐 Linux File Permissions and Ownership

### User, Group, Others, `rwx`, `chmod`, `chown`, `chgrp`, `umask`, SUID, SGID ও Sticky Bit

**Course:** Linux Basic  
**Module:** 12  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux একটি Multiuser Operating System। একই System-এ একাধিক User কাজ করতে পারে। তাই কে কোন File পড়তে, পরিবর্তন করতে বা Execute করতে পারবে—এটি নিয়ন্ত্রণ করা অত্যন্ত গুরুত্বপূর্ণ।

এই মডিউলে আমরা শিখব—

- Linux Permission Model
- File Owner, Group ও Others
- Read, Write ও Execute Permission
- File ও Directory Permission-এর পার্থক্য
- `ls -l` Output পড়া
- Symbolic Permission
- Numeric বা Octal Permission
- `chmod`
- `chown`
- `chgrp`
- Recursive Permission Change
- `umask`
- Default Permission
- SUID
- SGID
- Sticky Bit
- Permission Troubleshooting
- Security Best Practice

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Linux Permission Model ব্যাখ্যা করতে পারবেন
- User, Group ও Others আলাদা করতে পারবেন
- `r`, `w`, `x` Permission বুঝতে পারবেন
- File ও Directory Permission-এর পার্থক্য বুঝতে পারবেন
- `ls -l` Output পড়তে পারবেন
- Symbolic `chmod` ব্যবহার করতে পারবেন
- Numeric `chmod` ব্যবহার করতে পারবেন
- File Owner ও Group পরিবর্তন করতে পারবেন
- `umask` বুঝতে পারবেন
- SUID, SGID ও Sticky Bit চিনতে পারবেন
- Permission Error Troubleshoot করতে পারবেন
- Least Privilege অনুসরণ করতে পারবেন

---

# 1. Permission কেন প্রয়োজন?

Linux-এ একই System-এ বহু User, Service ও Application কাজ করতে পারে।

Permission নিশ্চিত করে—

- Unauthorized User File পড়তে না পারে
- Sensitive File পরিবর্তন করতে না পারে
- Script অনুমতি ছাড়া Execute না হয়
- Service শুধু প্রয়োজনীয় Resource Access করে
- Shared Directory নিরাপদ থাকে
- System File ভুলে পরিবর্তন না হয়

---

# 2. Linux Permission Model

প্রতিটি File ও Directory-এর সঙ্গে সাধারণত থাকে—

- Owner User
- Owner Group
- Permission for User
- Permission for Group
- Permission for Others

Permission তিনটি প্রধান Operation নিয়ন্ত্রণ করে—

```text
Read
Write
Execute
```

---

# 3. User, Group ও Others

## User

File-এর Owner।

## Group

File-এর Assigned Group-এর Member-রা।

## Others

Owner ও Assigned Group ছাড়া অন্য সব User।

---

# 4. Permission Symbol

| Symbol | অর্থ |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Permission নেই |

---

# 5. `ls -l` Output

```bash
ls -l file.txt
```

উদাহরণ—

```text
-rw-r----- 1 boni developers 1250 Aug 2 10:00 file.txt
```

---

# 6. Permission String Breakdown

```text
-rw-r-----
```

ভাগ করলে—

```text
- | rw- | r-- | ---
```

অর্থ—

- `-` = Regular File
- `rw-` = Owner Permission
- `r--` = Group Permission
- `---` = Others Permission

---

# 7. File Type Character

প্রথম Character File Type বোঝায়।

| Character | Type |
|---|---|
| `-` | Regular File |
| `d` | Directory |
| `l` | Symbolic Link |
| `b` | Block Device |
| `c` | Character Device |
| `s` | Socket |
| `p` | Named Pipe |

---

# 8. File Permission-এর অর্থ

## Read `r`

File Content দেখা যায়।

উদাহরণ—

```bash
cat file.txt
```

## Write `w`

File Content পরিবর্তন করা যায়।

উদাহরণ—

```bash
echo "new line" >> file.txt
```

## Execute `x`

File Program বা Script হিসেবে চালানো যায়।

উদাহরণ—

```bash
./script.sh
```

---

# 9. Directory Permission-এর অর্থ

Directory-এর Permission File-এর চেয়ে ভিন্নভাবে কাজ করে।

## Read `r`

Directory-এর ভিতরের Name List দেখা যায়।

```bash
ls directory
```

## Write `w`

Directory-এর ভিতরে File তৈরি, Delete বা Rename করা যায়।

## Execute `x`

Directory-তে প্রবেশ ও ভিতরের Entry Access করা যায়।

```bash
cd directory
```

---

# 10. Directory-তে Read আছে, Execute নেই

User Directory Name List দেখতে পারে, কিন্তু File Access বা `cd` করতে নাও পারে।

---

# 11. Directory-তে Execute আছে, Read নেই

Known File Name থাকলে Access হতে পারে, কিন্তু Directory Listing দেখা যাবে না।

---

# 12. Directory Delete Permission

File Delete করার Permission অনেক সময় File-এর ওপর নয়, Parent Directory-এর Write ও Execute Permission-এর ওপর নির্ভর করে।

এ কারণে Read-only File-ও Parent Directory Writable হলে Owner Delete করতে পারে।

---

# 13. Owner দেখুন

```bash
ls -l file.txt
```

Output-এর তৃতীয় Field Owner।

---

# 14. Group দেখুন

`ls -l` Output-এর চতুর্থ Field Group।

উদাহরণ—

```text
boni developers
```

---

# 15. User Information

```bash
id
```

Current User-এর UID, GID ও Group দেখায়।

---

# 16. নির্দিষ্ট User Information

```bash
id username
```

---

# 17. Group Membership

```bash
groups
```

নির্দিষ্ট User—

```bash
groups username
```

---

# 18. Effective Permission নির্ধারণ

একজন User File Access করার সময় সাধারণত—

1. Owner হলে Owner Permission
2. Owner না হলে Group Member কি না
3. Group Member না হলে Others Permission

ব্যবহৃত হয়।

Permission যোগ হয়ে Aggregate হয় না।

---

# 19. Symbolic `chmod`

`chmod`-এর পূর্ণরূপ—

> Change Mode

Symbolic Syntax—

```text
chmod [who][operator][permission] file
```

---

# 20. Who Symbol

| Symbol | অর্থ |
|---|---|
| `u` | User/Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |

---

# 21. Operator

| Operator | কাজ |
|---|---|
| `+` | Permission যোগ |
| `-` | Permission Remove |
| `=` | Exact Permission Set |

---

# 22. Owner Execute Permission যোগ

```bash
chmod u+x script.sh
```

---

# 23. Group Write Permission যোগ

```bash
chmod g+w shared.txt
```

---

# 24. Others Read Permission Remove

```bash
chmod o-r private.txt
```

---

# 25. All Execute Permission যোগ

```bash
chmod a+x script.sh
```

---

# 26. Exact Permission Set

```bash
chmod u=rw,g=r,o= file.txt
```

অর্থ—

- User = Read + Write
- Group = Read
- Others = No Permission

---

# 27. Multiple Symbolic Change

```bash
chmod u+rw,g+r,o-rwx file.txt
```

---

# 28. Directory Recursive Change

```bash
chmod -R g+r shared-dir
```

সব Child File ও Directory-তে Apply হয়।

> Recursive Permission Change খুব সতর্কভাবে ব্যবহার করুন।

---

# 29. Numeric Permission

প্রতিটি Permission-এর Numeric Value—

| Permission | Value |
|---|---:|
| Read `r` | 4 |
| Write `w` | 2 |
| Execute `x` | 1 |

---

# 30. Permission যোগফল

| Permission | Value |
|---|---:|
| `---` | 0 |
| `--x` | 1 |
| `-w-` | 2 |
| `-wx` | 3 |
| `r--` | 4 |
| `r-x` | 5 |
| `rw-` | 6 |
| `rwx` | 7 |

---

# 31. Three-digit Permission

```text
Owner Group Others
```

উদাহরণ—

```text
640
```

অর্থ—

- Owner = 6 = `rw-`
- Group = 4 = `r--`
- Others = 0 = `---`

---

# 32. `chmod 644`

```bash
chmod 644 file.txt
```

Permission—

```text
rw-r--r--
```

সাধারণ Text File-এর জন্য বহুল ব্যবহৃত।

---

# 33. `chmod 600`

```bash
chmod 600 private.key
```

Permission—

```text
rw-------
```

শুধু Owner Read ও Write করতে পারবে।

---

# 34. `chmod 755`

```bash
chmod 755 script.sh
```

Permission—

```text
rwxr-xr-x
```

Owner সব, অন্যরা Read ও Execute।

---

# 35. `chmod 700`

```bash
chmod 700 private-dir
```

শুধু Owner পূর্ণ Access।

---

# 36. Common Permission Table

| Numeric | Symbolic | সাধারণ ব্যবহার |
|---:|---|---|
| 600 | `rw-------` | Private File/Key |
| 640 | `rw-r-----` | Private Config, Group Read |
| 644 | `rw-r--r--` | সাধারণ Text File |
| 700 | `rwx------` | Private Directory/Script |
| 750 | `rwxr-x---` | Team Directory |
| 755 | `rwxr-xr-x` | Public Directory/Executable |
| 770 | `rwxrwx---` | Shared Team Directory |
| 775 | `rwxrwxr-x` | Shared Web/Project Directory |

---

# 37. `chmod 777` কেন ঝুঁকিপূর্ণ?

```bash
chmod 777 file
```

সবাইকে Read, Write ও Execute দেয়।

ঝুঁকি—

- Unauthorized Modification
- Malware Execution
- Data Tampering
- Compliance Violation
- Service Compromise

Permission Error-এর Quick Fix হিসেবে `777` ব্যবহার করা উচিত নয়।

---

# 38. File ও Directory Permission আলাদা

File-এর জন্য—

```text
644
```

Directory-এর জন্য সাধারণত Execute দরকার—

```text
755
```

Directory-তে `644` দিলে `cd` বা Access সমস্যা হতে পারে।

---

# 39. Recursive File/Directory আলাদা Permission

Directory-কে `755`, File-কে `644` দিতে—

```bash
find project -type d -exec chmod 755 {} +
find project -type f -exec chmod 644 {} +
```

---

# 40. Script Execute Permission

```bash
chmod +x script.sh
```

তারপর—

```bash
./script.sh
```

---

# 41. Shebang

Script-এর প্রথম Line—

```bash
#!/bin/bash
```

Execute Permission থাকলেও Interpreter Path সঠিক হতে হবে।

---

# 42. `chown` Command

`chown`-এর পূর্ণরূপ—

> Change Owner

File Owner পরিবর্তন—

```bash
sudo chown newuser file.txt
```

---

# 43. Owner ও Group একসঙ্গে পরিবর্তন

```bash
sudo chown user:group file.txt
```

উদাহরণ—

```bash
sudo chown boni:developers project.txt
```

---

# 44. শুধু Group পরিবর্তন `chown`

```bash
sudo chown :developers file.txt
```

---

# 45. Recursive Ownership

```bash
sudo chown -R user:group directory
```

> ভুল Path দিলে System File Ownership নষ্ট হতে পারে।

---

# 46. Symlink Ownership

Symlink নিজে পরিবর্তন করতে—

```bash
sudo chown -h user:group link-name
```

Option Behaviour Platform অনুযায়ী যাচাই করুন।

---

# 47. `chgrp` Command

শুধু Group পরিবর্তন—

```bash
sudo chgrp developers file.txt
```

---

# 48. Recursive Group Change

```bash
sudo chgrp -R developers project/
```

---

# 49. Ownership Change-এর অনুমতি

সাধারণত—

- Root যেকোনো Owner Change করতে পারে
- Normal User নিজের File-এর Group এমন Group-এ পরিবর্তন করতে পারে যার Member সে
- Owner অন্য User-কে দিতে সাধারণত Root প্রয়োজন

---

# 50. Ownership Verify

```bash
ls -l file.txt
```

আরও বিস্তারিত—

```bash
stat file.txt
```

---

# 51. Numeric UID/GID দেখুন

```bash
ls -ln file.txt
```

Name-এর বদলে UID ও GID দেখায়।

---

# 52. Unknown Owner

Backup Restore বা User Delete-এর পর Numeric UID দেখা যেতে পারে।

উদাহরণ—

```text
1005 1005
```

এর মানে System-এ সেই UID/GID-এর Name Mapping নেই।

---

# 53. `stat` Command

```bash
stat file.txt
```

দেখায়—

- Size
- Inode
- Permission
- UID/GID
- Timestamp
- File Type

---

# 54. Permission Numeric View

```bash
stat -c '%a %A %U %G %n' file.txt
```

উদাহরণ—

```text
640 -rw-r----- boni developers file.txt
```

---

# 55. `umask` কী?

`umask` Default Permission থেকে কিছু Permission Mask করে।

এটি নতুন File ও Directory-এর Default Permission প্রভাবিত করে।

---

# 56. Current `umask`

```bash
umask
```

উদাহরণ—

```text
0022
```

---

# 57. Symbolic `umask`

```bash
umask -S
```

উদাহরণ—

```text
u=rwx,g=rx,o=rx
```

---

# 58. Default Base Permission

সাধারণভাবে—

- File Base = 666
- Directory Base = 777

File-এ Default Execute Permission দেওয়া হয় না।

---

# 59. `umask 022`

File—

```text
666 - 022 = 644
```

Directory—

```text
777 - 022 = 755
```

এটি Conceptual Calculation; Bit Mask হিসেবে বুঝলে আরও সঠিক।

---

# 60. `umask 027`

File—

```text
640
```

Directory—

```text
750
```

Others কোনো Access পায় না।

---

# 61. `umask 077`

File—

```text
600
```

Directory—

```text
700
```

Private Environment-এর জন্য উপযোগী।

---

# 62. Temporary `umask`

```bash
umask 027
```

Current Shell Session-এ Apply হয়।

নতুন Shell-এ আগের Value ফিরে আসতে পারে।

---

# 63. Permanent `umask`

Configuration Location Distribution ও Shell অনুযায়ী ভিন্ন হতে পারে—

```text
~/.profile
~/.bashrc
/etc/profile
/etc/login.defs
```

না বুঝে System-wide Change করবেন না।

---

# 64. `umask` Test

```bash
umask 027
touch test-file
mkdir test-dir
ls -ld test-file test-dir
```

---

# 65. Special Permission

Basic `rwx` ছাড়াও আছে—

- SUID
- SGID
- Sticky Bit

এগুলো Fourth Numeric Digit দিয়ে প্রকাশ করা যায়।

---

# 66. Special Bit Value

| Special Permission | Value |
|---|---:|
| SUID | 4 |
| SGID | 2 |
| Sticky Bit | 1 |

---

# 67. SUID

SUID Executable File চলার সময় Process File Owner-এর Effective UID পেতে পারে।

Symbol—

```text
s
```

Owner Execute Position-এ দেখা যায়।

উদাহরণ—

```text
-rwsr-xr-x
```

---

# 68. SUID Example

`passwd` Command User-কে Password Change করতে `/etc/shadow` Access করতে দেয়।

Check—

```bash
ls -l /usr/bin/passwd
```

অনেক System-এ SUID Bit দেখা যাবে।

---

# 69. SUID Set

```bash
sudo chmod u+s executable
```

Numeric—

```bash
sudo chmod 4755 executable
```

> Custom Script বা Binary-তে SUID দেওয়া বড় Security Risk হতে পারে।

---

# 70. SUID Remove

```bash
sudo chmod u-s executable
```

---

# 71. SUID Script

Modern Linux সাধারণত Shell Script-এ SUID নিরাপত্তার কারণে Ignore করে।

Compiled Binary-এর ক্ষেত্রে SUID কার্যকর হতে পারে।

---

# 72. SGID on File

SGID Executable File Group-এর Effective GID নিয়ে চলতে পারে।

Symbol—

```text
s
```

Group Execute Position-এ।

---

# 73. SGID on Directory

Directory-তে SGID থাকলে নতুন File ও Subdirectory Parent Directory-এর Group Inherit করে।

Team Shared Directory-র জন্য খুব কার্যকর।

---

# 74. SGID Directory Set

```bash
sudo chmod g+s shared-dir
```

Numeric—

```bash
sudo chmod 2770 shared-dir
```

---

# 75. SGID Directory Verify

```bash
ls -ld shared-dir
```

Output হতে পারে—

```text
drwxrws---
```

---

# 76. Sticky Bit

Shared Directory-তে Sticky Bit থাকলে User সাধারণত নিজের File বা Directory Owner-এর File-ই Delete/Rename করতে পারে।

উদাহরণ—

```text
/tmp
```

---

# 77. `/tmp` Permission

```bash
ls -ld /tmp
```

সাধারণ Output—

```text
drwxrwxrwt
```

শেষের `t` Sticky Bit।

---

# 78. Sticky Bit Set

```bash
sudo chmod +t shared-dir
```

Numeric—

```bash
sudo chmod 1777 shared-dir
```

---

# 79. Sticky Bit Remove

```bash
sudo chmod -t shared-dir
```

---

# 80. Special Permission Numeric Format

| Numeric | অর্থ |
|---:|---|
| 4755 | SUID + 755 |
| 2755 | SGID + 755 |
| 1777 | Sticky + 777 |
| 2770 | SGID + 770 |

---

# 81. Lowercase ও Uppercase Special Symbol

## Lowercase `s` বা `t`

Execute Permission-ও আছে।

## Uppercase `S` বা `T`

Special Bit আছে, কিন্তু Execute Permission নেই।

উদাহরণ—

```text
-rwSr-----
drwxrwxrwT
```

এটি Configuration Error নির্দেশ করতে পারে।

---

# 82. ACL কী?

Traditional User/Group/Others Permission-এর বাইরে অতিরিক্ত User বা Group Permission দিতে Access Control List বা ACL ব্যবহার করা যায়।

---

# 83. ACL দেখুন

```bash
getfacl file.txt
```

---

# 84. ACL Set

```bash
setfacl -m u:username:r file.txt
```

---

# 85. Default ACL

Directory-তে Default ACL—

```bash
setfacl -m d:g:developers:rwx shared-dir
```

ACL Advanced Topic, তবে Permission Troubleshooting-এ গুরুত্বপূর্ণ।

---

# 86. ACL Indicator

`ls -l` Permission-এর শেষে `+` দেখা যেতে পারে—

```text
-rw-r-----+
```

এর মানে Extended ACL আছে।

---

# 87. ACL Remove

নির্দিষ্ট Entry—

```bash
setfacl -x u:username file.txt
```

সব Extended ACL—

```bash
setfacl -b file.txt
```

সতর্কভাবে ব্যবহার করুন।

---

# 88. Effective ACL Mask

ACL Mask Effective Permission সীমিত করতে পারে।

```bash
getfacl file.txt
```

`effective:` Value দেখুন।

---

# 89. Extended Attribute

Linux File-এ Extended Attribute থাকতে পারে।

দেখুন—

```bash
lsattr file.txt
```

---

# 90. Immutable Attribute

```text
i
```

থাকলে File Modify, Delete বা Rename করা কঠিন হয়।

Set—

```bash
sudo chattr +i file.txt
```

Remove—

```bash
sudo chattr -i file.txt
```

Policy বুঝে ব্যবহার করুন।

---

# 91. Append-only Attribute

```bash
sudo chattr +a log.txt
```

শুধু Append অনুমোদিত হতে পারে।

Remove—

```bash
sudo chattr -a log.txt
```

---

# 92. Permission Denied-এর কারণ

- File Permission
- Parent Directory Permission
- Ownership
- ACL
- Read-only File System
- Immutable Attribute
- SELinux
- AppArmor
- Mount Option
- Execute Permission নেই
- Wrong User

---

# 93. Permission Troubleshooting প্রথম ধাপ

```bash
whoami
id
pwd
ls -l target
```

---

# 94. Parent Path Permission

```bash
namei -l /path/to/file
```

প্রতিটি Directory-এর Permission দেখায়।

---

# 95. File Access Test

Read—

```bash
test -r file && echo "Readable"
```

Write—

```bash
test -w file && echo "Writable"
```

Execute—

```bash
test -x file && echo "Executable"
```

---

# 96. অন্য User হিসেবে Test

Root User—

```bash
sudo -u username test -r file && echo "Readable"
```

Production-এ User ও Command যাচাই করে ব্যবহার করুন।

---

# 97. `sudo` দিয়ে Permission Error ঢেকে ফেলা

প্রতিটি Permission Error-এর সমাধান `sudo` নয়।

কারণ Root দিয়ে কাজ করলে—

- Wrong Ownership তৈরি হতে পারে
- Security দুর্বল হয়
- Application পরে Access করতে পারে না
- Audit Trail জটিল হয়

---

# 98. Root-created File সমস্যা

User Directory-তে Root File তৈরি হলে—

```bash
sudo touch "$HOME/root-owned-file"
```

Normal User Edit করতে পারবে না।

Fix—

```bash
sudo chown "$USER":"$USER" "$HOME/root-owned-file"
```

---

# 99. Web Server Permission

Web Application-এর জন্য—

- Code Owner
- Deployment Group
- Web Service User
- Writable Directory
- Log Directory

আলাদা Design প্রয়োজন।

সব Directory-তে `777` দেওয়া ভুল।

---

# 100. Private SSH Key Permission

সাধারণত—

```bash
chmod 600 ~/.ssh/id_ed25519
```

`.ssh` Directory—

```bash
chmod 700 ~/.ssh
```

Public Key—

```bash
chmod 644 ~/.ssh/id_ed25519.pub
```

---

# 101. `authorized_keys`

সাধারণত—

```bash
chmod 600 ~/.ssh/authorized_keys
```

Owner সঠিক হতে হবে।

---

# 102. SSH Permission Troubleshooting

```bash
ls -ld ~ ~/.ssh
ls -l ~/.ssh
```

Home Directory অতিরিক্ত Writable হলে SSH Security Policy Login Reject করতে পারে।

---

# 103. Configuration File Permission

উদাহরণ—

```text
644
640
600
```

Sensitive Secret থাকলে `600` বা Restricted Group Access প্রয়োজন হতে পারে।

---

# 104. Log File Permission

Log শুধু প্রয়োজনীয় Service ও Administrator পড়তে পারবে।

World-writable Log নিরাপদ নয়।

---

# 105. Shared Team Directory Design

উদাহরণ—

```bash
sudo mkdir -p /srv/project
sudo chown root:developers /srv/project
sudo chmod 2770 /srv/project
```

এখানে—

- Group = developers
- Group Member Read/Write/Execute
- SGID Group Inheritance

---

# 106. Shared Public Drop Directory

Sticky Bitসহ—

```bash
sudo mkdir /srv/drop
sudo chmod 1777 /srv/drop
```

Public Writable Directory তৈরি করার আগে Business Need ও Security Risk যাচাই করুন।

---

# 107. Service User

Application সাধারণত Dedicated User হিসেবে চলে।

উদাহরণ—

```text
www-data
nginx
mysql
postgres
```

Service-এর প্রয়োজনীয় File-এ যতটুকু Access দরকার, ততটুকুই দেওয়া উচিত।

---

# 108. Least Privilege

Principle—

> প্রয়োজনের অতিরিক্ত Permission দেবেন না।

উদাহরণ—

- Read দরকার হলে Write নয়
- Write দরকার হলে Execute নয়
- Group Access যথেষ্ট হলে Others নয়
- এক Directory দরকার হলে পুরো File System নয়

---

# 109. Permission Change Documentation

Record করুন—

- File/Directory
- Old Permission
- New Permission
- Old Owner/Group
- New Owner/Group
- Reason
- Date
- Approver
- Validation

---

# 110. Before-and-after Capture

```bash
stat -c '%a %A %U %G %n' file.txt
```

Change-এর আগে ও পরে Save করুন।

---

# 111. Permission Backup

GNU Tool থাকলে—

```bash
getfacl -R project > project-acl-backup.txt
```

Restore—

```bash
setfacl --restore=project-acl-backup.txt
```

Test Environment-এ আগে Practice করুন।

---

# 112. `cp -a` Permission Preserve

```bash
cp -a source backup
```

Permission, Ownership, Timestamp Preserve করার চেষ্টা করে।

Normal User সব Ownership Preserve করতে নাও পারে।

---

# 113. Archive Permission

`tar` Archive Permission ও Ownership Metadata রাখতে পারে।

```bash
tar -cpf backup.tar project/
```

Restore Root হিসেবে করলে Ownership Restore হতে পারে।

---

# 114. Permission Across File System

FAT32-এর মতো File System Traditional Linux Permission Support নাও করতে পারে।

Mount Option দিয়ে Permission Simulate করা হতে পারে।

---

# 115. NFS Permission

NFS-এ UID/GID Mapping গুরুত্বপূর্ণ।

একই Username থাকলেও UID ভিন্ন হলে Ownership সমস্যা হতে পারে।

---

# 116. Container Permission

Container-এর UID/GID Host-এর File Ownership-এর সঙ্গে Conflict করতে পারে।

Volume Mount-এর ক্ষেত্রে Numeric UID/GID গুরুত্বপূর্ণ।

---

# 117. SELinux ও Permission

Traditional Permission ঠিক থাকলেও SELinux Access Deny করতে পারে।

Check—

```bash
getenforce
```

Context—

```bash
ls -Z file
```

SELinux Detail Advanced Module-এ।

---

# 118. AppArmor

Ubuntu/Debian Environment-এ AppArmor Application Access সীমিত করতে পারে।

Status—

```bash
sudo aa-status
```

Permission Change করে Security Policy Bypass করার চেষ্টা করা উচিত নয়।

---

# 119. Mount Option `noexec`

File-এ Execute Permission থাকলেও `noexec` Mount Option-এর কারণে Execute নাও হতে পারে।

Check—

```bash
findmnt -no OPTIONS .
```

---

# 120. Read-only Mount

Write Permission থাকলেও File System Read-only হলে Write সম্ভব নয়।

```bash
findmnt
```

---

# 121. Common Error: Operation Not Permitted

সম্ভাব্য কারণ—

- Ownership Change Permission নেই
- Immutable Attribute
- File System Restriction
- Capability
- Network File System Policy

---

# 122. Common Error: Permission Denied on Script

Check—

```bash
ls -l script.sh
file script.sh
head -n 1 script.sh
findmnt -no OPTIONS .
```

সম্ভাব্য কারণ—

- Execute Bit নেই
- Wrong Shebang
- `noexec`
- CRLF
- Parent Directory Execute নেই

---

# 123. Common Error: Directory Accessible নয়

```bash
namei -l /path/to/directory
```

সব Parent Directory-তে Execute Permission প্রয়োজন।

---

# 124. Common Error: File Delete হচ্ছে না

Check—

- Parent Directory Write + Execute
- Sticky Bit
- Immutable Attribute
- Read-only File System
- ACL
- File System Error

Commands—

```bash
ls -ld parent-directory
lsattr file
findmnt
```

---

# 125. Common Error: New File Wrong Group

Shared Directory-তে SGID নেই বা User Group ভিন্ন।

Check—

```bash
ls -ld shared-dir
id
```

---

# 126. Common Error: New File Permission বেশি Restrictive

`umask` Check করুন—

```bash
umask
umask -S
```

---

# 127. Common Error: `chmod` কাজ করছে না

সম্ভাব্য কারণ—

- File System Permission Support করে না
- ACL Mask
- Read-only Mount
- Ownership নেই
- Network File System
- Immutable Attribute

---

# 128. Permission Troubleshooting Flow

```text
Confirm User
    ↓
Check File Owner/Group
    ↓
Check File Permission
    ↓
Check Parent Permission
    ↓
Check ACL
    ↓
Check Attributes
    ↓
Check Mount Options
    ↓
Check SELinux/AppArmor
```

---

# 129. Dangerous Permission Pattern

এড়িয়ে চলুন—

```bash
chmod -R 777 /
```

বা—

```bash
chown -R user:user /
```

এগুলো System সম্পূর্ণ নষ্ট করতে পারে।

---

# 130. Recursive Change Safety

প্রথমে Target দেখুন—

```bash
pwd
ls -ld target
find target -maxdepth 2 -print
```

তারপর Limited Scope-এ Apply করুন।

---

# 131. `--reference`

এক File-এর Permission অন্য File-এর মতো—

```bash
chmod --reference=source.txt target.txt
```

Ownership—

```bash
sudo chown --reference=source.txt target.txt
```

GNU Tool-এ পাওয়া যায়।

---

# 132. Practical Lab 01: Permission পড়া

```bash
mkdir -p "$HOME/Linux-Basic/Module12/Labs"
cd "$HOME/Linux-Basic/Module12/Labs"
touch file.txt
mkdir directory
ls -ld file.txt directory
```

---

# 133. Practical Lab 02: Symbolic Permission

```bash
chmod u+rw file.txt
chmod g+r file.txt
chmod o-rwx file.txt
ls -l file.txt
```

---

# 134. Practical Lab 03: Numeric Permission

```bash
chmod 640 file.txt
ls -l file.txt
stat -c '%a %A %n' file.txt
```

---

# 135. Practical Lab 04: Script Permission

```bash
cat > hello.sh <<'EOF'
#!/bin/bash
echo "Hello Linux"
EOF

chmod 644 hello.sh
./hello.sh
chmod u+x hello.sh
./hello.sh
```

প্রথম Execute কেন Fail করেছে লিখুন।

---

# 136. Practical Lab 05: Directory Permission

```bash
mkdir test-dir
touch test-dir/data.txt
chmod 600 test-dir
ls -ld test-dir
```

`cd test-dir` চেষ্টা করুন।

তারপর—

```bash
chmod 700 test-dir
cd test-dir
```

---

# 137. Practical Lab 06: `umask`

```bash
old_umask=$(umask)
umask 027
touch umask-file
mkdir umask-dir
ls -ld umask-file umask-dir
umask "$old_umask"
```

---

# 138. Practical Lab 07: Ownership View

```bash
id
ls -ln file.txt
stat file.txt
```

Root Privilege ছাড়া Owner পরিবর্তন করবেন না।

---

# 139. Practical Lab 08: SGID Directory

নিজের Group ব্যবহার করে Lab—

```bash
mkdir shared-lab
chmod 2770 shared-lab
ls -ld shared-lab
touch shared-lab/test.txt
ls -l shared-lab/test.txt
```

---

# 140. Practical Lab 09: Sticky Bit

```bash
mkdir sticky-lab
chmod 1777 sticky-lab
ls -ld sticky-lab
```

Output-এর শেষে `t` আছে কি না দেখুন।

---

# 141. Practical Lab 10: ACL

Tool থাকলে—

```bash
getfacl file.txt
```

Current User-এর Explicit Read—

```bash
setfacl -m u:"$USER":r file.txt
getfacl file.txt
```

---

# 142. Practical Lab 11: Permission Test

```bash
test -r file.txt && echo "Readable"
test -w file.txt && echo "Writable"
test -x file.txt && echo "Executable"
```

---

# 143. Practical Lab 12: Troubleshooting

```bash
mkdir -p parent/child
touch parent/child/data.txt
chmod 600 parent
namei -l parent/child/data.txt
```

কেন Access সমস্যা হতে পারে তা ব্যাখ্যা করুন।

---

# 144. Practice Tasks

1. User, Group ও Others ব্যাখ্যা করুন।
2. File ও Directory-তে `rwx`-এর পার্থক্য লিখুন।
3. `640`, `644`, `700`, `755` ব্যাখ্যা করুন।
4. Symbolic `chmod` দিয়ে Group Write যোগ করুন।
5. Numeric `chmod` দিয়ে Private File তৈরি করুন।
6. `chown` ও `chgrp` তুলনা করুন।
7. `umask 027`-এর Result লিখুন।
8. SUID, SGID ও Sticky Bit ব্যাখ্যা করুন।
9. Shared Team Directory Design করুন।
10. Permission Denied Troubleshooting Checklist লিখুন।

---

# 145. Important Terms

| Term | অর্থ |
|---|---|
| Permission | Access Control Rule |
| Owner | File-এর User Owner |
| Group | Assigned Group |
| Others | Owner/Group ছাড়া User |
| Read | Content দেখা |
| Write | Content পরিবর্তন |
| Execute | Program Run/Directory Traverse |
| `chmod` | Permission পরিবর্তন |
| `chown` | Owner পরিবর্তন |
| `chgrp` | Group পরিবর্তন |
| Numeric Mode | Octal Permission |
| Symbolic Mode | `u`, `g`, `o`, `rwx` Format |
| `umask` | Default Permission Mask |
| SUID | Owner Privilege Execution |
| SGID | Group Privilege/Inheritance |
| Sticky Bit | Shared Directory Delete Protection |
| ACL | Extended Access Control |
| Immutable | পরিবর্তন নিষিদ্ধ Attribute |
| Least Privilege | প্রয়োজনমতো সীমিত Access |
| Effective Permission | বাস্তবে প্রয়োগ হওয়া Permission |

---

# 146. Module Summary

এই মডিউলে আমরা শিখেছি—

- Linux Permission User, Group ও Others-এর জন্য আলাদা
- `r`, `w`, `x` File ও Directory-তে ভিন্ন অর্থ বহন করে
- `ls -l` Permission, Owner ও Group দেখায়
- `chmod` Symbolic ও Numeric Mode Support করে
- `644` সাধারণ File এবং `755` সাধারণ Directory/Executable-এর জন্য প্রচলিত
- `600` Sensitive File-এর জন্য ভালো
- `777` সাধারণ সমাধান নয় এবং ঝুঁকিপূর্ণ
- `chown` Owner ও Group পরিবর্তন করে
- `chgrp` Group পরিবর্তন করে
- `umask` নতুন File ও Directory-এর Default Permission নির্ধারণে প্রভাব ফেলে
- SUID Owner Privilege-এ Executable চালাতে পারে
- SGID Shared Directory Group Inheritance দেয়
- Sticky Bit Shared Directory-তে Delete Protection দেয়
- ACL অতিরিক্ত User/Group Permission দেয়
- Permission Error-এর কারণ শুধু `chmod` নয়
- Parent Directory, ACL, Mount, SELinux, AppArmor ও Attribute Check করতে হয়
- Least Privilege অনুসরণ করা Security-এর মূলনীতি

---

# 147. Multiple Choice Questions

## MCQ 01

Read Permission-এর Numeric Value কত?

A. 1  
B. 2  
C. 4  
D. 7  

**সঠিক উত্তর:** C. 4

---

## MCQ 02

Write Permission-এর Numeric Value কত?

A. 1  
B. 2  
C. 4  
D. 6  

**সঠিক উত্তর:** B. 2

---

## MCQ 03

Execute Permission-এর Numeric Value কত?

A. 1  
B. 2  
C. 4  
D. 5  

**সঠিক উত্তর:** A. 1

---

## MCQ 04

`chmod 640 file`-এ Group Permission কী?

A. `rwx`  
B. `rw-`  
C. `r--`  
D. `---`  

**সঠিক উত্তর:** C. `r--`

---

## MCQ 05

File Owner পরিবর্তনের Command কোনটি?

A. `chmod`  
B. `chown`  
C. `chgrp`  
D. `umask`  

**সঠিক উত্তর:** B. `chown`

---

## MCQ 06

শুধু Group পরিবর্তনের Command কোনটি?

A. `chgrp`  
B. `groupmod`  
C. `chmod`  
D. `passwd`  

**সঠিক উত্তর:** A. `chgrp`

---

## MCQ 07

Private File-এর জন্য সাধারণ Permission কোনটি?

A. `777`  
B. `755`  
C. `600`  
D. `666`  

**সঠিক উত্তর:** C. `600`

---

## MCQ 08

Shared Directory-তে Group Inheritance দেয় কোন Special Bit?

A. SUID  
B. SGID  
C. Sticky Bit  
D. ACL Mask  

**সঠিক উত্তর:** B. SGID

---

## MCQ 09

`/tmp` Directory-তে সাধারণত কোন Special Bit থাকে?

A. SUID  
B. SGID  
C. Sticky Bit  
D. কোনোটি নয়  

**সঠিক উত্তর:** C. Sticky Bit

---

## MCQ 10

Permission Error-এর সমাধান হিসেবে সব জায়গায় কোনটি ব্যবহার করা উচিত নয়?

A. `chmod 777`  
B. `ls -l`  
C. `id`  
D. `namei -l`  

**সঠিক উত্তর:** A. `chmod 777`

---

# 148. Interview Questions and Answers

## Interview Question 01: Linux Permission Model কী?

**উত্তর:**  
Linux Permission Model প্রতিটি File ও Directory-এর Owner User, Assigned Group এবং Others-এর জন্য Read, Write ও Execute Access নিয়ন্ত্রণ করে।

---

## Interview Question 02: File ও Directory-তে Execute Permission-এর পার্থক্য কী?

**উত্তর:**  
File-এ Execute Permission Program বা Script চালানোর অনুমতি দেয়। Directory-তে Execute Permission Directory Traverse এবং ভিতরের Known Entry Access করার অনুমতি দেয়।

---

## Interview Question 03: `chmod 755` কী বোঝায়?

**উত্তর:**  
Owner-এর `rwx`, Group-এর `r-x` এবং Others-এর `r-x` Permission। Numeric হিসেবে 7 = 4+2+1 এবং 5 = 4+1।

---

## Interview Question 04: `chown` ও `chgrp`-এর পার্থক্য কী?

**উত্তর:**  
`chown` File-এর Owner এবং চাইলে Group পরিবর্তন করতে পারে। `chgrp` শুধু Assigned Group পরিবর্তন করে।

---

## Interview Question 05: `umask` কী?

**উত্তর:**  
`umask` নতুন File ও Directory-এর Base Permission থেকে নির্দিষ্ট Permission Mask করে। উদাহরণ, `umask 022` সাধারণত File 644 ও Directory 755 তৈরি করে।

---

## Interview Question 06: SUID কী?

**উত্তর:**  
SUID Executable চলার সময় Process-কে File Owner-এর Effective UID দিতে পারে। এটি Privileged Program-এর জন্য ব্যবহৃত হয়, তবে ভুল Configuration বড় Security Risk তৈরি করে।

---

## Interview Question 07: SGID Directory কীভাবে কাজ করে?

**উত্তর:**  
SGID Set করা Directory-এর ভিতরে নতুন File ও Subdirectory সাধারণত Parent Directory-এর Group Inherit করে। Shared Team Directory-র জন্য এটি কার্যকর।

---

## Interview Question 08: Sticky Bit কী?

**উত্তর:**  
World-writable Shared Directory-তে Sticky Bit থাকলে User সাধারণত নিজের File ছাড়া অন্য User-এর File Delete বা Rename করতে পারে না। `/tmp` এর সাধারণ উদাহরণ।

---

## Interview Question 09: Permission ঠিক থাকলেও Access Denied কেন হতে পারে?

**উত্তর:**  
Parent Directory Permission, ACL, Read-only Mount, Immutable Attribute, SELinux, AppArmor, `noexec` Mount Option বা Network File System Policy Access Block করতে পারে।

---

## Interview Question 10: `chmod 777` কেন এড়িয়ে চলবেন?

**উত্তর:**  
এটি সব User-কে Read, Write ও Execute Access দেয়, ফলে Unauthorized Modification, Malware Execution ও Data Tampering-এর ঝুঁকি বাড়ে। প্রয়োজন অনুযায়ী Least Privilege Permission দেওয়া উচিত।

---

# 149. Final Review Questions

1. User, Group ও Others কী?
2. File ও Directory-তে `rwx` কী বোঝায়?
3. `640`, `644`, `700`, `755` ব্যাখ্যা করুন।
4. Symbolic ও Numeric `chmod`-এর পার্থক্য কী?
5. `chown` ও `chgrp` কী কাজ করে?
6. `umask 022` কী Result দেয়?
7. SUID কী?
8. SGID Directory কী?
9. Sticky Bit কী?
10. Permission Denied হলে কী কী Check করবেন?

---

# ✅ Module Completion Checklist

- [ ] User, Group ও Others বুঝি
- [ ] File Permission পড়তে পারি
- [ ] Directory Permission বুঝি
- [ ] `ls -l` Output বিশ্লেষণ করতে পারি
- [ ] Symbolic `chmod` ব্যবহার করতে পারি
- [ ] Numeric `chmod` ব্যবহার করতে পারি
- [ ] Common Permission Value জানি
- [ ] `chown` ব্যবহার বুঝি
- [ ] `chgrp` ব্যবহার বুঝি
- [ ] Recursive Change-এর Risk বুঝি
- [ ] `umask` বুঝি
- [ ] SUID শনাক্ত করতে পারি
- [ ] SGID Directory বুঝি
- [ ] Sticky Bit বুঝি
- [ ] ACL-এর Basic ধারণা জানি
- [ ] Permission Error Troubleshoot করতে পারি
- [ ] Least Privilege অনুসরণ করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 13: User and Group Management

পরবর্তী মডিউলে আমরা শিখব—

- Linux User Account
- UID ও GID
- `/etc/passwd`
- `/etc/shadow`
- `/etc/group`
- `useradd`
- `adduser`
- `usermod`
- `userdel`
- `groupadd`
- Password Management
- User Lock ও Expiry
- `sudo` Access

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../11_module/11_module.md) | [Next Module ⏩](../13_module/13_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../11_module/11_module.md) | [Next Module ⏩](../13_module/13_module.md)

</div>
