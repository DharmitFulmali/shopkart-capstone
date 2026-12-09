# Shopkart — DevOps Capstone

A hands-on Linux and DevOps capstone project that provisions an Ubuntu server VM, deploys a Node.js application, connects it to MySQL, exposes it through Nginx, and adds operational automation, log management, and failure-recovery practice.

> **Environment:** Ubuntu 26.04.1 LTS VM (`shopkart-web`)  
> **Project directory:** `/opt/shop-app`  
> **Application service:** `shopkart.service`  
> **Reverse proxy:** Nginx  
> **Database:** MySQL 8.4  
> **Runtime:** Node.js 26  
> **Application URL used in the lab:** `http://shopkart-vm.local`

## 1. Project goals

The goal of this project is to practise the work involved in operating a small Linux application server:

- Prepare and secure an Ubuntu VM.
- Create a dedicated, non-login application account.
- Configure SSH key-based access and a host firewall.
- Install Node.js and run the application with systemd.
- Configure Nginx as a reverse proxy.
- Install MySQL and connect the application to a database.
- Automate database backups and health checks.
- Rotate application operational logs.
- Practise diagnosing and recovering service failures.

## 2. Architecture

```mermaid
flowchart TB
    U["Browser / curl client"] -->|HTTP :80| N["Nginx reverse proxy"]
    N -->|127.0.0.1:3000| A["Node.js Shopkart app"]
    A -->|TCP 127.0.0.1:3306| D[("MySQL: shopkart_db")]
    S["systemd: shopkart.service"] -. manages .-> A
    C["Cron"] --> B["MySQL backup script"]
    B --> BK[("/var/backups/shopkart/")]
    C --> H["Health-check script"]
    H --> A
    L["logrotate"] --> LOG["Shopkart health / backup logs"]
```

### Request flow

1. A client requests `http://shopkart-vm.local`.
2. Nginx listens on port `80`.
3. Nginx proxies the request to the Node.js application at `127.0.0.1:3000`.
4. The Node.js application connects to MySQL at `127.0.0.1:3306`.
5. MySQL serves the `shopkart_db` database.

The Node.js app is bound to loopback (`127.0.0.1`), so the application port is not intended to be exposed directly to the network. Nginx is the public HTTP entry point in this lab.

## 3. Environment and components

| Component | Configuration |
|---|---|
| VM hostname | `shopkart-web` |
| Operating system | Ubuntu 26.04.1 LTS |
| Timezone | `Asia/Kolkata` |
| Node.js | v26.14.0 |
| npm | 11.21.3 |
| Application path | `/opt/shop-app` |
| Runtime account | `appuser` |
| systemd unit | `shopkart.service` |
| Node.js listen address | `127.0.0.1:3000` |
| Nginx site name | `shopkart-vm.local` |
| Nginx HTTP port | `80` |
| MySQL database | `shopkart_db` |
| MySQL listen address | `127.0.0.1:3306` |
| App environment file | `/etc/shopkart/shopkart.env` |
| Backup directory | `/var/backups/shopkart/` |

Versions and addresses above describe the lab environment at the time it was built; they may differ if the project is recreated later.

## 4. Completed work — Chapter 9 task tracker

| Task | Work | Status |
|---|---|---|
| 1 | VM hostname, timezone, base packages, and time synchronization | Complete |
| 2 | Dedicated application user and SSH security | Complete |
| 3 | UFW firewall rules | Complete |
| 4 | Node.js installation and systemd application service | Complete |
| 5 | Nginx reverse proxy | Complete |
| 6 | MySQL installation and Node.js database integration | Complete |
| 7 | Automated MySQL backup script, retention, and Cron schedule | Configured; manual backup and restore tested. First scheduled 1 PM run still needs observation. |
| 8 | Five-minute application/database health check with Cron | Complete; scheduled Cron executions observed |
| 9 | Logrotate for Shopkart health and backup logs | Complete; dry run and forced rotation tested |
| 10 | Three deliberate Break & Fix exercises | Complete; all three services recovered |

### Task 1 — VM baseline

- Hostname: `shopkart-web`
- Timezone: `Asia/Kolkata`
- Chrony installed, enabled, and active.
- Time synchronization checked.

Useful checks:

```bash
hostnamectl
timedatectl
systemctl status chrony --no-pager
```

### Task 2 — Application user and SSH security

A dedicated system account is used to run the application:

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin appuser
```

The account is intended for running the service, not interactive login. It does not have sudo privileges. The application directory is owned by `appuser`.

SSH was configured for key-based access. Root SSH login was disabled, password authentication was disabled, and public-key authentication was retained. The effective SSH configuration was checked and the SSH daemon configuration test passed.

Useful checks:

```bash
id appuser
getent passwd appuser
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

### Task 3 — UFW firewall

UFW was configured with default-deny incoming and allow-outgoing policies. The lab allows SSH, HTTP, and HTTPS:

```bash
sudo ufw status verbose
```

Expected allowed ports:

- `22/tcp` — SSH
- `80/tcp` — HTTP
- `443/tcp` — HTTPS

### Task 4 — Node.js and systemd

Node.js 26 was installed from the NodeSource APT repository. The application lives in `/opt/shop-app` and is run as `appuser`.

The systemd unit is `/etc/systemd/system/shopkart.service`:

```ini
[Unit]
Description=Shopkart Node.js Application
After=network.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/shop-app
EnvironmentFile=/etc/shopkart/shopkart.env
ExecStart=/usr/bin/node /opt/shop-app/server.js
Restart=always
RestartSec=5
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

Useful commands:

```bash
sudo systemctl daemon-reload
sudo systemctl enable shopkart
sudo systemctl start shopkart
sudo systemctl status shopkart --no-pager
sudo journalctl -u shopkart -n 50 --no-pager
```

### Task 5 — Nginx reverse proxy

Nginx listens on port 80 for `shopkart-vm.local` and forwards requests to Node.js on `127.0.0.1:3000`.

The site configuration is `/etc/nginx/sites-available/shopkart`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name shopkart-vm.local;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The enabled site is linked from `/etc/nginx/sites-enabled/shopkart`.

Useful commands:

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo systemctl reload nginx
curl -i http://shopkart-vm.local/
```

For the local lab hostname to resolve from the host machine, the host's hosts file was configured to point `shopkart-vm.local` to the VM address. That host-side mapping is specific to this lab and should be adjusted if the VM address changes.

### Task 6 — MySQL integration

MySQL 8.4 was installed and the application database was created:

- Database: `shopkart_db`
- Application account: `shopkart_user`
- Table: `products`

The `products` table schema:

```sql
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2)
);
```

The application account was granted only the required data permissions on `shopkart_db.*`:

- `SELECT`
- `INSERT`
- `UPDATE`
- `DELETE`

The Node.js app uses the `mysql2` package and reads its database connection settings from `/etc/shopkart/shopkart.env`.

Example environment-file structure (use your own secret locally; do not commit real credentials):

```ini
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=shopkart_user
DB_PASSWORD=REPLACE_WITH_YOUR_LOCAL_SECRET
DB_NAME=shopkart_db
```

The environment file is restricted to `root:appuser` with mode `640`. The directory `/etc/shopkart` is restricted to `root:appuser`. The MySQL public key used by the app is stored at `/etc/shopkart/mysql-public-key.pem` with restricted permissions.

The `/db-test` endpoint runs a database query and returns the database name, connectivity result, and server time. It was tested directly and through Nginx.

Useful checks:

```bash
sudo systemctl status mysql --no-pager
sudo mysql -e "SHOW DATABASES;"
curl -i http://127.0.0.1:3000/db-test
curl -i http://shopkart-vm.local/db-test
```

### Task 7 — Automated MySQL backups

Backup script:

`/usr/local/sbin/shopkart-backup.sh`

The script:

- Uses `mysqldump` with `--single-transaction`, `--routines`, `--triggers`, and `--events`.
- Writes timestamped SQL backups to `/var/backups/shopkart/`.
- Uses `umask 077` so new backup files are private.
- Removes matching backup files older than the configured age threshold (`find ... -mtime +6`).
- Removes a partial backup file if the dump fails.

Cron entry in root's crontab:

```cron
0 13 * * * /usr/local/sbin/shopkart-backup.sh >> /var/log/shopkart-backup.log 2>&1
```

This schedules a daily backup at 13:00 VM local time, provided the VM is running and Cron is active. Cron does not automatically catch up a job missed while the VM is powered off.

Manual backup and a restore test to a temporary database were successful. The first scheduled 13:00 run was not yet observed when this documentation was prepared, so verify it after the scheduled time:

```bash
sudo tail -n 20 /var/log/shopkart-backup.log
sudo ls -lh /var/backups/shopkart/
```

### Task 8 — Automated health check

Script:

`/usr/local/sbin/shopkart-health-check.sh`

It calls `http://127.0.0.1:3000/db-test` and appends a timestamped success or failure line to `/var/log/shopkart-health.log`.

Root Cron entry:

```cron
*/5 * * * * /usr/local/sbin/shopkart-health-check.sh
```

The script was run manually and succeeded. Cron executions were observed at five-minute intervals.

Useful checks:

```bash
sudo tail -n 20 /var/log/shopkart-health.log
sudo systemctl status cron --no-pager
sudo crontab -l
```

### Task 9 — Logrotate

Configuration:

`/etc/logrotate.d/shopkart`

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

This rotates both Shopkart logs daily, retains seven rotated files, compresses older rotations, tolerates a missing backup log, and creates the new log with mode `0640` and owner/group `root:adm`.

Useful checks:

```bash
sudo logrotate -d /etc/logrotate.d/shopkart
sudo logrotate -f -v /etc/logrotate.d/shopkart
ls -l /var/log/shopkart-*
```

`-d` performs a debug/dry run; `-f` forces a rotation and should be used carefully.

### Task 10 — Three deliberate Break & Fix exercises

All three failures were intentionally introduced inside the VM and recovered.

| Exercise | Controlled failure | Observed symptom | Recovery |
|---|---|---|---|
| Node.js | `sudo systemctl stop shopkart` | Port 3000 connection refused; Nginx returned 502 | `sudo systemctl start shopkart` |
| Nginx | `sudo systemctl stop nginx` | Port 80 connection refused | `sudo systemctl start nginx` |
| MySQL | `sudo systemctl stop mysql` | `/db-test` returned HTTP 500 and `Database query failed` | `sudo systemctl start mysql` |

Nginx configuration was also checked with `sudo nginx -t`, which passed. After each recovery, the relevant service and application path were tested again. The user confirmed that all three recovered successfully.

---

## 5. Common operational commands

```bash
# Application service
sudo systemctl status shopkart --no-pager
sudo systemctl restart shopkart
sudo journalctl -u shopkart -n 50 --no-pager

# Nginx
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo systemctl reload nginx

# MySQL
sudo systemctl status mysql --no-pager
sudo mysql

# End-to-end application checks
curl -i http://127.0.0.1:3000/db-test
curl -i http://shopkart-vm.local/db-test

# Cron and scheduled jobs
sudo systemctl status cron --no-pager
sudo crontab -l

# Backup and health logs
sudo ls -lh /var/backups/shopkart/
sudo tail -n 30 /var/log/shopkart-health.log
sudo tail -n 30 /var/log/shopkart-backup.log

# Logrotate
sudo logrotate -d /etc/logrotate.d/shopkart
```

## 6. Security and repository hygiene

Before pushing this project to a public GitHub repository:

- **Do not commit** `/etc/shopkart/shopkart.env`, database passwords, private SSH keys, or other secrets.
- Do not put real passwords in README examples, screenshots, shell history excerpts, or committed configuration files.
- Keep private key files outside the repository.
- Use placeholders in documentation and provide a separate example environment file only if it contains no secrets.
- Keep the runtime account unprivileged and avoid granting it interactive login or sudo access.
- Keep MySQL bound to loopback for this single-VM lab unless a deliberate, secured remote database design is introduced.
- Review `git status` and inspect staged files before every commit.

Suggested `.gitignore` additions:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
*.sql
*.sql.gz
*.log
node_modules/
```

Review these patterns against the actual repository before committing. Do not ignore public certificates or sample files that are intentionally part of the project.

## 7. Suggested repository structure

This is a suggested documentation layout; adapt it to the files that actually exist in your repository.

```text
shopkart-capstone/
├── README.md
├── app/
│   └── server.js
├── docs/
│   ├── task-01-vm-baseline.md
│   ├── task-02-users-and-ssh.md
│   ├── task-03-ufw-firewall.md
│   ├── task-04-nodejs-systemd.md
│   ├── task-05-nginx-reverse-proxy.md
│   ├── task-06-mysql-integration.md
│   ├── task-07-mysql-backups.md
│   ├── task-08-health-check.md
│   ├── task-09-logrotate.md
│   └── task-10-break-fix.md
└── .gitignore
```

Only include directories and files that you have actually added. The live server configuration files are under `/etc`, `/usr/local/sbin`, and `/var`; they are not automatically part of the Git repository.

## 8. Git workflow

Run these commands on the **host machine**, from your existing repository directory, after copying this README into the repository as `README.md` and reviewing the files:

```bash
cd ~/shopkart-capstone
git status
git diff
git add README.md docs/
git diff --cached
git commit -m "docs: document Shopkart DevOps capstone"
git push origin main
```

If your default branch is not `main`, use the actual branch name. If you have not created the `docs/` directory yet, add only the paths that exist.

Do not run these Git commands inside the VM unless that VM is intentionally your Git working environment.

## 9. Current project status and next verification

The core deployment and all three failure-recovery exercises are complete. The backup script and daily 13:00 Cron schedule are configured; the manual backup and restore test passed. The first scheduled 13:00 backup still needs to be observed in the backup log and directory.

A useful final operational check is to verify that the VM is running, all three services are active, the HTTP endpoint succeeds, and the scheduled backup has appeared:

```bash
sudo systemctl is-active shopkart nginx mysql cron
curl -i http://127.0.0.1:3000/db-test
curl -i http://shopkart-vm.local/db-test
sudo tail -n 20 /var/log/shopkart-backup.log
sudo ls -lh /var/backups/shopkart/
```

---

**Project:** Shopkart DevOps Capstone  
**Focus:** Linux administration, systemd, Nginx, Node.js, MySQL, Cron, backups, logrotate, and troubleshooting.
