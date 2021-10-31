Welcome to the dupie wiki!


Firewalld commands:


*  firewall-cmd --new-zone=dupie --permanent
*  firewall-cmd --reload
*  firewall-cmd --zone=dupie --change-interface=eth0
*  firewall-cmd --zone=dupie --add-service=http
*  firewall-cmd --zone=dupie --add-service=https
*  firewall-cmd --set-default-zone=drop
*  firewall-cmd --permanent --zone=dupie --add-source=192.168.0.0/24
*  firewall-cmd --runtime-to-permanent
*  firewall-cmd --reload
*  firewall-cmd --list-all-zones
