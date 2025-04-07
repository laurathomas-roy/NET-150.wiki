## Topics to Study:
### Routing
- Broadcast Domains and the Need for Routing
- Difference between switching and routing tables
- Contents of a routing table
- Static vs Dynamic Routing
- General config steps for static routing (do not need to memorize commands)
- Benefits of Dynamic Routing
- Routing Protocols as a Protocol
- IGP vs EGP
- Distance Vector vs. Link State
- RIPv2 general description of how it works
- RIPv2 general description of how to configure
### VLANs
- Definition of VLAN
- Benefits of VLANs
- VLANs and layer 3
- Access vs Trunk Ports
### Wireless Networking
- Benefits of Wireless Networks
- 802.11 Wireless Standards
- Access Point
- SSID
- WI-FI Channels
- WI-FI Security (WPA2)

## Quiz Overview
switching occurs at layer _2 data link of the OSI model

switching tables include _mac addresses and physical switch _ports

routing occurs at layer _3 of osi model

* 

found in routing tables:
network addr, subnet mask, next hop

*

ip route <net addr> <subnet> <next hop> : static routing

*

protocol that allows routers to share net info with one another is _dynamic routing protocol

*

routing protocol used in org: interior

router broadcasts entire table every min: rip

method that send hellos and status updates: link state vectors

only counts hops and not bandwidth: static

*

group of devices configured to communicate as if they were attached to same were even though they are located on # of different LAN segments: VLAN

*

routers: layer 3 broadcast domains are typically bounded

*

used for connected end devices to network and can only be assigned to single VLAN: access ports

carry multiple VLANs used to connect switches and allows for the VLANs to span across multiple switches: direct ports

*

on corporate network, hosts on VLAN can communicate with each other, unable to communicate w hosts on another. What is needed to allow communication?

router with subinterfaces configured on the physical interface connected to switch

*

open packet tracer and create 2 VLANs with two PCs and appropriate IP addresses configured

2 switches, two pcs on each (one red one blue), red needs to talk to red, blue needs to talk to blue

two different LANs using two different IPs

show successful pings between alike groups, unsuccessful pings between non-alike groups

*



*



*


