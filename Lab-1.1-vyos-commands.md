**setting hostname**
* configure
* set system host-name fw01-yourname
* commit
* save
* exit

**if there are any interfaces on dhcp then delete them**
* configure
* delete interfaces ethernet eth0 address dhcp
* delete interfaces ethernet eth1 address dhcp
* commit
* save
* exit

**give them both a description**
* configure
* set interfaces ethernet eth0 description SEC350-WAN
* set interfaces ethernet eth1 description scott-DMZ
* set interfaces ethernet eth2 description scott-LAN
* commit
* save
* exit

**set the ip addresses**
* configure
* set interfaces ethernet ethX address IPADDRESS/MASK
* commit
* save
* exit

