**Local repository**

**List the commit logs**
~~~
git log
~~~

**List the commit logs with difference between before and after of files**
~~~
git log -p
~~~

**List a specific number of the commit logs**
~~~
git log -1
~~~

**List the commit logs summarized on one line (Show long hash)**
~~~
git log --pretty=oneline
~~~

**List the commit logs summarized on one line (Show short hash)**
~~~
git log --oneline
~~~

**List the formatted commit logs**
~~~
git log --pretty=format:'%C(yellow)%h %C(white)%ci %C(green)%s %C(magenta)%d %C(cyan)[%an]'
~~~