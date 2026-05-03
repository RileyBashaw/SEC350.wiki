## rw01 Config

Change password for champuser: (Admin802!)
Add User: sudo adduser riley
Give the new user sudo priveledges: sudo usermod -aG sudo riley
Set Hostname: sudo hostnamectl set-hostname rw01-riley

Do Network configuration: nmtui

Set Wired Connection 1 > Manual Connection: 10.0.17.11/24
DNS & Default Gateway: 10.0.17.2


# Deliverable 1




## fw01 Config

Configure fw01, your firewall for the network!

Add DMZ and LAN to the network interfaces.

eth0 - WAN
eth1 - LAN
eth2 - DMZ

(My personal setup has LAN and DMZ swapped if you look at other setups).

VYOS relies on "commit" and "save" actions in order to save configurations, which makes changes without the need for a restart/reset.

# Set Hostname

```
configure
set system host-name fw01-riley
commit 
save
exit
```


# Set Description and IP Address for each Interface

```
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description RILEY-LAN
set interfaces ethernet eth2 description RILEY-DMZ
set interfaces ethernet eth0 address 10.0.17.113/24
set interfaces ethernet eth1 address 172.16.150.2/24
set interfaces ethernet eth2 address 172.16.50.2/29
commit 
save
```

# Gateway and DNS

Tell the SEC350 WAN how to get outside of the local network and get out on the internet.
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 
set system name-server 10.0.17.2
commit 
save
```

## web01 Config (Rocky)

Put the web01 server onto the DMZ Network in Proxmox.

Assign the server the ipv4 address: 172.16.50.3/29

Add a new sudo user: sudo adduser riley
Give the user sudo priviledges: sudo usermod -aG wheel riley

# Via nmtui
Add a hostname: nmtui > web01-riley
Change network config:
ipv4: 172.16.50.3/29
DNS and Default Gateway: 172.16.50.2

## Configure fw01 for NAT and DNS Forwarding via fw01

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN" 
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit 
save
```

# Configure DNS Forwarding

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```

## log01 Configuration

Set up on DMZ network for now, and later transfer it to a segmented part of the network.

Set Proxmox interface to DMZ.

# Base Config
Add new sudo user: adduser riley
Password change: passwd riley
Add to sudo users: sudo usermod -aG wheel riley

# Via nmtui
Set Hostname via nmtui: log01-riley
Set Network Configuration via nmtui: 
ipv4: 172.16.50.5/29
DNS and Default Gateway: 172.16.50.2

## Configure HTTPD on web01

Install the service:

```
sudo yum install -y httpd
```

Add Firewall rules to allow for port 80 (http) and 443 (https) via TCP.

```
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload
firewall-cmd --query-port=80/tcp
firewall-cmd --query-port=443/tcp
systemctl start httpd
systemctl enable httpd
systemctl status httpd
```

## Test HTTPD configured on web01 from rw01

Since rw01's default gateway is 10.0.17.2. We need to tell it that any address in the DMZ should be routed using the firewall WAN interface.

This is done using a static route on rw01. This way, anything addressed to 172.16.50.0/29 will go through 10.0.17.111 (My personal WAN address).

# rw01 static route config:
Edit Connections > Wired Connection 1 > IPV4 Settings > Routes 

Configuration:
Address: 172.16.50.0
Net Mask: 255.255.255.248
Gateway: 10.0.17.111

# Save The configuration
Within rw01 command prompt:
nmtui > edit connection 
Activate and Deactivate the connection, this should in turn put the new configuration into effect.


## Configure rsyslog service on log01

log01 will be recieveing syslog traffic information from both web01 and fw01. Allow 514 via UDP and TCP for traffic to pass through.

# Install rsyslog

```
sudo yum install -y rsyslog
sudo systemctl start rsyslog
sudo systemctl enable --now rsyslog
sudo systemctl status rsyslog
```

# Allow for 514 UDP and TCP Traffic through Firewall:

```
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```


# Modify rsyslog config file

/etc/rsyslog.conf must be modified in order to receive rsyslog messages.

```
sudo vi /etc/rsyslog.conf
```

Uncomment the following lines:
<img width="382" height="139" alt="image" src="https://github.com/user-attachments/assets/7e40dbac-5b02-4e59-b5ad-9767a29d2bed" />

```
sudo systemctl restart rsyslog
```

## Configure Rsyslog client on web01

create the following file "/etc/rsyslog.d/sec350.conf" and add the following line:
<img width="1090" height="72" alt="image" src="https://github.com/user-attachments/assets/3c514b4e-ae0a-4059-be09-1e8bb6854a9a" />

#Line breakdown:
user=syslog facility
notice=syslog priority
@=UDP
@@=TCP
172.16.50.5 = Remote syslog server IP

After this, restart rsyslog.

## Test rsyslog messaging from web01 to log01

On log01 ```tail -f var/log/messages```

# On web01, use logger utility to send the syslog message

```sudo systemctl restart rsyslog
logger -t test TESTFROMWEB01TOLOG01```

Show message received from the log01 server:
