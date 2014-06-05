**_Note: This is a draft, please provide feedback._**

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

This sets up your clone so you pull changes from [genome][] but will be push to your fork.  You'll use a _pull request_ to complete the circle.

[genome]: https://github.com/genome/
[gms-core]: https://github.com/genome/gms-core