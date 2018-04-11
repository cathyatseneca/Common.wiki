The current version of git on matrix is older and github has invalidated weaker forms of encryption when pushing and pulling from repos stored on github.  If you had setup your remote* with https, you will not be able to push or pull from matrix until git gets updated. However there is a workaround.  If you setup your remote using ssh you will be able to push or pull your repos from matrix without issue.




Here are the steps you will need to do:

1. setup your ssh keys (https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
    make sure you are in "linux" instructions by clicking at the top of that page.  Perform all instructions on matrix not your local computer
2. At this point, you can use ssh protocol for remotes on matrix.  What this means is that if you clone a new repo, you should make sure that it is using ssh and not https.
3. To see what protocol your remote is setup with use the following command:
   * ```git remote -v```
      * if you see something like: ```origin	git@github.com...``` then it means you are using ssh
      * if you see something like: ```origin	https://github.com...``` then it means you are using https
4. If your remote is setup to use https and not ssh, you can easily change it without affecting any of your files.  All you are doing is changing the shortcut to refer to something else.  This is what you will do:
   ```
    git remote remove origin
    git remote add origin paste-github-ssh-uri-here
   ```

#### Terminology

* remote - a remote is a shortcut to a remotely stored repository.  When you clone a repo from github, it automatically sets up a remote named origin to associate with the github repo uri.  in otherwords "origin" is an alias for the repo's uri.
