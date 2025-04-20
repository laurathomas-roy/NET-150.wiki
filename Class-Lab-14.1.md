## Deliverable 1: 
My first step in troubleshooting was to try pinging the Skiff Laptop to the Foster Laptop to establish that the problem did exist. I found that it did, so I began gathering/analyzing information:
- I have two laptops and two switches, connected by a router
> They are on different subnets (.3.1 & .1.1)
- Both laptops can ping the router
> This tells me the problem does not come from router connectivity
- I checked IP addresses and they are in correct subnet

I know that the problem does not arise from the physical connections or the router. As well as this, I know that there is not a problem with incorrect addressing. With these eliminations, I can declare that a problem probably arises with the default gateway, as the router does not know the proper route to the second laptop.

### Hypothesis #1: There is a misconfiguration with the default gateway
To check this, I looked at the configurations of the default gateway of my laptops, and I immediately identified the problem! The Skiff Laptop did not have an assigned gateway. To fix this problem, I assigned its proper gateway, 192.168.1.1. After doing this, I attempted to send packets again, and it worked! Problem solved! 

![1](https://github.com/user-attachments/assets/2e4616e2-0108-4a6d-936c-c6f815c29610)

I luckily was able to find the problem very fast and without any incorrect hypotheses. I think this method worked perfectly for me, as I kind of ran through how we could configure a network in my head and figured out what step was missed. I was able to spot the problem super fast.


## Deliverable 2: 
For this challenge, I started with the same process. I however immediately noticed that one of the connections was red. I knew this meant that the physical connection was not working rather than just the network connection. Here is what I know:
- I have the same network scheme with the same subnets
- Only Foster can ping the router
> This must be a problem with router connectivity
- The CNCS Router -> Skiff Switch connection is red
> Physical connection issue

I know the problem must arise from physical connectivity with the router and Skiff Switch.

### Hypothesis #1: The router interface for the Skiff Switch is not turned on
To test my hypothesis, I navigate to the router config -> FastEthernet0/1. I was able to see that the port was in fact turned off! I turned it on and tested pings again. However, it was still not working. Under that same config menu, I noticed that the IP address and Subnet Mask was not configured.
 
### Hypothesis #2: The router interface for the Skiff Switch is not configured correctly.
To test my second hypothesis, I changed the IP configuration to the correct configuration, following the configuration for FastEthernet0/0 to ensure I do it properly. I made the IP address 192.168.1.1 and the Subnet Mask 255.255.255.0. Now, I test pings again. And… It works!

![2](https://github.com/user-attachments/assets/f6e157dd-98b2-4d7a-9e59-d6570e120c97)

This problem was found really fast and troubleshooting was super easy. I was able to spot the incorrect physical configuration quickly and knew from past experience what must be wrong. I had also eliminated a lot of the other potential problems, so I knew what my next step in troubleshooting would have to be.

## Deliverable 3: 
Initially looking at this network configuration, I know that there are no physical connections that are incorrect. I started with the process of testing pings for each PC, both to each other and to the router. Here were my findings:
- 10.10.10.0 network is able to ping each other
> Not a problem with this netconfig
 -No PCs can ping Router
> Most likely a problem with router interface configuration
- PC4 can’t be pinged by any PCs or router
> Again, most likely a problem with router

### Hypothesis #1: Router is not configured correctly
I went into the router and did not see any misconfiguration, disproving my hypothesis. I also checked the IP configurations of the PCs to see if they were different from the router configuration, and this was not the case. Back to the drawing board!

### Hypothesis #2: Switches are not configured properly
I know that the only other piece of hardware that could be configured incorrectly was the switch. I checked the configurations on the switches, and noticed that the interfaces were set to Trunk instead of Access. That’s the only difference I noticed with how I usually configure my network, but I don’t think that would cause a problem. Again, back to experimenting.

### Hypothesis #3: Network configuration in another part is not configured properly
I scoured each piece of hardware for discrepancies, using the PDU + simulation tool to help my process. I again noticed the problem arose with the router, so I checked again and eventually noticed the network interfaces were swapped!! That took me an extremely long time to see, but I did! I swapped the two cable connections, and pinging again, it worked!

![3](https://github.com/user-attachments/assets/7548b2ad-5a9f-4efd-9ab3-b5b4e394950f)

This example took me a lot longer than the first two, as the difference was SO small it was hard to notice. However, I knew through the simulation that it HAD to be a problem with the router, so I refused to give up.


## Deliverable 4:
Looking at this network configuration, I can tell that it will be a lot more complex and probably harder to troubleshoot. Again, to start, I try pinging what I can. This is what I gathered:
- Physical connections look good, all green
> Likely not a problem with cabling/ports turned off
- Only failed pings come from when a left-side device tries to ping Router3, or a right-side device tries to ping Router1
> Static routing might not be properly configured, as the routers do not know how to navigate to the correct places (boo static routing)
- All routers can ping one another

### Hypothesis #1: Static routing is not configured properly on one/multiple routers
To test this hypothesis, I first entered the static configuration of Router1. Router1 had two routes, which looked fine. Checking Router3, I noticed that it only had one static route, when it needed two. This was likely part of the problem. I used Router1’s static configuration as a guide to help me make Router3’s second static route. Before I did this, however, I made note of each IP address for each interface to make my work less confusing. I ran the command ip route 192.168.10.0 255.255.255.192 192.168.10.129 and this solved the problem!

![4](https://github.com/user-attachments/assets/f392ccd2-3a76-4f35-836b-6c034479509f)

I despise static routes and was really REALLY confused during this challenge, as I still don’t fully grasp the concept. However, I heavily relied on what was used on the other two routers and applied the correlations to the added static route. With applying what I already had and knew, I was able to create the next route much easier than starting from nothing.

## Deliverable 5: 
This one was approached like the others before, I first tried pinging everything. I am a bit nervous for this one as I’ve never used a multilayer switch before.

Unsuccessful pings came from:
- Second floor devices to one another
- Guest Laptop 2 to Multilayer Switch
- Guest Laptop 2 to all other devices
> Physical connections look good/green

From what I’ve seen, I infer that there is a misconfiguration with Guest Laptop 2 and its VLAN or IP configuration, as all other devices are able to communicate with one another.
 
## Hypothesis #1: Guest Laptop 2 is misconfigured somehow, likely VLAN
To check the VLAN configuration, I have to look at the 2nd Floor Switch VLAN database, as well as the Interface configuration. The database looked fine, but checking the interface the Guest Laptop was assigned to showed me my problem: the VLAN config had the default selected, rather than the Guest configuration. I swapped it to the correct configuration and everything worked!

![5](https://github.com/user-attachments/assets/066b735b-1080-445b-83c9-0102d0940c94)

This troubleshooting was a lot easier than I thought it would be and made a lot of sense to me, as I feel like VLANs make sense to me. I was able to find the problem very fast and fix it without any problems!
