## Lab Overview
In this lab, I will be implementing proper firewall rules for both fw01 and fw-mgmt in order to control traffic between all network zones. Instead of allowing all traffic through, the firewalls are set to drop all traffic unless it's specifically allowed through, to ensure that the network is secure. Specific rules are to be added such as HTTP for the web server, Wazuh Agent communication via ports 1514/1515, and SSH for management on the machines. This lab shows how to read firewall logs and discover how connections are failing, and write rules in order to fix them. By the end of this lab, fw01 will control traffic between WAN,LAN, and DMZ zones, and fw-mgmt controls MGMT/LAN, which creates layers on the network to prevent unwanted access to the administrator network from happening.

## fw01 Configuration

Create firewall zones and apply security rules for WAN, DMZ, and LAN.

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
commit save
```
# For Firewalls: Create default drop & log rules
This will prevent traffic between zones unless specified by a created ruleset.
```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
commit save
```

# Assign Firewalls to Zones
```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

## Attempt to connect to web01 via rw01 with new firewall rules
It should fail with the new ruleset.
<img width="623" height="259" alt="image" src="https://github.com/user-attachments/assets/efe846cf-7bf4-4afd-9a7e-246498c625e9" />

# Tail the firewall logs on fw01 to investigate the failed connection
## Deliverable #1:
<img width="626" height="73" alt="image" src="https://github.com/user-attachments/assets/aa82d021-14d7-45aa-90bb-dc630e24407f" />
As you can see, there is a lot of information here provided for troubleshooting.
- It shows the default drop rule for WAN-to-DMZ was invoked
- It shows the source IP is rw01 (10.0.17.18)
- The destination IP is web01 (172.16.50.3)
- The protocol is TCP

## Allow HTTP Inbound Traffic on fw01
Allow traffic from WAN to DMZ on web01 (172.16.50.3)
```
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp 
commit save
```

# Attempt connection via http on rw01 to web01
It should fail due to another firewall in the way, as communication was stopped on the way back out, not on the way in. We need to tell the DMZ-to-WAN firewall to allow connections from WAN back out again.

# Allow connections initiated from WAN back out
```
set firewall ipv4 name DMZ-to-WAN rule 1 action accept 
set firewall ipv4 name DMZ-to-WAN rule 1 description "DMZ back out to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit save
```

## Deliverable #2:
<img width="470" height="441" alt="image" src="https://github.com/user-attachments/assets/ef2ceae2-1d2c-4665-8e59-1b2e552c0a6a" />
This should show a failed wget alongside a successful connection to my web server, but I fixed the issue prior to taking my screenshot of the failure.


## DMZ and LAN Traffic Firewalls
We will continue our firewalls by creating default firewalls for LAN and DMZ to link them to zone policies.

## Deliverable #3:
<img width="627" height="121" alt="image" src="https://github.com/user-attachments/assets/d2f2a5eb-685b-4ba4-b82b-a72faf80c332" />


# Create default drop and log rules for Firewalls
```
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-log 
set firewall ipv4 name LAN-to-DMZ default-log
commit save
```

Assigning the Firewalls to Zones
```
set firewall zone LAN from DMZ firewall name DMZ-to-LAN 
set firewall zone DMZ from LAN firewall name LAN-to-DMZ 
commit save
```

## Allow Wazuh Agent Communications
We now need to add ways for the Wazuh Server to connect with the agent on web01 from DMZ to LAN.

# Allow port 1514 and 1515 traffic from DMZ to LAN
```
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent to Server"
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp 
commit save
```
# Allow Wazuh Traffic Back
```
set firewall ipv4 name LAN-to-DMZ rule 1 action accept 
set firewall ipv4 name LAN-to-DMZ rule 1 description "LAN back out to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 state established
commit save
```
## Deliverable #4:
<img width="627" height="91" alt="image" src="https://github.com/user-attachments/assets/7a7a2510-5542-4764-88de-871223a7ea27" />
Here you can see the connection back through LAN-to-DMZ.

## Configure LAN-TO-WAN and WAN-to-LAN Firewalls
Create a default LAN to WAN firewall. The firewall will have only one rule that allows LAN clients to initiate WAN connections.

# LAN-to-WAN Firewall
Create the drop and log rules
```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log 
commit save
```
Assign Firewall to Zones
```
set firewall zone WAN from LAN firewall name LAN-to-WAN
commit save 
```

Assign Rule 1 with action "accept"
```
set firewall ipv4 name LAN-to-WAN rule 1 action accept
commit save
```

## WAN-to-LAN
Create default drop and log rules
```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
commit save
```
Assign the Firewalls to the Zones
```
set firewall zone LAN from WAN firewall name WAN-to-LAN
commit save
```


