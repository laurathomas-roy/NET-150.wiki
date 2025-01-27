## Quiz Notes
* **Hubs** work at the **Physical** layer of the OSI Reference Model
* **Switches** operate at the **Data Link** layer of the OSI Reference Model
* LANs communicate with **MAC addresses**
* When a node on a LAN wants to communicate with another node and they know that nodes Name, but not their LAN address, they ask everyone on the network using the **broadcast address**
* The switch port and mac address are stored in a **switch lookup table**

## Key Terms
* **ARP (Address Resolution Protocol)**: used to map an IP address to its MAC address
* **Broadcast**: data transmission sent to all connected devices, sends an ARP request
* **Hubs**: "should be recycled," made of amplifiers, **everything is a broadcast**
* **Switches**: learn MAC addresses, stores port/MAC address in table
* **Managed Switch**: allows network admin to monitor/config/manage network features
* **Store-and-Forward Switch**: only take in one frame, checked before any forwarding/actions with the data packet towards destination
* **Cut-through Switch**: instantly sends frame without checking, could send errored frames
* **Adaptive Cut-Through Switch**: combines the two, has error threshold and when it is exceeded, will switch types used
* **Switch Latency**: length of time data packet takes to enter/exit switch
* **Bridge**: adjacent to a 2-port switch, only one access point to another
* **ARP Cache**: temp storage of MAC addresses recently contacted
* **arp -a**: allows you to view ARP cache contents in cmd prompt
* **Frame (of data)**: bottom layer of data, is what is transferred over the network, similar to packet

![{OSI Model}](https://github.com/user-attachments/assets/47d86e60-f50a-4c60-8966-6244bf3e6352)

## Most Important Takeaways
### **Hubs vs. Switches**
* Hubs are on Physical Layer, Switches on Transport Layer
* Hubs broadcast to all devices, Switches to specific
* Hubs less secure, Switches more secure (identify intended device)
* Hubs slower, Switches faster (data transfer)