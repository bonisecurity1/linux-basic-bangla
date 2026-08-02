# Module 23: Archive, Compression and Backup

<div align="center">

## 🗜️ Archive, Compression and Backup

### `tar`, gzip, bzip2, xz, zip, rsync, Checksum, Restore Test ও Backup Strategy

**Course:** Linux Basic  
**Module:** 23  
**Level:** Beginner to Intermediate  
**Language:** বাংলা

</div>

---

# 📖 Module Overview

Archive একাধিক File একত্র করে, Compression Size কমায় এবং Backup Data Recovery নিশ্চিত করে। Backup শুধু Copy নয়; Restore Test ও Retention প্রয়োজন।

---

# 🎯 Learning Objectives

- `tar` Archive তৈরি ও Extract করতে পারবেন
- gzip, bzip2, xz, zip ব্যবহার করতে পারবেন
- `rsync` দিয়ে Backup করতে পারবেন
- Checksum Verify করতে পারবেন
- Backup Strategy ও Restore Test বুঝতে পারবেন

---

# 1. Archive বনাম Compression

Archive—

> একাধিক File/Directory এক File-এ Pack।

Compression—

> Data Size কমানো।

`tar` Archive করে; gzip/xz Compress করে।

---

# 2. Tar Create

```bash
tar -cf archive.tar directory/
```

- `c` create
- `f` file

---

# 3. Tar List

```bash
tar -tf archive.tar
```

---

# 4. Tar Extract

```bash
tar -xf archive.tar
```

Destination—

```bash
tar -xf archive.tar -C /restore/path
```

---

# 5. Verbose

```bash
tar -cvf archive.tar directory/
```

---

# 6. gzip Tar

```bash
tar -czf backup.tar.gz directory/
```

---

# 7. Extract gzip Tar

```bash
tar -xzf backup.tar.gz
```

---

# 8. bzip2 Tar

```bash
tar -cjf backup.tar.bz2 directory/
```

Extract—

```bash
tar -xjf backup.tar.bz2
```

---

# 9. xz Tar

```bash
tar -cJf backup.tar.xz directory/
```

Extract—

```bash
tar -xJf backup.tar.xz
```

---

# 10. Compression তুলনা

| Format | Speed | Compression |
|---|---|---|
| gzip | দ্রুত | ভালো |
| bzip2 | ধীর | ভালো |
| xz | বেশি ধীর | বেশি |
| zstd | দ্রুত | খুব ভালো |

---

# 11. gzip Single File

```bash
gzip file.log
```

তৈরি—

```text
file.log.gz
```

Original সাধারণত Replace হয়।

---

# 12. Decompress

```bash
gunzip file.log.gz
```

---

# 13. Keep Original

```bash
gzip -k file.log
```

---

# 14. View Compressed

```bash
zcat file.log.gz
zless file.log.gz
zgrep ERROR file.log.gz
```

---

# 15. zip

```bash
zip archive.zip file1 file2
```

Directory—

```bash
zip -r archive.zip directory/
```

---

# 16. unzip

```bash
unzip archive.zip
```

List—

```bash
unzip -l archive.zip
```

---

# 17. Tar Exclude

```bash
tar -czf backup.tar.gz \
  --exclude='*.log' \
  --exclude='cache/' \
  project/
```

---

# 18. Absolute Path Warning

Tar সাধারণত Leading `/` Remove করে।

Restore Location Carefully Choose করুন।

---

# 19. Preserve Permission

Tar Permission Metadata রাখে।

Root হিসেবে Restore Ownership প্রভাব ফেলতে পারে।

---

# 20. Archive Verify

```bash
tar -tf backup.tar.gz >/dev/null
echo $?
```

---

# 21. Checksum

```bash
sha256sum backup.tar.gz > backup.tar.gz.sha256
```

Verify—

```bash
sha256sum -c backup.tar.gz.sha256
```

---

# 22. Checksum কী প্রমাণ করে?

File Content unchanged কি না।

এটি Backup Complete বা Restorable—এটি একা প্রমাণ করে না।

---

# 23. Rsync Local Backup

```bash
rsync -avh source/ backup/
```

---

# 24. Dry Run

```bash
rsync -avhn source/ backup/
```

---

# 25. Progress

```bash
rsync -avh --progress source/ backup/
```

---

# 26. Delete Risk

```bash
rsync -avh --delete source/ backup/
```

Destination Extra File Delete করে।

Dry Run আবশ্যক।

---

# 27. Remote Backup

```bash
rsync -avh -e ssh source/ user@backup-server:/backup/source/
```

---

# 28. Partial Transfer

```bash
rsync -avh --partial source/ destination/
```

---

# 29. Hard-link Snapshot

`--link-dest` দিয়ে Incremental-looking Snapshot করা যায়।

Advanced Planning প্রয়োজন।

---

# 30. Backup Type

## Full

সব Data।

## Incremental

শেষ Backup-এর পর Change।

## Differential

শেষ Full Backup-এর পর Change।

---

# 31. 3-2-1 Rule

- 3 Copy
- 2 Media
- 1 Offsite/Offline

---

# 32. Backup নয়

- একই Disk-এর Copy
- RAID
- Sync-only
- Snapshot-only
- Untested Archive

এগুলো Backup Strategy-এর অংশ হতে পারে, একা যথেষ্ট নয়।

---

# 33. RPO

কত Data Loss গ্রহণযোগ্য।

---

# 34. RTO

কত সময়ের মধ্যে Restore দরকার।

---

# 35. Retention

উদাহরণ—

- 7 Daily
- 4 Weekly
- 12 Monthly

Business/Compliance অনুযায়ী।

---

# 36. Backup Encryption

Sensitive Backup Encrypt করা উচিত।

Tool—

- age
- GPG
- Restic/Borg encryption
- Encrypted Storage

Key হারালে Backup Unusable।

---

# 37. Password in Command Risk

Command Line-এ Secret Process List/History-তে যেতে পারে।

---

# 38. Database Backup

File Copy সবসময় Consistent Database Backup নয়।

Database-specific Tool ব্যবহার করুন—

```text
mysqldump
pg_dump
```

---

# 39. Application Consistency

Backup-এর আগে—

- Service Quiesce
- Snapshot
- Database Dump
- Transaction Consistency

প্রয়োজন হতে পারে।

---

# 40. Restore Test

Backup-এর সবচেয়ে গুরুত্বপূর্ণ Verification।

Test—

- Extract হয়?
- Checksum ঠিক?
- Permission?
- Application চালে?
- Data Complete?
- Restore Time?

---

# 41. Restore আলাদা Path-এ

```bash
mkdir restore-test
tar -xzf backup.tar.gz -C restore-test
```

---

# 42. Backup Log

Record—

- Start/End
- Source
- Destination
- Size
- File Count
- Checksum
- Error
- Retention Cleanup
- Restore Test

---

# 43. Timestamp Naming

```bash
backup="backup-$(date +%Y%m%d-%H%M%S).tar.gz"
```

---

# 44. Disk Space

```bash
df -h backup-destination
du -sh source
```

---

# 45. File Count

```bash
find source -type f | wc -l
```

---

# 46. Safe Backup Script

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

source_dir=${1:?Source required}
backup_dir=${2:?Backup directory required}
timestamp=$(date +%Y%m%d-%H%M%S)
archive="$backup_dir/data-$timestamp.tar.gz"

mkdir -p "$backup_dir"
tar -czf "$archive" -C "$(dirname "$source_dir")" "$(basename "$source_dir")"
sha256sum "$archive" > "$archive.sha256"
tar -tzf "$archive" >/dev/null

echo "Backup created: $archive"
```

---

# 47. Retention Cleanup

```bash
find /backup -type f -name 'data-*.tar.gz' -mtime +30 -print
```

Review-এর পর Delete।

---

# 48. Common Error: Unexpected EOF

Archive Incomplete/Corrupt হতে পারে।

Checksum ও Source Transfer Check করুন।

---

# 49. Common Error: Permission Denied

Read source, write destination, parent execute permission Check।

---

# 50. Common Error: No Space

```bash
df -h
df -i
```

---

# 51. Common Error: Restore Overwrite

Empty Test Directory-তে Restore করুন।

---

# 52. Common Error: Wrong Rsync Slash

Source Directory বনাম Content Difference বুঝুন।

---

# 53. Backup Security

- Restricted Access
- Encryption
- Immutable/Offline Copy
- Key Management
- Audit
- Malware/Ransomware Isolation
- Restore Test

---

# 54. Practical Lab 01

```bash
mkdir -p backup-lab/source
echo "data" > backup-lab/source/file.txt
tar -czf backup-lab.tar.gz backup-lab/source
```

---

# 55. Practical Lab 02

```bash
tar -tzf backup-lab.tar.gz
```

---

# 56. Practical Lab 03

```bash
mkdir restore-lab
tar -xzf backup-lab.tar.gz -C restore-lab
```

---

# 57. Practical Lab 04

```bash
sha256sum backup-lab.tar.gz > backup-lab.tar.gz.sha256
sha256sum -c backup-lab.tar.gz.sha256
```

---

# 58. Practical Lab 05

```bash
gzip -k sample.log
zgrep ERROR sample.log.gz
```

---

# 59. Practical Lab 06

```bash
zip -r backup-lab.zip backup-lab/
unzip -l backup-lab.zip
```

---

# 60. Practical Lab 07

```bash
rsync -avhn backup-lab/source/ restore-rsync/
```

---

# 61. Practical Lab 08

```bash
rsync -avh backup-lab/source/ restore-rsync/
```

---

# 62. Practical Lab 09

```bash
find restore-rsync -type f | wc -l
du -sh backup-lab/source restore-rsync
```

---

# 63. Practical Lab 10

একটি Restore Test Report লিখুন।

---

# 64. Practice Tasks

1. Archive ও Compression তুলনা করুন।
2. gzip Tar তৈরি ও Extract করুন।
3. Archive Content List করুন।
4. Checksum তৈরি ও Verify করুন।
5. Rsync Dry Run করুন।
6. Trailing Slash ব্যাখ্যা করুন।
7. Full/Incremental/Differential তুলনা করুন।
8. 3-2-1 Rule লিখুন।
9. Restore Test করুন।
10. Backup Retention Plan তৈরি করুন।

---

# 65. Module Summary

- Tar একাধিক File Archive করে
- gzip/bzip2/xz Compression করে
- Zip Cross-platform Archive
- Checksum Integrity Verify করে
- Rsync Efficient Sync/Backup Tool
- `--delete` ঝুঁকিপূর্ণ
- Backup-এর RPO, RTO, Retention দরকার
- RAID/Sync একা Backup নয়
- Database-specific Backup Tool প্রয়োজন
- Restore Test ছাড়া Backup বিশ্বাসযোগ্য নয়
- 3-2-1 Rule Resilience বাড়ায়

---

# 66. Multiple Choice Questions

## MCQ 01
Tar gzip Create?  
A. `tar -czf`  B. `tar -xzf`  C. `tar -tf`  D. `tar -rf`  
**সঠিক উত্তর:** A. `tar -czf`

## MCQ 02
Tar List?  
A. `tar -tf`  B. `tar -cf`  C. `tar -xf`  D. `tar -df`  
**সঠিক উত্তর:** A. `tar -tf`

## MCQ 03
Checksum Tool?  
A. `sha256sum`  B. `df`  C. `ps`  D. `mount`  
**সঠিক উত্তর:** A. `sha256sum`

## MCQ 04
Rsync Preview?  
A. `--dry-run`  B. `--delete`  C. `--force`  D. `--root`  
**সঠিক উত্তর:** A. `--dry-run`

## MCQ 05
Rsync Dangerous Option?  
A. `--delete`  B. `-v`  C. `-h`  D. `--progress`  
**সঠিক উত্তর:** A. `--delete`

## MCQ 06
3-2-1 Rule-এ Offsite Copy কত?  
A. 1  B. 2  C. 3  D. 0  
**সঠিক উত্তর:** A. 1

## MCQ 07
Backup Verify-এর সেরা উপায়?  
A. Restore Test  B. File Name দেখা  C. Size only  D. Reboot  
**সঠিক উত্তর:** A. Restore Test

## MCQ 08
Database Backup-এর জন্য?  
A. Database-specific Tool  B. Always raw cp  C. rm  D. chmod  
**সঠিক উত্তর:** A. Database-specific Tool

## MCQ 09
RPO কী?  
A. Acceptable Data Loss Window  B. Restore Password  C. Disk Type  D. CPU Priority  
**সঠিক উত্তর:** A. Acceptable Data Loss Window

## MCQ 10
RAID কি Backup?  
A. না  B. সবসময় হ্যাঁ  C. শুধু RAID0  D. শুধু Laptop  
**সঠিক উত্তর:** A. না

---

# 67. Interview Questions and Answers

## 1. Archive ও Compression পার্থক্য?
Archive File একত্র করে; Compression Size কমায়।

## 2. Tar gzip কীভাবে তৈরি করবেন?
`tar -czf archive.tar.gz directory/`।

## 3. Checksum কী?
File Content Integrity-এর Hash।

## 4. Rsync কেন কার্যকর?
শুধু Changed Data Transfer, metadata preserve ও remote support।

## 5. `--delete` কী করে?
Source-এ নেই এমন Destination File Delete করে।

## 6. Full, Incremental, Differential?
সব Data; last backup-এর পর change; last full-এর পর change।

## 7. RPO ও RTO?
Acceptable data loss window ও restore time target।

## 8. 3-2-1 Rule?
3 copies, 2 media, 1 offsite/offline।

## 9. Restore Test কেন?
Archive readable, complete ও usable কি না প্রমাণ করে।

## 10. Secure Backup কী?
Encrypted, restricted, integrity-checked, isolated, retained ও tested।

---

# ✅ Module Completion Checklist

- [ ] Tar তৈরি/Extract করতে পারি
- [ ] Compression Format বুঝি
- [ ] Zip ব্যবহার করতে পারি
- [ ] Checksum Verify করতে পারি
- [ ] Rsync Dry Run করতে পারি
- [ ] Backup Type বুঝি
- [ ] RPO/RTO বুঝি
- [ ] 3-2-1 Rule জানি
- [ ] Restore Test করতে পারি
- [ ] Backup Security বুঝি
- [ ] ১০টি MCQ সম্পন্ন করেছি
- [ ] ১০টি Interview Question অনুশীলন করেছি
- [ ] Practical Lab সম্পন্ন করেছি

---

# ➡️ Next Module

## Module 24: System Monitoring and Troubleshooting

---

<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../22_module/22_module.md) | [Next Module ⏩](../24_module/24_module.md)

</div>


---
<div align="center">

[🏠 Home](../../README.md) | [⏪ Previous Module](../22_module/22_module.md) | [Next Module ⏩](../24_module/24_module.md)

</div>
