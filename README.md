# Tailscale Exit Node Homelab (Proxmox + Debian)
This project documents the deployment of a secure VPN exit node using Tailscale running in a Debian container on a home Proxmox server. The system allows trusted devices to route internet traffic securely through my home network when connected to untrusted networks such as public Wi-Fi.

## Overview

This project documents the deployment of a **secure personal VPN using Tailscale** hosted inside a **Debian container on a Proxmox server**.

The goal of this project was to create a **secure way to access the internet from untrusted networks (public Wi-Fi, Airbnb networks, etc.)** while routing traffic through my trusted home network.

By configuring a **Tailscale exit node**, all internet traffic from my laptop and iPhone can be securely tunneled through my home network.

This project demonstrates practical experience with:

- VPN technologies
- WireGuard-based networking
- Linux server administration
- Proxmox virtualization
- Secure remote connectivity

---

# Network Architecture

```
Public WiFi / Untrusted Network
        │
        │
        ▼
Laptop / iPhone
(Tailscale Client)
        │
Encrypted WireGuard Tunnel
        │
        ▼
Home Network
        │
        ▼
Proxmox Server
(Debian Container)
Running Tailscale Exit Node
        │
        ▼
Internet
```

Traffic flow:

1. Client connects to public Wi-Fi  
2. Tailscale establishes an encrypted tunnel
3. Traffic routes through the **home exit node**  
4. Internet traffic exits through the home network  

This prevents the public network from seeing or intercepting traffic.

---

# Hardware Used

| Device | Purpose |
|------|------|
| Old HP Laptop | Dedicated Proxmox server |
| Proxmox VE | Virtualization platform (type 1 hypervisor) |
| Debian Container | Hosts Tailscale |
| New Dell Laptop / iPhone | Tailscale clients |

---

# Software Stack

| Software | Purpose |
|------|------|
| Proxmox VE | Type 1 Hypervisor for running containers |
| Debian 13 | Lightweight server OS |
| Tailscale | WireGuard-based mesh VPN |
| WireGuard | Encryption protocol used by Tailscale |

---

# Why Tailscale?

Tailscale was chosen because it provides:

- Secure mesh networking
- NAT traversal without port forwarding
- Automatic key management
- WireGuard encryption
- Easy multi-device connectivity

Unlike traditional VPN servers, **Tailscale does not require opening ports on the router**.
This is extremely beneficial to me due to the risks involved in opening my home ports to the internet.
Instead I can establish a secure connection, while still keeping my home network much more secure.

---

# Installing Proxmox

Proxmox was installed on my old HP laptop to serve as a lightweight home server.

Benefits:

- Ability to run multiple containers and virtual machines
- Efficient resource usage
- Web management interface
- Easy networking configuration

Once installed, a **Debian container** was created to host Tailscale.

---

# Creating the Debian Container

Inside Proxmox:

1. Create new container
2. Select Debian template
3. Assign resources:

```
CPU: 1 core
RAM: 256MB
Swap: 128MB
Disk: 8GB
```

4. Enable networking  
5. Start container  

---

# Installing Tailscale

Inside the Debian container:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Start Tailscale:

```bash
tailscale up
```

This generates a login URL.

Authenticate the device through the browser.

---

# Enabling Exit Node

To allow the container to act as an exit node:

```bash
tailscale up --advertise-exit-node
```

Then approve the exit node in the **Tailscale admin console**.

---

# Enabling IP Forwarding

Exit nodes require IP forwarding.

Enable it inside the container:

```bash
echo 'net.ipv4.ip_forward = 1' >> /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' >> /etc/sysctl.conf

sysctl -p
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

Output should be:

```
net.ipv4.ip_forward = 1
```

---

# Allowing TUN Device (Proxmox)

I ran into an issue where the Tailscale server was not properly coming online.
For Tailscale to work properly, the container must have access to the **TUN device**.

Inside the Proxmox container configuration:

```
features: nesting=1
```

And allow:

```
/dev/net/tun
```

---

# Connecting Client Devices

Install Tailscale client software on:

- Laptop
- iPhone

Login using the same account used on the container.

Devices automatically join the **tailnet**.

---

# Using the Exit Node

On the client device:

1. Open Tailscale
2. Select **Exit Node**
3. Choose the Debian container (named 'tailscale')

All traffic will now route through my home network.

---

# Verifying Traffic Routing

Confirm the VPN is active by checking the public IP.

Example:

```bash
curl ifconfig.me
```

The IP returned should match the **home network public IP**, not the public Wi-Fi network.
Some websites, like https://whatsmyip.com/, show the location of the IP as well, so this can be a good indicator if it's working as well.

---

# Set the HP Laptop Proxmox Server to not turn off when lid is closed

Finally, to allow the laptop to run without the laptop sleeping when the screen is closed, we want to ensure the settings are set to not sleep.

Edit the logind configuration:

```
nano /etc/systemd/logind.conf
```

Find or add these lines:

```
HandleLidSwitch=ignore
HandleLidSwitchDocked=ignore
```

Then restart logind:

```
systemctl restart systemd-logind
```

This should enable the server to constantly stay on, even if the server's screen is closed.

---

# Security Benefits

Using a personal exit node provides:

- End-to-end encrypted traffic
- Protection on public Wi-Fi
- Prevention of packet sniffing
- DNS protection
- Private access to home network resources

Even if the network owner monitors traffic, they only see encrypted packets.

---

# Future Improvements

Possible enhancements to this homelab:

- Add **Pi-hole for DNS filtering on my home network**
- Add **Prometheus / Grafana monitoring** for gaining useful insights as well as alerts
- Implement **subnet routing** so I can access my home network resources without having the tailscale client installed on every device
- Deploy **multiple containers in Proxmox**
- Implement **network segmentation**

---

# Key Networking Concepts Demonstrated

This project demonstrates hands-on experience with:

- VPN architecture
- WireGuard tunneling
- NAT traversal
- Linux networking
- Exit nodes
- Secure remote connectivity
- Virtualization using Proxmox

---

# Skills Demonstrated

- Linux system administration
- Network security fundamentals
- VPN configuration
- Virtualization
- Troubleshooting networking issues
- Secure remote connectivity design

---

# Lessons Learned

During this project I learned:

- How mesh VPNs differ from traditional VPN servers
- How exit nodes route internet traffic
- How to configure IP forwarding
- How to install and configure Proxmox and use it to create VMs and Containers
- How Proxmox containers interact with network devices
- How WireGuard-based VPNs operate

---

# Repository Purpose

This repository serves as documentation for my **home networking and security lab environment**, where I experiment with infrastructure and security tools.

Through this and other projects, I aim to expand my networking and cybersecurity knowledge while gaining hands-on experience working with real-world technologies.

---

# Author

**Robert Hollinger**

IT Professional | Networking | Cybersecurity | Homelab Enthusiast
