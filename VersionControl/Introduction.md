---
level: beginner
---

# Version Control


What's Version Control? 

Software Development is a complex process and is a collaborative process. Think of it like a giant painting but with multiple painters and not every stroke goes into the final piece - so we need to have a track of each and every change needs to be accounted for - meaning every change should have a owner and there should be a way to undo the change - sometimes multiple changes. This is called Version Control. 

How do Software developers do that - with Version Control software - there were many version control softwares earlier but in today's world `git` is the pre-dominant choice for everyone. 


## What is git? 

git is a Free and Open Source software developed by Linus Torvalds the same person who developed Linux Kernel

It's mostly available on all Linux Operating Systems out of the box. Windows  users can install it from `https://git-scm.com/` 


 > ⚠️ Do Not install git from Third party sources 


## How to get started?

If you use MacOs, Any Linux distribution or Windows Subsystem for Linux(WSL) then you can start directly from the shell. 

If you are on Windowws without WSL,  you could use powershell.

###  Repository/Project

git starts tracking changes in a `repository` or `project` which is nothing but a directory (folder) of course the directory can have multiple levels of subdirectories.

When you start developing a project, you create a folder or in-case if you bootstrap your project with tools such as npm etc it creates a directory for you.

Let's say you're working in C:\users\kiran\code\MyWebApp (Linux equivalent: /home/kiran/code/MyWebApp Mac: /Users/kiran/code/MyWebApp) and you want to track this folder with git you'd begin by getting into the directory