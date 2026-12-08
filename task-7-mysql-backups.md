# Task 7 — Automated MySQL Database Backups

**Project:** Shopkart  
**VM:** `shopkart-web` (Ubuntu 26.04)  
**Database:** `shopkart_db`  
**Backup directory:** `/var/backups/shopkart/`  
**Schedule:** Daily at 2:00 AM (`Asia/Kolkata`)

## 1. Goal and design

The backup process exports the Shopkart database into timestamped SQL files, stores them in `/var/backups/shopkart/`, and removes matching automated backup files that are at least seven full days old.

Cron starts the script every night. The script performs the export and cleanup.

| Location | Purpose |
|---|---|
| `/var/backups/shopkart/` | Actual SQL database backup files |
| `/var/log/shopkart-backup.log` | Script output and errors |

The log is not the database backup; it helps diagnose scheduled runs.

## 2. Check the backup utility

```bash
mysqldump --version
which mysqldump
sudo systemctl status mysql --no-pager
```

The VM reported `mysqldump` version `8.4.13` and an active MySQL service. (`which mysqldump` is the correct command; `which mysql dump` checks a different command name.)

## 3. Create a protected backup directory

```bash
sudo mkdir -p /var/backups/shopkart
sudo chown root:root /var/backups/shopkart
sudo chmod 700 /var/backups/shopkart
sudo ls -ld /var/backups/shopkart
```

Mode `700` means only root can access the directory. Therefore, use `sudo` when listing its contents:

```bash
sudo ls -lh /var/backups/shopkart/
```

## 4. Create a manual backup

```bash
sudo sh -c 'mysqldump --single-transaction --routines --triggers --events shopkart_db > /var/backups/shopkart/shopkart_db-manual-test.sql'
```

Simple explanation:

- `sudo`: use administrator permissions.
- `sh -c '...'`: run the whole command inside the quotes as root.
- `mysqldump`: export the database into SQL statements.
- `--single-transaction`: take a consistent snapshot for transactional tables such as InnoDB.
- `--routines`: include stored procedures and functions.
- `--triggers`: include triggers.
- `--events`: include scheduled database events.
- `shopkart_db`: the database to export.
- `>`: save the output into a file.
- The final path: the backup file's location and name.

### Why `sudo sh -c`?

The shell processes `>` redirection. With `sudo mysqldump ... > file`, `mysqldump` runs as root, but the current user's shell tries to create the file. In a root-only directory, that can fail. `sudo sh -c` runs the shell and its redirection as root.

## 5. Inspect the backup

```bash
sudo ls -lh /var/backups/shopkart/
sudo head -n 15 /var/backups/shopkart/shopkart_db-manual-test.sql
sudo grep -E 'CREATE TABLE|INSERT INTO' /var/backups/shopkart/shopkart_db-manual-test.sql
```

The dump contained a MySQL dump header and a `CREATE TABLE products` statement. It did not contain `INSERT INTO` because the original `products` table was empty at the time.

This was checked with:

```bash
sudo mysql shopkart_db -e "SELECT * FROM products;"
sudo mysql shopkart_db -e "DESCRIBE products;"
```

`SELECT` returned no rows. `DESCRIBE` showed `id` (integer primary key, auto-increment), `name` (`varchar(100)`), and `price` (`decimal(10,2)`). An empty table can still be backed up: its structure is included even when it has no records.

## 6. Test restoring the backup

A separate temporary database was used so the original database would not be changed:

```bash
sudo mysql -e "CREATE DATABASE shopkart_restore_test;"
```

The first import attempt:

```bash
sudo mysql shopkart_restore_test < /var/backups/shopkart/shopkart_db-manual-test.sql
```

failed because `<` is processed by the current shell before `sudo` runs. The corrected command was:

```bash
sudo sh -c 'mysql shopkart_restore_test < /var/backups/shopkart/shopkart_db-manual-test.sql'
```

Verify the restore:

```bash
sudo mysql shopkart_restore_test -e "SHOW TABLES;"
sudo mysql shopkart_restore_test -e "DESCRIBE products;"
```

The `products` table and its expected columns were restored successfully. Then the temporary database was removed:

```bash
sudo mysql -e "DROP DATABASE shopkart_restore_test;"
sudo mysql -e "SHOW DATABASES;"
```

The final database list showed `shopkart_db` and the standard MySQL system databases; the temporary database was gone.

## 7. Create the backup script

Script path: `/usr/local/sbin/shopkart-backup.sh`

Create or edit it:

```bash
sudo nano /usr/local/sbin/shopkart-backup.sh
```

Final script content:

```bash
#!/bin/bash

umask 077

BACKUP_DIR="/var/backups/shopkart"
DB_NAME="shopkart_db"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

BACKUP_FILE="$BACKUP_DIR/${DB_NAME}_${DATE}.sql"

mysqldump --single-transaction --routines --triggers --events "$DB_NAME" > "$BACKUP_FILE"

if [ $? -eq 0 ]; then
    echo "Backup successful: $BACKUP_FILE"
else
    echo "Backup failed!"
    rm -f "$BACKUP_FILE"
    exit 1
fi

find "$BACKUP_DIR" -type f -name "shopkart_db_*.sql" -mtime +6 -delete

echo "Old backups cleaned up."
```

Set ownership and permissions:

```bash
sudo chown root:root /usr/local/sbin/shopkart-backup.sh
sudo chmod 700 /usr/local/sbin/shopkart-backup.sh
```

### Script explanation

| Part | Meaning |
|---|---|
| `#!/bin/bash` | Run the script with Bash. |
| `umask 077` | Make newly created files inaccessible to group and other users by default. |
| `BACKUP_DIR` | Where backups are stored. |
| `DB_NAME` | Which database to export. |
| `date` | Add date and time to the filename. |
| `BACKUP_FILE` | Full path and name of this backup. |
| `mysqldump ... > ...` | Export the database into that file. |
| `if [ $? -eq 0 ]` | Check whether the preceding dump command succeeded. |
| `rm -f` | Remove an incomplete output file if the dump failed. |
| `find ... -mtime +6 -delete` | Delete matching automated backup files at least seven full days old. |

Example filename:

```text
shopkart_db_2026-12-08_17-07-27.sql
```

The manual test file, `shopkart_db-manual-test.sql`, does not match `shopkart_db_*.sql`, so the cleanup command does not remove it.

`find` rounds file age down to completed 24-hour periods. `-mtime +6` therefore matches files whose rounded age is greater than six days (at least seven full days old). This is an age-based rule, not a strict limit of exactly seven files. If multiple backups are created each day, more than seven files can remain within the seven-day window.

## 8. Validate and run the script

Check syntax:

```bash
sudo bash -n /usr/local/sbin/shopkart-backup.sh
```

No output means Bash did not report a syntax error.

Run manually:

```bash
sudo /usr/local/sbin/shopkart-backup.sh
```

Expected successful output resembles:

```text
Backup successful: /var/backups/shopkart/shopkart_db_2026-12-08_17-07-27.sql
Old backups cleaned up.
```

List the files:

```bash
sudo ls -lh /var/backups/shopkart/
```

### Protect backup files

The directory is root-only. The backup files were also changed to mode `600`:

```bash
sudo sh -c 'chmod 600 /var/backups/shopkart/shopkart_db_*.sql'
```

Mode `600` means only the owner can read and write the file. The `umask 077` line was added to the script so future files are created with restrictive permissions. A subsequent manual run produced a new file with `-rw-------` permissions.

## 9. Schedule the daily run with cron

Cron is Linux's built-in scheduler. The VM had `/usr/bin/crontab`, and `cron.service` was active.

Check:

```bash
which crontab
sudo systemctl status cron --no-pager
```

Edit the root user's crontab:

```bash
sudo crontab -e
```

The verified entry is:

```cron
0 2 * * * /usr/local/sbin/shopkart-backup.sh >> /var/log/shopkart-backup.log 2>&1
```

Verify it:

```bash
sudo crontab -l
```

### Understand the five schedule fields

```text
0 2 * * *
| | | | |
| | | | +-- Day of week: every day
| | | +---- Month: every month
| | +------ Day of month: every day
| +-------- Hour: 2 AM
+---------- Minute: 0
```

`0 2 * * *` means once daily at exactly 2:00 AM. The VM timezone is `Asia/Kolkata`, so this is 2:00 AM India time.

A previous entry, `* 2 * * *`, was corrected. The first `*` would have run the script every minute during the 2 AM hour.

### Why redirect output to a log?

- `>>` appends normal output to the log instead of overwriting it.
- `2>&1` sends error output to the same log.

The SQL backup remains in `/var/backups/shopkart/`. The log is useful for finding out whether a scheduled run succeeded or failed.

**Important:** The crontab entry has been installed and verified, but the first scheduled 2:00 AM run has not yet been observed. Installing a schedule is not proof that its first scheduled execution has occurred.

## 10. Troubleshooting lessons

### Permission denied when creating a backup

Cause: the current shell handled `>` without root permissions.

Use:

```bash
sudo sh -c 'mysqldump ... > /var/backups/shopkart/backup.sql'
```

### Permission denied when restoring a backup

Cause: the current shell handled `<` without root permissions.

Use:

```bash
sudo sh -c 'mysql target_database < /path/to/backup.sql'
```

### Cannot list the backup directory

Cause: directory mode `700` allows only root to enter it.

Use:

```bash
sudo ls -lh /var/backups/shopkart/
```

### `chmod` wildcard cannot find files

The normal shell could not expand `*.sql` inside the protected directory. Run the wildcard expansion in a root shell:

```bash
sudo sh -c 'chmod 600 /var/backups/shopkart/shopkart_db_*.sql'
```

### Cron runs too often

For one run daily at 2 AM, use `0 2 * * *`, not `* 2 * * *`.

## 11. Restore procedure

To import a backup into a chosen target database:

```bash
sudo sh -c 'mysql target_database < /var/backups/shopkart/your-backup-file.sql'
```

Replace the target database and filename with the intended values. Verify the target name before restoring because an import can create or modify objects in that database.

For a separate restore test:

```bash
sudo mysql -e "CREATE DATABASE shopkart_restore_test;"
sudo sh -c 'mysql shopkart_restore_test < /var/backups/shopkart/your-backup-file.sql'
sudo mysql shopkart_restore_test -e "SHOW TABLES;"
```

After verifying the test, remove it:

```bash
sudo mysql -e "DROP DATABASE shopkart_restore_test;"
```

## 12. Final verification checklist

- [x] `mysqldump` 8.4.13 available.
- [x] MySQL service active.
- [x] Root-only backup directory created.
- [x] Manual SQL backup created and inspected.
- [x] Original `products` table checked; it was empty.
- [x] Restore into a separate temporary database succeeded.
- [x] Restored table structure verified.
- [x] Temporary restore database removed.
- [x] Root-owned backup script created.
- [x] Script syntax check passed.
- [x] Manual script executions succeeded.
- [x] Timestamped SQL backups created.
- [x] Backup files restricted to root (`600`).
- [x] `umask 077` added and a subsequent backup had root-only permissions.
- [x] Age-based retention cleanup configured for files at least seven full days old.
- [x] Cron service active.
- [x] Root crontab entry verified for daily 2:00 AM.
- [ ] First scheduled cron run and its log entry still need to be observed.

Useful checks:

```bash
sudo crontab -l
sudo systemctl status cron --no-pager
sudo ls -lh /var/backups/shopkart/
sudo tail -n 30 /var/log/shopkart-backup.log
```

The log may not exist until the job runs or the script is run with the same output redirection.

## 13. Interview questions and short answers

**Q1. What is `mysqldump`?**  
A MySQL command-line utility that exports a database into SQL statements that can later be imported.

**Q2. Why automate database backups?**  
To create regular copies of important data without relying on someone to remember to run a manual backup.

**Q3. What is cron?**  
A Linux scheduler that runs commands automatically at specified times.

**Q4. What does `0 2 * * *` mean?**  
Run the command once every day at 2:00 AM.

**Q5. Why use `sudo sh -c` with redirection?**  
The shell handles `>` and `<`. Running the shell as root lets it access protected backup paths.

**Q6. Why use `--single-transaction`?**  
It provides a consistent snapshot for transactional tables such as InnoDB without locking tables for the entire dump.

**Q7. Why protect backup files?**  
Database backups may contain sensitive application data. Restricting access reduces unauthorized access.

**Q8. What is a retention policy?**  
A rule that determines how long backups are kept before older copies are deleted.

**Q9. Why keep a backup log?**  
It records script output and errors, helping an administrator investigate scheduled runs.

**Q10. How was the backup tested?**  
It was restored into a separate temporary database, and the expected table and columns were verified.

## 14. Task completion summary

The manual backup, restore test, backup script, file permissions, retention command, and daily cron schedule have been configured and manually checked.

The remaining operational check is to observe the first scheduled 2:00 AM run and confirm its output in `/var/log/shopkart-backup.log`.

**Next capstone task:** Task 8 — run a health check every five minutes and log its results.
