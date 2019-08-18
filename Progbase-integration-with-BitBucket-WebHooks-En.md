# Credit modules

Every credit module has a string **module identifier**, which you can get from module page URL (for example, `https://progbase.herokuapp.com/modules/`**`progbase`**, `https://progbase.herokuapp.com/modules/`**`webprogbase`**).

## How to create and setup educational repository for credit module on BitBucket

Most of the module tasks should be done and commited to [BitBucket][bb] repository. After sign up on Progbase you should create an **educational credit module repository** on BitBucket with the name of credit module identifier. The repository should be private and you should not give any access to it to anyone, except your course teachers.

The next step is to setup interaction between BitBucket and Progbase:
1. Go to `Settings -> User and group access` and add a user __`public.hadyniak@gmail.com`__ (technical teacher email) in `ADMIN` mode.
2. In `Settings -> Webhooks` create a new __webhook__ with name __`Progbase`__ and URL link __`https://progbase.herokuapp.com/hooks/bitbucket`__
3. Go to the created Webhook and click `Enable History`

## Tasks to do perform in BitBucket repository

Now all changes to your BitBucket repository will be processed with Progbase website. Progbase handles all directories inside `labs` and `tasks` root directories of you repository. Any such directory should have a name that corresponds to task identifier. You can check the task commit and check process with task [progbase/git][progbase/git].

## Local repository

1. Install [`git`][git-install] application on your local computer.
1. Create a directory for all your educational projects (e.g. `projects`). Change terminal directory to it.
1. Clone your remote repository into your local repository with `git clone` command.
1. Change directory to the newly created repository folder (`projects/progbase') and create a new file named `.gitignore`. This file will list all file extensions that will not be sent to your remote repository. The contents of this file depends on programming language and development environment of the credit module. [Example][c-gitignore] for `progbase` module.
1. Create directory `labs` in repository root directory and add empty file named `index` into it.

## Local repository changes synchronization with the remote repository

1. Save all your local repository changes with commands:
    - `git add -A`
    - `git commit -m "MESSAGE"` but use some actual changes description text instead of `MESSAGE`
1. Synchronize local and remote repositories with command:  
    `git push origin master`
1. If you got to your BitBucket repository webpage, you should see there a new  `labs` directory

[git-install]: https://git-scm.com/downloads
[c-gitignore]: https://raw.githubusercontent.com/github/gitignore/master/C.gitignore
[bb]: https://bitbucket.org
[progbase/git]: https://progbase.herokuapp.com/modules/progbase/tasks/git