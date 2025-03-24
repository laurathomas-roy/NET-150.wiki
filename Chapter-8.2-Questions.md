## Assignment 5-1: Router Fundamentals (5th edition textbook)

### #1: Explain why 5,000 systems on a single layer 2 network might be a problem:
**Answer:** This might be a problem due to mass broadcasts being sent out on the single layer 2 network, causing congestion and other adjacent problems.

### #2: T/F: A network with multiple layer 2 switches - but no layer 3 routers is called a flat network.
**Answer:** True

### #3: A network which allows communication between multiple broadcast domains is called a:
**Answer:** **layer 3** network or a **routed** network.

### #4: The term to describe a networking device that allows data to enter and exit a LAN is:
**Answer:** gateway

### #5: In example 8-1, what is the first thing the source host (10.10.20.2 subnet mask 255.255.255.0) does when attempting to send a packet to 10.1.1.1 (subnet mask 255.255.255.0)?
**Answer:** 10.1.1.1 is not on the subnet, so you need to arp for the default gateway.

### #6: In Table 8-2 - how many networks (aka subnets) is the router connected to?
**Answer:** Three

### #7: Review Figure 8-5. If the Desktop on the Left sent a packet to the Desktop on the right:
**Answer:** The source and destination **MAC** addresses would change as the packet crossed each router. The source and destination **IP** addresses would stay the same as the packet crossed each router.