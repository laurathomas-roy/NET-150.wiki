# WLAN Lab
### Lab Overview
In this lab, we built a simple and secure Wireless LAN (WLAN) in packet tracer using WPA2 for authentication and encryption.

## Important Commands and Vocabulary

### Commands 
- **

## Lab Procedure

Starter file:

![start](https://github.com/user-attachments/assets/cf091cb3-8d1f-4839-b536-69df50675d34)

The first step of this lab was to define what devices would be implemented, along with Interfaces, IP addresses, Subnet Masks, and Default Gateways. This has been provided for us:

![config1](https://github.com/user-attachments/assets/ef332145-1441-4be9-823a-ba7d1da8a9b3)

![config2](https://github.com/user-attachments/assets/e8a238c4-7034-4c5f-91b5-7380914f114f)

Using these, I can begin configuring a wireless router (WR).
- click WR > GUI tab
- set Internet Connection type to Static IP
- configure Internet IP address using the addressing table

![wr gui](https://github.com/user-attachments/assets/f6d0ad30-4bd3-4a62-9ffe-71c28ceb94c5)

Now, we want to configure the network setup.
- scroll down to Network Setup > Router IP > set IP address to the WR's LAN address and subnet mask (192.168.0.100)
- enable the DHCP server
- scroll to the bottom and save settings

![wr gui2](https://github.com/user-attachments/assets/ad67835c-1a62-4dfe-93b9-b91130c0deeb)

The last step in the WR configuration is to configure wireless access and security.
- at the top of the WR gui window, select Wireless and set the Network Mode to Wireless-N Only
- set the SSID to what I would like to call my network (I made mine Office)
- disable SSID Broadcast > save settings

![wr gui3](https://github.com/user-attachments/assets/dbabfcd9-b2c3-4110-be64-701e47b255e0)

- select Wireless Security from the top of the WR gui window
- change Security Mode from Disabled to WPA2 Personal
- make a passphrase! mine is chocolate:)
- save settings!

![wr gui4](https://github.com/user-attachments/assets/bc9af541-18cd-47f8-bcb4-dba9acedf242)

The Wireless Router has now been properly configured. Now, it's time to configure a Wireless Client!

The first step of this is to configure Laptop1 for wireless connectivity.
> b/c SSID broadcast is disabled, Laptop1 must be manually configured with the proper SSID and passphrase to establish a connection to the router!

- click Laptop1 > Desktop > PC Wireless > Profiles tab > New
- name the new profile "Wireless Access"

![desktop lap1](https://github.com/user-attachments/assets/6ff9339c-5815-49ab-91ec-f61b7dca4bea)

![new profile lap1](https://github.com/user-attachments/assets/c23b2eea-2274-4726-b7c6-4c22357df644)

- on the next screen, select Advanced Setup (leave Infrastructure Mode on)
- manually enter the SSID of the network on Wireless Network Name > next

![profile lap1](https://github.com/user-attachments/assets/a2e7625e-c452-45a0-8984-2086dfce9297)

- keep Obtain network settings automatically (DHCP) selected > next
- on Wireless Security, select WPA2-Personal as the encryption method > next
- enter my pre-shared key (chocolate) > next
- save > Connect to Network

Now, I should have connectivity! My next step here is simply verify Laptop1's wireless connectivity and IP addressing configuration. 

- as shown, the signal strength and link quality indicators ensure that there is a strong signal.
- by clicking More Information, I can see details of my connection, including IP addressing info.

![lap1 connectivity](https://github.com/user-attachments/assets/d91e1dc1-99cc-40f1-9443-520fdd0be444)

![more info lap1](https://github.com/user-attachments/assets/5dc4562f-46d4-460d-97d3-f2f2f103fd76)

- I can now close this window.

The last step of configuration is to replicate what I did on Laptop1 on Laptop2 and Laptop3.




**This concludes the work for this lab!**



## Problems/Troubleshooting
- 

## Questions
- 