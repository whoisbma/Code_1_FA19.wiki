## Topics:
* Using a unix-type [terminal](https://medium.com/@grace.m.nolan/terminal-for-beginners-e492ba10902a)
* [Git](https://git-scm.com/), [Git Bash](https://gitforwindows.org/) for Windows
* [Github](https://guides.github.com/activities/hello-world/)
* Midterm work

## Review:

#### Terminal AKA Command Line

The terminal is a simpler, more traditional and fundamental way to interact with the computer than the normal mouse, desktop, finder/explorer etc. interface. Before computers had displays that were capable of handling graphic user interfaces, a text terminal was the primary way to get feedback to the user about the computer's state. It still remains the most powerful way to work with computers, and as a programmer you will be doing lots of things on the command line.

The material covered in class is for a Unix type terminal. If you're on Mac, you have this already (enter "Terminal" into Spotlight to open it). If you're on Windows, download and use [Git Bash](https://gitforwindows.org/).

There are many command line tutorials on the internet. The commands we covered in class:

* `pwd` print working directory
* `ls` list all files/directories in current directory
  * adding `-l` shows more file info
  * adding `-a` shows hidden files
  * adding `-la` combines both 
* `cd` "change directory"
  * with no argument, change to default/root
  * adding a directory name changes to that directory (you can drag this in)
  * adding `..` moves one directory up
  * adding `-` moves to the last selected directory
* `mkdir dirname` makes a directory in the current location called dirname
* `rmdir dirname` removes a directory in the current location called dirname
* `mv currentName newName` changes name from currentName to newName
* `touch filename.ext` - make a file called filename.ext in the current directory

#### Git

* `git init` sets up the current directory as a git repository (adds .git directory)
* `git add (filename, .)` - adds the selected files to the "to commit list"
* `git commit -m "message"` - makes the commit
* `git status` shows the status of the current working tree (e.g. anything to add, anything to commit)

#### Github

a place to store your commits/repos

* create a repository
* get the link (e.g. https://github.com/username/reponame.git)
* use the link in the local repo - `git remote add origin https://github.com/username/reponame.git`
* push any new commits to github - `git push origin master`

## Reference

* [https://www.davidbaumgold.com/tutorials/command-line/](https://www.davidbaumgold.com/tutorials/command-line/)
* [https://rogerdudler.github.io/git-guide/](https://rogerdudler.github.io/git-guide/)
* [https://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1/](https://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1/)
* [https://www.pcmag.com/feature/348634/the-forgotten-world-of-dumb-terminals](https://www.pcmag.com/feature/348634/the-forgotten-world-of-dumb-terminals)

## Examples

No code this week!

## Reading

No reading this week!

## Homework

The only homework for this week is your midterm! See Week 07 for details. Push your code to a github repo and send the link via the Canvas assignment.