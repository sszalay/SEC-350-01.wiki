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
### *setting up chrome remote desktop:*
* on mgmt01 run this command:
* sudo apt install chrome-remote-desktop
* goto set up via SSH press begin and then next
* press authorize and then copy the command for linux and run it in the terminal
* from there you can input the pin
* after restart mgmt01 and close the tab
* then open crd and connect to mgmt01

### **log organization**
* go onto log01 and goto this file /etc/rsyslog.conf
* COMMENT these lines
<img width="557" alt="Screenshot 2025-02-13 at 4 59 20 PM" src="https://github.com/user-attachments/assets/df99431d-b7ba-4fd6-836a-b2ded3f33600" />

* then goto to this file /etc/rsyslog.d/03-sec350.conf
* and replace the contents with this https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
* heres the raw text just in case:

module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}

* IF THIS DOESN"T WORK DELETE WHERE IT SAYS YEAR MONTH DAY SO LIKE THIS:

module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}

* restart rsyslog on log01 and web01
* on web01 test with this command
* logger -n 172.16.50.5 -P 514 -t test "TEST"

### **logging authorization events**
* make sure that your web01 config file looks like this:

user.notice @172.16.50.5
authpriv.*172.16.50.5

* ssh from rw01 to web01 but make sure you fail the login a few times
* ssh from mgmt01 to log01 and run ththese commands:
* cd /var/log/remote-syslog/web01-scott/
* ls
* cat sshd.log

### **logging authorization events fw01**
* run these commands on fw01
* configure
* set system host 172.16.50.5 facility authpriv level info
* commit
* save
* then fail logins for fw01 to build logs
* then on log01 install tree
* use this guide to get around the error: https://www.tecmint.com/fix-cannot-find-a-valid-baseurl-for-repo/
* then run yum install tree
* cat the log using the same commands as before