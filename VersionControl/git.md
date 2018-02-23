# GIT

## To crete a remore bare repository:

    git init --bare 
    
## Create a local repo with a working director

    git init

## Configure user settings
    git config --global user.name "blindjustis"
    git config --global user.email david.hewitt@alteredlife.co.uk

## Cache remote cerdentials for https
Cache for 8 hours
    git config --global credential.helper 'cache --timeout=28800'
    
## Remove changes
first remove changes to modified files

    git reset --hard
    
then remove extra untracked files and directories

    git clean -fd
    
you can use -n to dry run
    

## list changed files
 to get the revision id
    
    git log

To Get the Changes for that id

    git diff-tree --no-commit-id --name-only -r <<revision id>>

## Tags
There are diffrent kinds of tags.

    git tag 1.0

IS THE WRONG WAY TO DO IT - it really creates a kind of branch

    git tag -a 1.0

Will create a tag that can be moved.

If you move tags locally and then want to push the move use

    git push origin --tags -f

The -f is important.

Other suers will have to delete thier tags to pull.

## stash changes

if you are working on a branch and need to merge in something without committing your current work

    git stash save -u <<name of the stash>>

This will include untracked files (e.g. new ones) and roll back to HEAD

Note that sourcetree does not do a -u

