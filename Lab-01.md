## rw01 Config

Change password for champuser: (Admin802!)
Add User: sudo adduser riley
Give the new user sudo priveledges: sudo usermod -aG sudo riley
Set Hostname: sudo hostnamectl set-hostname rw01-riley

Do Network configuration: nmtui

Set Wired Connection 1 > Manual Connection: 10.0.17.11/24
DNS & Default Gateway: 10.0.17.2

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
set system host-name fw01-connor
commit 
save
exit
```

