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


Mounting:
1. create mounting directory (mkdir ___)
2. mount the partition (sudo mount /dev/sd_ [name of direcotry]/)
3. change permissions 

Create dd image using dd

- sudo dd if=/dev/sd__ of=___.dd : creates image file of a volume
- sudo dd if=/dev/sd__ of=___.dd conv=noerror : creates the image file without worrying about corrupted sectors stopping the copying process, skips corrupted files 
- sudo dd if=/dev/sd__ of=___.dd conv=noerror: creates the image file without worrying about corrupted sectors stopping the copying process,, fills image file's corrupted files with zeros as placeholders 
(add on: bs=1MB to make copying faster)
- sha1sum ______ : sha1 hash 
- md5sum _____ : md5 hash 

Partitioning Schemes:
- GPT
-MBR (DoS)

Empty Disk -->
1. Create a partitioning scheme
2. create a partition 
3. add a file system to the partition 
4. Mount the partition --> partition is now a volume 

the file system is used as a map to where the files are located in the sectors

format the partition? --> putting a new file system to the partition 


- /dev/zero : writes the partition as all zeros
- /dev/random: writes the partition with random data 
- /dev/urandom: ^