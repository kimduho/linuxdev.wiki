* deleting local and remote branch
```sh
$ git branch -d <test_local>
$ git push origin :<test_local>
```
* gitconfig
```sh
$ vi ~/.gitconfig
[user]
    email = <your_id@your_email.com>
    name = <git_id>
[commit]
    template = /home/<account_id>/.git-commit-template.txt
[core]
    editor = vim
[color]
    ui = auto
[credential]
    helper = cache --timeout 86400
```