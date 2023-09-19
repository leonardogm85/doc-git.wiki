**Remove a file by name from the index (Staging area -> Working directory)**
~~~
git rm --cached file-name
~~~

**Remove a file by extent from the index (Staging area -> Working directory)**
~~~
git rm --cached *.extent-name
~~~

**Remove a versioned file by name from the working tree and from the index (Staging area or Working directory -> Deleted)**
~~~
git rm file-name
~~~

**Remove recursively a versioned directory by name from the working tree and from the index (Staging area or Working directory -> Deleted)**
~~~
git rm -r directory-name
~~~