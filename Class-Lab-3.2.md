# Exploring Broadcast Domains
### Lab Overview
In this lab, we 

## Important Commands and Vocabulary
- **ICMP:** 
- **OUI (Organizationally Unique Identifier):** first half of MAC address, identifies manufacturer of NIC
- **NIC (Network Interface Controller) Specific:** second half of MAC address, unique to device


## Lab Procedure
First, I opened both my Windows 10 VM and my Kali VM. In my win10 VM, I opened a Command Prompt as administrator and Wireshark. 
> It is important to run cmd as administrator so I can clear the ARP cache if necessary! 

Next, I captured myself pinging 8.8.8.8. In the capture, I noticed two protocols: ARP and ICMP. There were eight ICMP packets: two for each ping (request and reply). The source MAC address is VMware_a1:d9:9f (00:50:56:a1:d9:9f), which is my win10 VM. The destination MAC address is VMware_a1:17:9e (00:50:56:a1:17:9e). Looking back at Lab 3-1, I noticed that this was the same MAC address I got for my default gateway. Because of this, I don't think that this can be the Google Server's MAC address. Adding to this, the OUI of the MAC address is "VMware," and this does not seem like it would be related to Google's Servers.

Part two of the lab was to ping a partner and get their IP address. I am pinging my Kali VM since I do not have a partner and do not have a properly working image on Workstation Pro. I captured myself pinging my Kali VM on Wireshark, and again got eight ICMP packets. In the ping reply, the source MAC is VMware_a1:c7:4f (00:50:56:a1:c7:9f) and the destination MAC is VMware_a1:d9:9f (00:50:56:a1:d9:9f). Checking my Kali VM, I typed **ip address** to pull up information regarding 

**This concludes the work for this lab!**

## Problems/Troubleshooting
- 

## Questions
- 