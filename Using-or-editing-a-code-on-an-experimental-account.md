## Steps to follow
1. In the main directory of project, pull the latest version of the code from github.
> $ git pull.

2. Create and switch to a new branch with name \<some/descriptive/name\>.
> $ git check out -b \<branchname\>

Make needed changes to the files.

4. Add the modified/new files to stagearea for committing.
> $ git add *

5. Commit the changes to the local repository.
> $ git commit -m "write some message on what was changed"

6. Push the changes to remote repository.
> $ git push origin \<branchname\>