# Module 11: Input, Output and Redirection

<div align="center">

## 🔀 Linux Input, Output and Redirection

### Standard Input, Standard Output, Standard Error, File Descriptor, Pipe, `tee` ও Command Chaining

**Course:** Linux Basic  
**Module:** 11  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Command সাধারণত Input নেয়, Process করে এবং Output দেয়। এই Input কোথা থেকে আসবে, Output কোথায় যাবে এবং Error কোথায় লেখা হবে—এসব নিয়ন্ত্রণ করার পদ্ধতিকে Redirection বলা হয়।

এই মডিউলে আমরা শিখব—

- Standard Input কী
- Standard Output কী
- Standard Error কী
- File Descriptor কী
- `>` দিয়ে Output Redirect
- `>>` দিয়ে Append
- `<` দিয়ে Input Redirect
- `2>` দিয়ে Error Redirect
- `2>&1` দিয়ে Output ও Error একত্র করা
- Pipe `|` দিয়ে Command যুক্ত করা
- `tee` দিয়ে Screen ও File—দুই জায়গায় Output রাখা
- `&&`, `||`, `;` দিয়ে Command Chaining
- Redirection Order কেন গুরুত্বপূর্ণ
- Safe Output Logging
- Common Redirection Error ও Troubleshooting

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Standard Input, Output ও Error ব্যাখ্যা করতে পারবেন
- File Descriptor 0, 1 ও 2 বুঝতে পারবেন
- Command Output File-এ Redirect করতে পারবেন
- Existing File Overwrite ও Append-এর পার্থক্য বুঝতে পারবেন
- Error Output আলাদা File-এ রাখতে পারবেন
- Standard Output ও Error এক File-এ Merge করতে পারবেন
- Pipe দিয়ে এক Command-এর Output অন্য Command-এ পাঠাতে পারবেন
- `tee` দিয়ে Output একই সঙ্গে Screen ও File-এ রাখতে পারবেন
- Command Chaining safely ব্যবহার করতে পারবেন
- Redirection Order-এর প্রভাব বুঝতে পারবেন
- Practical Logging Workflow তৈরি করতে পারবেন

---

# 1. Input ও Output কী?

একটি Command সাধারণত তিনটি ধাপে কাজ করে—

```text
Input → Processing → Output
```

উদাহরণ—

```bash
grep "ERROR" app.log
```

এখানে—

- Input: `app.log`
- Processing: `ERROR` Pattern Search
- Output: Matching Line

---

# 2. Standard Stream কী?

Linux Process সাধারণত তিনটি Standard Stream ব্যবহার করে—

1. Standard Input
2. Standard Output
3. Standard Error

এগুলো Process শুরু হওয়ার সময় Defaultভাবে খোলা থাকে।

---

# 3. Standard Input

Standard Input-এর সংক্ষিপ্ত নাম—

```text
stdin
```

File Descriptor—

```text
0
```

Defaultভাবে Keyboard থেকে Input আসে।

উদাহরণ—

```bash
cat
```

তারপর Text লিখুন।

শেষ করতে—

```text
Ctrl + D
```

---

# 4. Standard Output

Standard Output-এর সংক্ষিপ্ত নাম—

```text
stdout
```

File Descriptor—

```text
1
```

Defaultভাবে Terminal Screen-এ দেখায়।

উদাহরণ—

```bash
echo "Hello Linux"
```

---

# 5. Standard Error

Standard Error-এর সংক্ষিপ্ত নাম—

```text
stderr
```

File Descriptor—

```text
2
```

Command Error বা Diagnostic Message সাধারণত এখানে যায়।

উদাহরণ—

```bash
ls /directory-that-does-not-exist
```

---

# 6. Standard File Descriptor

| Stream | নাম | File Descriptor | Default Source/Destination |
|---|---|---:|---|
| Standard Input | stdin | 0 | Keyboard |
| Standard Output | stdout | 1 | Terminal |
| Standard Error | stderr | 2 | Terminal |

---

# 7. Output ও Error আলাদা কেন?

একটি Command একই সময়ে—

- Valid Output
- Error Message

দুটিই তৈরি করতে পারে।

এগুলো আলাদা Stream হওয়ায়—

- Output আলাদা Save করা যায়
- Error আলাদা Log করা যায়
- Pipeline-এ শুধু Valid Output পাঠানো যায়
- Troubleshooting সহজ হয়

---

# 8. `>` Output Redirection

Standard Output একটি File-এ লিখতে—

```bash
echo "Linux Basic" > notes.txt
```

এখন Output Terminal-এ না গিয়ে `notes.txt`-এ যাবে।

---

# 9. `>` Existing File Overwrite করে

```bash
echo "Old content" > notes.txt
echo "New content" > notes.txt
```

শেষে File-এ থাকবে—

```text
New content
```

আগের Content মুছে গেছে।

> `>` ব্যবহার করার আগে Destination File গুরুত্বপূর্ণ কি না যাচাই করুন।

---

# 10. Standard Output Explicit Syntax

```bash
echo "Linux Basic" 1> notes.txt
```

`1>` এবং `>` সাধারণত একই কাজ করে।

---

# 11. Command Output Save

```bash
ls -lah > directory-list.txt
```

দেখুন—

```bash
cat directory-list.txt
```

---

# 12. System Information Report

```bash
uname -a > system-report.txt
```

তারপর আরও Output Append করতে `>>` ব্যবহার করতে হবে।

---

# 13. `>>` Append Redirection

Existing File-এর শেষে Output যোগ করে।

```bash
echo "Second line" >> notes.txt
```

আগের Content থাকে।

---

# 14. `>` ও `>>` পার্থক্য

| Operator | কাজ |
|---|---|
| `>` | File Overwrite বা নতুন File তৈরি |
| `>>` | File-এর শেষে Append |

---

# 15. Multi-command Report

```bash
echo "System Report" > report.txt
date >> report.txt
hostname >> report.txt
uname -a >> report.txt
```

---

# 16. Grouped Output Redirect

```bash
{
    echo "System Report"
    date
    hostname
    uname -a
} > report.txt
```

সব Output একবারে Redirect হবে।

---

# 17. Subshell Output Redirect

```bash
(
    echo "System Report"
    date
    hostname
) > report.txt
```

Parentheses-এর Command Subshell-এ চলে।

---

# 18. Input Redirection `<`

File থেকে Standard Input নিতে—

```bash
wc -l < notes.txt
```

এখানে `wc` File Name না নিয়ে stdin থেকে Data পড়ছে।

---

# 19. Direct File Argument বনাম Input Redirection

```bash
wc -l notes.txt
```

Output—

```text
10 notes.txt
```

কিন্তু—

```bash
wc -l < notes.txt
```

Output—

```text
10
```

কারণ দ্বিতীয় ক্ষেত্রে `wc` File Name Argument পায়নি।

---

# 20. `cat` Input Redirection

```bash
cat < notes.txt
```

সাধারণত—

```bash
cat notes.txt
```

এর মতো Output দেয়।

---

# 21. `read` Command Input

```bash
read name
```

Keyboard থেকে Input নেয়।

File থেকে—

```bash
read name < name.txt
echo "$name"
```

শুধু প্রথম Line Read হবে।

---

# 22. Here Document

একাধিক Line Input Command-এ পাঠাতে Here Document ব্যবহার করা যায়।

```bash
cat <<'EOF'
Linux Basic
Module 11
Redirection
EOF
```

---

# 23. Here Document File তৈরি

```bash
cat > notes.txt <<'EOF'
Linux Basic
Input and Output
Redirection Practice
EOF
```

---

# 24. Quoted Here Document

```bash
cat <<'EOF'
$HOME
$(date)
EOF
```

Quoted Delimiter ব্যবহার করলে Variable ও Command Substitution Expand হয় না।

---

# 25. Unquoted Here Document

```bash
cat <<EOF
Home: $HOME
Date: $(date)
EOF
```

Variable ও Command Substitution Expand হবে।

---

# 26. Here String

একটি String stdin-এ পাঠাতে—

```bash
wc -w <<< "Linux Basic Course"
```

Bash-এ Here String Support থাকে।

---

# 27. Standard Error Redirect `2>`

Error File-এ লিখতে—

```bash
ls /invalid-path 2> error.log
```

Terminal-এ Error দেখাবে না; `error.log`-এ যাবে।

---

# 28. Error Append `2>>`

```bash
ls /invalid-path 2>> error.log
```

আগের Error রেখে নতুন Error Append করবে।

---

# 29. Output ও Error আলাদা File-এ

```bash
command > output.log 2> error.log
```

এতে—

- stdout → `output.log`
- stderr → `error.log`

---

# 30. Practical Example

```bash
find /etc -name "*.conf" > found-files.txt 2> find-errors.txt
```

Permission Error `find-errors.txt`-এ যাবে।

---

# 31. Standard Output ও Error একত্র করা

```bash
command > combined.log 2>&1
```

এখানে প্রথমে stdout File-এ যায়, তারপর stderr stdout-এর Destination Follow করে।

---

# 32. Bash Shortcut `&>`

Bash-এ—

```bash
command &> combined.log
```

stdout ও stderr একই File-এ যায়।

Append—

```bash
command &>> combined.log
```

সব Shell-এ একইভাবে Support নাও করতে পারে।

---

# 33. `2>&1` বুঝুন

```text
2>&1
```

অর্থ—

> File Descriptor 2-কে File Descriptor 1 যেখানে যাচ্ছে সেখানে পাঠাও।

এটি File Name `1` নয়।

---

# 34. Redirection Order গুরুত্বপূর্ণ

এই দুইটি এক নয়—

```bash
command > file.log 2>&1
```

এবং—

```bash
command 2>&1 > file.log
```

---

# 35. সঠিক Order Example

```bash
command > file.log 2>&1
```

প্রথমে stdout `file.log`-এ যায়।

তারপর stderr বর্তমান stdout Destination, অর্থাৎ `file.log`-এ যায়।

---

# 36. ভিন্ন Order Example

```bash
command 2>&1 > file.log
```

প্রথমে stderr তখনকার stdout, অর্থাৎ Terminal-এ যায়।

তারপর stdout `file.log`-এ যায়।

ফলে Error Terminal-এ থাকতে পারে।

---

# 37. Output Discard `/dev/null`

Output প্রয়োজন না হলে—

```bash
command > /dev/null
```

---

# 38. Error Discard

```bash
command 2> /dev/null
```

---

# 39. Output ও Error দুটোই Discard

Portable Style—

```bash
command > /dev/null 2>&1
```

Bash—

```bash
command &> /dev/null
```

---

# 40. `/dev/null` ব্যবহারে সতর্কতা

Error Discard করলে Troubleshooting Information হারায়।

Production Script-এ Error Log না রেখে সব `/dev/null`-এ পাঠানো ভালো Practice নয়।

---

# 41. Pipe `|`

এক Command-এর stdout অন্য Command-এর stdin-এ পাঠায়।

```bash
command1 | command2
```

---

# 42. Simple Pipe

```bash
ls -lah | less
```

`ls` Output `less`-এ যায়।

---

# 43. Search Pipeline

```bash
cat app.log | grep "ERROR"
```

তবে সহজভাবে—

```bash
grep "ERROR" app.log
```

ভালো।

অপ্রয়োজনীয় `cat` অনেক সময় “Useless Use of Cat” বলা হয়।

---

# 44. Multiple Pipe

```bash
grep "ERROR" app.log | sort | uniq -c
```

---

# 45. Process List Filter

```bash
ps aux | grep nginx
```

তবে `pgrep` বা Tool-specific Option অনেক সময় ভালো।

---

# 46. Disk Usage Sort

```bash
du -sh ./* 2>/dev/null | sort -h
```

---

# 47. Top Errors

```bash
grep "ERROR" app.log \
  | cut -d' ' -f4- \
  | sort \
  | uniq -c \
  | sort -nr
```

---

# 48. Pipe শুধু stdout পাঠায়

Defaultভাবে stderr Pipe দিয়ে পরের Command-এ যায় না।

```bash
command1 | command2
```

শুধু Command1-এর stdout Command2-এর stdin-এ যায়।

---

# 49. stdout ও stderr Pipe করা

Bash Shortcut—

```bash
command1 |& command2
```

এটি অনেক ক্ষেত্রে—

```bash
command1 2>&1 | command2
```

এর সমান।

---

# 50. Pipe Exit Status

সাধারণত Pipeline-এর Exit Status শেষ Command-এর Exit Status হয়।

```bash
false | true
echo $?
```

Output `0` হতে পারে।

---

# 51. `pipefail`

Bash-এ—

```bash
set -o pipefail
```

Pipeline-এর কোনো Command Fail হলে Failure ধরতে সাহায্য করে।

Check—

```bash
set -o
```

---

# 52. `PIPESTATUS`

Bash Pipeline-এর প্রতিটি Command-এর Exit Status—

```bash
false | true
echo "${PIPESTATUS[@]}"
```

সম্ভাব্য Output—

```text
1 0
```

---

# 53. `tee` Command

`tee` stdin পড়ে—

- stdout-এ দেখায়
- File-এও লেখে

```bash
echo "Linux Basic" | tee notes.txt
```

---

# 54. `tee` Append

```bash
echo "Second line" | tee -a notes.txt
```

---

# 55. Command Output Screen ও File-এ

```bash
ls -lah | tee directory-list.txt
```

---

# 56. Root File-এ `tee`

এটি কাজ নাও করতে পারে—

```bash
sudo echo "text" > /root/file.txt
```

কারণ Redirection Current Shell করে, `sudo` নয়।

সঠিক Pattern—

```bash
echo "text" | sudo tee /root/file.txt
```

Output Screen-এ না চাইলে—

```bash
echo "text" | sudo tee /root/file.txt > /dev/null
```

---

# 57. Root File Append

```bash
echo "new line" | sudo tee -a /etc/example.conf
```

Production Config-এ ব্যবহার করার আগে Backup ও Syntax Check জরুরি।

---

# 58. `tee` Multiple File

```bash
echo "same content" | tee file1.txt file2.txt
```

---

# 59. Pipeline Report Save

```bash
grep "ERROR" app.log \
  | sort \
  | uniq -c \
  | tee error-summary.txt
```

---

# 60. Command Chaining `;`

Semicolon দিয়ে Command Success বা Failure যাই হোক, পরের Command চলে।

```bash
date; whoami; pwd
```

---

# 61. `&&`

প্রথম Command Success হলে পরের Command চলবে।

```bash
mkdir project && cd project
```

---

# 62. `||`

প্রথম Command Fail হলে পরের Command চলবে।

```bash
cd /missing || echo "Directory not found"
```

---

# 63. Combined Chaining

```bash
command && echo "Success" || echo "Failed"
```

Simple ক্ষেত্রে কাজ করে, তবে Complex Logic-এ `if` Statement বেশি পরিষ্কার।

---

# 64. `&&` ও `;` পার্থক্য

| Operator | পরের Command কখন চলে |
|---|---|
| `;` | সবসময় |
| `&&` | আগের Command সফল হলে |
| `||` | আগের Command ব্যর্থ হলে |

---

# 65. Background Operator `&`

```bash
long-command &
```

Command Background-এ চলে।

এটি `&>` Redirection-এর সঙ্গে গুলিয়ে ফেলবেন না।

---

# 66. Group Command

```bash
{
    date
    hostname
    uptime
} > report.txt
```

Brace-এর শেষে Semicolon বা Newline প্রয়োজন।

---

# 67. Subshell Group

```bash
(
    cd /var/log
    ls -lah
) > log-list.txt
```

Parent Shell-এর Current Directory পরিবর্তন হবে না।

---

# 68. Named File Descriptor

Bash-এ Extra File Descriptor খোলা যায়।

```bash
exec 3> custom.log
echo "Message" >&3
exec 3>&-
```

এটি Advanced ব্যবহার।

---

# 69. Descriptor Duplicate

```bash
echo "Error-like message" >&2
```

Message stderr-এ পাঠায়।

Script Error Message-এর জন্য উপযোগী।

---

# 70. Script Output Example

```bash
#!/bin/bash

echo "Starting process"
echo "This is an error" >&2
```

---

# 71. Logging stdout ও stderr

```bash
./script.sh > script-output.log 2> script-error.log
```

---

# 72. Combined Script Log

```bash
./script.sh > script-combined.log 2>&1
```

---

# 73. Timestamped Log

```bash
log_file="command-$(date +%Y%m%d-%H%M%S).log"
command > "$log_file" 2>&1
```

---

# 74. `script` Command

পুরো Terminal Session Record করতে—

```bash
script session.log
```

শেষ—

```bash
exit
```

Sensitive Password বা Token Record হতে পারে।

---

# 75. `logger` Command

System Log-এ Message পাঠাতে—

```bash
logger "Linux Basic test message"
```

Tagসহ—

```bash
logger -t module11 "Redirection lab completed"
```

---

# 76. System Log Check

```bash
journalctl -t module11
```

Distribution ও Logging Setup অনুযায়ী Result ভিন্ন হতে পারে।

---

# 77. Append বনাম Log Rotation

`>>` File বাড়াতে থাকে।

Long-running Application Log-এর জন্য Log Rotation প্রয়োজন।

অন্যথায় Disk Full হতে পারে।

---

# 78. File Size Monitor

```bash
ls -lh application.log
```

বা—

```bash
du -h application.log
```

---

# 79. Output Truncation Risk

এই Command Dangerous—

```bash
sort file.txt > file.txt
```

Shell আগে `file.txt` Empty করে, তারপর `sort` পড়তে যায়।

Safe—

```bash
sort file.txt -o file.txt
```

অথবা—

```bash
sort file.txt > file.tmp && mv file.tmp file.txt
```

---

# 80. Configuration Overwrite Risk

```bash
echo "value" > /etc/config.conf
```

পুরো Configuration মুছে দিতে পারে।

Append করার আগে নিশ্চিত হোন—

```bash
echo "value" | sudo tee -a /etc/config.conf
```

তবুও Duplicate Entry বা Syntax Error হতে পারে।

---

# 81. `noclobber`

Bash Option—

```bash
set -o noclobber
```

Existing File `>` দিয়ে Overwrite প্রতিরোধ করতে সাহায্য করে।

Test—

```bash
echo "test" > existing.txt
```

Error হতে পারে।

---

# 82. Force Overwrite with `>|`

`noclobber` Enabled থাকলেও—

```bash
echo "new" >| existing.txt
```

Force Overwrite করে।

সতর্কভাবে ব্যবহার করুন।

---

# 83. `noclobber` Disable

```bash
set +o noclobber
```

---

# 84. Safe Output File Naming

ভালো Naming—

```text
system-report-20260802-104500.txt
error-log-20260802.log
disk-usage-before-change.txt
```

---

# 85. Evidence Collection Example

```bash
output_dir="$HOME/evidence-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$output_dir"

hostname > "$output_dir/hostname.txt"
date > "$output_dir/date.txt"
uname -a > "$output_dir/uname.txt"
df -h > "$output_dir/disk.txt" 2> "$output_dir/disk-error.txt"
```

---

# 86. Command Output Header

```bash
{
    echo "=== Hostname ==="
    hostname
    echo
    echo "=== Date ==="
    date
} > report.txt
```

---

# 87. stderr Header

```bash
{
    echo "=== Errors ==="
    command-that-may-fail
} 2> error.log
```

Header stdout-এ থাকবে; Error stderr-এ।

সব এক File-এ চাইলে—

```bash
{
    echo "=== Command Run ==="
    command-that-may-fail
} > combined.log 2>&1
```

---

# 88. Password Input Redirection Risk

Password Command Line বা File-এ Plain Text রাখা ঝুঁকিপূর্ণ।

Prefer—

- Interactive Prompt
- Secret Manager
- Protected File
- Environment-specific Secure Method

---

# 89. Process Substitution

Bash Advanced Feature—

```bash
diff <(sort file1.txt) <(sort file2.txt)
```

Temporary File ছাড়াই Command Output File-এর মতো ব্যবহার করা যায়।

---

# 90. Command Substitution বনাম Process Substitution

Command Substitution—

```bash
current_date=$(date)
```

Output String হিসেবে Variable-এ যায়।

Process Substitution—

```bash
diff <(command1) <(command2)
```

Output File-like Path হিসেবে ব্যবহৃত হয়।

---

# 91. FIFO বা Named Pipe

```bash
mkfifo mypipe
```

এক Terminal—

```bash
cat mypipe
```

অন্য Terminal—

```bash
echo "Hello through pipe" > mypipe
```

---

# 92. Pipeline Buffering

কিছু Command Output Buffer করতে পারে।

Live Pipeline-এ Output Delay হতে পারে।

Tool-specific Option যেমন `--line-buffered` প্রয়োজন হতে পারে।

উদাহরণ—

```bash
grep --line-buffered "ERROR"
```

---

# 93. Broken Pipe

পরের Command আগে বন্ধ হলে আগের Command `Broken pipe` পেতে পারে।

উদাহরণ—

```bash
yes | head -n 5
```

`head` ৫ Line নিয়ে বন্ধ হয়; `yes` Signal পায়।

এটি সবসময় গুরুতর Error নয়।

---

# 94. `SIGPIPE`

Pipe Reader বন্ধ হলে Writer Process `SIGPIPE` Signal পেতে পারে।

Advanced Scripting-এ এটি গুরুত্বপূর্ণ।

---

# 95. Output Encoding

Redirect করলে Terminal Color Code বা Control Character File-এ যেতে পারে।

Color Disable Option ব্যবহার করুন—

```bash
ls --color=never > list.txt
```

---

# 96. Progress Output

কিছু Command Progress stderr-এ পাঠায়, stdout Data-এর জন্য রাখে।

তাই—

```bash
command > data.out 2> progress.log
```

দিয়ে আলাদা রাখা যায়।

---

# 97. Curl Output Example

Data File-এ—

```bash
curl -o page.html https://example.com
```

Error/Progress Terminal-এ থাকতে পারে।

Silent Error Mode Tool-specific Option দিয়ে নিয়ন্ত্রণ করা যায়।

---

# 98. `find` Error আলাদা রাখা

```bash
find / -name "*.conf" > found.txt 2> denied.txt
```

Permission-denied Message আলাদা থাকবে।

---

# 99. Pipeline ও Error Log

```bash
find /etc -type f 2> find-errors.log | grep "conf"
```

এখানে `find` stderr File-এ এবং stdout Pipe-এ যাচ্ছে।

---

# 100. Pipe-এর আগে Redirection

```bash
command 2> error.log | grep pattern
```

শুধু stdout `grep`-এ যাবে।

---

# 101. Pipe-এর পর Redirection

```bash
command | grep pattern > matches.txt
```

Final Filtered Output File-এ যাবে।

---

# 102. Full Pipeline Log

```bash
{
    command1 | command2 | command3
} > pipeline.log 2>&1
```

তবে প্রতিটি Command-এর Failure ধরতে `pipefail` প্রয়োজন হতে পারে।

---

# 103. Pipeline Safe Script

```bash
set -o pipefail

if command1 | command2 > output.txt; then
    echo "Pipeline succeeded"
else
    echo "Pipeline failed" >&2
fi
```

---

# 104. Redirection Parsing Order

Shell Command Execute করার আগে Redirection Setup করে।

এ কারণে—

```bash
cat missing.txt > output.txt
```

`missing.txt` না থাকলেও `output.txt` তৈরি বা Truncate হতে পারে।

---

# 105. Safe Temporary Output

```bash
tmp_file=$(mktemp)

if command > "$tmp_file"; then
    mv "$tmp_file" final-output.txt
else
    rm -f "$tmp_file"
fi
```

---

# 106. `mktemp`

Secure Temporary File তৈরি করে।

```bash
tmp_file=$(mktemp)
echo "$tmp_file"
```

Temporary Directory—

```bash
tmp_dir=$(mktemp -d)
```

---

# 107. Temporary File Cleanup

```bash
tmp_file=$(mktemp)
trap 'rm -f "$tmp_file"' EXIT
```

Advanced Script Safety।

---

# 108. Common Error: Ambiguous Redirect

Variable-এ Space থাকলে Quote না করলে—

```bash
file_name="my report.txt"
echo "test" > $file_name
```

Error বা ভুল File তৈরি হতে পারে।

সঠিক—

```bash
echo "test" > "$file_name"
```

---

# 109. Common Error: Permission Denied

```bash
echo "test" > /root/test.txt
```

Normal User Permission Error পাবে।

সঠিক Privileged Pattern—

```bash
echo "test" | sudo tee /root/test.txt > /dev/null
```

---

# 110. Common Error: No Space Left

Redirect Save না হলে—

```bash
df -h
df -i
```

Check করুন।

---

# 111. Common Error: Read-only File System

```bash
findmnt
mount
dmesg | tail
```

না বুঝে Remount করবেন না।

---

# 112. Common Error: Empty Output

সম্ভাব্য কারণ—

- Pattern Match হয়নি
- Command stdout নয়, stderr দিয়েছে
- Permission Problem
- Input File Empty
- Pipeline Filter সব Line বাদ দিয়েছে

Check—

```bash
echo $?
wc -l input.txt
command 2>&1 | head
```

---

# 113. Common Error: Log File Empty

Command চলার আগে Shell File Truncate করেছে কি না দেখুন।

বিশেষ করে—

```bash
command reading-file > same-file
```

Pattern এড়িয়ে চলুন।

---

# 114. Redirection Troubleshooting Flow

```text
Check Command Alone
       ↓
Identify stdout/stderr
       ↓
Check Destination Path
       ↓
Check Permission
       ↓
Check Disk Space
       ↓
Check Redirection Order
       ↓
Check Exit Status
```

---

# 115. Practical Lab 01: stdout

```bash
mkdir -p "$HOME/Linux-Basic/Module11/Labs"
cd "$HOME/Linux-Basic/Module11/Labs"

echo "Linux Basic" > output.txt
cat output.txt
```

---

# 116. Practical Lab 02: Append

```bash
echo "Module 11" >> output.txt
date >> output.txt
cat output.txt
```

---

# 117. Practical Lab 03: stdin

```bash
printf "one\ntwo\nthree\n" > lines.txt
wc -l < lines.txt
```

---

# 118. Practical Lab 04: stderr

```bash
ls /invalid-path 2> error.log
cat error.log
```

---

# 119. Practical Lab 05: stdout ও stderr আলাদা

```bash
find /etc -maxdepth 2 -name "*.conf" > found.txt 2> find-errors.txt
wc -l found.txt find-errors.txt
```

---

# 120. Practical Lab 06: Combined Log

```bash
{
    echo "Valid output"
    ls /etc/hosts
    ls /invalid-path
} > combined.log 2>&1

cat combined.log
```

---

# 121. Practical Lab 07: Pipe

```bash
printf "ERROR\nINFO\nERROR\nWARNING\n" > events.txt
grep "ERROR" events.txt | sort | uniq -c
```

---

# 122. Practical Lab 08: `tee`

```bash
grep "ERROR" events.txt | tee errors.txt
cat errors.txt
```

---

# 123. Practical Lab 09: Command Chaining

```bash
mkdir test-dir && cd test-dir && pwd
cd /invalid-path || echo "Could not change directory"
date; whoami; hostname
```

---

# 124. Practical Lab 10: Redirection Order

```bash
{
    echo "stdout message"
    echo "stderr message" >&2
} > correct.log 2>&1
```

তারপর—

```bash
cat correct.log
```

---

# 125. Practical Lab 11: Root-style Tee Lab

System File পরিবর্তন না করে `/tmp` ব্যবহার করুন—

```bash
echo "first line" | tee /tmp/module11-test.txt
echo "second line" | tee -a /tmp/module11-test.txt
cat /tmp/module11-test.txt
```

---

# 126. Practical Lab 12: Timestamped Report

```bash
report="system-report-$(date +%Y%m%d-%H%M%S).txt"

{
    echo "=== Date ==="
    date
    echo "=== Hostname ==="
    hostname
    echo "=== Kernel ==="
    uname -a
    echo "=== Disk ==="
    df -h
} > "$report" 2>&1

echo "Created: $report"
```

---

# 127. Practice Tasks

1. `stdin`, `stdout`, `stderr` ব্যাখ্যা করুন।
2. File Descriptor 0, 1 ও 2 লিখুন।
3. `>` ও `>>`-এর পার্থক্য দেখান।
4. stdout ও stderr আলাদা File-এ Save করুন।
5. stdout ও stderr একই File-এ Save করুন।
6. Pipe দিয়ে Error Line Count করুন।
7. `tee` দিয়ে Output Screen ও File-এ রাখুন।
8. `&&`, `||`, `;` তুলনা করুন।
9. Redirection Order-এর দুইটি Example চালান।
10. একটি Timestamped System Report তৈরি করুন।

---

# 128. Important Terms

| Term | অর্থ |
|---|---|
| stdin | Standard Input |
| stdout | Standard Output |
| stderr | Standard Error |
| File Descriptor | Open Stream/File-এর Numeric Identifier |
| Redirection | Input/Output Destination পরিবর্তন |
| Overwrite | Existing Content Replace |
| Append | File-এর শেষে যোগ |
| Pipe | এক Command-এর Output অন্য Command-এর Input |
| `tee` | Screen ও File—দুই জায়গায় Output |
| Here Document | Multiline Input |
| Here String | Single String Input |
| `/dev/null` | Discard Device |
| `noclobber` | Overwrite Protection |
| `pipefail` | Pipeline Failure Detection |
| Subshell | Child Shell Environment |
| Exit Status | Command Success/Failure Code |
| Logging | Command/Event Record |
| File Descriptor 0 | stdin |
| File Descriptor 1 | stdout |
| File Descriptor 2 | stderr |

---

# 129. Module Summary

এই মডিউলে আমরা শিখেছি—

- stdin-এর File Descriptor 0
- stdout-এর File Descriptor 1
- stderr-এর File Descriptor 2
- `>` Output Overwrite করে
- `>>` Output Append করে
- `<` File থেকে Input নেয়
- `2>` Error Redirect করে
- `2>&1` stderr-কে stdout-এর Destination-এ পাঠায়
- Redirection Order Result পরিবর্তন করতে পারে
- `|` stdout অন্য Command-এর stdin-এ পাঠায়
- `|&` stdout ও stderr Pipe করতে পারে
- `tee` Screen ও File—দুই জায়গায় Output রাখে
- `&&` Success হলে পরের Command চালায়
- `||` Failure হলে পরের Command চালায়
- `;` সব অবস্থায় পরের Command চালায়
- `/dev/null` Output Discard করে
- `pipefail` Pipeline Failure শনাক্ত করতে সাহায্য করে
- Same File-এ Read ও Redirect করলে Data Truncate হতে পারে
- Timestamped Log ও Safe Temporary File Professional Practice

---

# 130. Multiple Choice Questions

## MCQ 01

Standard Input-এর File Descriptor কত?

A. 0  
B. 1  
C. 2  
D. 3  

**সঠিক উত্তর:** A. 0

---

## MCQ 02

Standard Output-এর File Descriptor কত?

A. 0  
B. 1  
C. 2  
D. 4  

**সঠিক উত্তর:** B. 1

---

## MCQ 03

Standard Error-এর File Descriptor কত?

A. 0  
B. 1  
C. 2  
D. 5  

**সঠিক উত্তর:** C. 2

---

## MCQ 04

Existing File Overwrite করে কোন Operator?

A. `>`  
B. `>>`  
C. `<`  
D. `|`  

**সঠিক উত্তর:** A. `>`

---

## MCQ 05

File-এর শেষে Output যোগ করে কোন Operator?

A. `>`  
B. `>>`  
C. `2>`  
D. `&>`  

**সঠিক উত্তর:** B. `>>`

---

## MCQ 06

Error Output File-এ পাঠাতে কোন Syntax ব্যবহৃত হয়?

A. `1>`  
B. `2>`  
C. `0>`  
D. `<2`  

**সঠিক উত্তর:** B. `2>`

---

## MCQ 07

এক Command-এর Output অন্য Command-এর Input-এ পাঠায় কোন Operator?

A. `|`  
B. `;`  
C. `&`  
D. `#`  

**সঠিক উত্তর:** A. `|`

---

## MCQ 08

Output একই সঙ্গে Screen ও File-এ রাখে কোন Command?

A. `tee`  
B. `touch`  
C. `tail`  
D. `tr`  

**সঠিক উত্তর:** A. `tee`

---

## MCQ 09

প্রথম Command সফল হলে পরের Command চালায় কোন Operator?

A. `&&`  
B. `||`  
C. `;`  
D. `>>`  

**সঠিক উত্তর:** A. `&&`

---

## MCQ 10

Output Discard করতে কোন Device ব্যবহার করা হয়?

A. `/dev/null`  
B. `/dev/sda`  
C. `/proc/null`  
D. `/tmp/null`  

**সঠিক উত্তর:** A. `/dev/null`

---

# 131. Interview Questions and Answers

## Interview Question 01: stdin, stdout ও stderr কী?

**উত্তর:**  
stdin Process-এর Standard Input Stream, stdout Normal Output Stream এবং stderr Error বা Diagnostic Output Stream। এদের File Descriptor যথাক্রমে 0, 1 ও 2।

---

## Interview Question 02: `>` ও `>>`-এর পার্থক্য কী?

**উত্তর:**  
`>` Existing File Overwrite বা নতুন File তৈরি করে। `>>` Existing Content রেখে File-এর শেষে নতুন Output Append করে।

---

## Interview Question 03: `2>&1` কী বোঝায়?

**উত্তর:**  
এটি File Descriptor 2, অর্থাৎ stderr-কে File Descriptor 1, অর্থাৎ stdout বর্তমানে যেখানে যাচ্ছে সেখানে পাঠায়।

---

## Interview Question 04: Redirection Order কেন গুরুত্বপূর্ণ?

**উত্তর:**  
Shell Redirection বাম থেকে ডানে Process করে। `> file 2>&1` stdout ও stderr দুটো File-এ পাঠায়, কিন্তু `2>&1 > file`-এ stderr আগের stdout Destination, সাধারণত Terminal-এ থাকতে পারে।

---

## Interview Question 05: Pipe কীভাবে কাজ করে?

**উত্তর:**  
Pipe `|` বাম পাশের Command-এর stdout ডান পাশের Command-এর stdin হিসেবে পাঠায়। Defaultভাবে stderr Pipe হয় না।

---

## Interview Question 06: `tee` কেন ব্যবহার করা হয়?

**উত্তর:**  
`tee` stdin থেকে Data নিয়ে একই সঙ্গে Terminal-এ দেখায় এবং এক বা একাধিক File-এ লিখে। Logging ও Pipeline Output Save করার জন্য এটি কার্যকর।

---

## Interview Question 07: `sudo echo ... > file` কেন কাজ নাও করতে পারে?

**উত্তর:**  
`sudo` শুধু `echo` Command-কে Privilege দেয়, কিন্তু `>` Redirection Current Shell করে। তাই Protected File-এ লেখার জন্য `echo ... | sudo tee file` ব্যবহার করা যায়।

---

## Interview Question 08: `&&`, `||` ও `;`-এর পার্থক্য কী?

**উত্তর:**  
`&&` আগের Command সফল হলে, `||` আগের Command ব্যর্থ হলে এবং `;` আগের Result যাই হোক পরের Command চালায়।

---

## Interview Question 09: `pipefail` কী?

**উত্তর:**  
Bash-এর `set -o pipefail` Option Pipeline-এর কোনো Command Fail করলে Pipeline-কে Failure হিসেবে ধরতে সাহায্য করে। Defaultভাবে সাধারণত শেষ Command-এর Exit Status Return হয়।

---

## Interview Question 10: Redirection-এ Data Loss কীভাবে এড়াবেন?

**উত্তর:**  
Destination File আগে Check, Backup, `noclobber`, Temporary File, Append প্রয়োজন হলে `>>`, Same Input/Output File এড়িয়ে চলা এবং Command Result Verify করতে হবে।

---

# 132. Final Review Questions

1. Standard Stream কয়টি এবং কী কী?
2. File Descriptor 0, 1 ও 2 কী বোঝায়?
3. `>` ও `>>`-এর পার্থক্য কী?
4. `<` কীভাবে কাজ করে?
5. stderr আলাদা File-এ কীভাবে Save করবেন?
6. stdout ও stderr এক File-এ কীভাবে রাখবেন?
7. `2>&1` কী?
8. Pipe ও `tee`-এর পার্থক্য কী?
9. `&&`, `||` ও `;` কখন ব্যবহার করবেন?
10. Redirection Data Loss কীভাবে এড়াবেন?

---

# ✅ Module Completion Checklist

- [ ] stdin, stdout ও stderr বুঝি
- [ ] File Descriptor 0, 1 ও 2 জানি
- [ ] `>` দিয়ে Output Redirect করতে পারি
- [ ] `>>` দিয়ে Append করতে পারি
- [ ] `<` দিয়ে Input Redirect করতে পারি
- [ ] `2>` দিয়ে Error Redirect করতে পারি
- [ ] stdout ও stderr Merge করতে পারি
- [ ] Redirection Order বুঝি
- [ ] Pipe ব্যবহার করতে পারি
- [ ] `tee` ব্যবহার করতে পারি
- [ ] `&&`, `||` ও `;` ব্যবহার করতে পারি
- [ ] `/dev/null` বুঝি
- [ ] `pipefail`-এর Basic ধারণা জানি
- [ ] Here Document ব্যবহার করতে পারি
- [ ] Timestamped Log তৈরি করতে পারি
- [ ] Common Redirection Error Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 12: File Permissions and Ownership

পরবর্তী মডিউলে আমরা শিখব—

- Linux Permission Model
- User, Group ও Others
- Read, Write ও Execute
- `ls -l` Permission পড়া
- `chmod`
- Symbolic ও Numeric Permission
- `chown`
- `chgrp`
- `umask`
- SUID, SGID ও Sticky Bit
- Permission Troubleshooting

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../10_module/10_module.md) | [Next Module ⏩](../12_module/12_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../10_module/10_module.md) | [Next Module ⏩](../12_module/12_module.md)

</div>
