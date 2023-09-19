**Local repository**

**List local branches**
~~~
git branch
~~~

**List local and remote branches**
~~~
git branch -a
~~~

**Create a new branch**
~~~
git branch feature/branch-name
~~~

**Delete branch**
~~~
git branch -d release/branch-name
~~~

**Rename branch (Local repository) (Force)**
~~~
git branch -M hotfix/branch-name
~~~

**Delete branch (Local repository) (Force)**
~~~
git branch -D release/branch-name
~~~

**Rename branch (Local repository)**
~~~
git branch -m hotfix/branch-name
~~~

**Delete branch (Local repository)**
~~~
git branch -d release/branch-name
~~~

**Create a new branch based on another branch**
~~~
git branch hotfix/new-branch another-branch
~~~

**Create a new branch based on specified commit**
~~~
git branch release/new-branch specified-commit
~~~

**Create a new branch based on specified tag**
~~~
git branch feature/new-branch specified-tag
~~~