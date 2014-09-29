Once your pull request has been merged you will have the option of deleting your fork's branch on that pull request.  Alternatively, you can delete your fork's branch on the command line,

```
# `$GITHUB_USERNAME` and `$FEATURE_BRANCH` are placeholders; you should replace them with actual values.
git push $GITHUB_USERNAME :$FEATURE_BRANCH
```

Once your fork's feature branch has been deleted you can remove it from your local clone,

```
# `$FEATURE_BRANCH` is a placeholder; you should replace it with an actual value.
git fetch --all
git remote prune origin
git branch -d $FEATURE_BRANCH
```