# Task 9 — Logrotate for Shopkart

## Goal

Configure Logrotate to manage the Shopkart health-check and MySQL backup logs. The configuration rotates logs daily, keeps seven rotated copies, compresses older logs, safely handles missing or empty logs, and creates replacement logs with controlled permissions.

All commands and configuration in this task were performed inside the `shopkart-capstone` Ubuntu VM.

## 1. Logrotate configuration

File: `/etc/logrotate.d/shopkart`

```conf
/var/log/shopkart-health.log /var/log/shopkart-backup.log {
    daily
    rotate 7
    missingok
    notifempty
    compress
    delaycompress
    su root syslog
    create 0640 root adm
}
```

### Directive explanations

| Directive | Meaning |
|---|---|
| `daily` | Check these logs for daily rotation. |
| `rotate 7` | Keep up to seven rotated copies. |
| `missingok` | Do not report an error if a log does not exist. |
| `notifempty` | Do not rotate an empty log file. |
| `compress` | Compress rotated logs. |
| `delaycompress` | Wait until a later rotation before compressing the most recently rotated log. |
| `su root syslog` | Perform rotation using the root user and syslog group. |
| `create 0640 root adm` | Create a new active log owned by root:adm with permissions 640. |

The configuration covers `/var/log/shopkart-health.log` and `/var/log/shopkart-backup.log`. The backup log may not exist until the scheduled backup job runs; `missingok` handles that safely.

## 2. Resolve the directory-permission warning

The first dry run reported that `/var/log` required an explicit user and group for rotation. Inspection showed:

```text
drwxrwxr-x root syslog /var/log
```

The configuration was updated with:

```conf
su root syslog
```

This tells Logrotate which user and group to use during rotation. It does not change `/var/log` permissions. After this change, the dry run no longer reported the directory-permission error.

## 3. Dry-run test

Command:

```bash
sudo logrotate -d /etc/logrotate.d/shopkart
```

The dry run reported that the health log had already been rotated according to Logrotate's state, and that the missing backup log was skipped because `missingok` was configured. No permission errors remained.

The `-d` option runs in debug mode; it does not perform the rotation.

## 4. Force a rotation test

Command:

```bash
sudo logrotate -f -v /etc/logrotate.d/shopkart
```

The forced test:
- Renamed the current health log to `shopkart-health.log.1`.
- Created a fresh `shopkart-health.log`.
- Created the new file with mode `0640` and ownership `root:adm`.
- Skipped the missing backup log safely.

After rotation, the files looked like this:

```text
-rw-r----- 1 root adm     0 Dec  8 19:48 /var/log/shopkart-health.log
-rw-r--r-- 1 root root 1.3K Dec  8 19:45 /var/log/shopkart-health.log.1
```

The `.1` file is the previous log. It was not compressed immediately because `delaycompress` is enabled.

## 5. Verify that the new log accepts entries

After rotation, the health-check script was run manually:

```bash
sudo /usr/local/sbin/shopkart-health-check.sh
```

The active log then contained successful health-check entries:

```text
2026-12-08 19:50:01 - SUCCESS: Shopkart application and database are healthy
2026-12-08 19:50:28 - SUCCESS: Shopkart application and database are healthy
2026-12-08 19:51:24 - SUCCESS: Shopkart application and database are healthy
```

Final file listing:

```text
-rw-r----- 1 root adm   231 Dec  8 19:51 /var/log/shopkart-health.log
-rw-r--r-- 1 root root 1.3K Dec  8 19:45 /var/log/shopkart-health.log.1
```

This confirms that the script can append to the newly created log file after rotation.

## 6. Useful commands

Check Shopkart log files:

```bash
sudo ls -lh /var/log/shopkart*
```

Read the current health log:

```bash
sudo cat /var/log/shopkart-health.log
```

Read the previous rotated log:

```bash
sudo cat /var/log/shopkart-health.log.1
```

Test the configuration without changing files:

```bash
sudo logrotate -d /etc/logrotate.d/shopkart
```

Force a rotation for testing only:

```bash
sudo logrotate -f -v /etc/logrotate.d/shopkart
```

## 7. Current status and pending observation

Task 9 configuration and the manual rotation test are complete.

The backup log `/var/log/shopkart-backup.log` did not exist during this test because the first scheduled backup had not yet run. This is expected and is handled by `missingok`.

The first scheduled MySQL backup is still pending observation. After its scheduled 2:00 AM run, check:

```bash
sudo tail -n 30 /var/log/shopkart-backup.log
sudo ls -lh /var/backups/shopkart/
sudo ls -lh /var/log/shopkart*
```

## Interview-ready explanation

**What is Logrotate?**

Logrotate is a Linux utility that manages log files automatically. It can rotate old logs, create new log files, compress older logs, and keep a limited number of old copies. This prevents log files from growing indefinitely and consuming too much disk space.

**What does `rotate 7` mean?**

It keeps up to seven rotated copies of the log, in addition to the current active log.

**What is the difference between `compress` and `delaycompress`?**

`compress` enables compression of rotated logs. `delaycompress` postpones compression of the most recently rotated file until a later rotation.

**Why use `missingok`?**

It prevents Logrotate from treating a missing log file as an error. This is useful when a log is created only after a scheduled job runs.

**Why use `create 0640 root adm`?**

After rotating a log, Logrotate creates a new active log owned by root and the adm group, with read/write permission for root and read permission for the group.

**Why use `su root syslog`?**

It tells Logrotate to perform rotation as root with the syslog group, addressing the directory-permission check for `/var/log` in this VM.

---

**Result:** Shopkart health and backup logs have a Logrotate configuration. The health log passed a forced rotation test and a post-rotation write test.
