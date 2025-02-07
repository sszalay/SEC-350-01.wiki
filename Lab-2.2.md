### **setup mgmt01:**
* first check to make sure that mgmt01 is cabled on the LAN
* use nmtui to assign it the IP address, Netmask, GW, and DNS
* IP --> 172.16.150.10/24
* Netmask --> /24
* GW --> 172.16.250.2
* DNS --> 172.16.150.2
* next you have to go onto fw01 to set nat rules
* run these commands:
* configure
* set nat source rule 11 description "NAT FROM LAN TO DMZ"
* set nat source rule 11 outbound-interface eth0
* set nat source rule 11 source address 172.16.150.0/24
* set nat source rule 11 translation address masquerade
* commit
* save
* set service dns forwarding listen-address 172.16.150.2
* set service dns forwarding allow-from 172.16.150.0/24
* set service dns forwarding system
* commit
* save
* then restart fw01 and mgmt01
#### *setting up chrome remote desktop:*
* on mgmt01 run this command:
* sudo apt install chrome-remote-desktop
* gotot set up via SSH press begin and then next
* press authorize and then copy the command for linux and run it in the terminal
* from there you can input the pin
* after restart mgmt01 and close the tab
* then open crd and connect to mgmt01

### **log organization**
* 


