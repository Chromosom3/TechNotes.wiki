# Network & Security Controls
This section of my tech journal is dedicated to my network and security controls class I took this class in my second semester of junior year. 


## Topics:
<ul>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Working-with-VyOS-(SEC-350)">Working with VyOS<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Setting-Up-Syslog-(SEC-350)">Setting Up Syslog<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Graylog-Setup-(SEC-350)">Graylog Setup<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Standardizing-Timezones-(SEC-35)">Standardizing Timezones<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Segmentation-(SEC-350)">Segmentation<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Network-Firewalls-(SEC-350)">Network Firewalls<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Port-Forwarding-&-Jump-Box-(SEC-350)">Port Forwarding & Jump Box<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/WireGuard-Remote-Access-(SEC-350)">WireGuard Remote Access<a/></li>
<li><a href="https://github.com/Chromosom3/TechNotes/wiki/Configuring-TLS-on-Nginx-(SEC-350)">Configuring TLS on Nginx<a/></li>
</ul>

## Network Topology
### Week 9
#### Map
![SEC-350-Week9](https://user-images.githubusercontent.com/36739730/161173977-e16dc705-8e9f-4a68-85f0-2df7d3b39853.png)


#### Table
|Hostname|Network| IP Address|
|------|-------------|-------------|
| edge01-dylan | WAN | 10.0.17.137 |
| | DMZ | 172.16.50.2 |
| | LAN | 172.16.150.2 |
| | WG | 10.0.99.1 |
| fw-mgmt-dylan | LAN| 172.16.150.3 |
| | MGMT | 172.16.200.2 |
| traveler-dylan | WAN | 10.0.17.37 |
|  | WG | 10.0.99.100 |
| jump01-dylan | DMZ | 172.16.50.5 |
| nginx01-dylan | DMZ | 172.16.50.5 |
| dhcp01-dylan | LAN | 172.16.150.5 |
| wks01-dylan | LAN | DHCP |
| log01-dylan | MGMT| 172.16.200.10 |
| mgmt01-dylan | MGMT| 172.16.200.11 |






### Week 4
#### Map
![SEC-350-Week4](https://user-images.githubusercontent.com/36739730/154170447-101159a3-8173-4837-ac42-9db6450e37c4.png)

#### Table
|Hostname|Network| IP Address|
|------|-------------|-------------|
| fw01-dylan | WAN | 10.0.17.137 |
| | DMZ | 172.16.50.2 |
| | LAN | 172.16.150.2 |
| fw-mgmt-dylan | LAN| 172.16.150.3 |
| | MGMT | 172.16.200.2 |
| rw01-dylan | WAN | 10.0.17.37 |
| web01-dylan | DMZ | 172.16.50.3 |
| log01-dylan | MGMT| 172.16.50.5 |
| wks01-dylan | LAN | 172.16.150.50 |
| mgmt01-dylan | MGMT| 172.16.200.11 |


### Week 2
#### Map
![Network Map](https://user-images.githubusercontent.com/36739730/152257503-e7e5474b-65f6-47a9-b4ec-845e764900ea.png)

#### Table
|Hostname|Network| IP Address|
|------|-------------|-------------|
| fw01-dylan | WAN | 10.0.17.137 |
| | DMZ | 172.16.50.2 |
| | LAN | 172.16.150.2 |
| rw01-dylan | WAN | 10.0.17.37 |
| web01-dylan | DMZ | 172.16.50.3 |
| log01-dylan | DMZ | 172.16.50.5 |

