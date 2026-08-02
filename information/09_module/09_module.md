# Module 09: Viewing and Editing Files

<div align="center">

## 📝 Linux File Viewing and Editing

### `cat`, `tac`, `head`, `tail`, `less`, `more`, `nl`, `wc`, Nano, Vim ও Safe Configuration Editing

**Course:** Linux Basic  
**Module:** 09  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux System-এ Configuration, Log, Script, Note এবং Application Data সাধারণত Text File আকারে থাকে। তাই File Content দেখা, Search করা, Line Count করা এবং নিরাপদভাবে Edit করা Linux শেখার একটি গুরুত্বপূর্ণ অংশ।

এই মডিউলে আমরা শিখব—

- Text File কী
- File Content দেখার বিভিন্ন Command
- `cat`, `tac`, `head`, `tail`
- `less` ও `more`
- Line Number দেখানো
- Word ও Line Count
- Live Log Monitor
- Nano Editor
- Vim Editor-এর Basic
- File Backup নিয়ে Edit
- Configuration Change-এর আগে ও পরে Verification
- Common Editing Error
- Safe Production Editing Practice

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Text File Content দেখতে পারবেন
- ছোট ও বড় File-এর জন্য সঠিক Tool নির্বাচন করতে পারবেন
- `cat`, `head`, `tail`, `less` ও `more` ব্যবহার করতে পারবেন
- Live Log Monitor করতে পারবেন
- Line Number ও Word Count বের করতে পারবেন
- Nano Editor দিয়ে File তৈরি ও Edit করতে পারবেন
- Vim-এর Basic Mode বুঝতে পারবেন
- Configuration File নিরাপদভাবে Edit করতে পারবেন
- Backup ও Syntax Check-এর গুরুত্ব বুঝতে পারবেন
- Common File Editing Error Troubleshoot করতে পারবেন

---

# 1. Text File কী?

Text File হলো এমন File যার Content মানুষ পড়তে পারে।

উদাহরণ—

- Configuration File
- Log File
- Script
- Markdown File
- CSV File
- Source Code
- Note

উদাহরণ File—

```text
/etc/hosts
/etc/hostname
/var/log/auth.log
README.md
script.sh
```

---

# 2. Binary File কী?

Binary File মানুষের পড়ার জন্য সরাসরি তৈরি নয়।

উদাহরণ—

- Executable Program
- Image
- Video
- Compiled Library
- Archive

Binary File `cat` দিয়ে দেখলে Terminal-এর Output অস্বাভাবিক হতে পারে।

File Type দেখুন—

```bash
file filename
```

---

# 3. File দেখার আগে কী Check করবেন?

```bash
pwd
ls -lah
file filename
```

এর মাধ্যমে—

- Current Directory
- File Exist করে কি না
- File Size
- File Type

জানা যায়।

---

# 4. `cat` Command

`cat`-এর পূর্ণরূপ—

> Concatenate

ছোট Text File-এর Content দেখাতে ব্যবহৃত হয়।

```bash
cat notes.txt
```

---

# 5. একাধিক File একসঙ্গে দেখা

```bash
cat file1.txt file2.txt
```

দুই File-এর Content ধারাবাহিকভাবে দেখাবে।

---

# 6. File Combine করা

```bash
cat file1.txt file2.txt > combined.txt
```

এতে দুই File-এর Content `combined.txt`-এ লেখা হবে।

> `>` Existing File Overwrite করতে পারে।

---

# 7. Append করা

```bash
cat file2.txt >> file1.txt
```

`file2.txt`-এর Content `file1.txt`-এর শেষে যোগ হবে।

---

# 8. `cat -n`

Line Numberসহ Content দেখায়।

```bash
cat -n notes.txt
```

---

# 9. `cat -b`

শুধু Non-empty Line Number করে।

```bash
cat -b notes.txt
```

---

# 10. `cat -A`

Hidden Character বা Line Ending দেখতে সাহায্য করে।

```bash
cat -A notes.txt
```

এতে Tab, End-of-line এবং Non-printing Character বোঝা যায়।

---

# 11. `cat` কখন ব্যবহার করবেন?

ভালো ব্যবহার—

- ছোট File
- দ্রুত Content দেখা
- File Combine
- Simple Redirect
- Script Output

বড় File-এর জন্য `less` ভালো।

---

# 12. `tac` Command

`tac` File-এর Line Reverse Order-এ দেখায়।

```bash
tac notes.txt
```

শেষ Line আগে দেখাবে।

---

# 13. `tac` কোথায় কাজে লাগে?

- Log-এর শেষ Event আগে দেখতে
- Reverse Order Review
- Bottom-to-top Analysis

তবে বড় Log-এর জন্য `tail` বেশি কার্যকর।

---

# 14. `head` Command

File-এর প্রথম অংশ দেখায়।

Default—

```bash
head notes.txt
```

সাধারণত প্রথম ১০ Line দেখায়।

---

# 15. নির্দিষ্ট Line দেখুন

```bash
head -n 5 notes.txt
```

প্রথম ৫ Line।

Short Form—

```bash
head -5 notes.txt
```

---

# 16. প্রথম Byte দেখুন

```bash
head -c 100 notes.txt
```

প্রথম ১০০ Byte দেখাবে।

---

# 17. একাধিক File-এর Head

```bash
head file1.txt file2.txt
```

প্রতিটি File-এর Headerসহ Output দেখাবে।

---

# 18. `tail` Command

File-এর শেষ অংশ দেখায়।

```bash
tail notes.txt
```

সাধারণত শেষ ১০ Line দেখায়।

---

# 19. নির্দিষ্ট শেষ Line

```bash
tail -n 20 notes.txt
```

শেষ ২০ Line দেখাবে।

---

# 20. নির্দিষ্ট Line থেকে শুরু

```bash
tail -n +5 notes.txt
```

৫ নম্বর Line থেকে শেষ পর্যন্ত দেখাবে।

---

# 21. Live Log Monitoring

```bash
tail -f /var/log/syslog
```

নতুন Line যোগ হলে Live দেখাবে।

বন্ধ করতে—

```text
Ctrl + C
```

---

# 22. `tail -F`

```bash
tail -F application.log
```

Log Rotation-এর পর নতুন File Follow করার চেষ্টা করে।

Long-running Log Monitoring-এর জন্য `-F` অনেক সময় `-f`-এর চেয়ে ভালো।

---

# 23. একাধিক Log Follow

```bash
tail -f app.log error.log
```

দুই File Monitor করবে।

---

# 24. `less` Command

বড় File Page-by-page দেখার জন্য `less` খুব কার্যকর।

```bash
less large-file.log
```

---

# 25. `less` Navigation

| Key | কাজ |
|---|---|
| `Space` | এক Page নিচে |
| `b` | এক Page উপরে |
| `Enter` | এক Line নিচে |
| `g` | File-এর শুরু |
| `G` | File-এর শেষ |
| `/word` | Forward Search |
| `?word` | Backward Search |
| `n` | Next Match |
| `N` | Previous Match |
| `q` | Quit |

---

# 26. `less -N`

Line Number দেখায়।

```bash
less -N notes.txt
```

---

# 27. `less +F`

Live Follow Mode—

```bash
less +F application.log
```

Follow Mode থেকে বের হয়ে Search করতে—

```text
Ctrl + C
```

তারপর `/error` Search করা যায়।

---

# 28. `less` কেন বেশি কার্যকর?

- বড় File পুরো Memory-তে Load করে না
- Search করা যায়
- Backward/Forward Navigation
- Line Number
- Follow Mode
- Terminal Flood করে না

---

# 29. `more` Command

Page-by-page File View—

```bash
more notes.txt
```

`less`-এর তুলনায় Feature কম।

---

# 30. `less` ও `more` তুলনা

| বিষয় | `less` | `more` |
|---|---|---|
| Forward Navigation | হ্যাঁ | হ্যাঁ |
| Backward Navigation | হ্যাঁ | সীমিত |
| Search | উন্নত | সীমিত |
| Large File | ভালো | ব্যবহারযোগ্য |
| Follow Mode | আছে | সাধারণত নেই |
| Recommendation | বেশি উপযোগী | Legacy/simple use |

---

# 31. `nl` Command

Line Numberসহ File দেখায়।

```bash
nl notes.txt
```

---

# 32. Blank Line Number

```bash
nl -ba notes.txt
```

সব Line, Blank Line-সহ Number করে।

---

# 33. `cat -n` ও `nl` পার্থক্য

`cat -n` Basic Line Number দেখায়।

`nl` Formatting ও Numbering-এর বেশি Control দেয়।

---

# 34. `wc` Command

`wc`-এর পূর্ণরূপ—

> Word Count

Default Output—

```bash
wc notes.txt
```

সাধারণত দেখায়—

- Line
- Word
- Byte
- File Name

---

# 35. Line Count

```bash
wc -l notes.txt
```

---

# 36. Word Count

```bash
wc -w notes.txt
```

---

# 37. Byte Count

```bash
wc -c notes.txt
```

---

# 38. Character Count

```bash
wc -m notes.txt
```

Multibyte Character-এর ক্ষেত্রে `-m` ও `-c` ভিন্ন হতে পারে।

---

# 39. Longest Line

```bash
wc -L notes.txt
```

সবচেয়ে দীর্ঘ Line-এর Length দেখাতে পারে।

---

# 40. একাধিক File Count

```bash
wc -l *.txt
```

প্রতিটি File এবং Total Line Count দেখাবে।

---

# 41. `sed -n` দিয়ে নির্দিষ্ট Line Range

নির্দিষ্ট Line দেখার জন্য—

```bash
sed -n '10,20p' notes.txt
```

১০ থেকে ২০ Line।

`sed` বিস্তারিত পরে শেখানো হবে।

---

# 42. `awk` দিয়ে নির্দিষ্ট Line

```bash
awk 'NR>=10 && NR<=20' notes.txt
```

`awk`-ও পরে বিস্তারিত শেখানো হবে।

---

# 43. `grep` দিয়ে Content Search

```bash
grep "error" application.log
```

Case-insensitive—

```bash
grep -i "error" application.log
```

Line Numberসহ—

```bash
grep -n "error" application.log
```

`grep` বিস্তারিত পরবর্তী Text Processing Module-এ শেখানো হবে।

---

# 44. File Encoding

Text File বিভিন্ন Encoding-এ থাকতে পারে।

উদাহরণ—

- UTF-8
- ASCII
- UTF-16

Check—

```bash
file notes.txt
```

আরও বিস্তারিত—

```bash
file -i notes.txt
```

---

# 45. Line Ending

Linux সাধারণত LF Line Ending ব্যবহার করে।

Windows সাধারণত CRLF ব্যবহার করে।

CRLF থাকলে Script Error হতে পারে।

Check—

```bash
file script.sh
```

বা—

```bash
cat -A script.sh
```

---

# 46. CRLF সমস্যা

Error হতে পারে—

```text
/bin/bash^M: bad interpreter
```

Fix Tool—

```bash
dos2unix script.sh
```

Tool Install না থাকলে Package Manager দিয়ে Install করতে হতে পারে।

---

# 47. Nano Editor

Nano একটি Beginner-friendly Terminal Text Editor।

File খুলুন—

```bash
nano notes.txt
```

File না থাকলে Save করার সময় তৈরি হবে।

---

# 48. Nano Interface

Nano-এর নিচে Shortcut দেখা যায়।

`^` অর্থ `Ctrl`।

উদাহরণ—

```text
^O Write Out
^X Exit
```

---

# 49. Nano-তে Save

```text
Ctrl + O
```

তারপর File Name Confirm করতে—

```text
Enter
```

---

# 50. Nano থেকে Exit

```text
Ctrl + X
```

Unsaved Change থাকলে Save Prompt দেখাবে।

---

# 51. Nano Search

```text
Ctrl + W
```

Search Text লিখে Enter।

Next Match—

```text
Alt + W
```

---

# 52. Nano Replace

```text
Ctrl + \
```

Search Text ও Replacement Text দিতে হবে।

---

# 53. Nano Cut ও Paste

Current Line Cut—

```text
Ctrl + K
```

Paste—

```text
Ctrl + U
```

---

# 54. Nano Go to Line

```text
Ctrl + _
```

Line Number লিখুন।

---

# 55. Nano Help

```text
Ctrl + G
```

---

# 56. Nano Line Number

Command—

```bash
nano -l notes.txt
```

বা Nano-এর ভিতরে Version অনুযায়ী Toggle Shortcut থাকতে পারে।

---

# 57. Nano Backup

```bash
nano -B notes.txt
```

Save-এর সময় Backup File তৈরি করতে পারে।

---

# 58. Nano Soft Wrapping

Long Line Visual Wrap হতে পারে।

এটি Actual New Line নয়।

Configuration File Edit করার সময় Long Line ও Real Line Break-এর পার্থক্য বুঝতে হবে।

---

# 59. Vim Editor

Vim একটি Powerful Modal Text Editor।

```bash
vim notes.txt
```

Vim-এর প্রধান Mode—

1. Normal Mode
2. Insert Mode
3. Command-line Mode
4. Visual Mode

---

# 60. Vim Normal Mode

Vim খুললে সাধারণত Normal Mode-এ থাকে।

এখানে Navigation, Delete, Copy, Paste ও Command দেওয়া যায়।

---

# 61. Vim Insert Mode

Text লিখতে—

```text
i
```

চাপুন।

Insert Mode থেকে Normal Mode—

```text
Esc
```

---

# 62. Vim Save

Normal Mode-এ—

```text
:w
```

---

# 63. Vim Exit

Save ছাড়া Exit—

```text
:q
```

Change থাকলে কাজ নাও করতে পারে।

Save ও Exit—

```text
:wq
```

Short Form—

```text
ZZ
```

---

# 64. Force Exit

Save না করে Force Exit—

```text
:q!
```

সতর্কভাবে ব্যবহার করুন।

---

# 65. Vim Basic Navigation

| Key | কাজ |
|---|---|
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |
| `0` | Line Start |
| `$` | Line End |
| `gg` | File Start |
| `G` | File End |
| `w` | Next Word |
| `b` | Previous Word |

---

# 66. Vim Delete

Current Character—

```text
x
```

Current Line—

```text
dd
```

দুই Line—

```text
2dd
```

---

# 67. Vim Copy ও Paste

Current Line Copy—

```text
yy
```

Paste Below—

```text
p
```

Paste Above—

```text
P
```

---

# 68. Vim Undo ও Redo

Undo—

```text
u
```

Redo—

```text
Ctrl + R
```

---

# 69. Vim Search

Forward Search—

```text
/word
```

Next Match—

```text
n
```

Previous Match—

```text
N
```

---

# 70. Vim Replace

Current Line-এর প্রথম Match—

```text
:s/old/new/
```

Current Line-এর সব Match—

```text
:s/old/new/g
```

পুরো File—

```text
:%s/old/new/g
```

Confirmationসহ—

```text
:%s/old/new/gc
```

---

# 71. Vim Line Number

```text
:set number
```

বন্ধ—

```text
:set nonumber
```

---

# 72. Nano ও Vim তুলনা

| বিষয় | Nano | Vim |
|---|---|---|
| Beginner-friendly | খুব ভালো | শুরুতে কঠিন |
| Mode | নেই | Modal |
| Shortcut | Screen-এ দেখা যায় | মনে রাখতে হয় |
| Advanced Editing | সীমিত | শক্তিশালী |
| Server Availability | অনেক System-এ থাকে | খুব সাধারণ |
| Configuration Edit | সহজ | Professional/Advanced |

---

# 73. কোন Editor ব্যবহার করবেন?

Beginner—

```text
Nano
```

Professional ও Advanced Editing—

```text
Vim
```

সবচেয়ে গুরুত্বপূর্ণ হলো Editor-এর Basic Save ও Exit জানা।

---

# 74. Configuration File Edit

উদাহরণ—

```bash
sudo nano /etc/hosts
```

কিন্তু Edit-এর আগে Backup নিন।

```bash
sudo cp -a /etc/hosts "/etc/hosts.$(date +%Y%m%d-%H%M%S).bak"
```

---

# 75. `sudoedit`

Configuration File Edit-এর নিরাপদ পদ্ধতি—

```bash
sudoedit /etc/hosts
```

এটি Temporary Copy User-এর Editor-এ খুলে পরে Privilege দিয়ে Replace করতে পারে।

Root Editor Session দীর্ঘ সময় চালানোর তুলনায় এটি ভালো Practice।

---

# 76. Default Editor

```bash
echo "$EDITOR"
```

Temporary Set—

```bash
export EDITOR=nano
```

---

# 77. `visudo`

`/etc/sudoers` সরাসরি Edit না করে—

```bash
sudo visudo
```

ব্যবহার করা উচিত।

এটি Syntax Check করে।

---

# 78. `vipw`

User Database Safe Edit—

```bash
sudo vipw
```

Group File—

```bash
sudo vigr
```

এই Tool Lock ও Validation ব্যবহার করে।

---

# 79. Configuration Edit Workflow

```text
Identify File
    ↓
Read Documentation
    ↓
Take Backup
    ↓
Edit Small Change
    ↓
Validate Syntax
    ↓
Reload Service
    ↓
Check Status
    ↓
Review Logs
```

---

# 80. Backup নেওয়া

```bash
sudo cp -a config.conf "config.conf.$(date +%Y%m%d-%H%M%S).bak"
```

---

# 81. Change Review

Edit-এর আগে ও পরে Compare—

```bash
diff -u config.conf.bak config.conf
```

---

# 82. Syntax Check

Service অনুযায়ী Syntax Check Command আলাদা।

উদাহরণ—

Nginx—

```bash
sudo nginx -t
```

Apache Debian/Ubuntu—

```bash
sudo apache2ctl configtest
```

SSH—

```bash
sudo sshd -t
```

---

# 83. Reload বনাম Restart

Configuration Valid হলে Service Reload—

```bash
sudo systemctl reload service-name
```

Reload Support না করলে Restart লাগতে পারে।

```bash
sudo systemctl restart service-name
```

Restart Service Interruption ঘটাতে পারে।

---

# 84. Change-এর পর Status Check

```bash
sudo systemctl status service-name
```

Log—

```bash
journalctl -u service-name --since "10 minutes ago"
```

---

# 85. Read-only File

Edit করতে গেলে Permission Error হতে পারে।

Check—

```bash
ls -l file
```

অযথা `chmod 777` ব্যবহার করবেন না।

---

# 86. Permission Denied

সম্ভাব্য কারণ—

- Write Permission নেই
- Parent Directory Permission নেই
- Read-only File System
- SELinux/AppArmor Policy
- File Immutable

Check—

```bash
ls -l file
namei -l file
findmnt
```

---

# 87. Immutable Attribute

File Immutable হলে Root-ও সহজে Edit করতে পারে না।

Check—

```bash
lsattr file
```

`i` Flag থাকলে Immutable।

Change করার আগে কারণ ও Policy বুঝতে হবে।

---

# 88. Disk Full হলে Save Failure

Editor Save করতে না পারলে Check—

```bash
df -h
df -i
```

Disk Space বা Inode Full হতে পারে।

---

# 89. Temporary File ও Swap File

Editor Crash হলে Recovery File থাকতে পারে।

Vim Swap File Example—

```text
.notes.txt.swp
```

অন্য Session File Edit করছে কি না Verify করুন।

---

# 90. Vim Swap Warning

Vim Warning দেখালে সম্ভাব্য কারণ—

- অন্য User Edit করছে
- Previous Session Crash
- Swap File রয়ে গেছে

অন্ধভাবে Delete করবেন না।

Process Check করুন—

```bash
ps aux | grep vim
```

---

# 91. File Lock

সব Editor Strong File Lock ব্যবহার করে না।

Shared Configuration Edit করার আগে Team Coordination প্রয়োজন।

---

# 92. Large Log Edit করবেন না

বড় Log File Editor-এ খুললে Resource বেশি লাগতে পারে।

দেখার জন্য—

```bash
less
tail
grep
```

ব্যবহার করুন।

---

# 93. Binary File Edit করবেন না

`file` Command দিয়ে Type Check করুন।

```bash
file application.bin
```

Binary File Text Editor-এ Edit করলে Corrupt হতে পারে।

---

# 94. Hidden Character Problem

Configuration দেখতে ঠিক হলেও Hidden Character থাকতে পারে।

Check—

```bash
cat -A config.conf
```

বা—

```bash
sed -n 'l' config.conf
```

---

# 95. Tab বনাম Space

কিছু Configuration Format Tab-sensitive বা Space-sensitive।

উদাহরণ—

- Makefile
- YAML
- Python
- কিছু Service Config

Editor Setting ও Syntax বুঝে Edit করুন।

---

# 96. YAML Editing সতর্কতা

YAML-এ Indentation খুব গুরুত্বপূর্ণ।

Tab-এর পরিবর্তে Space ব্যবহার করা হয়।

Syntax Validator ব্যবহার করুন।

---

# 97. JSON Editing সতর্কতা

JSON-এ—

- Double Quote
- Comma
- Bracket
- Brace

সঠিক হতে হয়।

Validation—

```bash
python3 -m json.tool file.json
```

---

# 98. Shell Script Edit

Script-এর প্রথম Line—

```bash
#!/bin/bash
```

Execute Permission—

```bash
chmod +x script.sh
```

Syntax Check—

```bash
bash -n script.sh
```

---

# 99. Markdown File Edit

Markdown File Extension—

```text
.md
```

Basic Syntax—

```markdown
# Heading

- Item

```bash
command
```
```

---

# 100. File Encoding Convert

`iconv` দিয়ে Encoding Convert করা যায়।

উদাহরণ—

```bash
iconv -f UTF-16 -t UTF-8 input.txt > output.txt
```

Original File Backup রাখুন।

---

# 101. Live Log Review Workflow

```bash
tail -F application.log
```

Error Search—

```bash
grep -i "error" application.log
```

Context প্রয়োজন হলে—

```bash
less application.log
```

---

# 102. Last 100 Log Line

```bash
tail -n 100 application.log
```

---

# 103. First ও Last Section Compare

```bash
head -n 20 file.txt
tail -n 20 file.txt
```

---

# 104. Specific Line Range

```bash
sed -n '50,80p' file.txt
```

---

# 105. Empty File Check

```bash
test -s file.txt && echo "Not empty" || echo "Empty"
```

---

# 106. File Line Count Check

```bash
wc -l file.txt
```

Log Growth Monitor-এ কাজে লাগতে পারে।

---

# 107. File Change Monitor

Simple periodic check—

```bash
watch -n 2 'tail -n 5 application.log'
```

বন্ধ—

```text
Ctrl + C
```

---

# 108. `watch` Command

নির্দিষ্ট Interval-এ Command পুনরায় চালায়।

```bash
watch -n 5 'wc -l application.log'
```

---

# 109. File Size Monitor

```bash
watch -n 2 'ls -lh application.log'
```

---

# 110. Common Error: No Such File

```text
No such file or directory
```

Check—

```bash
pwd
ls -lah
```

Case ও Path Verify করুন।

---

# 111. Common Error: Permission Denied

```bash
ls -l file
namei -l file
```

File ও Parent Directory Permission দেখুন।

---

# 112. Common Error: Command Not Found

Nano বা Vim Install নেই।

Ubuntu/Debian—

```bash
sudo apt install nano vim
```

Fedora/Rocky—

```bash
sudo dnf install nano vim-enhanced
```

---

# 113. Common Error: File Too Large

`cat` দিয়ে বড় File দেখলে Terminal Flood হতে পারে।

Use—

```bash
less large-file.log
```

---

# 114. Common Error: Garbled Output

সম্ভাব্য কারণ—

- Binary File
- Wrong Encoding
- Compressed File
- Terminal Control Character

Check—

```bash
file filename
```

---

# 115. Compressed File দেখুন

Gzip File—

```bash
zcat file.gz
```

Page-by-page—

```bash
zless file.gz
```

Last Line—

```bash
zcat file.gz | tail
```

---

# 116. Journal Log View

Systemd Journal—

```bash
journalctl
```

Page-by-page Viewer ব্যবহার করে।

শেষ Event—

```bash
journalctl -e
```

Live—

```bash
journalctl -f
```

---

# 117. Security Consideration

Sensitive File—

- Password
- Private Key
- Token
- Configuration Secret
- Authentication Log

দেখা বা Edit করার সময়—

- Screen Share সতর্কতা
- Command History
- Terminal Recording
- File Permission
- Clipboard
- Screenshot

বিবেচনা করুন।

---

# 118. Private Key File

Private Key কখনও সাধারণ Text হিসেবে Share করবেন না।

Example Location—

```text
~/.ssh/id_ed25519
```

Permission সাধারণত Restrictive হওয়া উচিত।

---

# 119. Audit Trail

Production Configuration Change-এর জন্য Note করুন—

- কে Change করেছে
- কখন
- কোন File
- Backup Path
- কী Change
- Validation Result
- Service Status
- Rollback Plan

---

# 120. Practical Lab 01: File Content View

```bash
mkdir -p "$HOME/Linux-Basic/Module09/Labs"
cd "$HOME/Linux-Basic/Module09/Labs"
printf "line1\nline2\nline3\nline4\nline5\n" > sample.txt
cat sample.txt
cat -n sample.txt
```

---

# 121. Practical Lab 02: Head ও Tail

```bash
head -n 2 sample.txt
tail -n 2 sample.txt
tail -n +3 sample.txt
```

---

# 122. Practical Lab 03: Less

```bash
seq 1 100 > numbers.txt
less -N numbers.txt
```

অনুশীলন করুন—

- `g`
- `G`
- `/50`
- `n`
- `q`

---

# 123. Practical Lab 04: Word Count

```bash
wc numbers.txt
wc -l numbers.txt
wc -w sample.txt
wc -c sample.txt
```

---

# 124. Practical Lab 05: Nano

```bash
nano nano-note.txt
```

লিখুন—

```text
Linux Basic
Module 09
Nano Practice
```

Save ও Exit করুন।

---

# 125. Practical Lab 06: Vim

```bash
vim vim-note.txt
```

অনুশীলন—

1. `i`
2. Text লিখুন
3. `Esc`
4. `:wq`

---

# 126. Practical Lab 07: Backup ও Edit

```bash
cp -a sample.txt "sample.txt.$(date +%Y%m%d-%H%M%S).bak"
nano sample.txt
diff -u sample.txt.*.bak sample.txt
```

একাধিক Backup থাকলে সঠিক File Name ব্যবহার করুন।

---

# 127. Practical Lab 08: Live Log Simulation

Terminal 1—

```bash
touch live.log
tail -f live.log
```

Terminal 2—

```bash
echo "event 1" >> live.log
echo "event 2" >> live.log
```

Terminal 1-এ Live Output দেখুন।

---

# 128. Practical Lab 09: Search in Less

```bash
printf "info\nwarning\nerror\ninfo\nerror\n" > app.log
less app.log
```

Search—

```text
/error
```

---

# 129. Practical Lab 10: Safe Configuration Copy

```bash
cp -a /etc/hosts "$HOME/hosts.lab"
cp -a "$HOME/hosts.lab" "$HOME/hosts.lab.bak"
nano "$HOME/hosts.lab"
diff -u "$HOME/hosts.lab.bak" "$HOME/hosts.lab"
```

System File সরাসরি পরিবর্তন করবেন না।

---

# 130. Practice Tasks

1. `cat`, `head`, `tail` ও `less`-এর পার্থক্য লিখুন।
2. একটি ৫০ Line File তৈরি করে প্রথম ও শেষ ৫ Line দেখুন।
3. `less` দিয়ে একটি Word Search করুন।
4. `wc` দিয়ে Line, Word ও Byte Count বের করুন।
5. Nano দিয়ে একটি Markdown File তৈরি করুন।
6. Vim দিয়ে একটি File তৈরি ও Save করুন।
7. একটি File Backup নিয়ে Edit করুন।
8. `diff -u` দিয়ে Change Review করুন।
9. একটি Live Log Simulation করুন।
10. Safe Configuration Editing Workflow লিখুন।

---

# 131. Important Terms

| Term | অর্থ |
|---|---|
| `cat` | File Content দেখানো/Combine |
| `tac` | Reverse Line Order |
| `head` | File-এর প্রথম অংশ |
| `tail` | File-এর শেষ অংশ |
| `less` | Page-by-page Viewer |
| `more` | Simple Pager |
| `nl` | Line Number |
| `wc` | Line/Word/Byte Count |
| Editor | File Content পরিবর্তনের Tool |
| Nano | Beginner-friendly Editor |
| Vim | Modal Advanced Editor |
| Backup | Original File-এর নিরাপদ Copy |
| Diff | দুই Version-এর পার্থক্য |
| Syntax Check | Configuration Valid কি না যাচাই |
| Reload | Service বন্ধ না করে Config Apply |
| Encoding | Text Character Representation |
| LF | Linux Line Ending |
| CRLF | Windows Line Ending |
| Live Follow | নতুন Log Line Real-time দেখা |
| Immutable | পরিবর্তন নিষিদ্ধ Attribute |

---

# 132. Module Summary

এই মডিউলে আমরা শিখেছি—

- `cat` ছোট File দেখতে ভালো
- `tac` Reverse Order দেখায়
- `head` প্রথম Line দেখায়
- `tail` শেষ Line দেখায়
- `tail -f` Live Log Monitor করে
- `less` বড় File-এর জন্য কার্যকর
- `nl` Line Number দেখায়
- `wc` Line, Word ও Byte Count দেয়
- Nano Beginner-friendly Editor
- Vim Modal ও Powerful Editor
- Configuration Edit-এর আগে Backup প্রয়োজন
- `diff -u` Change Review করতে সাহায্য করে
- Syntax Check ছাড়া Production Config Apply করা উচিত নয়
- `sudoedit`, `visudo`, `vipw` Safe Editing Tool
- Permission, Disk Full, Encoding ও Hidden Character Editing Problem তৈরি করতে পারে
- Log File Edit না করে Viewer Tool ব্যবহার করা ভালো

---

# 133. Multiple Choice Questions

## MCQ 01

ছোট Text File-এর Content দেখার সাধারণ Command কোনটি?

A. `cat`  
B. `mkdir`  
C. `mv`  
D. `chmod`  

**সঠিক উত্তর:** A. `cat`

---

## MCQ 02

File-এর প্রথম ১০ Line সাধারণত কোন Command দেখায়?

A. `tail`  
B. `head`  
C. `less`  
D. `wc`  

**সঠিক উত্তর:** B. `head`

---

## MCQ 03

Live Log Monitor করতে কোন Command ব্যবহার হয়?

A. `tail -f`  
B. `head -f`  
C. `cat -r`  
D. `wc -f`  

**সঠিক উত্তর:** A. `tail -f`

---

## MCQ 04

বড় File Page-by-page দেখার জন্য কোন Tool ভালো?

A. `less`  
B. `touch`  
C. `mkdir`  
D. `rm`  

**সঠিক উত্তর:** A. `less`

---

## MCQ 05

Line Count দেখার Command কোনটি?

A. `wc -l`  
B. `wc -w`  
C. `wc -c`  
D. `ls -l`  

**সঠিক উত্তর:** A. `wc -l`

---

## MCQ 06

Nano-তে Save করার Shortcut কোনটি?

A. `Ctrl + O`  
B. `Ctrl + X`  
C. `Ctrl + W`  
D. `Ctrl + K`  

**সঠিক উত্তর:** A. `Ctrl + O`

---

## MCQ 07

Vim-এ Insert Mode-এ যেতে কোন Key চাপতে হয়?

A. `i`  
B. `q`  
C. `w`  
D. `x`  

**সঠিক উত্তর:** A. `i`

---

## MCQ 08

Vim-এ Save ও Exit করার Command কোনটি?

A. `:wq`  
B. `:qq`  
C. `:save`  
D. `:exit!`  

**সঠিক উত্তর:** A. `:wq`

---

## MCQ 09

দুই Text File-এর পার্থক্য দেখতে কোন Command ব্যবহার হয়?

A. `diff`  
B. `date`  
C. `pwd`  
D. `who`  

**সঠিক উত্তর:** A. `diff`

---

## MCQ 10

`/etc/sudoers` নিরাপদভাবে Edit করতে কোন Tool ব্যবহার করা উচিত?

A. `visudo`  
B. `cat`  
C. `touch`  
D. `tail`  

**সঠিক উত্তর:** A. `visudo`

---

# 134. Interview Questions and Answers

## Interview Question 01: `cat` ও `less`-এর পার্থক্য কী?

**উত্তর:**  
`cat` পুরো File Content একসঙ্গে Terminal-এ দেখায় এবং ছোট File-এর জন্য ভালো। `less` বড় File Page-by-page দেখায়, Search ও Navigation Support করে।

---

## Interview Question 02: `head` ও `tail` কী কাজে ব্যবহৃত হয়?

**উত্তর:**  
`head` File-এর প্রথম অংশ এবং `tail` শেষ অংশ দেখায়। Log Analysis-এ `tail -f` নতুন Line Live Monitor করতে ব্যবহৃত হয়।

---

## Interview Question 03: `tail -f` ও `tail -F`-এর পার্থক্য কী?

**উত্তর:**  
`tail -f` Open File Descriptor Follow করে। `tail -F` File Name Follow করার চেষ্টা করে এবং Log Rotation-এর পর নতুন File পুনরায় Open করতে পারে।

---

## Interview Question 04: `less`-এ কীভাবে Search করবেন?

**উত্তর:**  
Forward Search-এর জন্য `/word`, Backward Search-এর জন্য `?word`, Next Match-এর জন্য `n` এবং Previous Match-এর জন্য `N` ব্যবহার করা হয়।

---

## Interview Question 05: Nano ও Vim-এর পার্থক্য কী?

**উত্তর:**  
Nano Simple ও Beginner-friendly, Shortcut Screen-এ দেখায়। Vim Modal, Powerful এবং Advanced Editing, Navigation ও Automation Support করে।

---

## Interview Question 06: Vim-এর প্রধান Mode কী কী?

**উত্তর:**  
Normal Mode, Insert Mode, Command-line Mode এবং Visual Mode। Text লিখতে Insert Mode এবং Save/Exit Command দিতে Command-line Mode ব্যবহৃত হয়।

---

## Interview Question 07: Configuration File Edit করার আগে কী করবেন?

**উত্তর:**  
File ও Host Verify, Backup, Documentation Review, Permission Check এবং Rollback Plan তৈরি করব। Edit-এর পর Syntax Check, Diff Review, Service Reload ও Log Verification করব।

---

## Interview Question 08: `sudoedit` কেন ভালো?

**উত্তর:**  
`sudoedit` Privileged File-এর Temporary Copy সাধারণ User-এর Editor-এ খুলে এবং Save-এর পর Controlled Privilege দিয়ে Original Replace করে। দীর্ঘ সময় Root Editor চালানোর প্রয়োজন কমে।

---

## Interview Question 09: File Save না হলে কী Check করবেন?

**উত্তর:**  
File ও Parent Directory Permission, Read-only Mount, Disk Space, Inode, Immutable Attribute এবং Editor Swap/Lock Check করব।

---

## Interview Question 10: `diff -u` কেন ব্যবহার করা হয়?

**উত্তর:**  
`diff -u` দুই File-এর Unified Difference দেখায়। Configuration Change Review, Documentation এবং Rollback Verification-এ এটি কার্যকর।

---

# 135. Final Review Questions

1. `cat`, `head`, `tail` ও `less` কখন ব্যবহার করবেন?
2. Live Log কীভাবে Monitor করবেন?
3. `wc -l`, `wc -w` ও `wc -c` কী করে?
4. Nano-তে Save ও Exit কীভাবে করবেন?
5. Vim-এ Insert Mode ও Normal Mode কী?
6. Vim-এ Save ও Exit Command কী?
7. Configuration Edit-এর আগে Backup কেন জরুরি?
8. `sudoedit` কী?
9. Syntax Check কেন প্রয়োজন?
10. File Save Failure হলে কী কী Check করবেন?

---

# ✅ Module Completion Checklist

- [ ] `cat` দিয়ে File দেখতে পারি
- [ ] `tac` ব্যবহার করতে পারি
- [ ] `head` ও `tail` ব্যবহার করতে পারি
- [ ] Live Log Monitor করতে পারি
- [ ] `less` Navigation ও Search জানি
- [ ] `more`-এর Basic ব্যবহার জানি
- [ ] `nl` দিয়ে Line Number দেখাতে পারি
- [ ] `wc` দিয়ে Count বের করতে পারি
- [ ] Nano-তে File তৈরি ও Save করতে পারি
- [ ] Vim-এর Basic Mode বুঝি
- [ ] Vim-এ Save ও Exit করতে পারি
- [ ] File Backup নিয়ে Edit করতে পারি
- [ ] `diff -u` দিয়ে Change Review করতে পারি
- [ ] Safe Configuration Editing Workflow বুঝি
- [ ] Common Editing Error Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 10: Working with Text

পরবর্তী মডিউলে আমরা শিখব—

- `grep`
- `sort`
- `uniq`
- `cut`
- `tr`
- `sed`
- `awk`
- `paste`
- `join`
- Text Filter
- Log Parsing
- Basic Report Generation

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../08_module/08_module.md) | [Next Module ⏩](../10_module/10_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../08_module/08_module.md) | [Next Module ⏩](../10_module/10_module.md)

</div>
