**Reset current HEAD to the specified state (Does not touch the index file or the working tree) (Local repository -> Staging area)**
~~~
git reset --soft HEAD~0
~~~

**Reset current HEAD to the specified state (Resets the index but not the working tree) (Default) (Local repository -> Working directory)**
~~~
git reset --mixed HEAD~1
~~~

**Reset current HEAD to the specified state (Resets the index and working tree) (Local repository -> Deleted)**
~~~
git reset --hard HEAD~2
~~~

**Reset current HEAD to the specified state (Mixed) (Local repository -> Working directory)**
~~~
git reset HEAD~3
~~~

**Reset current HEAD to the specified state (Mixed) (Commit hash) (Local repository -> Working directory)**
~~~
git reset 2e98993
~~~

**Reset current HEAD to the specified state (Mixed) (Only specified files) (Local repository -> Working directory)**
~~~
git reset HEAD~4 file-name
~~~