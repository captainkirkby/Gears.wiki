# GIT Workflow

(Adapted from [here](https://github.com/GalSim-developers/GalSim/blob/releases/1.1/devel/git.txt))

* Create an issue describing a new problem or feature, etc.

* Make sure you have the latest version of the `master` branch.
```
git checkout master
git fetch
git pull
```
* Create a local branch (starting from master) with the same name as the issue reference number and push the new branch to github, e.g.
```
git checkout -b '#6'
git push -u origin '#6'
```
* Work on the issue locally, with frequent local commits and pushes to github (or just local commits if you are offline):
```
git add <files>
git commit -m '...message...'
git push
```
* Update the issue to document the progress and any changes to the scope of work.

* When you think the work is done, make a [pull request](https://help.github.com/articles/using-pull-requests) (we are using the shared repository model). For the pull request description use, e.g. `Closes issue #6` so that the issue is [automatically closed](https://help.github.com/articles/closing-issues-via-commit-messages#closing-issues-with-pull-requests) when the pull request is merged.

* Someone else should review the pull request, possibly suggesting changes or adding questions/comments, and then finally do the pull and use the button provided to delete the issue branch on github. You will also need to manually delete your local copy of the issue branch, e.g.
```
git branch -d '#6'
```

* If you need to run local tests on someone else's issue branch, first make sure you have the latest `master`:
```
git fetch
git checkout master
git pull
```
Next, checkout the issue branch and merge in any changes to `master` since the issue branch was created:
```
git checkout -t 'origin/#6'
git merge master
```

* If the pull request cannot be automatically merged, you will need to merge into master manually on a local checkout (using the above commands) and then push the updated master back to github:
```
git checkout master
git merge --no-ff '#6'
git push origin master
```