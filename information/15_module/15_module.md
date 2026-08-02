# Module 15: Process Management

<div align="center">

## ⚙️ Linux Process Management

### PID, `ps`, `top`, `htop`, `pgrep`, `kill`, Signal, Job Control, Priority ও Process Troubleshooting

**Course:** Linux Basic  
**Module:** 15  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux-এ Running Program-কে Process বলা হয়। System Slow, High CPU, Memory Usage, Hung Application বা Service Problem Troubleshoot করতে Process Management জানা জরুরি।

এই মডিউলে আমরা শিখব—

- Process ও PID
- Parent/Child Process
- Foreground ও Background Process
- `ps`, `top`, `htop`
- `pgrep`, `pidof`
- `kill`, `pkill`, `killall`
- Signal
- Job Control
- `jobs`, `bg`, `fg`
- `nice`, `renice`
- Process State
- Zombie ও Orphan Process
- CPU ও Memory Troubleshooting
- Safe Process Termination

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- Process ও PID বুঝতে পারবেন
- Running Process List করতে পারবেন
- CPU/Memory Usage Monitor করতে পারবেন
- Process Search করতে পারবেন
- Signal দিয়ে Process Terminate করতে পারবেন
- Foreground/Background Job Manage করতে পারবেন
- Process Priority পরিবর্তন করতে পারবেন
- Zombie ও Hung Process বুঝতে পারবেন
- High Resource Process Troubleshoot করতে পারবেন

---

# 1. Process কী?

Running Program-এর একটি Instance হলো Process।

উদাহরণ—

- Browser
- Terminal
- SSH Session
- Web Server
- Database
- Shell Script

---

# 2. PID কী?

PID-এর পূর্ণরূপ—

> Process Identifier

প্রতিটি Running Process-এর Unique Numeric ID।

Current Shell PID—

```bash
echo $$
```

---

# 3. PPID কী?

Parent Process ID।

এক Process অন্য Process শুরু করলে Parent/Child Relationship তৈরি হয়।

```bash
ps -o pid,ppid,cmd
```

---

# 4. PID 1

Modern Linux-এ PID 1 সাধারণত `systemd`।

```bash
ps -p 1 -o pid,comm,args
```

---

# 5. Process Owner

প্রতিটি Process একটি User Identity-তে চলে।

```bash
ps -o user,pid,cmd
```

---

# 6. `ps` Command

Current Terminal-এর Process—

```bash
ps
```

---

# 7. সব Process

```bash
ps aux
```

অথবা—

```bash
ps -ef
```

দুইটি ভিন্ন Syntax Style।

---

# 8. `ps aux` Column

সাধারণ Column—

- USER
- PID
- %CPU
- %MEM
- VSZ
- RSS
- TTY
- STAT
- START
- TIME
- COMMAND

---

# 9. Custom `ps`

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,comm,args
```

---

# 10. CPU অনুযায়ী Sort

```bash
ps aux --sort=-%cpu | head
```

---

# 11. Memory অনুযায়ী Sort

```bash
ps aux --sort=-%mem | head
```

---

# 12. User Process

```bash
ps -u username
```

---

# 13. Process Tree

```bash
ps -ef --forest
```

অথবা—

```bash
pstree -p
```

---

# 14. `top`

Live Process Monitor—

```bash
top
```

---

# 15. `top`-এর গুরুত্বপূর্ণ Key

| Key | কাজ |
|---|---|
| `q` | Quit |
| `P` | CPU Sort |
| `M` | Memory Sort |
| `1` | Per-CPU View |
| `k` | Process Signal |
| `r` | Renice |
| `H` | Thread Toggle |
| `c` | Full Command Toggle |

---

# 16. Load Average

`top` ও `uptime`-এ তিনটি Load—

```text
1 minute, 5 minutes, 15 minutes
```

Load CPU Count ও Workload অনুযায়ী Interpret করতে হয়।

---

# 17. `htop`

Interactive Process Viewer।

Install—

```bash
sudo apt install htop
```

অথবা—

```bash
sudo dnf install htop
```

Run—

```bash
htop
```

---

# 18. `pgrep`

Name দিয়ে PID খুঁজে—

```bash
pgrep nginx
```

Full Commandসহ—

```bash
pgrep -af nginx
```

---

# 19. `pidof`

Program PID—

```bash
pidof sshd
```

সব Process Name-এর জন্য কাজ নাও করতে পারে।

---

# 20. `kill`

PID-তে Signal পাঠায়।

```bash
kill PID
```

Default Signal—

```text
SIGTERM (15)
```

---

# 21. SIGTERM

Graceful Termination Request।

Process Cleanup, File Flush ও Child Stop করার সুযোগ পায়।

প্রথমে SIGTERM ব্যবহার করা উচিত।

---

# 22. SIGKILL

```bash
kill -9 PID
```

অথবা—

```bash
kill -KILL PID
```

Process সঙ্গে সঙ্গে Kernel Stop করে।

Cleanup-এর সুযোগ নেই।

শেষ উপায় হিসেবে ব্যবহার করুন।

---

# 23. SIGHUP

```bash
kill -HUP PID
```

অনেক Daemon Configuration Reload বা Terminal Disconnect Signal হিসেবে Handle করে।

Tool-specific Documentation দেখুন।

---

# 24. SIGINT

Terminal-এর `Ctrl + C` সাধারণত SIGINT পাঠায়।

---

# 25. SIGSTOP ও SIGCONT

Pause—

```bash
kill -STOP PID
```

Continue—

```bash
kill -CONT PID
```

---

# 26. Signal List

```bash
kill -l
```

---

# 27. Common Signal

| Signal | Number | কাজ |
|---|---:|---|
| SIGHUP | 1 | Reload/Terminal Hangup |
| SIGINT | 2 | Interrupt |
| SIGKILL | 9 | Force Kill |
| SIGTERM | 15 | Graceful Termination |
| SIGSTOP | 19 | Pause |
| SIGCONT | 18 | Continue |

Number Architecture অনুযায়ী কিছু Signal ভিন্ন হতে পারে; Name ব্যবহার ভালো।

---

# 28. `pkill`

Name/Pattern অনুযায়ী Signal—

```bash
pkill process-name
```

Specific User—

```bash
pkill -u username process-name
```

Broad Pattern Risk আছে।

---

# 29. `killall`

Process Name অনুযায়ী Kill—

```bash
killall process-name
```

Unix Platform অনুযায়ী Behaviour ভিন্ন হতে পারে।

---

# 30. Safe Termination Workflow

1. Process শনাক্ত
2. Owner ও Command Verify
3. Business Impact Review
4. SIGTERM
5. কিছু সময় অপেক্ষা
6. Status Check
7. প্রয়োজন হলে SIGKILL
8. Log Review

---

# 31. Process Verify

```bash
ps -p PID -o pid,ppid,user,stat,etime,cmd
```

---

# 32. Open File

```bash
lsof -p PID
```

---

# 33. Network Connection

```bash
ss -tpn
```

Process Filter—

```bash
ss -tpn | grep "pid=PID"
```

---

# 34. `/proc/PID`

Process Information—

```bash
ls /proc/PID
```

Command Line—

```bash
tr '\0' ' ' < /proc/PID/cmdline
```

---

# 35. Process Status

```bash
cat /proc/PID/status
```

---

# 36. Executable Path

```bash
readlink -f /proc/PID/exe
```

---

# 37. Current Working Directory

```bash
readlink -f /proc/PID/cwd
```

---

# 38. Environment

```bash
tr '\0' '\n' < /proc/PID/environ
```

Sensitive Secret থাকতে পারে। Authorized Access ছাড়া করবেন না।

---

# 39. Process State

`ps` STAT—

| State | অর্থ |
|---|---|
| R | Running/Runnable |
| S | Interruptible Sleep |
| D | Uninterruptible Sleep |
| T | Stopped |
| Z | Zombie |
| I | Idle Kernel Thread |

Additional Symbol থাকতে পারে।

---

# 40. Zombie Process

Child Process Exit করেছে, কিন্তু Parent Exit Status Collect করেনি।

STAT—

```text
Z
```

Zombie CPU ব্যবহার করে না, তবে Process Table Entry রাখে।

---

# 41. Zombie Fix

Zombie নিজে Kill করা যায় না, কারণ ইতোমধ্যে Exit করেছে।

Parent Process Fix/Restart বা Wait করা প্রয়োজন।

---

# 42. Orphan Process

Parent Exit করলে Child অন্য Parent, সাধারণত PID 1-এর অধীনে Adopt হতে পারে।

সব Orphan Problem নয়।

---

# 43. D State

Uninterruptible Sleep, সাধারণত I/O Wait।

SIGKILL-ও সঙ্গে সঙ্গে কাজ নাও করতে পারে।

Disk, NFS বা Kernel I/O Problem Check করুন।

---

# 44. Foreground Process

Terminal Control নেয়।

উদাহরণ—

```bash
sleep 100
```

---

# 45. Background Process

```bash
sleep 100 &
```

Shell Prompt ফিরে আসে।

---

# 46. Job List

```bash
jobs
```

---

# 47. Suspend Foreground Job

```text
Ctrl + Z
```

Process Stopped হয়।

---

# 48. Background Resume

```bash
bg
```

নির্দিষ্ট Job—

```bash
bg %1
```

---

# 49. Foreground আনুন

```bash
fg %1
```

---

# 50. Job ID বনাম PID

Job ID—

```text
%1
```

PID—

```text
12345
```

এক নয়।

---

# 51. Background PID

শেষ Background Process PID—

```bash
echo $!
```

---

# 52. `nohup`

Terminal Disconnect-এর পর Process চালু রাখতে—

```bash
nohup command > command.log 2>&1 &
```

---

# 53. `disown`

Shell Job Table থেকে Remove—

```bash
disown %1
```

Shell-specific Behaviour।

---

# 54. Better Long-running Tool

Long Task-এর জন্য—

- systemd Service
- tmux
- screen
- Job Scheduler

`nohup` সব Use Case-এর Best Solution নয়।

---

# 55. `nice`

Process শুরুতে Priority Adjust।

```bash
nice -n 10 command
```

Higher Nice Value = Lower CPU Priority।

---

# 56. Nice Range

সাধারণত—

```text
-20 to 19
```

- `-20` = Highest Priority
- `19` = Lowest Priority

Negative Nice-এর জন্য Privilege প্রয়োজন।

---

# 57. `renice`

Running Process Priority পরিবর্তন—

```bash
renice 10 -p PID
```

Root Higher Priority দিতে পারে।

---

# 58. Nice Value দেখুন

```bash
ps -o pid,ni,pri,cmd -p PID
```

---

# 59. CPU Affinity

Process কোন CPU-তে চলবে—

```bash
taskset -cp PID
```

Set—

```bash
sudo taskset -cp 0,1 PID
```

Advanced Performance Tuning।

---

# 60. Threads

```bash
ps -L -p PID
```

Top Thread View—

```bash
top -H -p PID
```

---

# 61. Process Runtime

```bash
ps -p PID -o etime,etimes,cmd
```

---

# 62. Memory Terms

## VSZ

Virtual Memory Size।

## RSS

Physical RAM Resident Set।

## %MEM

Total RAM-এর Percentage।

---

# 63. `free`

```bash
free -h
```

Available Memory গুরুত্বপূর্ণ; Linux Cache ব্যবহার করে।

---

# 64. High CPU Troubleshooting

```bash
uptime
top
ps aux --sort=-%cpu | head
```

তারপর Process Command, Owner, Logs ও Workload Review করুন।

---

# 65. High Memory Troubleshooting

```bash
free -h
ps aux --sort=-%mem | head
```

Memory Leak, Cache, Process Count, Swap Review করুন।

---

# 66. Swap Usage

```bash
swapon --show
free -h
```

High Swap সবসময় Immediate Problem নয়, Context প্রয়োজন।

---

# 67. Load vs CPU

High Load হতে পারে—

- CPU Busy
- I/O Wait
- D-state Process
- অনেক Runnable Task

শুধু CPU Percentage দেখে সিদ্ধান্ত নয়।

---

# 68. I/O Wait

`top` CPU Summary-তে `wa` দেখা যায়।

Advanced Tool—

```bash
iostat
```

`sysstat` Package প্রয়োজন হতে পারে।

---

# 69. Process Count

```bash
ps -e --no-headers | wc -l
```

---

# 70. User Process Count

```bash
ps -u username --no-headers | wc -l
```

---

# 71. Fork Bomb Risk

অসংখ্য Process System Exhaust করতে পারে।

Unknown Shell Code চালাবেন না।

---

# 72. Process Limit

Current Shell—

```bash
ulimit -u
```

সব Limit—

```bash
ulimit -a
```

---

# 73. Open File Limit

```bash
ulimit -n
```

Process-specific—

```bash
cat /proc/PID/limits
```

---

# 74. `timeout`

Command নির্দিষ্ট সময়ের বেশি চললে Stop—

```bash
timeout 10s command
```

---

# 75. `watch`

Command Periodically চালায়—

```bash
watch -n 2 'ps aux --sort=-%cpu | head'
```

---

# 76. Service Process

Service Manager দিয়ে Stop/Restart করা ভালো—

```bash
sudo systemctl stop nginx
```

Random PID Kill করলে Service Auto-restart হতে পারে বা State inconsistent হতে পারে।

---

# 77. Process Log

```bash
journalctl _PID=PID
```

সব System-এ Historical PID Log পাওয়া নাও যেতে পারে।

---

# 78. Command Name বনাম Full Command

```bash
ps -p PID -o comm,args
```

`comm` Short Name, `args` Full Command Line।

---

# 79. Process Start Time

```bash
ps -p PID -o lstart,etime,cmd
```

---

# 80. Deleted Executable/Library

```bash
lsof +L1
```

Deleted কিন্তু Open File Disk Space ধরে রাখতে পারে।

---

# 81. Security Review

Suspicious Process Check—

```bash
ps -eo user,pid,ppid,lstart,cmd --sort=-lstart
```

Verify—

- Executable Path
- Parent Process
- User
- Network Connection
- File Hash
- Package Ownership

---

# 82. Executable Package Owner

Debian—

```bash
dpkg -S /path/to/binary
```

RPM—

```bash
rpm -qf /path/to/binary
```

---

# 83. Process Kill Audit

Production-এ Record করুন—

- PID
- Command
- User
- Reason
- Signal
- Time
- Impact
- Result

---

# 84. Common Error: No Such Process

Process ইতোমধ্যে Exit বা PID ভুল।

```bash
ps -p PID
```

---

# 85. Permission Denied Kill

অন্য User-এর Process Kill করতে Privilege দরকার।

---

# 86. Process আবার ফিরে আসে

Service Manager, Supervisor, Container Orchestrator Auto-restart করতে পারে।

Check—

```bash
systemctl status service
```

---

# 87. SIGTERM কাজ করছে না

Process Hung বা Signal Handle করছে।

Wait করে Logs Review করুন, তারপর প্রয়োজন হলে SIGKILL।

---

# 88. SIGKILL কাজ করছে না

D-state Process হলে I/O Completion ছাড়া Exit নাও করতে পারে।

Storage/NFS/Kernel Issue Check করুন।

---

# 89. Terminal বন্ধে Process বন্ধ

Foreground বা Shell-owned Background Process SIGHUP পেতে পারে।

`nohup`, `tmux`, `screen` বা Service ব্যবহার করুন।

---

# 90. Practical Lab 01: PID

```bash
echo $$
ps -p $$ -o pid,ppid,user,stat,cmd
```

---

# 91. Practical Lab 02: Process List

```bash
ps aux | head
ps -ef | head
```

---

# 92. Practical Lab 03: Top Resource

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

---

# 93. Practical Lab 04: Background Job

```bash
sleep 300 &
echo $!
jobs
```

---

# 94. Practical Lab 05: Job Control

```bash
sleep 300
```

`Ctrl + Z`, তারপর—

```bash
jobs
bg %1
fg %1
```

শেষে `Ctrl + C`।

---

# 95. Practical Lab 06: SIGTERM

```bash
sleep 300 &
pid=$!
kill -TERM "$pid"
ps -p "$pid"
```

---

# 96. Practical Lab 07: Stop ও Continue

```bash
sleep 300 &
pid=$!
kill -STOP "$pid"
ps -o pid,stat,cmd -p "$pid"
kill -CONT "$pid"
kill -TERM "$pid"
```

---

# 97. Practical Lab 08: Nice

```bash
nice -n 10 sleep 300 &
pid=$!
ps -o pid,ni,pri,cmd -p "$pid"
kill "$pid"
```

---

# 98. Practical Lab 09: Process Tree

```bash
pstree -p | head -n 30
```

Tool না থাকলে `ps -ef --forest`।

---

# 99. Practical Lab 10: Monitor

```bash
top
```

`P`, `M`, `1`, `q` অনুশীলন করুন।

---

# 100. Practice Tasks

1. PID ও PPID ব্যাখ্যা করুন।
2. `ps aux` ও `ps -ef` তুলনা করুন।
3. CPU ও Memory Top Process দেখুন।
4. Name দিয়ে PID খুঁজুন।
5. SIGTERM ও SIGKILL তুলনা করুন।
6. Background Job তৈরি করুন।
7. `jobs`, `bg`, `fg` ব্যবহার করুন।
8. `nice` ও `renice` ব্যাখ্যা করুন।
9. Zombie Process কী লিখুন।
10. High CPU Troubleshooting Checklist লিখুন।

---

# 101. Module Summary

- Running Program হলো Process
- প্রতিটি Process-এর PID আছে
- PPID Parent Process নির্দেশ করে
- `ps`, `top`, `htop` Process Monitor করে
- `pgrep` Name দিয়ে PID খোঁজে
- `kill` Signal পাঠায়
- SIGTERM প্রথম পছন্দ, SIGKILL শেষ উপায়
- `jobs`, `bg`, `fg` Shell Job Manage করে
- `nohup` Terminal Disconnect-এর পর Process চালাতে সাহায্য করে
- `nice` ও `renice` CPU Scheduling Priority প্রভাবিত করে
- Zombie Process Exit করেছে কিন্তু Parent Reap করেনি
- D-state Process I/O Wait-এ থাকতে পারে
- High CPU/Memory Troubleshooting-এ Context ও Logs গুরুত্বপূর্ণ
- Service Process `systemctl` দিয়ে Manage করা ভালো

---

# 102. Multiple Choice Questions

## MCQ 01
Process Identifier কী?  
A. PID  B. UID  C. GID  D. TTY  
**সঠিক উত্তর:** A. PID

## MCQ 02
সব Process দেখার Command কোনটি?  
A. `ps aux`  B. `pwd`  C. `ls -l`  D. `whoami`  
**সঠিক উত্তর:** A. `ps aux`

## MCQ 03
Live Process Monitor কোনটি?  
A. `top`  B. `touch`  C. `cat`  D. `mkdir`  
**সঠিক উত্তর:** A. `top`

## MCQ 04
Default `kill` Signal কোনটি?  
A. SIGTERM  B. SIGKILL  C. SIGSTOP  D. SIGHUP  
**সঠিক উত্তর:** A. SIGTERM

## MCQ 05
Force Kill Signal কোনটি?  
A. SIGKILL  B. SIGCONT  C. SIGINT  D. SIGHUP  
**সঠিক উত্তর:** A. SIGKILL

## MCQ 06
Background Job List?  
A. `jobs`  B. `groups`  C. `users`  D. `last`  
**সঠিক উত্তর:** A. `jobs`

## MCQ 07
Foreground Job Suspend Shortcut?  
A. `Ctrl + Z`  B. `Ctrl + S`  C. `Ctrl + L`  D. `Ctrl + A`  
**সঠিক উত্তর:** A. `Ctrl + Z`

## MCQ 08
Higher Nice Value কী বোঝায়?  
A. Lower CPU Priority  B. More Memory  C. Root Access  D. More Disk  
**সঠিক উত্তর:** A. Lower CPU Priority

## MCQ 09
Zombie State Symbol কোনটি?  
A. Z  B. R  C. S  D. D  
**সঠিক উত্তর:** A. Z

## MCQ 10
Service Process বন্ধের ভালো উপায়?  
A. `systemctl stop service`  B. সবসময় `kill -9`  C. Reboot  D. File Delete  
**সঠিক উত্তর:** A. `systemctl stop service`

---

# 103. Interview Questions and Answers

## 1. Process ও PID কী?
Running Program হলো Process; PID সেই Process-এর Unique Numeric Identifier।

## 2. `ps aux` ও `top`-এর পার্থক্য কী?
`ps` Snapshot দেয়; `top` Live Update ও Interactive Monitoring দেয়।

## 3. SIGTERM ও SIGKILL-এর পার্থক্য কী?
SIGTERM Graceful Shutdown Request; SIGKILL Immediate Kernel Termination, Cleanup-এর সুযোগ নেই।

## 4. `pgrep` কী কাজে লাগে?
Process Name বা Pattern দিয়ে PID ও Full Command খুঁজে।

## 5. Job Control কী?
Shell-এর Foreground/Background Job `jobs`, `bg`, `fg`, `Ctrl+Z` দিয়ে Manage করা।

## 6. `nohup` কী?
Terminal Hangup-এর পর Process চালু রাখতে সাহায্য করে এবং Output File-এ Redirect করা হয়।

## 7. Nice Value কী?
CPU Scheduling Priority Hint। Higher Nice সাধারণত Lower Priority।

## 8. Zombie Process কী?
Exit করা Child Process যার Parent এখনও Exit Status Collect করেনি।

## 9. D-state Process কী?
Uninterruptible Sleep, সাধারণত I/O Wait। Signal সঙ্গে সঙ্গে কাজ নাও করতে পারে।

## 10. High CPU Process কীভাবে Investigate করবেন?
`uptime`, `top`, sorted `ps`, Process Command/Owner, Threads, Logs, Recent Change ও Workload Review করব।

---

# ✅ Module Completion Checklist

- [ ] Process ও PID বুঝি
- [ ] `ps` ব্যবহার করতে পারি
- [ ] `top` ও `htop` ব্যবহার করতে পারি
- [ ] Process Name দিয়ে Search করতে পারি
- [ ] Signal List জানি
- [ ] SIGTERM ও SIGKILL পার্থক্য বুঝি
- [ ] Job Control ব্যবহার করতে পারি
- [ ] `nohup`-এর Basic জানি
- [ ] `nice` ও `renice` বুঝি
- [ ] Zombie ও D-state Process বুঝি
- [ ] High CPU/Memory Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 16: Service Management with systemd

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../14_module/14_module.md) | [Next Module ⏩](../16_module/16_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../14_module/14_module.md) | [Next Module ⏩](../16_module/16_module.md)

</div>
