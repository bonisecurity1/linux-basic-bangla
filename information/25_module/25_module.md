# Module 25: Linux Security Basics and Final Lab

<div align="center">

## 🛡️ Linux Security Basics and Final Practical Lab

### Least Privilege, Patch, Firewall, SSH, Audit, Integrity, Hardening, Incident Readiness ও Course Assessment

**Course:** Linux Basic  
**Module:** 25  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Security একটি Single Tool নয়। User, Permission, Patch, Service, Network, Log, Backup ও Monitoring—সব Control একসঙ্গে কাজ করে। এই Final Module-এ Course-এর মূল বিষয়গুলো Security Perspective থেকে Review এবং Practical Final Lab করা হবে।

---

# 🎯 Learning Objectives

- Linux Security-এর Basic Layer বুঝতে পারবেন
- Least Privilege ও Secure Configuration প্রয়োগ করতে পারবেন
- Patch, SSH, Firewall, Log ও Backup Review করতে পারবেন
- Basic Security Audit করতে পারবেন
- Incident-ready Evidence Package তৈরি করতে পারবেন
- Final Practical Assessment সম্পন্ন করতে পারবেন

---

# 1. Security Principle

প্রধান Principle—

- Least Privilege
- Defense in Depth
- Secure by Default
- Need to Know
- Separation of Duties
- Logging and Accountability
- Regular Patch
- Backup and Recovery

---

# 2. Asset Inventory

কী Protect করছেন তা আগে জানতে হবে।

Record—

- Hostname
- Owner
- IP
- OS
- Role
- Criticality
- Internet Exposure
- Backup
- Monitoring

---

# 3. OS Information

```bash
cat /etc/os-release
uname -r
hostnamectl
```

---

# 4. Patch Status

Debian/Ubuntu—

```bash
apt list --upgradable
```

RHEL—

```bash
dnf check-update
```

---

# 5. User Audit

```bash
awk -F: '{print $1, $3, $7}' /etc/passwd
```

---

# 6. UID 0 Audit

```bash
awk -F: '$3==0 {print $1}' /etc/passwd
```

---

# 7. Sudo Audit

```bash
sudo -l
sudo ls -l /etc/sudoers.d
```

---

# 8. Locked/Inactive Account

Organization Policy অনুযায়ী Review।

```bash
lastlog
```

---

# 9. Permission Audit

World-writable File Example—

```bash
sudo find /path -xdev -type f -perm -0002 -print
```

Scope সীমিত করুন।

---

# 10. SUID File

```bash
sudo find / -xdev -perm -4000 -type f -print 2>/dev/null
```

Expected Baseline-এর সঙ্গে Compare করুন।

---

# 11. SGID File

```bash
sudo find / -xdev -perm -2000 -type f -print 2>/dev/null
```

---

# 12. SSH Hardening Review

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries'
```

Effective Config দেখায়।

---

# 13. Listening Service

```bash
sudo ss -tulpn
```

প্রতিটি Port-এর Business Need থাকা উচিত।

---

# 14. Firewall

Ubuntu—

```bash
sudo ufw status verbose
```

RHEL—

```bash
sudo firewall-cmd --list-all
```

Generic—

```bash
sudo nft list ruleset
```

---

# 15. UFW Basic

```bash
sudo ufw status
```

Rule যোগ করার আগে SSH Access ও Console Plan জরুরি।

---

# 16. Firewalld Basic

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

---

# 17. nftables

Modern Packet Filtering Framework।

Ruleset—

```bash
sudo nft list ruleset
```

---

# 18. Service Audit

```bash
systemctl list-unit-files --type=service --state=enabled
systemctl --failed
```

Unused Service Disable করার আগে Dependency Review।

---

# 19. Process Audit

```bash
ps -eo user,pid,ppid,lstart,cmd --sort=-lstart
```

---

# 20. Package Audit

Unknown Source/Package Review।

Debian—

```bash
dpkg -l
```

RPM—

```bash
rpm -qa
```

---

# 21. Log Audit

```bash
journalctl -p warning..emerg -b
```

---

# 22. Authentication Review

```bash
last
sudo lastb
```

---

# 23. Time Sync

```bash
timedatectl
```

Security Timeline-এর জন্য জরুরি।

---

# 24. File Integrity

Checksum—

```bash
sha256sum important.conf
```

Package Verification—

```bash
rpm -V package
```

Debian Environment-এ `debsums` Tool ব্যবহার করা যায়।

---

# 25. AIDE পরিচিতি

File Integrity Monitoring Tool।

Baseline তৈরি করে Change Detect করতে পারে।

---

# 26. Wazuh FIM

Wazuh Agent File Change Monitor ও Alert করতে পারে।

Correct Scope ও Tuning দরকার।

---

# 27. AppArmor

```bash
sudo aa-status
```

Application Profile দিয়ে Access Restrict।

---

# 28. SELinux

```bash
getenforce
sestatus
```

Mode—

- Enforcing
- Permissive
- Disabled

Troubleshooting-এর জন্য Disable নয়; Context ও Audit Log Review।

---

# 29. Kernel Parameter

```bash
sysctl -a
```

Security Setting বুঝে Change করুন।

---

# 30. Core Dump

Sensitive Data থাকতে পারে।

```bash
ulimit -c
```

systemd-coredump Policy Review।

---

# 31. Mount Hardening

Temporary/Shared Mount-এ—

- nodev
- nosuid
- noexec

Compatibility অনুযায়ী।

---

# 32. `/tmp`

Sticky Bit Check—

```bash
ls -ld /tmp
```

Expected—

```text
drwxrwxrwt
```

---

# 33. Secret Management

Secret রাখবেন না—

- Git Repository
- Command Line
- World-readable File
- Log
- Shell History
- Plain Backup

---

# 34. Environment Secret Risk

```bash
/proc/PID/environ
```

Authorized User দেখতে পারে।

---

# 35. Backup Security

- Encrypt
- Restricted Access
- Immutable/Offline
- Integrity
- Retention
- Restore Test

---

# 36. Malware/Rootkit Tool

Tool Output একা Definitive নয়।

Examples—

- rkhunter
- chkrootkit
- ClamAV
- EDR

False Positive ও Baseline প্রয়োজন।

---

# 37. Auditd

Linux Audit Framework।

Status—

```bash
systemctl status auditd
```

Search—

```bash
ausearch
```

Advanced Rule Design প্রয়োজন।

---

# 38. Fail2ban

Repeated Authentication Failure দেখে Temporary Ban করতে পারে।

এটি Strong Auth, Firewall ও Monitoring-এর বিকল্প নয়।

---

# 39. Security Update

Critical Patch Priority দিন, কিন্তু Test ও Rollback Plan রাখুন।

---

# 40. Vulnerability Management

Flow—

```text
Inventory
 → Scan
 → Validate
 → Prioritize
 → Remediate
 → Verify
 → Report
```

---

# 41. CVE Severity

CVSS গুরুত্বপূর্ণ, কিন্তু Asset Exposure ও Business Impact-ও বিবেচনা করুন।

---

# 42. Incident Readiness

আগে থেকে—

- Log Retention
- Time Sync
- Asset Owner
- Backup
- Contact
- Runbook
- Evidence Storage
- Isolation Plan

প্রস্তুত রাখুন।

---

# 43. Suspected Incident প্রথম ধাপ

- Time Record
- Scope
- Preserve Evidence
- Notify
- Containment Plan
- Avoid unnecessary changes

---

# 44. Do Not

- Logs Delete
- Random Reboot
- Attacker Tool Run
- Evidence Edit
- Broad Password Share
- Unsupported Cleanup

---

# 45. Security Baseline Report

Sections—

- Host
- OS/Kernel
- Users/Sudo
- Listening Ports
- Firewall
- Enabled Services
- Patch
- Logs
- Backup
- Findings
- Priority
- Owner

---

# 46. Final Lab Scenario

আপনি একটি Linux Web Server পেয়েছেন। যাচাই করতে হবে—

- Server Identity
- Resource Health
- User/Sudo
- Network Port
- SSH
- Service
- Log
- Disk
- Patch
- Backup Readiness

---

# 47. Final Lab Step 1: Identity

```bash
date
hostnamectl
cat /etc/os-release
uname -r
uptime
```

---

# 48. Step 2: Resource

```bash
free -h
df -h
df -i
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

---

# 49. Step 3: User

```bash
id
awk -F: '$3==0 {print $1}' /etc/passwd
last | head
```

---

# 50. Step 4: Service

```bash
systemctl --failed
systemctl list-units --type=service --state=running
```

---

# 51. Step 5: Network

```bash
ip -4 addr
ip route
sudo ss -tulpn
```

---

# 52. Step 6: SSH

```bash
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

---

# 53. Step 7: Firewall

Available Tool অনুযায়ী Status দেখুন।

---

# 54. Step 8: Logs

```bash
journalctl -p err -b --no-pager | tail -n 50
journalctl -u ssh --since today --no-pager | tail -n 50
```

---

# 55. Step 9: Patch

Distribution অনুযায়ী Upgrade Preview।

---

# 56. Step 10: Backup

- Last Backup Date
- Destination
- Checksum
- Retention
- Restore Test
- Owner

Document করুন।

---

# 57. Final Report Finding Format

```text
Finding:
Risk:
Evidence:
Impact:
Recommendation:
Priority:
Owner:
Completion Check:
```

---

# 58. Priority

- Critical
- High
- Medium
- Low

Asset Exposure ও Exploitability বিবেচনা করুন।

---

# 59. Completion Check

Recommendation বাস্তবায়ন হয়েছে কি না Evidence দিয়ে যাচাই।

---

# 60. Final Practical Project

একটি Lab VM-এ—

1. User তৈরি
2. Group Permission
3. Package Install
4. Service Start
5. Firewall Status
6. SSH Key
7. Cron Job
8. Backup
9. Monitoring Report
10. Security Audit

সম্পন্ন করুন।

---

# 61. Course Final Checklist

- File System
- Terminal
- Commands
- User
- Permission
- Package
- Process
- Service
- Log
- Disk
- Network
- SSH
- Scheduling
- Script
- Backup
- Monitoring
- Security

---

# 62. Practice Tasks

1. UID 0 Account Audit করুন।
2. Sudo Access Review করুন।
3. Listening Port Inventory তৈরি করুন।
4. SSH Effective Config দেখুন।
5. Firewall Status দেখুন।
6. Enabled Service Review করুন।
7. Security Error Log দেখুন।
8. SUID File Baseline তৈরি করুন।
9. Backup Restore Test Document করুন।
10. Final Security Report লিখুন।

---

# 63. Module Summary

- Linux Security বহু Layer-এর সমন্বয়
- Least Privilege প্রধান Principle
- Patch, SSH, Firewall, Service ও Log নিয়মিত Review দরকার
- Unknown Port/Service Investigate করতে হয়
- Original Evidence Preserve করা জরুরি
- Backup Encrypted ও Restorable হওয়া উচিত
- SELinux/AppArmor Security Control, বাধা নয়
- Vulnerability Remediation Verify করতে হয়
- Incident Readiness আগে থেকে তৈরি করতে হয়
- Final Audit Evidence-based হওয়া উচিত

---

# 64. Multiple Choice Questions

## MCQ 01
Least Privilege কী?  
A. প্রয়োজনমতো Access  B. সবাই Root  C. chmod 777  D. No Logs  
**সঠিক উত্তর:** A. প্রয়োজনমতো Access

## MCQ 02
UID 0 Audit?  
A. `/etc/passwd` Filter  B. `df -h`  C. `ping`  D. `tar`  
**সঠিক উত্তর:** A. `/etc/passwd` Filter

## MCQ 03
Listening Port?  
A. `ss -tulpn`  B. `du -sh`  C. `free -h`  D. `whoami`  
**সঠিক উত্তর:** A. `ss -tulpn`

## MCQ 04
SSH Effective Config?  
A. `sshd -T`  B. `ssh -V only`  C. `cat known_hosts`  D. `ping 22`  
**সঠিক উত্তর:** A. `sshd -T`

## MCQ 05
Firewall Framework?  
A. nftables  B. tar  C. cron  D. grep  
**সঠিক উত্তর:** A. nftables

## MCQ 06
File Integrity?  
A. Checksum/FIM  B. Rename  C. Reboot  D. chmod 777  
**সঠিক উত্তর:** A. Checksum/FIM

## MCQ 07
Incident-এর সময় কী করবেন না?  
A. Logs Delete  B. Time Record  C. Evidence Preserve  D. Notify  
**সঠিক উত্তর:** A. Logs Delete

## MCQ 08
RAID কি Backup?  
A. না  B. হ্যাঁ  C. শুধু Linux-এ  D. শুধু Cloud-এ  
**সঠিক উত্তর:** A. না

## MCQ 09
Security Finding-এ কী দরকার?  
A. Evidence  B. Guess  C. Rumor  D. No Impact  
**সঠিক উত্তর:** A. Evidence

## MCQ 10
Course Final Goal?  
A. নিরাপদভাবে Linux Operate ও Troubleshoot  B. শুধু Command মুখস্থ  C. Root ব্যবহার  D. Logs বন্ধ  
**সঠিক উত্তর:** A. নিরাপদভাবে Linux Operate ও Troubleshoot

---

# 65. Interview Questions and Answers

## 1. Defense in Depth কী?
একাধিক Independent Security Control ব্যবহার।

## 2. Least Privilege কী?
User/Service-কে শুধু প্রয়োজনীয় Access দেওয়া।

## 3. Listening Port Audit কেন?
Unexpected Exposure ও Unauthorized Service শনাক্ত করতে।

## 4. SUID Audit কেন?
SUID Binary Privilege Escalation Risk তৈরি করতে পারে।

## 5. SELinux/AppArmor কী?
Mandatory Access Control দিয়ে Application Permission সীমিত করে।

## 6. File Integrity Monitoring কী?
Important File Change Detect ও Alert করা।

## 7. Incident Readiness কী?
Log, time sync, contacts, backup, runbook ও evidence process আগে প্রস্তুত রাখা।

## 8. Vulnerability Management Flow?
Inventory, scan, validate, prioritize, remediate, verify, report।

## 9. Security Finding কীভাবে লিখবেন?
Risk, evidence, impact, recommendation, priority, owner, completion check।

## 10. Linux Basic Course শেষে কী জানতে হবে?
System navigate, manage, secure, automate, monitor, troubleshoot ও document করা।

---

# ✅ Final Module Completion Checklist

- [ ] Linux Security Principle বুঝি
- [ ] User/Sudo Audit করতে পারি
- [ ] Permission/SUID Review করতে পারি
- [ ] Listening Port ও Firewall দেখতে পারি
- [ ] SSH Effective Config দেখতে পারি
- [ ] Service ও Patch Review করতে পারি
- [ ] Log ও Time Sync Check করতে পারি
- [ ] Backup Security বুঝি
- [ ] Incident Evidence Preserve করতে পারি
- [ ] Security Finding লিখতে পারি
- [ ] Final Practical Lab সম্পন্ন করেছি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি

---

# 🎓 Course Completion

আপনি Linux Basic Course-এর Module 01 থেকে Module 25 সম্পন্ন করেছেন।

পরবর্তী Learning Path—

```text
Linux Basic
   ↓
Linux System Administration
   ↓
Industrial Linux
   ↓
DevOps / Cloud / SOC / Cybersecurity
```

---

<div align="center">

## 🐧 Boni Security Linux Basic Course

### বাংলা ভাষায় সহজ, বাস্তব ও মানসম্মত Linux শিক্ষা

**Education Should Be Free**

</div>

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../24_module/24_module.md) | [✅ Course Complete](../../README.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../24_module/24_module.md) | [Next Module ⏩](../26_module/26_module.md)

</div>
