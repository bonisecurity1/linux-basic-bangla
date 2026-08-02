# Module 17: Linux Log Management

<div align="center">

## 📜 Linux Log Management

### `/var/log`, journalctl, rsyslog, Log Rotation, Search, Monitoring ও Incident Analysis

**Course:** Linux Basic  
**Module:** 17  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Log হলো System, Service, Application ও Security Event-এর Record। Troubleshooting, Monitoring, Audit ও Incident Response-এর জন্য Log Analysis অপরিহার্য।

এই মডিউলে আমরা শিখব—

- Linux Log কী
- `/var/log`
- systemd Journal
- `journalctl`
- rsyslog
- Authentication, Kernel ও Service Log
- Time-based Search
- Priority ও Unit Filter
- Live Log Monitoring
- Log Rotation
- Disk Usage
- Evidence Preservation
- Common Logging Problem

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- গুরুত্বপূর্ণ Linux Log Location চিনতে পারবেন
- `journalctl` দিয়ে Log Search করতে পারবেন
- Service, Boot, Time ও Priority Filter করতে পারবেন
- Live Log Monitor করতে পারবেন
- rsyslog-এর Basic বুঝতে পারবেন
- logrotate Configuration বুঝতে পারবেন
- Log Disk Growth Troubleshoot করতে পারবেন
- Security Evidence নিরাপদভাবে Collect করতে পারবেন

---

# 1. Log কী?

Log হলো Event-এর Time-stamped Record।

Log-এ থাকতে পারে—

- Timestamp
- Hostname
- Service
- Process ID
- Severity
- Message
- User
- Source IP

---

# 2. Log কেন গুরুত্বপূর্ণ?

- Error Troubleshooting
- Security Investigation
- Performance Analysis
- Audit
- Compliance
- Change Verification
- Availability Monitoring

---

# 3. `/var/log`

Traditional Log Directory—

```bash
ls -lah /var/log
```

---

# 4. Common Log

Distribution অনুযায়ী—

```text
/var/log/syslog
/var/log/messages
/var/log/auth.log
/var/log/secure
/var/log/kern.log
/var/log/dmesg
/var/log/apt/
/var/log/nginx/
/var/log/apache2/
```

---

# 5. Authentication Log

Debian/Ubuntu—

```text
/var/log/auth.log
```

RHEL-based—

```text
/var/log/secure
```

---

# 6. System Log

Debian/Ubuntu—

```text
/var/log/syslog
```

RHEL-based—

```text
/var/log/messages
```

---

# 7. Kernel Log

```bash
dmesg
```

Journal—

```bash
journalctl -k
```

---

# 8. systemd Journal

Binary Structured Log Store।

Command—

```bash
journalctl
```

---

# 9. Current Boot

```bash
journalctl -b
```

---

# 10. Previous Boot

```bash
journalctl -b -1
```

---

# 11. Boot List

```bash
journalctl --list-boots
```

---

# 12. Service Log

```bash
journalctl -u nginx
```

---

# 13. Live Follow

```bash
journalctl -f
```

Service-specific—

```bash
journalctl -u ssh -f
```

---

# 14. Recent Log

```bash
journalctl --since "10 minutes ago"
```

---

# 15. Time Range

```bash
journalctl --since "2026-08-02 09:00:00" --until "2026-08-02 10:00:00"
```

---

# 16. Today

```bash
journalctl --since today
```

---

# 17. Priority Filter

```bash
journalctl -p err
```

Priority—

- emerg
- alert
- crit
- err
- warning
- notice
- info
- debug

---

# 18. Priority Range

```bash
journalctl -p warning..emerg
```

---

# 19. PID Filter

```bash
journalctl _PID=1234
```

---

# 20. Executable Filter

```bash
journalctl _COMM=sshd
```

---

# 21. User Filter

```bash
journalctl _UID=1000
```

---

# 22. Kernel Current Boot

```bash
journalctl -k -b
```

---

# 23. Reverse Order

```bash
journalctl -r
```

নতুন Event আগে।

---

# 24. Last Lines

```bash
journalctl -n 50
```

---

# 25. No Pager

```bash
journalctl --no-pager
```

---

# 26. Output Format

```bash
journalctl -o short-iso
```

JSON—

```bash
journalctl -o json-pretty
```

---

# 27. Disk Usage

```bash
journalctl --disk-usage
```

---

# 28. Vacuum by Size

```bash
sudo journalctl --vacuum-size=500M
```

---

# 29. Vacuum by Time

```bash
sudo journalctl --vacuum-time=14d
```

Retention Policy বুঝে ব্যবহার করুন।

---

# 30. Persistent Journal

Config—

```text
/etc/systemd/journald.conf
```

Storage Option—

```text
Storage=persistent
```

Directory—

```text
/var/log/journal
```

---

# 31. journald Restart

```bash
sudo systemctl restart systemd-journald
```

Production Impact ও Log Continuity বিবেচনা করুন।

---

# 32. rsyslog কী?

Traditional Syslog Daemon।

Status—

```bash
systemctl status rsyslog
```

---

# 33. rsyslog Config

```text
/etc/rsyslog.conf
/etc/rsyslog.d/
```

---

# 34. Facility ও Severity

Syslog Message Facility এবং Severity ব্যবহার করে Route করা যায়।

Facility Example—

- auth
- authpriv
- daemon
- kern
- local0–local7

---

# 35. Logger Command

```bash
logger "Test log message"
```

Tag—

```bash
logger -t module17 "Lab message"
```

Check—

```bash
journalctl -t module17
```

---

# 36. Remote Syslog

Central Log Server-এ UDP/TCP/TLS দিয়ে Log পাঠানো যায়।

Security-এর জন্য TLS Preferred।

---

# 37. Log Rotation

Log File বড় হয়ে Disk Full হওয়া ঠেকাতে Rotation।

Tool—

```text
logrotate
```

---

# 38. logrotate Config

```text
/etc/logrotate.conf
/etc/logrotate.d/
```

---

# 39. Example

```conf
/var/log/example.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

---

# 40. Directive

| Directive | কাজ |
|---|---|
| daily | দৈনিক Rotate |
| weekly | সাপ্তাহিক |
| rotate 7 | ৭টি পুরোনো Copy |
| compress | Compress |
| delaycompress | এক Rotation পরে Compress |
| missingok | Missing হলে Error নয় |
| notifempty | Empty হলে Rotate নয় |
| create | নতুন File তৈরি |
| postrotate | Rotation-এর পর Command |

---

# 41. Test logrotate

```bash
sudo logrotate -d /etc/logrotate.conf
```

Debug/Dry-run।

---

# 42. Force Rotation

```bash
sudo logrotate -f /etc/logrotate.conf
```

Production-এ সতর্কতা।

---

# 43. Large Log Find

```bash
sudo du -ah /var/log | sort -h | tail
```

---

# 44. File Size

```bash
ls -lh /var/log/syslog
du -h /var/log/syslog
```

---

# 45. Deleted Open Log

```bash
sudo lsof +L1
```

Service File Open রাখলে Disk Space Release নাও হতে পারে।

---

# 46. Log Truncate

```bash
sudo truncate -s 0 /var/log/example.log
```

Evidence Loss হতে পারে। Backup ও Approval ছাড়া নয়।

---

# 47. Log Copy

```bash
sudo cp -a /var/log/example.log "$HOME/example.log.copy"
```

---

# 48. Hash

```bash
sha256sum example.log.copy > example.log.copy.sha256
```

---

# 49. Live File Log

```bash
tail -F /var/log/syslog
```

---

# 50. Error Search

```bash
grep -iE "error|failed|critical" logfile
```

---

# 51. Authentication Failure

```bash
grep -i "failed password" /var/log/auth.log
```

Journal—

```bash
journalctl -u ssh --since today | grep -i failed
```

---

# 52. Successful Login

```bash
last
```

---

# 53. Failed Login

```bash
sudo lastb
```

---

# 54. Reboot History

```bash
last -x | head
```

---

# 55. OOM Event

```bash
journalctl -k | grep -iE "out of memory|killed process"
```

---

# 56. Disk Error

```bash
journalctl -k | grep -iE "I/O error|filesystem error|ext4|xfs"
```

---

# 57. Service Crash

```bash
journalctl -u service-name --since "1 hour ago"
```

---

# 58. Log Timezone

```bash
timedatectl
```

Incident Analysis-এ Timezone ও Clock Sync অত্যন্ত গুরুত্বপূর্ণ।

---

# 59. NTP Status

```bash
timedatectl status
```

---

# 60. Evidence Collection Workflow

1. Incident Time নির্ধারণ
2. Timezone Verify
3. Original Log Preserve
4. Hash
5. Working Copy
6. Relevant Filter
7. Commands Record
8. Timeline তৈরি
9. Secure Storage

---

# 61. Never Modify Original Evidence

`sed -i`, Truncate বা Editor দিয়ে Original Log পরিবর্তন করবেন না।

---

# 62. Journal Export

```bash
journalctl --since "2026-08-02 09:00" --until "2026-08-02 10:00" > incident-journal.txt
```

Errorও চাইলে—

```bash
journalctl ... > incident-journal.txt 2>&1
```

---

# 63. Structured Export

```bash
journalctl -o short-iso-precise > journal-precise.txt
```

---

# 64. Log Permission

Sensitive Log সাধারণ User Access করতে পারে না।

`sudo` প্রয়োজন হতে পারে।

---

# 65. Log Group

Debian/Ubuntu-তে `adm` বা `systemd-journal` Group Log Access দিতে পারে।

Least Privilege অনুসরণ করুন।

---

# 66. Common Error: No Entries

সম্ভাব্য কারণ—

- Wrong Unit
- Wrong Boot
- Journal Volatile
- Time Range ভুল
- Service Log অন্য File-এ

---

# 67. Common Error: Journal Missing Previous Boot

Persistent Storage Enabled ছিল না।

---

# 68. Common Error: Disk Full

```bash
df -h
df -i
journalctl --disk-usage
du -sh /var/log/*
```

---

# 69. Common Error: Log Not Updating

- Service stopped
- Wrong File
- Rotation
- Permission
- rsyslog/journald issue
- Application Logging Disabled

---

# 70. Common Error: Duplicate Log

journald ও rsyslog দুদিকে Write হলে Duplicate Storage হতে পারে।

Architecture Review করুন।

---

# 71. Log Retention

Retention নির্ধারণে—

- Compliance
- Disk
- Investigation Need
- Backup
- Central SIEM
- Privacy

বিবেচনা করুন।

---

# 72. Centralized Logging

Wazuh, Elastic, Splunk, Graylog, SIEM-এ Log Forward করা যায়।

Agent Health ও Parsing Verify করতে হয়।

---

# 73. Security Best Practices

- Time Sync
- Restricted Permission
- Central Copy
- Tamper Protection
- Retention
- Rotation
- Alerting
- Hash/Evidence Handling
- Sensitive Data Masking

---

# 74. Practical Lab 01: `/var/log`

```bash
ls -lah /var/log
```

---

# 75. Practical Lab 02: Current Boot

```bash
journalctl -b -n 30 --no-pager
```

---

# 76. Practical Lab 03: Priority

```bash
journalctl -p err -b --no-pager
```

---

# 77. Practical Lab 04: Service Log

```bash
journalctl -u ssh -b --no-pager | tail -n 20
```

---

# 78. Practical Lab 05: Time Filter

```bash
journalctl --since "30 minutes ago" --no-pager
```

---

# 79. Practical Lab 06: Logger

```bash
logger -t module17 "Linux log lab test"
journalctl -t module17 --no-pager
```

---

# 80. Practical Lab 07: Disk Usage

```bash
journalctl --disk-usage
sudo du -sh /var/log/* 2>/dev/null | sort -h | tail
```

---

# 81. Practical Lab 08: logrotate Review

```bash
cat /etc/logrotate.conf
ls /etc/logrotate.d
```

---

# 82. Practical Lab 09: Authentication Review

```bash
last | head
sudo lastb | head
```

---

# 83. Practical Lab 10: Evidence Export

```bash
mkdir -p "$HOME/log-lab"
journalctl --since "10 minutes ago" -o short-iso > "$HOME/log-lab/recent-journal.txt"
sha256sum "$HOME/log-lab/recent-journal.txt"
```

---

# 84. Practice Tasks

1. `/var/log`-এর গুরুত্বপূর্ণ File লিখুন।
2. Current ও Previous Boot Log দেখুন।
3. Service-specific Log দেখুন।
4. Time Range Filter করুন।
5. Priority Filter করুন।
6. Logger দিয়ে Test Event তৈরি করুন।
7. Journal Disk Usage দেখুন।
8. logrotate Directive ব্যাখ্যা করুন।
9. Failed SSH Login খুঁজুন।
10. Evidence Collection Checklist লিখুন।

---

# 85. Module Summary

- Log Troubleshooting, Audit ও Security-এর জন্য গুরুত্বপূর্ণ
- `/var/log` Traditional Log Location
- journald Structured Log Store
- `journalctl` Boot, Unit, Time, Priority অনুযায়ী Filter করে
- rsyslog Traditional Syslog Routing করে
- logrotate Log Size ও Retention Manage করে
- Timezone ও NTP Incident Analysis-এ জরুরি
- Original Evidence পরিবর্তন করা উচিত নয়
- Disk Full, Deleted Open File ও Retention Logging Problem তৈরি করতে পারে
- Centralized Logging Investigation ও Monitoring উন্নত করে

---

# 86. Multiple Choice Questions

## MCQ 01
Traditional Log Directory?  
A. `/var/log`  B. `/etc/log`  C. `/home/log`  D. `/proc/log`  
**সঠিক উত্তর:** A. `/var/log`

## MCQ 02
Current Boot Journal?  
A. `journalctl -b`  B. `journalctl -p`  C. `journalctl -x`  D. `journalctl -u`  
**সঠিক উত্তর:** A. `journalctl -b`

## MCQ 03
Service Log?  
A. `journalctl -u service`  B. `journalctl -d service`  C. `cat service`  D. `ps log`  
**সঠিক উত্তর:** A. `journalctl -u service`

## MCQ 04
Live Journal?  
A. `journalctl -f`  B. `journalctl -r`  C. `journalctl -n`  D. `journalctl -k`  
**সঠিক উত্তর:** A. `journalctl -f`

## MCQ 05
Kernel Journal?  
A. `journalctl -k`  B. `journalctl -m`  C. `journalctl -s`  D. `journalctl -a`  
**সঠিক উত্তর:** A. `journalctl -k`

## MCQ 06
Log Rotation Tool?  
A. logrotate  B. logmove  C. logcopy  D. logclean  
**সঠিক উত্তর:** A. logrotate

## MCQ 07
Journal Disk Usage?  
A. `journalctl --disk-usage`  B. `df journal`  C. `du journalctl`  D. `journalctl --size`  
**সঠিক উত্তর:** A. `journalctl --disk-usage`

## MCQ 08
Test Syslog Message?  
A. `logger`  B. `echoctl`  C. `logadd`  D. `journaladd`  
**সঠিক উত্তর:** A. `logger`

## MCQ 09
Evidence-এর আগে কী করবেন?  
A. Hash ও Copy  B. Original Edit  C. Truncate  D. Delete  
**সঠিক উত্তর:** A. Hash ও Copy

## MCQ 10
Logging-এর জন্য সঠিক Time গুরুত্বপূর্ণ কেন?  
A. Timeline Accuracy  B. Disk Speed  C. CPU Cooling  D. Password Length  
**সঠিক উত্তর:** A. Timeline Accuracy

---

# 87. Interview Questions and Answers

## 1. journald ও rsyslog-এর পার্থক্য কী?
journald Structured Journal রাখে; rsyslog Traditional Syslog File/Remote Routing করে।

## 2. `journalctl -b` কী?
Current Boot-এর Journal দেখায়।

## 3. Service Log কীভাবে দেখবেন?
`journalctl -u service-name`।

## 4. Priority Filter কীভাবে করবেন?
`journalctl -p err` বা Range ব্যবহার করে।

## 5. logrotate কেন দরকার?
Log File সীমাহীন বড় হয়ে Disk Full হওয়া ঠেকাতে Rotation, Compression ও Retention করে।

## 6. Deleted Open Log কী?
File Delete হয়েছে কিন্তু Process Open রেখেছে, তাই Disk Space Release হয়নি।

## 7. Previous Boot Log না থাকলে কারণ কী?
Persistent Journal Storage Enabled ছিল না বা Retention-এ Delete হয়েছে।

## 8. Incident Evidence কীভাবে Collect করবেন?
Time Range Export, Original Preserve, Hash, Working Copy, Command Record ও Secure Storage।

## 9. Authentication Log কোথায়?
Debian/Ubuntu-তে `/var/log/auth.log`, RHEL-based-এ `/var/log/secure`, অথবা Journal।

## 10. Centralized Logging-এর সুবিধা কী?
Tamper Resistance, Unified Search, Correlation, Alerting, Retention ও SIEM Analysis।

---

# ✅ Module Completion Checklist

- [ ] `/var/log` বুঝি
- [ ] `journalctl` ব্যবহার করতে পারি
- [ ] Boot/Unit/Time/Priority Filter করতে পারি
- [ ] Live Log Monitor করতে পারি
- [ ] rsyslog-এর Basic জানি
- [ ] logrotate বুঝি
- [ ] Log Disk Usage Check করতে পারি
- [ ] Authentication ও Kernel Log দেখতে পারি
- [ ] Evidence Export ও Hash করতে পারি
- [ ] Common Logging Problem Troubleshoot করতে পারি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 18: Disk and Storage Management

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../16_module/16_module.md) | [Next Module ⏩](../18_module/18_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../16_module/16_module.md) | [Next Module ⏩](../18_module/18_module.md)

</div>
