**_Note: This is a draft, please provide feedback._**

Remember that the goal of code review is multi-purpose: increase software maintainability, improve software quality, and encourage knowledge sharing.  By participating in code review you are both mentor and mentee, sometimes simultaneously.

1. If feedback is split amongst several peers or only a single peer has offered review then the author gets final say (and responsibility).

1. Are you able to understand the change as it is written?  If not, leave feedback professionally asking for clarification.  If you think another developer would have the same trouble perhaps a change to the code is necessary or maybe a comment is needed.

1. Given your understanding of the code do you think it is reasonably tested?  Do you think any important edge cases were missed?

1. Does the change introduce duplicate code either within the change or more broadly?

1. Keep in mind your personal preferences and don't impose them on others.  At some point we can create an automated test to ensure consistent style across the team.  Until then consistency around the change is all that should be evaluated, e.g. tabs *or* spaces is fine but tabs *and* spaces is not.

1. Review other peoples code even if you don't feel qualified.  Chances are you will either end up having something to contribute or you will learn something.  You can always recommend that another person review the code if you only feel confident reviewing a portion of it.

To make it very explicit when you are satisfied with the code you should leave a comment that says either '+1' or '+2':
- '+1' means you are satisfied but you feel the code warrants another review by someone else.
- '+2' means that you are satisfied and that you think the code can immediately be accepted.

You can leave comments about the pull request...

* at the bottom of the "Conversation" tab to comment about the pull request in full.

* on a particular commit by going to the "Commits" tab of the pull request, and clicking on the commit message or commit hash.

* on a particular line by going to the "Files changed" tab or one of the pull request's commits, and clicking on the blue discussion icon that appears to the left of a line of source code when the mouse is over it.