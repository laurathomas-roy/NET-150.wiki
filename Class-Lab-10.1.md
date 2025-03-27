# RIP Lab
### Lab Overview
In this lab, we learned how to configure and troubleshoot RIP v2 by configuring a basic topology, enabling RIP v2, and configuring the networks.

## Important Commands and Vocabulary

### Definitions
- **RIP**: "The Routing Information Protocol (RIP) is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric. RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination. The maximum number of hops permitted for RIP is 15. A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable. Despite this limitation, RIP works great for basic route communications between devices."

### Commands 
- **version 2**: necessary to use in CLI for RIP v2 to be selected (won't work without it)

## Lab Procedure

![{D4C374EB-0489-4416-B150-E852C4B24D73}](https://github.com/user-attachments/assets/9c6d4ca5-4bca-4e45-9dc8-aa80295d344d)

![{D8D2065E-0349-45ED-BB4A-B2447DDB2D4A}](https://github.com/user-attachments/assets/2fa5812a-d11e-4d38-ae1d-983177f42fc3)

![{878C16C7-D58B-46B0-806A-6C014ABCB5DD}](https://github.com/user-attachments/assets/a17e7d2d-bd0e-4291-ad0c-54634ab8a04c)

![{F6C6E9A0-9412-42C0-BDA1-332C2D2A38B5}](https://github.com/user-attachments/assets/546ff036-3064-45d1-a139-8a4eca98c120)

![{EB6CB034-1FB4-47A0-89E7-A5D244A650BF}](https://github.com/user-attachments/assets/da2c6808-f17e-4b6d-bf18-b7e8484e9f4d)

![{CBE332B6-558D-4A77-9255-8ED9103735B2}](https://github.com/user-attachments/assets/451c8947-c18c-4b04-8637-9a40cd8f110a)

![{5787A8FD-5C76-4C17-A457-3E32700E5482}](https://github.com/user-attachments/assets/0d75ec8c-90ee-4795-b569-6a2c787a54bd)

![{427FF5C1-ED61-426C-8AD2-447110C7B5EE}](https://github.com/user-attachments/assets/dfda3a01-ea18-4bb2-b2b8-2317ac06d3da)

![{49B6B2FB-4E12-466E-BF4F-DB36E80EA0D4}](https://github.com/user-attachments/assets/85d7d679-34de-41d2-82c7-3c257d598f77)


**This concludes the work for this lab!**



## Problems/Troubleshooting
- This lab was really hard for me at first, as I was dealing with a lot of numbers and configurations. However, I took a step back, and tried to get the simple configurations to work before moving on to making the ENTIRE thing work. For example, I made sure that each LAN's connections worked before connecting to their respective router, and THEN working on those connections. It made the workflow a lot less frustrating knowing I had certain numbers correct before moving on.
- I kept on running into the problem that my PDUs would fail to transmit, and I felt really frustrated. However, I remembered about the ARP cache, and how Packet Tracer takes a ping or two to recognize a connection. After trying several times to send packets, they eventually worked. It all came down to fast-forwarding and resending.

## Questions
- What would I do if I wanted to connect more switches than can be connected to a router? Is there a way to get more ports, or do I need to include another device?