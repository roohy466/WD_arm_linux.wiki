# Aria2 for WD
Welcome to the WD_arm_linux wiki!
This wiki teach you how to add aria2 program to WD cloud to be able to download multi connections instead of wget which is available on the WD. 
To do so, you have to need to follow these steps:
### step 1
to be able to add aria2c download manager you have to unpack aria2.deb file which specifically complied for ARM architecture. 
[araia2.deb](https://launchpad.net/ubuntu/bionic/armhf/aria2/1.33.1-1) as WD is using 32bit version , you have to download armhf version.

### step 2
Use any unzip package like 7z to unpack the deb file. it will give three zip files data.tar, control.tar, debian-binary
unzipping the data.tar give you the path of the files and folder that should be copied in linux

### step 3
after copying the aria2c in /usr/bin now you can run it but it complains about a library which is missing. you can download it from [here](https://packages.debian.org/sid/armhf/libc-ares2). it is the same deb file as aria2 and you will find the library and path. However there are two files:
libcares.so.2 and libcares.so.2.5.1 , the first one is empty meaning you have to remove it and rename the second one as the libcares.so.2

now araia2c should work

