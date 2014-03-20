This tutorial will run you through everything you will have to do to add a new feature to the project.
## Creating a New Feature Branch
The first step here is to navigate to the repository within terminal.  Following this, you need to create the new branch.  To do this, enter the following command into terminal:
```
$ git branch new-feature-name parent-branch
```
This creates a new branch named _new-feature-name_ that is a copy of _parent-branch_.  For our purposes, you will almost always be creating a new branch off of the sbl-dev branch.  So if you are adding a new feature to display the Planning Poker numbers, you would enter something like the following.
```
$ git branch display-numbers sbl-dev
```
## Modifying the branch
Now, you need to switch to the new branch, in this case _display-numbers_.  You use the __checkout__ command for this.
```
$ git checkout display-numbers
```
Now you are ready to start modifying or creating files to add the feature!
## Committing and Pushing Changes
So now you've gotten a portion of the new feature working, with all of its tests passing?  You should probably commit it.

The first step to do this is to use the __add__ command to add all modified files to what will be committed.  To do this you enter the following into terminal:
```
$ git add all
```
That will add all of the changed files in the repository.  If you only want to commit changes to specific files, then you would instead list the names of all the files:
```
$ git add file_1 file_2 file_3 ... file_n
```

The next step to commit is to actually make the commit, using the __commit__ command, like below:
```
$ git commit
```
This will open up an emacs file with which you should enter your commit message.  You 