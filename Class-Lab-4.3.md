# Simple2- Network Packet Tracer Lab
### Lab Overview
In this lab, we continued to explore Packet Tracer by setting up a simple network with two networks.

## Important Commands and Vocabulary
### Commands
- **no shutdown**: command used in router CLI to turn on Router Interfaces
### Vocabulary
- **Inbound/Outbound PDU (Protocol Data Unit)**: unit of data coming into/leaving the system
- **NVRAM**: non-volatile random-access memory, type of computer memory that can store data even when the computer is off

## Lab Procedure

The first step of this lab was to configure the network properly. I connected the devices as such with the **copper straight-through**:

![config](https://github.com/user-attachments/assets/c08cf6ca-998c-46df-ad4f-149630d22f54)

> foster network address will be 192.168.3.0/24 and skiff will be 192.168.1.0/24!

Going onto the router, I make sure the router interfaces are TURNED ON!!! This caused me a lot of trouble in the lab, because I thought I was doing something wrong. I went into the CLI and typed no shutdown on both interfaces, which made it so the connection would go through. 

Next, I assigned the IP 192.168.3.1 and subnet mask 255.255.255.0 to the Interface connected to the Foster Network by going to CNCS Router > Config > FastEthernet0/whatever i used for it. I also assign the IP 192.168.1.1 and subnet mask 255.255.255.0 to the Interface connected to the Skiff Network by doing the same thing.

On the Laptop and Server, I set up their IP, mask, and gateway. I assigned them as such:
- Laptop: IP 192.168.3.20, mask 255.255.255.0, gateway 192.168.3.1

- Server: IP 192.168.1.40, mask 255.255.255.0, gateway 192.168.1.1

Once everything is configured, I can try to ping the server from the laptop.
> The first request usually times out just because of the way Packet Tracer works, not because its misconfigured!

![ping](https://github.com/user-attachments/assets/4e35d208-d205-484b-9072-5963524d3ad4)

The next part of the lab is Traffic Analysis. I start this by opening simulation mode, which is located in the bottom-right corner. Going into the web browser of the laptop, I typed in the IP address of the server to access it. Simulation mode makes it so I can see what is happening hop-by-hop, moving forwards and backwards if needed. I can see step-by-step how the packets move this way.


![image](https://github.com/user-attachments/assets/ca848b5d-79d1-4ce5-b464-46883272a5ae)
>I found it really interesting that I got directed to an actual website for the server!

I can click on the forward arrow in Simulation Mode to complete these hops, and I stop when I see an HTTP packet. Reviewing the packet details, I am able to see tons of information, including the Inbound/Outbound PDU. I am able to see the Source/Destination MAC, as well as the Source/Destination IP addresses:

![pdu details](https://github.com/user-attachments/assets/44c2b6be-414c-4218-9df7-42d1bd387944)

I went back to Real-Time mode after doing this, by clicking on the tab next to Simulation Mode. Going into the router > Config > Save NVRAM. This would allow me to save my configuration even when the router is turned off. 

Going to the Physical Tab still in the router, I turned off the router using the off button:

![image](https://github.com/user-attachments/assets/55ec3fce-d48f-46fc-ad2f-264796b72dac)

I turned it back on after a few seconds, and fast-forwarded to get the network links back. I made sure that my configuration was saved in my router by checking the Interface IPs are still there:

![reset router](https://github.com/user-attachments/assets/ec124ab5-3aac-4752-b041-885af374367b)

**This concludes the work for this lab!**

## Problems/Troubleshooting
- A huge problem I ran into was not being able to make a proper connection between my router and switches. I tried changing the cables being used, the ports used, and even remade the configuration from scratch. I realized after rereading the lab a few times that I missed the part where I turn on the router interfaces, as I didn't think this step would be what was causing the issue. Right after typing the command in the CLI, everything worked just fine!

## Questions
- Are there ways to configure the websites directed to differently? Could I make the server IP direct me somewhere else instead?
- What would happen if I put the two devices on the same subnet instead of different ones? Would anything change?