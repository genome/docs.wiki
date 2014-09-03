Initially you can simply follow GitHub's [Fork a Repo][] tutorial.  It goes through the full lifecycle of a forked repo which is what you will be using as a staging area for your contributions.

While GitHub's [Fork a Repo][] addresses pull requests we also cover them on our [[FAQ]]. 

When working with your forked repo and pull requests the overall process can be visualized as a cycle:

**Note: This says `gms-core` but needs to be updated to `genome`, i.e. `genome/genome` instead of `genome/gms-core`.**

![workflow graph](https://github.com/genome/docs/raw/master/workflow.png)

Instead of having to manually configure the upstream remote and to manually fetch the upstream changes, as in [Fork a Repo][], you can follow our [[How do I fork a repository?]] tutorial.  In which case you will end up with a repo that automatically sets up with remotes that pull from the upstream repo and push to your forked repo.

[Fork a Repo]: https://help.github.com/articles/fork-a-repo
