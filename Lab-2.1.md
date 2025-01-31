**For this lab all of these steps can be repeated for all 3 machines used with are:**
**rw01, web01, and log01**

* run these commands
* logger -t test whattimeisit
* sudo cat /avr/log/syslog | grep whattimeisit
* this is a test to make sure that your computer is not using traditional timestamp
* goto this file:
* /etc/rsyslog.conf
* sudo vi rsyslog.conf
* in this file there is a line that needs to be commented out for traditional timestamp to work
* in normal mode use / to search for "timestamp"
* on rw01 and log01 the line will look like this:
* $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
* on web01 it will look a-little different
* comment that line out
* then run this command:
* sudo systemctl restart rsyslog
* then use these commands again
* logger -t test whattimeisit2
* sudo cat /var/log/syslog | grep whattimeisit
* for web01 and log01 the directory location is this:
* /var/log/messages
