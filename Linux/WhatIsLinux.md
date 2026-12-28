---
title: What is Linux?
level: beginner
tags: [published, theory]
---



# What is Linux?

Whether you're reading this on your mobile or your Laptop/desktop, this article is hosted on a Linux Operating system and on the way to your device - a number of devices running Linux are involved. If you're using Android, hey you are reading this on a device running Linux! 

> [!note]  💯% of the World's Super Computers run on Linux

But _What is Linux_ ? 

Based on who you ask, you might hear:

- Linux is a Free & Open-Source (FOSS) Operating System
- Linux is a FOSS Kernel on which many operating systems / distributions (distros) are built 

I will talk about FOSS a little later.

While the first one is a generic answer the second is the "technically correct" answer. Both are not wrong though. 

Linux was born out of a Hobby project in 1991, by a  Finnish Compute Science student **Linus Torvalds**. 

<!-- Insert "what are clouds made" of meme -->


What started as a Hobby project literally runs the entire Planet's IT today

<!-- Insert "what are clouds made" of meme -->

So Linux is technically a Kernel. 


> [!note]- What's a Kernel
 The set of the Libraries and APIs that interacts with your computer Hardware is called Kernel. It is the core of the Operating system and everything else runs on top if it .

So you have the Kernel - the software that can talk to the hardware and when you combine this with an initializatoin system (init system), a [package manager](./PackageManager.md) libraries and and other utilities and top of it you add a Desktop environment - it becomes a Linux Distribution or **distro** for short. 

> 📔 Operating System and Distro can be used interchangeably. 


Some of the popular Linux distros are: 

- Debian

- Ubuntu (You might have heard from this name)

- RedHat Enterprise Linux

- Fedora

- Arch (stay away from folks , who say "I use arch btw")

- Alpine 

- Kali (If you're interested in Cybersecurity - you might have heard this too)


Each distro has it's own USP and it's own use-case. For instance, Debian is known for it's stability but late on the updates (not security updates) , Ubuntu is known to be  beginner friendly and comes with everything you need to run a server or a personal computer , RHEL comes with Enterprise Support so used by Enterprise (paying) customers. Alpine is very minimal and good to run Containers.

So, how many distros are there ? No one realy knows - Look at the below picture to understand. 

<details>
<summary>Linux distributions timeline</summary>

[![Linux distributions](https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg)](https://en.wikipedia.org/wiki/Linux_distribution#/media/File:Linux_Distribution_Timeline.svg)

</details>


> Fun fact : There are distros named "Hannah Montana" and  "Satanic Edition"  🦹 


> [!note]- Linux != Unix
Unix and Linux share a common history and have a lot of commonalities like file structure and a lot of tools(commands) work on both the systems but both are different. Unix has a lot of  


Do I have to know about all the distributions ? Not really?  
Linux distros can be divided into three or four major groups based. Each of them have their distinct features but the key differentiating factor is the Package Manager they use.

You are most likely to find the one or two of the below distros used in Enterprise IT. 

- Debian and Ubuntu:  uses the `apt` (dpkg) package manager 
  
- RHEL: uses `dnf` (rpm) Package Manager. Fedora is the upstream.

- Suse: Uses `Yast` as the pacakge manager. German based company Suse maintains it. There's a commercial version and a free version - if you'd like to learn.

- Alpine: uses `apk` package manager. Mostly used in containers to minimize the size of the containers. 



You'd also hear about `busybox` as a Base Container image. Though technically it's not a Linux distro it's a very stripped down version of Linux and is used to build containers.