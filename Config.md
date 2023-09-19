**Set an author name to be used for all commits by the current user**
~~~
git config --global user.name "Leonardo Martins"
~~~

**Set an author email to be used for all commits by the current user**
~~~
git config --global user.email "leonardogm85@gmail.com"
~~~

**Set a text editor used by commands for all users on the machine**
~~~
git config --system core.editor "code -w"
~~~

**Set a default branch name for all users on the machine**
~~~
git config --system init.defaultbranch "main"
~~~

**Set merge as the default strategy for all users on the machine**
~~~
git config --system pull.rebase false
~~~

**Create shortcut for a command for the current user**
~~~
git config --global alias.lg "! git log --oneline"
~~~

**Open the global configuration file in a text editor for manual editing**
~~~
git config --global --edit
~~~

**List the local settings**
~~~
git config --local --list
~~~

**Get a specific configuration**
~~~
git config --global init.defaultbranch
~~~

**Remove a specific configuration**
~~~
git config --global --unset init.defaultbranch
~~~