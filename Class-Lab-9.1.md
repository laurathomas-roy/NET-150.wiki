# Static Routing Lab
### Lab Overview
In this lab, we set up static routing on a preexisting Packet Tracer file.

## Important Commands and Vocabulary

### Commands 
- **ip route <prefix> <mask> <ip address>**: command used to establish static routes

### Vocab
- **static routing**: "a method where routing decisions are made based on pre-configured, fixed routes, rather than adapting to real-time network changes, and requires manual configuration by network administrators"\
- **routes**: tell routers how to reach other networks, include network address, subnet mask, and which of its interfaces to send out of

> definitions taken from web, not my own words

## Lab Procedure

To start off this lab, I downloaded the pre-made Packet Tracer file, which looked like this:

![packet tracer file](https://github.com/user-attachments/assets/b3a5b85f-20b0-4117-a932-76e87b8077a0)

Selecting PC0, I can examine its IP address as `192.168.30.3`, and its Default Gateway as `192.168.30.31`. I can also examine that I am unable to ping the default gateway from PC0, but I am able to ping PC1. Lastly, I examined I could not ping any other PCs outside of PC0 and PC1. 

I believe the pings to the other networks failed because we have not yet set up our static routing or RIP (we will be configuring Static in this lab). Because of this, the routers cannot properly route to one another.

So, let's set it up!

Selecting R1 and navigating to the CLI, I want to go into "config" mode.
> this can be done by typing `enable` and then `config terminal`

R1's route configuration is as such:

![R1 static config](https://github.com/user-attachments/assets/c7b6d7f2-9628-40c2-8f75-05b74bff5449)

> notice how these provide routes to Network 3 and Network 1! this note can help with figuring out future static routes.

R2's route configuration is similar to R1's, but a little different:

![R2 static config](https://github.com/user-attachments/assets/07eb031c-79e2-4856-80fa-214e3c8bbbe0)

> on R2, there are three routes rather than just two. this is because R2 (and R3) need to know how to navigate to all three networks. it is different than with R1 because R1 has a direct connection to Network 2.

Lastly, I had to come up with the correct routes for R3. Based on the routes for R1 and R2, this is what I came up with:

![R3 static config](https://github.com/user-attachments/assets/a10e4d27-4e46-4e6e-bd05-5ef5a7fa125c)

Now that my static routes were set up, I could test them through pings:

![successful pings](https://github.com/user-attachments/assets/077727c8-75aa-403d-96e2-34a843b8a355)

All of my pings came back successful, so I know my static routes were working properly!

I want to now see all of the routes I have on each router. I can do this by typing `exit` to leave config mode and running the command `show ip route`. I did this on R1 first:

![R1 show routes](https://github.com/user-attachments/assets/8631993f-89c2-44d3-9573-9e9d795de353)

> Running this command, it shows how 10.0.0.0/24 is directly connected and there are two subnets. As well as this, it tells me there are three direct connections and two static routes connected via 10.10.10.2.

And then on R3:

![R3 show routes](https://github.com/user-attachments/assets/018b3326-c0a7-49dc-b2cb-3d5a1e875611)

> Running the same command on R3 shows me how 10.0.0.0/24 is directly connected and there are two subnets. As well as this, it tells me there are two direct connections and three static routes connected via 10.10.10.1.

This interface shows the same static routing information as in the CLI in a more readable form:

![R3 static UI](https://github.com/user-attachments/assets/e3549957-2110-45cb-a348-72db35cd80ce)

### **What would the challenge be with using "static routes" for large networks?**

Using static routes on large networks would be an extreme hassle. With this method, you need to know what connections you would like to make and set those connections individually on each router/network device. With dynamic routing, there is much less manual labor, saving time and dissipating the margin of error for configuration.


**This concludes the work for this lab!**


## Problems/Troubleshooting
- I was REALLY confused for a long time on how to configure R3 for static routing. It took some trial and error, but I eventually really studied R1 and R2's configurations and tried to mimic them. I found their correlations and applied them to R3, and it eventually worked out!

## Questions
- Why was I not able to ping the default gateway? Is that an intentional outcome or just a "me" problem?