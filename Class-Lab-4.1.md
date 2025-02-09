# Observing ARP in Packet Tracer
### Lab Overview
In this lab, we simulated a small network of four PCs and a switch. We explored what the ARP cache looks like, as well as how communication works between the devices.

## Important Commands and Vocabulary
### Commands
- **arp -a**: see entries in the ARP table (if there are any)
- **show mac-address-table**: command used in packet tracer (in root CLI prompt of switch) to show the MAC address table
### Vocabulary
- **switch**: connects devices on a network, allowing them to communicate with each other and share resources
- **subnet mask**: number that identifies the network and host portions of an IP address
- **MAC address table**: database that stores information about the MAC addresses of devices connected to a network

## Lab Procedure
To start this lab, I opened up Cisco's Packet Tracer and logged in using my credentials. I selected and dragged a 2960 switch onto the workspace, as well as four PCs. 
> to quickly select multiple PCs, I can Ctrl+click the device I'd like to have multiple of!

Hovering over the different computers, I am able to see each of their configurations. The MAC address of the ethernet adapter on PC0 is 00D0.D385.32D7. The IP address is currently not set. On the switch, there are MAC addresses assigned, but there are NOT IP addresses assigned.

Clicking on PC0, I went to the command prompt and typed **arp -a** to see if there are any entries. However, there were no entries found. This makes sense, as there have been no connections to the devices.

![arp -a no response](https://github.com/user-attachments/assets/65174160-64e6-4ab2-ae7a-46b8651a68c4)

I then assigned IP addresses to each PC on the same network (10.10.10.x) with the subnet mask 255.255.255.0. I clicked on the PC and went to FastEthernet0 to do this.
>This means that they share the same subnet mask with each other. I have used 10.10.10.x for each address, meaning that they will be able to communicate with each other much easier, as the computers will be able to communicate directly with each other, rather than needing a router or other form of communication.

I was able to go to the switch and go on the CLI to show the MAC address table. I typed the command **show mac-address-table** to do exactly what it sounds like. Before cable connections, it is blank, which makes sense since there hasn't been any connections or communications. After cabling, however, I was able to ping each PC with each other and get different results from my CLI command. 
> If the prompt looks like **Switch>**, I type **enable** to enter admin mode

> If the prompt looks like **Switch (config)#**, I type **exit** to get back to basic mode for admin

![network](https://github.com/user-attachments/assets/5cdb6eae-3e8d-401d-9762-54842cef0979)
> Here's a screenshot of my connections of PCs to the switch!

![ping](https://github.com/user-attachments/assets/744e4507-f75a-4505-903c-2bf03a5de21a)
> Here's a screenshot of a successful ping between PC0 and PC3!

After making these pings between all of the PCs, the MAC address table has changed:

![MAC table](https://github.com/user-attachments/assets/7acdc489-550b-4a80-9dcb-351a6617ebfc)

The **arp -a** command results also changed:

![arp -a works](https://github.com/user-attachments/assets/08a4ad6a-f101-4981-9bdf-ff1c51a7cb35)

**This concludes the work for this lab!**

## Problems/Troubleshooting
- One problem I ran into was losing my file, as it wouldn't let me download it from Google Drive. I ended up restarting the lab, bur this let me get more practice with Packet Tracer!

## Questions
- What would happen if I didn't keep them on the same network? For example, if I made one of the IP addresses 10.10.9.100, would there be a different outcome?
- Same question with the subnet mask: what would happen if I changed it?