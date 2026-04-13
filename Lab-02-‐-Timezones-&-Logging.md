This Timezones and Logging Lab is meant to demonstrate adding timezones, timestamps, and additional time-related information to your log files.


## Timezones

As you can see while typing the following command, there will be limited information regarding timezone or year.

```
logger -t test timingiseverything
sudo cat /var/log/syslog | grep timingiseverything
```




## On rw01
Edit the main rsyslog file and comment out the above line:
<img width="386" height="282" alt="image" src="https://github.com/user-attachments/assets/682442c3-c8bb-4834-bd17-b40462628e5a" />



Rsyslog will not use high-detail timestamps by default, so we have to turn them on.

Restart rysyslog:

```sudo systemctl restart rsyslog```

# Deliverable #1:
Show the log with the additional timestamp details.
<img width="636" height="197" alt="image" src="https://github.com/user-attachments/assets/1b25ee78-4604-4f15-97b9-33779399c3c7" />

## On web01

Make edits to the rsyslog.conf file:

```sudo nano /etc/rsyslog.conf```

<img width="627" height="397" alt="image" src="https://github.com/user-attachments/assets/303f647e-5045-45b5-8ba6-83a49e11623e" />


Comment out the rsyslog line shown in the screenshot above:

```sudo systemctl restart rsyslog```

# Deliverable #2:
Show the log file with additional timestamp information on web01:
<img width="626" height="110" alt="image" src="https://github.com/user-attachments/assets/3ea65f8b-87d6-44d0-8f84-62e68d11f02d" />


## On log01
Edit the rsyslog.conf file:
<img width="627" height="571" alt="image" src="https://github.com/user-attachments/assets/467f373d-af4e-48be-8011-662bdaa336ee" />

Once again, comment out the following line shown in the screenshot above:

```sudo systemctl restart rsyslog```

# Deliverable #3:
Show the log file with additional timestamp information on log01:
<img width="630" height="112" alt="image" src="https://github.com/user-attachments/assets/728f5991-5860-477b-b75b-4f36951eed43" />


## Set up the mgmt01 VM

mgmt01 is a Xubuntu VM that will be utilized for remote management. Later in this Lab, it will be set up with Chrome Remote Desktop.
If desired, it allows me to copy and paste to VMs such as my VYOS firewall.

# Set up user configuration:


```sudo adduser riley sudo usermod -aG sudo riley```

# Set up hostname:

```sudo hostnamectl set-hostname mgmt01-riley```

# Set up the network:

utilize ```nmtui```

Edit connection> Wired Connection 1> Manual IPV4 Connection: 172.16.150.10/24
For both DNS and Gateway: 172.16.150.2


## LAN NAT Rule & DNS Forwarding via fw01 VM

This rule is being added in order to allow for additional DNS entries to contain the new listening addres in addition to the ip addresses allowed for LAN.

# NAT Rule

```
configure 
set nat source rule 20 description "NAT FROM DMZ to LAN"
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address 172.16.150.0/24 
set nat source rule 20 translation address masquerade
commit 
save
```

<img width="629" height="349" alt="image" src="https://github.com/user-attachments/assets/a11dff8b-4ddd-4e11-b1b5-4163c32dfe5e" />

# DNS Forwarding

Apply the following command:

```
configure
set service dns forwarding listen-address 172.16.150.2 
set service dns forwarding allow-from 172.16.150.0/24 
commit 
save
```
<img width="631" height="204" alt="image" src="https://github.com/user-attachments/assets/d69dbd62-52e7-4d87-a329-dfcbf0e7a8ce" />


# Deliverable 4
<img width="634" height="269" alt="image" src="https://github.com/user-attachments/assets/8b6d269e-ac99-401c-a474-8958db6f9f70" />

**Side note; HAD DIFFICULTY GETTING MGMT01 to stop crashing w/ Chrome Remote Desktop, but it was installed and showing as online.**


## Log Organization with log01

Now we are uncommenting changes we made in the initial configuration for log01. This will allow us to separate our log files and place them in a directory hierarchy.

# Comment out previous changes in /etc/rsyslog.conf

```
sudo nano /etc/rsyslog.conf
```
<img width="627" height="306" alt="image" src="https://github.com/user-attachments/assets/03409f86-5218-435f-811a-e1bc81d1b94f" />

# Rsyslog Drop-In File from SEC350 Github

This configuration file will create and name files based on the hostname it comes from, the date, and name of the process logged. The input for this will be over 514 UDP with the RemoteDevice ruleset. This utilizes dynamic template configuration.