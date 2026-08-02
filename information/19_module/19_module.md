# Module 19: Linux Networking Basics

<div align="center">

## 🌐 Linux Networking Basics

### IP Address, Interface, Routing, DNS, Port, `ip`, `ping`, `ss`, `curl`, `dig` ও Network Troubleshooting

**Course:** Linux Basic  
**Module:** 19  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Linux Server, Cloud, DevOps, SOC ও Cybersecurity-এর প্রায় সব কাজ Network-এর ওপর নির্ভরশীল। Server-এর IP, Gateway, DNS, Port এবং Connection বুঝতে না পারলে Service Troubleshooting করা কঠিন হয়।

এই মডিউলে আমরা শিখব—

- Network Interface
- IPv4 ও IPv6
- Private ও Public IP
- Subnet Mask ও CIDR
- Default Gateway
- DNS
- MAC Address
- TCP ও UDP
- Port
- `ip`, `ping`, `ss`, `curl`, `wget`
- `dig`, `nslookup`, `traceroute`
- NetworkManager ও `nmcli`
- Safe Network Troubleshooting

---

# 🎯 Learning Objectives

এই মডিউল শেষে আপনি—

- IP, Subnet, Gateway ও DNS বুঝতে পারবেন
- Linux Network Interface শনাক্ত করতে পারবেন
- Routing Table দেখতে পারবেন
- Listening Port ও Connection পরীক্ষা করতে পারবেন
- DNS Resolution Test করতে পারবেন
- Layer-by-layer Network Troubleshooting করতে পারবেন

---

# 1. Network কী?

দুই বা একাধিক Device Data আদান-প্রদান করলে একটি Network তৈরি হয়।

Linux System Network-এর মাধ্যমে—

- SSH Login
- Web Service
- Database Connection
- Package Download
- Log Forwarding
- Monitoring
- API Communication

করে।

---

# 2. Network Interface

Network Interface হলো System-এর Network Connection Point।

উদাহরণ—

```text
eth0
ens33
enp0s3
wlan0
lo
```

সব Interface দেখুন—

```bash
ip link show
```

---

# 3. Loopback Interface

```text
lo
```

Local System নিজেকে Access করতে ব্যবহার করে।

Common Address—

```text
127.0.0.1
::1
```

---

# 4. IP Address

Network-এ Device শনাক্ত করার Logical Address।

IPv4 Example—

```text
192.168.1.10
```

IPv6 Example—

```text
2001:db8::10
```

---

# 5. IP Address দেখুন

```bash
ip address show
```

Short—

```bash
ip addr
```

IPv4 only—

```bash
ip -4 addr
```

---

# 6. Private IPv4 Range

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` |
| 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` |

Private IP Internet-এ সরাসরি Route হয় না।

---

# 7. Public IP

Internet-এ Routable IP।

NAT Gateway বা Router-এর Public IP থাকতে পারে।

External Service দিয়ে Public IP দেখা যায়, তবে Sensitive Environment-এ External Query Policy মেনে চলুন।

---

# 8. Subnet Mask ও CIDR

CIDR Prefix Network Portion বোঝায়।

উদাহরণ—

```text
192.168.1.10/24
```

`/24` সাধারণত Mask—

```text
255.255.255.0
```

---

# 9. Default Gateway

Local Network-এর বাইরে Traffic পাঠানোর Router।

দেখুন—

```bash
ip route
```

উদাহরণ—

```text
default via 192.168.1.1 dev eth0
```

---

# 10. Routing Table

```bash
ip route show
```

নির্দিষ্ট Destination Route—

```bash
ip route get 8.8.8.8
```

---

# 11. MAC Address

Network Interface-এর Layer 2 Address।

```bash
ip link show
```

উদাহরণ—

```text
link/ether 00:11:22:33:44:55
```

---

# 12. Hostname

```bash
hostname
hostnamectl
```

FQDN—

```bash
hostname -f
```

Configuration ও DNS অনুযায়ী Result ভিন্ন হতে পারে।

---

# 13. `/etc/hosts`

Local Hostname Mapping।

```bash
cat /etc/hosts
```

উদাহরণ—

```text
127.0.0.1 localhost
192.168.1.20 app-server
```

---

# 14. DNS কী?

Domain Name-কে IP Address-এ Resolve করে।

উদাহরণ—

```text
example.com → IP address
```

---

# 15. DNS Configuration

```bash
cat /etc/resolv.conf
```

systemd-resolved Environment—

```bash
resolvectl status
```

---

# 16. DNS Query

```bash
dig example.com
```

Short Answer—

```bash
dig +short example.com
```

---

# 17. `nslookup`

```bash
nslookup example.com
```

---

# 18. Name Resolution Order

```bash
grep '^hosts:' /etc/nsswitch.conf
```

সাধারণত Local File ও DNS-এর Order দেখায়।

---

# 19. TCP ও UDP

## TCP

Connection-oriented, Reliable।

উদাহরণ—

- SSH
- HTTP/HTTPS
- Database

## UDP

Connectionless, Low overhead।

উদাহরণ—

- DNS
- NTP
- Streaming-এর কিছু Protocol

---

# 20. Port

একই IP-তে Application/Service শনাক্ত করার Number।

Common Port—

| Service | Port |
|---|---:|
| SSH | 22/TCP |
| DNS | 53/TCP/UDP |
| HTTP | 80/TCP |
| HTTPS | 443/TCP |
| MySQL | 3306/TCP |
| PostgreSQL | 5432/TCP |

---

# 21. Listening Port

```bash
ss -ltn
```

Processসহ—

```bash
sudo ss -ltnp
```

UDP—

```bash
sudo ss -lunp
```

সব—

```bash
sudo ss -tulpn
```

---

# 22. Active Connection

```bash
ss -tn
```

Summary—

```bash
ss -s
```

---

# 23. `ping`

ICMP Echo দিয়ে Reachability ও Latency Test।

```bash
ping -c 4 8.8.8.8
```

Domain—

```bash
ping -c 4 example.com
```

---

# 24. Ping Failure মানেই Host Down নয়

Firewall ICMP Block করতে পারে।

তাই—

- Port Test
- DNS Test
- Route Test
- Application Test

করুন।

---

# 25. Gateway Test

```bash
ping -c 4 192.168.1.1
```

নিজের Gateway `ip route` থেকে নিন।

---

# 26. `traceroute`

Path-এর Hop দেখায়।

```bash
traceroute example.com
```

Tool Install প্রয়োজন হতে পারে।

---

# 27. `tracepath`

```bash
tracepath example.com
```

অনেক Linux-এ Non-root ব্যবহার করা যায়।

---

# 28. `curl`

HTTP/API Test—

```bash
curl https://example.com
```

Header only—

```bash
curl -I https://example.com
```

Verbose—

```bash
curl -v https://example.com
```

---

# 29. HTTP Status

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com
```

---

# 30. Timeout

```bash
curl --connect-timeout 5 --max-time 15 https://example.com
```

---

# 31. `wget`

File Download—

```bash
wget https://example.com/file.zip
```

Output Name—

```bash
wget -O file.zip URL
```

---

# 32. TCP Port Test

Netcat থাকলে—

```bash
nc -vz server-ip 443
```

Timeout—

```bash
nc -vz -w 5 server-ip 443
```

---

# 33. Bash TCP Test

Bash Environment-এ—

```bash
timeout 5 bash -c '</dev/tcp/server-ip/443'
```

সব Shell-এ Support নাও থাকতে পারে।

---

# 34. `ip neigh`

ARP/Neighbor Table—

```bash
ip neigh show
```

---

# 35. Interface Statistics

```bash
ip -s link
```

Dropped Packet ও Error দেখায়।

---

# 36. Interface Up/Down

```bash
sudo ip link set dev eth0 up
sudo ip link set dev eth0 down
```

Remote Server-এ Interface Down করলে Connection হারাবেন।

---

# 37. Temporary IP Add

```bash
sudo ip addr add 192.168.1.50/24 dev eth0
```

Reboot-এর পর থাকবে না।

---

# 38. Temporary Route Add

```bash
sudo ip route add 10.10.0.0/16 via 192.168.1.1
```

Network Design না বুঝে Production-এ নয়।

---

# 39. NetworkManager

Status—

```bash
systemctl status NetworkManager
```

---

# 40. `nmcli`

Device—

```bash
nmcli device status
```

Connection—

```bash
nmcli connection show
```

---

# 41. Connection Detail

```bash
nmcli connection show "connection-name"
```

---

# 42. DNS Test Workflow

```text
Check /etc/hosts
      ↓
Check resolv.conf/resolvectl
      ↓
dig domain
      ↓
dig @dns-server domain
      ↓
Check firewall/network
```

---

# 43. Layer-by-layer Troubleshooting

1. Interface Up?
2. IP আছে?
3. Local Route?
4. Gateway reachable?
5. Remote IP reachable?
6. DNS Resolve?
7. Port Listening?
8. Firewall?
9. Application Responding?

---

# 44. Interface Check

```bash
ip link
ip addr
```

---

# 45. Route Check

```bash
ip route
ip route get destination-ip
```

---

# 46. DNS বনাম Network আলাদা করুন

IP Test—

```bash
ping -c 2 8.8.8.8
```

DNS Test—

```bash
dig example.com
```

IP কাজ করে, Domain না করলে DNS সমস্যা হতে পারে।

---

# 47. Local Service Test

```bash
curl -I http://127.0.0.1:8080
```

---

# 48. Listening Check

```bash
sudo ss -ltnp | grep ':8080'
```

---

# 49. Firewall Check

Tool অনুযায়ী—

```bash
sudo ufw status
sudo firewall-cmd --list-all
sudo nft list ruleset
```

Firewall Module পরে বিস্তারিত।

---

# 50. Packet Capture পরিচিতি

```bash
sudo tcpdump -i any -nn port 53
```

Authorized Troubleshooting-এ ব্যবহার করুন। Sensitive Data Capture হতে পারে।

---

# 51. Connection Refused

অর্থ সাধারণত—

- Host reachable
- Port-এ Service Listening নেই
- Firewall Reject করছে

---

# 52. Connection Timeout

সম্ভাব্য—

- Route
- Firewall Drop
- Host Down
- Network ACL
- Service response delay

---

# 53. No Route to Host

- Route Missing
- Gateway Problem
- Firewall Reject
- Interface Down

---

# 54. Temporary Failure in Name Resolution

DNS Configuration বা DNS Reachability সমস্যা।

---

# 55. Duplicate IP

Symptoms—

- Intermittent Connection
- ARP Change
- Wrong Host Response

Check—

```bash
ip neigh
arping -D -I eth0 IP
```

Authorized Network-এ ব্যবহার করুন।

---

# 56. MTU

```bash
ip link show
```

MTU mismatch VPN/Network সমস্যা করতে পারে।

---

# 57. Network Configuration Backup

Change-এর আগে—

```bash
sudo cp -a /etc/netplan "/etc/netplan.backup-$(date +%Y%m%d-%H%M%S)" 2>/dev/null
```

Distribution অনুযায়ী Location ভিন্ন।

---

# 58. Production Safety

Remote Server-এ Network Change-এর আগে—

- Console Access
- Rollback
- Existing Session
- Maintenance Window
- Config Validation
- Secondary Contact

নিশ্চিত করুন।

---

# 59. Practical Lab 01

```bash
ip link
ip -4 addr
ip route
```

---

# 60. Practical Lab 02

```bash
hostname
hostnamectl
cat /etc/hosts
```

---

# 61. Practical Lab 03

```bash
ping -c 4 127.0.0.1
ping -c 4 "$(ip route | awk '/default/ {print $3; exit}')"
```

---

# 62. Practical Lab 04

```bash
dig +short example.com
nslookup example.com
```

---

# 63. Practical Lab 05

```bash
curl -I https://example.com
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com
```

---

# 64. Practical Lab 06

```bash
sudo ss -tulpn
ss -s
```

---

# 65. Practical Lab 07

```bash
ip neigh
ip -s link
```

---

# 66. Practical Lab 08

```bash
nmcli device status
nmcli connection show
```

NetworkManager না থাকলে Skip করুন।

---

# 67. Practical Lab 09

```bash
ip route get 8.8.8.8
tracepath example.com
```

---

# 68. Practical Lab 10

একটি Network Report তৈরি করুন—

```bash
{
  date
  hostname
  ip -4 addr
  ip route
  cat /etc/resolv.conf
  ss -s
} > network-report.txt 2>&1
```

---

# 69. Practice Tasks

1. Private IP Range লিখুন।
2. CIDR `/24` ব্যাখ্যা করুন।
3. Default Gateway দেখুন।
4. DNS Server শনাক্ত করুন।
5. Listening Port দেখুন।
6. HTTP Status Test করুন।
7. IP ও DNS Problem আলাদা করুন।
8. Route Path দেখুন।
9. Interface Error Counter দেখুন।
10. Network Troubleshooting Checklist লিখুন।

---

# 70. Module Summary

- Network Interface `ip link` দিয়ে দেখা যায়
- IP `ip addr`, Route `ip route`
- DNS Domain Resolve করে
- TCP Reliable, UDP Connectionless
- Port Application Service শনাক্ত করে
- `ss` Listening Port ও Connection দেখায়
- `ping` একমাত্র Availability Test নয়
- `curl` Application Layer Test করে
- `dig` DNS Test করে
- Remote Network Change-এর আগে Console ও Rollback জরুরি

---

# 71. Multiple Choice Questions

## MCQ 01
IP Address দেখার Command?  
A. `ip addr`  B. `df -h`  C. `ps aux`  D. `lsblk`  
**সঠিক উত্তর:** A. `ip addr`

## MCQ 02
Default Route?  
A. `ip route`  B. `ip file`  C. `routefile`  D. `dns route`  
**সঠিক উত্তর:** A. `ip route`

## MCQ 03
DNS Query Tool?  
A. `dig`  B. `du`  C. `top`  D. `mount`  
**সঠিক উত্তর:** A. `dig`

## MCQ 04
Listening Port?  
A. `ss -ltn`  B. `ls -port`  C. `ps -port`  D. `df -port`  
**সঠিক উত্তর:** A. `ss -ltn`

## MCQ 05
HTTPS Port?  
A. 443  B. 22  C. 53  D. 3306  
**সঠিক উত্তর:** A. 443

## MCQ 06
Loopback IPv4?  
A. 127.0.0.1  B. 0.0.0.0  C. 255.255.255.255  D. 8.8.8.8  
**সঠিক উত্তর:** A. 127.0.0.1

## MCQ 07
HTTP Header Test?  
A. `curl -I`  B. `ping -I`  C. `ss -I`  D. `dig -I`  
**সঠিক উত্তর:** A. `curl -I`

## MCQ 08
MAC Address কোথায় দেখা যায়?  
A. `ip link`  B. `df -i`  C. `uname -r`  D. `free -h`  
**সঠিক উত্তর:** A. `ip link`

## MCQ 09
Connection Refused সাধারণত কী বোঝায়?  
A. Port-এ Service নেই/Reject  B. DNS সবসময় ভুল  C. Disk Full  D. User Locked  
**সঠিক উত্তর:** A. Port-এ Service নেই/Reject

## MCQ 10
Remote Network Change-এর আগে?  
A. Console ও Rollback  B. SSH বন্ধ  C. Logs Delete  D. Disk Format  
**সঠিক উত্তর:** A. Console ও Rollback

---

# 72. Interview Questions and Answers

## 1. IP, Subnet ও Gateway কী?
IP Device Address, Subnet Local Network Range এবং Gateway বাইরের Network-এর Router।

## 2. TCP ও UDP-এর পার্থক্য কী?
TCP Connection-oriented ও Reliable; UDP Connectionless ও Low-overhead।

## 3. `ss` কী কাজে লাগে?
Listening Port, Active Socket, Protocol ও Process Information দেখতে।

## 4. Ping সফল না হলে কি Host Down?
না। ICMP Block হতে পারে; Port ও Application Test দরকার।

## 5. DNS সমস্যা কীভাবে আলাদা করবেন?
IP Reachability ও `dig` আলাদা করে Test করব।

## 6. Connection Refused ও Timeout-এর পার্থক্য কী?
Refused-এ দ্রুত Reject আসে; Timeout-এ Response পাওয়া যায় না।

## 7. `ip route get` কী করে?
নির্দিষ্ট Destination-এর জন্য Kernel কোন Route ব্যবহার করবে দেখায়।

## 8. `curl -v` কেন ব্যবহার করবেন?
DNS, TCP, TLS ও HTTP Transaction Details দেখতে।

## 9. `/etc/hosts` কী?
Local Static Hostname-to-IP Mapping File।

## 10. Network Troubleshooting Order কী?
Interface, IP, Route, Gateway, DNS, Port, Firewall, Application।

---

# ✅ Module Completion Checklist

- [ ] Interface ও IP দেখতে পারি
- [ ] Route ও Gateway বুঝি
- [ ] DNS Test করতে পারি
- [ ] Port ও Socket দেখতে পারি
- [ ] `ping`, `curl`, `dig`, `ss` ব্যবহার করতে পারি
- [ ] TCP/UDP বুঝি
- [ ] Common Network Error বুঝি
- [ ] Layer-by-layer Troubleshooting করতে পারি
- [ ] Remote Change Safety বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 20: SSH and Remote Access

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../18_module/18_module.md) | [Next Module ⏩](../20_module/20_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../18_module/18_module.md) | [Next Module ⏩](../20_module/20_module.md)

</div>
