**Update remote refs along with associated objects (Tracking) (Branch "current-branch" set up to track "remote-name/branch-name")**
~~~
git push -u remote-name release/branch-name
~~~

**Update remote refs along with associated objects (Tracked)**
~~~
git push
~~~

**Update remote refs along with associated objects (Branch)**
~~~
git push remote-name feature/branch-name
~~~

**Update remote refs along with associated objects (Tag)**
~~~
git push remote-name tag-name
~~~

**Update remote refs along with associated objects (Push all tags)**
~~~
git push remote-name --tags
~~~

**Update remote refs along with associated objects (Push all annotated tags)**
~~~
git push remote-name --follow-tags
~~~

**Update remote refs along with associated objects (Push all branches)**
~~~
git push remote-name --all
~~~

**Update remote refs along with associated objects (Delete specified branch)**
~~~
git push -d remote-name hotfix/branch-name
~~~

**Update remote refs along with associated objects (Delete specified tag)**
~~~
git push -d remote-name tag-name
~~~