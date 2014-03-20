# **DRAFT - NOT FOR USE**


# Overview

The overall process is that you will _fork_ an "official" repository and make changes to that and when you are ready you can will make a _pull request_ to merge those changes into the "official" repository.

# Motivation

Using _pull requests_ we can ensure changes are tested before they get distributed to other developers.  We can also use the _pull request_ to review changes which provides two primary benefits:

- share knowledge of libraries, techniques, etc.
- studies have shown that review reduces software defects

It's important to emphasize that code review is not about stylistic preferences.

# How do I clone a repository?

1. Go to the project on the [genome][] organization page.

1. Select a repository.  For example [gms-core][].

1. Click the "Fork" button on the [genome][] organization repository.

	![example of fork button](https://github-images.s3.amazonaws.com/help/bootcamp/Bootcamp-Fork.png)

1. Go back to the [genome][] organization repository (not your fork).

1. Clone the repository in the [genome][] organization using its clone URL.

	![example of clone URL](https://github-images.s3.amazonaws.com/help/repository/remotes-url.png)
	
	For example:
	
		git clone https://github.com/genome/gms-core.git

1. Change to the cloned directory.  For example, `cd gms-core`.

1. Setup a remote pointing to your forked repository.  For example:

		GITHUB_USERNAME=nnutter
		REPO_NAME=gms-core
		git remote add -f $GITHUB_USERNAME https://github.com/${GITHUB_USERNAME}/${REPO_NAME}.git
		git config --replace-all remote.pushdefault $GITHUB_USERNAME
		git config --replace-all push.default current

This sets up your clone so you pull changes from [genome][] but will be push to your fork.

# How do I make a pull request?

You should read GitHub's [Using Pull Requests][] page for more detail but the general process but you can initiate a pull request by doing the following.

1. Select your fork's branch you want pulled into the [genome][] repository.

	![example of selecting branch](https://github-images.s3.amazonaws.com/help/branch/pick-your-branch.png)

1. Click the _Compare & review_ button.

	![example of the compare and review button](https://github-images.s3.amazonaws.com/help/pull_requests/pull-request-start-review-button.png)

1. You can change the ....

![example of the compare and review screen](https://www.dropbox.com/s/vo0lye6t6ho73ye/Screenshot%202014-03-20%2015.31.39.png)

[genome]: https://github.com/genome/
[gms-core]: https://github.com/genome/gms-core
[Using Pull Requests]: https://help.github.com/articles/using-pull-requests