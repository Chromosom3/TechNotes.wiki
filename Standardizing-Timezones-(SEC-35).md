We will want to update our systems to use a standardized timestamp format. This new format will help when reviewing logs from multiple sources and will even include the system timezone when logging. This can help you correlate events across systems in different timezones. 

The first thing we will want to do is comment out this line in /etc/rsyslog.conf

![Untitled](https://user-images.githubusercontent.com/36739730/153341932-a871d034-46c8-42df-abd0-96d42f48c954.png)

Below you can see the difference between the previous log format (first two whattimeisit messages) and the new format (last whattimeisit message).

![Untitled 1](https://user-images.githubusercontent.com/36739730/153341903-60fee36b-8d2e-444c-9c22-ec9195381655.png)


To achieve the things mentioned above you will want to run the following commands. Note you really only need to edit the rsyslog.conf file and restart the service. The rest is just so you can compare the logs before and after the change. 
```bash
logger -t test whattimeisit
sudo vi /etc/rsyslog.conf
sudo systemctl resatrt rsyslog
logger -t test whattimeisit
sudo cat /var/log/syslog | grep whattimeisit
```
These changes were implemented on log01-dylan, web01-dylan, and rw01-dylan. 

Now we can double check the `/etc/rsyslog.d/sec350.conf` configuration file and ensure it is pointed to our log server. The image below shows the proper configuration file that we want. 

![Untitled 2](https://user-images.githubusercontent.com/36739730/153342380-60b95d00-4e0d-4d71-a81f-833bc0ef2f27.png)

If that file is correct you should be able to see the new log format in Graylog as shown in the image below. 
![Untitled 3](https://user-images.githubusercontent.com/36739730/153342479-ba134619-9b23-4ed6-a6ac-0422e6aa1db1.png)
