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

Let's say you're working in mywebapp and you want to track this folder with git you'd begin by getting into the directory

```bash
cd /path/to/mywebapp
git init
```
That's our first git command.

git init command initializes the tracking of this directory. It creates a hidden directory called `.git` - you'd generally don't do anything in this directory.

Now you start working on your project - let's say you created a file name `index.js` and added some code
then you need to ask git to add this to tracking and add a nice commit message to it.

```bash
git add index.js
git commit --message "Function to add 2 numbers"
```

> git creates three virtual areas: Working, Staging and Repository
> Any untracked change or a new change made to an already tracked file is in working area.
> git add moves the latest changes from working area to staging area
> git commit moves the latest changes from staging area to repository area.


 ```mermaid
flowchart LR

A[Working Area] --"git add"--> B[Staging Area] --"git commit"-->C[Repository] 

```
