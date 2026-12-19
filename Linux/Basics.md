---
level: beginner
tags: [publish]
---

# The very basics of Linux Operating System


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


- Print current user

```bash
whoami
```

- Check System time

```bash
date
```

- Check the system uptime - since when the system is running

```bash
uptime
```

- What Distribution/Operating System is one running

```bash
cat /etc/*se
```

Generally this outputs information like the below

```bash
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.8
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```


- Print Working Directory - Know where you are .

Working directory is where you are right now. ideally you'd see that in the Prompt itself. To see which directory you are at use:

```bash
pwd
```

- Change into directory

```bash
cd <dir>
```


- To List files and directories

```bash
ls
```

- Long list files and directories

```bash
ls -l
```

