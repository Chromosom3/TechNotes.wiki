# ADDS and DNS Setup

## Setting Up ADDS:
To install Active Directory Domain Services on a windows server you need to open server manager. Then go to manage, add roles and features, then select role based installation. On the next screen select Active Directory Domain Services and click continue through the wizzard. Once the role is installed you will get a post deployment configuration notification in server manager. Click the notification and promote the server to a domain controller. A wizzard will come up and you will provide the appropriate forest/ddomain information. Be sure to note down your DSRM password as it would be used to recover the directory in case of error. You may see an error about DNS if you dont have existing DNS servers or are uing a .local or some other non TLD. Continue and restart the server to finish the configuration.

***Look into DSRM**


***


## Setting Up DNS:
Once the server restarts you can begin configruing DNS. Once a device gets added to the domain it should automatically create a A record for the system. You should at least see the domain controller as an A record in the DNS server. It would be found under Forward lookup zone your domain name. You will also want to configure a reverse look up zone. To do this go to reverse lookup zones and right click select new zone. From there you can use the defaults and then specify the network ID. The network for this lab is 10.0.5.0/24 so you would just put “10.0.5” as the network ID. To easily create pointer records (PTR) you can find the A record and unlick the update poiunter record then hit apply. Then recheck the box and hit apply. That will create a pointer simply and effectivly. 


***


## Connecting to the Domain:
To connect a windows computer to a active directory domain you must first ensure that the computer's DNS servers point to the domain. You can do ipconfig /all to check the DNS servers or use nslookup DOMAINNAME to check. If you need to change the DNS servers you can go to control pannel, network and sharing adapter options, select the adapter, ipv4, and select manual DNS servers and specify your DNS server. Next navigate to the system part of control panel. Control panel, system and security, system or windows pause break. Then select change settings next to computer name and domain. From there you select domain and put the domain name in. If you did everything right it should prompt for credentials. You will need domain credentials to connect to the domain. Once you authenticate restart the system and it will be on the domain.