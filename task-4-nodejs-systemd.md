# Task 4 --- Node.js Application and systemd Service

## Objective

Install Node.js on the Shopkart VM, run the application under a
dedicated non-login system account, and configure systemd to start and
restart it automatically.

## Environment

-   VM: `shopkart-capstone` (`shopkart-web`)
-   Application directory: `/opt/shop-app`
-   Runtime user/group: `appuser`
-   Node.js executable: `/usr/bin/node`
-   Application port: `3000`
-   Listen address: `127.0.0.1`

## 1. Install Node.js

Node.js was installed from the NodeSource APT repository. Its signing
key was stored at `/etc/apt/keyrings/nodesource.gpg`, and the repository
entry was:

``` text
deb [arch=amd64 signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_26.x nodistro main
```

Install and verify:

``` bash
sudo apt update
sudo apt install nodejs -y
node -v
npm -v
which node
```

Versions recorded during setup: Node.js `v26.14.0`, npm `11.21.3`,
executable `/usr/bin/node`.

## 2. Create the runtime account

The application runs as a system account without an interactive login
shell:

``` bash
sudo useradd --system --create-home --shell /usr/sbin/nologin appuser
```

The application directory `/opt/shop-app` is owned by `appuser`.

## 3. Application

File: `/opt/shop-app/server.js`

``` javascript
const http = require("http");

const PORT = 3000;

const server = http.createServer((req, res) => {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Welcome to Shopkart Server!");
});

server.listen(PORT, "127.0.0.1", () => {
    console.log(`Shopkart running on port ${PORT}`);
});
```

Check syntax:

``` bash
sudo -u appuser node --check /opt/shop-app/server.js
```

The app was manually tested as `appuser` with
`sudo -u appuser node /opt/shop-app/server.js`. From another VM
terminal, `curl http://127.0.0.1:3000` returned
`Welcome to Shopkart Server!`. Stop the manual process with `Ctrl+C`
before starting the service.

## 4. systemd service

File: `/etc/systemd/system/shopkart.service`

``` ini
[Unit]
Description=Shopkart Node.js Application
After=network.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/shop-app
ExecStart=/usr/bin/node /opt/shop-app/server.js
Restart=always
RestartSec=5
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

### Key settings

-   `Description`: Human-readable service description.
-   `After=network.target`: Orders service startup after the network
    target; it does not guarantee that every network connection is
    ready.
-   `Type=simple`: systemd considers the service started when it
    launches the configured process.
-   `User` and `Group`: Run Node.js as the restricted `appuser`, not
    root.
-   `WorkingDirectory`: Sets the application's working directory.
-   `ExecStart`: Command used to start the app.
-   `Restart=always`: Restart the app if its process exits.
-   `RestartSec=5`: Wait five seconds before restarting.
-   `Environment`: Sets `NODE_ENV=production`.
-   `WantedBy=multi-user.target`: Allows the service to start during
    normal system boot when enabled.

## 5. Enable and verify

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now shopkart.service
sudo systemctl status shopkart.service
curl http://127.0.0.1:3000
```

Expected response: `Welcome to Shopkart Server!`

View recent logs:

``` bash
sudo journalctl -u shopkart.service -n 20
```

## 6. Restart and reboot tests

The Node.js process was stopped during testing. systemd restarted it,
and the service returned to `active (running)`, confirming the restart
policy.

The VM was rebooted with `sudo reboot`. After reconnecting,
`sudo systemctl status shopkart.service` showed the service active and
running, confirming startup persistence.

## Outcome

-   Node.js installed from NodeSource.
-   Application runs under the restricted `appuser` account.
-   systemd manages the application lifecycle.
-   The app restarts after process exit and starts after VM reboot.
-   The app listens on `127.0.0.1:3000`.

## Security note

The application listens only on loopback, so it is not directly exposed
to the network. Nginx is the public-facing web server and reverse proxy
(Task 5).
