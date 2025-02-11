# Simple Routing Lab
### Lab Overview
In this lab, we worked more in Packet Tracer with Multilayer Switches and explored the Simulation Mode.

## Important Commands and Vocabulary
### Vocabulary
- **subnet mask**: number that identifies the network and host parts of an IP address
- **default gateway**: router that allows devices to access other networks, first path that information takes when a device doesn't know where to go
- **layer 2 header**: AKA Data Link Layer, type of metadata that contains basic information about a frame, such as the source and destination addresses
- **layer 3 routing**: process that directs data packets across a network based on their IP addresses, used to route traffic between VLANs and to other destinations

## Lab Procedure
The first step of this lab was downloading and opening the lab41-starter.pkt file from Canvas. I am starting with this:

![starting network](https://github.com/user-attachments/assets/dff6cb28-dfaa-41e2-b266-92d69c99e352)

My next step is to assign IP addresses and subnet masks to each of the PCs. I achieved this by clicking on the PC > Config > FastEthernet0 > IP Configuration. My IP addresses and subnet masks are the following:

![ipconfig](https://github.com/user-attachments/assets/db41eaa6-06a7-4861-a254-2a57fc3ba1a3)

Subnet masks are sets of 32-bit decimal numbers (the same as IP addresses) which dictate how many bits get used for the network as opposed to the host. For example, we are using the subnet mask 255.255.255.0. This signifies that the first three octets are used for the network, and the last octet is used for the host. In our lab, the networks are not on the same subnet, since their IP addresses have different third octets. 

To ping across different networks (devices aren't on the same subnet), I have to define the gateway address for the devices. This is done by going to the PC > Config > Settings > Gateway/DNS IPv4. 
> It's important to make sure the "Static" setting is selected, not "DHCP"!

A default gateway is a device that acts as the exit point for local area networks, such as the one being used in our lab. Default gateways allow the devices in the network to access other networks. My default gateways are being set as such:

![default gateways](https://github.com/user-attachments/assets/3cf595f1-a815-41aa-8b0d-771d219d9e4d)

My next step is to set the interface that each PC is connected to on the multilayer switch to match the gateway IP we just defined, since this switch also has layer 3 routing capabilities and will serve as the gateway for all three machines. To do this, I clicked Multilayer Switch > Config > FastEthernet0/(1-3). The interfaces will be assigned as such:

![interfaces](https://github.com/user-attachments/assets/ae955387-a887-49cd-b669-5666425ee9c5)

> Because each port is a distinct interface, they have to be all be given their own address!

This is all I have to do for configuration. I can now try to ping PC1/2 from PC0. I know it works because the pings succeed after one failed packet! 
> the fail comes from not having ARP table information and the fact that it's how Packet Tracer works.

![successful pings](https://github.com/user-attachments/assets/08aca092-bc2c-4a15-bac6-4263bfe4ddea)

This next part of the lab deals with Packet Tracer's Simulation Mode. I click "Simulation" in the bottom right corner, and the panel will appear. I only want to see ICMP, so I clicked "Edit Filters" and unselected everything else. 

Now, I pinged PC1 from PC0, and I was able to see this happen in the simulation window. The source and destination MAC addresses of the packet as it arrives at the switch are shown below:

![switch arrival](https://github.com/user-attachments/assets/b3bb5291-3a93-4bb4-ae23-e6d00d70714c)

The source and destination MAC addresses of the packet as it leaves the switch:

![switch departure](https://github.com/user-attachments/assets/0cca706d-9abe-49ad-b46a-ddd2138af765)

The destination MAC of the packet arriving at the switch matches the source MAC of the packet leaving the switch because the switch flips them when forwarding the packet further. This is due to how switches forward packets along, looking MAC addresses up in its table, finding the correct port, and then sending the packet to the port using the source MAC as the new destination MAC. 

**This concludes the work for this lab!**

## Problems/Troubleshooting
- I ran into the problem of getting confused on which tab was for which part of the assignment, and I kept getting turned around. I made sure I looked at the images given in the lab, as well as read the lab thoroughly, and I was able to correctly assign everything.
- I kept getting confused by the source and destination MAC addresses in the Simulation Mode portion of this lab and it made it difficult for me to visualize what was happening. To fix this, I found a specific string in the MAC addresses and memorized it, so I could look at it and know which was which.

## Questions
- What other differences are there in multilayer switches as opposed to regular switches? Which is better to use practically?