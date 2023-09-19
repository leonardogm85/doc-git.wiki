**Show changes between last commit and working tree (Local repository -> Working directory)**
~~~
git diff
~~~

**Show changes between commits (Local repository) (Commit hash)**
~~~
git diff 2e98993 57f5146
~~~

**Show changes between commits of a specific file (Local repository) (Commit hash)**
~~~
git diff 2e98993 57f5146 file-name
~~~

**Show changes between specific commit and working tree (Local repository -> Working directory) (Commit hash)**
~~~
git diff 2e98993
~~~

**Show changes between staged changes and working tree (Staging area -> Working directory)**
~~~
git diff --staged
~~~

**Show changes between specific commit and staged changes (Local repository -> Staging area) (Commit hash)**
~~~
git diff --staged 57f5146
~~~