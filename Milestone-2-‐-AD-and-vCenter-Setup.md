# Milestone 2 - AD and vCenter Setup

## Overview
Set up Active Directory Domain Controller and VMware vCenter Server. Lots of waiting for updates and installations.

## Deliverbales
1. Deliverable 1.  SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With your session show the logged in user, their primary ad groups, and the A records for your primary zone similar to the screenshot below

![preview5](https://github.com/user-attachments/assets/ca09e2a1-6439-4b09-9d38-bd6a70e35994)

2. Deliverable 2.  Provide a Screenshot that shows your current vCenter summary, including version (your’s should show an 8.X version)

![preview7](https://github.com/user-attachments/assets/c4d0d963-e780-48d2-9102-902be48e6b0f)

3. Deliverable 3.  Provide a screenshot showing your named domain administrator login in the upper right of the vCenter UI.

![preview8](https://github.com/user-attachments/assets/e7d215ac-560d-4015-80b8-b939eb9dba80)

![preview9](https://github.com/user-attachments/assets/c4bd1a8f-1bdd-45fe-ae40-f73e33227063)

---

## Step 1: Upload ISOs to Datastore

- Went to ESXi datastore browser
- Uploaded Windows Server 2019 and VCSA 8.0 ISOs to ISOs folder

![preview](https://github.com/user-attachments/assets/aac784d1-0043-4d6d-9c4d-5b51c3cb70b7)

---

## Step 2: DC1-dylan Build

### Initial VM Setup
- Created new VM: DC1-dylan
- 2 CPUs, 6-8GB RAM, 60-80GB thin disk
- Attached Server 2019 ISO
- Started on VMNetwork 

### Sysprep Prep
- At password screen, hit `Ctrl+Shift+F3` to enter audit mode
- This lets me configure the system before generalizing it for cloning
- Didn't set admin password yet

### Updates & Configuration
- Opened PowerShell, ran `sconfig`
- Installed all Windows updates (had to restart multiple times)
- Set updates to Manual after finishing
- Set timezone to Eastern
- Installed VMware Tools from ESXi
- Installed OpenSSH Server for remote access

![preview1](https://github.com/user-attachments/assets/2428fb52-0714-4a42-9968-5b643e677f50)


### Active Directory Setup

**Network Config:**
- IP: 10.0.17.4/24
- Gateway: 10.0.17.2
- Hostname: DC1-dylan

**Install ADDS:**
```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

```

![preview2](https://github.com/user-attachments/assets/6f2236f2-0764-4c23-af1c-67d924813d63)

**Create Domain:**
```powershell
Install-ADDSForest -DomainName "dylan.local"
```
- Automatically restarts after promotion

**Created Users & DNS Records:**
- Domain admin: dylan-adm
- Added to Domain Admins and Enterprise Admins groups

DNS A Records created:

![preview4](https://github.com/user-attachments/assets/df49dd17-971e-43e0-a855-e0959c0eaec0)

- fw-01 → 10.0.17.2
- mgmt-01 → 10.0.17.100
- vcenter → 10.0.17.3
- super4 → 192.168.3.204
- dc-01 → 10.0.17.4

Made sure PTR records were created too.

---

## Step 3: vCenter Installation

### Prep Work
- Verified time sync between ESXi, DC, and mgmt-01
- Set ESXi to use pool.ntp.org
- Added vcenter.dylan.local to /etc/hosts on mgmt-01
- Tested `nslookup vcenter.dylan.local`

### Stage 1 Deployment
Mounted VCSA ISO on mgmt-01:
```bash
cd /media/username/VMware\ VCSA/vcsa-ui-installer/lin64
./installer
```

![preview6](https://github.com/user-attachments/assets/aca74ab2-7a34-4627-8701-df9b228c86ca)

**Settings:**
- Target: super4.dylan.local
- VM name: vcenter
- Size: Small (not Tiny!)
- Datastore: datastore1-super4, thin disk
- Network: 350-Internal
- IP: 10.0.17.3/24
- Gateway: 10.0.17.2
- DNS: 10.0.17.4
- FQDN: vcenter.dylan.local

### Update vCenter
- Went to https://vcenter.dylan.local:5480
- Logged in as root
- Updated to latest 8.0.x version
- Waited through "no healthy upstream" message after update (normal)

### Initial Config
- Created datacenter: SYS350
- Added super4.dylan.local as host

---

## Step 4: SSO Integration

### Join AD Domain
- In vCenter: Administration → SSO → Configuration
- Clicked JOIN AD
- Used dylan-adm credentials
- Rebooted vCenter using VAMI (port 5480)

### Set Default Identity Source
- After reboot, set dylan.local as default identity source

### Add Domain Admins
- Went to Global Permissions
- Added Domain Admins group with Administrator role
- Made sure to select dylan.local domain from dropdown
