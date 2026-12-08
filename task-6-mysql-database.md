# Chapter 9 — Task 6: MySQL Database Integration

**Project:** Shopkart Capstone  
**Environment:** Ubuntu 26.04 VM (`shopkart-web`)  
**Application:** Node.js  
**Database:** MySQL 8.4  
**Driver:** `mysql2@3.26.1`  
**Status:** Completed and verified

## 1. Goal and architecture

We connected the Shopkart Node.js application to MySQL, created a restricted database account, configured systemd to provide database settings, troubleshot authentication, and verified a real SQL query through Nginx.

```text
Host / Browser
     |
     v
Nginx :80
     |
     v
Node.js :3000
     |
     v
mysql2 driver
     |
     v
MySQL :3306
     |
     v
shopkart_db
```

Nginx receives the request, Node.js handles it, MySQL runs the query, and Node.js returns the result.

## 2. Install and verify MySQL

MySQL is a database management system: it stores and retrieves application data such as products, customers, and orders.

```bash
sudo apt update
sudo apt install mysql-server -y
mysql --version
sudo systemctl status mysql
```

The MySQL service should show `active (running)`.

We opened the local administrator shell using:

```bash
sudo mysql
```

This worked without a MySQL password because the local MySQL `root` account uses `auth_socket`. MySQL checks the local operating-system identity for administrator access.

Inspect accounts:

```sql
SELECT user, host, plugin FROM mysql.user;
```

Remember: Linux users and MySQL users are separate account systems.

## 3. Create the database and application user

Inside the MySQL shell:

```sql
CREATE DATABASE shopkart_db;

CREATE USER 'shopkart_user'@'localhost'
IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';

GRANT SELECT, INSERT, UPDATE, DELETE
ON shopkart_db.*
TO 'shopkart_user'@'localhost';

SHOW GRANTS FOR 'shopkart_user'@'localhost';
```

Replace the password placeholder with the existing lab password.

The permissions mean:

| Permission | Meaning |
|---|---|
| SELECT | Read data |
| INSERT | Add data |
| UPDATE | Change data |
| DELETE | Delete data |

We did not grant `CREATE`, `DROP`, or administrative permissions. This follows the **principle of least privilege**: give an account only the permissions it needs.

## 4. Create a products table and test CRUD

```sql
USE shopkart_db;

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2)
);

SHOW TABLES;
```

Connect as the application user:

```bash
mysql -h 127.0.0.1 -P 3306 -u shopkart_user -p shopkart_db
```

Then practise:

```sql
-- Create
INSERT INTO products (name, price)
VALUES ('Laptop', 55000);

-- Read
SELECT * FROM products;

-- Update
UPDATE products
SET price = 53999.00
WHERE id = 1;

-- Delete
DELETE FROM products
WHERE id = 1;
```

CRUD means Create, Read, Update, and Delete. We tested all four operations. We also confirmed the application user could not create a table because it did not have the `CREATE` permission.

## 5. Check MySQL network listening

```bash
sudo ss -ltnp | grep 3306
```

Our VM showed MySQL listening on `127.0.0.1:3306` and `127.0.0.1:33060`.

- `3306`: standard MySQL protocol.
- `33060`: MySQL X Protocol.
- `127.0.0.1`: loopback address; MySQL was listening locally.

## 6. Install the Node.js MySQL driver

Node.js needs a driver to communicate with MySQL. We installed `mysql2`:

```bash
cd /opt/shop-app
sudo -u appuser npm install mysql2
npm ls mysql2 --depth=0
```

Installed version: `mysql2@3.26.1`.

We ran npm as `appuser` so the application dependencies were owned by the application account.

**Small troubleshooting lesson:** `npm ls mysql --depth=0` checks for a different package. The correct command is `npm ls mysql2 --depth=0`.

## 7. Create the environment file

We kept database settings out of `server.js`.

```bash
sudo mkdir -p /etc/shopkart
sudo chown root:appuser /etc/shopkart
sudo chmod 750 /etc/shopkart
sudo nano /etc/shopkart/shopkart.env
```

Contents:

```ini
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=shopkart_user
DB_PASSWORD=YOUR_DATABASE_PASSWORD
DB_NAME=shopkart_db
```

Set file ownership and permissions:

```bash
sudo chown root:appuser /etc/shopkart/shopkart.env
sudo chmod 640 /etc/shopkart/shopkart.env
```

The file is owned by root, readable by the `appuser` group, and inaccessible to other users.

### Important mistake: colon instead of equals

Initially, we accidentally used:

```text
DB_HOST:127.0.0.1
DB_USER:shopkart_user
```

Systemd environment files need `KEY=VALUE`, not `KEY:VALUE`. Because the variables were not loaded correctly, Node.js received an empty username and MySQL reported:

```text
Access denied for user ''@'localhost'
```

The database account and password were not the cause of that particular error. The environment variables had not been loaded as intended.

Verify without printing the password:

```bash
sudo awk -F= '{print $1 " = " (length($2) > 0 ? "SET" : "EMPTY")}' /etc/shopkart/shopkart.env
```

Expected:

```text
DB_HOST = SET
DB_PORT = SET
DB_USER = SET
DB_PASSWORD = SET
DB_NAME = SET
```

## 8. Tell systemd to load the environment file

The service file is:

```text
/etc/systemd/system/shopkart.service
```

It includes:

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

The important line is:

```ini
EnvironmentFile=/etc/shopkart/shopkart.env
```

It tells systemd to read the file and provide its variables to Node.js when starting the service. The application reads them using `process.env.DB_HOST`, `process.env.DB_USER`, and similar expressions.

Verify:

```bash
sudo systemctl show shopkart -p EnvironmentFiles
```

## 9. Configure the Node.js connection pool

The connection pool in `/opt/shop-app/server.js` uses the environment variables:

```javascript
const mysql = require("mysql2/promise");

const db = mysql.createPool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10
});
```

| Option | Meaning |
|---|---|
| `createPool()` | Creates reusable database connections |
| `host` | MySQL server address |
| `port` | MySQL port |
| `user` / `password` | Database login |
| `database` | Database to select |
| `waitForConnections` | Wait if all pool connections are busy |
| `connectionLimit` | Maximum connections in this pool |

We used `mysql2/promise` so database queries can use JavaScript `async` and `await`.

A connection pool avoids creating a completely new database connection for every request.

## 10. Troubleshooting the RSA public-key authentication error

This was the main technical issue in Task 6.

### The error

```text
Server requested authentication using caching_sha2_password,
which needs the server's RSA public key.
```

### What it means

Our MySQL account used the `caching_sha2_password` authentication plugin. Node.js was connecting over TCP without TLS. During authentication, the `mysql2` driver needed the server's RSA public key to protect the password exchange.

The MySQL command-line client connected successfully, but that did not prove the Node.js driver would use the same authentication process or settings.

### Step A — Check the MySQL account

```bash
sudo mysql -NBe "SELECT user, host, plugin FROM mysql.user WHERE user='shopkart_user';"
```

We found:

```text
shopkart_user    localhost    caching_sha2_password
```

### Step B — Check the driver version

```bash
cd /opt/shop-app
npm ls mysql2 --depth=0
```

We found `mysql2@3.26.1`.

### Step C — Inspect MySQL's RSA and transport settings

```bash
sudo mysql -NBe "SHOW VARIABLES LIKE 'caching_sha2_password_public_key_path'; SHOW VARIABLES LIKE 'require_secure_transport';"
```

We found:

```text
caching_sha2_password_public_key_path    public_key.pem
require_secure_transport                 OFF
```

### Step D — Find the full public-key path

```bash
sudo mysql -NBe "SELECT CONCAT(@@datadir, @@caching_sha2_password_public_key_path);"
```

It returned:

```text
/var/lib/mysql/public_key.pem
```

### Step E — Check the file

```bash
sudo ls -l /var/lib/mysql/public_key.pem
```

The file existed, but the application ran as `appuser`. Although the file itself had read permission for other users, the parent MySQL data directory restricted access. Therefore, `appuser` could not reach it.

The application logged:

```text
EACCES: permission denied, open '/var/lib/mysql/public_key.pem'
```

`EACCES` means the operating system denied access.

### Step F — Copy the public key to the application configuration directory

We did not make the MySQL data directory accessible to the application. We copied the public key to `/etc/shopkart/` and gave the application group read access:

```bash
sudo systemctl stop shopkart

sudo install -o root -g appuser -m 640 \
/var/lib/mysql/public_key.pem \
/etc/shopkart/mysql-public-key.pem
```

Verify:

```bash
sudo ls -l /etc/shopkart/mysql-public-key.pem
```

Expected permissions:

```text
-rw-r----- 1 root appuser ... mysql-public-key.pem
```

Check that the application user can read it:

```bash
sudo -u appuser test -r /etc/shopkart/mysql-public-key.pem \
&& echo "Public key is readable by appuser"
```

### Step G — Configure mysql2 to use the trusted public key

We added this option to the connection pool in `server.js`:

```javascript
serverPublicKey: require("fs").readFileSync(
    "/etc/shopkart/mysql-public-key.pem",
    "utf8"
),
```

The relevant pool configuration became:

```javascript
const db = mysql.createPool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,

    serverPublicKey: require("fs").readFileSync(
        "/etc/shopkart/mysql-public-key.pem",
        "utf8"
    ),

    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10
});
```

This explicitly gives the driver the trusted public key needed for the authentication exchange.

### Is this path always required on a real server?

No. This exact path is specific to our VM and connection configuration.

It is used in our current arrangement: `mysql2`, `caching_sha2_password`, unencrypted TCP, and an explicitly supplied trusted RSA public key.

Other production configurations may use TLS. A properly configured TLS connection protects the password exchange, so this RSA public-key setting is generally unnecessary for that exchange. A local Unix-socket connection also has different authentication considerations.

The path `/etc/shopkart/mysql-public-key.pem` is not a universal MySQL path. It is where we chose to store a readable copy on this VM.

For production, use properly configured TLS where appropriate, and manage certificates, keys, and paths through deployment configuration. Do not copy or expose the server's private key. The public key is not a password, but the application must trust the correct server key.

## 11. Verify and start the application

Check JavaScript syntax:

```bash
sudo -u appuser node --check /opt/shop-app/server.js
```

No output means the syntax check passed.

Start and inspect the service:

```bash
sudo systemctl start shopkart
sudo systemctl status shopkart
sudo journalctl -u shopkart -n 20 --no-pager
```

Successful logs included:

```text
MySQL database connected successfully!
Shopkart running on port 3000
```

### Why did the service restart repeatedly?

Our systemd unit has:

```ini
Restart=always
RestartSec=5
```

If Node.js exits, systemd tries to start it again after five seconds. During troubleshooting, repeated startup failures caused repeated restart attempts.

When investigating a failure, stop the service temporarily:

```bash
sudo systemctl stop shopkart
```

Inspect the logs, identify the cause, make the smallest justified fix, and start it again after checking the configuration.

## 12. Add a real database-query endpoint

A successful connection at startup only proves Node.js can obtain a database connection. We also wanted to prove that the application could execute a SQL query.

We added this route to the HTTP server in `server.js`:

```javascript
const server = http.createServer(async (req, res) => {

    if (req.method === "GET" && req.url === "/db-test") {
        try {
            const [rows] = await db.query(
                "SELECT 1 AS db_connected, DATABASE() AS database_name, NOW() AS server_time"
            );

            res.writeHead(200, {
                "Content-Type": "application/json"
            });

            res.end(JSON.stringify({
                message: "Database query successful",
                result: rows[0]
            }));

        } catch (error) {
            console.error("Database query failed:", error.message);

            res.writeHead(500, {
                "Content-Type": "application/json"
            });

            res.end(JSON.stringify({
                error: "Database query failed"
            }));
        }

        return;
    }

    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Welcome to Shopkart Server!");
});
```

The SQL query is:

```sql
SELECT
    1 AS db_connected,
    DATABASE() AS database_name,
    NOW() AS server_time;
```

- `1 AS db_connected`: confirms the query ran.
- `DATABASE()`: returns the selected database name.
- `NOW()`: returns the MySQL server's current date and time.

The endpoint returns JSON on success and HTTP 500 if the query fails.

## 13. Final verification

### Test directly inside the VM

```bash
curl -i http://127.0.0.1:3000/db-test
```

We received HTTP `200 OK` and JSON containing:

```json
{
  "message": "Database query successful",
  "result": {
    "db_connected": 1,
    "database_name": "shopkart_db",
    "server_time": "2026-12-08T06:17:28.000Z"
  }
}
```

### Test through Nginx from the host

On host Ubuntu:

```bash
curl -i http://shopkart-vm.local/db-test
```

We received HTTP `200 OK`, with the Nginx server header and the same successful database result.

This verified the complete flow from the host, through Nginx and Node.js, to MySQL.

## 14. Troubleshooting quick reference

| Error or symptom | Cause discovered | What to check or do |
|---|---|---|
| `Access denied for user ''` | Environment variables were not loaded because the file used colons instead of equals | Check `/etc/shopkart/shopkart.env`; use `KEY=VALUE` |
| RSA public-key retrieval error | Driver needed the trusted public key for this authentication setup | Inspect MySQL authentication settings and configure the trusted key |
| `EACCES` reading `/var/lib/mysql/public_key.pem` | `appuser` could not traverse the MySQL data directory | Copy the public key to `/etc/shopkart/` with restricted read access |
| `npm ls mysql --depth=0` shows empty | Wrong package name checked | Run `npm ls mysql2 --depth=0` |
| Hostname does not resolve inside VM | Hostname entry was added on host Ubuntu, not inside the VM | Test on the host or use an explicit Host header for a local Nginx test |
| Service repeatedly restarts | Node.js exits and systemd has `Restart=always` | Stop the service temporarily and inspect its logs |

## 15. Useful commands for revision

```bash
# MySQL version
mysql --version

# MySQL service status
sudo systemctl status mysql

# Open MySQL administrator shell
sudo mysql

# Inspect MySQL user and authentication plugin
sudo mysql -NBe "SELECT user, host, plugin FROM mysql.user;"

# Inspect database grants
sudo mysql -e "SHOW GRANTS FOR 'shopkart_user'@'localhost';"

# Check MySQL listening ports
sudo ss -ltnp | grep 3306

# Check installed Node.js driver
cd /opt/shop-app
npm ls mysql2 --depth=0

# Check environment variable names without revealing values
sudo awk -F= '{print $1 " = " (length($2) > 0 ? "SET" : "EMPTY")}' /etc/shopkart/shopkart.env

# Check systemd environment file reference
sudo systemctl show shopkart -p EnvironmentFiles

# Check application syntax
sudo -u appuser node --check /opt/shop-app/server.js

# Restart application
sudo systemctl restart shopkart

# Inspect application status
sudo systemctl status shopkart

# Inspect recent application logs
sudo journalctl -u shopkart -n 20 --no-pager

# Follow application logs live
sudo journalctl -u shopkart -f

# Test database query directly through Node.js
curl -i http://127.0.0.1:3000/db-test

# Test database query through Nginx from host Ubuntu
curl -i http://shopkart-vm.local/db-test
```

## 16. Important concepts to remember

| Term | Simple meaning |
|---|---|
| Database | Organised storage for application data |
| Database server | Software that manages databases |
| SQL | Language used to work with relational databases |
| MySQL client | Program used to connect to MySQL |
| MySQL driver | Allows Node.js to communicate with MySQL |
| CRUD | Create, Read, Update, Delete |
| Authentication | Checking who is connecting |
| Authorization | Checking what the connected user can do |
| Environment variable | A configuration value provided to a process |
| Connection pool | A group of reusable database connections |
| TCP | A network communication method |
| RSA public key | A key used to protect password exchange in this authentication setup |
| TLS | Encryption that protects data sent between systems |
| systemd | Linux service manager |
| journalctl | Tool for reading systemd logs |
| Least privilege | Giving an account only the permissions it needs |
| `EACCES` | Operating system denied access to a file or directory |

## 17. Interview-ready questions and answers

**Q: Why create a separate MySQL user for the application?**  
I created a dedicated user instead of connecting as root. The application only needed to read, insert, update, and delete data, so I granted only those permissions.

**Q: Why use an environment file?**  
I kept database settings separate from application source code. Systemd loads the file when starting the application, and Node.js reads the values through `process.env`.

**Q: What is the difference between authentication and authorization?**  
Authentication checks who you are. Authorization checks what you are allowed to do.

**Q: Why install mysql2?**  
Node.js needs a driver to communicate with MySQL. I installed `mysql2` to create connections and execute SQL queries.

**Q: What is a connection pool?**  
A connection pool maintains reusable database connections. It avoids creating a new connection for every request.

**Q: Why did you encounter the RSA public-key error?**  
MySQL used `caching_sha2_password`, and our Node.js driver was connecting through TCP without TLS. The driver needed a trusted RSA public key to complete authentication. I configured the existing public key rather than changing the database account or authentication plugin.

**Q: Why copy the public key to `/etc/shopkart/`?**  
The application runs as `appuser`, which could not access the MySQL data directory. I copied the public key to the application configuration directory and gave the application group read access without changing permissions on the MySQL data directory.

**Q: How did you verify database connectivity?**  
I created a `/db-test` endpoint that executes a SQL query and returns the database name and server time. I tested it directly and through Nginx.

**Q: Why shouldn't an application use the MySQL root account?**  
The root account has administrative permissions. Using it for the application gives the application more access than it needs.

**Q: How do you troubleshoot a failed systemd application?**  
I inspect `systemctl status` and `journalctl` first, identify the actual error, and inspect the relevant configuration before making a change.

## 18. Task 6 completion checklist

- [x] Install MySQL Server
- [x] Verify MySQL service
- [x] Create `shopkart_db`
- [x] Create `shopkart_user`
- [x] Grant limited database permissions
- [x] Create products table
- [x] Practise CRUD operations
- [x] Verify MySQL listening address
- [x] Install `mysql2`
- [x] Create environment configuration
- [x] Configure systemd `EnvironmentFile`
- [x] Connect Node.js to MySQL
- [x] Troubleshoot environment-file formatting
- [x] Troubleshoot RSA public-key authentication
- [x] Configure trusted public-key access
- [x] Verify database connection at application startup
- [x] Execute SQL through `/db-test`
- [x] Test database endpoint through Nginx

**Final result:** Task 6 is complete. The Shopkart application can connect to MySQL and execute SQL queries through the Nginx reverse proxy.

## 19. Further reading

- MySQL 8.4 — Caching SHA-2 Authentication: https://dev.mysql.com/doc/refman/8.4/en/caching-sha2-pluggable-authentication.html
- MySQL 8.4 — Connection Options: https://dev.mysql.com/doc/refman/8.4/en/connection-options.html
- MySQL 8.4 — Creating SSL and RSA Keys: https://dev.mysql.com/doc/refman/8.4/en/creating-ssl-rsa-files-using-mysql.html
- mysql2 package: https://www.npmjs.com/package/mysql2

**End of Chapter 9 — Task 6: MySQL Database Integration**
