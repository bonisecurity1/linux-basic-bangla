# Module 22: Shell Scripting Basics

<div align="center">

## 📜 Bash Shell Scripting Basics

### Shebang, Variable, Input, Condition, Loop, Function, Exit Status, Logging ও Safe Script

**Course:** Linux Basic  
**Module:** 22  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Repeated Linux Task Automation-এর জন্য Shell Script ব্যবহার করা হয়। একটি ভালো Script শুধু কাজ করলেই যথেষ্ট নয়; Error Handling, Logging, Input Validation ও Safe Defaults থাকতে হয়।

---

# 🎯 Learning Objectives

- Bash Script তৈরি ও চালাতে পারবেন
- Variable, Argument ও User Input ব্যবহার করতে পারবেন
- `if`, `case`, Loop ও Function লিখতে পারবেন
- Exit Status Handle করতে পারবেন
- Safe Bash Option ব্যবহার করতে পারবেন
- Logging ও Validation যুক্ত করতে পারবেন

---

# 1. Shell Script কী?

একটি Text File-এ ধারাবাহিক Shell Command।

Example—

```bash
#!/bin/bash
echo "Hello Linux"
```

---

# 2. Shebang

```bash
#!/bin/bash
```

কোন Interpreter Script চালাবে নির্ধারণ করে।

Portable Bash Path—

```bash
#!/usr/bin/env bash
```

---

# 3. Script তৈরি

```bash
nano hello.sh
chmod +x hello.sh
./hello.sh
```

---

# 4. Bash দিয়ে Run

```bash
bash hello.sh
```

Execute Permission প্রয়োজন নেই, তবে File Readable হতে হবে।

---

# 5. Comment

```bash
# This is a comment
```

---

# 6. Variable

```bash
name="Boni"
echo "$name"
```

Assignment-এ `=`-এর পাশে Space নয়।

---

# 7. Environment Variable

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
```

---

# 8. Read-only Variable

```bash
readonly APP_NAME="Linux Basic"
```

---

# 9. Command Substitution

```bash
today=$(date +%F)
echo "$today"
```

---

# 10. Arithmetic

```bash
a=10
b=5
sum=$((a + b))
echo "$sum"
```

---

# 11. Positional Argument

```bash
echo "Script: $0"
echo "First: $1"
echo "Second: $2"
```

---

# 12. Argument Count

```bash
echo "$#"
```

---

# 13. All Arguments

```bash
printf '%s\n' "$@"
```

`"$@"` Argument Boundary Preserve করে।

---

# 14. Process ID

```bash
echo "$$"
```

---

# 15. Last Exit Status

```bash
echo "$?"
```

---

# 16. User Input

```bash
read -r -p "Enter name: " name
echo "Hello, $name"
```

---

# 17. Secret Input

```bash
read -r -s -p "Password: " password
echo
```

Password Store/Log করবেন না।

---

# 18. `if`

```bash
if test -f file.txt; then
    echo "File exists"
fi
```

---

# 19. `[ ]`

```bash
if [ -f file.txt ]; then
    echo "Regular file"
fi
```

Bracket-এর Space জরুরি।

---

# 20. `[[ ]]`

Bash Advanced Test—

```bash
if [[ -f file.txt ]]; then
    echo "File exists"
fi
```

Word Splitting/Globbing Risk কম।

---

# 21. `else`

```bash
if [[ -d "$1" ]]; then
    echo "Directory"
else
    echo "Not directory"
fi
```

---

# 22. `elif`

```bash
if (( score >= 80 )); then
    echo "A"
elif (( score >= 60 )); then
    echo "B"
else
    echo "C"
fi
```

---

# 23. File Test

| Test | অর্থ |
|---|---|
| `-e` | Exists |
| `-f` | Regular File |
| `-d` | Directory |
| `-r` | Readable |
| `-w` | Writable |
| `-x` | Executable |
| `-s` | Non-empty |

---

# 24. String Test

```bash
[[ -z "$value" ]]
[[ -n "$value" ]]
[[ "$a" == "$b" ]]
[[ "$a" != "$b" ]]
```

---

# 25. Numeric Test

```bash
[[ "$a" -eq "$b" ]]
[[ "$a" -gt "$b" ]]
[[ "$a" -lt "$b" ]]
```

বা Bash Arithmetic—

```bash
(( a > b ))
```

---

# 26. Logical Operator

```bash
[[ -f "$file" && -r "$file" ]]
[[ "$env" == "prod" || "$env" == "stage" ]]
```

---

# 27. `case`

```bash
case "$1" in
  start) echo "Starting" ;;
  stop) echo "Stopping" ;;
  restart) echo "Restarting" ;;
  *) echo "Usage: $0 {start|stop|restart}" ;;
esac
```

---

# 28. `for` Loop

```bash
for item in one two three; do
    echo "$item"
done
```

---

# 29. File Loop

```bash
for file in ./*.txt; do
    [[ -e "$file" ]] || continue
    echo "$file"
done
```

---

# 30. C-style Loop

```bash
for ((i=1; i<=5; i++)); do
    echo "$i"
done
```

---

# 31. `while`

```bash
count=1
while (( count <= 5 )); do
    echo "$count"
    ((count++))
done
```

`set -e` Context-এ Arithmetic Exit Status বুঝুন।

---

# 32. Read File Safely

```bash
while IFS= read -r line; do
    echo "$line"
done < file.txt
```

---

# 33. `until`

```bash
until ping -c 1 server; do
    sleep 5
done
```

Infinite Loop Risk ও Timeout বিবেচনা করুন।

---

# 34. `break`

Loop বন্ধ।

---

# 35. `continue`

Current Iteration Skip।

---

# 36. Function

```bash
greet() {
    echo "Hello, $1"
}

greet "Boni"
```

---

# 37. Local Variable

```bash
my_function() {
    local name="$1"
    echo "$name"
}
```

---

# 38. Return Status

```bash
check_file() {
    [[ -f "$1" ]]
}
```

Function `return` Numeric Status দেয়, String নয়।

---

# 39. Output Capture

```bash
get_date() {
    date +%F
}

today=$(get_date)
```

---

# 40. Exit

```bash
exit 0
```

Success `0`, Error Non-zero।

---

# 41. Error Message stderr-এ

```bash
echo "Error: missing file" >&2
exit 1
```

---

# 42. Safe Options

```bash
set -Eeuo pipefail
```

- `-e`: unhandled error-এ exit
- `-u`: unset variable error
- `-o pipefail`: pipeline failure detect
- `-E`: ERR trap inheritance

সব Script-এ Blindly নয়; Behaviour বুঝুন।

---

# 43. Default Value

```bash
name=${1:-Guest}
```

---

# 44. Required Variable

```bash
: "${BACKUP_DIR:?BACKUP_DIR is required}"
```

---

# 45. Quote

সব Variable সাধারণত Quote করুন—

```bash
cp "$source" "$destination"
```

---

# 46. Temporary File

```bash
tmp_file=$(mktemp)
trap 'rm -f "$tmp_file"' EXIT
```

---

# 47. Trap

```bash
cleanup() {
    rm -f "$tmp_file"
}
trap cleanup EXIT INT TERM
```

---

# 48. Logging Function

```bash
log() {
    printf '%s %s\n' "$(date -Is)" "$*"
}
```

---

# 49. Usage Function

```bash
usage() {
    echo "Usage: $0 <source> <destination>"
}
```

---

# 50. Argument Validation

```bash
if (( $# != 2 )); then
    usage >&2
    exit 2
fi
```

---

# 51. Command Exists

```bash
command -v rsync >/dev/null 2>&1 || {
    echo "rsync not installed" >&2
    exit 1
}
```

---

# 52. Root Check

```bash
if (( EUID != 0 )); then
    echo "Run as root" >&2
    exit 1
fi
```

শুধু সত্যিই Root প্রয়োজন হলে।

---

# 53. Confirmation

```bash
read -r -p "Continue? [y/N] " reply
[[ "$reply" == [Yy] ]] || exit 0
```

Automation-এ Non-interactive Option প্রয়োজন হতে পারে।

---

# 54. Dry Run

Destructive Script-এ `--dry-run` Design করুন।

---

# 55. Lock

```bash
exec 9>/tmp/script.lock
flock -n 9 || exit 1
```

---

# 56. Timeout

```bash
timeout 30s command
```

---

# 57. Debug

```bash
bash -x script.sh
```

Script-এর মধ্যে—

```bash
set -x
set +x
```

Secret Log হতে পারে।

---

# 58. Syntax Check

```bash
bash -n script.sh
```

---

# 59. ShellCheck

```bash
shellcheck script.sh
```

Package Install প্রয়োজন।

---

# 60. Common Error: Bad Interpreter

CRLF বা Wrong Shebang।

```bash
file script.sh
head -n 1 script.sh
```

---

# 61. Common Error: Permission Denied

Execute bit, parent directory, `noexec` Mount Check।

---

# 62. Common Error: Unbound Variable

`set -u` হলে Variable আগে Set বা Default দিন।

---

# 63. Common Error: Word Splitting

Unquoted Variable—

```bash
rm $file
```

সঠিক—

```bash
rm -- "$file"
```

---

# 64. Common Error: Parsing `ls`

```bash
for file in $(ls)
```

Space/Newline File Name ভাঙে।

Use Glob বা `find -print0`।

---

# 65. Backup Script Example

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

source_dir=${1:?Source required}
backup_dir=${2:?Backup directory required}
timestamp=$(date +%Y%m%d-%H%M%S)

mkdir -p "$backup_dir"
archive="$backup_dir/backup-$timestamp.tar.gz"

tar -czf "$archive" -C "$(dirname "$source_dir")" "$(basename "$source_dir")"
sha256sum "$archive" > "$archive.sha256"

echo "Created: $archive"
```

---

# 66. Practical Lab 01

```bash
cat > hello.sh <<'EOF'
#!/usr/bin/env bash
echo "Hello Linux"
EOF
chmod +x hello.sh
./hello.sh
```

---

# 67. Practical Lab 02

Argument Script তৈরি করুন।

---

# 68. Practical Lab 03

File Exist Check Script লিখুন।

---

# 69. Practical Lab 04

`case` দিয়ে `start|stop|status` Menu লিখুন।

---

# 70. Practical Lab 05

১ থেকে ১০ Loop করুন।

---

# 71. Practical Lab 06

File Line Safe Loop দিয়ে পড়ুন।

---

# 72. Practical Lab 07

Logging Function তৈরি করুন।

---

# 73. Practical Lab 08

`bash -n` ও `shellcheck` চালান।

---

# 74. Practical Lab 09

`mktemp` ও `trap` ব্যবহার করুন।

---

# 75. Practical Lab 10

Dry-run Supported File Copy Script লিখুন।

---

# 76. Practice Tasks

1. Shebang ব্যাখ্যা করুন।
2. Variable ও Environment Variable তুলনা করুন।
3. Positional Argument ব্যবহার করুন।
4. `if` ও `case` লিখুন।
5. `for` ও `while` Loop লিখুন।
6. Function তৈরি করুন।
7. Exit Status Handle করুন।
8. `set -Eeuo pipefail` ব্যাখ্যা করুন।
9. Input Validation যোগ করুন।
10. Safe Backup Script লিখুন।

---

# 77. Module Summary

- Shell Script Command Automation করে
- Shebang Interpreter নির্ধারণ করে
- Variable Quote করা জরুরি
- `"$@"` Argument Boundary Preserve করে
- `if`, `case`, Loop ও Function Script Logic দেয়
- Exit Status Error Handling-এর ভিত্তি
- `set -Eeuo pipefail` Safety বাড়াতে পারে
- `mktemp`, `trap`, `flock`, `timeout` Robustness বাড়ায়
- `bash -n` Syntax Check
- ShellCheck Static Analysis
- Destructive Script-এ Dry-run ও Validation দরকার

---

# 78. Multiple Choice Questions

## MCQ 01
Bash Shebang?  
A. `#!/bin/bash`  B. `#bash`  C. `/bash!`  D. `bin/bash#`  
**সঠিক উত্তর:** A. `#!/bin/bash`

## MCQ 02
Last Exit Status?  
A. `$?`  B. `$$`  C. `$#`  D. `$0`  
**সঠিক উত্তর:** A. `$?`

## MCQ 03
সব Argument Boundaryসহ?  
A. `"$@"`  B. `$*` unquoted  C. `$0`  D. `$?`  
**সঠিক উত্তর:** A. `"$@"`

## MCQ 04
File Exists Test?  
A. `-e`  B. `-n`  C. `-z`  D. `-p`  
**সঠিক উত্তর:** A. `-e`

## MCQ 05
Function Local Variable?  
A. `local`  B. `private`  C. `inside`  D. `varlocal`  
**সঠিক উত্তর:** A. `local`

## MCQ 06
Syntax Check?  
A. `bash -n`  B. `bash -x only`  C. `chmod -n`  D. `shell -t`  
**সঠিক উত্তর:** A. `bash -n`

## MCQ 07
Pipeline Failure Detect?  
A. `pipefail`  B. `pipelinegood`  C. `set -p`  D. `trap pipe`  
**সঠিক উত্তর:** A. `pipefail`

## MCQ 08
Temporary File Tool?  
A. `mktemp`  B. `touchrandom`  C. `tempadd`  D. `filetmp`  
**সঠিক উত্তর:** A. `mktemp`

## MCQ 09
Cleanup on Exit?  
A. `trap`  B. `grep`  C. `sort`  D. `tee`  
**সঠিক উত্তর:** A. `trap`

## MCQ 10
Safe Variable Use?  
A. `"$file"`  B. `$file` always unquoted  C. `eval $file`  D. `rm $*`  
**সঠিক উত্তর:** A. `"$file"`

---

# 79. Interview Questions and Answers

## 1. Shell Script কী?
Text File-এ Shell Command ও Logic-এর Automation Program।

## 2. Shebang কী?
Script কোন Interpreter দিয়ে চলবে তার নির্দেশ।

## 3. `$0`, `$1`, `$#`, `"$@"` কী?
Script name, first argument, argument count, all arguments with boundaries।

## 4. `[[ ]]` কেন ভালো?
Bash Conditional-এ safer string/pattern handling দেয়।

## 5. Function কী?
Reusable Script Block।

## 6. Exit Status কী?
0 Success, non-zero Failure/Condition।

## 7. `set -Eeuo pipefail` কী?
Error, unset variable ও pipeline failure handling শক্ত করে।

## 8. `trap` কেন?
Exit/Signal-এ Cleanup বা Handler চালাতে।

## 9. ShellCheck কী?
Shell Script Static Analysis Tool।

## 10. Safe Script-এর বৈশিষ্ট্য?
Validation, quoting, logging, error handling, cleanup, lock, timeout, dry-run।

---

# ✅ Module Completion Checklist

- [ ] Script তৈরি ও চালাতে পারি
- [ ] Variable ও Argument ব্যবহার করতে পারি
- [ ] Condition ও Loop লিখতে পারি
- [ ] Function তৈরি করতে পারি
- [ ] Exit Status Handle করতে পারি
- [ ] Safe Options বুঝি
- [ ] Validation ও Logging যোগ করতে পারি
- [ ] `trap`, `mktemp`, `flock` বুঝি
- [ ] Syntax ও ShellCheck চালাতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 23: Archive, Compression and Backup

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../21_module/21_module.md) | [Next Module ⏩](../23_module/23_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../21_module/21_module.md) | [Next Module ⏩](../23_module/23_module.md)

</div>
