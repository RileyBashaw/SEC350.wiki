## Lab Overview
This lab will be adding ModSecurity to our web server in order to protect it from web requests intended to be malicious. Given web01 can't currently reach the internet due to the firewall restrictions set in place, the first step is going to be temporarily opening this connection on fw01 from DMZ-to-WAN so the server can download and install ModSecurity, the ruleset, and PHP. Once that's installed, the temporary rule will be removed so we can secure that access. To test, we will be uploading a PHP shell to the website and using it to run commands remotely on teh server, which will show how an attacker could compromise security on our site. ModSecurity watches HTTP requests and blocks the ones that look dangerous, such as trying to read password files or execute commands on the system. When ModSecurity manages to block something, it writes to the Apache's error log, and the Wazuh agent takes the key information from this event and puts them on the dashboard for you to see. This shows how the web application firewall works and acts as additional protection beyond just the network firewall, specifically for anything that comes through port 80 as web traffic.

## WAN to DMZ
This permits connections from DMZ-to-WAN to go back through WAN-to-DMZ firewall.
```
set firewall ipv4 name WAN-to-DMZ rule 1 action accept 
set firewall ipv4 name WAN-to-DMZ rule 1 description "WAN back out to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit save
```

## DMZ to WAN
web01 needs to download software from the internet, so this will be a temporary rule to allow for web01 to connect to WAN. Set as rule 999 and delete afterwards.
```
set firewall ipv4 name DMZ-to-WAN rule 999 action accept 
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
```

## Add ModSecurity and PHP to web01
As stated before, this will protect the web server by blocking malicious HTTP requests that come from normal traffic on port 80. PHP is needed to run the web shell that shows how attackers execute commmands on the server, which ModSecurity would then block.

# ModSecurity Installation
```
sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
sudo systemctl restart httpd
```

# Once installed, delete the temporary firewall rule 999 on fw01
```
delete firewall ipv4 name DMZ-to-WAN rule 999
commit save
```
## Deliverable #1:
Restart httpd on web01. The screenshot below indicate that security2_module is working:
<img width="1561" height="108" alt="image" src="https://github.com/user-attachments/assets/129588ca-728d-41ba-be57-8d199c17568c" />
The next one shows the Apache httpd error log:
<img width="1561" height="242" alt="image" src="https://github.com/user-attachments/assets/873fed14-6f99-453e-9fc4-2c13909d90d2" />

## Testing ModSecurity
## Deliverable #2:
Below you can see the screenshot that indicates the hostname and a successful curl. Make sure to do it on rw01, this shows you can get to web01 from rw01.
<img width="693" height="422" alt="image" src="https://github.com/user-attachments/assets/ef9ba091-84ed-46fa-8a8e-6e6b5e667bab" />


# Create a simple php webshell
```
cd /var/www/html
nano shell.php
```
<img width="310" height="159" alt="image" src="https://github.com/user-attachments/assets/8b579247-fee7-4fce-a2d4-c1eacdae11cd" />

Here's a breakdown of the above php webshell:
<?php ?> – Marks code as PHP for the server to execute
isset($_GET['cmd']) – Verifies a cmd parameter exists in the URL
$_GET['cmd'] – Retrieves the value of cmd from the query string
system() – Executes the command on the server shell

## Deliverable #3:
Use the PHP webshell to execute a command on rw01. I chose the command "whoami"
<img width="667" height="261" alt="image" src="https://github.com/user-attachments/assets/612b9377-2d97-4d34-a2e5-4b399dfac801" />

## Deliverable #4:
The following screenshot will show what happens when you attempt to run "cat /etc/passwd" within the webshell:
<img width="682" height="287" alt="image" src="https://github.com/user-attachments/assets/bc91ea94-cf76-406d-bd74-8689f43fbae5" />

## Deliverable #5:
The following is the error/warning associated with Deliverable 4 in the apache error_log:
<img width="1560" height="376" alt="image" src="https://github.com/user-attachments/assets/5ffd8e34-b2d6-4582-bd0f-6e2feaac6b7d" />


## Deliverable #6:
The following screenshot is the same alert within the Wazuh panel. You should see two different types of events. 404 events from the apache log as well as modsecurity events.
<img width="1248" height="787" alt="image" src="https://github.com/user-attachments/assets/1286ba98-1719-417f-8e40-b2a3632f0b10" />

