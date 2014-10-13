Notifications from GitHub can be overwhelming with the default configuration.  Here is some info to understand why you may be receiving notification and how you can customize your settings to your liking.

### Pull Request Dashboard

GitHub provides a dashboard interface for _Issues_ and _Pull Requests_ that is based on a [search filter][].  Here's an [example](https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3Agenome+sort%3Aupdated-desc) to show open `genome` organization pull requests.

[search filter]: https://help.github.com/articles/using-search-to-filter-issues-and-pull-requests/

### Watching Repositories

If you go to the [Watching](https://github.com/watching) tab you can do two things.  One is you can review the list of all repositories you are currently watching.  The second is you could toggle the _Automatically watch_ option.

For any given repository you can with either be _ignoring_, _watching_, or _not watching_.  _Ignoring_ means all notifications will be suppressed for that repository.  _Watching_ means you will receive all notifications for that repository.  _Not watching_ means you will only be notified when you are a participant in an issue or pull request or when someone specifically [mentions][] you.

The _Automatically watch_ option means you will automatically watch any repository for which you’re given push access.  For example, if you are an _Owner_ of the `genome` organization you will automatically watch all `genome` organization repos.

### Notifications

You can customize where you receive notifications in the [Notification center][].  The options are fairly self-explanatory so just visit that page.  One important setting I'll call attention to is that you can customize what email address receives notifications for organizations you are in.  So if you use a personal GitHub account you could add your work email and have `genome` organization repos go to your work email instead of your personal email.

### RSS Feeds

Separate from web and/or email notifications is the ability to use RSS feeds.  Here I'll just link the `genome` organization feed as well as two filtered feeds [nnutter][] made using [Yahoo! Pipes][].  These are based on [nnutter][]'s Genome Organization Activity feed.

- Genome Organization Activity (Look for _Subscribe to News Feed_ on the [genome dashboard](https://github.com/orgs/genome/dashboard))
- [New Genome Pull Requests](http://pipes.yahoo.com/pipes/pipe.run?_id=4e85c9c24a9f1af1f0fb40dc6d52f04c&_render=rss)*
- [New Genome Organization Pull Requests](http://pipes.yahoo.com/pipes/pipe.run?_id=511cf3683286d018f980ae851c4b05f3&_render=rss)*

_* It might be best if you made your own [Yahoo! Pipes][] feeds which [nnutter][] is happy to assist with._

[nnutter]: https://github.com/nnutter
[mentions]: https://help.github.com/articles/writing-on-github/#name-and-team-mentions-autocomplete
[Notification center]: https://github.com/settings/notifications
[Yahoo! Pipes]: http://pipes.yahoo.com/pipes/
[Genome Organization Activity]: https://github.com/organizations/genome/nnutter.private.atom?token=207011__eyJzY29wZSI6IkF0b206L29yZ2FuaXphdGlvbnMvZ2Vub21lL25udXR0ZXIucHJpdmF0ZS5hdG9tIiwiZXhwaXJlcyI6Mjk5MTE1NTM1OX0=--f7d80133d508bc83d5048d0005858b988c79c0f1