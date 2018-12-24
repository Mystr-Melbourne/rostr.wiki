If you fuck up locally then in the worst case scenario you can run

` git reset --hard <commit-hash>`

if you need to fix a remote branch e.g. master or dev_branch then after reset run

` git push -f origin master`