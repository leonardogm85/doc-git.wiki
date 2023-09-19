**Initialize a new git repo with support for the branching model**
~~~
git flow init
~~~

**Manage your feature branches (Feature)**

_Start_
\
_Create a new local branch feature/branch-name based on develop branch;_
\
_And Switch to a new feature/branch-name branch_
~~~
git flow feature start branch-name
~~~

_Finish_
\
_Merge the feature/branch-name into the develop branch;_
\
_Delete the local / remote branch feature/branch-name;_
\
_And Switch to the develop branch_
~~~
git flow feature finish branch-name
~~~

**Manage your release branches (Release)**

_Start_
\
_Create a new local branch release/branch-name based on develop branch;_
\
_And Switch to a new release/branch-name branch_
~~~
git flow release start branch-name
~~~

_Finish_
\
_Merge the release/branch-name into the main branch;_
\
_Create a new tag based on main branch;_
\
_Back merge the tag into the develop branch;_
\
_Delete the local / remote branch release/branch-name;_
\
_And Switch to the develop branch_
~~~
git flow release finish branch-name
~~~

**Manage your hotfix branches (Hotfix)**

_Start_
\
_Create a new local branch hotfix/branch-name based on main branch;_
\
_And Switch to a new hotfix/branch-name branch_
~~~
git flow hotfix start branch-name
~~~

_Finish_
\
_Merge the hotfix/branch-name into the main branch;_
\
_Create a new tag based on main branch;_
\
_Back merge the tag into the develop branch;_
\
_Delete the local / remote branch hotfix/branch-name;_
\
_And Switch to the develop branch_
~~~
git flow hotfix finish branch-name
~~~