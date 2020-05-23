* Installing bazaar 
* Rename / Move files
* Resolve conflict
* Working with a shared (git-like) repository 

# Installing bazaar 

  * For linux/mac: use https://www.breezy-vcs.org/
  * For Windows: https://chocolatey.org/packages/bzr

(breezy is a branch of bazaar still under active development)

# Rename / Move files
When renaming (refactoring) a file from the IDE bzr can automatically detect the file moved by using
```
bzr mv --auto
```

# Resolve conflict
Bzr can automatically detect files where (text) conflicts are resolved:
```
bzr resolve 
```


 
# Working with a shared (git-like) repository 

If you prefer working within a git-like manner, with one repository with several branches, this can also be done with bazaar.
This workflow is very practical when working with an IDE like IntelliJ, as you can set up one project folder and then easily switch between branches without having to do any changes in the IDE.

To set up a shared repository run:
``` bash
mkdir .r
bzr init-repo --no-trees .
bzr branch lp:tapaal .r/tapaal
bzr co --lightweight .r/tapaal\ .
``` 
To show you current branch run:
``` bash
bzr info
```

To create (and switch to) a new branch from the current branch you can run:
``` bash
bzr switch -b .r/bugfix-1234
```

To switch between branches run:
``` bash
bzr switch <Branchname>
``` 
Eg. to switch to trunk run bzr switch tapaal. You do not need to include .r/, as switch is relative to the current branch path.

To list all branches:
``` bash
ls .r
```
See more on http://www.taoeffect.com/blog/2009/06/using-bazaar-like-git-repoalias-plugin/
