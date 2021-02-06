# pfSense DHCP

## Summary:
This Tech Journal entry will cover configuring DHCP using a pfSense router as the host.


## Configuration: 
Log into the pfSense web GUI. The default username and password will be admin and pfsense respectively. 


![Untitled](https://user-images.githubusercontent.com/36739730/107131552-85e1ea80-68a5-11eb-96ec-46c2bf90029c.png)


Once you are logged in navigate to Services, DHCP Server. This is where you will configure the DHCP server. Select the option to Enable DHCP server on LAN interface. Configure the range with your start and end addresses. Then configure the DNS servers, gateway, domain name, maximum lease time, and default lease time. See configuration below. 

![Untitled](https://user-images.githubusercontent.com/36739730/107131559-98f4ba80-68a5-11eb-9383-99bac5876eae.png)

![Untitled](https://user-images.githubusercontent.com/36739730/107131569-a5791300-68a5-11eb-990a-4fd9ce189def.png)


Make sure to hit the save button at the bottom of the page or the changes will not take effect.