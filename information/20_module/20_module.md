# Module 20: SSH and Remote Access

<div align="center">

## 🔑 SSH and Secure Remote Access

### OpenSSH, Password, Key Authentication, `scp`, `sftp`, `rsync`, Port Forwarding ও SSH Hardening

**Course:** Linux Basic  
**Module:** 20  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

SSH হলো Linux Server নিরাপদভাবে Remote Manage করার প্রধান Protocol। ভুল SSH Configuration Server Lockout বা Unauthorized Access তৈরি করতে পারে।

এই মডিউলে আমরা শিখব—

- SSH Client ও Server
- Remote Login
- Host Key
- Password ও Key Authentication
- SSH Key Pair
- `ssh-copy-id`
- Client Configuration
- `scp`, `sftp`, `rsync`
- Port Forwarding
- `sshd_config`
- SSH Security ও Troubleshooting

---

# 🎯 Learning Objectives

- SSH দিয়ে Remote Login করতে পারবেন
- Key-based Authentication Configure করতে পারবেন
- File Securely Transfer করতে পারবেন
- SSH Client Config ব্যবহার করতে পারবেন
- Common SSH Error Troubleshoot করতে পারবেন
- Safe Hardening Workflow বুঝতে পারবেন

---

# 1. SSH কী?

SSH-এর পূর্ণরূপ—

> Secure Shell

Encrypted Remote Login ও Command Execution Protocol।

Default Port—

```text
22/TCP
```

---

# 2. SSH Client

```bash
ssh username@server-ip
```

Custom Port—

```bash
ssh -p 2222 username@server-ip
```

---

# 3. SSH Server

Service সাধারণত—

```text
ssh
sshd
```

Status—

```bash
systemctl status ssh
systemctl status sshd
```

---

# 4. First Connection

প্রথমবার Server Host Key Fingerprint দেখায়।

Fingerprint Out-of-band Channel দিয়ে Verify করা উচিত।

---

# 5. Known Hosts

```text
~/.ssh/known_hosts
```

Server Identity Record থাকে।

---

# 6. Host Key Changed Warning

সম্ভাব্য কারণ—

- Server Reinstall
- Host Key Rotate
- IP অন্য Host-এ
- Man-in-the-middle Risk

Blindly Remove করবেন না।

---

# 7. SSH Verbose

```bash
ssh -v user@host
```

আরও Detail—

```bash
ssh -vvv user@host
```

---

# 8. Remote Command

```bash
ssh user@host 'hostname && uptime'
```

---

# 9. Interactive TTY

```bash
ssh -t user@host 'sudo systemctl status nginx'
```

---

# 10. Password Authentication

সহজ কিন্তু Brute-force Risk বেশি।

Strong Password ও MFA/Access Control দরকার।

---

# 11. Key Authentication

Key Pair—

- Private Key
- Public Key

Private Key Client-এ গোপন থাকে।

---

# 12. Key Generate

Recommended modern key—

```bash
ssh-keygen -t ed25519 -C "user@device"
```

---

# 13. Key Files

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

---

# 14. Passphrase

Private Key চুরি হলেও Protection বাড়ায়।

---

# 15. Public Key Copy

```bash
ssh-copy-id user@server
```

Custom Key—

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server
```

---

# 16. Manual Public Key

Server File—

```text
~/.ssh/authorized_keys
```

---

# 17. SSH Permission

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

---

# 18. Ownership

```bash
chown -R "$USER":"$USER" ~/.ssh
```

---

# 19. `ssh-agent`

Private Key Cache করে।

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

---

# 20. Loaded Key

```bash
ssh-add -l
```

Remove—

```bash
ssh-add -D
```

---

# 21. Client Config

```text
~/.ssh/config
```

Example—

```sshconfig
Host web-prod
    HostName 192.168.1.50
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Connect—

```bash
ssh web-prod
```

---

# 22. Config Permission

```bash
chmod 600 ~/.ssh/config
```

---

# 23. Server Config

```text
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d/
```

---

# 24. Config Test

```bash
sudo sshd -t
```

Change Apply-এর আগে অবশ্যই Test।

---

# 25. Reload

```bash
sudo systemctl reload ssh
```

বা—

```bash
sudo systemctl reload sshd
```

---

# 26. Existing Session রাখুন

Remote SSH Config Change-এর সময় Existing Working Session বন্ধ করবেন না, যতক্ষণ New Session Test সফল না হয়।

---

# 27. Root Login

Recommended—

```text
PermitRootLogin no
```

বা Organization Policy অনুযায়ী Restricted।

---

# 28. Password Authentication Disable

Key Test সফল হওয়ার পর—

```text
PasswordAuthentication no
```

Lockout Risk আছে।

---

# 29. Public Key

```text
PubkeyAuthentication yes
```

---

# 30. Allowed Users

```text
AllowUsers admin deploy
```

---

# 31. Allowed Groups

```text
AllowGroups sshusers
```

---

# 32. Empty Password

```text
PermitEmptyPasswords no
```

---

# 33. Max Auth Tries

```text
MaxAuthTries 3
```

---

# 34. Idle Session

```text
ClientAliveInterval 300
ClientAliveCountMax 2
```

---

# 35. Custom Port

Port পরিবর্তন Security Control-এর বিকল্প নয়।

Firewall, SELinux ও Monitoring Update প্রয়োজন।

---

# 36. `scp`

Local থেকে Remote—

```bash
scp file.txt user@host:/remote/path/
```

Remote থেকে Local—

```bash
scp user@host:/remote/file.txt .
```

---

# 37. Recursive `scp`

```bash
scp -r directory user@host:/remote/path/
```

---

# 38. `sftp`

```bash
sftp user@host
```

Common Commands—

```text
ls
lls
cd
lcd
get
put
exit
```

---

# 39. `rsync` over SSH

```bash
rsync -avh -e ssh source/ user@host:/destination/
```

Progress—

```bash
rsync -avh --progress source/ user@host:/destination/
```

---

# 40. Trailing Slash

```bash
source/
```

Directory-এর Content Copy।

```bash
source
```

Directory নিজে Copy হতে পারে।

---

# 41. Dry Run

```bash
rsync -avhn source/ destination/
```

---

# 42. Delete Option Risk

```bash
rsync --delete
```

Destination-এর Extra File Delete করতে পারে।

Dry Run ছাড়া নয়।

---

# 43. Local Port Forward

```bash
ssh -L 8080:127.0.0.1:80 user@host
```

Local `8080` দিয়ে Remote-side Service Access।

---

# 44. Remote Port Forward

```bash
ssh -R 9000:127.0.0.1:3000 user@host
```

Security Policy ছাড়া ব্যবহার নয়।

---

# 45. Dynamic SOCKS

```bash
ssh -D 1080 user@host
```

Proxy Use Case।

---

# 46. Jump Host

```bash
ssh -J jumpuser@jump-host user@target-host
```

---

# 47. Agent Forwarding

```bash
ssh -A user@host
```

Compromised Host Agent ব্যবহার করতে পারে। Avoid unless needed.

---

# 48. Connection Multiplexing

Client Config—

```sshconfig
ControlMaster auto
ControlPath ~/.ssh/control-%C
ControlPersist 10m
```

Security ও Shared System বিবেচনা করুন।

---

# 49. Timeout

```bash
ssh -o ConnectTimeout=5 user@host
```

---

# 50. Host Key Fingerprint

Server—

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

---

# 51. Listening Port

```bash
sudo ss -ltnp | grep ssh
```

---

# 52. Authentication Log

```bash
journalctl -u ssh --since today
```

বা `/var/log/auth.log`, `/var/log/secure`।

---

# 53. Permission Denied

সম্ভাব্য—

- Wrong User
- Wrong Key
- Public Key নেই
- Permission ভুল
- Account Locked
- AllowUsers/Groups
- SELinux
- Password Disabled

---

# 54. Connection Refused

- sshd stopped
- Wrong Port
- Service not listening
- Firewall reject

---

# 55. Timeout

- Route
- Firewall Drop
- Security Group
- Host Down
- Wrong IP

---

# 56. Too Many Authentication Failures

Agent-এ অনেক Key থাকলে—

```bash
ssh -o IdentitiesOnly=yes -i key user@host
```

---

# 57. Host Key Error

Verify করার পর—

```bash
ssh-keygen -R hostname
```

Blindly নয়।

---

# 58. Security Best Practices

- Key Authentication
- Passphrase
- Root Login Disable
- Least Privilege
- AllowUsers/Groups
- Firewall Restriction
- MFA, যেখানে সম্ভব
- Log Monitoring
- Key Rotation
- Dormant Key Remove
- Existing Session রেখে Change

---

# 59. Practical Lab 01

```bash
ssh -V
```

---

# 60. Practical Lab 02

```bash
ssh-keygen -t ed25519 -C "linux-basic-lab"
```

Lab Key-এর আলাদা File Name দিন।

---

# 61. Practical Lab 03

```bash
ls -l ~/.ssh
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

নিজের Key Name অনুযায়ী।

---

# 62. Practical Lab 04

```bash
ssh -v user@server
```

Authorized Lab Server ব্যবহার করুন।

---

# 63. Practical Lab 05

```bash
scp test.txt user@server:/tmp/
```

---

# 64. Practical Lab 06

```bash
sftp user@server
```

---

# 65. Practical Lab 07

```bash
rsync -avhn source/ user@server:/tmp/source/
```

Dry Run।

---

# 66. Practical Lab 08

```bash
sudo sshd -t
```

Server-এ Read-only Syntax Test।

---

# 67. Practical Lab 09

```bash
sudo ss -ltnp | grep ':22'
```

---

# 68. Practical Lab 10

```bash
journalctl -u ssh --since "30 minutes ago" --no-pager
```

---

# 69. Practice Tasks

1. SSH Client ও Server ব্যাখ্যা করুন।
2. Host Key কেন Verify করবেন?
3. ED25519 Key তৈরি করুন।
4. Key Permission লিখুন।
5. Client Config তৈরি করুন।
6. `scp`, `sftp`, `rsync` তুলনা করুন।
7. Local Forward ব্যাখ্যা করুন।
8. SSH Login Failure Troubleshoot করুন।
9. Root Login Disable Workflow লিখুন।
10. SSH Hardening Checklist লিখুন।

---

# 70. Module Summary

- SSH Encrypted Remote Access দেয়
- Host Key Server Identity Verify করে
- Key Authentication Password-এর চেয়ে শক্তিশালী হতে পারে
- Private Key কখনও Share করা যাবে না
- `ssh-copy-id` Public Key Install করে
- `scp`, `sftp`, `rsync` Secure Transfer Tool
- `sshd -t` Config Syntax Test করে
- Existing Session রেখে New Login Test করা জরুরি
- Port Change একা Security নয়
- SSH Log নিয়মিত Review করা উচিত

---

# 71. Multiple Choice Questions

## MCQ 01
SSH Default Port?  
A. 22  B. 80  C. 443  D. 53  
**সঠিক উত্তর:** A. 22

## MCQ 02
Modern Key Type?  
A. ED25519  B. DES  C. MD5  D. Telnet  
**সঠিক উত্তর:** A. ED25519

## MCQ 03
Private Key Permission?  
A. 600  B. 777  C. 666  D. 755  
**সঠিক উত্তর:** A. 600

## MCQ 04
Public Key Server File?  
A. `authorized_keys`  B. `known_hosts`  C. `passwd`  D. `shadow`  
**সঠিক উত্তর:** A. `authorized_keys`

## MCQ 05
SSH Config Test?  
A. `sshd -t`  B. `ssh -f`  C. `systemctl test ssh`  D. `ping ssh`  
**সঠিক উত্তর:** A. `sshd -t`

## MCQ 06
Secure File Copy?  
A. `scp`  B. `cpnet`  C. `ftpplain`  D. `telnetcopy`  
**সঠিক উত্তর:** A. `scp`

## MCQ 07
Rsync Preview?  
A. `--dry-run`  B. `--force`  C. `--delete`  D. `--root`  
**সঠিক উত্তর:** A. `--dry-run`

## MCQ 08
Host Key Warning হলে?  
A. Verify  B. Ignore  C. Disable encryption  D. Delete logs  
**সঠিক উত্তর:** A. Verify

## MCQ 09
Password Disable করার আগে?  
A. Key Login Test  B. Service Stop  C. Firewall Delete  D. Root Delete  
**সঠিক উত্তর:** A. Key Login Test

## MCQ 10
Agent Forwarding Risk?  
A. Remote Host Agent ব্যবহার করতে পারে  B. Disk Full  C. DNS বন্ধ  D. RAM কম  
**সঠিক উত্তর:** A. Remote Host Agent ব্যবহার করতে পারে

---

# 72. Interview Questions and Answers

## 1. SSH কী?
Encrypted Remote Login, Command Execution ও Tunneling Protocol।

## 2. Host Key ও User Key-এর পার্থক্য কী?
Host Key Server Identity; User Key Client/User Authentication।

## 3. Key Authentication কীভাবে কাজ করে?
Server Public Key রাখে; Client Private Key দিয়ে Challenge Sign করে।

## 4. `known_hosts` কী?
পূর্বে দেখা Server Host Key Record।

## 5. `ssh-agent` কী?
Private Key Decryption Session Cache করে।

## 6. `scp`, `sftp`, `rsync` পার্থক্য?
SCP simple copy, SFTP interactive transfer, rsync efficient synchronization।

## 7. `sshd -t` কেন?
Configuration Syntax Validate করে।

## 8. SSH Hardening-এর মূল ধাপ?
Key auth, root login disable, allow-list, firewall, logs, key rotation।

## 9. Connection Refused ও Timeout?
Refused মানে দ্রুত reject; Timeout মানে path/response নেই।

## 10. SSH Change-এ Lockout কীভাবে এড়াবেন?
Existing session রাখব, config test, reload, new session test, console access রাখব।

---

# ✅ Module Completion Checklist

- [ ] SSH Login করতে পারি
- [ ] Key Pair তৈরি করতে পারি
- [ ] Permission বুঝি
- [ ] Client Config ব্যবহার করতে পারি
- [ ] `scp`, `sftp`, `rsync` ব্যবহার করতে পারি
- [ ] Port Forwarding-এর Basic বুঝি
- [ ] Server Config Test করতে পারি
- [ ] SSH Error Troubleshoot করতে পারি
- [ ] Hardening Safety বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 21: Task Scheduling

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../19_module/19_module.md) | [Next Module ⏩](../21_module/21_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../19_module/19_module.md) | [Next Module ⏩](../21_module/21_module.md)

</div>
