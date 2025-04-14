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

**This concludes the work for this lab!**



## Problems/Troubleshooting
- 

## Questions
- 