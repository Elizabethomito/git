# Git commits to commit
create a master directory named work using the command:
`mkdir work`.
Change the current working directory, run the command:
`cd work`.
In the work directory create a sub folder named `hello` by running the command:
`mkdir hello`
`cd hello` and while inside, run the command:
`git init` to initialize a git followed by the repository status:
`git status` 
run `echo "Hello, World"' > hello.sh` to create a shell with the following content 
To act accordingly Stage the changes by running the command
`git add hello.sh`
After staging commit the changes using the command:
`git commit -m "initial commit"`

Change the content to be as shown below.

```#!/bin/bash
cd 
echo "Hello, $1"
```

Stage the changes by running the command
`git add hello.sh`
and checked the status by running the command:
`git status`
After staging commit the changes using the ccommand:
`git commit -m "updated the initial commit"`
and checked the status;
`git status` 

Update the hello.sh file again by running the command `nano hello.sh`.
and update the content side to be as shown below

```
#!/bin/bash

### Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```
stage the changes and then make two commits for the changes by running the command:
`git add -p hello.sh` edit, by typing in `e`, comment out/delete the parts you want and then commit the firt changes`` git commit -m "commit for line 3"
Then git add the whole file then commit.
```
git add hello.sh
git commit -m "commit for line 4 and 5"
```


# History
run the command:
`git log` to see the history of the working directory
To see the history of commits,by one line for easy reading, run comand:
`git log --oneline`

### Controlled history Entries
To view the last 2 entries rune the command:
`git log -2`
To view the commits made within the last 5 min, run the command:
`git log --since="5 minutes ago"`

### Personalized history Format
To view the commit personalized format run the command:
`git log --pretty=format:"%h %ad | %s (%d) [%an]" --date=short`

# Check it out
To check out the working tree to its initial state, run the command:
` git checkout (hash of the commit)`
Restore Second Recent Snapshot use the coma use the command above and verify the content using the command:
` git checkout (hash of the commit)`
`cat hello.sh`
To return to the latest without the use of hashes, run the command 
`git checkout master`

# TAG me
To tag the curent/latest commit as v1 run the command
`git tag v1`
Tagging the previous commit version as v1-beta
`git tag v1-beta HEAD~1`
if your make a mistake/error, like misspelling,  tag the version again and the use the command 
`git tag -d (version you made an error)`
Switch to v1-beta by running `git checkout v1-beta` and then back to v1 by running `git checkout v1`
When listing the tagged versions, run the command:
`git tag`

***
an error occurred and the master had detached from the master and to go back to the master i used the command `git switch master` and the start change your mind section again
***


# Changed your mind?

### Reverting changes
Incase you made some errors and would like to go back to the previous version you can use the restore command as shown below:
`git restore hello.sh`
or
`git restore <hash of the commit>` to revert a specific commit

### Staging and Cleaning
Run the command below to unstage a file and clean the changes
```
git restore --staged hello.sh
git reset hello.sh
``` 

#### Committing and Reverting
Incase you committed unwanted changes that you'd like to undo the commit run the command below
`git revert HEAD`

### Tagging and Removing Commits:
First, tag your current commit as "oops"
`git tag oops`
Check where your "v1" tag is, by running
`git tag -l`
Reset your project to the v1 version (throws away newer commits)
`git reset --hard v1`

#### Displaying Logs with Deleted Commits:
To see the commits that no longer appear in the master history run the command:
`git log --oneline --graph --all`
To focus on one specific ,oops, commit run
`git show oops`

#### Cleaning Unreferenced Commits:
Remove the tag keeping the commit alive:
`git tag -d oops`
Run garbage collection /Command to clean up history
`git gc`

#### Author Information
Include the email without making a new commit, but include the change in the last commit:
edit the file then, 
`git commit --amend `

# Move it
Make lib directory by running the command : 
`mkdir lib`
When moving the the hello. sh to `lib/` run the command bellow:
`git mv hello.sh lib/`
Then commit the move by running the command 
`git commit -m "Move hello.sh to lib directory"`
Creating a `Makefile` in the root, run
`touch Makefile`   

# blobs, trees and commits
#### Exploring .git/ Directory:
To exprole `.git`
run the command:
`cd .git/`
In the core directories you will find are:-
`objects/`; it store the all file content, directory structure, and history
`config`; containing project-specific settings, such as your remote Repository URLs and branch tracking preferences.
`refs`; this directory has the pointers to the commit hashes.
`HEAD`  a file that tell git which branch/commit you are currently working on.

#### Latest Object Hash
To find the latest object has run the git command:
``
 
 #### Dumping Directory Tree

To dump the content of the lib/ directory and the hello.sh file run the command:
`git ls-tree HEAD lib/`
To Print type: 8451896
`git cat-file -t <hash>`
TO Print content: 
`git cat-file -p <hash>`
***
made some error leading to me deleting the branch and greet file due to errors
`git branch -d greet`
then committed the Makefile in the lib dir
`git commit -m "created a makefile"`
***
# Branching
Branching from the master to a a branch named `greet`and Switching to greet by running the command;
`git checkout -b greet`
Create lib/greeter.sh, stage and commit.
`nano greet.sh`
Update lib/hello.sh, stage and commit.
`nano hello.sh`
Update Makefile, stage and commit.
`nano Makefile`
To check the difference of the two branches by running the command:
`git diff master greet (name of the file)`
Creating a file readme file. run the command;
`nano readme.md`
You will then input the comments you want and then save it, stage, and commit.
```
git add Readme.md
git commit -m "readme file on the master branch"
```

tree diagram illustrating the diverging changes between all branches using command:
`git log --graph --oneline --decorate --all`

```
* 60b6fc7 (HEAD -> master) readme file on the master branch
| * 3e2dc84 (greet) update the Makefile in the greet branch
| * bcfb2a7 updated the hello.sh in the greet branch
| * 84ea03e commited the greet.sh file after creating it in the greet branch
|/  
* a899616 created a make file
* 08d4052 move hello.sh to lib directory
* d4df0e0 updated the the author  email
* e5ac2d3 (tag: v1) commit for line 4 and 5
* 08dd581 (tag: v1-beta) commit for line 3
* f1f4a22 updated the initial commit
* 1534870 initial commit
```

# Conflicts, merging and rebasing
Merging the master with greet, first change the branch to master by running the command:
`git checkout greet`
Then to merge run:
`git merge master`
And finally back to master:
`git checkout master`

#### Merging master into Greet Branch (Conflict)
After changing the content of hello.sh run the command to change the branch 
`git checkout greet`
and then merge;
`git merge master` where an error erises
To resorve the errorused the vs code conflict manger
#### Rebasing Greet Branch:
To try the rebase method, we first need to "undo" our previous merge to go back to the state before the conflict.
Reset greet to the commit before the merge by running the command:
`git reset --hard HEAD~1`
Then Rebase greet onto master
`git rebase master`
Git will pause at the conflict again. You resolve the file exactly as you did before, but instead of committing, you run:
`git add lib/hello.sh`
`git rebase --continue`
#### Merging Greet into master
after updating the greet, we the run the commands below to merge to merge greet into master
`git checkout master`
`git merge greet`
## Understanding Fast-Forwarding and Differences
A Fast-Forward merge occurs when there is a linear path between the two branches.
Merging is a safe option that preserves the entire history of your repository, while rebasing creates a linear history by moving your feature branch onto the tip of master .

# Local and remote repositories
to clone the hello file as cloned_hello file in the woork directory, run
`git clone hello cloned_hello`
to display name and details of the remote repository, change to the clonned_hello folder and run the command
`git remote -v`
to list all remote and local branches, run the command;
`git branch -a`
navigate back to the work dirctory and then into the hello file and edit the `Readme.md` file.

go back to the clone dirctory and then run the command
`git fetch origin` to fetch updates from remote;
to show logs including the fetched commits, run:
`git log --oneline --all --decorate`
merging the master from the remote  into the local, first make sure you are in the master, by running 
`git checkout master`
to mergege run the command
`git merge origin/master`

adding a local greet branch tracking the remote origin/greet branch run:
`git checkout -b greet origin/greet`
which creates a greet and uses it to track origin/greet
to verify run 
`git branch -vv`
adding a remote push (Add a remote to your Git repository and push the master and greet branches to the remote.)
If this repository has no remote yet, add one:
git remote add origin <remote-url>
Push both branches:
git push --set-upstream origin master
git push -u origin greet


-u sets upstream tracking.
*** the command equivalent to what i was doing before to bring changes from the remote to the local is the `git pull` command as it fetches changes from the romote repository and merge them into the current local branch

# Bare repositories
a git bare is a repository that contains only git data and has no working directory, it usually ends with .git

creating a bare repository:
git clone --bare hello hello.git
adding a bare repository as a remote hello
cd hello
git remote add shared ../hello.git
git remote -v
change the readme.me 
nano readme.md and then edit  
commit and push
```
git push shared main
git push shared greet
```
to pull the changes into the cloned ripo, first switch to the cloned-greet ripo then 
git pull shared master 
