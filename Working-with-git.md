# Pull requests
- [about pull requests](https://help.github.com/en/articles/about-pull-requests#draft-pull-requests)
- [about merging pull requests](https://help.github.com/en/articles/merging-a-pull-request)

# Branches:
- [Branches explanation](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches)
- most important commands
```
git checkout myfancybranch
git push origin myfancybranch  % push changes to github 
git rebase master  % overwritte everything so myfancybranch has the same state as master
```
- in intellij see bottom right for wich branch you're currently on!

Workflow
1. Set state of your current branch to state of master:
```
git checkout master  % select master branch to be your current branch
git pull   % get newest changes from master github branch
git checkout myfancybranch
git rebase master % overwritte everything so myfancybranch has the same state as master
% or in intellij (bottom left, checkout myfancybranch, then 'rebase current onto selected' (current: the branch checked out)
```
2. add some new stuff to myfancybranch, commit and then
3. push to myfancybranch on github:
```
git push origin myfancybranch
```
4. then you can start a pull request on github and ask to merge your branch into master branch
5. if successful, start again with point 1 before modifying the code