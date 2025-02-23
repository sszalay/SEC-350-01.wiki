### **step 1:**
* standard set up for wks01
* however it is not connected to the network somehow
### **step 2:**
* these are the commands i ran for this part
```
configure
set nat source rule 30 description "NAT from MGMT to WAN"
set nat source rule 30 outbound-interface eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
```
* I have yet to get the deliverable for this part as wks01 isn't able to connect to the network
### **step 3:**
* make sure that fw-mgmt01 is cabled to LAN and MGMT
* these were the commands I ran on fw-mgmt01 for this part:
```
configure
set system host-name fw-mgmt01-scott
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth1 description SEC350-MGMT
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
```
### **step 4:**
* another standard setup this time on mgmt02
* this one went smoothly
### **step 5:**
* to set up RIP i ran these commands on fw01:
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```
* and these commands on fw-mgmt01:
```
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
commit
save
```
* after I was able to ping champlain on mgmt02
### **step 6:**
* the setup on wazuh went as follows:
```
sudo adduser scott sudo
sudo passwd scott
sudo adduser scott sudo
sudo hostnamectl set-hostname wazuh-scott
```
* then i edited this file: `/etc/netplan/00-installer-config.yaml`
* this is how the config looks:
```
network:
  ethernets:
    ens160:
     dhcp4: false
     addresses:
     - 172.16.200.10/28
     nameservers:
       addresses: [172.16.200.2]
     routes:
       - to: default
       - via: 172.16.200.2
  version: 2
```
* then I ran: `sudo netplan apply`
* and I was able to ping google and curl my web server
### **step 7:**
* to remove the rsyslog drop-in configurations on web01 I ran these commands:
```
cd /etc/rsyslog.d
sudo mv sec350.conf sec350.conf.old
sudo mv sec350-client.conf sec350-client.conf.old
```
* then back on fw01 I ran these commands to remove logging config:
```
configure
delete system syslog host 172.16.50.5 facility authpriv level info
commit
save
```
### **step 8:**

### **fw01 configurations**
```
set interfaces ethernet eth0 address '10.0.17.165/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'scott.szalay-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'scott.szalay-LAN'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 11 description 'NAT FROM LAN TO DMZ'
set nat source rule 11 outbound-interface 'eth0'
set nat source rule 11 source address '172.16.150.0/24'
set nat source rule 11 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'fw01-scott.szalay'
set system name-server '10.0.17.2'
set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'
```


### **fw-mgmt01 configurations**
```
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'sec350-lan'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'sec350-mgmt'
set nat source rule 30 description 'MGMT-LAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service ssh listen-address '0.0.0.0'
set system host-name 'fw-mgmt01-scott'
set system name-server '172.16.150.2'
set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'
```
