# Firewall Security Setup – Shopkart Capstone

## 1. What this setup is for

A firewall acts like a security gate for a server. It controls which network connections are allowed to reach the server and which are blocked.

For this project, we configured UFW (Uncomplicated Firewall) inside the `shopkart-web` virtual machine.

The goal is to allow only the connections needed to manage the server and serve the website:

- SSH on port `22` – for administrator access.
- HTTP on port `80` – for normal website traffic.
- HTTPS on port `443` – for secure website traffic.

Incoming connections to other ports are blocked by default.

## 2. First, we checked the existing firewall setup

Before making changes, we inspected the VM to avoid enabling a firewall without understanding its current state.

| Check | Result |
|---|---|
| UFW status | Inactive |
| Firewalld service | Inactive |
| nftables ruleset | No rules were displayed |
| Existing UFW custom rules | None |

We also inspected UFW's default configuration in `/etc/default/ufw`:

```text
IPV6=yes
DEFAULT_INPUT_POLICY="DROP"
DEFAULT_OUTPUT_POLICY="ACCEPT"
DEFAULT_FORWARD_POLICY="DROP"
```

In simple terms:

- `IPV6=yes`: UFW manages IPv6 traffic as well as IPv4.
- `DEFAULT_INPUT_POLICY="DROP"`: Incoming connections are blocked unless an allow rule exists.
- `DEFAULT_OUTPUT_POLICY="ACCEPT"`: Outgoing connections are allowed by default.
- `DEFAULT_FORWARD_POLICY="DROP"`: Traffic passing through the VM to another network is blocked by default.

We checked the SSH listening port and confirmed it was `22`.

## 3. Firewall rules added

We added the following rules before enabling UFW:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

What these rules mean:

| Port | Protocol | Purpose | Why it is allowed |
|---|---|---|---|
| 22 | TCP | SSH | Allows the administrator to connect to the VM |
| 80 | TCP | HTTP | Allows visitors to reach the website over HTTP |
| 443 | TCP | HTTPS | Allows visitors to reach the website securely over HTTPS |

The rules were checked with:

```bash
sudo ufw show added
```

The output confirmed all three rules were present.

## 4. Enabling the firewall

After confirming that SSH port `22` was allowed, we enabled UFW:

```bash
sudo ufw enable
```

UFW reported:

```text
Firewall is active and enabled on system startup
```

This means the firewall is active now and is configured to start automatically when the VM starts.

## 5. Final firewall status

We verified the configuration with:

```bash
sudo ufw status verbose
```

The important parts of the output were:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
```

The rules are present for both IPv4 and IPv6.

## 6. Why the new SSH connection still worked

After enabling UFW, we opened a fresh SSH connection from the host computer:

```bash
ssh -i ~/.ssh/id_ed25519_shopkart -o IdentitiesOnly=yes ubuntu@10.97.0.154
```

The connection succeeded.

This worked because we allowed incoming TCP traffic on port `22` before enabling the firewall.

There are two separate checks involved:

1. **Firewall check:** Is the network connection allowed to reach the SSH service? UFW allows port `22`.
2. **SSH authentication check:** Is the person connecting allowed to sign in? SSH checks whether the connecting user has a matching approved key.

Allowing port `22` does not mean everyone can log in. It only allows the connection to reach the SSH service. The SSH key is still required for the configured account.

## 7. A simple way to understand the rules

Think of the VM as an office building:

- Port `22` is the entrance used by the administrator.
- Port `80` is the entrance for normal website visitors.
- Port `443` is the entrance for secure website visitors.
- Other incoming entrances remain closed unless we deliberately allow them.

This reduces the number of network services that can be reached from outside the VM.

## 8. Current outcome

The firewall task is complete:

- [x] Checked the existing UFW, Firewalld and nftables state.
- [x] Checked UFW's default policies.
- [x] Confirmed the SSH port was `22`.
- [x] Added an allow rule for SSH before enabling the firewall.
- [x] Added allow rules for HTTP and HTTPS.
- [x] Enabled UFW.
- [x] Confirmed incoming traffic is denied by default and outgoing traffic is allowed.
- [x] Confirmed the three required ports are allowed for IPv4 and IPv6.
- [x] Tested a fresh SSH connection after enabling the firewall.

## 9. Useful lesson

A firewall controls which network connections can reach a service. It does not replace the service's own login security.

For example, allowing SSH port `22` lets a connection reach SSH, but the user must still pass SSH authentication. In this project, that means using the approved SSH key.

Keeping the firewall rules limited to the ports the server needs is one way to reduce unnecessary network access.
