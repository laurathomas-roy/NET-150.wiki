# Intro to Packet Tracer and Deploying/Pinging Devices
### Lab Overview
In this lab, we were introduced to Cisco Packet Tracer and its capabilities. We learned how to deploy and cable network devices to simulate a network system.

## Important Commands and Vocabulary
- **Packet Tracer**: free network simulation that allows you to create/configure network topologies and see how they interact.
- **switches**: devices that control flow of data, allow devices to communicate in a LAN.

## Lab Procedure
I first installed **Cisco Packet Tracer** on my win10 VM, and I enrolled in the **Cisco Packet Tracer 101 Course** once I made a free account through **Cisco Network Academy**. Making an account and enrolling in this course allowed me to use Packet Tracer freely and without a limit on how many saves I can use. 

I then began the lab, making a simple network system with PCs and switches. I first navigated to the Switches tab and deployed two **2960 switches**. Next, I navigated to the End Device category and deployed six PCs, more specifically **PC-PTs**. I deployed them as such:

![deployed devices](https://github.com/user-attachments/assets/67665f88-541f-47b5-803b-7e1c25be069d)

The next step was to connect the PCs to the switches using cables. I navigated to the Connections category and first selected the **Copper Straight-Through cable**. These cables were directed from the PCs to the switches, PC0-PC2 being connected to Switch0, and PC3-PC5 being connected to Switch1. The connection from and to the PCs and switches are **FastEthernet0 to FastEthernet0/(1,2,3)**. The connections will be as such:

- PC1 FastEthernet0 to Switch0 FastEthernet0/2
- PC2 FastEthernet0 to Switch0 FastEthernet0/3
- PC3 FastEthernet0 to Switch1 FastEthernet0/1
- PC4 FastEthernet0 to Switch1 FastEthernet0/2
- PC5 FastEthernet0 to Switch1 FastEthernet0/3

Lastly, I needed to connect the two switches to each other. This was done by selecting the **Copper Cross-Over cable**. This cable from Switch0 to Switch1 uses a **Gigabit0/1** interface from each side. There will be orange triangles that blink for a bit, signifying that there is not a connection yet. However, they will eventually turn green, signifying a connection. I placed my name on my finished network system by selecting the "Place Note" icon on the screen. My final product looks like this:

![finished network system](https://github.com/user-attachments/assets/9de96bdf-908f-47cd-8c13-f097710d2ff8)

The last part of this lab was to ping one PC from another. This was first done by selecting PC0 and navigating to the Configuration tab. For interface, I selected **FastEthernet0**. When prompted, I typed **192.168.3.200** for the IP address and **255.255.255.0** for the Subnet Mask. I repeated this process for PC1, but changed the IP address to **192.168.3.300** to simulate two different devices on the same network. In PC0, I navigated to the Desktop window and selected the **Command Prompt**. This brings me to a terminal, which I can then type in. To ping the other PC (PC1), I typed:

**ping 192.168.3.200**

This sends four packets from PC0 in an attempt to make a connection with PC1. I know my ping is successful because I sent four packets, received four packets, and lost zero. Here's that connection:

![ping PC1](https://github.com/user-attachments/assets/3e3b69a1-556a-49e8-8f7c-bb89c8f55915)

This concludes my work for this lab!

## Problems/Troubleshooting
One problem I ran into was trying to open Packet Tracer. It asked that we created a Cisco Network Academy Account, but it wouldn't let me log in and use Packet Tracer after I made one. I unfortunately still have not figured it out completely, and have been using the guest account to complete this lab. It fortunately allows for three free saves, so it worked for the purpose of this lab. Other than this, the lab felt pretty straightforward for me and I didn't find much issue with it, other than figuring out how to navigate the GUI.

## Questions
- I noticed during the lab that there were a lot of different types of cables offered. What are the differences in the cables, and what are the others used for?
- I thought it was really interesting how I could ping one PC from another within Packet Tracer. What are the other capabilities of this software? How far can it go?
- I noticed there were many types of switches listed. What are 2960 switches? Why did we use these over other ones?