ewf tools 
1. ewfverify (does hashes, comparing the raw image to the current one)
2. ewfinfo
3. ewfacquire (will create an E01 image)
4. ewfmount (will mount the e01/image file to a directory, to get raw data inside an E01 image)__ sudo ewfmount [image name] [direcotry name]
4. ^mount (to mount a particular partition)__ sudo mount -o ro,noatime,offset= [boot start x 512] [directory name]/ewf1 [new directory name]

metadata includes:
- case info 
- hash (!!!)

to get e01 file:
- use lsblk 
- sudo ewfacquire /dev/sd_ -t [image name]
- set the appropriate info
- (for regular e01, use encase6)
- fast will not have th best compression but will do it fast, best will do it better but not faster 
