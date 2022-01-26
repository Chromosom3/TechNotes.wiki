# Setting Up Syslog

## Intro

In computing, syslog is a standard for message logging. It allows
separation of the software that generates messages, the system that
stores them, and the software that reports and analyzes them. [Wikipedia](https://en.wikipedia.org/wiki/Syslog)

## Syslog Server Setup

The first thing we will do to setup our syslog server is allow the syslog traffic through the firewall. No point in running the service if it can’t communicate with clients. Since we are doing this on CentOS we will use `firewall-cmd` to setup firewall rules. Syslog uses TCP and UDP port 514 by default. The firewall commands should be `firewall-cmd --add-port=514/tcp --permanent` , `firewall-cmd --add-port=514/udp --permanent`, and `firewall-cmd --reload`. You can use `firewall-cmd --list-all` to view if the rules where created successfully. You can also use `netstat -tupan | grep 514` to look at the active sockets on TCP or UDP port 514. 

![Untitled](https://user-images.githubusercontent.com/36739730/151206604-7b7c7be6-9d05-4b25-b9fc-571b4e3753b4.png)

Now that the firewall is configured let's move on to the syslog service. We will edit the `/etc/rsyslog.conf` file to allow it to accept remote logs. You will want to ensure that the following lines are uncommented. 

![Untitled](https://user-images.githubusercontent.com/36739730/151206606-4ba07a57-bba5-43ad-af80-862fb062c39c.png)

From there you can restart the syslog service on the server to apply the changes. Use  `systemctl restart rsyslog`. 

## Syslog Client Setup

Setting up syslog on a client is relatively simple. We will create a new file in `/etc/rsyslog.d/` and name it whatever we want. In this case, the file will be called `sec350.conf`. The image below shows the contents of the `sec350.conf` file. 

![Untitled](https://user-images.githubusercontent.com/36739730/151206608-9e26dec2-2528-4c10-a8d0-800f29f170df.png)

The `user` portion of the line indicates the syslog facility. The `notice` section is the syslog priority. The single `@` indicates that the traffic will be sent via UDP (you can use `@@` for TCP). The final section, `172.16.50.5`, indicates the IP address of the remote syslog server. From here we will want to restart the syslog service for the new setting to apply. This is done with `systemctl restart rsyslog`.  You can use `logger -t test TESTMESSAGE` to test if logs are being sent to the server. Just remember to use `tail -f /var/log/messages` on the remote server.