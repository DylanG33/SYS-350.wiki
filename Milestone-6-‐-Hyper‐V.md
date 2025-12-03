# Milestone 6 - Hyper-V

## Overview
This week we switched from ESXi to Windows Server 2019 with Hyper-V. The main goal was to get Hyper-V running on our super servers, set up virtual switches, install Windows Admin Center, and get a pfSense firewall working with a Windows 11 VM behind it.

## Installing Windows Server 2019

### Creating Bootable USB
First thing I needed to do was make a bootable USB drive to install Windows Server 2019. I used Rufus on my workstation to create the bootable drive from the Windows Server 2019 ISO that was on the X: drive.

### Installing on Super Server
Using IPMI and the iKVM interface, I booted the super server from the USB drive. During the install process, I had to delete all the old ESXi partitions first - the installer showed a bunch of different partitions from ESXi and I just deleted all of them until I only had unallocated space left.

I selected Windows Server 2019 Datacenter (Desktop Experience) since we need the GUI to manage Hyper-V easily.

For the network settings:
- IP: My assigned host IP from the course sheet (192.168.3.154)
- Subnet: 255.255.255.0
- Gateway: 192.168.3.1
- DNS: 192.168.4.4 and 192.168.4.5

Important - I made sure NOT to enable DHCP on the server

After the install finished, I changed the hostname to SUPER1

## Installing Hyper-V Role

Once Server 2019 was up and running, I needed to install the Hyper-V role. I did this through Server Manager:
1. Opened Server Manager
2. Clicked "Add roles and features"
3. Selected "Hyper-V" from the roles list
4. Went through the wizard and let it install
5. Rebooted after installation

## Configuring Virtual Switches

This part was kind of confusing at first. I opened Hyper-V Manager and went to Virtual Switch Manager to create two switches:

### HyperV-WAN Switch
- Type: External
- Connected to: My physical ethernet adapter (Ethernet 8 on my super)
- This lets VMs connect to the outside network

There were a bunch of ethernet adapters listed and I had to figure out which one was actually my physical connection. I checked in Control Panel > Network Adapters and hovered over each one to see the description to find the right one.

### LAN-INTERNAL Switch
- Type: Internal network
- Not connected to physical adapter
- This is for the internal network behind the firewall

**Deliverable 1:**
<img width="722" height="693" alt="6-2" src="https://github.com/user-attachments/assets/88a1004d-4119-4227-a3e5-217c0097e7b9" />

## Installing Windows Admin Center

Windows Admin Center (WAC) is basically a web interface for managing Windows Server. Installing it was pretty straightforward:

1. Downloaded the installer from https://aka.ms/WACDownload
   - Had to mess with Internet Explorer security settings to let me download Chrome first since IE on Server is locked down by default
2. Ran the installer on the server
3. After install, I could access it by typing "Windows Admin Center" in the start menu or going to https://localhost:6516/

### Installing Extensions
Once WAC was running, I needed to install two extensions:
- Virtual machines and switches extension
- (Went to Extensions page and installed them)

**Deliverable 2:**
<img src="https://github.com/user-attachments/assets/8aa9990e-996e-4d9d-94b8-211a37d4fc7a" />

## Creating VMs

### VM1 - pfSense Firewall

Created the pfSense VM with these specs:
- Generation 1
- 2GB RAM
- Connected to pfSense ISO from X: drive
- Two network adapters:
  - One on HyperV-WAN (for internet connection)
  - One on LAN-INTERNAL (for internal network)
<img src="https://github.com/user-attachments/assets/0427f71e-4200-4c65-b8f2-ed7ebe2722a6" />

Important: I had to disable Secure Boot in the VM settings since pfSense isn't Windows. Found this under Settings > Security > Secure Boot disabled.

<img src="https://github.com/user-attachments/assets/edfe1b30-372d-4a23-91ac-3aeede98e27c" />

After creating the VM, I booted it up and went through the pfSense installation:
- Installed to the virtual hard disk
- Configured WAN interface (vtnet0) to get DHCP from campus network
- Configured LAN interface (vtnet1) with 10.0.5.1/24
- Enabled DHCP server on LAN to hand out addresses in 10.0.5.0/24 range

<img src="https://github.com/user-attachments/assets/cd04cc80-2348-4fbb-a653-c51277613e5a" />

### VM2 - Windows 11

Got the Windows 11 VM from the X: drive (it was a pre-made Hyper-V VM).

To import it:
1. Hyper-V Manager > Action > Import Virtual Machine
2. Selected the folder with the Windows 11 VM files
3. Chose "Copy the virtual machine" option

After importing, I had to change some settings:
- Set to Generation 2
- 2 CPUs
- 4GB RAM
- **Disabled Secure Boot** (Settings > Security)
- **Enabled TPM** (Settings > Security > Enable Trusted Platform Module)
- Changed network adapter to LAN-INTERNAL

<img src="https://github.com/user-attachments/assets/d7924b65-8287-41f8-b3f1-ad262e3c2f28" />

Started up the Windows 11 VM and it got an IP from the pfSense DHCP server (10.0.5.x range).

## Testing Connectivity

From inside the Windows 11 VM, I opened Command Prompt and tested connectivity:

```
ipconfig
```
Showed IP address 10.0.5.28 with gateway 10.0.5.2 (the LAN interface of pfSense)

```
ping 8.8.8.8
```

**Deliverable 3:**
<img src="https://github.com/user-attachments/assets/14d48e12-e44b-481e-87c8-144bb943be58" />
