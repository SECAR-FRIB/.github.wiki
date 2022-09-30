## Git workflow
The basic general workflow with an existing git repository is as following:
1. pull = update the local workspace with the latest version of the remote repository.
2. Make edits.
3. add and commit = save the changes to the local git repository.
4. push = push the local repository version to the remote.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/20517222/193338887-44d52c87-df14-48f7-a206-9152a58957d3.png">

## Creating a new repository

#### Case I: Starting a new project
#### Case II: The project already exists on local machine
#### Case III: Make a copy of an existing GitHub repository 


## Commonly used commands

* ### Initialise a git repository on local machine

  * #### git init
    Creates a new local repository. In other words, it **init**ialises _git repository_ in the local _workspace_ where it is executed from (usually in a project's main directory). It creates a hidden .git folder that you can see using ls -a command.

  * #### git clone
    Brings a repository from web host (github) to your local machine.


* ### Updating local workspace with the latest remote version

  * #### git pull
    Downloads the latest version of the base branch on the _remote repository_.

* ### Updating remote repo with local changes

  * #### git add
    Tells git to add the files to the _stagearea_ (intermediate area between _workspace_ and _git repository_). It has to be executed with some option. Examples:
      * git add -A = Stages all the new/modified files. Be careful with it in case there are files in the _workspace_ that you would rather not add to the local or remote _git repository_.
      * git add * = Same as git add -A.
      * git add \<filename\> = Stages only the \<filename\>.
      * A full list of add options can be found [here](https://git-scm.com/docs/git-add).

  * #### git commit
    Saves the staged files to the local _git repository_.
 
  * #### git push origin \<branchname\>
    Upload the committed changes to the _remote repository_ branch with name \<branchname\>.

* ### Branching and merging:

  * #### git branch
    Show all the branch names. The current branch will be starred.

  * #### git branch \<branchname\>
    Create a new branch with name \<branchname\>.
 
  * #### git checkout \<branchname\>
    Switch to branch with name \<branchname\>.

  * #### git checkout -b \<branchname\>
    Create a new branch with name \<branchname\> and switch to that branch.
  
  * #### git branch -d \<branchname\>
    Delete the branch with name \<branchname\>.
  * #### git diff
    Check the differences between the current and the base branch.
 
  * #### git merge \<basebranchname\>
    Locally merge with the latest pulled base branch so that you are not developing an older version.

## Terminology
* #### Branching
  When making some changes to a code, it is a good practice to create a new branch with some descriptive name after pulling the base branch from remote repo. Once the changes are committed and pushed (to this new branch), a pull request should be created by visiting github. Once the Pull Request is viewed and approved, the changes (in the new branch) can be merged with the base branch. 
* #### Pull request
  It is a request to have your branch pulled into another branch. For example, a pull request to merge the feature branch into the base branch.
* #### Forking
  Forking a repository creates an independent copy of the repository on forkee's github account. It is different from cloning because it creates a copy that has no ties with the original repository.

\
\
\
\
Contact: Ruchi Garg (ruchi.garg.phys@gmail.com)
