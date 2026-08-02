# Module 07: File and Directory Navigation

<div align="center">

## 📁 Linux File ও Directory Navigation

### `pwd`, `ls`, `cd`, Path, Wildcard, Tree View ও Safe Navigation

**Course:** Linux Basic  
**Module:** 07  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux ব্যবহার করার সময় সবচেয়ে বেশি যে কাজটি করতে হয়, তা হলো File System-এর এক Directory থেকে অন্য Directory-তে যাওয়া, বর্তমান অবস্থান দেখা এবং Directory-এর ভিতরের File ও Folder তালিকা দেখা।

এই মডিউলে আমরা শিখব—

- Current Working Directory কী
- `pwd` Command
- `ls` Command ও গুরুত্বপূর্ণ Option
- `cd` Command
- Absolute Path ও Relative Path
- Home, Parent, Current ও Previous Directory
- Hidden File দেখা
- Human-readable Output
- Recursive Listing
- `tree` Command
- Wildcard বা Glob Pattern
- Tab Completion
- Space-যুক্ত Path ব্যবহার
- Safe Navigation Practice
- Common Navigation Error ও Troubleshooting

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Current Working Directory বুঝতে পারবেন
- `pwd` দিয়ে বর্তমান Location দেখতে পারবেন
- `ls` দিয়ে File ও Directory List করতে পারবেন
- `cd` দিয়ে Directory পরিবর্তন করতে পারবেন
- Absolute ও Relative Path ব্যবহার করতে পারবেন
- Home, Parent ও Previous Directory-তে যেতে পারবেন
- Hidden File দেখতে পারবেন
- Long Listing Format বুঝতে পারবেন
- Wildcard ব্যবহার করে File Filter করতে পারবেন
- `tree` দিয়ে Directory Structure দেখতে পারবেন
- Space-যুক্ত File Path নিরাপদভাবে ব্যবহার করতে পারবেন
- Navigation Error Troubleshoot করতে পারবেন

---

# 1. Navigation কী?

Linux File System-এর এক Directory থেকে অন্য Directory-তে যাওয়া এবং File বা Directory-এর অবস্থান খুঁজে বের করার প্রক্রিয়াকে Navigation বলা হয়।

সহজভাবে—

> Navigation হলো Linux File System-এর ভিতরে চলাচল করা।

উদাহরণ—

```text
/home/boni
/home/boni/Documents
/etc
/var/log
```

---

# 2. Current Working Directory কী?

আপনি Terminal-এ বর্তমানে যে Directory-তে অবস্থান করছেন, সেটিকে Current Working Directory বলা হয়।

Command সাধারণত সেই Directory-এর ওপর ভিত্তি করে কাজ করে।

উদাহরণ—

যদি আপনি এখানে থাকেন—

```text
/home/boni/Documents
```

এবং চালান—

```bash
ls
```

তাহলে `Documents` Directory-এর Content দেখাবে।

---

# 3. `pwd` Command

`pwd`-এর পূর্ণরূপ—

> Print Working Directory

বর্তমান Directory-এর Absolute Path দেখায়।

```bash
pwd
```

উদাহরণ Output—

```text
/home/boni
```

## `pwd` কেন গুরুত্বপূর্ণ?

বিশেষ করে নিচের কাজের আগে বর্তমান Location যাচাই করা জরুরি—

- File Delete
- File Move
- Backup
- Script Run
- Configuration Edit
- Production Server Operation

## Logical ও Physical Path

```bash
pwd -L
```

Logical Path দেখায়।

```bash
pwd -P
```

Symbolic Link Resolve করে Physical Path দেখায়।

---

# 4. `ls` Command

`ls` Directory-এর Content List করে।

```bash
ls
```

নির্দিষ্ট Directory List—

```bash
ls /etc
```

এটি Current Directory পরিবর্তন না করে `/etc`-এর Content দেখাবে।

---

# 5. `ls -l`: Long Listing Format

```bash
ls -l
```

উদাহরণ—

```text
-rw-r--r-- 1 boni boni 1250 Aug  2 09:00 notes.txt
drwxr-xr-x 2 boni boni 4096 Aug  2 08:50 projects
```

প্রতিটি অংশ—

1. File Type ও Permission
2. Link Count
3. Owner
4. Group
5. Size
6. Modified Date
7. Modified Time
8. File Name

## File Type Character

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

# 6. Hidden File দেখা

Linux-এ Dot `.` দিয়ে শুরু হওয়া File বা Directory Hidden।

```bash
ls -a
```

এতে `.` এবং `..`-ও দেখা যায়।

- `.` = Current Directory
- `..` = Parent Directory

`ls -A` Hidden File দেখায়, তবে `.` ও `..` বাদ দেয়।

```bash
ls -A
```

---

# 7. Human-readable Size

```bash
ls -lh
```

Size সহজ Format-এ দেখায়—

```text
1.2K
4.0M
2.5G
```

সবচেয়ে ব্যবহৃত Combination—

```bash
ls -lah
```

অর্থ—

- `l` = Long Listing
- `a` = Hidden File
- `h` = Human-readable Size

---

# 8. গুরুত্বপূর্ণ `ls` Option

## Recursive Listing

```bash
ls -R
```

সব Subdirectory-সহ Content দেখায়। বড় Directory-তে অনেক Output হতে পারে।

## শুধু Directory Entry

```bash
ls -d */
```

Current Directory-এর Directory-গুলো দেখায়।

## Modified Time অনুযায়ী

```bash
ls -lt
```

নতুন Modified File আগে।

```bash
ls -ltr
```

পুরোনো Modified File আগে।

## Size অনুযায়ী

```bash
ls -lS
```

বড় File আগে।

## Inode Number

```bash
ls -li
```

---

# 9. `cd` Command

`cd`-এর পূর্ণরূপ—

> Change Directory

```bash
cd /etc
pwd
```

Output—

```text
/etc
```

---

# 10. Home Directory-তে যাওয়া

```bash
cd
```

অথবা—

```bash
cd ~
```

দুইটিই Current User-এর Home Directory-তে নিয়ে যায়।

---

# 11. Parent Directory-তে যাওয়া

```bash
cd ..
```

এক Level উপরে যায়।

দুই Level উপরে—

```bash
cd ../..
```

---

# 12. Previous Directory-তে যাওয়া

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

# 13. Root Directory-তে যাওয়া

```bash
cd /
```

Root Directory Linux File System-এর সর্বোচ্চ Directory।

---

# 14. Absolute Path

Root Directory `/` থেকে শুরু হওয়া Full Path হলো Absolute Path।

```bash
cd /home/boni/Documents
```

Current Directory যেখানেই হোক, এটি একই Location নির্দেশ করবে।

---

# 15. Relative Path

Current Directory-এর ওপর ভিত্তি করে লেখা Path হলো Relative Path।

ধরুন Current Directory—

```text
/home/boni
```

তাহলে—

```bash
cd Documents
```

একটি Relative Path।

## তুলনা

| বিষয় | Absolute Path | Relative Path |
|---|---|---|
| শুরু | `/` | সাধারণত `/` নয় |
| নির্ভরতা | Current Directory-এর ওপর নয় | Current Directory-এর ওপর |
| উদাহরণ | `/var/log` | `../../var/log` |
| Script | বেশি Predictable | Context-dependent |

---

# 16. বিশেষ Path Symbol

## Current Directory

```text
.
```

```bash
ls .
./script.sh
```

## Parent Directory

```text
..
```

```bash
cd ..
```

## Home Directory

```text
~
```

```bash
cd ~/Documents
```

## Previous Directory

```text
-
```

```bash
cd -
```

---

# 17. Space-যুক্ত Directory Name

Directory—

```text
Linux Course
```

Quote দিয়ে—

```bash
cd "Linux Course"
```

Escape দিয়ে—

```bash
cd Linux\ Course
```

Variable থাকলে Double Quote ব্যবহার করুন—

```bash
cd "$HOME/Linux Course"
```

---

# 18. Tab Completion

Path আংশিক লিখে `Tab` চাপলে Shell Auto-complete করে।

```bash
cd Doc
```

`Tab` চাপলে—

```text
Documents/
```

হতে পারে।

একাধিক Match থাকলে দুইবার `Tab` চাপুন।

## সুবিধা

- Typing কম
- Spelling Error কম
- Case-sensitive Name ঠিক থাকে
- Long Path দ্রুত লেখা যায়

---

# 19. Wildcard কী?

Wildcard বা Glob Pattern একাধিক File Name Match করতে ব্যবহৃত হয়।

প্রধান Wildcard—

- `*`
- `?`
- `[ ]`

---

# 20. `*` Wildcard

Zero বা একাধিক Character Match করে।

```bash
ls *.txt
```

সব `.txt` File দেখাবে।

Prefix Match—

```bash
ls report*
```

Suffix Match—

```bash
ls *.log
```

---

# 21. `?` Wildcard

ঠিক একটি Character Match করে।

```bash
ls file?.txt
```

Match করতে পারে—

```text
file1.txt
fileA.txt
```

Match করবে না—

```text
file10.txt
```

---

# 22. Character Set `[ ]`

```bash
ls file[123].txt
```

Match—

```text
file1.txt
file2.txt
file3.txt
```

Range—

```bash
ls file[1-5].txt
```

Negative Set—

```bash
ls file[!0-9].txt
```

---

# 23. Wildcard ব্যবহারে সতর্কতা

```bash
ls *
```

সাধারণত Hidden File Match করে না।

Delete-এর আগে Match Preview করুন—

```bash
printf '%s\n' *.log
```

ঝুঁকিপূর্ণ—

```bash
rm *
```

চালানোর আগে—

```bash
pwd
printf '%s\n' *
```

দেখুন।

---

# 24. Brace Expansion

Brace Expansion Wildcard নয়, তবে দ্রুত একাধিক Name তৈরি করে।

```bash
echo file{1,2,3}.txt
```

Output—

```text
file1.txt file2.txt file3.txt
```

Range—

```bash
echo file{1..5}.txt
```

---

# 25. `tree` Command

Directory Structure Tree আকারে দেখায়।

```bash
tree
```

Install না থাকলে—

Ubuntu/Debian:

```bash
sudo apt install tree
```

Fedora/Rocky:

```bash
sudo dnf install tree
```

## গুরুত্বপূর্ণ Option

```bash
tree -L 2
```

দুই Level পর্যন্ত।

```bash
tree -a
```

Hidden File-সহ।

```bash
tree -d
```

শুধু Directory।

```bash
tree -h
```

Human-readable Size।

---

# 26. Directory Stack

Bash-এ `pushd`, `popd`, `dirs` দিয়ে Directory Stack ব্যবহার করা যায়।

```bash
pushd /var/log
```

Current Directory Stack-এ রেখে `/var/log`-এ যায়।

```bash
popd
```

আগের Directory-তে ফিরে যায়।

```bash
dirs
```

Stack দেখায়।

---

# 27. Path সম্পর্কিত দরকারি Command

## `realpath`

Full Absolute Path দেখায়—

```bash
realpath .
```

## `readlink -f`

Symlink Resolve করে—

```bash
readlink -f link-name
```

## `basename`

Path-এর শেষ অংশ—

```bash
basename /home/boni/Documents/notes.txt
```

Output—

```text
notes.txt
```

## `dirname`

Parent Path—

```bash
dirname /home/boni/Documents/notes.txt
```

Output—

```text
/home/boni/Documents
```

---

# 28. `ls -ld`

Directory-এর Content নয়, Directory-এর নিজস্ব Information দেখায়।

```bash
ls -ld /home/boni
```

Permission Troubleshooting-এ গুরুত্বপূর্ণ।

---

# 29. `namei`

Path-এর প্রতিটি Component দেখায়।

```bash
namei /home/boni/Documents/notes.txt
```

Permission-সহ—

```bash
namei -l /home/boni/Documents/notes.txt
```

---

# 30. Common Navigation Error

## `Permission denied`

```bash
cd /root
```

Normal User Access না পেতে পারে। Directory নেই—এমন নয়; Permission নেই।

## `No such file or directory`

সম্ভাব্য কারণ—

- Path ভুল
- Case ভুল
- File/Directory নেই
- Broken Symlink
- Space Quote করা হয়নি

Check—

```bash
pwd
ls -la
```

## `Not a directory`

```bash
cd notes.txt
```

যদি `notes.txt` একটি File হয়।

Check—

```bash
file notes.txt
```

---

# 31. Safe Navigation Practice

Sensitive কাজের আগে—

```bash
hostname
whoami
pwd
ls -lah
```

দেখুন।

ভুল Directory-তে Command চালালে—

- ভুল File Delete
- ভুল Backup
- ভুল Configuration Edit
- Production Data পরিবর্তন
- Permission Damage

হতে পারে।

---

# 32. `cd` Fail হওয়ার ঝুঁকি

খারাপ Pattern—

```bash
cd /backup
rm -rf *
```

যদি `cd` Fail করে, Delete Command আগের Directory-তে চলতে পারে।

নিরাপদ Pattern—

```bash
cd /backup && pwd && ls -lah
```

Script-এ—

```bash
cd /important/path || {
    echo "Cannot enter directory"
    exit 1
}
```

---

# 33. Environment Variable দিয়ে Navigation

Current Directory—

```bash
echo "$PWD"
```

Previous Directory—

```bash
echo "$OLDPWD"
```

Home Directory—

```bash
echo "$HOME"
```

---

# 34. Symbolic Link Path Navigation

```bash
ln -s /var/log "$HOME/logs"
cd "$HOME/logs"
```

Logical Path—

```bash
pwd -L
```

Physical Path—

```bash
pwd -P
```

---

# 35. Mount Point Navigation

Current Directory কোন File System-এ আছে—

```bash
df -h .
```

Mount Point দেখুন—

```bash
findmnt
```

নির্দিষ্ট Path—

```bash
findmnt /home
```

---

# 36. Professional Naming Practice

ভালো Directory Name—

```text
linux-basic
module-07
server_logs
backup-2026-08-02
```

এড়িয়ে চলুন—

- অপ্রয়োজনীয় Space
- Newline
- Special Character
- Meaningless Name
- Leading Hyphen

---

# 37. Useful Navigation Command Set

```bash
pwd
pwd -P
ls
ls -lah
ls -lt
ls -ld
cd
cd ..
cd -
cd ~
tree -L 2
realpath
readlink -f
basename
dirname
namei -l
findmnt
```

---

# 38. Practical Lab 01: Current Location

```bash
pwd
echo "$PWD"
echo "$OLDPWD"
```

Current ও Previous Directory Note করুন।

---

# 39. Practical Lab 02: Basic Listing

```bash
cd ~
ls
ls -l
ls -a
ls -lah
```

প্রতিটি Output-এর পার্থক্য লিখুন।

---

# 40. Practical Lab 03: Directory Movement

```bash
mkdir -p "$HOME/Linux-Basic/Module07/Labs"
cd "$HOME/Linux-Basic/Module07/Labs"
pwd
cd ..
pwd
cd -
pwd
```

---

# 41. Practical Lab 04: Absolute ও Relative Path

```bash
cd "$HOME"
cd Linux-Basic/Module07
pwd
cd /var/log
pwd
cd "$HOME/Linux-Basic/Module07"
```

কোনটি Absolute ও কোনটি Relative লিখুন।

---

# 42. Practical Lab 05: Hidden File

```bash
cd "$HOME/Linux-Basic/Module07"
touch .navigation-note
ls
ls -a
ls -A
```

Output তুলনা করুন।

---

# 43. Practical Lab 06: Wildcard

```bash
touch file1.txt file2.txt fileA.txt report.log notes.md
ls *.txt
ls file?.txt
ls file[12].txt
ls *.log
```

প্রতিটি Pattern কী Match করেছে লিখুন।

---

# 44. Practical Lab 07: Space-যুক্ত Directory

```bash
mkdir "Linux Practice"
cd "Linux Practice"
pwd
cd ..
cd Linux\ Practice
pwd
```

---

# 45. Practical Lab 08: Tree View

```bash
cd "$HOME/Linux-Basic"
tree -L 3
```

---

# 46. Practical Lab 09: Directory Stack

```bash
cd ~
pushd /etc
pushd /var/log
dirs
popd
pwd
popd
pwd
```

---

# 47. Practical Lab 10: Safe Navigation Check

```bash
mkdir -p "$HOME/safe-navigation-test/files"
cd "$HOME/safe-navigation-test/files" && hostname && whoami && pwd && ls -lah
```

Output Note করুন।

---

# 48. Common Beginner Mistakes

## Mistake 01: `/` ও `~` গুলিয়ে ফেলা

- `/` = Root Directory
- `~` = Current User Home

## Mistake 02: Case ভুল

```text
Documents
documents
```

এক নয়।

## Mistake 03: Space Quote না করা

ভুল—

```bash
cd Linux Course
```

সঠিক—

```bash
cd "Linux Course"
```

## Mistake 04: `cd` Fail হওয়ার পর Command চালানো

```bash
cd target && command
```

## Mistake 05: Wildcard না দেখে Delete

আগে Preview করুন।

---

# 49. Troubleshooting Flow

```text
Check Path Spelling
        ↓
Check Current Directory
        ↓
Check Case
        ↓
Check Directory Exists
        ↓
Check File Type
        ↓
Check Parent Permission
        ↓
Check Mount Status
        ↓
Check Symlink
```

---

# 50. Module Summary

এই মডিউলে আমরা শিখেছি—

- `pwd` Current Working Directory দেখায়
- `ls` Directory Content দেখায়
- `ls -lah` Hidden File ও বিস্তারিত Information দেখায়
- `cd` Directory পরিবর্তন করে
- `cd ~` Home Directory-তে যায়
- `cd ..` Parent Directory-তে যায়
- `cd -` Previous Directory-তে যায়
- Absolute Path `/` দিয়ে শুরু হয়
- Relative Path Current Directory-এর ওপর নির্ভর করে
- `*`, `?`, `[ ]` Wildcard Pattern হিসেবে কাজ করে
- `tree` Directory Structure দেখায়
- `pushd` ও `popd` Directory Stack Manage করে
- `realpath` Full Path Resolve করে
- Space-যুক্ত Path Quote করতে হয়
- Sensitive Command-এর আগে `hostname`, `whoami`, `pwd` ও `ls` দেখা ভালো
- `cd` Fail হলে ভুল Directory-তে Command চলার ঝুঁকি থাকে

---

# 51. Multiple Choice Questions

## MCQ 01

Current Working Directory দেখার Command কোনটি?

A. `cd`  
B. `pwd`  
C. `ls`  
D. `tree`  

**সঠিক উত্তর:** B. `pwd`

---

## MCQ 02

Hidden File-সহ বিস্তারিত List দেখার Command কোনটি?

A. `ls -lah`  
B. `pwd -a`  
C. `cd -h`  
D. `tree -x`  

**সঠিক উত্তর:** A. `ls -lah`

---

## MCQ 03

Parent Directory-তে যেতে কোন Command ব্যবহার হয়?

A. `cd .`  
B. `cd ..`  
C. `cd /`  
D. `cd ~`  

**সঠিক উত্তর:** B. `cd ..`

---

## MCQ 04

Previous Directory-তে যেতে কোন Command ব্যবহার হয়?

A. `cd -`  
B. `cd +`  
C. `cd previous`  
D. `cd .`  

**সঠিক উত্তর:** A. `cd -`

---

## MCQ 05

Absolute Path কী দিয়ে শুরু হয়?

A. `~`  
B. `.`  
C. `/`  
D. `-`  

**সঠিক উত্তর:** C. `/`

---

## MCQ 06

Zero বা একাধিক Character Match করে কোন Wildcard?

A. `?`  
B. `*`  
C. `[ ]`  
D. `#`  

**সঠিক উত্তর:** B. `*`

---

## MCQ 07

ঠিক একটি Character Match করে কোন Wildcard?

A. `*`  
B. `?`  
C. `/`  
D. `~`  

**সঠিক উত্তর:** B. `?`

---

## MCQ 08

Directory Structure Tree আকারে দেখায় কোন Command?

A. `tree`  
B. `pwd`  
C. `whoami`  
D. `date`  

**সঠিক উত্তর:** A. `tree`

---

## MCQ 09

Home Directory বোঝাতে কোন Symbol ব্যবহৃত হয়?

A. `/`  
B. `~`  
C. `#`  
D. `&`  

**সঠিক উত্তর:** B. `~`

---

## MCQ 10

Space-যুক্ত Directory-তে যাওয়ার সঠিক Command কোনটি?

A. `cd Linux Course`  
B. `cd "Linux Course"`  
C. `cd / Linux Course`  
D. `cd #Linux Course`  

**সঠিক উত্তর:** B. `cd "Linux Course"`

---

# 52. Interview Questions and Answers

## Interview Question 01: `pwd` Command কী কাজ করে?

**উত্তর:**  
`pwd` Current Working Directory-এর Absolute Path দেখায়। এটি User বর্তমানে File System-এর কোথায় আছে তা যাচাই করতে ব্যবহৃত হয়।

---

## Interview Question 02: `ls -l`, `ls -a` ও `ls -h`-এর কাজ কী?

**উত্তর:**  
`ls -l` Long Listing Format দেখায়, `ls -a` Hidden File-সহ সব Entry দেখায় এবং `ls -h` Size Human-readable Format-এ দেখায়। এগুলো একসঙ্গে `ls -lah` হিসেবে ব্যবহার করা যায়।

---

## Interview Question 03: Absolute ও Relative Path-এর পার্থক্য কী?

**উত্তর:**  
Absolute Path Root Directory `/` থেকে শুরু হয় এবং Current Directory-এর ওপর নির্ভর করে না। Relative Path Current Working Directory-এর ওপর ভিত্তি করে Resolve হয়।

---

## Interview Question 04: `cd ~`, `cd ..` এবং `cd -` কী করে?

**উত্তর:**  
`cd ~` Home Directory-তে যায়, `cd ..` Parent Directory-তে যায় এবং `cd -` Previous Working Directory-তে ফিরে যায়।

---

## Interview Question 05: Wildcard কী?

**উত্তর:**  
Wildcard বা Glob Pattern File Name Match করতে ব্যবহৃত হয়। `*` Zero বা একাধিক Character, `?` ঠিক একটি Character এবং `[ ]` নির্দিষ্ট Character Set Match করে।

---

## Interview Question 06: `tree` Command কেন ব্যবহার করা হয়?

**উত্তর:**  
`tree` Directory ও Subdirectory Structure Tree আকারে দেখায়। এটি Project Structure, Repository Layout ও File Organization বুঝতে সাহায্য করে।

---

## Interview Question 07: Space-যুক্ত Path কীভাবে ব্যবহার করবেন?

**উত্তর:**  
Path Double বা Single Quote-এর মধ্যে লিখব অথবা Space-এর আগে Backslash ব্যবহার করব। যেমন `cd "Linux Course"` অথবা `cd Linux\ Course`।

---

## Interview Question 08: `pwd -L` ও `pwd -P`-এর পার্থক্য কী?

**উত্তর:**  
`pwd -L` Logical Path দেখায়, যেখানে Symbolic Link-এর নাম থাকতে পারে। `pwd -P` Symlink Resolve করে Physical Real Path দেখায়।

---

## Interview Question 09: `cd` Fail হওয়ার পর Command চালানো কেন ঝুঁকিপূর্ণ?

**উত্তর:**  
`cd` Fail করলে Shell আগের Directory-তেই থাকে। এরপর Delete, Move বা Edit Command চালালে ভুল Directory-র Data পরিবর্তিত হতে পারে। তাই `cd target && command` Pattern ব্যবহার করা নিরাপদ।

---

## Interview Question 10: Production Server-এ Directory Navigation-এর আগে কী যাচাই করবেন?

**উত্তর:**  
Hostname, Current User, Current Directory এবং Directory Content যাচাই করব। সাধারণত `hostname`, `whoami`, `pwd` ও `ls -lah` চালিয়ে Environment নিশ্চিত করব।

---

# 53. Final Review Questions

1. Current Working Directory কী?
2. `pwd` কী কাজ করে?
3. `ls -lah`-এর প্রতিটি Option কী?
4. `cd ~`, `cd ..` ও `cd -` কী করে?
5. Absolute ও Relative Path কী?
6. `*`, `?` ও `[ ]` Wildcard-এর পার্থক্য কী?
7. `tree -L 2` কী করে?
8. Space-যুক্ত Path কীভাবে লিখবেন?
9. `pwd -P` কেন ব্যবহার করবেন?
10. Safe Navigation-এর জন্য কী কী যাচাই করবেন?

---

# ✅ Module Completion Checklist

- [ ] Current Working Directory বুঝি
- [ ] `pwd` ব্যবহার করতে পারি
- [ ] `ls` ও গুরুত্বপূর্ণ Option জানি
- [ ] Long Listing Output বুঝি
- [ ] Hidden File দেখতে পারি
- [ ] `cd` দিয়ে Directory পরিবর্তন করতে পারি
- [ ] Home, Parent ও Previous Directory-তে যেতে পারি
- [ ] Absolute ও Relative Path ব্যবহার করতে পারি
- [ ] Space-যুক্ত Path ব্যবহার করতে পারি
- [ ] Tab Completion ব্যবহার করতে পারি
- [ ] Wildcard Pattern ব্যবহার করতে পারি
- [ ] `tree` দিয়ে Structure দেখতে পারি
- [ ] `pushd` ও `popd`-এর Basic ব্যবহার জানি
- [ ] Navigation Error Troubleshoot করতে পারি
- [ ] Safe Navigation Practice বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 08: File and Directory Management

পরবর্তী মডিউলে আমরা শিখব—

- `touch`
- `mkdir`
- `mkdir -p`
- `cp`
- `cp -r`
- `mv`
- `rm`
- `rmdir`
- File Rename
- Copy ও Move Verification
- Safe Delete
- Backup Naming
- Practical File Management

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../06_module/06_module.md) | [Next Module ⏩](../08_module/08_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../06_module/06_module.md) | [Next Module ⏩](../08_module/08_module.md)

</div>
