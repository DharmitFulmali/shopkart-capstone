# Shopkart — Linux & DevOps Capstone

A hands-on DevOps project focused on deploying and managing a Node.js application on an Ubuntu Linux server.

The goal is to build a production-style deployment environment while learning Linux administration, networking, security, automation, monitoring, and troubleshooting.

## Project Environment

- **Host OS:** Ubuntu 22.04 LTS
- **Virtualization:** Multipass with QEMU
- **Server OS:** Ubuntu 26.04 LTS
- **VM hostname:** `shopkart-web`
- **Application:** Shopkart (Node.js)
- **Web server:** Nginx
- **Database:** MySQL
- **Process management:** systemd
- **Networking:** Firewalld, nftables, Docker networking

## Initial Infrastructure Setup

A dedicated Multipass virtual machine was created to host the application. During initial setup, the VM encountered networking problems that prevented it from obtaining a working network configuration and accessing the internet.

Instead of bypassing the issue with broad firewall changes, the network configuration was investigated step by step.

## Challenges & Troubleshooting

### 1. Multipass VM DHCP Issue

**Problem:**

The VM was unable to obtain an IP address during startup. DHCP Discover packets were visible, but no DHCP Offer was received.

**Investigation:**

- Inspected the Multipass virtual network bridge.
- Checked the dnsmasq process and its permissions.
- Investigated access to the DHCP lease and host configuration files.
- Reviewed the host's Firewalld configuration.

**Resolution:**

- Corrected the required ACL permissions for the dnsmasq process.
- Created a dedicated Firewalld zone for the Multipass bridge.
- Allowed DHCP traffic on UDP port 67.
- Assigned the Multipass bridge to the dedicated zone.

The VM subsequently obtained the IP address `10.97.0.154`.

### 2. VM Internet Connectivity and DNS Issue

**Problem:**

Although the VM could reach its default gateway, it could not access external IP addresses, resolve domain names, or access websites over HTTPS.

**Investigation:**

- Verified the VM's routing table and default gateway.
- Checked DNS requests to the Multipass gateway.
- Inspected Firewalld zone and policy configuration.
- Investigated Docker's nftables-based forwarding rules.
- Identified that Docker's FORWARD chain could drop traffic before the Firewalld forwarding policy processed it.

**Resolution:**

A narrowly scoped networking configuration was implemented:

- Allowed DNS traffic on TCP and UDP port 53 in the Multipass zone.
- Added a Firewalld forwarding policy between the Multipass and public zones.
- Configured source-specific masquerading for the VM subnet.
- Added scoped forwarding and return-traffic rules in Docker's `DOCKER-USER` chain.
- Created a small helper script and systemd service to restore the forwarding rules.

The configuration was designed to avoid disabling the host firewall, enabling global masquerading, or disturbing existing Docker containers and networks.

### 3. Chrony Time Synchronization Issue

**Problem:**

Chrony was running, but no NTP sources were available and the system clock was not synchronized.

**Investigation:**

The NTP pool configuration was present, but DNS had been unavailable when Chrony initially started.

**Resolution:**

After restoring DNS and internet connectivity, Chrony was restarted inside the VM.

NTP sources became available, and the clock successfully synchronized.

## Final Networking Verification

The following checks were completed:

| Verification                       | Result     |
| ---------------------------------- | ---------- |
| VM gateway connectivity            | Passed     |
| DNS resolution                     | Passed     |
| Internet connectivity              | Passed     |
| HTTPS access                       | Passed     |
| Chrony synchronization             | Passed     |
| Host Docker service                | Active     |
| Existing running Docker containers | Unaffected |
| Multipass forwarding helper        | Active     |
| nftables forwarding rules          | Verified   |

## Troubleshooting Approach

The networking issues were investigated using terminal diagnostics, configuration inspection, and assistance from AI tools, including ChatGPT and Claude.

The process focused on understanding the existing system before applying changes:

1. Inspect the current configuration.
2. Identify the actual failure point.
3. Review proposed changes and their potential impact.
4. Apply only narrowly scoped changes.
5. Verify the result with real connectivity tests.
6. Preserve existing host services and configurations.

## Upcoming Implementation Tasks

- [ ] Create a dedicated deployment user.
- [ ] Configure SSH key authentication.
- [ ] Configure UFW and server access rules.
- [ ] Deploy the Node.js application.
- [ ] Configure systemd service management.
- [ ] Set up Nginx as a reverse proxy.
- [ ] Install and configure MySQL.
- [ ] Implement automated database backups.
- [ ] Configure health checks and log rotation.
- [ ] Perform deliberate failure and recovery exercises.
- [ ] Document architecture and deployment procedures.

## Project Objective

Build a complete, documented Linux server deployment environment and demonstrate practical DevOps skills through real infrastructure setup, automation, troubleshooting, and recovery.
