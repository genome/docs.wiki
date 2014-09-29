Once your pull request has been merged you will have the option of deleting your fork's branch on that pull request.  Once your fork's feature branch has been deleted you can remove it from your local clone,

```
# `$FEATURE_BRANCH` is a placeholder; you should replace it with an actual value.
git fetch --all
git remote prune origin
git branch -d $FEATURE_BRANCH
```