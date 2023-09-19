**Staging area -> Local repository**

**Commit the staged changes by text editor**
~~~
git commit
~~~

**Commit the staged changes by command line**
~~~
git commit -m "feat: create new feature"
~~~

**Stage all changes (Except untracked files) and commit by command line**
~~~
git commit -a -m "docs: create new document"
~~~

**Replace the last commit to staged changes and last commit combined**
~~~
git commit --amend -m "fix: prevent racing of requests"
~~~

**Replace the last commit to staged changes and last commit combined (Without message)**
~~~
git commit --amend --no-edit
~~~

**Commit the staged changes by command line (Only specific directory)**
~~~
git commit directory-name -m "feat: add directory"
~~~

**Commit the staged changes by command line (Only specific file)**
~~~
git commit file-name -m "feat: add file"
~~~