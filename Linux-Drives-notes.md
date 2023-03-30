cons of mbr:
only holds up to four partitions
,holds up to 2 terabytes of data

order of disks goes by: sda, sdb, sdc, .....

within the disks, the number of partitions are represented with numbers:
ex: 
sda 1, sda 2 (both partitions being from the disk sda and the numbers being the different partitions.

disk creation: 
- hdx : ide disk 
- sdx : scsi/sata disk 
- nvdx : NVMe disk 

1. create partitioning scheme
2. create partitions 
3. Add file system to partitions 
4. mount the partition (now its called volume)

When creating a file 
1. for the first partition on the disk, press o ( if not the first partition, go to step 2)
2. press n and input the appropriate terms
3. press w to save the newly created partition  

Mounting:
1. create mounting directory (mkdir ___)
2. mount the partition (sudo mount /dev/sd_ [name of direcotry]/)
3. change permissions 

Create dd image using dd

- sudo dd if=/dev/sd__ of=___.dd : creates image file of a volume
- sudo dd if=/dev/sd__ of=___.dd conv=noerror : creates the image file without worrying about corrupted sectors stopping the copying process, skips corrupted files 
- sudo dd if=/dev/sd__ of=___.dd conv=noerror, sync: creates the image file without worrying about corrupted sectors stopping the copying process, fills image file's corrupted files with zeros as placeholders 
(add on: bs=1MB to make copying faster)
- sha1sum ______ : sha1 hash 
- md5sum _____ : md5 hash 

Partitioning Schemes:
- GPT
-MBR (DoS)

the file system is used as a map to where the files are located in the sectors

format the partition? --> putting a new file system to the partition 


- /dev/zero : writes the partition as all zeros
- /dev/random: writes the partition with random data 
- /dev/urandom: ^

imaging: 
sudo dd if=/dev/sd_ of=image.dd

Restoring:
sudo dd if=image.dd of=/dev/sd_

Cloning:
sudo dd if=/dev/sd_ of=/dev/sd_

imaging vs cloning:
- a clone is a replica and both the clone and input are a disk (can clone one disk per disk)
- the image lives inside a disk and the input is a disk while the output is an image (can have more than one image in a disk)