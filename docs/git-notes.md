# Git Workflow Notes

1. git checkout -b feature/cli-workflow — create and switch to feature branch
2. git add . — stage changes
3. git commit -m "feat: add cli workflow script and notes" — commit on feature
4. git checkout main && git merge --no-ff feature/cli-workflow — merge back to main
