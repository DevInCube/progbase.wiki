# Credit modules

Every credit module has a string **module identifier**, which you can get from module page URL (for example, `https://progbase.herokuapp.com/modules/`**`progbase`**, `https://progbase.herokuapp.com/modules/`**`webprogbase`**).

## How to create and setup educational repository for credit module on BitBucket

Most of the module tasks should be done and commited to [BitBucket][bb] repository. After sign up on Progbase you should create an **educational credit module repository** on BitBucket with the name of credit module identifier. The repository should be private and you should not give any access to it to anyone, except your course teachers.

The next step is to setup interaction between BitBucket and Progbase:
1. Go to `Settings -> User and group access` and add a user __`public.hadyniak@gmail.com`__ (technical teacher email) in `ADMIN` mode.
2. In `Settings -> Webhooks` create a new __webhook__ with name __`Progbase`__ and URL link __`https://progbase.herokuapp.com/hooks/bitbucket`__
3. Go to the created Webhook and click `Enable History`

[git-install]: https://git-scm.com/downloads
[c-gitignore]: https://raw.githubusercontent.com/github/gitignore/master/C.gitignore
[bb]: https://bitbucket.org
[progbase/git]: https://progbase.herokuapp.com/modules/progbase/tasks/git