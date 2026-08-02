# Module 26: Linux Firewall and Network Security

<div align="center">

## 🔥 Linux Firewall and Network Security

### UFW, firewalld, nftables, Port Control, Service Exposure, Rule Verification ও Safe Firewall Change

**Course:** Linux Basic  
**Module:** 26  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Server-এ Firewall Network Traffic Allow বা Deny করে। ভুল Firewall Rule Server-কে Internet-এর সামনে উন্মুক্ত করতে পারে, আবার ভুল Change Remote Access সম্পূর্ণ বন্ধও করতে পারে।

এই মডিউলে আমরা শিখব—

- Host-based Firewall কী
- Inbound ও Outbound Traffic
- Port ও Protocol
- Stateful Firewall
- UFW
- firewalld
- nftables
- Rule Priority ও Default Policy
- SSH Lockout Prevention
- Rule Verification
- Logging
- Common Firewall Troubleshooting
- Safe Production Firewall Change

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- Linux Firewall-এর ভূমিকা বুঝতে পারবেন
- Listening Port ও Allowed Port আলাদা করতে পারবেন
- UFW দিয়ে Basic Rule Manage করতে পারবেন
- firewalld Zone ও Service বুঝতে পারবেন
- nftables Ruleset দেখতে পারবেন
- Safe Firewall Change Workflow অনুসরণ করতে পারবেন
- Common Firewall Error Troubleshoot করতে পারবেন

---

# 1. Firewall কী?

Firewall Network Traffic নির্দিষ্ট Rule অনুযায়ী Allow, Reject বা Drop করে।

Firewall Control করতে পারে—

- Source IP
- Destination IP
- Source Port
- Destination Port
- Protocol
- Interface
- Connection State

---

# 2. Host Firewall

Server-এর নিজের Operating System-এ চলা Firewall।

উদাহরণ—

- UFW
- firewalld
- nftables
- iptables

---

# 3. Network Firewall বনাম Host Firewall

| বিষয় | Network Firewall | Host Firewall |
|---|---|---|
| অবস্থান | Network Edge/Segment | Server নিজে |
| Scope | বহু Device | এক Host |
| Control | Centralized | Host-specific |
| Example | Hardware/Virtual Firewall | UFW, firewalld |

Defense in Depth-এর জন্য দুটোই ব্যবহার করা যায়।

---

# 4. Inbound Traffic

বাইরের Source থেকে Server-এর দিকে আসা Traffic।

উদাহরণ—

```text
Client → Server:22
Client → Server:443
```

---

# 5. Outbound Traffic

Server থেকে বাইরের Destination-এর দিকে যাওয়া Traffic।

উদাহরণ—

```text
Server → DNS:53
Server → Repository:443
```

---

# 6. Allow, Reject ও Drop

## Allow

Traffic Permit।

## Reject

Traffic Block করে Response দেয়।

## Drop

Traffic silently Discard করে।

---

# 7. Stateful Firewall

Connection State Track করে।

Common State—

- NEW
- ESTABLISHED
- RELATED
- INVALID

Established Connection-এর Return Traffic আলাদা Rule ছাড়াই Allow হতে পারে।

---

# 8. Firewall-এর আগে Listening Port Check

```bash
sudo ss -tulpn
```

Firewall Port খুললেও Service Listening না করলে Connection হবে না।

---

# 9. UFW কী?

UFW-এর পূর্ণরূপ—

> Uncomplicated Firewall

Ubuntu/Debian Family-তে সহজ Firewall Interface।

---

# 10. UFW Status

```bash
sudo ufw status
```

Detailed—

```bash
sudo ufw status verbose
```

Numbered—

```bash
sudo ufw status numbered
```

---

# 11. UFW Enable করার আগে

Remote SSH Server-এ আগে SSH Allow করুন—

```bash
sudo ufw allow OpenSSH
```

তারপর—

```bash
sudo ufw enable
```

Existing Session রেখে New Session Test করুন।

---

# 12. Default Policy

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Business Need অনুযায়ী Outbound-ও Restrict করা যায়।

---

# 13. Port Allow

```bash
sudo ufw allow 22/tcp
```

HTTPS—

```bash
sudo ufw allow 443/tcp
```

---

# 14. Service Name Allow

```bash
sudo ufw allow OpenSSH
```

Available Profile—

```bash
sudo ufw app list
```

---

# 15. Source IP Allow

```bash
sudo ufw allow from 192.168.1.50
```

Specific Port—

```bash
sudo ufw allow from 192.168.1.50 to any port 22 proto tcp
```

---

# 16. Subnet Allow

```bash
sudo ufw allow from 10.10.0.0/16 to any port 443 proto tcp
```

---

# 17. Deny Rule

```bash
sudo ufw deny 23/tcp
```

---

# 18. Reject Rule

```bash
sudo ufw reject 23/tcp
```

---

# 19. Rule Delete

Rule Syntax দিয়ে—

```bash
sudo ufw delete allow 443/tcp
```

Number দিয়ে—

```bash
sudo ufw status numbered
sudo ufw delete 3
```

Rule Number Delete-এর পর পরিবর্তিত হতে পারে।

---

# 20. Insert Rule

```bash
sudo ufw insert 1 allow from 192.168.1.50 to any port 22 proto tcp
```

Rule Order গুরুত্বপূর্ণ হতে পারে।

---

# 21. UFW Logging

```bash
sudo ufw logging on
```

Level—

```bash
sudo ufw logging medium
```

Log Volume বাড়তে পারে।

---

# 22. UFW Log

Environment অনুযায়ী—

```text
/var/log/ufw.log
journalctl
kernel log
```

Search—

```bash
journalctl -k | grep -i UFW
```

---

# 23. UFW Disable

```bash
sudo ufw disable
```

Production-এ Troubleshooting-এর জন্য পুরো Firewall Disable না করে Specific Rule Check করা ভালো।

---

# 24. UFW Reset

```bash
sudo ufw reset
```

সব Rule মুছে Default State-এ ফিরতে পারে।

> Production-এ Backup ছাড়া নয়।

---

# 25. firewalld কী?

RHEL, Fedora, Rocky Linux ও AlmaLinux-এ ব্যবহৃত Dynamic Firewall Manager।

---

# 26. firewalld Status

```bash
sudo systemctl status firewalld
```

```bash
sudo firewall-cmd --state
```

---

# 27. Zone কী?

Zone Network Trust Level বোঝায়।

Common Zone—

- public
- home
- work
- internal
- trusted
- dmz
- block
- drop

---

# 28. Active Zone

```bash
sudo firewall-cmd --get-active-zones
```

---

# 29. Default Zone

```bash
sudo firewall-cmd --get-default-zone
```

---

# 30. Zone Detail

```bash
sudo firewall-cmd --zone=public --list-all
```

---

# 31. Temporary Rule

```bash
sudo firewall-cmd --zone=public --add-service=https
```

Reload/Reboot-এর পর হারাতে পারে।

---

# 32. Permanent Rule

```bash
sudo firewall-cmd --zone=public --add-service=https --permanent
sudo firewall-cmd --reload
```

---

# 33. Port Allow

```bash
sudo firewall-cmd --zone=public --add-port=8443/tcp --permanent
sudo firewall-cmd --reload
```

---

# 34. Service Remove

```bash
sudo firewall-cmd --zone=public --remove-service=https --permanent
sudo firewall-cmd --reload
```

---

# 35. Port Remove

```bash
sudo firewall-cmd --zone=public --remove-port=8443/tcp --permanent
sudo firewall-cmd --reload
```

---

# 36. Available Services

```bash
sudo firewall-cmd --get-services
```

---

# 37. Interface Zone

```bash
sudo firewall-cmd --get-zone-of-interface=eth0
```

---

# 38. Change Interface Zone

```bash
sudo firewall-cmd --zone=internal --change-interface=eth0 --permanent
```

Remote Server-এ বড় Risk।

---

# 39. Rich Rule

```bash
sudo firewall-cmd --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.1.50" port port="22" protocol="tcp" accept' \
  --permanent
```

---

# 40. Runtime বনাম Permanent

Runtime Rule বর্তমানে Active।

Permanent Rule Reload/Boot-এর পর Apply।

দুটো Synchronize করতে—

```bash
sudo firewall-cmd --runtime-to-permanent
```

Review ছাড়া নয়।

---

# 41. nftables কী?

Modern Linux Packet Filtering Framework।

iptables-এর Successor হিসেবে ব্যবহৃত।

---

# 42. nftables Ruleset

```bash
sudo nft list ruleset
```

---

# 43. Table

nftables-এর Top-level Container।

উদাহরণ—

```text
table inet filter
```

---

# 44. Chain

Traffic Processing Hook।

Common Hook—

- input
- output
- forward
- prerouting
- postrouting

---

# 45. Basic Ruleset Example

```nft
table inet filter {
    chain input {
        type filter hook input priority 0;
        policy drop;

        iif "lo" accept
        ct state established,related accept
        tcp dport 22 accept
    }
}
```

---

# 46. Loopback Allow

Local Application Communication-এর জন্য Loopback সাধারণত Allow করা হয়।

---

# 47. Established Traffic Allow

```nft
ct state established,related accept
```

Return Traffic Allow করে।

---

# 48. Default Drop

Unmatched Inbound Traffic Drop।

Rule Apply করার আগে Required Service Allow করতে হবে।

---

# 49. nft Syntax Check

Config File থাকলে—

```bash
sudo nft -c -f /etc/nftables.conf
```

`-c` Check Mode।

---

# 50. Apply Config

```bash
sudo nft -f /etc/nftables.conf
```

Remote Lockout Risk আছে।

---

# 51. Ruleset Backup

```bash
sudo nft list ruleset > "nft-rules-$(date +%Y%m%d-%H%M%S).conf"
```

---

# 52. iptables পরিচিতি

Legacy/Compatibility Tool।

```bash
sudo iptables -L -n -v
```

কিছু System-এ nftables Backend ব্যবহার করে।

---

# 53. Firewall Rule বনাম Listening Service

চারটি সম্ভাবনা—

| Service Listening | Firewall Allow | Result |
|---|---|---|
| Yes | Yes | Connection সম্ভব |
| Yes | No | Block |
| No | Yes | Refused/No Service |
| No | No | Block/No Service |

---

# 54. External Verification

অন্য Authorized Host থেকে—

```bash
nc -vz server-ip 443
```

বা—

```bash
curl -I https://server
```

---

# 55. Local Verification

```bash
curl -I http://127.0.0.1:PORT
sudo ss -ltnp
```

---

# 56. Rule Verification Workflow

1. Service Listening
2. Local Application Test
3. Firewall Rule
4. Route
5. External Port Test
6. Application Response
7. Log Review

---

# 57. SSH Lockout Prevention

- Existing SSH Session রাখুন
- SSH Rule আগে Allow
- Console Access
- Config Backup
- New Session Test
- Rollback Command Ready
- Maintenance Window

---

# 58. Firewall Change Documentation

Record করুন—

- Source
- Destination
- Port
- Protocol
- Direction
- Reason
- Owner
- Expiry
- Approval
- Validation

---

# 59. Temporary Rule Expiry

Temporary Access-এর Expiry Date ও Removal Task থাকা উচিত।

---

# 60. Broad Rule Risk

ঝুঁকিপূর্ণ—

```text
Allow from anywhere to all ports
```

Least Privilege Rule ব্যবহার করুন।

---

# 61. Management Port Restriction

SSH/RDP/Database Port শুধু Trusted Source থেকে Allow করা ভালো।

---

# 62. Database Exposure

MySQL/PostgreSQL Internet-এ Direct Expose না করে Private Network, VPN বা Bastion ব্যবহার করা ভালো।

---

# 63. Firewall Logging Limitation

সব Packet Log করলে—

- Disk Full
- CPU Load
- Log Noise

হতে পারে।

Rate Limit ও Relevant Rule Logging ব্যবহার করুন।

---

# 64. Common Error: Rule আছে, Connection নেই

- Service Listening নয়
- Wrong Interface
- Wrong Zone
- Upstream Firewall
- Cloud Security Group
- Route
- Application Bind Address

---

# 65. Common Error: Localhost কাজ করে, Remote নয়

- Service শুধু `127.0.0.1`-এ Bind
- Host Firewall
- Network Firewall
- Route/NAT

---

# 66. Common Error: firewalld Rule Apply হয়নি

Permanent Rule-এর পর Reload হয়নি বা Wrong Zone।

---

# 67. Common Error: UFW Inactive

Rule Configured থাকলেও UFW Enable নয়।

```bash
sudo ufw status verbose
```

---

# 68. Common Error: nftables Rule হারিয়েছে

Persistent Service/Config Enable ছিল না।

---

# 69. Cloud Firewall

Cloud Security Group/NACL Host Firewall-এর বাইরে আরেক Layer।

দুই জায়গাই Check করতে হয়।

---

# 70. Containers

Docker/Kubernetes Firewall Rule Automatically পরিবর্তন করতে পারে।

Manual Rule Design-এর আগে Container Networking বুঝুন।

---

# 71. NAT পরিচিতি

Private Address ও Public Address Translate করে।

Common Chain—

- prerouting
- postrouting

Advanced Topic।

---

# 72. Port Forwarding

এক Port-এর Traffic অন্য Destination-এ পাঠানো।

Security Review ছাড়া নয়।

---

# 73. Security Best Practices

- Default Deny Inbound
- Required Port only
- Source Restriction
- Management Port Protect
- Rule Expiry
- Rule Logging
- Regular Review
- Change Backup
- External Verification
- Defense in Depth

---

# 74. Practical Lab 01: Listening Port

```bash
sudo ss -tulpn
```

---

# 75. Practical Lab 02: UFW Status

```bash
sudo ufw status verbose
sudo ufw status numbered
```

UFW না থাকলে Skip।

---

# 76. Practical Lab 03: firewalld Status

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
```

firewalld না থাকলে Skip।

---

# 77. Practical Lab 04: nftables View

```bash
sudo nft list ruleset
```

---

# 78. Practical Lab 05: Local Port Test

```bash
curl -I http://127.0.0.1:80
sudo ss -ltnp | grep ':80'
```

Service থাকলে।

---

# 79. Practical Lab 06: UFW Lab Rule

শুধু Lab Environment—

```bash
sudo ufw allow from 192.168.1.0/24 to any port 8080 proto tcp
sudo ufw status numbered
```

---

# 80. Practical Lab 07: firewalld Temporary Rule

Lab Environment—

```bash
sudo firewall-cmd --zone=public --add-port=8080/tcp
sudo firewall-cmd --zone=public --list-ports
```

---

# 81. Practical Lab 08: Ruleset Backup

```bash
sudo nft list ruleset > "$HOME/nft-rules-backup.conf"
```

---

# 82. Practical Lab 09: External Test

Authorized দ্বিতীয় Host থেকে—

```bash
nc -vz server-ip 22
```

---

# 83. Practical Lab 10: Firewall Report

লিখুন—

- Active Tool
- Default Policy
- Allowed Port
- Source Restriction
- Listening Service
- Logging
- Findings

---

# 84. Practice Tasks

1. Host ও Network Firewall তুলনা করুন।
2. Allow, Reject ও Drop ব্যাখ্যা করুন।
3. UFW Status দেখুন।
4. Source-restricted SSH Rule লিখুন।
5. firewalld Zone দেখুন।
6. Runtime ও Permanent Rule তুলনা করুন।
7. nftables Table/Chain ব্যাখ্যা করুন।
8. Listening ও Allowed Port তুলনা করুন।
9. SSH Lockout Prevention Checklist লিখুন।
10. Firewall Rule Review Report তৈরি করুন।

---

# 85. Module Summary

- Firewall Traffic Rule অনুযায়ী Control করে
- Listening Service ও Firewall Allow দুটোই প্রয়োজন
- UFW সহজ Host Firewall Interface
- firewalld Zone-based Dynamic Firewall
- nftables Modern Packet Filtering Framework
- Default Deny Inbound ভালো Baseline
- Management Port Source-restricted হওয়া উচিত
- Remote Change-এর আগে Existing Session ও Console জরুরি
- Rule Apply-এর পর Local ও External Verification করতে হয়
- Broad Allow Rule Security Risk

---

# 86. Multiple Choice Questions

## MCQ 01

Firewall-এর প্রধান কাজ কী?

A. Traffic Control  
B. File Compression  
C. User Creation  
D. Disk Format  

**সঠিক উত্তর:** A. Traffic Control

---

## MCQ 02

UFW Status Command কোনটি?

A. `ufw status`  
B. `ufw showdisk`  
C. `firewall status ufw`  
D. `nft status ufw`  

**সঠিক উত্তর:** A. `ufw status`

---

## MCQ 03

firewalld Active Zone দেখার Command?

A. `firewall-cmd --get-active-zones`  
B. `firewall-cmd --show-ip`  
C. `systemctl zone`  
D. `nft zone`  

**সঠিক উত্তর:** A. `firewall-cmd --get-active-zones`

---

## MCQ 04

nftables Ruleset দেখার Command?

A. `nft list ruleset`  
B. `nft show firewall`  
C. `iptables nft`  
D. `firewall list nft`  

**সঠিক উত্তর:** A. `nft list ruleset`

---

## MCQ 05

SSH Default Port কোনটি?

A. 22  
B. 53  
C. 80  
D. 443  

**সঠিক উত্তর:** A. 22

---

## MCQ 06

Disable ও Mask-এর মধ্যে কোনটি Service Start পুরো Block করে?

A. Mask  
B. Disable  
C. Stop  
D. Reload  

**সঠিক উত্তর:** A. Mask

---

## MCQ 07

Default Deny-এর আগে কী জরুরি?

A. Required Management Port Allow  
B. সব Log Delete  
C. Interface Down  
D. Root Delete  

**সঠিক উত্তর:** A. Required Management Port Allow

---

## MCQ 08

Localhost কাজ করে কিন্তু Remote কাজ করে না—সম্ভাব্য কারণ?

A. Bind Address বা Firewall  
B. File Permission only  
C. CPU Model  
D. Shell History  

**সঠিক উত্তর:** A. Bind Address বা Firewall

---

## MCQ 09

firewalld Permanent Rule Apply-এর পর কী প্রয়োজন?

A. Reload  
B. Reboot সবসময়  
C. User Delete  
D. Disk Format  

**সঠিক উত্তর:** A. Reload

---

## MCQ 10

Remote Firewall Change-এর আগে কী জরুরি?

A. Existing Session ও Rollback  
B. SSH বন্ধ  
C. Log Delete  
D. Password Share  

**সঠিক উত্তর:** A. Existing Session ও Rollback

---

# 87. Interview Questions and Answers

## 1. Firewall কী?

Firewall Source, Destination, Port, Protocol ও State অনুযায়ী Network Traffic Allow বা Block করে।

## 2. Host ও Network Firewall-এর পার্থক্য কী?

Host Firewall এক Server Protect করে; Network Firewall একাধিক Host বা Segment Control করে।

## 3. Stateful Firewall কী?

Connection State Track করে এবং Established/Related Return Traffic চিনতে পারে।

## 4. UFW কী?

Ubuntu/Debian Family-র সহজ Firewall Management Interface।

## 5. firewalld Zone কী?

Network Interface বা Source-এর Trust Level অনুযায়ী Rule Group।

## 6. Runtime ও Permanent Rule-এর পার্থক্য কী?

Runtime এখন Active; Permanent Reload ও Boot-এর পর থাকে।

## 7. nftables কী?

Modern Linux Packet Filtering Framework, Table, Chain ও Rule ব্যবহার করে।

## 8. Port Allow করা হলেও Connection কেন Fail করতে পারে?

Service Listening নয়, Wrong Bind, Route, Upstream Firewall বা Application Error হতে পারে।

## 9. SSH Lockout কীভাবে এড়াবেন?

SSH Rule আগে Allow, Existing Session, Console, Backup, New Session Test ও Rollback রাখব।

## 10. Firewall Rule Review-এ কী দেখবেন?

Business Need, Source, Destination, Port, Protocol, Direction, Expiry, Logging ও Verification।

---

# ✅ Module Completion Checklist

- [ ] Firewall Basic বুঝি
- [ ] Listening Port দেখতে পারি
- [ ] UFW Status ও Rule বুঝি
- [ ] firewalld Zone বুঝি
- [ ] nftables Ruleset দেখতে পারি
- [ ] Source-restricted Rule বুঝি
- [ ] Default Policy বুঝি
- [ ] Firewall Error Troubleshoot করতে পারি
- [ ] SSH Lockout Prevention জানি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 27: Linux Boot Process, GRUB and Recovery

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../25_module/25_module.md) | [Next Module ⏩](../27_module/27_module.md)

</div>
