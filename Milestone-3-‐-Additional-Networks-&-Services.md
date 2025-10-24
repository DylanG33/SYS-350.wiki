# Milestone 3 - Multi-Network Infrastructure

Added MGMT and DMZ networks to create proper network segmentation. Built web server in DMZ and backup server in MGMT network. Configured pfSense firewall rules to control traffic flow between networks.

**Deliverables:**
- Deliverable 1: Video showing web01 and backup01 with internet access, firewall rules blocking DMZ→LAN/MGMT, and MGMT accessing web01 webpage
- Deliverable 2: Tech journal with network setup and firewall configurations

## Network Overview

| Network | Subnet | Gateway |
|---------|--------|---------|
| LAN | 10.0.17.0/24 | 10.0.17.2 |
| MGMT | 10.0.19.0/24 | 10.0.19.2 |
| DMZ | 10.0.18.0/24 | 10.0.18.2 |

**Firewall Rules:**
- ✅ MGMT → Internet, DMZ, LAN
- ✅ DMZ → Internet only
- ✅ LAN → DMZ
- ❌ DMZ → MGMT/LAN (blocked)
- ✅ WAN → DMZ (ports 80/443 only)

## Creating Virtual Networks

### Added MGMT and DMZ Networks in vSphere
- Created vSwitch0 port groups for new networks
- MGMT network on port group 2
- DMZ network on port group 1
- Both configured as standard vSwitches

<img src="https://github.com/user-attachments/assets/67660112-835d-4f07-8867-8f0a54619efd" />


### Connected Networks to pfSense
- Powered off pfSense VM
- Added network adapter → Connected to MGMT
- Added network adapter → Connected to DMZ
- Powered on pfSense
- Now pfSense has 4 interfaces: WAN, LAN, DMZ, MGMT

## Configuring pfSense Interfaces

### Assigned and Configured Interfaces
Console into pfSense → Verified ping to 8.8.8.8 working

Interfaces configured:
```
WAN  → vmx1 → 192.168.3.14/24
LAN  → vmx2 → 10.0.17.2/24
DMZ  → vmx3 → 10.0.18.2/24
MGMT → vmx0 → 10.0.19.2/24
```

<img src="https://github.com/user-attachments/assets/4c2b996e-0016-4034-b9c7-5ed06dbf9fd0" />


Verified in Web GUI at https://10.0.17.2 → Interfaces → Assignments

## Creating web01 (DMZ)

### VM Setup
- Name: web01-dylan
- OS: Ubuntu Server 22.04
- CPUs: 1
- RAM: 2GB
- Disk: 20GB thin
- Network: DMZ (10.0.18.0/24)
- Installed with OpenSSH server

### Network Configuration

Configured network using Ubuntu's local machine network settings GUI:
- IP Address: 10.0.18.10
- Subnet Mask: 255.255.255.0 (/24)
- Gateway: 10.0.18.2
- DNS: 10.0.18.2, 8.8.8.8

Applied settings and restarted network

### Installed Apache Web Server

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```

Created custom webpage:

```bash
sudo nano /var/www/html/index.html
```

Simple HTML content:
```html
this is dylans web server on DMZ finally yayyy
```

Tested locally:

<img src="https://github.com/user-attachments/assets/3ceb6234-35af-4fb5-a24d-9255d014397a" />


## Creating backup01 (MGMT)

### VM Setup
- Name: backup01-dylan
- OS: Ubuntu Server 22.04
- CPUs: 1
- RAM: 2GB
- Disk: 20GB thin
- Network: MGMT (10.0.19.0/24)
- Installed with OpenSSH server

### Network Configuration

Configured network using Ubuntu's local machine network settings GUI:
- IP Address: 10.0.19.10
- Subnet Mask: 255.255.255.0 (/24)
- Gateway: 10.0.19.2
- DNS: 10.0.19.2, 8.8.8.8

Applied settings and restarted network

Tested connectivity - successful pings to gateway and internet.

## Firewall Configuration

### DMZ Interface Rules
Firewall → Rules → DMZ

**Rule 1 - Block DMZ to MGMT (TOP):**
- Action: Block
- Protocol: IPv4 *
- Source: DMZ net
- Destination: MGMT net
- Description: blocking DMZ to MGMT

**Rule 2 - Block DMZ to LAN:**
- Action: Block
- Protocol: IPv4 *
- Source: DMZ net
- Destination: LAN net
- Description: blocking DMZ to LAN

**Rule 3 - Allow DMZ to Any:**
- Action: Pass
- Protocol: IPv4 *
- Source: *
- Destination: *

**Important:** Block rules are at the TOP of the list for proper priority!

<img src="https://github.com/user-attachments/assets/b56156d3-20af-4442-bcc8-f02b6d6c06fa" />


### WAN Interface Rules
Firewall → Rules → WAN

**Allow HTTP/HTTPS to DMZ:**
- Action: Pass
- Protocol: IPv4 TCP
- Source: *
- Destination: DMZ net
- Destination Port: 80-443
- Description: allowing HTTP to DMZ


<img src="https://github.com/user-attachments/assets/3ba7b601-9fa5-47a0-839c-c8d7d88d53d7" />


### MGMT and LAN Rules
- MGMT has default allow all rule
- LAN has default allow all rule
- Both can access DMZ without restriction

## Testing

### Internet Access from DMZ

**From web01:**
```bash
ping 8.8.8.8
# Successful - 0% packet loss
```

### DMZ Blocked from MGMT/LAN

**From web01:**
```bash
ping 10.0.19.10   # backup01 on MGMT - FAILED ✓
ping 10.0.17.4    # dc-01 on LAN - FAILED ✓
ping 8.8.8.8      # Internet - SUCCESS ✓
```

All pings to MGMT and LAN networks timed out (100% packet loss).
Internet access works correctly.

<img src="https://github.com/user-attachments/assets/7dcdcf38-90e8-4207-b5eb-a3bba13fc626" />


### MGMT Can Access DMZ

**From mgmt01:**
went to 10.0.18.10 on mgmt01-dylan

<img src="https://github.com/user-attachments/assets/c421dcfe-94b1-4804-954e-857587492c40" />


