---
level: beginner
tags: [published, linux, theory]
---


# Package Manager

## What's a Package Manager ? 


A package manager is a software uility that let's the user manage by manage I mean install, update, uninstall Software Packages - these could be browsers, file editors, command-line utilites or even Video/audio editors.

These are the equivalent of Playstore/AppStore but with CommandLine only. 


> [!note] Software or Software Package or Package mean the same - it's a fully compiled, ready to install software.

## Major Package Managers

### Apt:

Advanced Packaging Tool (apt) uses dpkg (debian packaging) in the background. Debian based distros use apt.

Example Commands:

```bash
apt update # Refreshes the package's indexes - metadata of packages.
apt upgrade # Upgrdes all the installed software packages to their latest available version
apt install courage # Installs a software named Courage if it's available in the repsotory
apt remove someshittysoftware # Removes installed software with the name someshittysoftware
``` 

### DNF: 

Dandified YUM Fedora based distros use it. It uses rpm  (RedHat Package Manager) behind the scenes.Don't ask me why it's named like that but I call tell you that **YUM** (Yellowdog Update Manager) is the older version of dnf.


```bash
dnf update (same as dnf ugrade)
dnf install softwareIdontknowifIwant
dnf uninstall thisisshittoo
```

### APK:

Alpine Package keeper as the name suggests is used in alpine distros. This is very useful when you want to create minimalistic containers.

> [!note] Do not confuse this with Android Package File (apk) which is file format for packaged Android software.  

Example Comamnds

```bash
apk update # Refreshes the package's indexes - metadata of packages.
apk upgrade # Upgrdes all the installed software packages to their latest available version 
apk add maybeIneedthis # installs the package maybeIneedthis
apk remove noIdontwantthis # uninstall the noIdontwantthis package
```


### Yast:

Yet another Setup Tool is a Package Manager found in [SUSE](https://en.wikipedia.org/wiki/OpenSUSE) distros



In enterprise setup, you'd only encounter debian based (mostly Ubuntu or Debian) and/or RHEL distros so you'd need to know about apt and dnf. Oh wait, you might want to know a little about apk (alpine) as well as you'd work on containers.

