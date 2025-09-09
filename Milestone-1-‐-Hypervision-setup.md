**Link to clear and organized Deliverables:** https://docs.google.com/document/d/1en6QFKsnei63yJRhiZpeRCEjKTZ-HZVV8wU8Evmz6rY/edit?usp=drivesdk 

**_Note that due to not enough screenshots while setting this up initially, I had to use some screenshots (only in the tech journal) from the lab setup guide, my Deliverables are all mine though and are linked above_**

# Initial Install of ESXi on Super4 Server
## USB
1. Download RUFUS on your computer and format the disk to default using it (create a bootable ESXI USB)
2. Plugged my ESXI USB into my micro sever which is super4 for me 
3. Accessed my server via the IPMI IP Address and logged in with my credentials that I found in my email 
4. I spammed f11 like my life depended on it and selected the USB to boot from 
<img width="423" height="217" alt="image" src="https://github.com/user-attachments/assets/11be1675-650c-40bf-b666-a2843c653409" />

## iKVM Install
* Download using most of the defaults and then configure your static IP and DNS with the assignments
> 1. Configure IPv4 first (using assignments)
> 2. Configure DNS second (using super4 and assignments)
> 3. Change hostname
* After your screen should look similar to this:
<img width="278" height="186" alt="image" src="https://github.com/user-attachments/assets/70936a12-3a73-4a64-85c1-1dd000dbb974" />

## Data stores 
* I only had one drive so if had had two this is not the guide or notes that you should follow
**Pretty simple steps:**
1. Renamed the data store to datastore-super4
2. Create an ISO folder 
3. From there cyber share folder upload copies of Ubuntu and Pfsense 
*should look like this:
<img width="973" height="471" alt="image" src="https://github.com/user-attachments/assets/33cebc8d-cc09-4e59-a513-10d2759554f1" />

## Creating 350-Internal Switch
* In the ESXi dashboard add a virtual switch called 350-Internal with MTU set as 1500 like this:
> <img width="445" height="206" alt="image" src="https://github.com/user-attachments/assets/10bebbc4-3fad-46c3-be44-0959e1fbdbea" />

Also create a port group name 350-internal and under virtual switch add the new one you just created. In the end it should look similar to this (this is Ryan’s):
<img width="727" height="224" alt="image" src="https://github.com/user-attachments/assets/1d4d22a6-9fa7-4c3f-8f87-22cfc4482554" />


# Opening and Configuring the VMs
**This was the hardest part for me because it took me a while to correctly setup and install VMs in the ISO folder**

## Pfsense
1. Locate the create or configure new VM button on your ESXi dashboard 
2. Select create new fresh VM
3. Select the Pfsense file from the ISO folder and install with the following:
> * ESXi7 Compatibility 
> * FreeBSD 64-bit 12th+
> * 1cpu, 2GiB RAM, 8gb disk
> * THIN provision the disk (assume this going forward unless otherwise specified)
	^Drop down the hard disk when creating the VM, select thin provisioning

**And then …**

> * 2 Network Cards, 1st for the VM Network and 2nd for the 350-Internal 

### Configure the Firewall for Pfsense
* set WAN to vmx0 and LAN to vmx1
* set as the following:
* WAN/em0 (vmx0) 
* static ip of 192.168.3.41/24 <(This is Ryan’s IP, use yours from network assignments)
* gateway of 192.168.3.250 
* LAN/em1 (vmx1) 
* static ip of 10.0.17.2/24 
* no on dhcp just yet..

## MGMT-01 (Ubuntu)
1. Start off creating the VM the same as last time except use the following install selections:
> * Can be your favorite linux distribution, I prefer xubuntu 
> * Call it mgmt-01 or something similar
> * Make it beefy, 5GiB ram, 2CPU, 30GiB Thin Disk 
> * Put it on VMNetwork for Installation!
> * Minimal Installation
> * Make accounts generic (like champuser) 

### MGMT-01 Network Configure
**Note Now we can put this on 350-Internal network** 
* IP Address of 10.0.17.100/24 
* Gateway is 10.0.17.2 
* DNS is also 1.1.1.1 

## Pfsense (again)
* loaded up https://10.0.17.2 in my web on MGMT-01 to access the setup wizard and changed the following values:
> * Hostname: pfX, where X is your super number 
> * Domain: yourname.local 
> * Primary DNS Server: 1.1.1.1 
> * Uncheck Unblock RFC1918 Private Networks 
> * Secure your admin password 

After all was said and done I check I was connected tot he internet by pinging 8.8.8.8 and ran ```ip a | grep inet```





