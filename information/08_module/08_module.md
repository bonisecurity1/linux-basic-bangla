# Module 08: File and Directory Management

<div align="center">

## 📂 Linux File ও Directory Management

### `touch`, `mkdir`, `cp`, `mv`, `rm`, `rmdir`, Safe Delete, Backup ও File Organization

**Course:** Linux Basic  
**Module:** 08  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux ব্যবহার করতে হলে File ও Directory তৈরি, Copy, Move, Rename এবং Delete করা জানতে হবে। এই কাজগুলো দেখতে সহজ হলেও ভুল Command বা ভুল Path ব্যবহার করলে গুরুত্বপূর্ণ Data হারিয়ে যেতে পারে।

এই মডিউলে আমরা শিখব—

- নতুন File তৈরি
- নতুন Directory তৈরি
- Parent Directory-সহ Directory তৈরি
- File ও Directory Copy
- File ও Directory Move
- File ও Directory Rename
- Empty ও Non-empty Directory Delete
- Interactive ও Verbose Option
- Preserve Option
- Overwrite Risk
- Safe Delete Practice
- Backup File Naming
- Wildcard ব্যবহার করে File Management
- Copy ও Move Verify করা
- Common Error Troubleshooting

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- `touch` দিয়ে File তৈরি করতে পারবেন
- `mkdir` দিয়ে Directory তৈরি করতে পারবেন
- `mkdir -p` দিয়ে Nested Directory তৈরি করতে পারবেন
- `cp` দিয়ে File Copy করতে পারবেন
- `cp -r` দিয়ে Directory Copy করতে পারবেন
- `mv` দিয়ে File Move ও Rename করতে পারবেন
- `rm` দিয়ে File Delete করতে পারবেন
- `rmdir` দিয়ে Empty Directory Delete করতে পারবেন
- Overwrite ও Data Loss Risk বুঝতে পারবেন
- Interactive Option ব্যবহার করতে পারবেন
- Copy/Move Operation Verify করতে পারবেন
- Backup Naming Convention ব্যবহার করতে পারবেন
- Common File Management Error Troubleshoot করতে পারবেন

---

# 1. File Management কেন গুরুত্বপূর্ণ?

Linux System-এ Configuration, Log, Script, Backup, Project, Report এবং User Data সবই File ও Directory আকারে থাকে।

System Administrator, DevOps Engineer, SOC Analyst এবং Developer-দের নিয়মিত করতে হয়—

- File তৈরি
- Directory Structure তৈরি
- Configuration Copy
- Backup তৈরি
- File Rename
- Log Archive
- Project Move
- Temporary File Delete
- Old Backup Remove

---

# 2. কাজ শুরুর আগে Safety Check

File Management Command চালানোর আগে দেখুন—

```bash
hostname
whoami
pwd
ls -lah
```

এতে নিশ্চিত হওয়া যায়—

- আপনি কোন Server-এ আছেন
- কোন User হিসেবে আছেন
- কোন Directory-তে আছেন
- Target File আছে কি না

Production Server-এ এটি বিশেষভাবে গুরুত্বপূর্ণ।

---

# 3. `touch` Command

`touch` সাধারণত Empty File তৈরি করতে ব্যবহৃত হয়।

```bash
touch notes.txt
```

File তৈরি হয়েছে কি না দেখুন—

```bash
ls -l notes.txt
```

---

# 4. `touch` আসলে কী করে?

File না থাকলে নতুন Empty File তৈরি করে।

File আগে থেকেই থাকলে সাধারণত Timestamp Update করে।

উদাহরণ—

```bash
touch existing-file.txt
```

এতে File Content পরিবর্তন হয় না, কিন্তু Modification Time পরিবর্তিত হতে পারে।

---

# 5. একসঙ্গে একাধিক File তৈরি

```bash
touch file1.txt file2.txt file3.txt
```

Verify—

```bash
ls -l file*.txt
```

---

# 6. Brace Expansion দিয়ে File তৈরি

```bash
touch report{1..5}.txt
```

এতে তৈরি হবে—

```text
report1.txt
report2.txt
report3.txt
report4.txt
report5.txt
```

---

# 7. নির্দিষ্ট Timestamp ব্যবহার

```bash
touch -t 202608021000 file.txt
```

Format সাধারণত—

```text
[[CC]YY]MMDDhhmm[.ss]
```

এটি Advanced ব্যবহার। ভুল Timestamp Audit ও Investigation-এ বিভ্রান্তি তৈরি করতে পারে।

---

# 8. Reference File-এর Timestamp Copy

```bash
touch -r source.txt target.txt
```

`target.txt`-এর Timestamp `source.txt`-এর মতো হবে।

---

# 9. File Create করার অন্য পদ্ধতি

## Redirect

```bash
echo "Linux Basic" > notes.txt
```

## `printf`

```bash
printf "Linux Basic\n" > notes.txt
```

## Text Editor

```bash
nano notes.txt
```

## `cat`

```bash
cat > notes.txt
```

শেষ করতে—

```text
Ctrl + D
```

---

# 10. `mkdir` Command

`mkdir`-এর পূর্ণরূপ—

> Make Directory

নতুন Directory তৈরি করতে—

```bash
mkdir Linux-Lab
```

Verify—

```bash
ls -ld Linux-Lab
```

---

# 11. একসঙ্গে একাধিক Directory তৈরি

```bash
mkdir Module01 Module02 Module03
```

---

# 12. Nested Directory তৈরি

ধরুন তৈরি করতে চান—

```text
Linux-Basic/Module08/Labs
```

সরাসরি—

```bash
mkdir Linux-Basic/Module08/Labs
```

Parent Directory না থাকলে Error হতে পারে।

---

# 13. `mkdir -p`

Parent Directory-সহ Nested Directory তৈরি করে।

```bash
mkdir -p Linux-Basic/Module08/Labs
```

`-p` Option Parent Directory তৈরি করে এবং Existing Directory থাকলে সাধারণত Error দেয় না।

---

# 14. Directory Permission নির্ধারণ

```bash
mkdir -m 750 secure-dir
```

এখানে Permission `750`।

Permission বিস্তারিত পরবর্তী Module-এ শেখানো হবে।

---

# 15. Verbose Mode

```bash
mkdir -v project
```

Output—

```text
mkdir: created directory 'project'
```

একাধিক Directory তৈরি করলে Useful।

---

# 16. Directory Naming Best Practice

ভালো নাম—

```text
linux-basic
module-08
server-backup
incident-report-2026-08-02
```

এড়িয়ে চলুন—

- অতিরিক্ত Space
- Special Character
- অস্পষ্ট নাম
- `new`, `test2`, `final-final`
- Password বা Sensitive Data

---

# 17. `cp` Command

`cp`-এর পূর্ণরূপ—

> Copy

একটি File Copy করতে—

```bash
cp source.txt destination.txt
```

---

# 18. অন্য Directory-তে File Copy

```bash
cp notes.txt Documents/
```

Verify—

```bash
ls -l Documents/notes.txt
```

---

# 19. Copy করে নতুন নাম দেওয়া

```bash
cp notes.txt notes-backup.txt
```

এতে Original File থাকবে এবং নতুন Copy তৈরি হবে।

---

# 20. একাধিক File Copy

```bash
cp file1.txt file2.txt file3.txt backup/
```

শেষ Argument অবশ্যই Existing Directory হতে হবে।

---

# 21. Directory Copy

সাধারণ `cp` Directory Copy করতে পারে না।

```bash
cp project backup/
```

Error হতে পারে—

```text
cp: -r not specified; omitting directory
```

---

# 22. `cp -r`

Directory এবং এর সব Content Copy করে।

```bash
cp -r project project-backup
```

`-r` অর্থ Recursive।

---

# 23. `cp -R`

```bash
cp -R project project-backup
```

সাধারণত `-r`-এর মতো Recursive Copy করে।

---

# 24. Verbose Copy

```bash
cp -v source.txt destination.txt
```

Output-এ Copy Operation দেখায়।

Directory—

```bash
cp -rv project backup/
```

---

# 25. Interactive Copy

```bash
cp -i source.txt destination.txt
```

Destination File থাকলে Overwrite-এর আগে Confirmation চাইবে।

---

# 26. No-clobber Copy

```bash
cp -n source.txt destination.txt
```

Destination File থাকলে Overwrite করবে না।

---

# 27. Force Copy

```bash
cp -f source.txt destination.txt
```

Overwrite Force করতে পারে।

> Production System-এ `-f` বুঝে ব্যবহার করুন।

---

# 28. Preserve Attributes

```bash
cp -p source.txt destination.txt
```

Preserve করতে পারে—

- Mode
- Ownership
- Timestamp

Permission ও Ownership অনুযায়ী সব Attribute Preserve নাও হতে পারে।

---

# 29. Archive Mode

```bash
cp -a source-dir backup-dir
```

`-a` সাধারণত Archive Copy করে।

এটি Preserve করে—

- Directory Structure
- Symbolic Link
- Permission
- Timestamp
- Ownership, যদি অনুমতি থাকে

Backup বা Configuration Copy-এর জন্য Useful।

---

# 30. `cp -a` এবং `cp -r` পার্থক্য

| Option | কাজ |
|---|---|
| `cp -r` | Recursive Copy |
| `cp -a` | Recursive + Attribute Preserve + Symlink Preserve |

Backup-এর জন্য অনেক সময় `cp -a` বেশি উপযোগী।

---

# 31. Update Copy

```bash
cp -u source.txt destination.txt
```

Source নতুন হলে বা Destination না থাকলে Copy করে।

---

# 32. Copy Source ও Destination বুঝুন

```bash
cp source destination
```

প্রথমটি Source, শেষটি Destination।

উদাহরণ—

```bash
cp /etc/hosts "$HOME/hosts.backup"
```

---

# 33. Same File Error

```bash
cp file.txt file.txt
```

Error—

```text
cp: 'file.txt' and 'file.txt' are the same file
```

---

# 34. Copy Verify

Copy করার পর Verify করুন—

```bash
ls -l source.txt destination.txt
```

Checksum Compare—

```bash
sha256sum source.txt destination.txt
```

Hash একই হলে Content একই।

---

# 35. `cmp` Command

দুই File Byte-by-byte Compare—

```bash
cmp source.txt destination.txt
```

কোনো Output না থাকলে File একই হতে পারে।

---

# 36. `diff` Command

Text File Compare—

```bash
diff source.txt destination.txt
```

Difference থাকলে দেখাবে।

---

# 37. Large Copy Progress

`cp` সবসময় Progress Bar দেখায় না।

Large Data Copy-এর জন্য `rsync` ব্যবহার করা যায়—

```bash
rsync -ah --progress source/ destination/
```

`rsync` Advanced Module-এ বিস্তারিত শেখানো হবে।

---

# 38. `mv` Command

`mv`-এর পূর্ণরূপ—

> Move

File বা Directory Move এবং Rename করতে ব্যবহৃত হয়।

---

# 39. File Move

```bash
mv notes.txt Documents/
```

Original Location থেকে File সরে যাবে।

---

# 40. File Rename

```bash
mv old-name.txt new-name.txt
```

একই Directory-তে Name পরিবর্তন হয়।

---

# 41. Directory Rename

```bash
mv old-project new-project
```

---

# 42. Directory Move

```bash
mv project Archive/
```

---

# 43. একাধিক File Move

```bash
mv file1.txt file2.txt file3.txt backup/
```

শেষ Argument Existing Directory হতে হবে।

---

# 44. Interactive Move

```bash
mv -i source.txt destination.txt
```

Overwrite-এর আগে Confirmation চাইবে।

---

# 45. No-clobber Move

```bash
mv -n source.txt destination.txt
```

Existing Destination Overwrite করবে না।

---

# 46. Verbose Move

```bash
mv -v source.txt destination.txt
```

---

# 47. Move এবং Copy-এর পার্থক্য

| বিষয় | Copy | Move |
|---|---|---|
| Command | `cp` | `mv` |
| Original | থাকে | সাধারণত থাকে না |
| নতুন Copy | তৈরি হয় | Location/Name পরিবর্তন |
| Directory | `cp -r` প্রয়োজন | `mv` সরাসরি পারে |
| Risk | Duplicate Data | ভুল Move-এ File অন্য জায়গায় চলে যায় |

---

# 48. Same File System Move

একই File System-এর মধ্যে `mv` অনেক সময় শুধু Directory Entry পরিবর্তন করে।

এ কারণে Operation দ্রুত হয়।

---

# 49. Cross-file-system Move

এক File System থেকে অন্য File System-এ Move করলে সাধারণত—

1. Copy
2. Source Delete

হতে পারে।

তাই বড় File Move করতে বেশি সময় লাগতে পারে।

---

# 50. Move Verify

```bash
ls -l destination/
```

Source Location-এ Check—

```bash
ls -l source-path
```

---

# 51. `rm` Command

`rm`-এর পূর্ণরূপ—

> Remove

File Delete করতে—

```bash
rm file.txt
```

> CLI থেকে Delete করা File সাধারণত Trash-এ যায় না।

---

# 52. Interactive Delete

```bash
rm -i file.txt
```

Delete-এর আগে Confirmation চাইবে।

---

# 53. Verbose Delete

```bash
rm -v file.txt
```

---

# 54. Force Delete

```bash
rm -f file.txt
```

Confirmation ছাড়াই Delete করতে পারে এবং Missing File Error উপেক্ষা করতে পারে।

> Beginner ও Production User-এর জন্য `-f` খুব সতর্কভাবে ব্যবহারযোগ্য।

---

# 55. Empty Directory Delete

```bash
rmdir empty-directory
```

Directory Empty না হলে Error দেবে।

এটি তুলনামূলক নিরাপদ।

---

# 56. Non-empty Directory Delete

```bash
rm -r directory-name
```

Directory ও সব Content Recursive Delete করে।

---

# 57. Interactive Recursive Delete

```bash
rm -ri directory-name
```

অনেক Confirmation চাইতে পারে।

---

# 58. Force Recursive Delete

```bash
rm -rf directory-name
```

এটি খুব শক্তিশালী এবং বিপজ্জনক।

অর্থ—

- `r` = Recursive
- `f` = Force

ভুল Path দিলে বড় Data Loss হতে পারে।

---

# 59. `rm -rf` ব্যবহারের আগে Checklist

```bash
hostname
whoami
pwd
ls -ld target-directory
find target-directory -maxdepth 2 -print
```

তারপরই সিদ্ধান্ত নিন।

---

# 60. Leading Hyphen File Delete

File Name—

```text
-important.txt
```

Delete—

```bash
rm -- -important.txt
```

অথবা—

```bash
rm ./-important.txt
```

`--` Option Processing শেষ বোঝায়।

---

# 61. Wildcard Delete Risk

```bash
rm *.log
```

সব `.log` File Delete করবে।

আগে Preview—

```bash
printf '%s\n' *.log
```

---

# 62. Trash ব্যবহার

Desktop Environment থেকে Delete করলে File Trash-এ যেতে পারে।

CLI-তে `gio trash` ব্যবহার করা যেতে পারে—

```bash
gio trash file.txt
```

সব Minimal Server-এ `gio` নাও থাকতে পারে।

---

# 63. Safe Delete Alternative

প্রথমে Quarantine Directory-তে Move করুন—

```bash
mkdir -p "$HOME/to-delete"
mv old-file.txt "$HOME/to-delete/"
```

Review করার পর Delete করুন।

---

# 64. Backup নেওয়ার আগে Delete

```bash
cp -a important.conf important.conf.bak
```

Date-সহ—

```bash
cp -a important.conf "important.conf.$(date +%F).bak"
```

---

# 65. Timestamped Backup

```bash
cp -a config.conf "config.conf.$(date +%Y%m%d-%H%M%S).bak"
```

উদাহরণ—

```text
config.conf.20260802-101500.bak
```

---

# 66. Backup Naming Convention

ভালো Format—

```text
filename.YYYYMMDD-HHMMSS.bak
```

---

# 67. Copy বনাম Backup

শুধু Copy সবসময় Backup নয়।

সঠিক Backup-এর বৈশিষ্ট্য—

- আলাদা Storage
- Version
- Integrity Check
- Access Control
- Retention
- Restore Test

---

# 68. File Organization

উদাহরণ Structure—

```text
Linux-Basic/
├── Modules/
├── Labs/
├── Notes/
├── Scripts/
├── Backups/
└── Resources/
```

---

# 69. Temporary File

Temporary File-এর জন্য `/tmp` ব্যবহার করা যায়।

```bash
touch /tmp/test-file
```

তবে `/tmp` Shared এবং Reboot-এর পর পরিষ্কার হতে পারে।

---

# 70. File Overwrite

Destination File আগে থেকে থাকলে `cp` বা `mv` Overwrite করতে পারে।

Safe Option—

```bash
cp -i
mv -i
```

বা—

```bash
cp -n
mv -n
```

---

# 71. File Exist Check

```bash
test -e file.txt && echo "Exists"
```

Regular File—

```bash
test -f file.txt && echo "Regular file"
```

Directory—

```bash
test -d directory && echo "Directory"
```

---

# 72. File Size Check

```bash
du -sh source-directory
```

Destination Free Space—

```bash
df -h destination-directory
```

Large Copy-এর আগে গুরুত্বপূর্ণ।

---

# 73. No Space Left on Device

Check—

```bash
df -h
df -i
```

Space ও Inode দুটোই দেখুন।

---

# 74. Read-only File System

সম্ভাব্য কারণ—

- Mount Read-only
- File System Error
- Recovery Mode
- Storage Problem

Check—

```bash
findmnt
dmesg | tail
```

---

# 75. Directory Not Empty

`rmdir` Error হলে—

```bash
ls -lah directory-name
```

Hidden File থাকতে পারে।

---

# 76. Cannot Stat

সম্ভাব্য কারণ—

- Source নেই
- Path ভুল
- Case ভুল
- Wildcard Match হয়নি

Check—

```bash
pwd
ls -lah
```

---

# 77. Omitting Directory

Directory Copy করতে—

```bash
cp -r source-dir destination-dir
```

বা—

```bash
cp -a source-dir destination-dir
```

---

# 78. Permission Denied Troubleshooting

```bash
ls -ld source destination
namei -l destination/path
id
```

দেখুন—

- Source Read Permission
- Destination Write Permission
- Parent Execute Permission
- Ownership

---

# 79. Dry Run ধারণা

`cp`, `mv`, `rm`-এর Standard Dry-run Option নেই।

তাই আগে—

```bash
printf '%s\n' pattern
find target -maxdepth 2 -print
```

দিয়ে Target Preview করা উচিত।

---

# 80. File Management Workflow

```text
Identify Source
      ↓
Verify Destination
      ↓
Check Permission
      ↓
Check Free Space
      ↓
Run Safe Command
      ↓
Verify Result
      ↓
Document Change
```

---

# 81. Practical Lab 01: File তৈরি

```bash
mkdir -p "$HOME/Linux-Basic/Module08/Labs"
cd "$HOME/Linux-Basic/Module08/Labs"
touch note1.txt note2.txt note3.txt
ls -lah
```

---

# 82. Practical Lab 02: Directory তৈরি

```bash
mkdir Documents Backups Archive
mkdir -p Project/src/config
tree -L 3
```

---

# 83. Practical Lab 03: File Copy

```bash
echo "Linux Basic" > note1.txt
cp note1.txt note1-copy.txt
cp -iv note1.txt Backups/
sha256sum note1.txt note1-copy.txt Backups/note1.txt
```

---

# 84. Practical Lab 04: Directory Copy

```bash
cp -rv Project Project-Copy
tree -L 3 Project-Copy
```

Archive Mode—

```bash
cp -a Project Project-Archive
```

---

# 85. Practical Lab 05: File Rename

```bash
mv note2.txt renamed-note.txt
ls -lah
```

---

# 86. Practical Lab 06: File Move

```bash
mv renamed-note.txt Archive/
ls -lah Archive/
```

---

# 87. Practical Lab 07: Safe Delete

```bash
touch delete-me.txt
rm -i delete-me.txt
```

Empty Directory—

```bash
mkdir empty-dir
rmdir empty-dir
```

---

# 88. Practical Lab 08: Non-empty Directory Delete

```bash
mkdir -p test-delete/subdir
touch test-delete/file.txt
find test-delete -maxdepth 2 -print
rm -ri test-delete
```

শুধু Lab Directory-তে করুন।

---

# 89. Practical Lab 09: Timestamped Backup

```bash
echo "server configuration" > app.conf
cp -a app.conf "app.conf.$(date +%Y%m%d-%H%M%S).bak"
ls -lah app.conf*
```

---

# 90. Practical Lab 10: Move Verification

```bash
echo "move test" > move-test.txt
sha256sum move-test.txt
mv -iv move-test.txt Archive/
sha256sum Archive/move-test.txt
```

---

# 91. Practice Tasks

1. `touch` ও Redirect দিয়ে File তৈরির পার্থক্য লিখুন।
2. `mkdir` ও `mkdir -p` তুলনা করুন।
3. `cp -r` ও `cp -a`-এর পার্থক্য লিখুন।
4. তিনটি File একসঙ্গে Backup Directory-তে Copy করুন।
5. একটি Directory Move ও Rename করুন।
6. `rm` ও `rmdir`-এর পার্থক্য লিখুন।
7. Timestamped Backup তৈরি করুন।
8. Copy করার পর SHA256 দিয়ে Verify করুন।
9. Space-যুক্ত File নিরাপদভাবে Move করুন।
10. Safe Delete Checklist লিখুন।

---

# 92. Important Terms

| Term | অর্থ |
|---|---|
| `touch` | Empty File তৈরি বা Timestamp Update |
| `mkdir` | Directory তৈরি |
| Recursive | Subdirectory-সহ Operation |
| `cp` | File Copy |
| `mv` | Move বা Rename |
| `rm` | File/Directory Remove |
| `rmdir` | Empty Directory Remove |
| Overwrite | Existing File Replace |
| Interactive | Confirmation চাওয়া |
| Verbose | Operation Details দেখানো |
| Preserve | Metadata অক্ষত রাখা |
| Archive Mode | Recursive ও Attribute-preserving Copy |
| Backup | Data Recovery-এর জন্য Copy |
| Checksum | Content Integrity Verify |
| Quarantine | Delete-এর আগে আলাদা স্থানে রাখা |

---

# 93. Module Summary

এই মডিউলে আমরা শিখেছি—

- `touch` File তৈরি ও Timestamp Update করে
- `mkdir` Directory তৈরি করে
- `mkdir -p` Parent-সহ Nested Directory তৈরি করে
- `cp` File Copy করে
- `cp -r` Directory Recursive Copy করে
- `cp -a` Attribute Preserve-সহ Archive Copy করে
- `mv` File Move ও Rename করে
- `rm` File Delete করে
- `rmdir` Empty Directory Delete করে
- `rm -r` Non-empty Directory Delete করে
- `rm -rf` অত্যন্ত সতর্কভাবে ব্যবহার করতে হয়
- `-i` Confirmation চায়
- `-n` Overwrite বন্ধ করে
- `-v` Operation দেখায়
- Copy-এর পর Checksum বা `cmp` দিয়ে Verify করা যায়
- Delete-এর আগে Backup ও Target Preview করা ভালো
- Timestamped Backup Naming Professional Practice

---

# 94. Multiple Choice Questions

## MCQ 01

Empty File তৈরি করতে কোন Command ব্যবহার হয়?

A. `mkdir`  
B. `touch`  
C. `mv`  
D. `rmdir`  

**সঠিক উত্তর:** B. `touch`

---

## MCQ 02

Parent Directory-সহ Nested Directory তৈরির Option কোনটি?

A. `mkdir -r`  
B. `mkdir -p`  
C. `mkdir -f`  
D. `mkdir -i`  

**সঠিক উত্তর:** B. `mkdir -p`

---

## MCQ 03

Directory Copy করতে সাধারণত কোন Option লাগে?

A. `cp -r`  
B. `cp -d`  
C. `cp -x`  
D. `cp -m`  

**সঠিক উত্তর:** A. `cp -r`

---

## MCQ 04

File Rename করতে কোন Command ব্যবহার করা যায়?

A. `touch`  
B. `mv`  
C. `rmdir`  
D. `pwd`  

**সঠিক উত্তর:** B. `mv`

---

## MCQ 05

Empty Directory Delete করতে কোন Command ভালো?

A. `rm -rf`  
B. `rmdir`  
C. `cp`  
D. `touch`  

**সঠিক উত্তর:** B. `rmdir`

---

## MCQ 06

Overwrite-এর আগে Confirmation চাইতে কোন Option ব্যবহার হয়?

A. `-i`  
B. `-f`  
C. `-r`  
D. `-a`  

**সঠিক উত্তর:** A. `-i`

---

## MCQ 07

Existing Destination Overwrite না করতে কোন Option ব্যবহার হয়?

A. `-n`  
B. `-v`  
C. `-p`  
D. `-u`  

**সঠিক উত্তর:** A. `-n`

---

## MCQ 08

Directory ও Attribute Preserve করে Copy করতে কোন Option উপযোগী?

A. `cp -a`  
B. `cp -f`  
C. `cp -i`  
D. `cp -n`  

**সঠিক উত্তর:** A. `cp -a`

---

## MCQ 09

File Content একই কি না Verify করতে কোন Command ব্যবহার করা যায়?

A. `sha256sum`  
B. `hostname`  
C. `pwd`  
D. `whoami`  

**সঠিক উত্তর:** A. `sha256sum`

---

## MCQ 10

নিচের কোন Command সবচেয়ে ঝুঁকিপূর্ণ?

A. `touch test.txt`  
B. `mkdir test`  
C. `rm -rf directory`  
D. `ls -lah`  

**সঠিক উত্তর:** C. `rm -rf directory`

---

# 95. Interview Questions and Answers

## Interview Question 01: `touch` Command কী কাজ করে?

**উত্তর:**  
`touch` File না থাকলে Empty File তৈরি করে। File থাকলে সাধারণত Access বা Modification Timestamp Update করে, Content পরিবর্তন করে না।

---

## Interview Question 02: `mkdir` ও `mkdir -p`-এর পার্থক্য কী?

**উত্তর:**  
`mkdir` একটি Directory তৈরি করে এবং Parent না থাকলে Error দেয়। `mkdir -p` প্রয়োজনীয় Parent Directory-সহ Nested Structure তৈরি করে এবং Existing Directory থাকলে সাধারণত Error দেয় না।

---

## Interview Question 03: `cp -r` ও `cp -a`-এর পার্থক্য কী?

**উত্তর:**  
`cp -r` Directory Recursive Copy করে। `cp -a` Recursive Copy-এর সঙ্গে Permission, Timestamp, Symbolic Link ও অন্যান্য Attribute Preserve করার চেষ্টা করে।

---

## Interview Question 04: `mv` কীভাবে Move ও Rename দুই কাজ করে?

**উত্তর:**  
Destination যদি অন্য Directory হয়, `mv` File সেখানে Move করে। Destination যদি নতুন Name হয়, একই Directory-তে File Rename হয়।

---

## Interview Question 05: `rm` ও `rmdir`-এর পার্থক্য কী?

**উত্তর:**  
`rm` File Delete করে এবং `-r` Option দিয়ে Non-empty Directory Delete করতে পারে। `rmdir` শুধু Empty Directory Delete করে, তাই তুলনামূলক নিরাপদ।

---

## Interview Question 06: `rm -rf` কেন বিপজ্জনক?

**উত্তর:**  
`-r` Subdirectory-সহ Recursive Delete করে এবং `-f` Confirmation ও কিছু Error উপেক্ষা করে। ভুল Path বা Empty Variable হলে বড় Data Loss হতে পারে।

---

## Interview Question 07: Copy Operation কীভাবে Verify করবেন?

**উত্তর:**  
`ls -l`, File Size, `cmp`, `diff` বা `sha256sum` দিয়ে Source ও Destination Compare করব। বড় Backup-এর ক্ষেত্রে Restore Test-ও গুরুত্বপূর্ণ।

---

## Interview Question 08: Overwrite এড়াতে কী করবেন?

**উত্তর:**  
`cp -n`, `mv -n` বা Interactive `-i` Option ব্যবহার করব। Operation-এর আগে Destination List ও File Existence Check করব।

---

## Interview Question 09: Production Configuration Edit-এর আগে কী করবেন?

**উত্তর:**  
Correct Host ও File Verify, Timestamped Backup, Permission Check, Syntax Validation Plan এবং Rollback Plan তৈরি করব। Change-এর পর Service ও Log Verify করব।

---

## Interview Question 10: Copy ও Move-এর মূল পার্থক্য কী?

**উত্তর:**  
Copy নতুন Duplicate তৈরি করে এবং Original রাখে। Move File-এর Location বা Name পরিবর্তন করে এবং Original Path-এ File থাকে না।

---

# 96. Final Review Questions

1. `touch` কী কাজ করে?
2. `mkdir -p` কেন ব্যবহার করা হয়?
3. `cp -r` ও `cp -a`-এর পার্থক্য কী?
4. File Copy ও Move-এর পার্থক্য কী?
5. `mv` দিয়ে Rename কীভাবে করবেন?
6. `rm` ও `rmdir`-এর পার্থক্য কী?
7. `rm -rf` চালানোর আগে কী কী যাচাই করবেন?
8. Timestamped Backup কীভাবে তৈরি করবেন?
9. Copy Integrity কীভাবে Verify করবেন?
10. Safe Delete Workflow কী?

---

# ✅ Module Completion Checklist

- [ ] `touch` দিয়ে File তৈরি করতে পারি
- [ ] একাধিক File তৈরি করতে পারি
- [ ] `mkdir` দিয়ে Directory তৈরি করতে পারি
- [ ] `mkdir -p` ব্যবহার করতে পারি
- [ ] File Copy করতে পারি
- [ ] Directory Recursive Copy করতে পারি
- [ ] Archive Mode ব্যবহার করতে পারি
- [ ] File Move করতে পারি
- [ ] File ও Directory Rename করতে পারি
- [ ] Interactive Option ব্যবহার করতে পারি
- [ ] Overwrite এড়াতে পারি
- [ ] Empty Directory Delete করতে পারি
- [ ] Non-empty Directory Delete-এর Risk বুঝি
- [ ] Timestamped Backup তৈরি করতে পারি
- [ ] Checksum দিয়ে Copy Verify করতে পারি
- [ ] Common Error Troubleshoot করতে পারি
- [ ] Safe Delete Practice বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 09: Viewing and Editing Files

পরবর্তী মডিউলে আমরা শিখব—

- `cat`
- `tac`
- `head`
- `tail`
- `less`
- `more`
- `nl`
- `wc`
- Nano Editor
- Vim Editor-এর Basic
- File Content Search
- Safe Configuration Editing

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../07_module/07_module.md) | [Next Module ⏩](../09_module/09_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../07_module/07_module.md) | [Next Module ⏩](../09_module/09_module.md)

</div>
