In this lab, we used Wireshark to manage traffic between our VMs and local and outside servers.

arp -a: used to find MAC address. Use ipconfig to find the MAC address of the default gateway and compare that IP to the corresponding MAC address after running arp -a. 

No technical issues were encountered; however, when I pinged the outside web server, I found no IPv4 address connected. 



Default gateway IP in win-10 VM:10.0.17.2