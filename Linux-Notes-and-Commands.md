
echo " " - echo what is in the quotations

echo " " > (redirectFilefilename) - creates text file, will overwrite data if data is already in file 

cat ____ - lists info in file 

nano filename.__ - starts a file editor to add data 

touch filename.__ - creates a new file with no data 

clear - cleans the page 

echo " " >> filename.__ - adds text without overwriting 

cat filename.__ > filename2.__ - transfers data from one file to another 

pwd - shows  the current home directory "present working directory" 

ls - lists directories 

cd _____ - change directory, can simply type the directory(relative) or type the file link (absolute)

mkdir ___ - makes a new directory 

cp [filename] [directoryname] - copy file into the directory 

mv filename directoryname/ - moves file to directory (moves the whole file, like cut instead of copy)

rm filename - remove file (cant delete directory)

man [command] - "manual" on any command, gives more info on command

rm -r directoryname - removes directory 

who - the current user 

uptime - time the device has been open 

date - current time and date 

ls -l  : list of files in the directories, descriptions 
first character is the file type 
d = directory 
- = file 
Permissions: 
rwx = "read write execute" (you have the permission to read, write, and execute file)
u = user/owner (first group of "rwx")
g = group (second group of "rwx")
o = others (third group of "rwx")
$ = regular user 
"#" = root user?? (admin)
first name listed is the owner, second is the group 
last modified time 

chmod u+x : change permissions for the user to add ___ (execute for the example)

lsblk: lists info of disk info and the partitions in disks 

fdisk -l /dev/(disk name): lists info about a specific disk, lists disk identifier, blocks, id, start and end sectors, and more. 

sudo ______ : uses said command with the permissions of a root user 

mkfs /dev/____ : make a file system for a partition 

sudo chown -R user1:user1 _____: changes user permissions to root to user 1 

sudo umount /dev/sd__: unmounts the current mounted volume 

sudo mount -o ro,noatime: mounts the volume to chnage the permissions to be only read

the number beside each file is called "hard link" 
shortcut in linux is called a simple link 
hard link is a link to the file, creates a pointer to the original, saves space 
^copy which links to he original 
when the last hard link is deleted, the original file is deleted clear

relative: relative to the current working directory

absolute: can be types from anywhere in the directories 

* cd .. : go back "one step" in the directories 
(can stack to get to the path needed " cd ../../../../etc " )./
* sudo su - change user to root user 
* su user 1 - go back to user 1 

shell script: 
* sh. = shell script, will appear green 
* #!/bin/sh : signature to show it is shell script 
* ./ [shell script name] :will execute the shell script 


keyboard commands: 
* tab- autofill commands to complete
* crtl c - cancel any command and return to an empty command prompt

netcat:
* nc -l [board number] : for server 
* ip -br a : to get ip for connection
* nc [ip address] {board number} : to start connection with server and start talking 

