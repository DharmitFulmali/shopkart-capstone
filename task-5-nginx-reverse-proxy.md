# Task 5 --- Nginx Reverse Proxy

## Objective

Install and configure Nginx as a reverse proxy for the Shopkart Node.js
application. Nginx accepts HTTP requests on port `80` and forwards them
to Node.js at `127.0.0.1:3000`.

## Environment

-   VM: `shopkart-capstone` (`shopkart-web`)
-   VM IP: `10.97.0.154`
-   Hostname: `shopkart-vm.local`
-   Site configuration: `/etc/nginx/sites-available/shopkart`
-   Enabled link: `/etc/nginx/sites-enabled/shopkart`
-   Node.js upstream: `http://127.0.0.1:3000`

## 1. Install Nginx

``` bash
sudo apt update
sudo apt install nginx -y
nginx -v
sudo systemctl status nginx
```

Nginx was installed and confirmed running.

## 2. Create the Shopkart virtual host

Create `/etc/nginx/sites-available/shopkart`:

``` nginx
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

### Key directives

-   `listen 80` and `listen [::]:80`: Accept HTTP on IPv4 and IPv6.
-   `server_name`: Select this virtual host for requests to
    `shopkart-vm.local`.
-   `location /`: Match requests for the site.
-   `proxy_pass`: Forward requests to the Node.js app.
-   `proxy_http_version 1.1`: Use HTTP/1.1 for the upstream connection.
-   `proxy_set_header Host`: Pass the original hostname.
-   `X-Real-IP`: Pass the client IP address.
-   `X-Forwarded-For`: Pass forwarded client IP information.
-   `X-Forwarded-Proto`: Pass the original request scheme.

## 3. Enable the site

``` bash
sudo ln -s /etc/nginx/sites-available/shopkart /etc/nginx/sites-enabled/
```

The default Nginx site was left enabled. Requests matching
`shopkart-vm.local` are handled by the Shopkart virtual host.

## 4. Test and reload

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

Reload only after `nginx -t` reports a successful configuration test.

## 5. Configure name resolution on the host

On the host Ubuntu machine, add this line to `/etc/hosts`:

``` text
10.97.0.154 shopkart-vm.local
```

Existing host entries for other learning projects were preserved.

Verify from the host:

``` bash
getent hosts shopkart-vm.local
```

Expected address: `10.97.0.154`.

## 6. Test from the host

``` bash
curl http://shopkart-vm.local
```

Expected response:

``` text
Welcome to Shopkart Server!
```

The same URL can be opened in a browser: `http://shopkart-vm.local`.

## 7. Troubleshooting: default Nginx page appeared

Initially, a request to `shopkart-vm.local` returned the default Nginx
welcome page. The Shopkart site configuration still had:

``` nginx
server_name shopkart.local;
```

Because this did not match the requested hostname, Nginx selected the
default site.

The `server_name` line was corrected to:

``` nginx
server_name shopkart-vm.local;
```

Then the configuration was tested and Nginx reloaded:

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

The next host request returned `Welcome to Shopkart Server!`, confirming
that the correct virtual host handled the request.

## Request flow

``` text
Host browser or curl
        |
        | http://shopkart-vm.local
        v
Host /etc/hosts resolves name to 10.97.0.154
        |
        v
Shopkart VM — Nginx, port 80
        |
        | Reverse proxy
        v
Node.js — 127.0.0.1:3000
        |
        v
Welcome to Shopkart Server!
```

## Outcome

-   Nginx installed and running on the VM.
-   Dedicated Shopkart virtual host configured.
-   Requests forwarded to Node.js on localhost.
-   Host resolves `shopkart-vm.local` to the VM IP.
-   Default Nginx site remains enabled for unmatched hostnames.
-   Host request returns the Shopkart application response.

## Security note

Node.js listens on `127.0.0.1:3000`; Nginx handles incoming HTTP on port
`80` and forwards requests internally. The VM firewall allows ports
`22`, `80`, and `443`. Port `3000` does not need to be opened to the
network.
