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
2. Merge locally:
> git flow feature finish (feature-branch)
3. Push develop branch:
> git push
