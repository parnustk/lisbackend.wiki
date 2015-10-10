# Git Workflow

## Start
Start is:

    git clone https://github.com/parnustk/lisbackend.git

You can setup ssh keys if you want to - https://help.github.com/articles/generating-ssh-keys/

## Commiting

Always use Issue nr in your commit example:

    "#2 added first logic"
Many commits can have one ref number

## Syncing with repository
All devs work in master branch. Commit asap You have done some coding/styling/other.  

NB! before push:

    git pull --rebase
    git push

It is quite reasonable to use IDE for git operations. Netbrans or Eclipse or other.