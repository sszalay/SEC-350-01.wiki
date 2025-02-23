## **part 1:**
* heard that the command to install wazuh on the lab some issues so I decided to use wget
* shout out to Isaiah River: https://github.com/Isaiah-River/SEC-350/wiki/Lab-3%E2%80%902-%E2%80%90-Wazuh 
```
wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a		
sudo bash ./wazuh-install.sh -i -o -a
```
* after installing I opened the web browser on mgmt01 and went to: 172.16.200.10
* logged in with the username and password provided
## **part 2:**
* on the wazuh dashboard i goto: Management --> Groups
* then i created a new group called: linux
### **settings:**
* OS: --> RPM amd64
* Server Address: 172.16.200.10
* Group: --> linux
* i ssh'd into web01 and ran the command provided:
```
curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' WAZUH_AGENT_NAME='web01-isaiah' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm
```
* after I ran these commands that were also provided:
```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
