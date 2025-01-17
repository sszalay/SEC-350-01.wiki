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


**fw01 steps:**

