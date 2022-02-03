For this lab, we will be setting up Graylog. When working on this I followed the documentation found [here](https://docs.graylog.org/docs/centos) to set up everything. 

The first thing we are going to want to do is to install Java Open JDK. In this lab, we will be using version 11. To install run `sudo yum install java-11-openjdk-headless.x86_64 -y`. Once that is installed we will want to add the MongoDB repository to yum. To do this run `sudo vi /etc/yum.repos.d/mongodb-org.repo` then enter the following into the file: 

```bash
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```

Now that the repository is set up we can use yum to install the package. Run `sudo yum install mongodb-org -y` to install MongoDB. 

Now that we have MongoDB installed let's set up the service. Run the following commands to enable, start, and check on the service. 

```bash
sudo systemctl daemon-reload
sudo systemctl enable mongod.service --now
sudo systemctl status mongod
```

You should see something like this. 

![MongoDB](https://user-images.githubusercontent.com/36739730/152280579-4d8c870d-05fc-485a-9e88-56678ff38469.png)


Two dependencies down! Time to get the third and final one setup. We will now need to add the Elastic Search repo to the system. To do this run the following commands: 
 

```bash
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
sudo vi /etc/yum.repos.d/elasticsearch.repo
```

In the new file that was created paste the following information. 

```bash
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```

Now that we have the repository setup let's install Elastic Search with `sudo yum install elasticsearch-oss -y`. Once installed we will need to configure Elastic Search. Edit the configuration file with `sudo vi /etc/elasticsearch/elasticsearch.yml`. You want to change the `cluster.name` value to `graylog` and append `action.auto_create_index: false` to the end of the file. See the images below for an example of how it should look. 

![Elastic Cluster](https://user-images.githubusercontent.com/36739730/152280631-e2c69808-35ee-42c2-832d-58bf54a6306a.png)

![Elastic Auto Index](https://user-images.githubusercontent.com/36739730/152280648-a4ba9a7d-dc10-4e6b-821e-431569044144.png)

Now that we have finished setting up Elastic Search lets enable and start the service. Use the following commands to accomplish this, note you don’t need the last one. The last command is just for verifying the service is working. 

```bash
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch --now
sudo systemctl status elasticsearch
```

See the example output below. 

![Elastic Status](https://user-images.githubusercontent.com/36739730/152280743-54355316-a3c4-4d7d-8989-6c0493d8949d.png)

Finally, we are done with dependencies! Let's install Graylog. We have two options here. We can either install Graylog with the additional enterprise and integrations plugins to just by itself. For this lab I choose to install Graylog with all the plugins. To do that run the below commands.

```bash
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins -y
```

If you don’t want the plugins just run `sudo yum install graylog-server -y`. Now that we have the package installed let's configure the Graylog config, use `sudo vi /etc/graylog/server/server.conf` to edit the file. We will need to adjust the `password_secret`, `root_password_sha2`, and the `http_bind_address` values. See the images below for some examples on how to do that. The documentation in the configuration file is pretty self-explanatory. 

`password_secret`

![Password 1](https://user-images.githubusercontent.com/36739730/152280779-369b373a-ab28-44d1-a56b-6f4007b53ed4.png)

`root_password_sha2`

![Password 2](https://user-images.githubusercontent.com/36739730/152280797-af5739f8-ecd1-4080-ad70-55b207258761.png)


`http_bind_address`

![Bind Address](https://user-images.githubusercontent.com/36739730/152280819-20efd41d-bd52-47a3-aa69-8f70030163d9.png)

We are now ready to start the Graylog server! Run the following commands to get the service running. 

```bash
sudo systemctl daemon-reload
sudo systemctl enable graylog-server --now
sudo systemctl status graylog-server
```

![Graylog Service](https://user-images.githubusercontent.com/36739730/152280847-5cf75c8c-c788-461e-b9e8-7183442aa065.png)

Since Graylog has a web interface we want to access remotely we will need to open ports on our firewall. Use the following commands to open the ports and confirm that they are open. 

```bash
sudo firewall-cmd --add-port=9000/tcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

![Firewall 1](https://user-images.githubusercontent.com/36739730/152280890-cf0981af-44b9-4359-9168-9a6425806771.png)


We can finally navigate to `172.16.50.5:9000` to manage Graylog. Log in with the username `admin` and whatever you set the `root_password_sha2` value to. Once you are logged in we will configure Graylog to get syslog information. To do this select System then Inputs. 

![Graylog 1](https://user-images.githubusercontent.com/36739730/152280921-405ac162-af1e-4fbb-9623-70bd3e5e6e78.png)


From here select Syslog UDP from the drop-down list, then select Launch new Input. 

![Graylog 2](https://user-images.githubusercontent.com/36739730/152280939-2cea8414-3fcf-4a9a-85f7-bf97c0973ea8.png)


Configure the new input with the options shown in the two images below. 

![Graylog 3](https://user-images.githubusercontent.com/36739730/152280961-ef53ae5f-59bc-43e5-b8e8-af983910af0f.png)

![Graylog 4](https://user-images.githubusercontent.com/36739730/152280962-53f19988-6785-4490-92fe-b5c2263a9156.png)

When you are done it should look something like this. 

![Graylog 5](https://user-images.githubusercontent.com/36739730/152280988-375eea7a-ff45-41d1-b006-0af3aa409a78.png)


We need Graylog to receive the Syslog logs on the new port (`1514`). That means we need to open that port in the firewall. Use the following command to achieve this. 

```bash
sudo firewall-cmd --add-port=1514/udp --permanent
sudo firewall-cmd --reload
```

Let’s update a client to send logs to the new Graylog server. On web01 lets edit the configuration and change the port the logs are sent to. Run `sudo vi /etc/rsyslog.d/sec350.conf` and add `:1514` after the IP address. It should look something like the image below. 

![Web01](https://user-images.githubusercontent.com/36739730/152281006-09452b2b-c431-49a9-b4a8-5102d43dddab.png)

Don’t forget to restart rsyslog on the client machine. 

```bash
sudo systemctl restart rsyslog
```

Make sure to click the play button to have logs shown on the dashboard screen. If you don’t hit play the logs won’t update as they come in. 

![Graylog 6](https://user-images.githubusercontent.com/36739730/152281026-8e4ec5d5-8c0d-4b7d-a617-8d5d0b080edb.png)
