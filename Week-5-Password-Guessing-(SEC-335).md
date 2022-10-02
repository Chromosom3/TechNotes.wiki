# Single User Mode - Password Recovery

On startup, if you hit the space bar you can adjust your startup options in the grub boot menu. This example will use Kali though all of this should apply to any Debian-based system. Once the menu loads you should be presented with a screen similar to the one below. 

![Untitled](https://user-images.githubusercontent.com/36739730/193479087-c3a4e430-1922-4530-a5dd-b53270ed32e9.png)

If you know your root password you can select “Advanced options for Kali GNU/Linux” and then select the second option to enter the recovery mode. For this example, we will pretend we don’t know the root password or that the root password hasn’t been set. We will select “Kali GNU/Linux” instead and press “e”. This should present you with the screen shown below.  

![Untitled 1](https://user-images.githubusercontent.com/36739730/193479088-770afcf7-978c-4840-92b4-70a9d97d7bbd.png)

You will want to adjust the line that starts with “linux”. That line is highlighted in the image below. 

![Untitled 2](https://user-images.githubusercontent.com/36739730/193479084-510584d7-8a60-456c-97b3-118bc6104ad5.png)

You will want to add the following after splash: `single init=/bin/bash` then hit ctrl + x. That will present you with a screen like the one below. 

![Untitled 3](https://user-images.githubusercontent.com/36739730/193479086-2ce300fb-7ec6-474c-999f-91a3772bcf6e.png)

Now we will need to mount the root directory (/) as read-write. Do this by running `mount -rw -o remount /`. We can do things like adjusting the user passwords. Running the `passwd` command will let you change the root password. **Once you finish running the `sync` command followed by `umount /` and then reboot.** 