# Simple Routing Lab
### Lab Overview
In this lab, we 

## Important Commands and Vocabulary
### Commands
- **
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

My next step is to set the interface that each PC is connected to on the multilayer switch

How do you set the gateway address on a workstation in Packet Tracer?

How do you set the IP and subnet mask on different interfaces of a multilayer switch?

How do you enter simulation mode in Packet Tracer?

How do you set which types of packets you want to see in Simulation Mode?

**This concludes the work for this lab!**

## Problems/Troubleshooting
- 

## Questions
- 