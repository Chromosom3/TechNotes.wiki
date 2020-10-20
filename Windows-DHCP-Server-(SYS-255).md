# Windows DHCP server

## Intro and Resources
This guide will cover installing and configuring DHCP on a Windows server. This will build off of the [CentOS DHCP Server](https://github.com/Chromosom3/TechNotes/wiki/CentOS-DHCP-Server-(SYS-255)) & [Remote Server Administration Tools (RSAT)](https://github.com/Chromosom3/TechNotes/wiki/Windows-Server-Core-&-Remote-Server-Administration-Tools-(RSAT)) entries in my journal. We will be installing the DHCP server on a Windows Server Core installation using RSAT.

## Feature Installation
We will be using Server Manager to install the role on the remote core server. To do this open server manager and add the server. From there select click "Manage" then "Add Roles and Features". The Add Roles and Features Wizard will now open and you can click next till you see the "Select destination server" screen. Here you must select the server you want to install the DHCP role to. 

![dhcp-1](https://user-images.githubusercontent.com/36739730/96613165-a113f480-12cc-11eb-94ee-5873a28db6af.png)

Now that you have selected the correct server select next. On the "Select server roles" screen check the box next to "DHCP Server" as shown below.

![dhcp-2](https://user-images.githubusercontent.com/36739730/96613166-a113f480-12cc-11eb-8331-2a28d94ec0f7.png)

You can continue with the defaults until the "Confirm installation selections" screen. There you will want to check the box next to "Restart the destination server automatically if required". Then click install.

![dhcp-3](https://user-images.githubusercontent.com/36739730/96613168-a1ac8b00-12cc-11eb-9ff1-7ffe69426f89.png)

Once DHCP is installed you will receive a message saying that configuration is required. In the top right of Server Manager, there should be a yellow icon on the flag. Click it and then select "Complete DHCP configuration". The next screen will ask you for user credentials. If your account is a domain admin it should work if not specify a different user account then commit. 

![dhcp-4](https://user-images.githubusercontent.com/36739730/96613170-a1ac8b00-12cc-11eb-86a4-3000569cf076.png)

![dhcp-5](https://user-images.githubusercontent.com/36739730/96613172-a1ac8b00-12cc-11eb-9e11-2b22d2f3c7e4.png)

## Managing DHCP
Since we are managing the DHCP server using RSAT we will need to install the associated tool for DHCP. Adding the feature is just like adding a role. The only difference is the system you select will be the one you are using to manage the remote server and you will skip the "Server Roles" page. On the "Features" page scroll down till you see "Remote Server Administration Tools (RSAT)" and the expand it, then expand "Role Administration Tools". In there you should see "DHCP Server Tools", check the box next to it and continue through the install. 

![dhcp-6](https://user-images.githubusercontent.com/36739730/96613174-a1ac8b00-12cc-11eb-8ad8-f95ea38982a2.png)

Now that the DHCP tools are installed you can right-click the destination server in Server Manager and select the DHCP option This will open the DHCP tool with the server already selected.

![dhcp-7](https://user-images.githubusercontent.com/36739730/96613175-a2452180-12cc-11eb-9906-bf59a4485d18.png)

Since we just installed the DHCP role on the server it will not have any scopes so it will not issue any addresses. We need to create one. Expand the server then right click on IPv4 and select "Add a Scope". This will open the "New Scope Wizard". Configure the new scope as you see fit for your network. I have included some configuration images below.

![dhcp-8](https://user-images.githubusercontent.com/36739730/96613176-a2452180-12cc-11eb-83e5-2228a15062e1.png)

![dhcp-9](https://user-images.githubusercontent.com/36739730/96613177-a2452180-12cc-11eb-98da-77e9b2679a53.png)

![dhcp-10](https://user-images.githubusercontent.com/36739730/96613179-a2ddb800-12cc-11eb-8fbe-cbd664eac4a0.png)