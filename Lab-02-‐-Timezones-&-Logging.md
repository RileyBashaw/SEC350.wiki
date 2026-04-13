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

Copy the following and run it within log01:
```
cd /etc/rsyslog.d
sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
systemctl restart rsyslog
```

# Test the configuration using log01 and web01

On web01 utilize the following:
```
logger -t I am testing rsyslog from web01
```

## Deliverable #5: 
On log01 show the following:
<img width="791" height="223" alt="image" src="https://github.com/user-attachments/assets/927cce6a-dd45-49fb-a243-2267511e2f0c" />
<img width="838" height="67" alt="image" src="https://github.com/user-attachments/assets/faa43103-c7f3-456e-8ce3-1613130253b7" />

On web01 show the following:
<img width="848" height="66" alt="image" src="https://github.com/user-attachments/assets/ba6af223-bfa2-405a-b94d-2fe98d58a8af" />


## Logging Authorization Events across VMs

# On web01

Now we will be modifying the rsyslog client config on web01 so they send to our log server (log01).
```
nano /etc/rsyslog.d/sec350.conf
```
<img width="410" height="148" alt="image" src="https://github.com/user-attachments/assets/b177c553-6af2-4ed0-afe3-f9cc43ec630c" />

# Test on rw01 and web01

On rw01
SSH into web01 from rw01 and type in a wrong password to create an error log.
<img width="840" height="315" alt="image" src="https://github.com/user-attachments/assets/9e244bbb-73bb-4b45-9129-de502239101e" />

Utilize the following command to restart rsyslog:
```
sudo systemctl restart rsyslog
```
On web01
```
sudo cat /var/log/remote-syslog/web01-riley/2026.03.17.sshd.log
```

<img width="846" height="279" alt="image" src="https://github.com/user-attachments/assets/efb13049-7fdb-43d9-8ebe-9880a73dea6f" />

Above you can see the logs that show the password failure.

## Deliverable #6:

Login to log01 via mgmt01, and show the failed login from mgmt01.
<img width="847" height="350" alt="image" src="https://github.com/user-attachments/assets/82561fbb-771a-44c7-974d-ce3111dfa712" />


## Adjusting fw01 for authentication messages
Now we adjust fw01 for sending authentication messages from fw01 to log01.

```
configure
set system syslog remote 172.16.50.5 facility authpriv level info
commit
save
```
## Deliverable #7:

Below is a screenshot of the tree structure of log01's var/log/remote-syslog directory as well as the failed login message from fw01. (Create these failed attempts prior to demonstrating yourself).
<img width="596" height="438" alt="image" src="https://github.com/user-attachments/assets/1dff4c07-0179-49d6-9ccb-606f1c1e236a" />
<img width="847" height="444" alt="image" src="https://github.com/user-attachments/assets/e1445d1c-958a-4d09-b232-dde04ec19db6" />



