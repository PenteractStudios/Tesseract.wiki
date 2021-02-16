# Gitflow

## Initialize repository

> git clone (repository)

> git fetch

> git flow init

If you get asked any question, leave the answers blank (default).

## Start working on some feature/issue

> git flow feature start (feature-branch)

## Commits and pushes

Commit how you would normally commit (GitKraken, Visual Studio...)

> git commit -m "message"

> git push

## Finish working on a feature

1. Create a pull request from the feature branch into develop
   1. Create a pull request in GitHub
   2. Check the branches you want to merge are correct (IMPORTANT!!)
   3. Assign your lead as reviewer
   4. Wait for approval
   5. If it was denied, make the appropriate fixes and request a review again
2. Merge locally:
> git flow feature finish (feature-branch)
3. Push develop branch:
> git push

# Do's and Don'ts

Do:
* Remember to check the working branch before starting to work
* Merge the develop branch into your feature periodically to solve conflicts earlier
* Always test after merging to check for issues

Don't:
* Work on the master or develop branches directly
* Finish a feature without an approved pull request