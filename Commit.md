**Staging area -> Local repository**

**Commit the staged changes (Use text editor)**
~~~
git commit
~~~

**Commit the staged changes (Use command line)**
~~~
git commit -m "feat: create new feature"
~~~

**Stage all changes (Except untracked files) and commit**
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

**Commit the staged changes (Only specific directory)**
~~~
git commit directory-name -m "feat: add directory"
~~~

**Commit the staged changes (Only specific file)**
~~~
git commit file-name -m "feat: add file"
~~~