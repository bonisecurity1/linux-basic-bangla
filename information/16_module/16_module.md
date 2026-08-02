# Module 16: Service Management with systemd

<div align="center">

## 🛠️ Linux Service Management with systemd

### `systemctl`, Unit, Service State, Enable, Disable, Mask, Restart, Reload ও Troubleshooting

**Course:** Linux Basic  
**Module:** 16  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Server-এ Web Server, SSH, Database, Cron, Firewall এবং Monitoring Agent সাধারণত Background Service হিসেবে চলে। Modern Linux Distribution-এ এসব Service পরিচালনার জন্য systemd ব্যবহৃত হয়।

এই মডিউলে আমরা শিখব—

- systemd কী
- Unit ও Service কী
- `systemctl`
- Start, Stop, Restart, Reload
- Enable ও Disable
- Mask ও Unmask
- Active, Inactive, Failed State
- Unit File
- Dependency
- Target
- Service Log
- Boot-time Service Troubleshooting
- Safe Production Service Management

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- systemd ও systemctl বুঝতে পারবেন
- Service Status দেখতে পারবেন
- Service Start, Stop, Restart ও Reload করতে পারবেন
- Boot-এ Service Enable/Disable করতে পারবেন
- Mask ও Unmask বুঝতে পারবেন
- Failed Service Troubleshoot করতে পারবেন
- Unit File-এর Basic Structure বুঝতে পারবেন
- Target ও Dependency-এর Basic ধারণা পাবেন

---

# 1. systemd কী?

systemd হলো Linux-এর Init System ও Service Manager।

এটি—

- Boot Process পরিচালনা করে
- Service Start/Stop করে
- Dependency Handle করে
- Logging Integrate করে
- Socket, Timer, Mount ও Target Unit Manage করে

---

# 2. PID 1

systemd সাধারণত PID 1 হিসেবে চলে।

```bash
ps -p 1 -o pid,comm,args
```

---

# 3. Unit কী?

systemd যে Resource Manage করে তাকে Unit বলে।

প্রধান Unit Type—

- `.service`
- `.socket`
- `.timer`
- `.target`
- `.mount`
- `.path`
- `.device`

---

# 4. Service Unit

Service Process Manage করে।

উদাহরণ—

```text
sshd.service
nginx.service
cron.service
NetworkManager.service
```

---

# 5. `systemctl`

systemd Unit Manage করার Command।

```bash
systemctl
```

Running Unit List দেখাতে পারে।

---

# 6. Service Status

```bash
systemctl status ssh
```

বা—

```bash
systemctl status sshd
```

Distribution অনুযায়ী Service Name ভিন্ন হতে পারে।

---

# 7. Active State

সাধারণ State—

- active
- inactive
- failed
- activating
- deactivating

---

# 8. Is Active

```bash
systemctl is-active nginx
```

---

# 9. Is Enabled

```bash
systemctl is-enabled nginx
```

---

# 10. Service Start

```bash
sudo systemctl start nginx
```

বর্তমান Session-এ Start করবে, Boot Enable করবে না।

---

# 11. Service Stop

```bash
sudo systemctl stop nginx
```

Production Service Stop করার আগে Impact Review করুন।

---

# 12. Service Restart

```bash
sudo systemctl restart nginx
```

Service বন্ধ হয়ে আবার Start হয়।

Short Interruption হতে পারে।

---

# 13. Service Reload

```bash
sudo systemctl reload nginx
```

Supported হলে Service বন্ধ না করে Configuration Reload করে।

---

# 14. Reload-or-restart

```bash
sudo systemctl reload-or-restart nginx
```

Reload Support না করলে Restart হতে পারে।

---

# 15. Enable

Boot-এর সময় Start করতে—

```bash
sudo systemctl enable nginx
```

---

# 16. Disable

Boot Auto-start বন্ধ—

```bash
sudo systemctl disable nginx
```

বর্তমানে Running Service Stop হয় না।

---

# 17. Enable and Start

```bash
sudo systemctl enable --now nginx
```

---

# 18. Disable and Stop

```bash
sudo systemctl disable --now nginx
```

---

# 19. Mask

Service Start সম্পূর্ণ Block করতে—

```bash
sudo systemctl mask service-name
```

Dependency দিয়েও Start হতে পারবে না।

---

# 20. Unmask

```bash
sudo systemctl unmask service-name
```

---

# 21. Mask ও Disable পার্থক্য

| Action | Boot Auto-start | Manual Start |
|---|---|---|
| Disable | বন্ধ | সম্ভব |
| Mask | বন্ধ | Block |

---

# 22. Failed Unit List

```bash
systemctl --failed
```

---

# 23. Reset Failed

```bash
sudo systemctl reset-failed service-name
```

এটি Root Cause Fix করে না; Failed State Clear করে।

---

# 24. Service List

```bash
systemctl list-units --type=service
```

সব Installed Service—

```bash
systemctl list-unit-files --type=service
```

---

# 25. Running Service

```bash
systemctl list-units --type=service --state=running
```

---

# 26. Unit File Location

Common Location—

```text
/etc/systemd/system
/run/systemd/system
/usr/lib/systemd/system
/lib/systemd/system
```

Local Override সাধারণত `/etc/systemd/system`-এ।

---

# 27. Unit File দেখুন

```bash
systemctl cat nginx
```

---

# 28. Unit Properties

```bash
systemctl show nginx
```

নির্দিষ্ট Property—

```bash
systemctl show nginx -p MainPID -p ActiveState -p SubState
```

---

# 29. Unit File Structure

```ini
[Unit]
Description=Example Service
After=network.target

[Service]
ExecStart=/usr/local/bin/example
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

# 30. `[Unit]`

Metadata ও Dependency থাকে।

Common Directive—

- Description
- After
- Before
- Wants
- Requires

---

# 31. `[Service]`

Service Runtime Configuration।

Common Directive—

- Type
- ExecStart
- ExecStop
- Restart
- User
- Group
- WorkingDirectory
- Environment

---

# 32. `[Install]`

Enable Behaviour নির্ধারণ করে।

Common—

```text
WantedBy=multi-user.target
```

---

# 33. Service Type

Common Type—

- simple
- exec
- forking
- oneshot
- notify
- idle

---

# 34. MainPID

```bash
systemctl show service-name -p MainPID
```

---

# 35. Restart Policy

```ini
Restart=on-failure
RestartSec=5
```

Crash হলে Auto-restart করতে পারে।

---

# 36. User ও Group

```ini
User=appuser
Group=appgroup
```

Service Root হিসেবে না চালিয়ে Least Privilege ব্যবহার করা ভালো।

---

# 37. Environment Variable

```ini
Environment="APP_ENV=production"
```

অথবা—

```ini
EnvironmentFile=/etc/example/example.env
```

Secret File Permission Restrictive হওয়া উচিত।

---

# 38. Working Directory

```ini
WorkingDirectory=/opt/example
```

---

# 39. Custom Service তৈরি

```bash
sudo nano /etc/systemd/system/example.service
```

তারপর—

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now example
```

---

# 40. `daemon-reload`

Unit File পরিবর্তনের পর—

```bash
sudo systemctl daemon-reload
```

Service Config File পরিবর্তনের জন্য সবসময় নয়; Unit File পরিবর্তনে প্রয়োজন।

---

# 41. Edit Override

```bash
sudo systemctl edit nginx
```

Drop-in Override তৈরি করে।

Full Edit—

```bash
sudo systemctl edit --full nginx
```

Vendor File সরাসরি Edit না করাই ভালো।

---

# 42. Revert Override

```bash
sudo systemctl revert nginx
```

Impact বুঝে ব্যবহার করুন।

---

# 43. Dependency দেখুন

```bash
systemctl list-dependencies nginx
```

Reverse Dependency—

```bash
systemctl list-dependencies --reverse nginx
```

---

# 44. Target কী?

Target হলো Unit Group বা System State।

Common Target—

- multi-user.target
- graphical.target
- rescue.target
- emergency.target
- reboot.target
- poweroff.target

---

# 45. Default Target

```bash
systemctl get-default
```

---

# 46. Default Target Set

```bash
sudo systemctl set-default multi-user.target
```

GUI System-এ Change করার আগে প্রয়োজন বুঝুন।

---

# 47. Target Isolate

```bash
sudo systemctl isolate rescue.target
```

Current Session ও Service বন্ধ হতে পারে। Remote Production-এ খুব ঝুঁকিপূর্ণ।

---

# 48. Reboot

```bash
sudo systemctl reboot
```

---

# 49. Poweroff

```bash
sudo systemctl poweroff
```

---

# 50. Suspend

```bash
systemctl suspend
```

---

# 51. Service Log

```bash
journalctl -u nginx
```

Recent—

```bash
journalctl -u nginx --since "10 minutes ago"
```

Live—

```bash
journalctl -u nginx -f
```

---

# 52. Current Boot Log

```bash
journalctl -u nginx -b
```

---

# 53. Previous Boot

```bash
journalctl -u nginx -b -1
```

Persistent Journal Configuration প্রয়োজন হতে পারে।

---

# 54. Service Start Failure Workflow

```text
Status
  ↓
Journal
  ↓
Config Test
  ↓
Port/Permission Check
  ↓
Dependency Check
  ↓
Fix
  ↓
Restart
  ↓
Validate
```

---

# 55. Status Full Output

```bash
systemctl status nginx --no-pager -l
```

---

# 56. Configuration Test

Service-specific Command ব্যবহার করুন।

Nginx—

```bash
sudo nginx -t
```

Apache—

```bash
sudo apache2ctl configtest
```

SSH—

```bash
sudo sshd -t
```

---

# 57. Port Conflict

```bash
sudo ss -ltnp
```

একই Port অন্য Process ব্যবহার করছে কি না দেখুন।

---

# 58. Permission Problem

Service User Check—

```bash
systemctl show service-name -p User -p Group
```

File Permission—

```bash
namei -l /path/to/file
```

---

# 59. Exit Code

```bash
systemctl show service-name -p ExecMainStatus -p Result
```

---

# 60. Start Limit

বারবার Crash হলে systemd Start Limit Hit করতে পারে।

Fix-এর পর—

```bash
sudo systemctl reset-failed service-name
sudo systemctl start service-name
```

---

# 61. Timeout

Unit File-এ—

```ini
TimeoutStartSec=60
TimeoutStopSec=30
```

---

# 62. Kill Mode

```ini
KillMode=control-group
```

Default Behaviour Service-এর সব Process Group Stop করতে পারে।

---

# 63. Security Hardening

systemd Directive—

```ini
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
```

Application Compatibility Test প্রয়োজন।

---

# 64. `systemd-analyze`

Boot Time—

```bash
systemd-analyze
```

Slow Unit—

```bash
systemd-analyze blame
```

Critical Chain—

```bash
systemd-analyze critical-chain
```

---

# 65. Unit Verify

```bash
systemd-analyze verify /etc/systemd/system/example.service
```

---

# 66. Legacy `service` Command

```bash
sudo service nginx status
```

অনেক Distribution-এ systemctl Wrapper হিসেবে কাজ করে।

Modern System-এ `systemctl` Preferred।

---

# 67. SysV Init Script

Legacy Script—

```text
/etc/init.d/
```

systemd Compatibility দিয়ে চালাতে পারে।

---

# 68. Production Restart Checklist

- Maintenance Approval
- Active User/Traffic
- Config Test
- Backup
- Dependency
- Health Check
- Rollback
- Monitoring
- Log Review

---

# 69. Common Error: Unit Not Found

```bash
systemctl list-unit-files | grep name
```

Package Install আছে কি না দেখুন।

---

# 70. Common Error: Failed to Start

```bash
systemctl status service
journalctl -u service -b
```

---

# 71. Common Error: Permission Denied

Service User, File Permission, SELinux/AppArmor Check করুন।

---

# 72. Common Error: Address Already in Use

```bash
sudo ss -ltnp
```

Port Owner Process শনাক্ত করুন।

---

# 73. Common Error: Service Restart Loop

```bash
journalctl -u service --since "30 minutes ago"
systemctl show service -p NRestarts
```

---

# 74. Common Error: Enable Fails

Unit-এর `[Install]` Section না থাকলে Static Unit হতে পারে।

```bash
systemctl is-enabled service
```

---

# 75. Practical Lab 01: systemd Verify

```bash
ps -p 1 -o pid,comm,args
systemctl --version
```

---

# 76. Practical Lab 02: Service Status

```bash
systemctl status ssh --no-pager
```

Service Name না মিললে—

```bash
systemctl list-unit-files | grep -E 'ssh|sshd'
```

---

# 77. Practical Lab 03: Active/Enabled

```bash
systemctl is-active ssh
systemctl is-enabled ssh
```

---

# 78. Practical Lab 04: Running Service List

```bash
systemctl list-units --type=service --state=running
```

---

# 79. Practical Lab 05: Unit File

```bash
systemctl cat ssh
systemctl show ssh -p MainPID -p ActiveState -p SubState
```

---

# 80. Practical Lab 06: Dependency

```bash
systemctl list-dependencies ssh
```

---

# 81. Practical Lab 07: Journal

```bash
journalctl -u ssh -b --no-pager | tail -n 20
```

---

# 82. Practical Lab 08: Failed Unit

```bash
systemctl --failed
```

---

# 83. Practical Lab 09: Boot Analysis

```bash
systemd-analyze
systemd-analyze blame | head
```

---

# 84. Practical Lab 10: Safe Test Service

নিজের Home-এ Script—

```bash
mkdir -p "$HOME/systemd-lab"
cat > "$HOME/systemd-lab/hello.sh" <<'EOF'
#!/bin/bash
echo "Hello from systemd lab"
sleep 30
EOF
chmod +x "$HOME/systemd-lab/hello.sh"
```

System Unit তৈরির আগে Instructor বা Lab Environment ব্যবহার করুন।

---

# 85. Practice Tasks

1. systemd ও systemctl ব্যাখ্যা করুন।
2. Unit Type-এর উদাহরণ দিন।
3. Start, Restart ও Reload তুলনা করুন।
4. Enable ও Start-এর পার্থক্য লিখুন।
5. Disable ও Mask তুলনা করুন।
6. Failed Unit List করুন।
7. Unit File-এর তিনটি Section লিখুন।
8. Service Log দেখুন।
9. Port Conflict Troubleshoot করুন।
10. Production Restart Checklist লিখুন।

---

# 86. Module Summary

- systemd Linux Init ও Service Manager
- PID 1 সাধারণত systemd
- `systemctl` Unit Manage করে
- Start বর্তমান Session-এ Service চালায়
- Enable Boot Auto-start Configure করে
- Restart Service Interrupt করে
- Reload Supported হলে Config Apply করে
- Mask Service Start Block করে
- Unit File-এর `[Unit]`, `[Service]`, `[Install]` Section থাকে
- Unit File Change-এর পর `daemon-reload`
- `journalctl -u` Service Log দেখায়
- Failed Service Troubleshooting-এ Status, Log, Config, Port ও Permission Check জরুরি

---

# 87. Multiple Choice Questions

## MCQ 01
systemd সাধারণত কোন PID?  
A. 1  B. 0  C. 1000  D. 22  
**সঠিক উত্তর:** A. 1

## MCQ 02
Service Status Command?  
A. `systemctl status`  B. `systemctl file`  C. `service add`  D. `ps enable`  
**সঠিক উত্তর:** A. `systemctl status`

## MCQ 03
Boot Auto-start?  
A. `systemctl enable`  B. `systemctl reload`  C. `systemctl cat`  D. `systemctl show`  
**সঠিক উত্তর:** A. `systemctl enable`

## MCQ 04
Service Start সম্পূর্ণ Block?  
A. mask  B. disable  C. stop  D. reload  
**সঠিক উত্তর:** A. mask

## MCQ 05
Unit File পরিবর্তনের পর?  
A. `daemon-reload`  B. `poweroff`  C. `reset`  D. `history`  
**সঠিক উত্তর:** A. `daemon-reload`

## MCQ 06
Service Log?  
A. `journalctl -u service`  B. `cat /proc`  C. `who service`  D. `df service`  
**সঠিক উত্তর:** A. `journalctl -u service`

## MCQ 07
Failed Unit List?  
A. `systemctl --failed`  B. `systemctl --good`  C. `journalctl --all`  D. `ps --failed`  
**সঠিক উত্তর:** A. `systemctl --failed`

## MCQ 08
Unit File-এর Runtime Section?  
A. `[Service]`  B. `[Home]`  C. `[Log]`  D. `[Boot]`  
**সঠিক উত্তর:** A. `[Service]`

## MCQ 09
Boot Time Analyze?  
A. `systemd-analyze`  B. `systemctl boot`  C. `journal boot`  D. `uptime -b`  
**সঠিক উত্তর:** A. `systemd-analyze`

## MCQ 10
Production Restart-এর আগে?  
A. Config Test ও Impact Review  B. Logs Delete  C. Firewall Disable  D. Force Kill  
**সঠিক উত্তর:** A. Config Test ও Impact Review

---

# 88. Interview Questions and Answers

## 1. systemd কী?
Linux Init System ও Service Manager, যা Boot, Service, Dependency, Timer, Mount ও Logging পরিচালনা করে।

## 2. Start ও Enable-এর পার্থক্য কী?
Start এখন Service চালায়; Enable ভবিষ্যৎ Boot-এ Auto-start Configure করে।

## 3. Restart ও Reload-এর পার্থক্য কী?
Restart Process বন্ধ করে পুনরায় চালায়; Reload Process না থামিয়ে Config Apply করতে পারে।

## 4. Disable ও Mask-এর পার্থক্য কী?
Disable Boot Auto-start বন্ধ করে; Mask Manual ও Dependency Start Block করে।

## 5. Unit File-এর প্রধান Section কী?
`[Unit]`, `[Service]`, `[Install]`।

## 6. `daemon-reload` কখন লাগে?
systemd Unit File বা Drop-in পরিবর্তনের পর।

## 7. Failed Service কীভাবে Troubleshoot করবেন?
`systemctl status`, `journalctl -u`, Config Test, Port, Permission, Dependency ও Exit Code Check করব।

## 8. Target কী?
System State বা Unit Group, যেমন `multi-user.target` ও `graphical.target`।

## 9. `systemctl edit` কেন ভালো?
Vendor Unit পরিবর্তন না করে Drop-in Override তৈরি করে।

## 10. Restart Loop কীভাবে দেখবেন?
Journal, `NRestarts`, Restart Policy ও Application Error Review করব।

---

# ✅ Module Completion Checklist

- [ ] systemd বুঝি
- [ ] Service Status দেখতে পারি
- [ ] Start/Stop/Restart/Reload করতে পারি
- [ ] Enable/Disable বুঝি
- [ ] Mask/Unmask বুঝি
- [ ] Unit File পড়তে পারি
- [ ] Service Log দেখতে পারি
- [ ] Failed Service Troubleshoot করতে পারি
- [ ] Boot Analysis করতে পারি
- [ ] Production Restart Safety বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 17: Linux Log Management

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../15_module/15_module.md) | [Next Module ⏩](../17_module/17_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../15_module/15_module.md) | [Next Module ⏩](../17_module/17_module.md)

</div>
