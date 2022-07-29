**Important**:
* You will need write permission to push any changes to the repository. As a member of the organisation, your base permission is _**read only**_ for the repositories that are not created by you. So the repository owner would need to give you the write permission.
* If you are [creating a new repository]() on an experimental account (either cloning a repo from github or adding a remote to a local repo), it is recommended to use https method. This is to ensure that every pull/push would require user's the github credentials and only users with write access will be able to push.


## Steps to follow

#### 1. $ git pull

> In the main directory of project, pull the latest version of the code from github.\
> Github will ask for your credentials.
> > **Username**: Give either your email or your github username.\
> > **Password**: You will need to give a 'personal access token'. Check the github instructions on how to [generate personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-token).

#### 2. $ git check out -b \<branchname\>
> Create and switch to a new branch with name \<some/descriptive/name\>.

#### 3. Make needed changes to the files.

#### 4. $ git add *
> Add the modified/new files to stage area for committing.

#### 5. $ git config user.name "your name"
> $ git config user.email "your email"\
> On experimental accounts, git has been configured to require user's name and email for commits and pushes. These commands enter the user information in ~/.gitconfig.\
> You can check the user details entered by $ git config --list

#### 6. $ git commit -m "write some message on what was changed"
> Commit the changes to the local repository.\
> **Important**: this step won't go through if no user is defined in the ~/.gitconfig. In that case, see step 5.

#### 7. $ git push origin \<branchname\>
> Push the changes to remote repository.\
> You should receive a prompt to make a pull request. Follow the link in the prompt to create the pull request on github page.

#### 8. $ git config --unset user.name
> $ git config --unset user.email\
> When finished, remove your name and email from ~/.gitconfig so that the next user doesn't push changes in your name.

\
\
\
\
Contact: Ruchi Garg (ruchi.garg.phys@gmail.com)

