
Branches:
- [Branches explanation](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches)
- most important commands
```
git checkout myfancybranch
git push origin myfancybranch  % push changes to github 
git rebase master  % overwritte everything so myfancybranch has the same state as master
```

Workflow
- Set state of your current branch to state of master:
```
git checkout master  % select master branch to be your current branch
git pull   % get newest changes from master github branch
git checkout myfancybranch
git rebase master % overwritte everything so myfancybranch has the same state as master
% add some new stuff to myfancybranch, commit and then
% push to myfancybranch on github
git push origin myfancybranch
% then you can start a pull request on github and ask to merge your branch into master branch
```