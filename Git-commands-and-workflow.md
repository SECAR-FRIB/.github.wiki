## Commonly used commands

### Initialise a git repository on local machine
* git init = Creates a new local repository. In other words, it **init**ialises _git repository_ in the _working directory_ where it is executed from (usually in a project's main directory). It creates a hidden .git folder that you can see using ls -a command.
* git clone = Brings a repository from web host (github) to your local machine.

### Updating local working directory with the latest remote version

### Updating remote repo with local changes
* git add = Tells git to add the files to the _staging area_ (intermediate area between _working directory_ and _git repository_). It has to be executed with some option. Examples:
  * git add -A = Stages all the new/modified files. Be careful with it in case there are files in the _working directory_ that you would rather not add to the local or remote _git repository_.
  * git add * = Same as git add -A.
  * git add \<filename\> = Stages only the \<filename\>.
  * All the options can be found here: 
* git commit = Saves the staged files to the local _git repository_.
* git push origin \<branchname\> = Push the 
