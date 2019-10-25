## Topics:

## Review:

#### Terminal

* `pwd` print working directory
* `ls` list all files/directories in current directory
  * `-l` shows more file info
  * `-a` shows hidden files
  * `-la` combines the above
* `cd` "change directory"
  * `blank argument` change to default/root
  * `directory name` change to directory (you can drag this in)
  * `..` one directory up
  * `-` the last selected directory
* `mkdir` dirname - make a directory in the current location called dirname
* `rmdir` dirname - remove a directory in the current location called dirname
* `mv` currentName newName - changes name from currentName to newName
* `touch` filename.ext - make a file called filename.ext in the current directory

#### Git

* `git init` sets up the current directory as a git repository (adds .git directory)
* `git add (filename, .)` - adds the selected files to the "to commit list"
* `git commit -m "message"` - makes the commit
* `git status`

#### Github

a place to store your commits/repos

* create a repository
* get the link (e.g. https://github.com/username/reponame.git)
* use the link in the local repo - `git remote add origin https://github.com/username/reponame.git`
* push any new commits to github - `git push origin master`

