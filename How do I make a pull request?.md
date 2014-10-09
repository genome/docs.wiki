You can use `hub pull-request` to create a pull request from the command line or you can do it on the GitHub website:

1. Select your fork's branch you want pulled into the [genome][] repository.

	![example of selecting branch](https://github-images.s3.amazonaws.com/help/branch/pick-your-branch.png)

1. Click the _Compare & review_ button.

	![example of the compare and review button](https://github-images.s3.amazonaws.com/help/pull_requests/pull-request-start-review-button.png)

1. You can change the versions you are comparing but often the defaults will be correct (see [Using Pull Requests](https://help.github.com/articles/using-pull-requests#changing-the-branch-range-and-destination-repository) for details):
![example of the compare and review screen](https://github.com/genome/docs/raw/master/compare_and_review.png)

1. Click _Create Pull Request_ and an issue will be created for the pull request.  See [[How do I review a pull request?]] for next steps.

Note that we will close pull requests that have been inactive for two weeks so that they don't cause noise on the [dashboard][].  You can always re-open the pull request once either party is able to participate in it again.

Related Links:

- [[How do I know my pull request will be (or has been) reviewed?]]
- [[How do I review a pull request?]]
- GitHub's [Using Pull Requests][]

[genome]: https://github.com/genome/
[Using Pull Requests]: https://help.github.com/articles/using-pull-requests
[dashboard]: https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3Agenome+sort%3Aupdated-desc