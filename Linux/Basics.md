---
title: Basics
level: beginner
tags: [published]
---

# Basics of Linux Operating System


> Linux distros come with GUI as well but we are focussed only on Command Line Interface.

## The Prompt:
When you open a terminal session on your local machine (running Linux or Windows Subsystem for Linux) or connected to a remote machine with SSH, the first thing you would see is a prompt

![alt text](../.resources/prompt.png)

THe prompt generally gives you three pieces of info. On most systems the prompt is of the below format: 

```bash
<username>@<hostname>:<current_directory> >
```
In the above pic, the username is `kiran` and the hostname (name of the computer) is `web-server-01` and the current directory is `~`

> ~ is representation of the Home directory of the user which is generally /home/<username>

When a user changes the directory, the prompt also changes. For instance if the user changes into /etc, the prompt looks like this : `kiran@web-server-01:/etc>`.
Notice the part after the colon, it says `/etc`

### Which Operating System are you logged in to ?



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

Generally this outputs information as below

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

