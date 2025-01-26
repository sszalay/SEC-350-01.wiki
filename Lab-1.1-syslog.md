**configuring rsyslog on log01**
* use these commands:
* firewall-cmd --permanent --add-port=514/tcp
* firewall-cmd --permanent --add-port=514/udp
* firewall-cmd --reload
* use this command to see if you have rsyslog if not us yum to install it
* systemctl status rsyslog
* goto this file /etc/rsyslog.conf and uncomment the two lines after:
* Provides UDP syslog reception
* Provides TCP syslog reception
* then restart the service
* this command will check if the service is listening on the ports added:
* netstat -tupan | grep 514

**configuring rsyslog client on web01**
* check to see if rsyslog is installed if not install it like previously done
* then create this file:
* /etc/rsyslog.d/sec350.conf
* and type this into it:
* user.notice @172.16.50.5
* SAVE and exit the file
* then restart rsyslog
* do the same steps from the previous section
* add the ports to the firewall and reload it
* and edit the config file by uncommenting the same lines
* on the log01 machine run this command:
* tail -f /var/log/messages
* test with a message with this command:
* logger -t test THISISATESTMESSAGE
