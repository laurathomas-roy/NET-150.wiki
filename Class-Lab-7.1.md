# VLSM Lab
### Lab Overview
In this lab, we both wrote out our own subnets for a multiple-router network, as well as implemented these plans into a Packet Tracer document.

## Important Commands and Vocabulary

### Commands 
- **version 2**: necessary to use in CLI for RIP v2 to be selected (won't work without it)

## Lab Procedure

This lab was split up into two parts, the first part for creating the network and subnets, and the second for physically using and creating the networks in Packet Tracer.

### Part One

The first part of the lab was relatively simple and fun. I used the same formatting for creating the subnets as a previous lecture video. This lab was a bit different from the other one, so I had to adjust some values. Here was the parameters for our network:

![starting network](https://github.com/user-attachments/assets/6658b382-893f-46a8-a949-9bc191b5ed4b)

From here, I made a chart of the subnets, working highest number of hosts to lowest:

![net chart](https://github.com/user-attachments/assets/dc74268f-b9f2-4c7f-966e-2ff17e736d9d)

> We assigned subnets from the highest host to the lowest host because it makes calculations much easier and efficient! There are a lot less wasted addresses this way.

I found this chart pretty fun to make, and I enjoyed trying to mess around with making formulas in my Google Sheet document. Now that I have my subnets along with their IP ranges, I could begin to build a network on Packet Tracer.

### Part Two

The Packet Tracer portion of this lab was a lot more difficult, simply due to the manipulation of different numbers and calculations that got really confusing really fast. This is what I did in order:

- Deploy all devices into the environment
- Connect devices using copper straight-through wires (routers use serial DCE connection)

![image](https://github.com/user-attachments/assets/578be46f-5777-4521-9e8c-ea1599dc0338)

- Put in interface info on routers

**North-AM Router**:

![image](https://github.com/user-attachments/assets/0783f0ef-5bdb-40be-a13a-f6cdf25a7d36)

> sales

![image](https://github.com/user-attachments/assets/3ac986f2-63cb-454f-9e37-d4ce12bafa96)

> accounting

![image](https://github.com/user-attachments/assets/6b1cacb1-29ea-48f1-8428-0c52cfc3010c)

> HR

**Mumbai Router**:

![image](https://github.com/user-attachments/assets/f7f9d50c-f59d-480f-b7b9-6723fe5ca6fc)

> engineering

![image](https://github.com/user-attachments/assets/214af389-3086-4912-8f83-0979d4f79985)

> manufacturing

- I used the network chart to assign the IP addresses of each device, using the router interface as the Default Gateway. I also make sure the Subnet Mask is correct and correlates properly with my chart.

- Set RIP to v2 in CLI by typing **version 2**

- Use the NA/unused subnet as the point-to-point connection between routers

**This concludes the work for this lab!**



## Problems/Troubleshooting
- This lab was really hard for me at first, as I was dealing with a lot of numbers and configurations. However, I took a step back, and tried to get the simple configurations to work before moving on to making the ENTIRE thing work. For example, I made sure that each LAN's connections worked before connecting to their respective router, and THEN working on those connections. It made the workflow a lot less frustrating knowing I had certain numbers correct before moving on.
- I kept on running into the problem that my PDUs would fail to transmit, and I felt really frustrated. However, I remembered about the ARP cache, and how Packet Tracer takes a ping or two to recognize a connection. After trying several times to send packets, they eventually worked. It all came down to fast-forwarding and resending.

## Questions
- What would I do if I wanted to connect more switches than can be connected to a router? Is there a way to get more ports, or do I need to include another device?