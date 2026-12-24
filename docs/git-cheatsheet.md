# Production Git Cheat Sheet for DevOps Engineers

## Daily Essentials
```bash
git status -sb
git switch -c feat/add-monitoring
git add -p                         # Stage hunks selectively
git commit -m "feat(aks): enable prometheus scraping"
git push -u origin feat/add-monitoring
```

## Syncing & Clean History
```bash
git fetch origin --prune
git rebase origin/main             # Linear history on feature branch
git push --force-with-lease        # Safe force-push after rebase
```

## Emergency Recovery
```bash
git reflog                         # Find lost commits/HEAD positions
git revert <commit-sha>            # Safe rollback on shared branches
git cherry-pick <commit-sha>       # Port a hotfix commit cleanly
git stash push -m "wip: nsg rule"  # Save uncommitted work temporarily
```

## Debugging History
```bash
git log --oneline --graph --decorate -n 20
git bisect start && git bisect bad && git bisect good v1.0.0
```
