# Observing LAN Activity
### Lab Overview
In this lab, we observed the traffic across our LAN through Wireshark. We sent ping requests to both our default gateways and an external website, and analyzed how the Wireshark captures were the same/different.

## Important Commands and Vocabulary
- **Wireshark**: free/open-source network analyzer, captures/analyzes network traffic
- **MAC address**: unique identifier for a device on a network, consists of a 12-digit hex number, physically attached to NIC
- **ARP (Address Resolution Protocol)**: translates IP addresses into MAC addresses
- **ipconfig /all**: displays info about all the network interfaces
- **default gateway**: primary access point in a network that allows devices to connect to other networks (ex. router)
- **NIC (Network Interface Card)**: hardware component which allows for network connection in a device, acts as bridge
- **ICMP (Internet Control Message Protocol)**: used by network devices to report errors/diagnose problems, used in tracert/ping to show how information is transmitted, sends success/failure messages

## Lab Procedure
The first step of this lab was to ping my default gateway. Firstly, I used the command **ipconfig /all** to show me the information about all network interfaces. I recorded the IP address of my default gateway from the results of this. Next, I opened Wireshark and started a capture of the Ethernet interface. While capturing, I went back to the command prompt and pinged my default gateway (ping x.x.x.x). This ping would be captured by Wireshark and I will be able to analyze it. Once done pinging, I stopped the Wireshark capture. 

Within this capture I was looking for the ICMP Ping Request/Response packets. I was able to find this easily by sorting the protocols by name and scrolling until I found the correct one. Once I clicked on the packet, a prompt appeared below giving details/analyses of what was happening. Here, I found the source and destination information. My request and response packets looked as such:

![request and response packet](https://github.com/user-attachments/assets/6e0caedc-75b1-44cf-ac67-a74f9061ae8b)

From this capture, I was able to tell that my MAC address of my workstation's NIC, or Network Interface Card, was **08-00-27-0C-CD-A5** and the MAC address of my default gateway router interface was **00-00-5E-00-01-6D**. This makes sense, as in the request packet, my workstation's NIC is the source and the gateway is the destination. 

> When pinging a domain/network, it is sent to the gateway to be able to connect to other networks if necessary.

The next step of this lab was to ping a website, **www.timeslive.co.za**. When pinged, it pinged the domain's IP address, **142.250.80.19**. I took the Wireshark capture the same way, and I looked at the ICMP request packet. It looked like this:

![website request](https://github.com/user-attachments/assets/69a15051-8605-464c-b856-95a108f15ba3)

Interestingly, the source MAC address is the same for both request packets. As well as this, the MAC address is the same for both destinations. They stayed the same because of the way pinging network communication works within a local network. When pinging my default gateway, packets are exchanged between my workstation and the gateway, both on the same LAN. When pinging the website, the website’s IP address is not on the same network as my device. The ICMP request is sent to my default gateway, as the default gateway is what allows my workstation to access other networks. I see the same MAC addresses because I am examining the packets sent to and from my device and my gateway.

**This concludes the work for this lab!**


## Problems/Troubleshooting
One problem I ran into was not understanding what a NIC was. This is not a term I have been previously familiar with, so it took a bit of research to know what I was looking for. I however was able to understand it after a bit of digging, and it made it much easier to know what to look for in the lab. Another problem I had was not understanding how the packets were being sent/received initially, so I wasn't sure which MAC addresses were my workstation's NIC and which were the default gateway. After a bit of thought and consideration about what was really happening, it made sense and felt like a very simple answer.

## Questions
- I did lots on research on NICs, but I still don't understand it completely. Are the MAC addresses for my workstation itself and my workstation's NIC different? Or are they the same thing?
- What were all of the other protocols doing within Wireshark while I was capturing? Are they background processes, or were they related to me using the command prompt to ping?