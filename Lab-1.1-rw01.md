**rw01 steps:**
* make sure that rw01 is connected to the correct network (SEC350-WAN)
* use command "passwd" to change the password of the champuser (AND SAVE IT SOMEWHERE)
* use the command "sudo adduser scott.szalay" to create a new user with your name
* give that user a password and save it somewhere
* use command "sudo usermod -aG sudo scott.szalay" to change user permissions
* use command "sudo hostnamectl set-hostname rw01-scott.szalay" to change the hostname
* run "ip a" and see if it ouputs your static IP
* IF THAT DOESN'T WORK:
* run "nmtui"
* edit your connection
* goto IPv4 set it to MANUAL and input your IP, GW, and DNS
* IP: 10.0.17.65/24
* GW: 10.0.17.2
* DNS: same as GW
* scroll down and press OK and after your should be connected to the internet

**basic routing on fw01**
* give it 3 new work adapters connected to:
* 1 --> WAN
* 2 --> DMZ
* 3 --> LAN
* give it a hostname with these commands:
configure
* set system host-name fw1-yourname
* commit
* save
* exit
* if there are any interfaces on dhcp then delete them with these commands:
* delete interfaces ethernet eth0 address dhcp
* delete interfaces ethernet eth1 address dhcp 
* commit
* save
* give them both a description with these commands:
* configure
* set interfaces ethernet eth0 description SEC350-WAN
* set interfaces ethernet eth1 description scott-DMZ
* set interfaces ethernet eth2 description scott-LAN
* commit
* save
* exit 
* set the ip addresses with this command format:
* set interfaces ethernet ethX address IPADDRESS/MASK
* run these commands:
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* commit
* save

**web01**
* make sure that web01 is cabled to the DMZ
* login and boot up nmtui
* give the IP, GW, and DNS
* GW --> 172.16.50.2
* DNS --> 172.16.50.2
* make sure that web01 can ping the DMZ of fw01 (172.16.50.2)

**fw01 NAT and DNS Forwarding**
* run these commands:
* configure
* set nat source rule 10 description "NAT FROM DMZ to WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade
* commit
* save
* run these commands:
* set service dns forwarding listen-address 172.16.50.2
* set service dns forwarding allow-from 172.16.50.0/29
* set service dns forwarding system
* commit
* save

**configuring log01**
* 