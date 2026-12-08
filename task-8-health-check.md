# Task 8 — Automated Shopkart Health Check

## Goal

Configure the Shopkart VM to check the application and its MySQL database every five minutes, and record each result in a log file.

**Status note:** The script was manually tested successfully and both cron entries were confirmed in the root crontab. The first automatic cron execution has not yet been observed. This task is documented as configured, not as fully verified through scheduled execution.

## Environment

All commands in this task were run inside the `shopkart-capstone` Ubuntu VM.

| Item | Location / value |
|---|---|
| Health-check script | `/usr/local/sbin/shopkart-health-check.sh` |
| Health-check log | `/var/log/shopkart-health.log` |
| Health-check URL | `http://127.0.0.1:3000/db-test` |
| Schedule | Every 5 minutes |
| Scheduler | Cron (root crontab) |

## 1. Create the health-check script

Create or edit the script:

```bash
sudo nano /usr/local/sbin/shopkart-health-check.sh
```

Script contents:

```bash
#!/bin/bash

LOG_FILE="/var/log/shopkart-health.log"
URL="http://127.0.0.1:3000/db-test"

if curl -fsS --max-time 10 "$URL" > /dev/null; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') - SUCCESS: Shopkart application and database are healthy" >> "$LOG_FILE"
else
    echo "$(date '+%Y-%m-%d %H:%M:%S') - FAILED: Shopkart health check failed" >> "$LOG_FILE"
fi
```

### What the script does

- `LOG_FILE` defines where health-check results are recorded.
- `URL` points to the application's `/db-test` endpoint. This endpoint checks the Node.js application and its MySQL connection.
- `curl -fsS` makes an HTTP request and treats an unsuccessful HTTP response as a failure.
- `--max-time 10` limits the request to 10 seconds.
- The `if` statement chooses the success or failure message.
- `>>` appends each result to the log file instead of replacing earlier entries.
- `date` adds a timestamp to each log entry.

The log file does not need to be created beforehand. The first successful append creates it automatically if it does not already exist.

## 2. Set script permissions

The script was initially given mode `777`, then corrected to `700`:

```bash
sudo chmod 700 /usr/local/sbin/shopkart-health-check.sh
```

Verified permissions:

```text
-rwx------ 1 root root ... /usr/local/sbin/shopkart-health-check.sh
```

Mode `700` means only the owner (`root`) can read, write, and execute the script.

## 3. Validate and run the script manually

Check shell syntax:

```bash
sudo bash -n /usr/local/sbin/shopkart-health-check.sh
```

No output was returned, indicating that Bash found no syntax errors.

Run the script:

```bash
sudo /usr/local/sbin/shopkart-health-check.sh
```

The script writes its result to the log, so it does not need to print a message in the terminal.

Inspect the log:

```bash
sudo cat /var/log/shopkart-health.log
```

Observed successful result:

```text
2026-12-08 18:20:07 - SUCCESS: Shopkart application and database are healthy
```

This confirms that the manual health check succeeded at that time.

## 4. Schedule the check with cron

Edit the root user's crontab:

```bash
sudo crontab -e
```

Keep the existing database-backup job and add the health-check job as a separate line:

```cron
0 2 * * * /usr/local/sbin/shopkart-backup.sh >> /var/log/shopkart-backup.log 2>&1
*/5 * * * * /usr/local/sbin/shopkart-health-check.sh
```

### Cron schedule explanation

`*/5 * * * *` means run the command every five minutes.

| Field | Value | Meaning |
|---|---|---|
| Minute | `*/5` | Every 5 minutes |
| Hour | `*` | Every hour |
| Day of month | `*` | Every day |
| Month | `*` | Every month |
| Day of week | `*` | Every day of the week |

## 5. Verify the cron configuration

List the root crontab:

```bash
sudo crontab -l
```

The confirmed entries were:

```cron
0 2 * * * /usr/local/sbin/shopkart-backup.sh >> /var/log/shopkart-backup.log 2>&1
*/5 * * * * /usr/local/sbin/shopkart-health-check.sh
```

Both scheduled jobs are present in the root crontab.

## 6. Understanding the log files

| File / directory | Purpose |
|---|---|
| `/var/log/shopkart-health.log` | Records whether the application and database health check succeeded or failed |
| `/var/log/shopkart-backup.log` | Records output and errors from the scheduled database backup script |
| `/var/backups/shopkart/` | Stores the actual SQL backup files |

The health-check log is created automatically by the script when it first appends a result.

## 7. Scheduled execution verification

The manual health-check run succeeded, and the cron configuration was confirmed. The automatic five-minute execution can be checked after the next five-minute interval:

```bash
sudo tail -n 10 /var/log/shopkart-health.log
```

A new timestamped entry should appear.

The daily backup job is scheduled for 2:00 AM VM time. Its first scheduled run was not waited for or verified during this task. After that run, check:

```bash
sudo tail -n 20 /var/log/shopkart-backup.log
sudo ls -lh /var/backups/shopkart/
```

Do not describe the first scheduled backup as verified until its log output and backup file have been inspected.

## 8. Useful troubleshooting

### Check whether the application endpoint responds

```bash
curl -i http://127.0.0.1:3000/db-test
```

### Check the health-check log

```bash
sudo tail -n 20 /var/log/shopkart-health.log
```

### Check cron service status

```bash
sudo systemctl status cron
```

### Check scheduled root jobs

```bash
sudo crontab -l
```

## Interview-ready explanation

**What is a health check?**  
A health check is a small automated test that checks whether an application or one of its dependencies is responding correctly.

**Why did we create `shopkart-health.log`?**  
It keeps a timestamped history of successful and failed health checks. This helps us see when the application and database were healthy or when a check failed.

**Why use cron?**  
Cron is a Linux scheduler. It runs commands automatically at specified times or intervals.

**What does `*/5 * * * *` mean?**  
It schedules the command to run every five minutes.

**Why use `/db-test` instead of `/`?**  
The `/db-test` endpoint checks the Node.js application and its MySQL connection, while the root endpoint checks the application response only.

**Why use `>>` instead of `>`?**  
`>>` appends output to the end of a file. `>` would overwrite the existing file contents.

---

## Task 8 status

- [x] Health-check script created.
- [x] Script permissions set to root-only (`700`).
- [x] Bash syntax check passed.
- [x] Manual health check succeeded.
- [x] Health log entry confirmed.
- [x] Five-minute cron entry added.
- [x] Root crontab inspected and both scheduled jobs confirmed.
- [ ] Automatic five-minute execution observed in the log.

**Result:** Task 8 is configured and manually tested. Automatic scheduled execution remains to be observed; it does not prevent moving on to the next lab task.
