# Prerequisites

1. communication with LinkedIn (concerns need to be addressed, for unblocking our accounts) & promising accounts will be unlocked "All accounts of the users who are related to this project".


Execute these commands to remove LinkedIn integration from the codebase:

# Switch to main branch and create new feature branch

```sh
cd /Users/seanroberts/repositories/Auto_Jobs_Applier_AIHawk
git checkout main
git pull origin main
git checkout -b remove-linkedin
```

# Remove LinkedIn directory and output files

```sh
rm -rf src/job_portals/linkedIn
rm -rf data_folder/output/* #this needs to be done at individual level
```

# brute force, Remove all git history

```sh
git checkout --orphan new-main
cp new-main-files-without-history/* .
git add -A
git commit -m "Initial commit"
git branch -D main
git branch -m main
```
by [@surapuramakhil](https://github.com/surapuramakhil)
how about copying all project files leaving src/job_portals/linkedin. and doing git init.

[@surapuramakhil](https://github.com/surapuramakhil) we should also consider **impact's** - I guess we won't be able to reopen any closed PRs - even it is not related to linkedin

# 6. Force push to remote repository

git push -f origin main

# Commit and push changes

git add .
git commit -m "Remove LinkedIn integration and references"
git push origin remove-linkedin


***
# Steps to be done at individual level
1. sync your fork repository