**Stash the changes in a dirty working directory away (Push)**
~~~
git stash save "feat: add feature to the project"
~~~

**Stash the changes in a dirty working directory away (Push)**
~~~
git stash push -m "docs: add document to the project"
~~~

**Stash the changes in a dirty working directory away (Push)**
~~~
git stash -m "fix: prevent racing of requests"
~~~

**Stash the changes in a dirty working directory away (Without message) (Push)**
~~~
git stash
~~~

**Stash the changes in a dirty working directory away (List)**
~~~
git stash list
~~~

**Stash the changes in a dirty working directory away (Pop) (Apply files and Drop stash) (Default stash index is 0)**
~~~
git stash pop stash-index
~~~

** Stash the changes in a dirty working directory away (Drop) (Default stash index is 0)**
~~~
git stash drop stash-index
~~~

**Stash the changes in a dirty working directory away (Clear) (Drop all stash)**
~~~
git stash clear
~~~

**Stash the changes in a dirty working directory away (Apply) (Default stash index is 0)**
~~~
git stash apply stash-index
~~~

**Stash the changes in a dirty working directory away (Show diff)**
~~~
git stash show -p stash-index
~~~