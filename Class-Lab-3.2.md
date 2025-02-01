# Exploring Broadcast Domains
### Lab Overview
In this lab, we explored ICMP, or Internet Control Message Protocol. We explored how devices on the LAN interact with each other as opposed to devices NOT on the LAN interact. 

## Important Commands and Vocabulary
- **ICMP (Internet Control Message Protocol):** set of rules that devices use to communicate network errors, monitors network operation
- **OUI (Organizationally Unique Identifier):** first half of MAC address, identifies manufacturer of NIC
- **NIC (Network Interface Controller) Specific:** second half of MAC address, unique to device

## Lab Procedure
First, I opened both my Windows 10 VM and my Kali VM. In my win10 VM, I opened a Command Prompt as administrator and Wireshark. 
> It is important to run cmd as administrator so I can clear the ARP cache if necessary! 

Next, I captured myself pinging 8.8.8.8. In the capture, I noticed two protocols: ARP and ICMP. There were eight ICMP packets: two for each ping (request and reply). The source MAC address is VMware_a1:d9:9f (00:50:56:a1:d9:9f), which is my win10 VM. The destination MAC address is VMware_a1:17:9e (00:50:56:a1:17:9e). Looking back at Lab 3-1, I noticed that this was the same MAC address I got for my default gateway. Because of this, I don't think that this can be the Google Server's MAC address. Adding to this, the OUI of the MAC address is "VMware," and this does not seem like it would be related to Google's Servers.

Part two of the lab was to ping a partner and get their IP address. I am pinging my Kali VM since I do not have a partner and do not have a properly working image on Workstation Pro. I captured myself pinging my Kali VM on Wireshark, and again got eight ICMP packets. In the ping reply, the source MAC is VMware_a1:c7:4f (00:50:56:a1:c7:9f) and the destination MAC is VMware_a1:d9:9f (00:50:56:a1:d9:9f). Checking my Kali VM, I typed **ip address** to pull up information regarding the network connections, including the MAC address for the VM. This MAC address matches the one that I pinged:

![Kali MAC](https://github.com/user-attachments/assets/87bb915f-9e2b-4e65-8e0c-dfee23d7d74e)

The last step was to capture both sides of this ping request. Running Wireshark on both PCs, I pinged my Kali VM from my Win10 VM. On my workstation, the source MAC address is 00:50:56:a1:d9:9f and the destination is 00:50:56:a1:c7:4f. On my Kali workstation (aka my “partner”), the source MAC address is the same. This is because my Win10 is the one who pinged the Kali VM, and that request is exactly the same on both captures. 

![ICMP packets](https://github.com/user-attachments/assets/8d650352-3c8b-4a53-9ace-c504485c272a)

I believe that the packets sent are the same because the ping request and replies were sent from my Win10 VM and received from my Kali VM, and this interaction wouldn’t change the source and destination MAC addresses. The same packets are being sent and received, as the ICMP packets are responsible for monitoring network operation.

**This concludes the work for this lab!**

## Problems/Troubleshooting
- I did not run into any problems during this lab! Yay!

## Questions
- Why can't I access the Google Server's MAC address? Are there specific reasons for this? Is there a way to do it?