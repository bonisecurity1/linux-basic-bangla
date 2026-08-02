# Module 10: Working with Text

<div align="center">

## 🔎 Linux Text Processing

### `grep`, `sort`, `uniq`, `cut`, `tr`, `sed`, `awk`, `paste`, `join` ও Log Parsing

**Course:** Linux Basic  
**Module:** 10  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux-এ Configuration, Log, CSV, Report, Command Output এবং Application Data-এর বড় অংশ Text আকারে থাকে। তাই Text Search, Filter, Sort, Count, Column Extract এবং Replace করা Linux User ও System Administrator-এর গুরুত্বপূর্ণ Skill।

এই মডিউলে আমরা শিখব—

- Text Processing কী
- Standard Input ও Output-এর Basic ধারণা
- `grep` দিয়ে Text Search
- Case-insensitive Search
- Line Number ও Match Count
- Regular Expression-এর Basic
- `sort` দিয়ে Data Sort
- `uniq` দিয়ে Duplicate Handle
- `cut` দিয়ে Column Extract
- `tr` দিয়ে Character Translate
- `sed` দিয়ে Search, Print ও Replace
- `awk` দিয়ে Field-based Processing
- `paste` ও `join`
- Log Parsing
- Basic Report Generation
- Safe Text Transformation

---

# 🎯 Learning Objectives

এই মডিউল শেষ করার পর আপনি—

- Text Filter ও Search করতে পারবেন
- `grep`-এর গুরুত্বপূর্ণ Option ব্যবহার করতে পারবেন
- Basic Regular Expression বুঝতে পারবেন
- Text ও Number Sort করতে পারবেন
- Duplicate Line Count করতে পারবেন
- Delimiter-based Column Extract করতে পারবেন
- Character Replace ও Delete করতে পারবেন
- `sed` দিয়ে Text Replace করতে পারবেন
- `awk` দিয়ে Field-based Report তৈরি করতে পারবেন
- দুই File-এর Data Combine করতে পারবেন
- Log File থেকে গুরুত্বপূর্ণ তথ্য বের করতে পারবেন
- Original File পরিবর্তনের আগে Backup নিতে পারবেন

---

# 1. Text Processing কী?

Text Processing হলো Text Data থেকে প্রয়োজনীয় তথ্য খোঁজা, Filter করা, Sort করা, পরিবর্তন করা এবং Report তৈরি করার প্রক্রিয়া।

উদাহরণ—

- Log থেকে Error খোঁজা
- User List থেকে Username বের করা
- CSV থেকে নির্দিষ্ট Column নেওয়া
- Duplicate IP Count করা
- Configuration-এ একটি Value খোঁজা
- Report Sort করা
- String Replace করা

---

# 2. Linux Text Tool কেন শক্তিশালী?

Linux Command ছোট ছোট নির্দিষ্ট কাজ করে।

একাধিক Command Pipe দিয়ে যুক্ত করলে জটিল Text Processing করা যায়।

উদাহরণ—

```bash
grep "ERROR" app.log | sort | uniq -c
```

এখানে—

1. `grep` Error Line Filter করে
2. `sort` Line Sort করে
3. `uniq -c` Duplicate Count করে

---

# 3. Sample File তৈরি

এই মডিউলের Practice-এর জন্য—

```bash
cat > employees.csv <<'EOF'
101,Karim,IT,75000
102,Rahim,HR,55000
103,Salma,IT,80000
104,Nadia,Finance,65000
105,Hasan,IT,60000
106,Mita,HR,58000
EOF
```

আরেকটি Log File—

```bash
cat > app.log <<'EOF'
2026-08-02 09:00:01 INFO Service started
2026-08-02 09:01:12 WARNING High memory usage
2026-08-02 09:02:20 ERROR Database connection failed
2026-08-02 09:03:10 INFO User login successful
2026-08-02 09:04:00 ERROR Database connection failed
2026-08-02 09:05:15 WARNING Disk usage above 80 percent
EOF
```

---

# 4. `grep` Command

`grep` Text Search ও Filter করতে ব্যবহৃত হয়।

```bash
grep "ERROR" app.log
```

শুধু `ERROR` থাকা Line দেখাবে।

---

# 5. Case-sensitive Search

Default `grep` Case-sensitive।

```bash
grep "error" app.log
```

`ERROR` Match নাও করতে পারে।

---

# 6. Case-insensitive Search

```bash
grep -i "error" app.log
```

`ERROR`, `Error`, `error`—সব Match করবে।

---

# 7. Line Numberসহ Search

```bash
grep -n "ERROR" app.log
```

Output—

```text
3:2026-08-02 09:02:20 ERROR Database connection failed
5:2026-08-02 09:04:00 ERROR Database connection failed
```

---

# 8. Match Count

```bash
grep -c "ERROR" app.log
```

Match করা Line-এর সংখ্যা দেখাবে।

---

# 9. Invert Match

Pattern নেই এমন Line—

```bash
grep -v "INFO" app.log
```

---

# 10. Whole Word Match

```bash
grep -w "IT" employees.csv
```

শুধু সম্পূর্ণ Word Match করার চেষ্টা করে।

Delimiter ও Character Definition-এর কারণে CSV-তে Behaviour বুঝে ব্যবহার করতে হবে।

---

# 11. Exact Line Match

```bash
grep -x "exact text" file.txt
```

পুরো Line Pattern-এর সমান হলে Match করবে।

---

# 12. Multiple Pattern

```bash
grep -e "ERROR" -e "WARNING" app.log
```

অথবা Extended Regex—

```bash
grep -E "ERROR|WARNING" app.log
```

---

# 13. Pattern File

Patterns একটি File-এ—

```bash
printf "ERROR\nWARNING\n" > patterns.txt
grep -f patterns.txt app.log
```

---

# 14. Recursive Search

Directory-এর সব File-এ Search—

```bash
grep -r "Listen" /etc/apache2
```

Line Numberসহ—

```bash
grep -rn "Listen" /etc/apache2
```

---

# 15. File Name দেখানো

শুধু Matching File Name—

```bash
grep -rl "ERROR" logs/
```

No-match File Name—

```bash
grep -rL "ERROR" logs/
```

---

# 16. Context Line

Match-এর আগে ২ Line—

```bash
grep -B 2 "ERROR" app.log
```

পরে ২ Line—

```bash
grep -A 2 "ERROR" app.log
```

আগে ও পরে—

```bash
grep -C 2 "ERROR" app.log
```

---

# 17. Color Highlight

```bash
grep --color=auto "ERROR" app.log
```

অনেক Distribution-এ Default Alias থাকতে পারে।

---

# 18. Binary File Handling

Binary File-এ `grep` অস্বাভাবিক Output দিতে পারে।

আগে Check—

```bash
file filename
```

Text হিসেবে Force—

```bash
grep -a "text" filename
```

সতর্কভাবে ব্যবহার করুন।

---

# 19. Basic Regular Expression

Regular Expression বা Regex Pattern Match-এর নিয়ম।

প্রধান Symbol—

| Symbol | অর্থ |
|---|---|
| `^` | Line-এর শুরু |
| `$` | Line-এর শেষ |
| `.` | যেকোনো একটি Character |
| `*` | আগের Pattern Zero বা More |
| `[abc]` | একটি Character Set |
| `[^abc]` | Set ছাড়া Character |
| `[0-9]` | Digit Range |
| `\{n\}` | নির্দিষ্ট Repeat, Basic Regex |
| `+` | One or More, Extended Regex |
| `?` | Zero or One, Extended Regex |
| `|` | OR, Extended Regex |

---

# 20. Line Start Match

```bash
grep "^2026" app.log
```

`2026` দিয়ে শুরু হওয়া Line।

---

# 21. Line End Match

```bash
grep "failed$" app.log
```

`failed` দিয়ে শেষ হওয়া Line।

---

# 22. Empty Line

```bash
grep "^$" file.txt
```

Blank Line দেখাবে।

Non-empty Line—

```bash
grep -v "^$" file.txt
```

---

# 23. Digit Search

```bash
grep -E "[0-9]+" file.txt
```

এক বা একাধিক Digit থাকা Line।

---

# 24. IP Address-এর Basic Pattern

```bash
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log
```

এটি Basic Extraction, কিন্তু 0–255 Range সম্পূর্ণ Validate করে না।

---

# 25. শুধু Match Print

```bash
grep -o "ERROR" app.log
```

পুরো Line নয়, শুধু Matching অংশ দেখায়।

---

# 26. `sort` Command

Text Line Sort করে।

```bash
sort names.txt
```

Default সাধারণত Lexicographic Sort।

---

# 27. Reverse Sort

```bash
sort -r names.txt
```

---

# 28. Numeric Sort

```bash
sort -n numbers.txt
```

`10` ও `2`-এর সঠিক Numeric Order নিশ্চিত করে।

---

# 29. Human-readable Size Sort

```bash
sort -h sizes.txt
```

উদাহরণ Value—

```text
10K
2M
1G
```

---

# 30. Unique Sort Output

```bash
sort -u names.txt
```

Sort করে Duplicate Remove করে।

---

# 31. Field অনুযায়ী Sort

CSV Salary Column অনুযায়ী—

```bash
sort -t, -k4,4n employees.csv
```

এখানে—

- `-t,` = Comma Delimiter
- `-k4,4` = 4th Field
- `n` = Numeric

---

# 32. Descending Numeric Sort

```bash
sort -t, -k4,4nr employees.csv
```

উচ্চ Salary আগে।

---

# 33. Month Sort

```bash
sort -M months.txt
```

Month Name অনুযায়ী Sort করতে পারে।

---

# 34. Version Sort

```bash
sort -V versions.txt
```

উদাহরণ—

```text
version1
version2
version10
```

Natural Version Order-এ Sort করে।

---

# 35. Output File

```bash
sort employees.csv -o employees-sorted.csv
```

## গুরুত্বপূর্ণ সতর্কতা

এটি নিরাপদ—

```bash
sort file.txt -o file.txt
```

কিন্তু সাধারণ Redirect—

```bash
sort file.txt > file.txt
```

Shell আগে File Truncate করতে পারে, ফলে Data হারাতে পারেন।

---

# 36. `uniq` Command

Adjacent Duplicate Line Handle করে।

```bash
uniq names.txt
```

## গুরুত্বপূর্ণ

Duplicate Line পাশাপাশি না থাকলে `uniq` সব Duplicate Remove করবে না।

তাই সাধারণ Pattern—

```bash
sort names.txt | uniq
```

---

# 37. Duplicate Count

```bash
sort names.txt | uniq -c
```

প্রতিটি Unique Line কতবার আছে দেখায়।

---

# 38. শুধু Duplicate

```bash
sort names.txt | uniq -d
```

---

# 39. শুধু Unique Line

```bash
sort names.txt | uniq -u
```

---

# 40. Case-insensitive `uniq`

```bash
sort -f names.txt | uniq -i
```

---

# 41. Log Error Count

```bash
grep "ERROR" app.log | cut -d' ' -f4- | sort | uniq -c
```

একই Error Message কতবার হয়েছে দেখাতে পারে।

---

# 42. `cut` Command

Line থেকে Character বা Field বের করতে ব্যবহৃত হয়।

---

# 43. Character Position

```bash
cut -c 1-10 app.log
```

প্রথম ১০ Character।

---

# 44. Delimiter-based Field

```bash
cut -d, -f2 employees.csv
```

দ্বিতীয় Column, অর্থাৎ Name।

---

# 45. Multiple Field

```bash
cut -d, -f2,3 employees.csv
```

Name ও Department।

---

# 46. Field Range

```bash
cut -d, -f2-4 employees.csv
```

২ থেকে ৪ নম্বর Field।

---

# 47. `/etc/passwd` থেকে Username

```bash
cut -d: -f1 /etc/passwd
```

Colon Delimiter ব্যবহার করে প্রথম Field।

---

# 48. Delimiter ছাড়া Line বাদ

```bash
cut -d, -f2 -s file.csv
```

`-s` Delimiter না থাকা Line Suppress করে।

---

# 49. `tr` Command

Character Translate, Replace বা Delete করে।

`tr` File Name Argument নেয় না; Standard Input থেকে পড়ে।

---

# 50. Lowercase থেকে Uppercase

```bash
echo "linux basic" | tr 'a-z' 'A-Z'
```

Output—

```text
LINUX BASIC
```

---

# 51. Uppercase থেকে Lowercase

```bash
echo "LINUX" | tr 'A-Z' 'a-z'
```

---

# 52. Character Replace

```bash
echo "a,b,c" | tr ',' ':'
```

Output—

```text
a:b:c
```

---

# 53. Character Delete

```bash
echo "Phone: 017-123-456" | tr -d '-'
```

---

# 54. Repeated Space Compress

```bash
echo "Linux     Basic" | tr -s ' '
```

Output—

```text
Linux Basic
```

---

# 55. Newline to Comma

```bash
printf "one\ntwo\nthree\n" | tr '\n' ','
```

---

# 56. `sed` Command

`sed`-এর পূর্ণরূপ—

> Stream Editor

Text Stream Search, Print, Delete, Replace ও Transform করতে ব্যবহৃত হয়।

---

# 57. নির্দিষ্ট Line Print

```bash
sed -n '3p' app.log
```

শুধু ৩ নম্বর Line।

---

# 58. Line Range Print

```bash
sed -n '2,5p' app.log
```

---

# 59. Pattern Match Print

```bash
sed -n '/ERROR/p' app.log
```

---

# 60. Text Replace

```bash
sed 's/ERROR/CRITICAL/' app.log
```

প্রতিটি Line-এর প্রথম `ERROR` Replace করে Output দেখায়।

Original File পরিবর্তন করে না।

---

# 61. Global Replace

```bash
sed 's/error/issue/g' file.txt
```

এক Line-এর সব Match Replace করে।

---

# 62. Case-insensitive Replace

GNU sed-এ—

```bash
sed 's/error/issue/gi' file.txt
```

সব Platform-এ Option একই নাও হতে পারে।

---

# 63. In-place Edit

```bash
sed -i 's/old/new/g' file.txt
```

Original File পরিবর্তন করে।

> Backup ছাড়া Production File-এ `sed -i` চালাবেন না।

---

# 64. In-place Backup

GNU sed—

```bash
sed -i.bak 's/old/new/g' file.txt
```

Original Version `file.txt.bak` হিসেবে থাকে।

---

# 65. নির্দিষ্ট Line Delete

Output থেকে ৩ নম্বর Line বাদ—

```bash
sed '3d' file.txt
```

Original পরিবর্তন হয় না।

---

# 66. Blank Line Delete

```bash
sed '/^$/d' file.txt
```

---

# 67. Comment Line বাদ

```bash
sed '/^[[:space:]]*#/d' config.conf
```

Whitespace-এর পর `#` দিয়ে শুরু হওয়া Line বাদ দেয়।

---

# 68. Comment ও Blank বাদ

```bash
sed '/^[[:space:]]*#/d; /^[[:space:]]*$/d' config.conf
```

Effective Configuration Review-এ কাজে লাগে।

---

# 69. Line Insert

GNU sed Example—

```bash
sed '2i\New line' file.txt
```

২ নম্বর Line-এর আগে Insert।

---

# 70. Line Append

```bash
sed '2a\New line' file.txt
```

২ নম্বর Line-এর পরে Append।

---

# 71. `awk` Command

`awk` Field-based Text Processing ও Report তৈরির শক্তিশালী Tool।

Default Field Separator হলো Whitespace।

---

# 72. পুরো Line Print

```bash
awk '{print $0}' app.log
```

`$0` পুরো Line।

---

# 73. প্রথম Field

```bash
awk '{print $1}' app.log
```

Date দেখাবে।

---

# 74. একাধিক Field

```bash
awk '{print $1, $2, $3}' app.log
```

---

# 75. CSV Field Separator

```bash
awk -F, '{print $2, $3}' employees.csv
```

Name ও Department।

---

# 76. Custom Output

```bash
awk -F, '{print "Name:", $2, "| Department:", $3}' employees.csv
```

---

# 77. Pattern Match

```bash
awk '/ERROR/ {print}' app.log
```

---

# 78. Field Condition

IT Department—

```bash
awk -F, '$3=="IT" {print $2, $4}' employees.csv
```

---

# 79. Numeric Condition

Salary 60000-এর বেশি—

```bash
awk -F, '$4>60000 {print $2, $4}' employees.csv
```

---

# 80. Sum

```bash
awk -F, '{sum += $4} END {print "Total Salary:", sum}' employees.csv
```

---

# 81. Average

```bash
awk -F, '{sum += $4; count++} END {print "Average:", sum/count}' employees.csv
```

---

# 82. Record Number

```bash
awk '{print NR, $0}' app.log
```

`NR` Current Record Number।

---

# 83. Number of Fields

```bash
awk '{print NF}' app.log
```

`NF` Current Line-এর Field Count।

শেষ Field—

```bash
awk '{print $NF}' app.log
```

---

# 84. BEGIN ও END

```bash
awk 'BEGIN {print "Report Start"} {print $0} END {print "Report End"}' app.log
```

---

# 85. Department Count

```bash
awk -F, '{count[$3]++} END {for (d in count) print d, count[d]}' employees.csv
```

---

# 86. Maximum Salary

```bash
awk -F, 'BEGIN {max=0} $4>max {max=$4; name=$2} END {print name, max}' employees.csv
```

---

# 87. `sed` ও `awk` তুলনা

| Tool | ভালো ব্যবহার |
|---|---|
| `sed` | Search, Replace, Delete, Line Transformation |
| `awk` | Field Processing, Calculation, Report |
| `grep` | Pattern Search ও Filter |
| `cut` | Simple Fixed Field Extraction |

---

# 88. `paste` Command

দুই বা একাধিক File Line-by-line পাশাপাশি যুক্ত করে।

```bash
paste names.txt departments.txt
```

Default Delimiter Tab।

---

# 89. Custom Delimiter

```bash
paste -d, names.txt departments.txt
```

Comma Delimiter।

---

# 90. Serial Mode

```bash
paste -s names.txt
```

সব Line এক Line-এ যুক্ত করতে পারে।

---

# 91. `join` Command

Common Field-এর ভিত্তিতে দুই Sorted File Join করে।

File 1—

```text
101 Karim
102 Rahim
103 Salma
```

File 2—

```text
101 IT
102 HR
103 IT
```

Join—

```bash
join file1.txt file2.txt
```

---

# 92. `join`-এর শর্ত

- Join Field অনুযায়ী File Sort থাকা উচিত
- Default প্রথম Field
- Delimiter ঠিক করতে হতে পারে

CSV Example—

```bash
join -t, -1 1 -2 1 file1.csv file2.csv
```

---

# 93. `comm` Command

দুই Sorted File Compare করে।

```bash
comm file1.txt file2.txt
```

তিন Column—

1. শুধু File 1
2. শুধু File 2
3. উভয় File

---

# 94. শুধু Common Line

```bash
comm -12 file1.txt file2.txt
```

---

# 95. `tee` Command

Output Screen-এ দেখায় এবং File-এও লিখে।

```bash
grep "ERROR" app.log | tee errors.txt
```

Append—

```bash
grep "WARNING" app.log | tee -a alerts.txt
```

---

# 96. Pipeline Example

```bash
grep -E "ERROR|WARNING" app.log | sort | uniq -c
```

---

# 97. Top Error Messages

```bash
grep "ERROR" app.log \
  | cut -d' ' -f4- \
  | sort \
  | uniq -c \
  | sort -nr
```

---

# 98. Top Login IP Example

ধরুন Log-এর শেষে IP আছে—

```bash
awk '{print $NF}' auth.log | sort | uniq -c | sort -nr | head
```

Output Validate করতে হবে, কারণ সব Line Format একই নাও হতে পারে।

---

# 99. `/etc/passwd` Report

Username ও Shell—

```bash
awk -F: '{print $1, $7}' /etc/passwd
```

UID 1000 বা বেশি—

```bash
awk -F: '$3>=1000 {print $1, $3, $7}' /etc/passwd
```

System অনুযায়ী UID Policy ভিন্ন হতে পারে।

---

# 100. Listening Port Filter

```bash
ss -tulpn | grep LISTEN
```

শুধু Output Filter; Network Command বিস্তারিত Networking Module-এ থাকবে।

---

# 101. Disk Usage Sort

```bash
du -sh ./* 2>/dev/null | sort -h
```

বড় থেকে ছোট—

```bash
du -sh ./* 2>/dev/null | sort -hr
```

---

# 102. Process Memory Sort

```bash
ps aux --sort=-%mem | head
```

Text Processing ও Tool-specific Sort একসঙ্গে ব্যবহৃত।

---

# 103. CSV-এর সীমাবদ্ধতা

Simple `cut -d,` বা `awk -F,` Quoted Comma সঠিকভাবে Handle নাও করতে পারে।

উদাহরণ—

```text
101,"Karim, Ahmed",IT,75000
```

Professional CSV Parsing-এর জন্য Python, `csvkit` বা Proper CSV Library ভালো।

---

# 104. Log Format বুঝুন

Text Parsing-এর আগে—

- Field Order
- Delimiter
- Timestamp Format
- Optional Field
- Multiline Event
- Encoding

বুঝতে হবে।

---

# 105. Fixed Format ধরে নেওয়ার ঝুঁকি

সব Log Line একই Format-এর নাও হতে পারে।

তাই Sample Review—

```bash
head -n 20 app.log
tail -n 20 app.log
```

তারপর Parser তৈরি করুন।

---

# 106. Original File পরিবর্তন না করা

প্রথমে শুধু Output দেখুন—

```bash
sed 's/old/new/g' file.txt
```

Result ঠিক হলে Backup নিয়ে `-i` ব্যবহার করুন।

---

# 107. Backup Workflow

```bash
cp -a file.txt "file.txt.$(date +%Y%m%d-%H%M%S).bak"
sed -i 's/old/new/g' file.txt
diff -u file.txt.*.bak file.txt
```

সঠিক Backup File Name নির্বাচন করুন।

---

# 108. Locale ও Sort

`sort` Result Locale অনুযায়ী পরিবর্তিত হতে পারে।

Predictable Byte Order—

```bash
LC_ALL=C sort file.txt
```

Script ও Automation-এ গুরুত্বপূর্ণ।

---

# 109. Case-insensitive Sort

```bash
sort -f names.txt
```

---

# 110. Stable Sort

```bash
sort -s -k2,2 file.txt
```

Equal Key-এর Original Order Preserve করে।

---

# 111. Header Preserve

CSV Header থাকলে—

```bash
{
    head -n 1 employees.csv
    tail -n +2 employees.csv | sort -t, -k4,4nr
}
```

এতে Header প্রথমে থাকে।

---

# 112. Null-delimited Data

File Name-এ Space বা Newline থাকলে Null-delimited Processing নিরাপদ।

উদাহরণ—

```bash
find . -type f -print0 | sort -z
```

Advanced Script-এ গুরুত্বপূর্ণ।

---

# 113. Dangerous Parsing

```bash
for file in $(ls)
```

Space ও Newline-যুক্ত File Name ভেঙে যেতে পারে।

ভালো Pattern—

```bash
for file in ./*; do
    printf '%s\n' "$file"
done
```

---

# 114. Sensitive Data Filtering

Log Share করার আগে Password, Token, Email বা IP Mask করতে হতে পারে।

উদাহরণ Concept—

```bash
sed -E 's/[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/[REDACTED-IP]/g' log.txt
```

এটি Simple Pattern; সব IP Format Validate করে না।

Original Evidence পরিবর্তন করবেন না। Sanitized Copy তৈরি করুন।

---

# 115. Evidence Handling

Security Investigation-এ—

1. Original Log Read-only রাখুন
2. Hash নিন
3. Working Copy তৈরি করুন
4. Working Copy-তে Filter করুন
5. Command Record করুন
6. Output Save করুন

---

# 116. Hash Example

```bash
sha256sum app.log > app.log.sha256
cp -a app.log app-working.log
```

---

# 117. Command Output Save

```bash
grep "ERROR" app.log | tee error-report.txt
```

---

# 118. Error Handling

Pattern না পেলে `grep` Exit Status সাধারণত `1` হয়।

```bash
grep "CRITICAL" app.log
echo $?
```

- `0` = Match
- `1` = No Match
- `2` বা অন্য = Error

---

# 119. `grep` Script Safety

No Match সবসময় System Error নয়।

```bash
if grep -q "ERROR" app.log; then
    echo "Error found"
else
    echo "No error found"
fi
```

---

# 120. Quiet Mode

```bash
grep -q "ERROR" app.log
```

Output দেখায় না, Exit Status দিয়ে Result দেয়।

---

# 121. Practical Lab 01: `grep`

```bash
grep "ERROR" app.log
grep -in "warning" app.log
grep -E "ERROR|WARNING" app.log
grep -c "INFO" app.log
```

---

# 122. Practical Lab 02: Regex

```bash
grep "^2026" app.log
grep "failed$" app.log
grep -E "[0-9]{2}:[0-9]{2}:[0-9]{2}" app.log
```

---

# 123. Practical Lab 03: Sort

```bash
sort employees.csv
sort -t, -k4,4n employees.csv
sort -t, -k4,4nr employees.csv
```

---

# 124. Practical Lab 04: Duplicate Count

```bash
printf "IT\nHR\nIT\nFinance\nIT\nHR\n" > departments.txt
sort departments.txt | uniq -c
```

---

# 125. Practical Lab 05: `cut`

```bash
cut -d, -f2 employees.csv
cut -d, -f2,3 employees.csv
cut -d: -f1 /etc/passwd | head
```

---

# 126. Practical Lab 06: `tr`

```bash
echo "linux basic" | tr 'a-z' 'A-Z'
echo "one,two,three" | tr ',' ':'
echo "Linux     Basic" | tr -s ' '
```

---

# 127. Practical Lab 07: `sed`

```bash
sed -n '2,4p' app.log
sed -n '/ERROR/p' app.log
sed 's/ERROR/CRITICAL/g' app.log
```

Original File পরিবর্তন করবেন না।

---

# 128. Practical Lab 08: `awk`

```bash
awk -F, '{print $2, $3}' employees.csv
awk -F, '$3=="IT" {print $2, $4}' employees.csv
awk -F, '{sum+=$4} END {print sum}' employees.csv
```

---

# 129. Practical Lab 09: Report

```bash
awk -F, '
BEGIN {print "Employee Salary Report"}
{printf "%-10s %-10s %10d\n", $2, $3, $4}
END {print "End of Report"}
' employees.csv
```

---

# 130. Practical Lab 10: Error Summary

```bash
grep "ERROR" app.log \
  | cut -d' ' -f4- \
  | sort \
  | uniq -c \
  | sort -nr \
  | tee error-summary.txt
```

---

# 131. Practice Tasks

1. `grep` দিয়ে ERROR ও WARNING আলাদা করে দেখুন।
2. Case-insensitive Search করুন।
3. `/etc/passwd` থেকে Username বের করুন।
4. Salary অনুযায়ী Employee Sort করুন।
5. Department Count বের করুন।
6. `tr` দিয়ে Comma-কে Colon করুন।
7. `sed` দিয়ে Temporary Output-এ একটি Word Replace করুন।
8. `awk` দিয়ে IT Department-এর Total Salary বের করুন।
9. দুই File `paste` দিয়ে Combine করুন।
10. Log থেকে Top Error Summary তৈরি করুন।

---

# 132. Important Terms

| Term | অর্থ |
|---|---|
| Text Processing | Text Search, Filter ও Transform |
| Pattern | Match করার নিয়ম |
| Regex | Regular Expression |
| Field | Delimiter-separated Data অংশ |
| Delimiter | Field আলাদা করার Character |
| Filter | প্রয়োজনীয় Line নির্বাচন |
| `grep` | Pattern Search |
| `sort` | Line Sort |
| `uniq` | Adjacent Duplicate Handle |
| `cut` | Column/Character Extract |
| `tr` | Character Translate/Delete |
| `sed` | Stream Editor |
| `awk` | Field Processing Language |
| `paste` | Line-by-line Merge |
| `join` | Common Field Join |
| `comm` | Sorted File Compare |
| `tee` | Screen ও File-এ Output |
| In-place Edit | Original File পরিবর্তন |
| Locale | Language/Sorting Environment |
| Exit Status | Command Result Code |

---

# 133. Module Summary

এই মডিউলে আমরা শিখেছি—

- `grep` Pattern Search ও Filter করে
- `-i`, `-n`, `-c`, `-v`, `-r` গুরুত্বপূর্ণ `grep` Option
- Regex Line Start, End, Range ও Repeat Match করতে পারে
- `sort` Text ও Number Sort করে
- `uniq` Adjacent Duplicate Handle করে
- `sort | uniq -c` Frequency Count করে
- `cut` Delimiter অনুযায়ী Field Extract করে
- `tr` Character Replace, Delete ও Squeeze করে
- `sed` Search, Print, Delete ও Replace করে
- `awk` Field, Condition, Sum, Average ও Report তৈরি করে
- `paste` File পাশাপাশি Merge করে
- `join` Common Key-এর ভিত্তিতে File যুক্ত করে
- Original File পরিবর্তনের আগে Backup ও Preview জরুরি
- Log Parsing-এর আগে Format বুঝতে হয়
- Security Evidence-এর Original Copy অপরিবর্তিত রাখা উচিত

---

# 134. Multiple Choice Questions

## MCQ 01

Text Pattern Search করতে কোন Command ব্যবহার হয়?

A. `grep`  
B. `mkdir`  
C. `chmod`  
D. `mount`  

**সঠিক উত্তর:** A. `grep`

---

## MCQ 02

Case-insensitive Search-এর Option কোনটি?

A. `-i`  
B. `-r`  
C. `-n`  
D. `-c`  

**সঠিক উত্তর:** A. `-i`

---

## MCQ 03

Numeric Sort করতে কোন Command ব্যবহার হয়?

A. `sort -n`  
B. `sort -a`  
C. `uniq -n`  
D. `cut -n`  

**সঠিক উত্তর:** A. `sort -n`

---

## MCQ 04

Duplicate Line Count করার সাধারণ Pipeline কোনটি?

A. `sort file | uniq -c`  
B. `grep file | cut -c`  
C. `cat file | rm`  
D. `awk file | mkdir`  

**সঠিক উত্তর:** A. `sort file | uniq -c`

---

## MCQ 05

Delimiter-based Column Extract করতে কোন Tool সহজ?

A. `cut`  
B. `date`  
C. `touch`  
D. `pwd`  

**সঠিক উত্তর:** A. `cut`

---

## MCQ 06

Lowercase থেকে Uppercase Convert করতে কোন Tool ব্যবহার করা যায়?

A. `tr`  
B. `join`  
C. `comm`  
D. `head`  

**সঠিক উত্তর:** A. `tr`

---

## MCQ 07

Text Replace-এর জন্য কোন Command ব্যবহৃত হয়?

A. `sed`  
B. `df`  
C. `who`  
D. `lsblk`  

**সঠিক উত্তর:** A. `sed`

---

## MCQ 08

Field-based Calculation ও Report-এর জন্য কোন Tool শক্তিশালী?

A. `awk`  
B. `tail`  
C. `uname`  
D. `cd`  

**সঠিক উত্তর:** A. `awk`

---

## MCQ 09

Output Screen ও File—দুই জায়গায় পাঠায় কোন Tool?

A. `tee`  
B. `uniq`  
C. `join`  
D. `tr`  

**সঠিক উত্তর:** A. `tee`

---

## MCQ 10

Original File পরিবর্তনের আগে কী করা উচিত?

A. Backup ও Preview  
B. Reboot  
C. Root Password Share  
D. Disk Format  

**সঠিক উত্তর:** A. Backup ও Preview

---

# 135. Interview Questions and Answers

## Interview Question 01: `grep` কী কাজে ব্যবহৃত হয়?

**উত্তর:**  
`grep` File বা Command Output থেকে Pattern Match করা Line Search ও Filter করতে ব্যবহৃত হয়। এটি Case-insensitive Search, Recursive Search, Line Number, Count এবং Context Support করে।

---

## Interview Question 02: `grep -E` কী?

**উত্তর:**  
`grep -E` Extended Regular Expression Enable করে। এতে `+`, `?`, `|` ও Parentheses-এর মতো Pattern সহজভাবে ব্যবহার করা যায়।

---

## Interview Question 03: `sort` ও `uniq` একসঙ্গে কেন ব্যবহার করা হয়?

**উত্তর:**  
`uniq` শুধু পাশাপাশি থাকা Duplicate Line শনাক্ত করে। `sort` একই Line-গুলো পাশাপাশি আনে, তারপর `uniq` Duplicate Remove বা Count করতে পারে।

---

## Interview Question 04: `cut` ও `awk`-এর পার্থক্য কী?

**উত্তর:**  
`cut` Simple Delimiter বা Character Position দিয়ে Field Extract করতে ভালো। `awk` Condition, Calculation, Formatting এবং Complex Field Processing করতে পারে।

---

## Interview Question 05: `sed` কী?

**উত্তর:**  
`sed` একটি Stream Editor, যা Text Search, Print, Delete, Insert এবং Replace করতে ব্যবহৃত হয়। Default-এ Output পরিবর্তিত দেখায়, কিন্তু `-i` ছাড়া Original File পরিবর্তন করে না।

---

## Interview Question 06: `sed -i` ব্যবহারে কী ঝুঁকি?

**উত্তর:**  
`sed -i` Original File সরাসরি পরিবর্তন করে। Pattern ভুল হলে Configuration বা Data ক্ষতিগ্রস্ত হতে পারে। তাই Backup, Preview ও Diff Review প্রয়োজন।

---

## Interview Question 07: `awk`-এ `$0`, `$1`, `NR` ও `NF` কী?

**উত্তর:**  
`$0` পুরো Line, `$1` প্রথম Field, `NR` Record Number এবং `NF` Current Line-এর Field Count বোঝায়।

---

## Interview Question 08: `paste` ও `join`-এর পার্থক্য কী?

**উত্তর:**  
`paste` একই Line Number অনুযায়ী File পাশাপাশি যুক্ত করে। `join` Common Key Field-এর ভিত্তিতে দুই Sorted File-এর Record যুক্ত করে।

---

## Interview Question 09: Log Parsing-এর আগে কী যাচাই করবেন?

**উত্তর:**  
Log Format, Delimiter, Timestamp, Field Position, Multiline Event, Encoding এবং Optional Field যাচাই করব। প্রথমে Sample Line Review করব।

---

## Interview Question 10: Security Evidence Text Process করার Best Practice কী?

**উত্তর:**  
Original File Hash করে Read-only রাখব, Working Copy তৈরি করব, Working Copy-তে Filter করব, ব্যবহৃত Command ও Output Document করব এবং Original Evidence পরিবর্তন করব না।

---

# 136. Final Review Questions

1. `grep`-এর গুরুত্বপূর্ণ Option কী কী?
2. Basic Regex-এর `^`, `$`, `.` ও `*` কী বোঝায়?
3. Numeric Sort কীভাবে করবেন?
4. Duplicate Count কীভাবে করবেন?
5. `cut` ও `awk` কখন ব্যবহার করবেন?
6. `tr` কী কাজে লাগে?
7. `sed -i` কেন সতর্কভাবে ব্যবহার করতে হয়?
8. `awk` দিয়ে Sum ও Average কীভাবে করা যায়?
9. `paste` ও `join`-এর পার্থক্য কী?
10. Log Parsing-এর আগে কী কী যাচাই করবেন?

---

# ✅ Module Completion Checklist

- [ ] `grep` দিয়ে Text Search করতে পারি
- [ ] Case-insensitive Search করতে পারি
- [ ] Line Number ও Count দেখাতে পারি
- [ ] Basic Regex বুঝি
- [ ] Text ও Number Sort করতে পারি
- [ ] Duplicate Count করতে পারি
- [ ] `cut` দিয়ে Column বের করতে পারি
- [ ] `tr` দিয়ে Character পরিবর্তন করতে পারি
- [ ] `sed` দিয়ে Text Replace করতে পারি
- [ ] In-place Edit-এর Risk বুঝি
- [ ] `awk` দিয়ে Field Filter করতে পারি
- [ ] Sum ও Average বের করতে পারি
- [ ] `paste` ও `join`-এর Basic ব্যবহার জানি
- [ ] `tee` দিয়ে Output Save করতে পারি
- [ ] Log Summary তৈরি করতে পারি
- [ ] Original File Backup নিতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 11: Input, Output and Redirection

পরবর্তী মডিউলে আমরা শিখব—

- Standard Input
- Standard Output
- Standard Error
- File Descriptor
- `>`
- `>>`
- `<`
- `2>`
- `2>&1`
- Pipe `|`
- `tee`
- Command Chaining
- Redirection Safety

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../09_module/09_module.md) | [Next Module ⏩](../11_module/11_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../09_module/09_module.md) | [Next Module ⏩](../11_module/11_module.md)

</div>
