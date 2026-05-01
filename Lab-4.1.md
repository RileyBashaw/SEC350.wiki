## Lab Overview
This lab is setting up Wazuh in order to replace the old syslog server that we shut down in the previous lab. Instead of just collecting logs, it will also have installed agents on each machine I'm looking to collect logs and system info from. It filters and sends information from the agents installed on the systems back to the Wazuh server. This Lab goes through the installation for Wazuh on it's dedicated VM on the MGMT network, as well as it's agent installation on the clients we're looking to pull information from. Once the agent is up and running, it will send information such as security events for failed login attempts to the Wazuh dashboard where we can see detailed information about the event. Having this setup as opposed to a basic log server provides better visibility for events and analysis, however syslog will have to be applied to devices that are unable to use agents.


## Wazuh Installation

For further documentation on Wazuh: [Wazuh Documentation](https://documentation.wazuh.com/current/quickstart.html)

Run the following command for installation on the Wazuh Server:
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

This will take a while for setup, however you will know it's complete when you see a web interface IP, admin username, and a password to login. Take note of it since it will be difficult to find later if you don't!
<img width="629" height="75" alt="image" src="https://github.com/user-attachments/assets/65681814-8b81-42ab-9b4b-36cb46ae7824" />


## Wazuh Dashboard Access on mgmt01
## Deliverable #1:
<img width="627" height="394" alt="image" src="https://github.com/user-attachments/assets/0fbca7c8-d463-4d1f-8fc3-5ed633f8ba2a" />

## Wazuh/OSSEC Agent on web01
A Wazuh agent is a program installed on a system that is meant to monitor security events, changes in the file system, and general system activity on the given machine. It then sends this information via the agent to the Wazuh server for logging and analysis. This is going to be more efficient since it filters events and log information before sending it, so the Wazuh server only gets what it needs.

## Create a new group called Linux on Wazuh Server
<img width="458" height="308" alt="image" src="https://github.com/user-attachments/assets/3a63790e-c277-4589-9a74-0b57f1bc862a" />
<img width="626" height="198" alt="image" src="https://github.com/user-attachments/assets/8852bc1c-1af6-4f00-bc15-2e8e2a004a8d" />

# Deploy an Agent with the following configurations
<img width="624" height="306" alt="image" src="https://github.com/user-attachments/assets/16fbcabb-b4e0-4f44-9c2d-9cffef4acbe4" />
Server address will be 172.16.200.10, and assign group to "Linux"


## Agent Installation on web01
Prior to this, install chkconfigL
```
sudo yum install chkconfig
```
## Deliverable #2:
<img width="628" height="372" alt="image" src="https://github.com/user-attachments/assets/6e90cd78-ca7f-487f-8b15-66385324187e" />

## Deliverable #3:
Now, attempt an SSH login using an invalid user on web01. Search in web01's Wazuh security events to see the event.
<img width="621" height="390" alt="image" src="https://github.com/user-attachments/assets/44e0a7bf-ebf9-4e21-aad3-866ab4c3c62f" />


