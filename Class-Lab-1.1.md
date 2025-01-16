# Network Connectivity Testing

In this lab, I explored important network commands in the Windows terminal.

First, in setting up my Virtual Machines, I had to make sure the network connection was set to Bridged and not NAT. If if kept my VM with a NAT network connection, this would mean the VM would access a network without its own IP address. Bridged uses the host network adapter to connect to the network.

Some important commands from this lab:
* ipconfig: Displays network configuration settings
* ping: Checks if a domain/IP is reachable
* tracert: Shows the route taken to get to a certain domain/IP
* nslookup: Shows information about a domain/IP

I didn't seem to run into any problems during this lab, except for a classmate's VM not working properly. This caused an issue when I tried to ping their IP, as my VM could not make a connection. I tried a connection with another classmate, however, and it worked completely fine.

![VM Not Working](https://github.com/user-attachments/assets/1d7540ed-bd14-4d17-bac2-3a94de31bb95)
