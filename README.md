<div align="center">

![Linux Basic Course Banner](Assets/Banner/linux_basic_course_banner.png)

# 🐧 Linux Basic Course

### 🇧🇩 বাংলাভাষীদের জন্য Linux শেখার প্রাথমিক কোর্স

**Education Should Be Free**

</div>

---

## 📖 Course Overview

**Linux Basic** কোর্সটি নতুন শিক্ষার্থীদের জন্য তৈরি করা হয়েছে। এই কোর্সে Linux Operating System-এর মৌিক ধারণা, প্রয়োজনীয় Command, File Management, User Management, Permission, Networking এবং Basic Troubleshooting শেখানো হবে।

এই কোর্স শেষ করার পর একজন শিক্ষার্থী Linux Terminal ব্যবহার করতে, সাধারণ Administrative Task সম্পন্ন করতে এবং Linux System সম্পর্কে পরিষ্কার ধারণা অর্জন করতে পারবে।

---

## 🎯 Course Objectives

এই কোর্স শেষে শিক্ষার্থীরা—

- Linux কী এবং কেন ব্যবহার করা হয় তা বুঝতে পারবে
- Linux Distribution সম্পর্কে জানতে পারবে
- Linux Install করতে পারবে
- Terminal ও Shell ব্যবহার করতে পারবে
- প্রয়োজনীয় Linux Command ব্যবহার করতে পারবে
- File ও Directory Manage করতে পারবে
- User এবং Group তৈরি করতে পারবে
- Linux Permission বুঝতে পারবে
- Package Install ও Remove করতে পারবে
- Process এবং Service Manage করতে পারবে
- Basic Networking Command ব্যবহার করতে পারবে
- Log File দেখতে পারবে
- Linux System-এর সাধারণ সমস্যা Troubleshoot করতে পারবে

---

# 📚 Course Modules

## [Module 01: Introduction to Linux](information/01_module/01_module.md)

- Linux কী?
- Linux-এর ইতিহাস
- Unix এবং Linux-এর পার্থক্য
- Open Source Software কী?
- Linux Kernel কী?
- Linux Operating System Architecture
- Linux-এর ব্যবহার
- Desktop এবং Server Linux
- Linux-এর সুবিধা ও সীমাবদ্ধতা
- Linux Career Opportunities

---

## [Module 02: Linux Distributions](information/02_module/02_module.md)

- Linux Distribution কী?
- Debian-based Distribution
- Red Hat-based Distribution
- Arch-based Distribution
- Ubuntu
- Debian
- Linux Mint
- Kali Linux
- Fedora
- Rocky Linux
- AlmaLinux
- Red Hat Enterprise Linux
- CentOS Stream
- কোন কাজের জন্য কোন Distribution ব্যবহার করা হয়?

---

## [Module 03: Linux Installation](information/03_module/03_module.md)

- Linux Installation Requirements
- ISO File Download
- Bootable USB তৈরি
- BIOS এবং UEFI
- VirtualBox পরিচিতি
- VMware পরিচিতি
- Virtual Machine তৈরি
- Ubuntu Installation
- Disk Partition Basics
- Root Partition
- Home Partition
- Swap Partition
- Dual Boot ধারণা
- Installation-এর পর Basic Configuration

---

## [Module 04: Linux Desktop Environment](information/04_module/04_module.md)

- Desktop Environment কী?
- GNOME
- KDE Plasma
- XFCE
- Cinnamon
- Linux Desktop পরিচিতি
- Application Menu
- File Manager
- System Settings
- Software Center
- Terminal খোলা
- Keyboard Shortcuts
- Shutdown, Restart এবং Logout

---

## [Module 05: Terminal and Shell Basics](information/05_module/05_module.md)

- Terminal কী?
- Shell কী?
- Bash Shell পরিচিতি
- Command Structure
- Command Syntax
- Command Option
- Command Argument
- Command Prompt বোঝা
- Root User এবং Normal User
- Command History
- Tab Completion
- Keyboard Shortcuts
- Manual Page
- Help Command

### Important Commands

```bash
whoami
hostname
date
cal
uname
history
clear
man
help
echo
```

---

## [Module 06: Linux File System](information/06_module/06_module.md)

- Linux File System Structure
- Root Directory `/`
- `/home`
- `/root`
- `/etc`
- `/var`
- `/tmp`
- `/usr`
- `/bin`
- `/sbin`
- `/boot`
- `/dev`
- `/proc`
- `/opt`
- Absolute Path
- Relative Path
- Hidden File
- File Extension in Linux
- Case Sensitivity

---

## [Module 07: File and Directory Navigation](information/07_module/07_module.md)

- বর্তমান Directory দেখা
- Directory পরিবর্তন
- Directory Content দেখা
- Home Directory-তে যাওয়া
- Previous Directory-তে যাওয়া
- Absolute ও Relative Path ব্যবহার

### Important Commands

```bash
pwd
ls
ls -l
ls -a
ls -lh
cd
cd ..
cd ~
tree
```

---

## [Module 08: File and Directory Management](information/08_module/08_module.md)

- নতুন File তৈরি
- নতুন Directory তৈরি
- File Copy করা
- Directory Copy করা
- File Move করা
- File Rename করা
- File Delete করা
- Directory Delete করা
- Empty এবং Non-empty Directory Remove করা

### Important Commands

```bash
touch
mkdir
mkdir -p
cp
cp -r
mv
rm
rm -r
rmdir
```

---

## [Module 09: Viewing and Editing Files](information/09_module/09_module.md)

- Text File দেখা
- File-এর প্রথম অংশ দেখা
- File-এর শেষ অংশ দেখা
- বড় File Page-by-page দেখা
- Text File তৈরি ও Edit করা
- Nano Editor ব্যবহার
- Vim Editor-এর Basic ধারণা

### Important Commands

```bash
cat
tac
head
tail
less
more
nano
vim
```

---

## [Module 10: Working with Text](information/10_module/10_module.md)

- Text Search করা
- Word Count করা
- File Sort করা
- Duplicate Line Remove করা
- Column থেকে Data বের করা
- Text Replace করার ধারণা
- Command Output Filter করা

### Important Commands

```bash
grep
wc
sort
uniq
cut
tr
sed
awk
```

---

## [Module 11: Input, Output and Redirection](information/11_module/11_module.md)

- Standard Input
- Standard Output
- Standard Error
- Output Redirection
- Append করা
- Error Redirection
- Pipe ব্যবহার
- Multiple Command ব্যবহার

### Examples

```bash
command > file.txt
command >> file.txt
command 2> error.txt
command | another-command
command1 && command2
command1 || command2
```

---

## [Module 12: File Search](information/12_module/12_module.md)

- File খোঁজা
- Directory খোঁজা
- File Name দিয়ে Search
- File Type দিয়ে Search
- Command Location খোঁজা
- Executable File খোঁজা
- File Database ব্যবহার

### Important Commands

```bash
find
locate
which
whereis
type
```

---

## [Module 13: File Compression and Archive](information/13_module/13_module.md)

- Archive কী?
- Compression কী?
- TAR File তৈরি
- TAR File Extract
- Gzip Compression
- Zip File তৈরি
- Zip File Extract

### Important Commands

```bash
tar
gzip
gunzip
zip
unzip
```

---

## [Module 14: Users and Groups](information/14_module/14_module.md)

- Linux User কী?
- Root User
- Normal User
- System User
- User Information দেখা
- নতুন User তৈরি
- User Password সেট করা
- User Delete করা
- Group তৈরি
- User-কে Group-এ যুক্ত করা
- User ও Group File পরিচিতি

### Important Commands

```bash
whoami
id
who
w
users
useradd
adduser
usermod
userdel
passwd
groupadd
groupdel
groups
```

---

## [Module 15: Linux File Permissions](information/15_module/15_module.md)

- File Permission কী?
- Read Permission
- Write Permission
- Execute Permission
- User, Group এবং Others
- Symbolic Permission
- Numeric Permission
- File Ownership
- Group Ownership
- Permission পরিবর্তন
- Ownership পরিবর্তন

### Important Commands

```bash
ls -l
chmod
chown
chgrp
```

### Numeric Permissions

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

---

## [Module 16: Sudo and Root Access](information/16_module/16_module.md)

- Root User কী?
- `sudo` কী?
- Root Login
- Root Shell
- Administrative Command
- Sudo Permission
- নিরাপদভাবে Root Access ব্যবহার
- Root User হিসেবে সরাসরি কাজ করার ঝুঁকি

### Important Commands

```bash
sudo command
sudo -i
su -
```

---

## [Module 17: Package Management](information/17_module/17_module.md)

- Package কী?
- Repository কী?
- Package Update
- Package Install
- Package Remove
- Package Search
- Debian-based Package Management
- Red Hat-based Package Management

### Ubuntu / Debian Commands

```bash
sudo apt update
sudo apt upgrade
sudo apt install package-name
sudo apt remove package-name
sudo apt search package-name
```

### RHEL-based Commands

```bash
sudo dnf update
sudo dnf install package-name
sudo dnf remove package-name
sudo dnf search package-name
```

---

## [Module 18: Process Management](information/18_module/18_module.md)

- Process কী?
- Process ID
- Parent Process
- Running Process দেখা
- Foreground Process
- Background Process
- Process Stop করা
- Process Terminate করা
- System Resource Usage দেখা

### Important Commands

```bash
ps
ps aux
top
htop
pgrep
kill
killall
jobs
bg
fg
```

---

## [Module 19: Service Management](information/19_module/19_module.md)

- Service কী?
- Daemon কী?
- Systemd কী?
- Service Status দেখা
- Service Start করা
- Service Stop করা
- Service Restart করা
- Boot-এর সময় Service Enable করা
- Service Disable করা

### Important Commands

```bash
systemctl status service-name
systemctl start service-name
systemctl stop service-name
systemctl restart service-name
systemctl enable service-name
systemctl disable service-name
```

---

## [Module 20: Disk and Storage Basics](information/20_module/20_module.md)

- Disk এবং Partition
- Mounted File System
- Disk Usage দেখা
- Directory Size দেখা
- Block Device দেখা
- Mount এবং Unmount ধারণা
- USB Drive ব্যবহার
- Swap Memory ধারণা

### Important Commands

```bash
df
df -h
du
du -sh
lsblk
blkid
mount
umount
free
free -h
```

---

## [Module 21: Linux Networking Basics](information/21_module/21_module.md)

- IP Address কী?
- Network Interface
- Private ও Public IP
- MAC Address
- Gateway
- DNS
- Hostname
- Network Connectivity Test
- Port-এর Basic ধারণা
- Remote Server Access

### Important Commands

```bash
ip addr
ip route
hostname
hostnamectl
ping
ss
netstat
curl
wget
nslookup
dig
ssh
scp
```

---

## [Module 22: System Information](information/22_module/22_module.md)

- Operating System Information
- Kernel Version
- CPU Information
- Memory Information
- Disk Information
- Hardware Information
- Uptime
- Logged-in User
- System Date ও Time

### Important Commands

```bash
uname -a
cat /etc/os-release
hostnamectl
lscpu
free -h
lsblk
uptime
who
date
timedatectl
```

---

## [Module 23: Linux Logs](information/23_module/23_module.md)

- Log কী?
- Linux Log Directory
- System Log
- Authentication Log
- Kernel Log
- Service Log
- Log File Monitor করা
- Journal Log দেখা

### Important Locations

```text
/var/log/
/var/log/syslog
/var/log/messages
/var/log/auth.log
/var/log/secure
```

### Important Commands

```bash
tail -f
journalctl
journalctl -xe
dmesg
```

---

## [Module 24: Environment Variables](information/24_module/24_module.md)

- Environment Variable কী?
- Shell Variable
- Variable তৈরি
- Variable দেখা
- PATH Variable
- Temporary ও Permanent Variable
- `.bashrc` File পরিচিতি

### Important Commands

```bash
env
printenv
echo $PATH
export
source ~/.bashrc
```

---

## [Module 25: Basic Bash Scripting](information/25_module/25_module.md)

- Bash Script কী?
- Script File তৈরি
- Shebang
- Script Execute করা
- Variable
- User Input
- Echo Output
- Basic Condition
- Basic Loop
- Script Permission

### Example

```bash
#!/bin/bash

echo "Welcome to Linux"
```

---

## [Module 26: Basic Security Practices](information/26_module/26_module.md)

- Strong Password ব্যবহার
- Root User-এর নিরাপদ ব্যবহার
- Regular System Update
- Unnecessary Package Remove
- File Permission Review
- Open Port Check
- SSH Security Basics
- Firewall ধারণা
- Suspicious Login দেখা
- Log Review
- Backup রাখা

### Important Commands

```bash
sudo apt update
ss -tulpn
last
lastlog
who
sudo ufw status
```

---

## [Module 27: Basic Troubleshooting](information/27_module/27_module.md)

- Command Not Found
- Permission Denied
- File Not Found
- Disk Full
- Service Not Running
- Network Connection সমস্যা
- DNS সমস্যা
- Package Installation সমস্যা
- High CPU Usage
- High Memory Usage
- Log ব্যবহার করে সমস্যা খোঁজা

### Troubleshooting Flow

```text
Identify → Verify → Analyze → Fix → Test → Document
```

---

## Module 28: Practice Labs

### Lab 01: Linux Virtual Machine তৈরি

- VirtualBox Install
- Ubuntu ISO Download
- Virtual Machine তৈরি
- Ubuntu Install

### Lab 02: File Management

- Directory তৈরি
- File তৈরি
- File Copy, Move ও Delete
- Hidden File তৈরি

### Lab 03: User Management

- নতুন User তৈরি
- Password সেট করা
- Group তৈরি
- User-কে Group-এ যুক্ত করা

### Lab 04: Permission Management

- File তৈরি
- Permission পরিবর্তন
- Ownership পরিবর্তন
- Numeric Permission Practice

### Lab 05: Package Management

- Package Update
- Apache Install
- Package Status Check
- Package Remove

### Lab 06: Process Management

- Running Process দেখা
- Background Process চালানো
- Process Kill করা

### Lab 07: Service Management

- Apache Service Start
- Stop
- Restart
- Enable
- Status Check

### Lab 08: Networking

- IP Address দেখা
- Gateway দেখা
- Internet Connectivity Test
- DNS Test
- Open Port দেখা

### Lab 09: Log Analysis

- Authentication Log দেখা
- Failed Login খোঁজা
- Service Log দেখা
- Live Log Monitor করা

### Lab 10: Basic Bash Script

- System Information Script
- User Input Script
- Disk Usage Check Script

---

# 🧪 Final Project

## Linux Basic System Setup Project

একটি নতুন Linux Virtual Machine তৈরি করে নিচের কাজগুলো সম্পন্ন করতে হবে—

- Linux Install করা
- System Update করা
- নতুন User তৈরি করা
- একটি Group তৈরি করা
- User-কে Group-এ যুক্ত করা
- Project Directory তৈরি করা
- File Permission Configure করা
- Apache Install করা
- Apache Service Enable করা
- System IP Address বের করা
- Open Port Check করা
- System Information একটি File-এ Save করা
- Log File Review করা
- Basic Backup Archive তৈরি করা

---

# ✅ Course Completion Checklist

- [ ] Linux Fundamentals বুঝেছি
- [ ] Linux Install করতে পারি
- [ ] Terminal ব্যবহার করতে পারি
- [ ] File এবং Directory Manage করতে পারি
- [ ] File Search করতে পারি
- [ ] User এবং Group Manage করতে পারি
- [ ] Permission পরিবর্তন করতে পারি
- [ ] Package Install ও Remove করতে পারি
- [ ] Process Manage করতে পারি
- [ ] Service Manage করতে পারি
- [ ] Disk Usage দেখতে পারি
- [ ] Basic Networking Command ব্যবহার করতে পারি
- [ ] Log File দেখতে পারি
- [ ] Basic Bash Script লিখতে পারি
- [ ] সাধারণ Linux সমস্যা Troubleshoot করতে পারি
- [ ] Final Project সম্পন্ন করেছি

---

# 🎓 After Completing This Course

এই কোর্স শেষ করার পর শিক্ষার্থীরা পরবর্তী কোর্সে যেতে পারবে—

1. **Linux System Administration**
2. **Industrial Linux Administration**
3. **Linux Server Management**
4. **Linux Security and Hardening**
5. **Bash Scripting**
6. **DevOps Fundamentals**
7. **Cybersecurity and SOC Fundamentals**

---

## 🤝 Contributors

Thanks to everyone who has contributed to making this course better! Join us by checking out our [Contributing Guide](CONTRIBUTING.md).

<div align="left">
  <a href="https://github.com/bonisecurity1/linux-basic-bangla/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=bonisecurity1/linux-basic-bangla" />
  </a>
</div>

---

<div align="center">

## 🐧 Learn Linux in Bangla

### Basic থেকে Professional হওয়ার প্রথম ধাপ

**Education Should Be Free**

</div>
