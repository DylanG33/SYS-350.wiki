# Milestone 4 - Nested Virtualization and Templates

Set up nested ESXi hypervisors and created VM templates for rapid deployment. Templates allow for consistent VM creation with pre-configured settings using customization specifications.

**Deliverables:**
- Deliverable 1: DNS A records for nested1-3
- Deliverable 2: Screenshot showing 4 hypervisors in datacenter (1 physical + 3 nested)
- Deliverable 3: Successful cloning task for Ubuntu template deployment
- Deliverable 4: Cloning task and IP verification for Rocky template deployment
- Deliverable 5: Tech journal documenting technical steps and troubleshooting

## Part 1: Nested Virtualization

### Created DNS Records for Nested Hosts

Added DNS A records on DC-01:
- nested1 → 10.0.17.20
- nested2 → 10.0.17.30
- nested3 → 10.0.17.40

Also created corresponding PTR records in reverse lookup zone.

<img src="https://github.com/user-attachments/assets/6a5b38ea-00cb-40fb-ba5e-e917916feabc" />


Verified DNS with PowerShell:

```powershell
Get-DnsServerResourceRecord -ZoneName dylan.local -RRType A
```

<img src="https://github.com/user-attachments/assets/95b55dca-c2f9-4f88-a023-d9df644f9a99" />


### Deployed Nested ESXi VMs

Downloaded nested ESXi 8 OVA from X: drive.

**Workaround for OVA deployment:**
Since vCenter needs local file access but is only accessible from mgmt-01:
1. Uploaded OVA to ESXi datastore via ESXi web portal
2. Accessed mgmt-01, opened vCenter
3. Downloaded OVA from datastore browser to mgmt-01
4. Used "Deploy from OVF Template" with local file

**Deployment settings for nested1:**
- Selected local OVA file
- Name: nested1
- Folder: SYS350
- Host: super4.dylan.local
- Storage: Thin Provision (important!)
- Network: 350-Internal

**Network configuration:**
- IP: 10.0.17.40 (for nested3 shown)
- Netmask: 255.255.255.0
- Gateway: 10.0.17.2
- DNS: 10.0.17.4
- Domain: dylan.local

<img src="https://github.com/user-attachments/assets/5aea7a9c-085a-45c0-af04-6e0b4fd48e0b" />

Repeated process for nested2 and nested3 with their respective IPs.

### Configured vSwitch Security Settings

To enable nested virtualization networking:

Networking → 350-Internal → Edit Settings → Security

Changed settings:
- Promiscuous mode: Accept
- Forged transmits: Accept
- MAC address changes: Reject (left default)

This allows nested ESXi VMs to handle virtual network traffic.

### Added Nested Hosts to Datacenter

Added all 3 nested ESXi hosts to SYS350 datacenter in vCenter:
- nested1.dylan.local
- nested2.dylan.local  
- nested3.dylan.local

## Part 2: Templates

### Configured DHCP

Set up DHCP scope in pfSense for 350-MGMT network:
- Range: 10.0.19.50 - 10.0.19.200
- Gateway: 10.0.19.2
- DNS: 10.0.17.4

Could alternatively configure DHCP in AD, but pfSense was simpler for this use case.

### Created Ubuntu Template VM

**Initial VM setup:**
- Name: template-ubuntu (will convert to template later)
- OS: Ubuntu 22.04 Server
- Network: 350-MGMT
- Storage: Thin Provision
- RAM: 4GB (3GB+ to avoid installation crashes)
- Disk: 40GB

Downloaded Ubuntu ISO, uploaded to datastore, attached to CD/DVD.

**Installation:**
- Created deployer user during install
- Installed OpenSSH server
- Got DHCP address from pfSense

**Post-install configuration:**

```bash
sudo apt update
sudo apt install open-vm-tools -y
sudo apt install perl -y
sudo reboot
```

Rebooted to ensure vm-tools starts properly.

**Prepared for template:**
- Powered off VM
- Removed CD/ISO (set to "Host device")
- Took snapshot called "Base"

**Converted to template:**
Right-clicked VM → Template → Convert to Template

This creates a .vmtx file in datastore. Template VMs cannot be powered on or have snapshots managed.

### Created VM Customization Specification (Ubuntu)

Menu → VM Customization Specifications → New

**Ubuntu-22.04-Specification settings:**
- OS type: Linux
- Computer name: Ask User (Use Virtual Machine name)
- Domain name: dylan.local
- Time zone: America/New York
- Hardware clock: Set to UTC
- Network type: Custom (Prompt user)
- NIC1: IPv4 Prompt user, IPv6 Not used
- DNS: 10.0.17.4 (Primary)

<img src="https://github.com/user-attachments/assets/cb1c35e7-8056-409f-b8ce-4c304b2797a2" />

### Deployed Ubuntu VM from Template

Right-clicked template-dylan → New VM from This Template

**Clone options:**
- Selected "Customize the operating system"
- Chose Ubuntu-22.04-Specification

<img src="https://github.com/user-attachments/assets/810644d0-4e7b-436c-b44d-2c98294272de" />

**Settings:**
- Name: Ubuntu01-dylan
- Folder: SYS350
- Host: super4.dylan.local
- Datastore: datastore1-super4
- Guest OS customization: Ubuntu-22.04-Specification

<img src="https://github.com/user-attachments/assets/1148bd41-e3e5-49f7-a14f-e3eaf755aef4" />

Clicked Finish - cloning task started.

*I do want to point out that for this screenshot/deliverable I had to go into the task console because I am doing this tech journal a while after the actual assignment was complete but the dates are listed in the screenshot*

<img src="https://github.com/user-attachments/assets/3b04f651-774e-45b0-b6ce-592660b7dd23" />
<img src="https://github.com/user-attachments/assets/9c5d1ce3-e388-489f-9598-6e61197266d3" />

Powered on VM - received DHCP address and was accessible via SSH.

### Created Rocky Linux Template

**Created Rocky VM from ISO:**
- Name: template-rocky
- OS: Rocky Linux 8
- Network: 350-MGMT
- Storage: Thin Provision
- Created deployer user during installation

**Post-install:**

```bash
sudo dnf install open-vm-tools -y
sudo dnf install perl -y
sudo reboot
```

- Powered off, disconnected ISO
- Converted to Template

### Created VM Customization Specification (Rocky)

**Rocky8-Specification settings:**
- OS type: Linux
- Computer name: Ask User
- Domain: dylan.local
- Time zone: America/New York
- Network type: Custom
- NIC1: **Static - Manual** (allows setting IP during clone)
- DNS: 10.0.17.4

This spec allows setting both hostname and IP address when deploying.

### Deployed Rocky VM from Template

Deployed Rock01-dylan from template-rocky using Rocky8-Specification.

**Custom IP during deployment:**
- IP: 10.0.7.93
- Netmask: 255.255.255.0
- Gateway: 10.0.17.2

## ESXi Autostart Configuration

Configured VMs to automatically start when ESXi boots:

ESXi → Host → Configure → System → Autostart

**Startup order:**
1. pfsense (delay: 120s)
2. mgmt-01 (delay: 120s)
3. DC-01 (delay: 120s)
4. vcenter (delay: 120s)

Enabled "Start and stop with system" for each VM.

## Key Files and Concepts

**Template files:**
- `.vmtx` - Template file (cannot be powered on)
- `.vmdk` - Virtual disk files
- `.vmx` - VM configuration (for regular VMs)

**Customization specs:**
- Allow preset configurations during clone
- Can prompt for hostname, IP, or use automatic settings
- Different specs for DHCP vs Static IP deployments

**Thin provisioning:**
- Disk grows as data is written
- Saves datastore space
- Always use for templates and clones