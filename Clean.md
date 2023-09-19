**Working directory**

**Remove untracked files from the working tree (Only root) (When the clean.requireForce variable is set to false)**
~~~
git clean
~~~

**Remove untracked files from the working tree (Only root) (When the clean.requireForce variable is not set to false)**
~~~
git clean -f
~~~

**Remove untracked files from the working tree (All files)**
~~~
git clean -d
~~~

**Show which files would be removed from working directory**
~~~
git clean -n
~~~