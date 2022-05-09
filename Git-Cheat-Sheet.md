# Git Cheat Sheet
The following document outlines the basic knowledge needed to use git. 
## Table of Contents
- [Processes](#processes)
	- [Standard Process](#standard-process)
	- [Chipotle Analog of the Standard Process](#chipotle-analogy-of-the-standard-process)
	- [Initialization of a Git Repository](#initialization-of-a-git-repository)
- [Commands](#commands)
	- [Clone](#clone)
	- [Branch](#branch)
	- [Add](#add)
	- [Commit](#commit)
	- [Push](#push)
	- [Pull/Fetch](#pullfetch)
	- [Blame](#blame)
	- [Track, Fetch and Pull all Branches from Remote Repo](#track-fetch-and-pull-all-branches-from-remote-repo)
- [General Information and File Structuring](#general-information-and-file-structuring)
	- [.gitignore](#gitignore)
	- [README.md](#readme.md)
	- [.git](#git)

## Processes
Git has a number of standard Processes and workflows that are required. 
### Standard Process
In the day to day use of git, only a few commands are used in a simple workflow. 
- **Branch:** Either create new or checkout the branch you want to edit
- **Add:** Once a good checkpoint is reached, add the files changed to be staged for commit
- **Commit:** Commit the changes staged to the branch
- **Push:** When you want to share your work, push the branch you have been working on to the remote repository.

### Chipotle Analogy of the Standard Process
The standard process can rather be thought of eating repeatedly at chipotle. 
- **Order = Branch:** When you go to Chipotle you start a new order. You know what you and your family want to eat, such as bowls, burritos and guac and the collection of all the food collectively makes up your order. Likewise each item (such as a bowl) is like a commit: the collection of all the commits makes up the branch. 
- **Making a Bowl = Adding:** When you order a bowl, you may ask for brown rice, black beans, carnitas, hot salsa and cheese. Asking for each of these items in your bowl, is like adding files to be staged to committed. You don't get the chicken or the rice at that point, but you are saying that you want them.
- **Paying = Committing.** You may ask for a lot of food, but you don't get the food until you pay. Likewise, you may have added a lot of changes to be committed, but none of those changes are saved to the branch (order) until you commit with a little message. It is a way of forcing documentation. You pay by documenting. 
- **Saving your order in the app = Remote Repository.** Now Chipotle allows you to save your order in the app so you can easily order the exact same thing every time and share that order with friends. When you push your branch to a remote repository, you are pushing your order, the collection of all your commits, to a place where it is both safe for you to recreate or for others to use. 

### Initialization of a Git Repository
When you create a new project you will need to perform some common tasks.
```
% Change into the repository directory
cd Repository_Name

% Create a README.md
echo "Repository name" >> README.md

% initialize Git. This creates a .git directory and starts tracking
git init

% add remote repository and name it "origin"
git remote add origin <remote_repository_url_or_ssh>

% Stage the README.md to be commited
git add README.md

% Commit the README.md with a short message
git commit -m "First commit"

% Push the master branch to the remote repository (origin) 
git push -u origin master
```

## Commands
### Clone
Cloning is the process of coping a project from a repository (Github) to your own machine to work on the code.
```
git clone <https_or_ssh_url>
```
### Branch
Git holds states of files (all the changes and contents) in branches. Changes you make to one branch do not propagate to other branches. This is the beauty of Git, multiple people can be working on different things in different branches and all of the changes can be merged together. 
```
% Create a new branch
git branch new_branch_name

% Show the available and active branch
git branch -l

% Checkout (use) a different branch
git checkout different_branch_name

% Create a new branch and move current changes to that branch
git switch -C new_branch_name
```

### Add
Adding sets files that have had changes made to them staged to be committed. This does not commit (save) the changes made to the branch, but it tells git which files you want to commit.
```
% First make sure you are in the branch you want to be in

% Look at all files that have been changed WITHOUT staging them for commit
git add -A -n

% Add all changed files to be staged for commit
git add -A

% add a single file to be staged for commit
git add file_name
```

### Commit
Committing the changes added, stores the changes made with a little message to the branch. When you switch between branches, only commits follow.
```
% Commit the files added to the current branch with a message
git commit -m "here's a message"


% Commit the files added to the current branch and open the default editor to write a message
git commit
```

### Push
Pushing a branch to a remote repository allows other people to pull that version of your branch and thereby get the changes you have made. 
```
% Push the branch_name to the remote repository origin
git push origin branch_name
```
### Pull/Fetch
Fetching lets you get changes from a remote repository. Pulling integrates the changes    into the branch.
```
% Fetch all changes on current branch
git fetch --all

% Pull all changes on current branch
git pull --all
```

### Blame
Here's where git gets fun. If you want to figure out who screwed up, you can use the blame command to help dish the dirt where the dirt is due. 
```
git blame <file to be examined>
```

### Track, Fetch and Pull all Branches from Remote Repo
While rarely needed, sometimes it's nice to Track Fetch and Pull all branches from a remote repo. This little bash line will do so.
```
git branch -r | grep -v '\->' | while read remote; do git branch --track \"\${remote#origin/}\" \"\$remote\"; done; git fetch --all; git pull --all
```

## General Information and File Structuring
### .gitignore
The `.gitignore` file is a list supporting basic regex notation for denoting which files **NOT** to track and commit. Each language and project will have different requirements. [Github as provided a set of .gitignore files that are a good starting point here.](https://github.com/github/gitignore)

### README.md
The README.md file is a special file in git workflow that is the default starting documentation point. It is a markdown file, however if you are using Github, make sure to use the [Github flavor of Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

### .git
If you look at all the hidden files in a git repository, you will notice a `.git` directory. This directory contains all of the git information about your project. If you want to delete all git information (i.e., all branches, commits, tracking etc) delete this directory. Also, if you want to write custom workflows, they go into the `.git/workflows` folder. 