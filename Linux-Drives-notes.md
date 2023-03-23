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