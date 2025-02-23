# Classful Subnetting Lab
### Lab Overview
In this lab, we used packet tracer to set up /27 networks from scratch. We were introduced to serial links and RIP to allow the routers to communicate with one another.

## Important Commands and Vocabulary
### Vocabulary
- **RIP (Routing Information Protocol**: helps routers find best destination/route
- **PDU (Protocol Data Unit)**: PDUs are used in networking and communications, control data's delivery. A packet is a type of PDU.

## Lab Procedure

For this lab, I am following the video provided to us to help configure the network. Along with this, I am using the network configuration that I created in the 6.1 Lab for addresses:

![networks](https://github.com/user-attachments/assets/ed33757a-4e73-4809-8646-95d5ecc697b4)

The first step of the lab was to make three separate networks with Joyce, Foster, and Skiff.

![first step](https://github.com/user-attachments/assets/538a7d1d-b733-4201-9276-4ba13ea2b9b3)

On each router, I added a Serial Port, which allowed for connectivity between routers. 

![serial port](https://github.com/user-attachments/assets/f124cfce-c719-45ba-9b67-991c56f51f41)

I connected the routers using the Serial DCE connection. I did my configuration as such:

![serial config](https://github.com/user-attachments/assets/049430ed-7f54-414e-b0bc-18a48bb94ef1)

I also made sure to add the *192.25.10.0* network to the RIP routing, so it could be recognized between the routers. This allows them to communicate properly. I configured the devices using the IP addresses I had used for the previous lab, making sure to use one after the network address and one before the broadcast. This led me to having a finished configuration which allowed me to communicate between routers:

![finished config](https://github.com/user-attachments/assets/9c81e232-3f78-40e3-b596-ac2d5f9c93b1)

**This concludes the work for this lab!**

## Problems/Troubleshooting
- One big problem I had for this lab was getting really confused with all of the different numbers and IPs. I kept confusing them for one another, especially as the video did not have the same network configuration as I used. To combat this, I made sure to label each network accordingly so I could easily look back at my packet tracer file to see which network was under what subnet. My confusion made for a much longer experience, but getting familiar with each network made it easier as I went.
- Continuing on this confusion, there were several times where I had typed the wrong IP address in a box and then my pings would not work. Troubleshooting consisted of going back to each device and triple checking and fixing. Again, becoming familiar with the numbers I was working with and really understanding why I used them helped so much.

## Questions
- What do the different clock speeds do? Why did we choose 64000?