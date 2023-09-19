**Create and switch to a new branch**
~~~
git checkout -b feature/branch-name
~~~

**Switch to a specified branch**
~~~
git checkout hotfix/branch-name
~~~

**Switch to a specified tag**
~~~
git checkout tag-name
~~~

**Switch to a specified commit**
~~~
git checkout commit-hash
~~~

**Create and switch to a new branch based on another branch**
~~~
git checkout -b hotfix/branch-name another-branch
~~~

**Create and switch to a new branch based on specified commit (Commit hash)**
~~~
git checkout -b release/branch-name specified-commit
~~~

**Create and switch to a new branch based on specified tag**
~~~
git checkout -b feature/branch-name specified-tag
~~~

**Restore specified file to the specified state in index**
~~~
git checkout commit-hash file-name
~~~

**Restore specified file in working tree**
~~~
git checkout file-name
~~~

**Restore all files in working tree**
~~~
git checkout .
~~~