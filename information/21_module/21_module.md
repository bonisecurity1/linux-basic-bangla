# Module 21: Task Scheduling

<div align="center">

## ⏰ Linux Task Scheduling

### Cron, Crontab, Anacron, `at`, systemd Timer, Logging ও Scheduled Task Security

**Course:** Linux Basic  
**Module:** 21  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Backup, Report, Cleanup, Monitoring ও Maintenance কাজ নির্দিষ্ট সময়ে স্বয়ংক্রিয়ভাবে চালাতে Task Scheduler ব্যবহার করা হয়।

এই মডিউলে আমরা শিখব—

- Cron ও crond
- Crontab Syntax
- User ও System Cron
- Environment ও PATH
- Output Logging
- `at`
- Anacron
- systemd Timer
- Scheduled Task Security
- Troubleshooting

---

# 🎯 Learning Objectives

- Cron Expression বুঝতে পারবেন
- User ও System Crontab Manage করতে পারবেন
- Job Output Log করতে পারবেন
- `at` দিয়ে One-time Job Schedule করতে পারবেন
- systemd Timer-এর Basic বুঝতে পারবেন
- Failed Scheduled Task Troubleshoot করতে পারবেন

---

# 1. Cron কী?

Recurring Task Scheduler।

Service—

```bash
systemctl status cron
```

বা—

```bash
systemctl status crond
```

---

# 2. User Crontab

```bash
crontab -e
```

List—

```bash
crontab -l
```

Remove—

```bash
crontab -r
```

`-r` Confirmation ছাড়া Delete করতে পারে।

---

# 3. Cron Syntax

```text
minute hour day-of-month month day-of-week command
```

---

# 4. Field Range

| Field | Range |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of Month | 1–31 |
| Month | 1–12 |
| Day of Week | 0–7 |

Sunday সাধারণত 0 বা 7।

---

# 5. প্রতি Minute

```cron
* * * * * command
```

---

# 6. প্রতিদিন 2:30 AM

```cron
30 2 * * * command
```

---

# 7. প্রতি Monday 9 AM

```cron
0 9 * * 1 command
```

---

# 8. প্রতি 5 Minute

```cron
*/5 * * * * command
```

---

# 9. Range

```cron
0 9-17 * * 1-5 command
```

Weekday 9 AM থেকে 5 PM প্রতি ঘণ্টা।

---

# 10. List

```cron
0 9,13,17 * * * command
```

---

# 11. Special String

```text
@reboot
@hourly
@daily
@weekly
@monthly
@yearly
```

---

# 12. Reboot Job

```cron
@reboot /home/user/start-script.sh
```

Network বা Dependency Ready নাও থাকতে পারে।

---

# 13. Absolute Path

Cron-এ Absolute Command ও File Path ব্যবহার করুন।

```cron
0 2 * * * /usr/local/bin/backup.sh
```

---

# 14. PATH

Cron Environment সীমিত।

```cron
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

---

# 15. SHELL

```cron
SHELL=/bin/bash
```

---

# 16. Output Redirect

```cron
0 2 * * * /path/script.sh >> /var/log/script.log 2>&1
```

User-এর Log Write Permission প্রয়োজন।

---

# 17. Timestamp Log

Script-এর ভিতরে Timestamp লিখুন—

```bash
echo "$(date -Is) Job started"
```

---

# 18. Cron Mail

MTA Configure থাকলে Output Email হতে পারে।

```cron
MAILTO=admin@example.com
```

Sensitive Output Email Risk বিবেচনা করুন।

---

# 19. Root Crontab

```bash
sudo crontab -e
```

Least Privilege ছাড়া Root Job নয়।

---

# 20. অন্য User Crontab

```bash
sudo crontab -u username -l
```

---

# 21. System Crontab

```text
/etc/crontab
/etc/cron.d/
/etc/cron.daily/
/etc/cron.weekly/
```

---

# 22. `/etc/crontab` Extra Field

System Crontab-এ Command-এর আগে User Field থাকে।

```text
minute hour dom month dow user command
```

---

# 23. Cron File Permission

Cron Script ও Config Unauthorized User Writable হওয়া উচিত নয়।

---

# 24. Script Execute Permission

```bash
chmod 750 script.sh
```

অথবা Interpreter দিয়ে—

```cron
0 2 * * * /bin/bash /path/script.sh
```

---

# 25. Lock ব্যবহার

একই Job overlap ঠেকাতে—

```bash
flock -n /tmp/job.lock /path/script.sh
```

Crontab—

```cron
*/5 * * * * /usr/bin/flock -n /tmp/job.lock /path/script.sh
```

---

# 26. Long-running Job

পরবর্তী Run আগের Run-এর সঙ্গে overlap করলে Resource ও Data সমস্যা হতে পারে।

---

# 27. `at`

One-time Task—

```bash
at 18:30
```

Command লিখে `Ctrl + D`।

---

# 28. Relative at

```bash
at now + 30 minutes
```

---

# 29. At Queue

```bash
atq
```

---

# 30. At Remove

```bash
atrm JOB_ID
```

---

# 31. At Service

```bash
systemctl status atd
```

---

# 32. Anacron

System সবসময় On না থাকলে Missed Daily/Weekly Job পরে চালায়।

Config—

```text
/etc/anacrontab
```

---

# 33. systemd Timer

Timer Unit নির্দিষ্ট Schedule-এ Service Unit Activate করে।

---

# 34. Timer List

```bash
systemctl list-timers
```

All—

```bash
systemctl list-timers --all
```

---

# 35. Timer Unit Example

```ini
[Unit]
Description=Run backup daily

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

---

# 36. Service Unit Example

```ini
[Unit]
Description=Backup job

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

---

# 37. Persistent Timer

```ini
Persistent=true
```

Missed Run হলে পরের Boot-এ Trigger করতে পারে।

---

# 38. Calendar Test

```bash
systemd-analyze calendar 'daily'
```

---

# 39. Timer Enable

```bash
sudo systemctl enable --now backup.timer
```

---

# 40. Timer Log

```bash
journalctl -u backup.service
```

---

# 41. Cron বনাম systemd Timer

| বিষয় | Cron | systemd Timer |
|---|---|---|
| Simple | হ্যাঁ | কিছুটা Complex |
| Logging | Manual | Journal Integrated |
| Dependency | সীমিত | শক্তিশালী |
| Missed Run | সাধারণত না | Persistent option |
| Resource/Security | Script-based | Unit directives |

---

# 42. Cron Log

Debian/Ubuntu—

```bash
grep CRON /var/log/syslog
```

RHEL—

```bash
grep CROND /var/log/cron
```

Journal—

```bash
journalctl -u cron
journalctl -u crond
```

---

# 43. Job Test

Cron-এ দেওয়ার আগে Terminal-এ একই User হিসেবে Run করুন।

```bash
sudo -u username /path/script.sh
```

---

# 44. Working Directory

Cron Home বা অন্য Directory থেকে Run করতে পারে।

Script-এ—

```bash
cd /required/path || exit 1
```

---

# 45. Environment Difference

Interactive Shell-এর Alias, PATH, Profile Cron-এ Load নাও হয়।

---

# 46. Timezone

Cron System Timezone ব্যবহার করে।

```bash
timedatectl
```

---

# 47. Daylight Saving

DST Region-এ Job Skip বা Double-run হতে পারে।

---

# 48. Common Error: Job Run হয়নি

- Cron Service Down
- Syntax ভুল
- PATH
- Permission
- Script Execute
- Wrong User
- Wrong Timezone
- Output/Error Log নেই

---

# 49. Common Error: Command Not Found

Absolute Path ব্যবহার করুন—

```bash
command -v command-name
```

---

# 50. Common Error: Permission Denied

Script, Parent Directory, Output File, Target File Check।

---

# 51. Common Error: Duplicate Run

`flock` বা systemd Unit Concurrency Control ব্যবহার করুন।

---

# 52. Security Best Practices

- Least Privilege User
- Absolute Paths
- Restricted Script Permission
- No Plain-text Secret
- Output Logging
- Lock/Timeout
- Input Validation
- Regular Review
- Remove Dormant Job

---

# 53. Practical Lab 01

```bash
crontab -l
```

---

# 54. Practical Lab 02

```bash
cat > "$HOME/cron-test.sh" <<'EOF'
#!/bin/bash
echo "$(date -Is) cron test" >> "$HOME/cron-test.log"
EOF
chmod 700 "$HOME/cron-test.sh"
```

---

# 55. Practical Lab 03

Crontab—

```cron
*/5 * * * * /home/USERNAME/cron-test.sh
```

`USERNAME` পরিবর্তন করুন।

---

# 56. Practical Lab 04

```bash
systemctl status cron
```

বা `crond`।

---

# 57. Practical Lab 05

```bash
at now + 5 minutes
```

Test Command Schedule করুন।

---

# 58. Practical Lab 06

```bash
atq
```

---

# 59. Practical Lab 07

```bash
systemctl list-timers --all
```

---

# 60. Practical Lab 08

```bash
systemd-analyze calendar 'Mon..Fri 09:00'
```

---

# 61. Practical Lab 09

```bash
journalctl -u cron --since "1 hour ago"
```

বা `crond`।

---

# 62. Practical Lab 10

Scheduled Job Checklist লিখুন—

- User
- Command
- Path
- Time
- Log
- Lock
- Timeout
- Error Alert

---

# 63. Practice Tasks

1. Cron পাঁচটি Field লিখুন।
2. প্রতি ১৫ Minute Job লিখুন।
3. Weekday 8 AM Job লিখুন।
4. Root ও User Crontab তুলনা করুন।
5. Cron PATH Problem ব্যাখ্যা করুন।
6. `at` Job তৈরি করুন।
7. systemd Timer List দেখুন।
8. `Persistent=true` ব্যাখ্যা করুন।
9. Overlap Prevent করুন।
10. Failed Cron Troubleshoot করুন।

---

# 64. Module Summary

- Cron recurring Task চালায়
- Crontab পাঁচটি Time Field ব্যবহার করে
- Absolute Path ব্যবহার ভালো
- Output/Error Log জরুরি
- `at` One-time Job
- Anacron Missed Periodic Job চালাতে পারে
- systemd Timer Journal ও Dependency Integrate করে
- Overlap ঠেকাতে Lock দরকার
- Timezone ও Environment গুরুত্বপূর্ণ
- Scheduled Script Least Privilege-এ চলা উচিত

---

# 65. Multiple Choice Questions

## MCQ 01
Cron-এর প্রথম Field?  
A. Minute  B. Hour  C. User  D. Command  
**সঠিক উত্তর:** A. Minute

## MCQ 02
প্রতি 5 Minute?  
A. `*/5 * * * *`  B. `5 * * * *`  C. `* 5 * * *`  D. `5/5`  
**সঠিক উত্তর:** A. `*/5 * * * *`

## MCQ 03
Crontab Edit?  
A. `crontab -e`  B. `cron edit`  C. `systemctl cron-edit`  D. `at -e`  
**সঠিক উত্তর:** A. `crontab -e`

## MCQ 04
One-time Scheduler?  
A. `at`  B. `cron -1`  C. `once`  D. `timerone`  
**সঠিক উত্তর:** A. `at`

## MCQ 05
Timer List?  
A. `systemctl list-timers`  B. `timer -l`  C. `cron list`  D. `systemctl timershow`  
**সঠিক উত্তর:** A. `systemctl list-timers`

## MCQ 06
Missed Timer Run?  
A. `Persistent=true`  B. `Always=true`  C. `Retry=all`  D. `Boot=yes`  
**সঠিক উত্তর:** A. `Persistent=true`

## MCQ 07
Overlap Prevent Tool?  
A. `flock`  B. `touch`  C. `grep`  D. `mount`  
**সঠিক উত্তর:** A. `flock`

## MCQ 08
Cron-এ Command Not Found কারণ?  
A. Limited PATH  B. Disk always full  C. DNS only  D. UID 0  
**সঠিক উত্তর:** A. Limited PATH

## MCQ 09
System Crontab-এর Extra Field?  
A. User  B. IP  C. Port  D. PID  
**সঠিক উত্তর:** A. User

## MCQ 10
Scheduled Job Security?  
A. Least Privilege  B. chmod 777  C. Plain Password  D. No Logging  
**সঠিক উত্তর:** A. Least Privilege

---

# 66. Interview Questions and Answers

## 1. Cron কী?
Time-based recurring Task Scheduler।

## 2. Cron Expression-এর Field কী?
Minute, hour, day-of-month, month, day-of-week।

## 3. User ও System Crontab পার্থক্য?
System Crontab-এ User Field থাকে; User Crontab নির্দিষ্ট User হিসেবে চলে।

## 4. Cron-এ Absolute Path কেন?
Interactive PATH/Environment Cron-এ নাও থাকে।

## 5. `at` কী?
One-time Future Job Scheduler।

## 6. Anacron কী?
Missed daily/weekly/monthly Job পরে চালায়।

## 7. systemd Timer-এর সুবিধা?
Journal, dependency, persistent run, security directives।

## 8. `flock` কেন?
একই Job-এর overlapping Run আটকাতে।

## 9. Cron Job কেন Terminal-এ চলে কিন্তু Cron-এ নয়?
PATH, environment, working directory, permission, shell difference।

## 10. Scheduled Job কীভাবে Secure করবেন?
Least privilege, absolute paths, protected script, secret management, logging, locking, timeout।

---

# ✅ Module Completion Checklist

- [ ] Cron Syntax বুঝি
- [ ] User Crontab Manage করতে পারি
- [ ] Output Log করতে পারি
- [ ] Absolute Path ব্যবহার করি
- [ ] `at` ব্যবহার করতে পারি
- [ ] systemd Timer দেখতে পারি
- [ ] Overlap Prevent করতে পারি
- [ ] Cron Error Troubleshoot করতে পারি
- [ ] Scheduled Task Security বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 22: Shell Scripting Basics

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../20_module/20_module.md) | [Next Module ⏩](../22_module/22_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../20_module/20_module.md) | [Next Module ⏩](../22_module/22_module.md)

</div>
