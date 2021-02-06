# Initialize repository

> git clone (repository)

> git fetch

# Start working on some feature/issue

> git flow feature start (feature-branch)

# Commits and pushes

Commit how you would normally commit (GitKraken, Visual Studio...)

> git commit -m "message"

> git push

# Finish working on a feature

1. Create a pull request from the feature branch into develop
    a. Create a pull request in GitHub
    b. Check the branches you want to merge are correct (IMPORTANT!!)
    c. Assign your lead as reviewer
    d. Wait for approval
    e. If it was denied, make the appropriate fixes and request a review again
2. Merge locally:
> git flow feature finish (feature-branch)
3. Push develop branch:
> git push
