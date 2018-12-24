Before you submit your pull request update dev_branch

`git checkout dev_branch`

`git pull`

then go back to your branch

`git checkout <your-branch-name>`

while INSIDE your current feature branch merge any changes since you forked

`git merge dev_branch`

THEN make your pull request and tag someone to test it and approve.

the person who tests and merges into the trunk is the one responsible for any bugs