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


## Deliverable #1:
Show changes made to wks01:
<img width="414" height="336" alt="image" src="https://github.com/user-attachments/assets/cc6180a6-7d58-4ffe-913f-4e1b4ed63746" />

## Deliverable #2:
<img width="702" height="460" alt="image" src="https://github.com/user-attachments/assets/7ef27432-7a1f-49ce-9e78-a9b797fdd9fd" />


## Configure fw-mgmt

In prior labs, we only had mgmt01 to utilize on the LAN. This mgmt firewall is going to separate the main LAN from production, this way if an attacker were to compromise the production network, they would be unable to access admin tools and servers.

# Add LAN and MGMT Interface
<img width="555" height="74" alt="image" src="https://github.com/user-attachments/assets/eedf2926-922d-4995-a117-97fe60928b61" />

Add LAN to net0
Add MGMT to net1

# Hostname

```
configure
set system host-name fw-mgmt-riley
commit 
save
exit
```

# Set Description & IP For Interfaces

MGMT SEC350-LAN = 172.16.150.3
FW01 LAN is 172.16.150.2

```
configure
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth1 description SEC350-MGMT
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
commit 
save
```

<img width="471" height="495" alt="image" src="https://github.com/user-attachments/assets/a9a99a6f-3834-4382-9695-a4b87ecc446e" />

# Gateway & DNS Config

Set the static route, name server on the FW01 LAN interface address, and set DNS forwarding so requests can make it from the management subnet and interface.

```
configure 

set protocols static route 0.0.0.0/0 next-hop 172.16.150.2 

set system name-server 172.16.150.2

set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system

commit
save
```
<img width="626" height="244" alt="image" src="https://github.com/user-attachments/assets/41a96ee8-224c-4373-bf87-d57f16a8e0b0" />

## Configure mgmt02

mgmt02 is a Windows server on mgmt network, and uses the mgmt interface for GW and DNS.

Make sure it is added to the MGMT interface in Proxmox.

# Named User & Hostname
Refer to the wks01 configuration at the top for this:

#Network Config:
<img width="320" height="315" alt="image" src="https://github.com/user-attachments/assets/777a9901-f8fa-4aef-8b02-5f9c7e688e70" />

## RIP on FW01 and FW-MGMT

RIP will allow us to simplify routing from NAT to MGMT to LAN and WAN to LAN. We will configure both so they are aware of eachothers attached networks.

# fw01 RIP config

Enable RIP on eth1 (LAN) to advertise the DMZ.

```
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save 
```
<img width="350" height="119" alt="image" src="https://github.com/user-attachments/assets/768932eb-387c-4792-84b5-63471739ea5e" />

# fw-mgmt RIP 

```
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
commit
save 
```

<img width="390" height="81" alt="image" src="https://github.com/user-attachments/assets/baaa10c1-8f84-4c85-9e5e-257f5d984e1f" />

## Deliverable 3
<img width="594" height="359" alt="image" src="https://github.com/user-attachments/assets/9693dc43-3260-4f6b-a393-aaaf76602d82" />


## Wazuh Box Config

The Wazuh box is used for security monitoring that collects logs and security events from systems you have added across your network. This will replace the old log server, as it will give more intricate details about our network and system events, including a proper dashboard alongside additional panels.

# SHUTDOWN YOUR LOG01 SERVER!

[Wazuh Documentation](https://documentation.wazuh.com/current/getting-started/index.html)

Add Wazuh to the MGMT Interface

Hostname & Sudo User
```
sudo hostnamectl set-hostname wazuh-riley
sudo adduser riley
sudo passwd riley
sudo usermod -aG sudo riley
```


Configure the following for the netplan and use the following file path: /etc/netplan/50-cloud-init.yaml

```
sudo nano /etc/netplan/50-cloud-init.yaml
```
<img width="627" height="347" alt="image" src="https://github.com/user-attachments/assets/61c29e80-b6eb-4cc7-ba40-27a150236d3c" />

```
sudo netplan apply
```


## Deliverable #4:
<img width="620" height="297" alt="image" src="https://github.com/user-attachments/assets/1bdfc79a-f50b-4b26-9de7-169e40f65b7f" />


## Update Client Logging Configurations

# On web01, remove the ryslog addition from /etc/rsyslog.d
```
cd /etc/rsyslog.d
rm -f sec350.conf
```

# On fw01, remove the syslog host 172.16.50.5 from configuration
```
configure
delete system syslog remote 172.16.50.5
commit
save
```

## Deliverable #5:
<img width="629" height="290" alt="image" src="https://github.com/user-attachments/assets/ff969c93-0f9c-440c-87bb-2779ec01df25" />


## Deliverable #6:
<img width="623" height="174" alt="image" src="https://github.com/user-attachments/assets/3099c39a-8e94-47de-9604-db775ce591b2" />


## Deliverable #7:
fw01
<img width="625" height="244" alt="image" src="https://github.com/user-attachments/assets/bdfc1d2c-273e-45f4-b36c-62d4492c73ad" />
<img width="625" height="474" alt="image" src="https://github.com/user-attachments/assets/f55bd042-63a0-4bfa-b495-25ae8cc83030" />
<img width="625" height="450" alt="image" src="https://github.com/user-attachments/assets/c1938cfd-5254-4fb9-ba74-9d140167fec5" />

fw-mgmt
<img width="627" height="311" alt="image" src="https://github.com/user-attachments/assets/3eca76ae-c0ed-445a-b2ab-5f81f9a63cca" />



