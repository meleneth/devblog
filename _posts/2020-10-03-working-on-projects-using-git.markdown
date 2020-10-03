---
layout: post
title:  "working on projects using git"
date:   2020-10-03 14:45:02
categories: git examples project developers creators content artists
---

Git is the most important piece of sofware ever written.

Git excells at tracking incremental changes to a directory tree of text files.
Common uses for git include Source code, websites, and configuration files.

Git is not great at tracking changes to binary files.  Storing small binaries that don't change is generally OK, but they will bloat up the size of the repository so make sure you are doing the right thing to add a binary to a git repository.  It can often be the right thing to include a text file that references a revision of a specific version binary (i.e. python's requirements.txt or npm's package.json) and solve the problem via external tooling.

Git is a distributed revision control system, meaning that it is designed to move changes between one or more repositories.  This allows everyone to contribute at their own pace, but still be converging on a single 'better system'.  There can even be multiple timelines open at once via branches, so you can control which changes are in which places.

Nouns
-----
- **git** - Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency
- **diff** - a series of changes to a file.  Usually includes some position information, along with context lines to assist in applying even if the contents have moved
- **commit** - a collection of diffs with a pointer to the parent commit.   Following parents is the equivalent of going back in time
- **branch** - a branch is a timeline of commits, stored by keeping a pointer to the most recent commit
- **repository** - a collection of compressed commits along with pointers to the tips of branches.  includes a .git directory that has all of the repository contents inside, which include compressed commits and pointers to various branches
- **working copy** - the state of the tracked file contents at the currently active commit's time.  This is frequently 'the latest version', as you are making changes to the current state of the project.

Verbs
-----
- **clone** - create a local copy of a repository, suitable for making changes and contributing back
- **status** - show current status of live files vs tracked contents
- **diff** - show not yet added changes in the working copy
- **add** - mark the current contents of a file (or directory of files) to be tracked by git
- **commit** - create a commit, associating a log message with a series of previously added changes
- **push** - upload commits and update remote branch pointers to add our changes to the shared history
- **pull** - download commits and update local branch pointers to add remote changes from a shared repository
- **merge** - add changes that are exclusive to once branch into another branch
- **checkout** - switch which branch is reflected in the working copy, including creating a new branch via -b

Installing Git
--------------

If you are on linux, git is either already installed or easily installed via your distributions package manager.

If you are on windows, download git from https://git-scm.com/downloads

Git, from scratch
-----------------

Make a folder for your project and open it.  For linux this will be via normal shell commands for 'mkdir' and 'cd', for windows make a new folder open it and then right click -> git bash here.

Initial User Configuration
Git uses public/private key with passwords for authentication.  This means we need to generate a SSH key and upload the .pub file to the service we want to use.

{% highlight bash %}
$ ssh-keygen -t rsa
{% endhighlight %}

will prompt you for a password to be associated with your key.  If you care about security (you should), enter a password.

{% highlight bash %}
$ cat ~/.ssh/id_rsa.pub
{% endhighlight %}

Create the Repository
---------------------
{% highlight bash %}
$ git init
{% endhighlight %}

Create the .gitignore
---------------------
git will look for a file named .gitignore that lists matching paths that must not be tracked.  Very useful for compiled binaries etc, since you would never want to add those to the repository.

Usually you will want to start with one of the fine community .gitignores at https://github.com/github/gitignore (download the one for your language, name it .gitignore)

If a file path matches what is in the .gitignore, git will not notice changes to the file.  It will not show up in status, and it will not be added via git add .

There can be a .gitignore inside any directory in a git repository, it will be active from that directory and any subdirectories
{% highlight bash %}
curl -# -o .gitignore https://raw.githubusercontent.com/github/gitignore/master/C%2B%2B.gitignore
git add .gitignore
git commit -m "Add .gitignore to filter out files we do not want commited"
{% endhighlight %}

Configure the External Repository
---------------------------------
Create a new project in github or gitlab, mark is private or public as your requirements dictate.
{% highlight bash %}
git remote add origin git@github.com:meleneth/some_repo.git
git push -u origin master
{% endhighlight %}

Git, Minimal Daily Work
-----------------------

This is what you need to work on a git project day to day
{% highlight bash %}
git checkout master
git pull
git checkout -b my_new_feature
git status
git add .
git commit -m "Some meaningful explanation of why you changed what you did"
git pull --rebase
git push
{% endhighlight %}

at which point the web UI is used to merge the changes from the branch into master.

Merging Branches via the Command Line
-------------------------------------
{% highlight bash %}
git checkout master
git pull
git merge my_new_feature
git push
{% endhighlight %}

