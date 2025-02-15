# Routing Lab
### Lab Overview
In this lab, we worked with a three-LAN network, as well as explored how Packet Sniffers work.

## Important Commands and Vocabulary
### Vocabulary
- **Router-PT-Empty**: has ten slots for mounting interfaces, creates network architectures by adding network interfaces to the architecture
- **PT-ROUTER-NM-1CFE Module**: Fast Ethernet network module that can be used in routers to connect to switches, ideal for wide range of LAN applications, autosensing 10/100BaseTX or 100BaseFX Ethernet
- **Packet Sniffer**: monitors and analyzes network traffic, can be hardware or software, captures data packets travelling between devices

## Lab Procedure

To begin this lab, I am beginning the configuration of a network. I am using the **Router-PT-Empty** this time. To add modules to the router, I have to:
- click on the router > physical tab > click the off switch
- drag and drop **PT-ROUTER-NM-1CFE Modules** into the three right-most slots
- turn router back on!

![empty router config](https://github.com/user-attachments/assets/01366b9d-3078-4815-8969-d86f1eb4a1db)

> this provides me with three fast ethernet interfaces: 0/0, 1/0, and 2/0

I next created the network as such:

![network config](https://github.com/user-attachments/assets/4d8c0d76-2836-4357-a99b-bab8108b45ee)

The lab didn't tell me how to do this, but I had to do the same thing I did with my router to the switch. I added **FOUR** PT-SWITCH-NM-1CFE modules to the right-most side of my switch. There is an extra because I have three devices to connect to, as well as the router.

![switch config](https://github.com/user-attachments/assets/e3c4fe77-f249-4447-9af0-6cd0a0643ae1)

> I had to complete the **no shutdown** command on my router to allow connectivity to the devices.

I configured my IPs as such:
- **LAN1**: 192.168.10.0/24, gateway 192.168.10.1
- **LAN2**: 10.10.10.0/24, gateway 10.10.10.1
- **LAN3**: 14.20.18.0/24, gateway 14.20.18.1
- **Subnet Mask:** 255.255.255.0

For LAN1, I clicked on each PC and went to FastEthernet0. I set the IPv4 address to 192.168.10.x, as this will make it be on the correct network. The subnet mask will be as declared enough. On the normal settings, I set the gateway to 192.168.10.1, which is the same as the IP configuration on the router.

![specific PC config](https://github.com/user-attachments/assets/a517af7a-4729-4748-bf88-3a63eace58f0)

The same can be done for LAN2 and LAN3.

![network config](https://github.com/user-attachments/assets/a01ade77-364b-4ef5-a6e4-37250d06b0d6)

Now, I have all of the interfaces configured. I can now ping the **Ping Me** PC from my **HELLO!** PC. **Ping Me** has an IP of 14.20.18.10 and **HELLO!** has an IP of 192.168.10.10.

![ping!](https://github.com/user-attachments/assets/8aafad86-6991-4835-867b-c96d8fc09348)

> It was quite interesting when I mistyped the IP of "Ping Me," I got a reply from 192.168.10.1, my gateway for LAN1!

The second part of this lab is adding a sniffer to our network. It is located under **End Devices**. I placed it between my switch and my router.
> The video provided gave me the wrong information, as I need to use a copper cross-over connection, not a copper straight-through.

Next, I made sure everything still ran by pinging the "Ping Me" PC. I can see the packets caught by the sniffer by clicking it > GUI > Incoming Packets. I looked for ICMP to find the ping packets.

I was able to find the pings to and from each of the PCs, finding eight ICMP packets total. Here's an example of what the Sniffer GUI looked like:

![switch sniffer GUI](https://github.com/user-attachments/assets/a3d72cf9-c549-45a7-a969-42a0686b05b4)


For this last part, I replaced the switch with a hub. The results were insanely different from my switch results.

![hub sniffer GUI](https://github.com/user-attachments/assets/930e9125-a90d-4403-8f34-afe3b6cd3c66)

With the hub, there are no other protocols/packing incoming except for ARP and ICMP. I was able to recognize a broadcast to all devices on the hub, as opposed to a direct connection with the switch. The hub will capture all network traffic from all devices on the network, but that was unfortunately not seen because there was no other traffic occurring at the time.

**This concludes the work for this lab!**

## Problems/Troubleshooting
- A problem I ran into this lab was trying to work on it on my laptop. Because of this, I wasn't able to select certain tabs because of weird aspect ratios, making it literally impossible to complete. To combat this, I waited until I had access to a second monitor and completed it there. It unfortunately hindered my lab experience quite a bit.
- When I was trying to ping "Ping Me," I kept getting, "Reply from 192.168.10.1: Destination host unreachable. I was very confused why the ping wasn't going through. I ended up checking my configurations, and then retyping the ping. I realized I had mistyped the IP of "Ping Me"!! Correcting this, everything worked correctly.
- I couldn't get the sniffer connection to work. I tried doing tons of research and kept rewatching the video, but couldn't find anything. I ended up trying an automatic connection, and it changed the copper straight-through to a copper cross-over. The video provided gave me the wrong information, as I need to use a copper cross-over connection, not a copper straight-through. This worked for a connection.

## Questions
- What is the significance of placing the modules in the three right-most slots? Why not randomly placed?
- Why did I not see any other activity from the hub when I was on the sniffer? Why did I see more activity with the switch?