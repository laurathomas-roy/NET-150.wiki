# ARP Observation
### Lab Overview
In this lab, we observed ARP operations and how MAC and IP addresses interoperate.

## Important Commands and Vocabulary
- **ARP (Address Resolution Protocol):**
- **arp -d:** clears arp cache

## Lab Procedure
First, I cleared the arp cache by running the cmd **arp -d**. This made it much easier to find the ARP packets I was looking for. Next, in Wireshark, I started a capture and pinged my default gateway. By filtering by ARP on Wireshark, I very easily found the two ARP packets.

**This concludes the work for this lab!**


## Problems/Troubleshooting
- my default gateway disappeared on my VMware box. Not sure why, but my Ethernet was unrecognized and I was unable to fix it. I instead switched to vCenter to run my VMs.

## Questions
- 