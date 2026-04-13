This Lab will be expanding the network and it's structure by achieving segmentation. There will be a secondary firewall set up in order to separate the adminstrative side from the production side. 



## wks01 Configuration

# Add wks01 to SEC350-02-LAN via Proxmox

# Create named user
Utilize Windows+r
 - Type lusrmgr.msc to enter the users and groups management panel
- Create a new user with your name, and make sure password never expires.
 - Add the user to the group "Administrators"
<img width="697" height="289" alt="image" src="https://github.com/user-attachments/assets/4cf88a03-a047-425e-9223-2f915c7e59a6" />

# Hostname
Go to Windows, System, Rename this PC, and change it to wks01-riley, and restart the VM.

# Network Configuration

Go to Control Panel, Network and Internet, Network and Sharing Center, Ethernet Properties, IPv4, Properties

Change to the following:
- IP Address: 172.16.150.50
- Subnet Mask: 255.255.255.0
- Gateway & DNS: 172.16.150.2

## Deliverable #1:
Show changes made to wks01:
<img width="414" height="336" alt="image" src="https://github.com/user-attachments/assets/cc6180a6-7d58-4ffe-913f-4e1b4ed63746" />


## Create Source Rule 30 for NAT FROM MGMT to WAN
Add a new management network that sits behind fw-mgmt and connects to fw01's LAN interface. Rule 30 is needed in order to connect MGMT to the internet.

# Configure NAT
```
configure 
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address 172.16.200.0/28 
set nat source rule 30 translation address masquerade
commit 
save
```
<img width="705" height="412" alt="image" src="https://github.com/user-attachments/assets/e0c60470-806a-4e6e-8677-e882b6578ed9" />

## Configure DNS Forwarding
```
configure
set service dns forwarding listen-address 172.16.200.2 
set service dns forwarding allow-from 172.16.200.0/28 
commit 
save
```
<img width="470" height="193" alt="image" src="https://github.com/user-attachments/assets/09a02558-b549-419b-b646-0d7f0557413b" />

