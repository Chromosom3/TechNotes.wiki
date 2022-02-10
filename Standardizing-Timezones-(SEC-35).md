# Lab3-1

**Standardizing on Timezone**

comment out this line in /etc/rsyslog.conf

![Untitled](Lab3-1%20098f29df91b447b89eafea289e883d22/Untitled.png)

![Untitled](Lab3-1%20098f29df91b447b89eafea289e883d22/Untitled%201.png)

```jsx
sudo vi /etc/rsyslog.conf
sudo systemctl resatrt rsyslog
logger -t test whattimeisit
sudo cat /var/log/syslog | grep whattimeisit
```

This was done on log, web, and rw

Double check this file on web 

![Untitled](Lab3-1%20098f29df91b447b89eafea289e883d22/Untitled%202.png)

![Untitled](Lab3-1%20098f29df91b447b89eafea289e883d22/Untitled%203.png)