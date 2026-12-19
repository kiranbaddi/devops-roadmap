Let's say you started work on a Project let's call it `py-webapp`
First, you check into the directory.

```bash
cd </path/to/py-webapp>
```
Your first git command 

```bash
git init
```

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
