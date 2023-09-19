**Remote repository -> Local repository**

**Clone a repository in the current directory via HTTPS**
~~~
git clone https://github.com/leonardogm85/project-name.git
~~~

**Clone a repository in the current directory via SSH**
~~~
git clone git@github.com:leonardogm85/project-name.git
~~~

**Clone a repository in the specific directory**
~~~
git clone https://github.com/leonardogm85/project-name.git project-name
~~~

**Clone a repository in the root of the current directory**
~~~
git clone https://github.com/leonardogm85/project-name.git .
~~~

**Clone a specific branch of the repository**
~~~
git clone --branch branch-name https://github.com/leonardogm85/project-name.git
~~~

**Shallow clone a repository with a history truncated to specified number of commits**
~~~
git clone --depth=1 https://github.com/leonardogm85/project-name.git
~~~

**Clone a standalone central repository**
~~~
git clone --bare https://github.com/leonardogm85/project-name.git
~~~

**Clone a mirrored central repository**
~~~
git clone --mirror https://github.com/leonardogm85/project-name.git
~~~