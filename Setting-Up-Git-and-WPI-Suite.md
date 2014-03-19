## Installation
####Ubuntu Linux:  
Enter the following line into terminal:  
```
$ sudo apt-get install git  
```

####Windows:
Install Git with the installer located [here](http://git-scm.com/downloads).  

You will then be able to run git through the included msysGit shell.

####Mac:  
Install Git with either of the two following methods:  

Via MacPorts and terminal:
```
$ sudo port install git-core +svn +doc +bash_completion +gitweb
```

Or install with the installer located [here](http://git-scm.com/downloads).      
***
##Setup
For this project, we will be using a 
###Configure User
First we'll begin with configuring your local user info.  Open terminal if on Ubuntu or Mac, or msysGit if on windows.

Enter the following into the terminal window:
```
$ git config --global user.name "Your Name Here"
```
This sets the name that will appear on your commits.  Then enter the following to set the email tied to your commits.  Use the same email you used for your github account here.
```
$ git config --global user.email "Your Email Here"
```
###Set Up SSH Key
Next we'll set up an ssh key for your github account, so you don't have to log in every time you try to push or pull to the repository.

Follow the directions at the link for your platform below:  
[Linux](https://help.github.com/articles/generating-ssh-keys#platform-linux)  
[Windows](https://help.github.com/articles/generating-ssh-keys#platform-windows)  
[Mac](https://help.github.com/articles/generating-ssh-keys#platform-mac)
##
### Forking the Team Repository
Now you need to fork the team repository to your own github account, an clone that repository to your computer.

First you need to login to your GitHub account in a web browser and navigate to the [struct-by-lightning/wpi-suite](https://github.com/struct-by-lightning/wpi-suite) repository located on your account.  If it isn't located in your account, email the Release Engineer at ajthompson@wpi.edu with your GitHub account name to get added as a collaborator.  Everyone is being given collaborator access, because changes to the wiki cannot be submitted via pull request.



Then on the repository page, you will find a box on the right hand side of the page that looks something like this:

![GitHub SSH clone URL](http://imgur.com/RV5nMxT)

If it says something other than __SSH__ in bold, click on the SSH link below the URL.

Enter the following into terminal, replacing [remote name here] with the desired name, and [ssh address here] with the SSH URL from the repository page:
```
$ git remote add [remote name here] [ssh address here]
```
For example, you could enter the following:
```
$ git remote add wpi_suite git@github.com:struct-by-lightning/wpi-suite.git
```
This would assign the name wpi_suite to the repository's ssh address.
### Set Up Local Repository