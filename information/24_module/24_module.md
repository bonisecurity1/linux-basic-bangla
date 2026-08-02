# Module 24: System Monitoring and Troubleshooting

<div align="center">

## 📊 System Monitoring and Troubleshooting

### CPU, Memory, Load, Disk, I/O, Network, Service, Log, Baseline ও Root Cause Analysis

**Course:** Linux Basic  
**Module:** 24  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Monitoring সমস্যা হওয়ার আগে Warning দেয়। Troubleshooting অনুমান নয়; Evidence সংগ্রহ, Scope নির্ধারণ, Hypothesis Test এবং Root Cause Identify করার পদ্ধতি।

---

# 🎯 Learning Objectives

- CPU, Memory, Disk, I/O, Network ও Service Health দেখতে পারবেন
- Load Average বুঝতে পারবেন
- High CPU/Memory/Disk সমস্যা Investigate করতে পারবেন
- Structured Troubleshooting Flow অনুসরণ করতে পারবেন
- Evidence ও Timeline তৈরি করতে পারবেন

---

# 1. Monitoring কী?

System Metric, Log ও Availability নিয়মিত পর্যবেক্ষণ।

---

# 2. Troubleshooting কী?

Problem-এর কারণ Evidence দিয়ে খুঁজে Fix ও Verify করা।

---

# 3. Golden Signals

- Latency
- Traffic
- Errors
- Saturation

---

# 4. Baseline

Normal সময়ের Metric।

Baseline ছাড়া 70% CPU High কি না বোঝা কঠিন।

---

# 5. Uptime ও Load

```bash
uptime
```

---

# 6. Load Average

1, 5, 15 Minute Runnable/Uninterruptible Task Average।

CPU Core Count-এর সঙ্গে তুলনা করুন।

---

# 7. CPU Count

```bash
nproc
lscpu
```

---

# 8. Top

```bash
top
```

---

# 9. CPU Top Process

```bash
ps aux --sort=-%cpu | head
```

---

# 10. Per-CPU

```bash
mpstat -P ALL 1 5
```

`sysstat` প্রয়োজন।

---

# 11. Memory

```bash
free -h
```

`available` গুরুত্বপূর্ণ।

---

# 12. Memory Top Process

```bash
ps aux --sort=-%mem | head
```

---

# 13. Swap

```bash
swapon --show
vmstat 1 5
```

---

# 14. `vmstat`

CPU, Memory, Process, Swap ও I/O Summary।

Columns Contextসহ বুঝুন।

---

# 15. Disk Space

```bash
df -h
df -i
```

---

# 16. Directory Usage

```bash
du -xhd1 /var 2>/dev/null | sort -h
```

---

# 17. Deleted Open File

```bash
sudo lsof +L1
```

---

# 18. Disk I/O

```bash
iostat -xz 1 5
```

---

# 19. I/O Process

```bash
sudo iotop
```

Tool Install ও Privilege প্রয়োজন।

---

# 20. Network Interface Counter

```bash
ip -s link
```

---

# 21. Socket Summary

```bash
ss -s
```

---

# 22. Listening Port

```bash
sudo ss -tulpn
```

---

# 23. Connectivity

```bash
ping -c 4 gateway
curl -I service-url
dig domain
```

---

# 24. Service Health

```bash
systemctl --failed
systemctl status service
```

---

# 25. Service Log

```bash
journalctl -u service --since "30 minutes ago"
```

---

# 26. Kernel Log

```bash
journalctl -k -b
dmesg -T | tail
```

---

# 27. OOM

```bash
journalctl -k | grep -iE "out of memory|killed process"
```

---

# 28. Reboot History

```bash
last -x | head
```

---

# 29. Login History

```bash
last | head
sudo lastb | head
```

---

# 30. Time Sync

```bash
timedatectl
```

---

# 31. CPU Troubleshooting

1. Load
2. CPU Core
3. Top Process
4. Thread
5. Application Log
6. Recent Change
7. Workload
8. I/O Wait
9. Mitigation
10. Root Cause

---

# 32. High Memory Troubleshooting

- `free -h`
- Top Process
- RSS vs VSZ
- Swap
- OOM Log
- Cache
- Leak Pattern
- Restart Impact

---

# 33. Disk Full Troubleshooting

- `df -h`
- `df -i`
- `du`
- `/var/log`
- Cache
- Temp
- Deleted Open File
- Retention

---

# 34. I/O Wait

High `wa`—

- Slow Disk
- NFS
- Storage Failure
- Heavy Database
- Backup
- Swap Thrashing

---

# 35. Network Problem

- Interface
- IP
- Route
- DNS
- Port
- Firewall
- Application
- External Dependency

---

# 36. Service Down

- Status
- Journal
- Config Test
- Port
- Permission
- Dependency
- Resource
- Recent Change

---

# 37. Process Hung

- State
- Stack/Thread
- D-state
- Open File
- Network
- Signal
- Log

---

# 38. RCA কী?

Root Cause Analysis Problem-এর মূল কারণ, Contributing Factor এবং Corrective Action নির্ধারণ করে।

---

# 39. RCA Structure

- Incident Summary
- Date/Time
- Impact
- Timeline
- Evidence
- Root Cause
- Contributing Factors
- Mitigation
- Corrective Action
- Preventive Action
- Owner
- Due Date

---

# 40. Evidence Collection

```bash
date
hostname
uptime
free -h
df -h
df -i
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
systemctl --failed
```

---

# 41. Timestamped Evidence Directory

```bash
dir="$HOME/evidence-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$dir"
```

---

# 42. Command Record

```bash
script "$dir/session.log"
```

Sensitive Data সতর্কতা।

---

# 43. Change Correlation

Incident-এর আগে—

- Deployment
- Config Change
- Patch
- Reboot
- Traffic Spike
- Backup
- Certificate
- Network Change

হয়েছিল কি না দেখুন।

---

# 44. Mitigation বনাম Root Cause

Mitigation Service Restore করে।

Root Cause Explain করে কেন Problem হলো।

Reboot Mitigation হতে পারে, Root Cause নয়।

---

# 45. Monitoring Tool

Basic—

- top
- vmstat
- iostat
- free
- df
- ss
- journalctl

Advanced—

- Prometheus
- Grafana
- Zabbix
- Wazuh
- Nagios
- Elastic

---

# 46. Alert Quality

ভালো Alert—

- Actionable
- Severity
- Host/Service
- Timestamp
- Threshold
- Context
- Runbook

---

# 47. Threshold

Static Threshold সব Workload-এর জন্য ঠিক নয়।

Baseline, Duration ও Business Impact বিবেচনা করুন।

---

# 48. False Positive

Alert আছে কিন্তু Action দরকার নেই।

Tuning প্রয়োজন, Blindly Disable নয়।

---

# 49. Capacity Planning

Trend দেখে—

- CPU
- RAM
- Disk
- IOPS
- Network
- Growth

আগে থেকেই Capacity Plan।

---

# 50. Common Mistake

- Reboot আগে Evidence না নেওয়া
- এক Metric দেখে সিদ্ধান্ত
- Root হিসেবে Dangerous Cleanup
- Log Delete
- Change Document না করা
- Symptom-কে Root Cause বলা

---

# 51. Practical Lab 01

```bash
uptime
nproc
lscpu | head
```

---

# 52. Practical Lab 02

```bash
free -h
vmstat 1 5
```

---

# 53. Practical Lab 03

```bash
df -h
df -i
du -sh "$HOME"
```

---

# 54. Practical Lab 04

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

---

# 55. Practical Lab 05

```bash
systemctl --failed
```

---

# 56. Practical Lab 06

```bash
journalctl -p err -b --no-pager | tail -n 30
```

---

# 57. Practical Lab 07

```bash
ss -s
ip -s link
```

---

# 58. Practical Lab 08

```bash
sudo lsof +L1
```

---

# 59. Practical Lab 09

একটি Health Report তৈরি করুন।

---

# 60. Practical Lab 10

একটি Simulated Incident-এর RCA লিখুন—

- High CPU
- Top Process
- Impact
- Mitigation
- Root Cause Hypothesis
- Prevention

---

# 61. Practice Tasks

1. Load Average ব্যাখ্যা করুন।
2. CPU Top Process দেখুন।
3. Memory Top Process দেখুন।
4. Disk ও Inode Check করুন।
5. Deleted Open File খুঁজুন।
6. Failed Service List করুন।
7. Error Journal দেখুন।
8. Network Health দেখুন।
9. Baseline তৈরি করুন।
10. RCA Template পূরণ করুন।

---

# 62. Module Summary

- Monitoring Continuous Visibility দেয়
- Baseline Normal State বোঝায়
- Load CPU Count ও I/O Contextসহ Interpret করতে হয়
- Memory-তে `available` গুরুত্বপূর্ণ
- Disk Full শুধু Space নয়, Inode/Open File-ও হতে পারে
- Service Troubleshooting Status ও Log দিয়ে শুরু
- Reboot Evidence মুছে দিতে পারে
- Mitigation Root Cause নয়
- RCA Timeline, Evidence, Cause ও Action Document করে
- Alert Actionable ও Tuned হওয়া উচিত

---

# 63. Multiple Choice Questions

## MCQ 01
Load দেখার Command?  
A. `uptime`  B. `mkdir`  C. `chmod`  D. `tar`  
**সঠিক উত্তর:** A. `uptime`

## MCQ 02
Available Memory?  
A. `free -h`  B. `df -h`  C. `ss -s`  D. `ip addr`  
**সঠিক উত্তর:** A. `free -h`

## MCQ 03
Inode Usage?  
A. `df -i`  B. `du -i`  C. `free -i`  D. `ps -i`  
**সঠিক উত্তর:** A. `df -i`

## MCQ 04
Disk I/O Tool?  
A. `iostat`  B. `whoami`  C. `hostname`  D. `passwd`  
**সঠিক উত্তর:** A. `iostat`

## MCQ 05
Failed Service?  
A. `systemctl --failed`  B. `ps --failed`  C. `journal --failed`  D. `service list-error`  
**সঠিক উত্তর:** A. `systemctl --failed`

## MCQ 06
Deleted Open File?  
A. `lsof +L1`  B. `rm -L1`  C. `df -L1`  D. `ls -L1`  
**সঠিক উত্তর:** A. `lsof +L1`

## MCQ 07
OOM Log কোথায়?  
A. Kernel Journal  B. Only `/tmp`  C. DNS  D. fstab  
**সঠিক উত্তর:** A. Kernel Journal

## MCQ 08
Reboot কী?  
A. Mitigation হতে পারে  B. সবসময় Root Cause  C. Backup  D. Monitoring  
**সঠিক উত্তর:** A. Mitigation হতে পারে

## MCQ 09
RCA-এর মূল ভিত্তি?  
A. Evidence  B. Guess  C. Rumor  D. Reboot only  
**সঠিক উত্তর:** A. Evidence

## MCQ 10
Golden Signal কোনটি?  
A. Latency  B. Username  C. File name  D. Shell color  
**সঠিক উত্তর:** A. Latency

---

# 64. Interview Questions and Answers

## 1. Load Average কী?
Runnable ও uninterruptible task-এর 1/5/15-minute average।

## 2. High CPU কীভাবে Investigate করবেন?
Load, core count, top process/thread, logs, workload, recent change।

## 3. High Memory কীভাবে Investigate করবেন?
Available memory, RSS, swap, OOM, process trend, leak।

## 4. `df` ও `du` mismatch কেন?
Deleted open file, reserved block, mount boundary।

## 5. I/O Wait কী?
CPU কাজের বদলে storage I/O completion-এর জন্য অপেক্ষা।

## 6. Baseline কী?
Normal operation-এর expected metric range।

## 7. Mitigation ও Root Cause?
Mitigation impact কমায়; root cause মূল কারণ ব্যাখ্যা করে।

## 8. RCA-তে কী থাকে?
Summary, impact, timeline, evidence, cause, action, owner, due date।

## 9. Alert Fatigue কী?
অতিরিক্ত low-quality alert-এর কারণে গুরুত্বপূর্ণ alert miss হওয়া।

## 10. Reboot-এর আগে কী Collect করবেন?
Time, uptime, process, memory, disk, service, logs, network, recent changes।

---

# ✅ Module Completion Checklist

- [ ] CPU/Load বুঝি
- [ ] Memory/Swap Check করতে পারি
- [ ] Disk/Inode Check করতে পারি
- [ ] I/O ও Network Metric বুঝি
- [ ] Service/Log Review করতে পারি
- [ ] High CPU/Memory Troubleshoot করতে পারি
- [ ] Evidence Collect করতে পারি
- [ ] RCA লিখতে পারি
- [ ] Monitoring Baseline বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 25: Linux Security Basics and Final Lab

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../23_module/23_module.md) | [Next Module ⏩](../25_module/25_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../23_module/23_module.md) | [Next Module ⏩](../25_module/25_module.md)

</div>
