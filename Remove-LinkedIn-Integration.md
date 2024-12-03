Execute these commands to remove LinkedIn integration from the codebase:

# Switch to main branch and create new feature branch

cd /Users/seanroberts/repositories/Auto_Jobs_Applier_AIHawk
git checkout main
git pull origin main
git checkout -b remove-linkedin

# Remove LinkedIn directory and output files

rm -rf src/job_portals/linkedIn
rm -rf data_folder/output/*

# Selective approach, Remove LinkedIn references and git history

git filter-branch --force --index-filter 'git rm -r --cached --ignore-unmatch src/job_portals/linkedIn' --prune-empty --tag-name-filter cat -- --all
git filter-branch --force --index-filter 'git rm -r --cached --ignore-unmatch $(git ls-files | grep -i linkedin)' --prune-empty --tag-name-filter cat -- --all
git for-each-ref --format='delete %(refname)' refs/original | git update-ref --stdin
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# OR brute force, Remove all git history

git checkout --orphan new-main
cp new-main-files-without-history/* .
git add -A
git commit -m "Initial commit"
git branch -D main
git branch -m main

# 6. Force push to remote repository

git push -f origin main

# Commit and push changes

git add .
git commit -m "Remove LinkedIn integration and references"
git push origin remove-linkedin