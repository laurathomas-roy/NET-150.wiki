# ARP Observation
### Lab Overview
In this lab, we observed ARP operations and how MAC and IP addresses interoperate.

## Important Commands and Vocabulary
- **ARP (Address Resolution Protocol):** network protocol that translates IP addresses to MAC addresses
- **arp -d:** clears arp cache
- **ip -s -s neigh flush all:** LINUX clear arp cache?
- **arp -d x.x.x.x:** LINUX clear arp cache (one value)

## Lab Procedure
First, I cleared the arp cache by running the cmd **arp -d**. This made it much easier to find the ARP packets I was looking for. Next, in Wireshark, I started a capture and pinged my default gateway. By filtering by ARP on Wireshark, I very easily found the two ARP packets. Below shows the ARP broadcast my computer used to find the gateway’s MAC address. The source is my system, and the destination is Broadcast. It asked, “Who has 10.0.17.2? Tell 10.0.17.8:”

![ARP broadcast](https://github.com/user-attachments/assets/04795e4d-4351-4995-a3ea-acdca92b1773)

Below shows the ARP reply from the gateway back to my computer. The gateway is the MAC address ending in 9e, and my computer is the one ending in 9f.

![ARP reply](https://github.com/user-attachments/assets/ad32256c-4f9e-42e1-bec9-dcee4b9edd56)

> The message sent in the ARP request is “Who has 10.0.17.2? Tell 10.0.17.8” and the reply message is “10.0.17.2 is at 00:56:a1:17:9e”

Next, we pinged another student's LAN. Unfortunately, my local VM was not working, so my IP range was different than my classmates'. I instead booted up my Kali VM alongside my Win10 VM on vSphere. This allowed me to ping "myself" on the two different VMs. My Kali VM has the IP 10.0.17.7. I filtered only ARP at the top and I can only see ARP packets this way. Here's what I got:

![Kali ARP](https://github.com/user-attachments/assets/f9a9a50d-8866-429a-8a86-38cdbb2a1a8b)

During this lab, it was important to think about the actual structure of the sequence of an ARP request and response. Below, I drew a picture of how I imagine it. Firstly, the ARP request is broadcasted on the LAN, asking "who has?" Next, my Kali VM replies, as it matches the credentials, and sends the response straight back to my Win10 VM.

![ARP drawing](https://github.com/user-attachments/assets/75e7b28a-8cd7-4a12-9dfa-618596ad2958)

The last step in the lab was to try and ping 8.8.8.8 and capture the ARP packets in Wireshark. When attempting to do this, however, it became clear that this is not possible. When I tried pinging 8.8.8.8, the ARP request and reply were the same as when I pinged my Kali VM. I cannot find the MAC address for the google DNS server. I believe this is because this is not a local address, rather a public one. ARP protocol only works for addresses on my network.

**This concludes the work for this lab!**

## Problems/Troubleshooting
- my default gateway disappeared on my VMware box. Not sure why, but my Ethernet was unrecognized and I was unable to fix it. I instead switched to vCenter to run my VMs.

## Questions
- While not directly related to the lab, I am still having trouble distinguishing different protocols from each other. Is there an easier way to be able to recognize them? Or will it come down to memorization?
- Why exactly did I see my last ARP packets when trying to ping and capture 8.8.8.8? Was this showing me that there was an attempt to reach the servers, or something else?