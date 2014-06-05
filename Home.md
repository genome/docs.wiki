**_Note: This is a draft, please provide feedback._**

The overall process is that you will fork an official repository, push changes to your fork, and then make a pull request to merge those changes into the official repository.  When you clone a repository you will have to take a couple extra steps, see [[How do I clone a repository?]].  Once you have completed the changes you want to make you will make a pull request, see [[How do I make a pull request?]]  If you would like to review some pull requests then check out the [[Code Review Guidelines]] and [[How do I review a pull request?]].

![workflow graph](https://github.com/genome/docs/raw/master/workflow.png)

#### Why Code Review?

[Wikipedia](https://en.wikipedia.org/wiki/Code_review) has a short introduction to code review with several references.

From [What makes a good engineering culture?](http://www.theeffectiveengineer.com/blog/what-makes-a-good-engineering-culture):

> Maintaining a high-quality code base increases the productivity of the entire engineering team. Cleaner code is easier to reason about, quicker to develop on, more amenable to changes, and less susceptible to bugs. A healthy code review process makes this possible.

> Establishing a process for timely code reviews improves code quality in a few ways.  First, the peer pressure of knowing that someone will be reviewing your code and that committing poorly written code will likely let down your teammates is a strong deterrent against hacky, unmaintainable, or untested code. Second, code reviews provide opportunities for the code reviewer and author to learn from each other to write better code.

> If the code reviews are easily accessible to other members of the engineering team, then the reviews also bring along the benefits of a) increasing accountability for reviewing code in a timely manner, b) allowing team members -- particularly, newer ones -- to model off of others' good code reviews, and c) speeding up the dissemination of best coding practices.

> Counter-arguments that nimble teams don't have time to spend on code reviews ignore the technical debt that can easily accumulate from poorly written code. Ooyala, in its very early startup days, used to optimize for cranking out as many features as possible, with an absence of code reviews; the result was that while the initial product may have gone to market more quickly, the resultant code became painful to modify, and we spent over a year just rewriting brittle code to eliminate technical debt.

> Google, at its size, does pre-commit code reviews for all code, but smaller teams don't need to be as comprehensive or strict, and not all code needs to be reviewed with the same rigor.