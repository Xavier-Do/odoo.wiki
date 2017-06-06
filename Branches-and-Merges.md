## Features branches

Rebase your feature branch, instead of merging mainline

    $ git pull --ff-only

## Merging into mainline

Squash branch instead of commit and mergge commit

A simple way to do so is to use `cherry-pick`:

    $ git remote update   # load latest PR refs
    $ git cherry-pick <commit>
    $ git commit --amend  # fix commit message that usually sucks

If there is more than one commit to merge, you can use:

    $ git cherry-pick <commit1> <commit2> ...

in the chronological order en order, but this is often an indication that the commits needs to rebase/squash the commits in a clean single one. The commands would then be:

    $ git remote update
    $ git cherry-pick <commit1> <commit2> ...
    $ git rebase -i   # squash commits + fix commit message 

