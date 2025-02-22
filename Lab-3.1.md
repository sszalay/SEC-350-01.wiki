### **step 1:**
* make sure that wks01 is cabled to LAN
* edit the network adapter settings
* then go into the IPv4 properties and assign these IP's:
* IP --> 172.16.150.50
* Netmask --> 255.255.255.0
* GW --> 172.16.150.2
* DNS --> 172.16.150.2
* change the hostname to --> wks01-scott
* open "lusrmgr.msc"
* add a new user
* then add the user to the group "Administrators"
* reboot wks01
### **step 2:**
* ssh into fw01 from mgmt01 or open fw01
* run these commands:
* set nat source rule 30 description "NAT FROM MGMT TO WAN"
* set nat source rule 30 outbound-interface eth0
* set nat source rule 30 source address 172.16.150.0/24  // 172.16.50.0/29
* set nat source rule 30 translation address masquerade
* set service dns forwarding listen-address 172.16.150.50
* commit
* save
*
### **step 3:**
*
### **step 4:**
*
### **step 5:**
*
### **step 6:**
*
### **step 7:**
*
### **step 8:**
*

[fw_configurations.txt](https://github.com/user-attachments/files/18926346/fw_configurations.txt)
[fw-mgmt_configurations.txt](https://github.com/user-attachments/files/18926347/fw-mgmt_configurations.txt)
