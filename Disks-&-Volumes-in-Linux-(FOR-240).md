# Disks & Volumes in Linux

## Commands:
* lsblk: Will list drives in linux.  Typically want to ignore loop drives. Those are typically virtual loop backs.
* fdisk: Needs to be run as sudo. Can use -l to list all drives. Again loops can be ignored. 


## Drive notation: 
* Linux: /dev/sdX or /dev/hdX or /dev/nvmeX where X is the drive. The drive will be a letter and the partition will be a number. 
* Windows: In windows it is \\.\PHYSICALDRIVE# where # is the number. 


## Mounted Volumes: 
* Linux: /dev/sdX# where X= a,b,c and # = 1,2,3
* Windows: X:\ where X = a,c,d. Windows uses letters for partitions and numbers for drives (oposite of linux).


## Imaging a Disk:
Add a new disk. For the assignment added a 2 GB disk. 

Use lsblk to list the new disk.

![1](https://user-images.githubusercontent.com/36739730/95668941-6c73a080-0b48-11eb-94cd-222aedbf15c2.png)

or use sudo fdisk -l 

![2](https://user-images.githubusercontent.com/36739730/95668939-6bdb0a00-0b48-11eb-8bbf-8f092576e651.png)

The new disk will not have any partitions yet. You will need to add them with fdisk.

`fdisk /dev/sdb` to start creating partitions.

Next use `o` to create a new DOS partition table.

Use `n` to create a new partition. Use the default p.

For the lab, we created a 100M partition.

Use `w` to write the changes to the disk. 

![3](https://user-images.githubusercontent.com/36739730/95668940-6bdb0a00-0b48-11eb-8f24-b95267947c17.png)

`mkfs.ext3 /de/sdb1`

Now to mount the disk.

use 'mount' to see mounted partition.

can use mount with grep `mount | grep /dev/sd`

if the partition has rw it is read write. 

need to make a folder to mount the partition. 

`mount /dev/sdb1 mountpoint/`

mount partition_path mountpoint_path

need to do `chown` to allow a user to have permissions on a mounted partition.

`chown class -R mountpoint/`

Changes the user to class recursively for the directory mount point. 

to unmount a partition

`sudo umount PARTITION or PATH TO MOUNT POINT`

`sudo umount mountpoint/`


Mount as READ ONLY:

‘sudo mount -o ro /dev/sdb1 mountpoint’
