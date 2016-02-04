1. Make sure you have installed `hub` ([[How do I install 'hub'?]]).

1. If you have an existing clone of a the [genome][] repo you can skip to Step 6. 

1. Go to the project on the [genome][] organization page.

1. Select a repository.  For example [genome/genome][].

1. Clone the repository in the [genome][] organization using its clone URL.

	![example of clone URL](https://github-images.s3.amazonaws.com/help/repository/remotes-url.png)
	
	For example:
	
		git clone https://github.com/genome/genome.git

1. Change to the cloned directory.  For example, `cd genome`.

1. Setup a remote in your repository pointing to your forked repository on GitHub.  For example:

		GITHUB_USERNAME=nnutter
		FORK_REMOTE=$GITHUB_USERNAME
		hub fork
		git config --replace-all remote.pushdefault $FORK_REMOTE
		git config --replace-all push.default current
		git fetch --all
	
	_Note: The value of `FORK_REMOTE` is your GitHub username because that is what `hub` uses._
        _Note: 2 factor auth can cause an issue with using hub here [2 factor and hub](https://github.com/github/hub/issues/680)_

This sets up your clone so you pull changes from [genome][] but will be push to your fork which basically means you can `git pull` and `git push` like you're probably used to.  When you are ready to have your changes merged into the upstream (origin) repo you will make a _pull request_.

[genome]: https://github.com/genome/
[genome/genome]: https://github.com/genome/genome