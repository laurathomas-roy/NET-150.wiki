# Exploring Broadcast Domains
### Lab Overview
In this lab, we 

## Important Commands and Vocabulary
- **ICMP:** 


## Lab Procedure
First, I opened both my Windows 10 VM and my Kali VM. In my win10 VM, I opened a Command Prompt as administrator and Wireshark. 
> It is important to run cmd as administrator so I can clear the ARP cache if necessary! 

Next, I captured myself pinging 8.8.8.8. In the capture, I noticed two protocols: ARP and ICMP. There were eight ICMP packets: two for each ping (request and reply). The source MAC address is VMware_a1:d9:9f (00:50:56:a1:d9:9f), which is my win10 VM. The destination MAC address is VMware_a1:17:9e (00:50:56:a1:17:9e). 

**This concludes the work for this lab!**

## Problems/Troubleshooting
- 

## Questions
- 