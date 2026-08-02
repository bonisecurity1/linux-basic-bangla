# Module 05: Terminal and Shell Basics

<div align="center">

## 💻 Terminal ও Shell-এর মৌলিক ধারণা

### Bash, Command Structure, Prompt, History, Tab Completion, Help System ও Basic Command

**Course:** Linux Basic  
**Module:** 05  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux শেখার সবচেয়ে গুরুত্বপূর্ণ অংশগুলোর একটি হলো Terminal ও Shell ব্যবহার করা। Graphical Interface দিয়ে অনেক কাজ করা গেলেও Server Administration, DevOps, Cybersecurity, Cloud এবং Automation-এর জন্য Command Line জানা অপরিহার্য।

এই মডিউলে আমরা শিখব—

- Terminal কী
- Shell কী
- Bash Shell কী
- Terminal, Console ও Shell-এর পার্থক্য
- Command Structure
- Command, Option ও Argument
- Command Prompt বোঝা
- Normal User ও Root User
- Absolute ও Relative Command Execution
- Command History
- Tab Completion
- Keyboard Shortcut
- `man`, `help`, `--help`, `info`
- Basic Linux Command
- Command Error বুঝে সমাধান করা
- নিরাপদ Command Line ব্যবহার

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Terminal ও Shell-এর পার্থক্য বুঝতে পারবেন
- Bash Shell কী তা ব্যাখ্যা করতে পারবেন
- Linux Command-এর Structure চিনতে পারবেন
- Option ও Argument আলাদা করতে পারবেন
- Command Prompt পড়তে পারবেন
- Normal User ও Root User আলাদা করতে পারবেন
- Command History ব্যবহার করতে পারবেন
- Tab Completion ব্যবহার করতে পারবেন
- `man`, `help` ও `--help` ব্যবহার করতে পারবেন
- Basic Linux Command চালাতে পারবেন
- Command Error Message বুঝতে পারবেন
- নিরাপদভাবে Terminal ব্যবহার করতে পারবেন

---

# 1. Terminal কী?

Terminal হলো এমন একটি Interface বা Application, যেখানে User Text Command লিখে Operating System-এর সঙ্গে কাজ করে।

সহজভাবে—

> Terminal হলো Command লেখার Window।

Linux Desktop-এ Terminal একটি Graphical Application হতে পারে।

উদাহরণ—

- GNOME Terminal
- KDE Konsole
- XFCE Terminal
- Tilix
- Alacritty
- Kitty

## Terminal দিয়ে কী করা যায়?

- File ও Directory Manage
- Package Install
- User Manage
- Service Control
- Network Troubleshoot
- Log Analysis
- Script Run
- Server Administration
- Remote Login
- Automation

---

# 2. Shell কী?

Shell হলো একটি Command Interpreter।

User Terminal-এ যে Command লিখে, Shell সেটি পড়ে, বিশ্লেষণ করে এবং System-কে কাজ করতে বলে।

সহজভাবে—

> Terminal হলো Window, Shell হলো সেই Window-এর ভেতরে Command বোঝার Program।

## উদাহরণ

আপনি লিখলেন—

```bash
ls -l /home
```

Shell—

1. `ls` Command শনাক্ত করে
2. `-l` Option বুঝে
3. `/home` Argument নেয়
4. Program চালায়
5. Output Terminal-এ দেখায়

---

# 3. Terminal, Shell ও Console-এর পার্থক্য

| বিষয় | Terminal | Shell | Console |
|---|---|---|---|
| কাজ | Command লেখার Interface | Command বুঝে Execute করে | Local System Access Interface |
| উদাহরণ | GNOME Terminal | Bash | TTY |
| GUI হতে পারে | হ্যাঁ | না | সাধারণত Text-based |
| User Interaction | Input/Output | Command Processing | Direct Login/Control |
| Server Use | SSH Terminal | Bash/Zsh | Physical/Virtual Console |

---

# 4. Shell-এর ধরন

Linux-এ বিভিন্ন Shell রয়েছে।

## জনপ্রিয় Shell

- Bash
- Zsh
- Fish
- Dash
- Ksh
- Tcsh

---

# 5. Bash Shell

Bash-এর পূর্ণরূপ—

> Bourne Again Shell

Bash Linux-এর সবচেয়ে জনপ্রিয় Shell-গুলোর একটি।

## Bash-এর বৈশিষ্ট্য

- Command Execution
- Command History
- Tab Completion
- Variable
- Script
- Input/Output Redirection
- Pipe
- Alias
- Function
- Conditional Statement
- Loop

---

# 6. Current Shell দেখার Command

```bash
echo $SHELL
```

সম্ভাব্য Output—

```text
/bin/bash
```

বর্তমান Running Shell দেখার আরেকটি উপায়—

```bash
ps -p $$
```

---

# 7. Available Shell দেখুন

```bash
cat /etc/shells
```

উদাহরণ Output—

```text
/bin/sh
/bin/bash
/usr/bin/bash
/bin/dash
```

---

# 8. Default Shell কী?

User Login করলে যে Shell স্বয়ংক্রিয়ভাবে চালু হয়, সেটি Default Shell।

User Information দেখতে—

```bash
getent passwd "$USER"
```

Output-এর শেষ অংশ Default Shell।

উদাহরণ—

```text
boni:x:1000:1000:Boni:/home/boni:/bin/bash
```

এখানে `/bin/bash` হলো Default Shell।

---

# 9. Command কী?

Command হলো System-কে নির্দিষ্ট কাজ করার নির্দেশ।

উদাহরণ—

```bash
date
```

এই Command বর্তমান Date ও Time দেখায়।

আরেকটি উদাহরণ—

```bash
whoami
```

বর্তমান User দেখায়।

---

# 10. Command Structure

Linux Command-এর সাধারণ Structure—

```text
command [option] [argument]
```

উদাহরণ—

```bash
ls -l /home
```

এখানে—

- `ls` = Command
- `-l` = Option
- `/home` = Argument

---

# 11. Option কী?

Option Command-এর Behaviour পরিবর্তন করে।

Option সাধারণত—

- Single dash `-`
- Double dash `--`

দিয়ে শুরু হয়।

## Short Option

```bash
ls -l
```

## Long Option

```bash
ls --long
```

সব Command-এ Long Option একইভাবে নাও থাকতে পারে।

---

# 12. Argument কী?

Argument হলো Command কোন File, Directory, User বা Value-এর ওপর কাজ করবে তা নির্দেশ করে।

উদাহরণ—

```bash
cat notes.txt
```

এখানে `notes.txt` Argument।

আরেকটি উদাহরণ—

```bash
mkdir project
```

এখানে `project` নতুন Directory-এর নাম।

---

# 13. একাধিক Option ব্যবহার

```bash
ls -l -a -h
```

এগুলো একসঙ্গে লেখা যায়—

```bash
ls -lah
```

অর্থ—

- `l` = Long format
- `a` = Hidden File
- `h` = Human-readable Size

---

# 14. Case Sensitivity

Linux Case-sensitive।

অর্থাৎ—

```text
File.txt
file.txt
FILE.txt
```

তিনটি আলাদা File হতে পারে।

Command-ও Case-sensitive।

```bash
ls
```

সঠিক।

```bash
LS
```

সাধারণত ভুল।

---

# 15. Command Prompt কী?

Terminal-এ Command লেখার আগে যে Text দেখা যায়, সেটি Prompt।

উদাহরণ—

```text
boni@linux-lab:~$
```

এখানে—

- `boni` = Username
- `linux-lab` = Hostname
- `~` = Current Directory
- `$` = Normal User

---

# 16. Root Prompt

Root User-এর Prompt সাধারণত—

```text
root@linux-lab:~#
```

এখানে `#` বোঝায় Root Privilege।

## সতর্কতা

Root হিসেবে ভুল Command চালালে পুরো System ক্ষতিগ্রস্ত হতে পারে।

---

# 17. `$` এবং `#` Prompt-এর পার্থক্য

| Prompt | অর্থ |
|---|---|
| `$` | Normal User |
| `#` | Root User |

Documentation-এ Command-এর আগে `$` বা `#` দেখানো হলে সেগুলো সাধারণত Prompt বোঝায়, Command-এর অংশ নয়।

উদাহরণ—

```text
$ ls
```

এখানে চালাতে হবে—

```bash
ls
```

`$` লিখতে হবে না।

---

# 18. Username দেখুন

```bash
whoami
```

উদাহরণ Output—

```text
boni
```

---

# 19. User ID ও Group দেখুন

```bash
id
```

উদাহরণ—

```text
uid=1000(boni) gid=1000(boni) groups=1000(boni),27(sudo)
```

---

# 20. Hostname দেখুন

```bash
hostname
```

Detailed Information—

```bash
hostnamectl
```

---

# 21. Current Directory দেখুন

```bash
pwd
```

`pwd`-এর পূর্ণরূপ—

> Print Working Directory

উদাহরণ Output—

```text
/home/boni
```

---

# 22. Home Directory চিহ্ন

`~` User-এর Home Directory বোঝায়।

উদাহরণ—

```bash
cd ~
```

অথবা শুধু—

```bash
cd
```

---

# 23. Root Directory ও Root User আলাদা

অনেক Beginner Root Directory এবং Root User গুলিয়ে ফেলে।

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

---

# 24. Command কোথা থেকে আসে?

Command বিভিন্ন ধরনের হতে পারে—

1. Shell Builtin
2. External Binary
3. Alias
4. Function
5. Script

---

# 25. Shell Builtin কী?

Shell-এর ভেতরে থাকা Command।

উদাহরণ—

```bash
cd
echo
history
pwd
type
```

`cd` সাধারণ External Program নয়; এটি Shell Builtin।

---

# 26. External Command

File System-এ Binary বা Script হিসেবে থাকে।

উদাহরণ—

```bash
/bin/ls
/usr/bin/date
/usr/bin/whoami
```

---

# 27. Command Type দেখুন

```bash
type cd
```

Output—

```text
cd is a shell builtin
```

আরেকটি—

```bash
type ls
```

Output Alias বা Binary দেখাতে পারে।

---

# 28. Command Path দেখুন

```bash
which ls
```

উদাহরণ—

```text
/usr/bin/ls
```

আরেকটি Tool—

```bash
command -v ls
```

`command -v` Script-এর জন্য বেশি নির্ভরযোগ্য।

---

# 29. PATH Variable

Shell Command চালানোর সময় নির্দিষ্ট Directory-তে Program খোঁজে।

এই Directory List `PATH` Variable-এ থাকে।

```bash
echo $PATH
```

উদাহরণ—

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

---

# 30. PATH কীভাবে কাজ করে?

আপনি লিখলেন—

```bash
ls
```

Shell `PATH`-এর Directory-গুলোতে `ls` খোঁজে।

যদি পায়—

```text
/usr/bin/ls
```

তাহলে Program চালায়।

না পেলে—

```text
command not found
```

দেখায়।

---

# 31. Absolute Path দিয়ে Command চালানো

```bash
/usr/bin/ls
```

এখানে Full Path দেওয়া হয়েছে।

এটি Absolute Path।

---

# 32. Current Directory থেকে Script চালানো

ধরুন Current Directory-তে `hello.sh` আছে।

সাধারণত চালাতে হবে—

```bash
./hello.sh
```

`./` বর্তমান Directory বোঝায়।

---

# 33. কেন শুধু `hello.sh` কাজ নাও করতে পারে?

কারণ Current Directory সাধারণত `PATH`-এ থাকে না।

Security-এর জন্য এটি ভালো।

অজানা Directory-এর Malicious Script ভুল করে Execute হওয়ার ঝুঁকি কমে।

---

# 34. Command Execution Flow

User Command দিলে সাধারণত—

1. Shell Input পড়ে
2. Alias Check করে
3. Function Check করে
4. Builtin Check করে
5. PATH Search করে
6. Program Execute করে
7. Output দেখায়
8. Exit Status Return করে

---

# 35. Exit Status কী?

প্রতিটি Command শেষ হলে একটি Exit Status Return করে।

সাধারণত—

- `0` = Success
- Non-zero = Error

শেষ Command-এর Exit Status—

```bash
echo $?
```

উদাহরণ—

```bash
ls
echo $?
```

Success হলে—

```text
0
```

---

# 36. Command History

Shell পূর্বে চালানো Command সংরক্ষণ করে।

History দেখুন—

```bash
history
```

---

# 37. Previous Command চালানো

Up Arrow Key চাপুন।

আগের Command একে একে দেখা যাবে।

Down Arrow দিয়ে পরের দিকে যাওয়া যায়।

---

# 38. History থেকে নির্দিষ্ট Command

```bash
!25
```

History Number 25-এর Command চালাবে।

> চালানোর আগে Command দেখে নিশ্চিত হওয়া জরুরি।

---

# 39. Last Command পুনরায় চালানো

```bash
!!
```

সর্বশেষ Command আবার চালায়।

## সতর্কতা

Last Command Dangerous হলে `!!` ব্যবহার ঝুঁকিপূর্ণ।

---

# 40. Previous Command-এ sudo যোগ

অনেক সময় User লিখে—

```bash
apt update
```

Permission Error এলে—

```bash
sudo !!
```

চালানো হয়।

এটি Previous Command-কে sudo দিয়ে চালায়।

চালানোর আগে Previous Command নিশ্চিত করুন।

---

# 41. History Search

`Ctrl + R` চাপুন।

তারপর Command-এর অংশ লিখুন।

উদাহরণ—

```text
apt
```

Matching History দেখাবে।

`Enter` দিলে Execute হবে।

`Ctrl + C` দিলে Search Cancel।

---

# 42. History File

Bash History সাধারণত—

```text
~/.bash_history
```

File-এ রাখা হয়।

দেখুন—

```bash
tail ~/.bash_history
```

---

# 43. Sensitive Data History-তে লেখা উচিত নয়

Command Line-এ সরাসরি Password বা Token লিখলে History-তে Save হতে পারে।

খারাপ উদাহরণ—

```bash
some-command --password MySecretPassword
```

সম্ভব হলে—

- Interactive Prompt
- Environment Variable-এর নিরাপদ ব্যবহার
- Secret Manager
- Protected Configuration File

ব্যবহার করুন।

---

# 44. History Clear

Current Session History Clear—

```bash
history -c
```

তবে এটি সব Security Problem সমাধান করে না।

Audit Log, Process List বা Shell History File-এ Data থাকতে পারে।

সঠিক পদ্ধতি হলো Secret Command Line-এ না লেখা।

---

# 45. Tab Completion

Tab Completion Command, File ও Directory Name স্বয়ংক্রিয়ভাবে Complete করতে সাহায্য করে।

উদাহরণ—

```bash
cd Doc
```

তারপর `Tab` চাপলে—

```text
Documents/
```

হতে পারে।

---

# 46. Double Tab

একাধিক Match থাকলে দুইবার `Tab` চাপলে সম্ভাব্য Option দেখায়।

উদাহরণ—

```bash
cd D
```

দুইবার Tab দিলে—

```text
Desktop/ Documents/ Downloads/
```

দেখাতে পারে।

---

# 47. Tab Completion-এর সুবিধা

- Typing কম
- Spelling Error কম
- Long File Name সহজ
- Command দ্রুত
- Path চিনতে সাহায্য করে

---

# 48. Space থাকা File Name

File Name-এ Space থাকলে Escape বা Quote ব্যবহার করতে হয়।

উদাহরণ File—

```text
my notes.txt
```

Quote দিয়ে—

```bash
cat "my notes.txt"
```

Escape দিয়ে—

```bash
cat my\ notes.txt
```

---

# 49. Single Quote ও Double Quote

## Single Quote

```bash
echo '$HOME'
```

Output—

```text
$HOME
```

Variable Expand হয় না।

## Double Quote

```bash
echo "$HOME"
```

Output—

```text
/home/boni
```

Variable Expand হয়।

---

# 50. Command Separator

এক লাইনে একাধিক Command—

```bash
date; whoami; pwd
```

প্রতিটি Command ধারাবাহিকভাবে চলবে।

---

# 51. `&&` Operator

প্রথম Command Success হলে পরের Command চলবে।

```bash
mkdir test && cd test
```

`mkdir test` সফল হলে `cd test` চলবে।

---

# 52. `||` Operator

প্রথম Command Fail হলে পরের Command চলবে।

```bash
cd project || echo "Directory not found"
```

---

# 53. Command Grouping

```bash
{ date; whoami; pwd; }
```

Brace ব্যবহারে Syntax-এর Space ও Semicolon গুরুত্বপূর্ণ।

আরেকটি—

```bash
(date; whoami; pwd)
```

Parentheses Subshell-এ Command চালায়।

---

# 54. Basic Keyboard Shortcuts

| Shortcut | কাজ |
|---|---|
| `Ctrl + C` | Running Command বন্ধ |
| `Ctrl + D` | End of Input বা Shell Exit |
| `Ctrl + L` | Screen Clear |
| `Ctrl + A` | Line-এর শুরুতে |
| `Ctrl + E` | Line-এর শেষে |
| `Ctrl + U` | Cursor-এর আগে Line মুছে |
| `Ctrl + K` | Cursor-এর পরে Line মুছে |
| `Ctrl + W` | Previous Word মুছে |
| `Ctrl + R` | History Search |
| `Alt + B` | এক Word পিছনে |
| `Alt + F` | এক Word সামনে |
| `Tab` | Auto Completion |
| `Up Arrow` | Previous Command |
| `Down Arrow` | Next Command |

---

# 55. `Ctrl + C`

Running Command Interrupt করে।

উদাহরণ—

```bash
ping google.com
```

বন্ধ করতে—

```text
Ctrl + C
```

---

# 56. `Ctrl + D`

Input শেষ বোঝায়।

Shell Prompt-এ চাপলে Login Shell বা Terminal Session Exit হতে পারে।

Equivalent Command—

```bash
exit
```

---

# 57. `Ctrl + L`

Terminal Screen Clear করে।

Equivalent—

```bash
clear
```

---

# 58. Terminal Text Copy ও Paste

অনেক Terminal-এ—

```text
Ctrl + Shift + C
Ctrl + Shift + V
```

ব্যবহার হয়।

কারণ `Ctrl + C` Running Process Interrupt করে।

---

# 59. Help System কেন গুরুত্বপূর্ণ?

Linux-এ হাজার হাজার Command আছে।

সব Command মুখস্থ করার প্রয়োজন নেই।

জানতে হবে—

- Help কোথায় পাবেন
- Syntax কীভাবে পড়বেন
- Option কীভাবে খুঁজবেন
- Example কীভাবে বুঝবেন

---

# 60. `--help`

অনেক Command Short Help দেয়।

```bash
ls --help
```

এতে—

- Usage
- Option
- Description

দেখায়।

---

# 61. `man` Command

`man`-এর পূর্ণরূপ—

> Manual

Command Manual দেখায়।

```bash
man ls
```

---

# 62. Manual Navigation

`man` Page-এর মধ্যে—

| Key | কাজ |
|---|---|
| `Space` | এক Page নিচে |
| `b` | এক Page উপরে |
| `/word` | Search |
| `n` | Next Match |
| `q` | Quit |
| `g` | শুরুতে |
| `G` | শেষে |

---

# 63. Manual Section

Linux Manual বিভিন্ন Section-এ ভাগ করা।

| Section | বিষয় |
|---:|---|
| 1 | User Commands |
| 2 | System Calls |
| 3 | Library Functions |
| 4 | Device Files |
| 5 | Configuration Files |
| 6 | Games |
| 7 | Miscellaneous |
| 8 | System Administration Commands |

উদাহরণ—

```bash
man 5 passwd
```

এটি `/etc/passwd` File Format-এর Manual দেখাতে পারে।

---

# 64. `whatis`

Command-এর Short Description—

```bash
whatis ls
```

উদাহরণ—

```text
ls (1) - list directory contents
```

---

# 65. `apropos`

Keyword দিয়ে Manual Search—

```bash
apropos password
```

---

# 66. `help` Command

Shell Builtin-এর Help—

```bash
help cd
```

কারণ `cd` Shell Builtin।

আরেকটি—

```bash
help history
```

---

# 67. `info` Command

কিছু GNU Tool-এর বিস্তারিত Documentation—

```bash
info coreutils
```

অথবা—

```bash
info ls
```

---

# 68. Command Syntax পড়ার নিয়ম

উদাহরণ—

```text
command [OPTION]... FILE...
```

অর্থ—

- `[ ]` = Optional
- `...` = একাধিক দেওয়া যায়
- Capital Word = Placeholder

`FILE` শব্দটি সরাসরি লিখতে হয় না; File Name দিতে হয়।

---

# 69. Basic Information Commands

## Current User

```bash
whoami
```

## Logged-in Users

```bash
who
```

## Detailed Logged-in Activity

```bash
w
```

## Current Date

```bash
date
```

## Calendar

```bash
cal
```

## Hostname

```bash
hostname
```

## Kernel

```bash
uname -a
```

---

# 70. `echo` Command

Text বা Variable Output দেখায়।

```bash
echo "Hello Linux"
```

Variable—

```bash
echo "$HOME"
```

---

# 71. `printf` Command

Formatted Output দেয়।

```bash
printf "User: %s\n" "$USER"
```

Script-এ `printf` অনেক সময় `echo`-এর চেয়ে Predictable।

---

# 72. `clear` Command

Terminal Screen পরিষ্কার করে।

```bash
clear
```

এটি History Delete করে না।

---

# 73. `reset` Command

Terminal Display অস্বাভাবিক হলে—

```bash
reset
```

ব্যবহার করা যায়।

---

# 74. `sleep` Command

নির্দিষ্ট সময় অপেক্ষা করে।

```bash
sleep 5
```

৫ সেকেন্ড অপেক্ষা করবে।

---

# 75. `uptime`

System কতক্ষণ চালু আছে এবং Load দেখায়।

```bash
uptime
```

---

# 76. `tty`

Current Terminal Device দেখায়।

```bash
tty
```

উদাহরণ—

```text
/dev/pts/0
```

---

# 77. `users`

বর্তমানে Login করা User Name দেখায়।

```bash
users
```

---

# 78. `last`

সাম্প্রতিক Login History—

```bash
last
```

Security Review-এর জন্য গুরুত্বপূর্ণ।

---

# 79. `command not found`

উদাহরণ—

```text
bash: treee: command not found
```

সম্ভাব্য কারণ—

- Typo
- Package Install নেই
- PATH-এ নেই
- Wrong Command Name
- Case ভুল

## Troubleshooting

```bash
type tree
command -v tree
```

Package Search করুন।

---

# 80. `No such file or directory`

উদাহরণ—

```text
cat: notes.txt: No such file or directory
```

সম্ভাব্য কারণ—

- File নেই
- Wrong Directory
- Case mismatch
- Path ভুল
- Broken Symlink

## Check

```bash
pwd
ls -la
```

---

# 81. `Permission denied`

উদাহরণ—

```text
bash: ./script.sh: Permission denied
```

সম্ভাব্য কারণ—

- Execute Permission নেই
- Directory Access নেই
- File Ownership
- Mount Option
- Security Policy

## Check

```bash
ls -l script.sh
```

Execute Permission প্রয়োজন হলে—

```bash
chmod +x script.sh
```

অযথা `sudo` ব্যবহার করবেন না।

---

# 82. `Is a directory`

উদাহরণ—

```text
cat: Documents: Is a directory
```

কারণ `cat` File পড়ার Command, Directory নয়।

Directory Content—

```bash
ls Documents
```

---

# 83. `Not a directory`

Path-এর কোনো অংশ Directory না হলে এই Error দেখা যায়।

Check—

```bash
file path-name
ls -ld path-name
```

---

# 84. `sudo: command not found`

সম্ভাব্য কারণ—

- Minimal Distribution
- sudo Install নেই
- Root-only Environment
- PATH Problem

Debian Minimal-এ Root হিসেবে—

```bash
apt install sudo
```

তবে User-কে sudo Group-এ যোগ করার কাজ System Administrator-এর নীতিমালা অনুযায়ী করতে হবে।

---

# 85. Root Access

Administrative কাজের জন্য—

```bash
sudo command
```

উদাহরণ—

```bash
sudo apt update
```

---

# 86. `sudo` কী?

`sudo` অনুমোদিত User-কে Temporary Elevated Privilege দিয়ে Command চালাতে দেয়।

`sudo`-এর পূর্ণরূপ সাধারণভাবে—

> Superuser Do

তবে Modern Explanation-এ Substitute User Do-ও বলা হয়।

---

# 87. `su` Command

অন্য User-এ Switch—

```bash
su - username
```

Root Shell—

```bash
su -
```

Root Password প্রয়োজন হতে পারে।

Ubuntu-তে Root Account Locked থাকায় `sudo -i` বেশি ব্যবহৃত হয়।

---

# 88. `sudo -i`

Root Login Shell—

```bash
sudo -i
```

Prompt `#` হবে।

কাজ শেষে—

```bash
exit
```

---

# 89. Least Privilege

যতটুকু Privilege প্রয়োজন, ততটুকুই ব্যবহার করা উচিত।

ভালো উদাহরণ—

```bash
sudo apt install tree
```

খারাপ অভ্যাস—

```bash
sudo -i
```

তারপর দীর্ঘ সময় সব কাজ Root হিসেবে করা।

---

# 90. Command Copy-Paste Security

Internet থেকে Command Copy করার আগে—

1. Command পড়ুন
2. প্রতিটি Option বুঝুন
3. URL যাচাই করুন
4. `sudo` আছে কি না দেখুন
5. Delete বা Pipe to Shell আছে কি না দেখুন
6. Test VM-এ চালান
7. Backup নিন

---

# 91. Dangerous Pattern

নিচের Pattern না বুঝে চালাবেন না—

```bash
curl some-url | bash
```

কারণ Download করা Script সরাসরি Execute হয়।

Safe Approach—

```bash
curl -O some-url/script.sh
less script.sh
bash script.sh
```

তবুও Source Verify করতে হবে।

---

# 92. `rm -rf` সতর্কতা

```bash
rm -rf
```

Recursive ও Force Delete করতে পারে।

ভুল Path দিলে বড় Data Loss হতে পারে।

Beginner হিসেবে Delete-এর আগে—

```bash
pwd
ls
```

দেখুন।

---

# 93. Wildcard সতর্কতা

```bash
rm *
```

Current Directory-এর অনেক File Delete করতে পারে।

Command চালানোর আগে Match Preview—

```bash
printf '%s\n' *
```

---

# 94. Comment

Shell-এ `#` দিয়ে Comment শুরু হয়।

```bash
# This is a comment
echo "Hello"
```

তবে Prompt-এর `#` Root বোঝাতে পারে।

Context গুরুত্বপূর্ণ।

---

# 95. Multiline Command

Line শেষে Backslash—

```bash
echo "This is a long \
command"
```

Command পরের Line-এ চলবে।

---

# 96. Command Cancel

অসম্পূর্ণ Quote বা Command Prompt আটকে গেলে—

```text
Ctrl + C
```

দিয়ে Cancel করুন।

উদাহরণ—

```bash
echo "hello
```

Shell Secondary Prompt দেখাতে পারে।

---

# 97. Secondary Prompt

অসম্পূর্ণ Command হলে Prompt—

```text
>
```

দেখাতে পারে।

এটি Root Prompt নয়।

Command Complete করুন বা `Ctrl + C` দিন।

---

# 98. Shell Configuration File

Bash User Configuration সাধারণত—

```text
~/.bashrc
```

Login Shell Configuration—

```text
~/.profile
~/.bash_profile
```

Distribution অনুযায়ী Behaviour ভিন্ন হতে পারে।

---

# 99. `.bashrc` Reload

পরিবর্তনের পর—

```bash
source ~/.bashrc
```

অথবা—

```bash
. ~/.bashrc
```

---

# 100. Alias কী?

Alias দীর্ঘ Command-এর Short Name।

উদাহরণ—

```bash
alias ll='ls -lah'
```

এখন—

```bash
ll
```

চালালে `ls -lah` চলবে।

---

# 101. Alias দেখুন

```bash
alias
```

নির্দিষ্ট Alias—

```bash
alias ll
```

---

# 102. Alias Remove

Current Session থেকে—

```bash
unalias ll
```

Permanent Alias `.bashrc` থেকে Remove করতে হবে।

---

# 103. Alias Security

Dangerous Command Hide করা Alias ঝুঁকিপূর্ণ।

খারাপ উদাহরণ—

```bash
alias cleanup='rm -rf *'
```

Alias Name দেখে আসল Command বোঝা উচিত।

---

# 104. Environment Variable-এর Basic ধারণা

Variable Name-এর আগে `$` দিয়ে Value দেখা হয়।

```bash
echo "$USER"
echo "$HOME"
echo "$SHELL"
echo "$PATH"
```

---

# 105. Current Session Variable

```bash
name="Boni"
echo "$name"
```

Space ছাড়া Assignment করতে হবে।

ভুল—

```bash
name = "Boni"
```

সঠিক—

```bash
name="Boni"
```

---

# 106. Command Substitution

এক Command-এর Output অন্য জায়গায় ব্যবহার—

```bash
echo "Today is $(date)"
```

আরেকটি—

```bash
current_user=$(whoami)
echo "$current_user"
```

---

# 107. Quoting Best Practice

Variable ব্যবহার করলে Double Quote করা ভালো।

```bash
echo "$HOME"
```

File Name Variable—

```bash
file="my notes.txt"
cat "$file"
```

Quote না দিলে Space-এর কারণে সমস্যা হতে পারে।

---

# 108. Basic Command Practice Set

```bash
whoami
id
hostname
date
cal
uname -a
uptime
pwd
echo "$HOME"
echo "$SHELL"
history
type cd
type ls
command -v ls
```

---

# 109. Command Documentation Practice

```bash
ls --help
man ls
whatis ls
apropos directory
help cd
```

---

# 110. Terminal Session Record

`script` Command Terminal Session Record করতে পারে।

Start—

```bash
script terminal-session.txt
```

তারপর Command চালান।

শেষ—

```bash
exit
```

## সতর্কতা

Password, Token বা Sensitive Output Record হতে পারে।

---

# 111. Shell Session Exit

```bash
exit
```

অথবা—

```text
Ctrl + D
```

SSH Session-এ এটি Remote Connection বন্ধ করে।

---

# 112. Remote Shell পরিচিতি

SSH ব্যবহার করে Remote Linux Server-এর Shell পাওয়া যায়।

```bash
ssh username@server-ip
```

Remote Prompt দেখে Hostname নিশ্চিত করুন।

ভুল Server-এ Command চালানো বড় Risk।

---

# 113. Local ও Remote Prompt আলাদা করা

Local—

```text
boni@laptop:~$
```

Remote—

```text
boni@web-server-01:~$
```

Hostname Prompt-এ দেখে কাজ করুন।

Production Server-এ Command-এর আগে—

```bash
hostname
whoami
pwd
```

দেখা ভালো অভ্যাস।

---

# 114. Production Safety Check

Command চালানোর আগে তিনটি প্রশ্ন—

1. আমি কোন Server-এ আছি?
2. আমি কোন User?
3. আমি কোন Directory-তে আছি?

Command—

```bash
hostname
whoami
pwd
```

---

# 115. Terminal ব্যবহার শেখার পদ্ধতি

প্রতিদিন—

- ৫টি Command
- ৫টি Option
- ১টি Help Page
- ১টি Error
- ১টি ছোট Practice

করুন।

Learning Flow—

```text
Read → Type → Observe → Break Safely → Fix → Note
```

---

# 116. Practical Lab 01: Terminal পরিচিতি

## Tasks

1. Terminal খুলুন
2. Current User দেখুন
3. Hostname দেখুন
4. Date দেখুন
5. Current Directory দেখুন
6. Shell দেখুন

Commands—

```bash
whoami
hostname
date
pwd
echo "$SHELL"
```

---

# 117. Practical Lab 02: Command Structure

নিচের Command বিশ্লেষণ করুন—

```bash
ls -lah /home
```

লিখুন—

- Command:
- Options:
- Argument:
- Expected Output:

---

# 118. Practical Lab 03: History

Commands—

```bash
date
whoami
pwd
hostname
history
```

তারপর—

- Up Arrow ব্যবহার করুন
- `Ctrl + R` দিয়ে `host` Search করুন
- History Number দেখে একটি Safe Command চালান

---

# 119. Practical Lab 04: Tab Completion

Home Directory-তে—

```bash
mkdir -p Documents/Linux-Basic
```

তারপর—

```bash
cd Doc
```

`Tab` চাপুন।

পরবর্তী অংশও Tab দিয়ে Complete করুন।

---

# 120. Practical Lab 05: Help System

নিচের Help পড়ুন—

```bash
ls --help
man ls
help cd
whatis pwd
apropos user
```

প্রতিটি Tool কী ধরনের তথ্য দেয় তা লিখুন।

---

# 121. Practical Lab 06: Command Type

```bash
type cd
type echo
type ls
command -v ls
which ls
```

Builtin, Alias ও External Command চিহ্নিত করুন।

---

# 122. Practical Lab 07: Exit Status

```bash
ls
echo $?
```

তারপর একটি ভুল Path—

```bash
ls /directory-that-does-not-exist
echo $?
```

Success ও Failure Exit Code তুলনা করুন।

---

# 123. Practical Lab 08: Safe Root Practice

```bash
whoami
sudo whoami
whoami
```

Output Compare করুন।

দেখুন, `sudo whoami` Root দেখালেও Current Shell User পরিবর্তন হয়নি।

---

# 124. Practical Lab 09: Alias

Current Session Alias—

```bash
alias ll='ls -lah'
ll
```

তারপর—

```bash
unalias ll
```

---

# 125. Practical Lab 10: Session Documentation

```bash
script module05-session.txt
whoami
hostname
date
pwd
exit
```

তারপর File দেখুন—

```bash
cat module05-session.txt
```

Sensitive Information আছে কি না Review করুন।

---

# 126. Common Beginner Mistakes

## Mistake 01: Prompt Copy করা

Documentation থেকে—

```text
$ ls
```

Copy করে `$ ls` চালানো।

সঠিক—

```bash
ls
```

## Mistake 02: Case ভুল

```bash
LS
```

এর পরিবর্তে—

```bash
ls
```

## Mistake 03: Space থাকা File Name Quote না করা

ভুল—

```bash
cat my notes.txt
```

সঠিক—

```bash
cat "my notes.txt"
```

## Mistake 04: Error না পড়ে sudo ব্যবহার

Permission Error দেখলেই `sudo` নয়।

প্রথমে Error-এর কারণ বুঝুন।

## Mistake 05: Internet Command অন্ধভাবে চালানো

Copy-Paste-এর আগে Review করুন।

---

# 127. Troubleshooting Flow

Command কাজ না করলে—

```text
Read Error
   ↓
Check Command Spelling
   ↓
Check Current User
   ↓
Check Current Directory
   ↓
Check File/Command Exists
   ↓
Check Permission
   ↓
Read Help/Manual
   ↓
Retry Safely
```

---

# 128. Important Terms

| Term | অর্থ |
|---|---|
| Terminal | Command লেখার Interface |
| Shell | Command Interpreter |
| Bash | Popular Linux Shell |
| Prompt | Command লেখার আগে দেখানো Text |
| Command | System Instruction |
| Option | Command Behaviour পরিবর্তন করে |
| Argument | Command-এর Target বা Value |
| Builtin | Shell-এর ভেতরের Command |
| Binary | Executable Program File |
| PATH | Command Search Directory List |
| History | পূর্বের Command List |
| Tab Completion | Command/Path Auto Complete |
| Exit Status | Command Success/Failure Code |
| Alias | Command-এর Short Name |
| Variable | Value সংরক্ষণের Name |
| Root | সর্বোচ্চ Privileged User |
| sudo | Elevated Privilege-এ Command Run |
| man | Manual Page |
| TTY | Text Console |
| SSH | Remote Shell Protocol |

---

# 129. Module Summary

এই মডিউলে আমরা শিখেছি—

- Terminal হলো Command লেখার Interface
- Shell Command বুঝে Execute করে
- Bash জনপ্রিয় Linux Shell
- Command Structure হলো `command option argument`
- Linux Case-sensitive
- `$` Normal User এবং `#` Root User বোঝায়
- Shell Builtin ও External Command আলাদা
- PATH Command খোঁজার Directory List
- Command History পূর্বের Command সংরক্ষণ করে
- `Ctrl + R` দিয়ে History Search করা যায়
- Tab Completion Typing Error কমায়
- `man`, `help`, `--help`, `whatis`, `apropos` Documentation দেয়
- Exit Status `0` হলে সাধারণত Success
- `sudo` সতর্কভাবে ব্যবহার করতে হয়
- Internet থেকে Command Copy করার আগে Review করা জরুরি
- Production Command-এর আগে Hostname, User ও Directory যাচাই করা ভালো

---

# 130. Multiple Choice Questions

## MCQ 01

Shell-এর প্রধান কাজ কী?

A. Monitor Display করা  
B. Command Interpret ও Execute করা  
C. Disk Format করা  
D. শুধু File Copy করা  

**সঠিক উত্তর:** B. Command Interpret ও Execute করা

---

## MCQ 02

Bash-এর পূর্ণরূপ কী?

A. Basic Administration Shell  
B. Bourne Again Shell  
C. Binary Application System Host  
D. Boot and System Handler  

**সঠিক উত্তর:** B. Bourne Again Shell

---

## MCQ 03

নিচের Command-এ Argument কোনটি?

```bash
ls -l /home
```

A. `ls`  
B. `-l`  
C. `/home`  
D. সবগুলো Option  

**সঠিক উত্তর:** C. `/home`

---

## MCQ 04

Normal User Prompt সাধারণত কোন Symbol ব্যবহার করে?

A. `#`  
B. `$`  
C. `%`  
D. `@`  

**সঠিক উত্তর:** B. `$`

---

## MCQ 05

Current Working Directory দেখার Command কোনটি?

A. `whoami`  
B. `pwd`  
C. `hostname`  
D. `history`  

**সঠিক উত্তর:** B. `pwd`

---

## MCQ 06

Command History Search করার Shortcut কোনটি?

A. `Ctrl + R`  
B. `Ctrl + S`  
C. `Ctrl + P`  
D. `Alt + F4`  

**সঠিক উত্তর:** A. `Ctrl + R`

---

## MCQ 07

Shell Builtin-এর Help দেখতে কোন Command ব্যবহার করা হয়?

A. `help`  
B. `mkdir`  
C. `touch`  
D. `uname`  

**সঠিক উত্তর:** A. `help`

---

## MCQ 08

Success Command-এর Exit Status সাধারণত কত?

A. 1  
B. 2  
C. 0  
D. 255  

**সঠিক উত্তর:** C. 0

---

## MCQ 09

Current Directory-এর Script চালাতে সাধারণত কী ব্যবহার করা হয়?

A. `../script.sh`  
B. `./script.sh`  
C. `/script.sh/`  
D. `#script.sh`  

**সঠিক উত্তর:** B. `./script.sh`

---

## MCQ 10

Root Privilege-এ একটি Command চালানোর জন্য কোন Tool ব্যবহৃত হয়?

A. `sudo`  
B. `pwd`  
C. `echo`  
D. `history`  

**সঠিক উত্তর:** A. `sudo`

---

# 131. Interview Questions and Answers

## Interview Question 01: Terminal এবং Shell-এর পার্থক্য কী?

**উত্তর:**  
Terminal হলো Command Input ও Output দেখার Interface বা Application। Shell হলো Command Interpreter, যা User-এর Command পড়ে, বিশ্লেষণ করে এবং Execute করে। GNOME Terminal একটি Terminal, Bash একটি Shell।

---

## Interview Question 02: Bash কী?

**উত্তর:**  
Bash বা Bourne Again Shell হলো Linux-এর একটি জনপ্রিয় Command Shell। এটি Command Execution, History, Tab Completion, Variable, Scripting, Pipe ও Redirection Support করে।

---

## Interview Question 03: Command, Option ও Argument কী?

**উত্তর:**  
Command System-কে কাজের নির্দেশ দেয়। Option Command-এর Behaviour পরিবর্তন করে। Argument কোন File, Directory, User বা Value-এর ওপর Command কাজ করবে তা নির্ধারণ করে। যেমন `ls -l /home`-এ `ls` Command, `-l` Option এবং `/home` Argument।

---

## Interview Question 04: PATH Variable কী?

**উত্তর:**  
PATH হলো Colon-separated Directory List, যেখানে Shell Executable Command খোঁজে। User শুধু `ls` লিখলে Shell PATH Directory-গুলো Search করে `ls` Binary খুঁজে Execute করে।

---

## Interview Question 05: Shell Builtin ও External Command-এর পার্থক্য কী?

**উত্তর:**  
Shell Builtin Shell-এর ভেতরে Implement করা থাকে, যেমন `cd` ও `history`। External Command File System-এ Binary বা Script হিসেবে থাকে, যেমন `/usr/bin/ls`।

---

## Interview Question 06: Exit Status কী?

**উত্তর:**  
Command শেষ হওয়ার পর Success বা Failure বোঝাতে একটি Numeric Code Return করে, যাকে Exit Status বলে। সাধারণত `0` Success এবং Non-zero Error বোঝায়। শেষ Exit Status `echo $?` দিয়ে দেখা যায়।

---

## Interview Question 07: `sudo` এবং `su`-এর পার্থক্য কী?

**উত্তর:**  
`sudo` নির্দিষ্ট Command অন্য User বা Root Privilege-এ চালায়। `su` অন্য User-এর Shell-এ Switch করে। Least Privilege বজায় রাখতে সাধারণত নির্দিষ্ট Administrative Command-এর জন্য `sudo` ব্যবহার করা ভালো।

---

## Interview Question 08: Tab Completion কেন গুরুত্বপূর্ণ?

**উত্তর:**  
Tab Completion Command, File ও Directory Name Auto-complete করে। এটি Typing কমায়, Spelling Error কমায় এবং Long Path দ্রুত লিখতে সাহায্য করে।

---

## Interview Question 09: `man`, `--help` ও `help`-এর পার্থক্য কী?

**উত্তর:**  
`--help` সাধারণত সংক্ষিপ্ত Usage ও Option দেখায়। `man` বিস্তারিত Manual Page দেখায়। `help` Bash-এর মতো Shell Builtin Command-এর Documentation দেখায়।

---

## Interview Question 10: Production Server-এ Command চালানোর আগে কী যাচাই করবেন?

**উত্তর:**  
Hostname, Current User এবং Current Directory যাচাই করব। প্রয়োজন হলে Command-এর Impact, Backup, Target File, Service ও Maintenance Window নিশ্চিত করব। Basic Check হিসেবে `hostname`, `whoami` ও `pwd` চালানো যায়।

---

# 132. Final Review Questions

1. Terminal কী?
2. Shell কী?
3. Bash-এর পূর্ণরূপ কী?
4. Command, Option ও Argument-এর পার্থক্য কী?
5. `$` ও `#` Prompt কী বোঝায়?
6. PATH Variable কী?
7. Command History কীভাবে Search করবেন?
8. Tab Completion কেন ব্যবহার করবেন?
9. Exit Status কী?
10. `sudo` ব্যবহারে কী সতর্কতা দরকার?

---

# ✅ Module Completion Checklist

- [ ] Terminal ও Shell-এর পার্থক্য বুঝি
- [ ] Bash-এর কাজ ব্যাখ্যা করতে পারি
- [ ] Command Structure বুঝি
- [ ] Option ও Argument চিনতে পারি
- [ ] Prompt পড়তে পারি
- [ ] Root ও Normal User আলাদা করতে পারি
- [ ] Current User, Hostname ও Directory দেখতে পারি
- [ ] Command Type ও Path দেখতে পারি
- [ ] History ব্যবহার করতে পারি
- [ ] `Ctrl + R` দিয়ে Search করতে পারি
- [ ] Tab Completion ব্যবহার করতে পারি
- [ ] Basic Keyboard Shortcut জানি
- [ ] `man`, `help` ও `--help` ব্যবহার করতে পারি
- [ ] Exit Status দেখতে পারি
- [ ] Alias-এর Basic ব্যবহার জানি
- [ ] Safe Command Practice বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 06: Linux File System

পরবর্তী মডিউলে আমরা শিখব—

- Linux File System Structure
- Root Directory `/`
- `/home`, `/root`, `/etc`, `/var`
- `/tmp`, `/usr`, `/bin`, `/sbin`
- `/boot`, `/dev`, `/proc`, `/sys`
- Absolute Path ও Relative Path
- Hidden File
- File Type
- Mount Point
- “Everything is a File” ধারণা

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../04_module/04_module.md) | [Next Module ⏩](../06_module/06_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../04_module/04_module.md) | [Next Module ⏩](../06_module/06_module.md)

</div>
