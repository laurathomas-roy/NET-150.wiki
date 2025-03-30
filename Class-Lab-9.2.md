# Static Routing Lab pt2

### Lab Overview

In this lab, we configured two routers and multiple subnets using static routes.

## Lab Procedure

This lab directly followed [[Class Lab 9.1]], which was **incredibly** helpful in figuring out what to do. For this lab, we were tasked with "setting up a network for a small business with 2 sites - West and East.  The organization has been assigned 154.103.16.0/21 as it's network address.  It needs to be subdivided into the following networks:"

- SalesWest (300 users)
- FinanceWest (200 users)
- SalesEast (100 users)
- FinanceEast (50 users)
- EAST-WEST link for the routers

The first thing to do was to complete a table including subnet name, net address, subnet mask, lowest usable IP, highest usable IP, and the IP for the default router. I used this CIDR chart I made to help me with deciding what subnet mask to use and how to increment each subnet:

![cidr chart](https://github.com/user-attachments/assets/9ed8e488-6971-4ae0-bf39-e1905f90f7db)

This is what I came up with for the subnetting scheme:

![net chart pt1](https://github.com/user-attachments/assets/ce4cac5d-7ea7-4b78-ac15-55933b93df91)

![net chart pt2](https://github.com/user-attachments/assets/440be83a-de0b-46f2-9dfb-45aa2e2746fd)

> i got confused on what the IP for default router should be, so i don't know if this is right or not. sorry!

The next step was to create this network in Packet Tracer using _2960 switches_ and _PT-Router routers_. I also used a _Serial DTE cable_ to connect the routers together. Here's what that looked like:

![packet tracer config](https://github.com/user-attachments/assets/74201e65-845e-4fdf-80e0-14745464a273)

I then configured the network (not the static routes yet though) using the chart I had made.

### What happens when SalesWest1 tries to ping SalesEast?

When SalesWest1 tries to ping SalesEast, it tries to send packets to the address. It compares its subnet mask with its subnet mask to see if they are on the same network. In this case, they are not, so it knows it must send the packets to the default gateway to send it out of the local network. Next, the packet gets sent to the East router to be sent. The East router checks the routing table to see if it knows how to forward the packets. However, since the two routers are not connected, the router does not know where to send the packets, leading to the packets not being sent and an error message is received.

Now, it's time to configure routing! Using what I did in [[Class Lab 9.1]] as inspiration, I added static routes to the East and West routers to enable pings across the West and East sites. Here's the configuration for the West Router:

![West Router Static Config](https://github.com/user-attachments/assets/0e5d37b6-9755-436a-bd48-a614ebf05c5d)

![west router cli](https://github.com/user-attachments/assets/fbd9f82a-4fef-4d76-af46-96233fcfab1a)

And for the East Router:

![East Router Static Config](https://github.com/user-attachments/assets/734a68d1-dab7-4f42-8755-edeb51684a4e)

![east router cli](https://github.com/user-attachments/assets/7f41f8cf-90fa-4f30-be05-69a5bb83f07f)

> As well as these commands used, I used the command `no shutdown` to enable connectivity to the switches. I also used `show ip route` to check for proper configuration.

With everything configured, I could now test by pinging. I successfully pinged between SalesWest1 and SalesEast, as well as between FinanceWest and FinanceEast:

![successful pings](https://github.com/user-attachments/assets/bdf4883a-4899-4106-95f6-c5479bbbf642)

**This concludes the work for this lab!**

## Problems/Troubleshooting
- Same as the previous lab, I ran into issues figuring what the static routes should look like. I used what I did in 9.1 to help me, as well as some research online. After trial and error, I figured it out, successfully configuring static routing!
- I sometimes got the subnet masks confused, since I had used different CIDRs for each subnet. To make the process less confusing, however, I kept the chart I made next to me on a separate monitor throughout the lab.

