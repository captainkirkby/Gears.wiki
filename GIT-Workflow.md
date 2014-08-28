# GIT Workflow

(Adapted from [here](https://github.com/GalSim-developers/GalSim/blob/releases/1.1/devel/git.txt))

1. Create an issue describing a new problem or feature, etc.

2. Make sure you have the latest version of the `master` branch.
```
git checkout master
git fetch
git pull
```
3. Create a local branch (starting from master) with the same name as the issue reference number, e.g.
```
git checkout -b '#6'
git push -u origin '#6'
```
4. Work on the issue locally, with frequent local commits and pushes to github (or just local commits if you are offline):
```
git add <files>
git commit -m '...message...'
git push
```
5. Update the issue to document the progress and any changes to the scope of work.

6. When you think the work is done, make a [pull request](https://help.github.com/articles/using-pull-requests) (we are using the shared repository model).

7. Someone else should review the pull request, possibly suggesting changes or adding questions/comments, and then finally do the pull and delete the issue branch. If you need to run local tests on someone else's issue branch, use:
```
git fetch
git checkout -t 'origin/#6'
```

Question: do we need to manually delete local copies of issue branches after the pull request is closed, or will the next `git fetch` do this automatically?