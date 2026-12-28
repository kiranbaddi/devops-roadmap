---
title: File System
tags: [linux, theory, work-in-progress]
level: beginner
---



## Directory Structure

-  In Unix/Linux world  Folder is generally referred to as Directory.

-  There are no Drive letters like C:\ D:\ E:\ etc the way you see  in Windows 

-  The top level direcotry is called root (`/`) (Not to be confused with the root user)

- This is how the file structure looks like


```
/
├── bin -> usr/bin
├── boot
├── dev
├── etc
├── home
├── initrd.img -> boot/initrd.img-6.12.121+deb13-amd64
├── initrd.img.old -> boot/initrd.img-6.12.118+deb13-amd64
├── lib -> usr/lib
├── lib32 -> usr/lib32
├── lib64 -> usr/lib64
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin -> usr/sbin
├── srv
├── sys
├── tmp
├── usr
├── var
├── vmlinuz -> boot/vmlinuz-6.12.121+deb13-amd64
└── vmlinuz.old -> boot/vmlinuz-6.12.118+deb13-amd64
```

Refer to [File System](Linux/FileSystem.md) for details.

- Key Directoires:
    /home - All user home directories are located here

    /etc - The unofficial abbrevation for /etc is **Edit To Configure** - here lie all the System Configuration files 


    /boot - Bootloader is here.

    /opt - For optional Software but somepeople use it as E: drive in Windows

    /root - Root user's home directory

    /var - System Logs and other _variable_ files lie here

    /tmp - Temporary files lie here - All files are cleared after rebbot.



- Copy files or directories

```bash
cp <source_file_name> <destination> 
```


Let's look at an example. Supoose you need to  Copy a file named `webapp-log.txt` from `/home/alpha/Documents/` to `/home/alpha/Documents/logs` there are a couple of ways of doing it.

1. Use absolute paths - For this it doesn't matter where you are currently 

```bash
    cp /home/alpha/Documents /home/alpha/Documents 
```

2. Use Relative Path 

Let's say you're already at 
