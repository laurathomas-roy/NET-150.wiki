![cidr chart](https://github.com/user-attachments/assets/9ed8e488-6971-4ae0-bf39-e1905f90f7db)

![net chart pt1](https://github.com/user-attachments/assets/ce4cac5d-7ea7-4b78-ac15-55933b93df91)

![net chart pt2](https://github.com/user-attachments/assets/440be83a-de0b-46f2-9dfb-45aa2e2746fd)

![packet tracer config](https://github.com/user-attachments/assets/74201e65-845e-4fdf-80e0-14745464a273)

![West Router Static Config](https://github.com/user-attachments/assets/0e5d37b6-9755-436a-bd48-a614ebf05c5d)

![East Router Static Config](https://github.com/user-attachments/assets/734a68d1-dab7-4f42-8755-edeb51684a4e)



When SalesWest1 tries to ping SalesEast, it tries to send packets to the address. It compares its subnet mask with its subnet mask to see if they are on the same network. In this case, they are not, so it knows it must send the packets to the default gateway to send it out of the local network. Next, the packet gets sent to the East router to be sent. The East router checks the routing table to see if it knows how to forward the packets. However, since the two routers are not connected, the router does not know where to send the packets, leading to the packets not being sent and an error message is received.


- Include entry for "Static Routing" on Edge Routers
- Include any issues/troubleshooting steps
