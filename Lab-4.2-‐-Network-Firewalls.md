## Lab Overview
In this lab, I will be implementing proper firewall rules for both fw01 and fw-mgmt in order to control traffic between all network zones. Instead of allowing all traffic through, the firewalls are set to drop all traffic unless it's specifically allowed through, to ensure that the network is secure. Specific rules are to be added such as HTTP for the web server, Wazuh Agent communication via ports 1514/1515, and SSH for management on the machines. This lab shows how to read firewall logs and discover how connections are failing, and write rules in order to fix them. By the end of this lab, fw01 will control traffic between WAN,LAN, and DMZ zones, and fw-mgmt controls MGMT/LAN, which creates layers on the network to prevent unwanted access to the administrator network from happening.

## fw01 Configuration

Create firewall zones and apply security rules for WAN, DMZ, and LAN.

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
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




