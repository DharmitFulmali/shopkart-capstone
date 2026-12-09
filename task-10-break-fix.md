# Shopkart Capstone — Task 10: Three Break & Fix Exercises

**Date:** 9 December 2026  
**Environment:** Ubuntu VM `shopkart-capstone` (`shopkart-web`)  
**Project:** Shopkart  
**Scope:** All service stop/start exercises were performed inside the VM. No host services or configuration were changed.

## Objective

Practise diagnosing and recovering three common service failures in a Linux server:

1. Node.js application unavailable.
2. Nginx web server unavailable.
3. MySQL database unavailable.

The failures were deliberately introduced using `systemctl stop`. Each service was then started again and the user confirmed that it was working.

---

## Exercise 1 — Node.js application failure

### Healthy baseline

Before introducing the failure:

- `shopkart.service` was `active (running)`.
- Direct request to `http://127.0.0.1:3000/db-test` returned **HTTP 200 OK**.
- Request through `http://shopkart-vm.local/db-test` returned a successful database response.

### Introduce the failure

Inside the VM:

```bash
sudo systemctl stop shopkart
```

### Observed symptoms

- Direct request to port 3000 failed with:
  `curl: (7) Failed to connect to 127.0.0.1 port 3000`
- The first host-side Nginx request briefly showed the earlier successful response; a subsequent request returned **502 Bad Gateway**.

### Diagnosis

The Node.js service had been deliberately stopped. Nginx was still running, but its configured upstream application on `127.0.0.1:3000` was unavailable. This explains the Nginx 502 response.

### Recovery

Inside the VM:

```bash
sudo systemctl start shopkart
sudo systemctl status shopkart --no-pager
```

Verification:

```bash
curl -i http://127.0.0.1:3000/db-test
```

From the host:

```bash
curl -i http://shopkart-vm.local/db-test
```

**Result:** The user confirmed the service became active again and both application paths responded as before.

---

## Exercise 2 — Nginx failure

### Introduce the failure

Inside the VM:

```bash
sudo systemctl stop nginx
```

### Observed symptoms

`systemctl status nginx` showed:

```text
Active: inactive (dead)
```

The host-side website request failed with:

```text
curl: (7) Failed to connect to shopkart-vm.local port 80: Connection refused
```

### Diagnosis

Nginx was stopped, so nothing was listening for HTTP requests on port 80. The Node.js application was not deliberately stopped during this exercise.

The Nginx configuration was checked:

```bash
sudo nginx -t
```

Output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

This showed that the configuration syntax was valid; the issue was the stopped service, not a configuration syntax error.

### Recovery

Inside the VM:

```bash
sudo systemctl start nginx
sudo systemctl status nginx --no-pager
```

From the host:

```bash
curl -i http://shopkart-vm.local/db-test
```

**Result:** The user confirmed Nginx was working again and the website was accessible.

---

## Exercise 3 — MySQL database failure

### Introduce the failure

Inside the VM:

```bash
sudo systemctl stop mysql
```

### Observed symptoms

`systemctl status mysql` showed:

```text
Active: inactive (dead)
```

The direct application request:

```bash
curl -i http://127.0.0.1:3000/db-test
```

returned **HTTP 500 Internal Server Error**:

```json
{"error":"Database query failed"}
```

The request through Nginx returned the same application error:

```json
{"error":"Database query failed"}
```

### Diagnosis

MySQL was stopped. Node.js and Nginx were still able to respond, but the application's database query failed because the database service was unavailable.

### Recovery

Inside the VM:

```bash
sudo systemctl start mysql
sudo systemctl status mysql --no-pager
```

Check MySQL directly:

```bash
sudo mysql -e "SELECT VERSION();"
```

Verify the application directly and through Nginx:

```bash
curl -i http://127.0.0.1:3000/db-test
curl -i http://shopkart-vm.local/db-test
```

**Result:** The user confirmed that the database-backed application was working again.

---

## Troubleshooting summary

| Failure | Main symptom | Likely layer | Recovery |
|---|---|---|---|
| Node.js stopped | Direct port 3000 connection refused; Nginx 502 | Application service | `sudo systemctl start shopkart` |
| Nginx stopped | Port 80 connection refused | Web server / reverse proxy | `sudo systemctl start nginx` |
| MySQL stopped | `/db-test` returns HTTP 500 with database query error | Database service | `sudo systemctl start mysql` |

## Useful commands practised

```bash
# Inspect service state
sudo systemctl status SERVICE --no-pager

# Stop and start a service
sudo systemctl stop SERVICE
sudo systemctl start SERVICE

# Validate Nginx configuration
sudo nginx -t

# Test an HTTP endpoint and inspect response headers/status
curl -i URL

# Check MySQL directly
sudo mysql -e "SELECT VERSION();"
```

Replace `SERVICE` with `shopkart`, `nginx`, or `mysql` as appropriate.

## Key DevOps lessons

- Troubleshoot layer by layer: web server, application, and database.
- An Nginx **502 Bad Gateway** can indicate that its upstream application is unavailable; it does not automatically mean Nginx itself is down.
- **Connection refused** on port 80 can indicate that the web server is not listening.
- An application can still return HTTP responses while a downstream dependency such as MySQL is unavailable.
- Use `systemctl status` to inspect service state.
- Use `nginx -t` to validate Nginx configuration before starting or reloading it.
- After recovery, test both the service locally and the complete request path through Nginx.

## Completion

**Task 10 — Three deliberate Break & Fix exercises: COMPLETED.**

All three failures were deliberately reproduced and the corresponding services were restored. The user confirmed that the services and application were working again after recovery.
