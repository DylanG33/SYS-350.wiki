# Milestone 7.1 - HyperV Linked Clones and Automation

## Creating the Parent Disk

### Setting Up Ubuntu Base VM
First I needed to create a base Ubuntu VM that would become the parent for linked clones.

VM specs:
- 2GB RAM
- 2 CPUs
- Connected to HyperV-WAN network
- Secure boot disabled (important for Linux VMs)

After the install finished, I ran a baseline script to get the VM configured with some basic software and settings. This makes sure all the clones start from the same baseline.

### Creating the Checkpoint
Once the VM was set up and powered off, I created a checkpoint. This is important because you need the VM in a clean state before making it read-only.

In Hyper-V Manager:
1. Right-click on ubuntu-dylan VM
2. Checkpoint
3. Named it "base"

I tested the checkpoint by booting the VM, creating a test file on the desktop, then restoring to the checkpoint. The file disappeared after restoring, which showed the checkpoint was working properly.
<img src="https://github.com/user-attachments/assets/70ff649c-4237-4bf4-ae0d-e38ab9613281" />

<img src="https://github.com/user-attachments/assets/3d08d4f9-c64a-4f52-8796-dd91a36eb3b4" />

### Making the Parent Disk Read-Only
This is the key step for linked clones. I had to find the actual VHD file for the ubuntu-dylan VM and make it read-only.

Found the VHD at: `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\ubuntu-dylan.vhdx`

Right-clicked the file > Properties > Attributes > Checked "Read-only"

**Deliverable 1:**
<img src="https://github.com/user-attachments/assets/bf56fbc6-4bc0-4b8c-8dbc-81de093f1f5f" />

## Creating the Child Disk (Linked Clone)

### Manual Differencing Disk Creation

In Hyper-V Manager:
1. Action > New > Hard Disk
2. Selected "Differencing" as the disk type
3. Named it `sonofubuntu.vhdx`
4. Set parent to the ubuntu-dylan.vhdx file

**[SCREENSHOT - New Virtual Hard Disk Wizard showing differencing disk creation]**

The differencing disk is tiny at first (like 260 MB) because it only stores the changes from the parent disk.

### Creating the VM with Existing Disk
Next I had to create a new VM that uses this differencing disk:

1. Action > New > Virtual Machine
2. Named it "sonofubuntu"
3. Generation 2
4. 5000 MB RAM
5. Network: LAN-INTERNAL
6. **Important:** Selected "Use an existing virtual hard disk" and pointed to sonofubuntu.vhdx
7. Finished the wizard

After creating it, I had to disable Secure Boot in the VM settings (Security > uncheck Secure Boot).

Started up the VM and it booted into the same Ubuntu install as the parent! But this is its own independent VM now - any changes I make only get written to the sonofubuntu.vhdx differencing disk.

**Deliverable 2:**
<img src="https://github.com/user-attachments/assets/8521d797-e14c-425c-b6dc-7352de4d9c74" />
<img src="https://github.com/user-attachments/assets/5bda9b3f-4392-4882-a281-4ad336c0fc3c" />

## PowerShell Automation

Okay so doing that manually sucked. Time to automate it with PowerShell.

### Basic PowerShell Commands (Deliverables 3-6)

First I practiced some basic Hyper-V PowerShell commands on the sonofubuntu VM:

**Deliverable 3 - Stop the VM:**
```powershell
Stop-VM -Name sonofubuntu
```

**Deliverable 4 - Take a checkpoint:**
```powershell
Checkpoint-VM -Name sonofubuntu -SnapshotName "snapshot1"
```

**Deliverable 5 - Start the VM:**
```powershell
Start-VM -Name sonofubuntu
```

**Deliverable 6 - Switch network:**
```powershell
Get-VMNetworkAdapter -VMName sonofubuntu | Connect-VMNetworkAdapter -SwitchName "LAN-INTERNAL"
```

<img src="https://github.com/user-attachments/assets/17128bca-2304-4146-b792-35f24a340211" />

These commands are pretty straightforward. The network switching one is a bit more complex because you have to pipe the Get-VMNetworkAdapter into Connect-VMNetworkAdapter.

### Automating Linked Clone Creation (Deliverable 7)

For this part I created a second base VM using a different OS, then wrote a PowerShell script to automate the whole linked clone process.

I won't go into detail on creating the second base VM since it's basically the same process as the Ubuntu one.

Here's my PowerShell automation script:

```powershell
$vmName = "sonofubuntu"

Write-Host "Stopping VM: $vmName..."
Stop-VM -Name $vmName
Write-Host "VM stopped successfully!"

Start-Sleep -Seconds 3

Write-Host "Creating checkpoint 'snapshot1'..."
Checkpoint-VM -Name $vmName -SnapshotName "snapshot1"
Write-Host "Checkpoint created successfully!"

Write-Host "Starting VM: $vmName..."
Start-VM -Name $vmName
Write-Host "VM started successfully!"

Start-Sleep -Seconds 5

Write-Host "Switching network from WAN to LAN..."
Get-VMNetworkAdapter -VMName $vmName | Connect-VMNetworkAdapter -SwitchName "LAN-INTERNAL"
Write-Host "Network switched successfully!"

Write-Host "`nAll tasks completed!"
```
<img src="https://github.com/user-attachments/assets/32d48f12-304b-483a-9ba7-99ca5460c348" />

<img width="825" height="376" alt="7-8" src="https://github.com/user-attachments/assets/ccd6fd88-f6c5-457f-994c-39314db36ac8" />

<img width="725" height="683" alt="7-9" src="https://github.com/user-attachments/assets/7c18146a-5fd6-45ae-a04b-e556ac044b98" />

Useful Hyper-V PowerShell commands I used:

```powershell
# VM power operations
Stop-VM -Name <vmname>
Start-VM -Name <vmname>

# Checkpoints
Checkpoint-VM -Name <vmname> -SnapshotName <name>
Get-VMCheckpoint -VMName <vmname>
Restore-VMCheckpoint -Name <checkpointname> -VMName <vmname>

# Network operations
Get-VMNetworkAdapter -VMName <vmname>
Connect-VMNetworkAdapter -VMName <vmname> -SwitchName <switchname>

# Disk operations (for linked clones)
New-VHD -ParentPath <parentpath> -Path <newpath> -Differencing

# VM creation
New-VM -Name <vmname> -MemoryStartupBytes <bytes> -Generation <1or2> -VHDPath <path>
```