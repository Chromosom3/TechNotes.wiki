# Imaging with Linux

## Dev Directory Information
`/dev` | Is a folder that contains special device files. They are not actually files. Just pointers to devices/volumes and other physical and virtual entities.

`/dev/null` | Is a destination to send data that needs to disappear. 

`/dev/urandom` | Generates random numbers. Can be used to overwrite files.

`/dev/zero` | Returns a bunch of zeros. Can also be used to overwrite files.


## DD Command
dd is used for imaging disk on linux. dd is included on all copies of linux/unix based operating systems. dd esential needs only needs two things, if and of, the input file and the output file.

example: 
`dd if=/dev/sda of=image.dd`

dd command is a direct copy of the disk. There is no compression by default.  
dd normally stops if there is an error. To help prevent this we want to do the following. Specify a different block size with the option bs. 

'dd if= of= bs=1M'. Use `conv=noerror` to prevent stoping at error. `conv=sync` keeps the sectors in the right place to allow you to use the file system.

![4](https://user-images.githubusercontent.com/36739730/95669059-1273da80-0b4a-11eb-98f6-b9739bfd80bc.png)

**Important**: Allways use `conv=sync`. Using sync will sometimes make your files larger by a few sectors because it always goes to the block size.


## Blocksize
Using a large block size will cause you to lose more data. If the drive has a bad sector when you pull a megabyte if there is a single bad sector you lose the whole megabyte instead of just the sector. 

## Calculating Hashes:
Use SHA-256 or SHA-512

Example: `sha256sum sdb.image.dd`


## Linux Distributions for Forensics:
* Penguins Sleuth
* F.I.R.E
* CAINE
* Deft
* Kali
* tsurgui
