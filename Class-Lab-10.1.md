# RIP Lab
### Lab Overview
In this lab, we learned how to configure and troubleshoot RIP v2 by configuring a basic topology, enabling RIP v2, and configuring the networks.

## Important Commands and Vocabulary

### Definitions
- **RIP**: "The Routing Information Protocol (RIP) is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric. RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination. The maximum number of hops permitted for RIP is 15. A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable. Despite this limitation, RIP works great for basic route communications between devices."
- **Gateway of Last Resort**: 

### Commands 
- **version 2**: necessary to use in CLI for RIP v2 to be selected (won't work without it)

## Lab Procedure

We started this lab off with the same starter Packet Tracer file as we did with the "Static Routing" lab. Unlike the previous lab, however, we are configuring the network using RIP. This means routers will learn about neighboring routers and networks through RIP Broadcasts.

![init net](https://github.com/user-attachments/assets/9c6d4ca5-4bca-4e45-9dc8-aa80295d344d)

I am going to start configuration with R2. To configure RIP Broadcasts, I had to do as such:

- In the "config" mode on R2, run `router rip`
- Specify version of RIP with `version 2`
- Add the networks that are directly connected to R2
> for R2, these are `network 192.168.30.0` and `network 10.10.20.0`!

![r2 config](https://github.com/user-attachments/assets/a17e7d2d-bd0e-4291-ad0c-54634ab8a04c)

I repeated these same steps for R1 and R3 to finish configuration.

**R1:**

![r1 config](https://github.com/user-attachments/assets/2fa5812a-d11e-4d38-ae1d-983177f42fc3)

**R3:**

![r3 config](https://github.com/user-attachments/assets/546ff036-3064-45d1-a139-8a4eca98c120)

With this, my networks are configured! My PCs and routers can now all ping each other. I can also check for all the network connections I have/made by exiting config mode in the CLI and using the command `show ip route`. 

**R1:**

![r1 route](https://github.com/user-attachments/assets/da2c6808-f17e-4b6d-bf18-b7e8484e9f4d)

> wondering what gateway of last resort is? check definitions at the top!

**R2:**

![r2 route](https://github.com/user-attachments/assets/451c8947-c18c-4b04-8637-9a40cd8f110a)

**R3:** 

![r3 route](https://github.com/user-attachments/assets/0d75ec8c-90ee-4795-b569-6a2c787a54bd)

Yay! Looks like everything is set up properly. Now, onto inspecting RIP activity! 

Going into simulation mode, I am going to edit the filters so I only see RIP event activity. Clicking the "Capture/Forward" button, I can see the activity occurring. I want to analyze a packet from **R1 to R2**:

![r1 to r2 packet](https://github.com/user-attachments/assets/dfda3a01-ea18-4bb2-b2b8-2317ac06d3da)

In this packet, you can see an Address Family Identifier of two, which means the packet contains routing information for IP addresses. Next, it displays the route tag of zero, which means it is either directly connected or is the default route. We next have the network address 192.168.20.0, which is the net address of Network 2. Subnet mask is /24, and the next hop is 10.10.20.1, or the connection between R2 and R1. Metric 1 indicates that it is the preferred path, or at least a very significant one.

Now, here's a packet from **R3 to R1**:

![{49B6B2FB-4E12-466E-BF4F-DB36E80EA0D4}](https://github.com/user-attachments/assets/85d7d679-34de-41d2-82c7-3c257d598f77)

This packet includes a lot of the same information of the previous one, but has some minor differences. The first difference is that the network address is 192.168.10.0, which is the net address of Network 1. As well as this, the next hop is 10.10.10.2, or the connection between R3 and R1.

**This concludes the work for this lab!**


## Problems/Troubleshooting
- One problem I ran into this lab was being confused on what network/RIP connections should be made. However, I used what I learned from the pre-made connections on R2 to format my connections for R3 and R1. This worked very well and I didn't run into any problems finding the right addresses to use. 
- Another tiny problem I ran into was not knowing if the packet details I was looking at was correct or not. However, I verified I was looking at the right one through some research and analysis of what each field meant.

## Questions
- During my research I noticed that RIP is stateless. Are we going to work with any stateful routing protocols in the future?