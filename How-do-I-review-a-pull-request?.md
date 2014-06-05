**_Note: This is a draft, please provide feedback._**

1. You should probably wait until the pull request has been automatically tested before starting code review.  When the code has been tested, either by Jenkins or Travis CI, they will update the pull request.

	![testing approved](https://github.com/genome/docs/raw/master/tested.png)

1. Anyone can provide review for pull requests in the [genome][] organization's repository.  People are encouraged to participate in code review regardless of relative skill levels.  To get a sense of what is expected during code review see the [[Code Review Guidelines]].

1. Leave feedback as comments on the pull request. You can leave comments on four different levels.  See this [screenshot][1] with example of each.  Notice how the context/headers for each type vary slightly.  Commit hashes, filenames, and line numbers are hyperlinks as well.

    - Comments on the pull request itself.

        Add this type of comment at the bottom of the "Conversation" tab of the pull request.

    - Comments on a specific line of the _Files changed_ of a pull request.

        As described on GitHub's [Adding commit comments](https://help.github.com/articles/adding-commit-comments) tutorial, from the _Files changed_ tab, hover over the line of code where you'd like to add a comment, and click the blue comment icon.

    - Comments on a specific commit within the pull request.

        Go to the "Commits" tab of the pull request and click on a commit message or commit hash.  Add this type of comment at the bottom of the commit page.

    - Comments on a specific line of a specific commit.

        Like adding a comment on a specific commit but hover over the line of code where you'd like to add a comment, and click the blue comment icon.

1. To make it very explicit when you are satisfied with the code you should leave a comment that says either '+1' or '+2':

    - '+1' means you are satisfied but you feel the code warrants another review by someone else.
    - '+2' means that you are satisfied and that you think the code can immediately be accepted.

1. Once approved, the actual merge of the pull request will need to be done by someone with write access to the [genome][] organization's repository; typically either the assignee of the pull request.  By convention we wait one business day to merge to give interested parties a chance to review.

_Note: The numbering is messed up, presumably, because of a glitch with the Markdown parser.  At some point it can be fixed manually._

[genome]: https://github.com/genome/
[1]: https://github.com/genome/docs/raw/master/comments.png