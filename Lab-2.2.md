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
* 


