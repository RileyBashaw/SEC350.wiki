## Lab Overview
This lab is setting up Wazuh in order to replace the old syslog server that we shut down in the previous lab. Instead of just collecting logs, it will also have installed agents on each machine I'm looking to collect logs and system info from. It filters and sends information from the agents installed on the systems back to the Wazuh server. This Lab goes through the installation for Wazuh on it's dedicated VM on the MGMT network, as well as it's agent installation on the clients we're looking to pull information from. Once the agent is up and running, it will send information such as security events for failed login attempts to the Wazuh dashboard where we can see detailed information about the event. Having this setup as opposed to a basic log server provides better visibility for events and analysis, however syslog will have to be applied to devices that are unable to use agents.


## Wazuh Installation

For further documentation on Wazuh: [Wazuh Documentation](https://documentation.wazuh.com/current/quickstart.html)


