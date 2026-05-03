## Assessment - Lab 8

IPs:
WAN = 10.0.17.111/24
LAN = 172.16.150.2/24
DMZ = 172.16.50.2/29


## Configure edge01

# DNS Forwarding
```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
```


Rename Traveler:
<img width="986" height="315" alt="image" src="https://github.com/user-attachments/assets/75177e4c-bbf3-4074-82d8-dc9ea31db218" />

Change IPv4 Properties:
<img width="580" height="657" alt="image" src="https://github.com/user-attachments/assets/179e2183-3e0c-4d5e-ab1e-39c86e01a7c5" />## Assessment - Lab 8

IPs:
WAN = 10.0.17.111/24
LAN = 172.16.150.2/24
DMZ = 172.16.50.2/29


## Configure edge01

# DNS Forwarding
```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
```

## Configuring nginx

# Set Hostname
```
sudo hostnamectl set-hostname nginx-riley
```


## Deliverable #1:
<img width="680" height="188" alt="image" src="https://github.com/user-attachments/assets/9c12e0b5-1df9-4420-80ab-803108ef88d5" />



Netplan:
<img width="886" height="470" alt="image" src="https://github.com/user-attachments/assets/4c5c749b-8751-42da-9ffd-1c5628d8e76d" />

Utilize:
```
sudo netplan apply
```

## Traveler Configuration
SEC350-WAN segment

Rename Traveler:
<img width="986" height="315" alt="image" src="https://github.com/user-attachments/assets/75177e4c-bbf3-4074-82d8-dc9ea31db218" />

Change IPv4 Properties:
<img width="580" height="657" alt="image" src="https://github.com/user-attachments/assets/179e2183-3e0c-4d5e-ab1e-39c86e01a7c5" />

Create Named User and Add to Admin Users:
<img width="681" height="722" alt="image" src="https://github.com/user-attachments/assets/423da71d-4903-43ae-aec0-e5d4b7512e10" />


## Port Forward on edge01

# HTTP > NGINX Ruleset
```
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 description "HTTP->NGINX"
```

# SSH to jump server 
This allows SSH on jump server:
```
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 description "SSH->JUMP"
```

Now, Test the configuration from traveler to ensure it works:

Use the following command:
```
curl http://10.0.17.111
```

## Deliverable #2:
Show the following commands and their responses, site should curl back name:
<img width="900" height="417" alt="image" src="https://github.com/user-attachments/assets/6e0c25c3-7558-4356-a3fa-73ea18493aa2" />


Had to reconfigure Wazuh since my VMs were wiped, here is my netplan:
<img width="408" height="437" alt="image" src="https://github.com/user-attachments/assets/0c4a5722-3fb0-411a-ae53-955a2509859d" />

Refer to Lab 03 - Segmentation for setup instructions.






