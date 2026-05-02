## Lab Overview
I was unable to fully complete this lab within the time I had, so I was able to get to Deliverable 3 and a bit past that for the work completed. Overall, the goal of the lab was to set up SSH from WAN to Jump, restrict rw01's access to our network, and configure our jump box!


# Remove Static route from rw01
rw01 has too much information about the DMZ network, meaning it knows too much about our internal routing, and has a static route from SEC350-WAN to DMZ.

Before Change:
<img width="639" height="180" alt="image" src="https://github.com/user-attachments/assets/11ad773c-6783-4f9c-8192-ad47fd657425" />

After:
Use the following command:
```
sudo ip route del 172.16.50.0/29 via 10.0.17.118
```
## Deliverable #1:
<img width="626" height="127" alt="image" src="https://github.com/user-attachments/assets/095bde2e-8c5d-4030-b9d5-b81b0fa34900" />
As you can see, there is no longer a route to the DMZ network.

## Port Forwarding
We are now going to add a NAT destination rule (Port Forwarding) so any port 80 traffic coming to the firewall via WAN/eth0 interface will be forwarded to web01.
```
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit save
```
eth0 - WAN interface
172.16.50.3 - web01's IP address

## Deliverable #2:
The screenshot below shows the curl to fw01's eth0 interface's IP address. 
<img width="623" height="274" alt="image" src="https://github.com/user-attachments/assets/cee9fc6f-2aec-4091-b33c-5de47afa52f5" />



## The Jump Box
The Jump Box is a system that is meant to expose SSH, RDP or VPN port to a less secure network. We will be deploying ours on the DMZ network, where it should usually be. It's purpose is to be an access point for remote administration. Once authenticated on it, you can use where it is in the network to utilize internal systems, however, an attacker could as well. This jump box needs to be resistant to brute force attempts with passwords and surveilled constantly. In our case we will be using it on DMZ for external web admin to use when working on the web server and nothing more.

# Jump Configuration
Add Sudo User:
```
sudo adduser connor
sudo usermod -aG sudo connor
su connor
```

Add Hostname:
```
sudo hostnamectl set-hostname jump-connor
```

Configure Networking:
```
sudo nano /etc/netplan/50-cloud-init.yaml
```

Netplan:
<img width="367" height="359" alt="image" src="https://github.com/user-attachments/assets/88b5db28-e583-43e3-a969-3bf1065eabaa" />

Save the netplan:
```
sudo netplan apply
```

## Deliverable #3:
Below you will see screenshots that shows the IP address for jump, and a curl to jump's neighbor web01:
<img width="622" height="191" alt="image" src="https://github.com/user-attachments/assets/33685e9d-67e9-40a5-8aee-870e59e05b3e" />
<img width="445" height="303" alt="image" src="https://github.com/user-attachments/assets/b6ab9c85-2dfc-4eff-922c-e94dbd86ba41" />

## Firewall and SSH
Change Firewall rules from LAN-TO-DMZ so mgmt01 can ssh into any server on DMZ.

Side note: This was already done prior, but good to ensure was fully implemented!

```
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description 'Allow 22/TCP from mgmt01 to DMZ'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
commit save
```

# Ensure that fw01 is only listening for SSH on LAN interface (172.16.150.2) and not all (0.0.0.0/0)
If SSH listens on all interfaces that means it's exposed on all of the network interfaces and susceptible to attacks. Setting it to only listen on LAN interface means that SSH is only accessible from our internal management network.

```
set service ssh listen-address 172.16.150.2
delete service ssh listen-address 0.0.0.0
commit save
```

## Key Generation on rw01
Create a dedicated key pair that will be used for SSH access to jump.
```
ssh-keygen -t ed25519 -C "jump-access-key" -f ~/.ssh/jump_key
```
Leave all info as default!
<img width="611" height="334" alt="image" src="https://github.com/user-attachments/assets/5e318219-da6b-4fc7-a8e1-6f334ce2c2bd" />

## Passwordless user on jump
```
sudo adduser --disabled-password connor-jump
```
<img width="624" height="300" alt="image" src="https://github.com/user-attachments/assets/777ea9fd-bec8-43f0-9862-9d3e21ad8763" />

## Create port forward for tcp/22 for SSH on the firewall and redirect to jump
This will allow us to copy rw01's public key to jump and redirect ssh traffic to 172.16.50.4.

```
set nat destination rule 20 description "SSH->JUMP"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit save
```

## Change WAN-TO-DMZ so you can SSH from WAN to jump
This will allow us to copy rw01's public key to jump.
```
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH from WAN to jump"
set firewall ipv4 name WAN-to-DMZ rule 20 source address 10.0.17.0/24
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
commit save
```


# Note: This marks as far as I got in documentation for this lab as the VMs were then shut down at the time.






