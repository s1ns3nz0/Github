# GitHub Repository Management

A personal cheat sheet for managing GitHub repositories — from initial setup to daily workflows.

---

## 📌 What's Inside

- **Setup** — Initializing repos, connecting local to remote
- **Daily Workflow** — add, commit, push, pull
- **Branching** — creating, merging, deleting branches
- **Commit Standards** — Conventional Commits reference
- **Troubleshooting** — common errors and fixes

---

## ⚡️ Quick Reference

### Starting a Repo
```bash
git init
git add .
git commit -m "feat: initial commit"
gh repo create REPO_NAME --public --source=. --remote=origin --push
```

### Daily Workflow
```bash
git pull                        # Sync latest changes
git add .                       # Stage all changes
git commit -m "type: message"   # Save snapshot
git push                        # Upload to GitHub
```

### Branching
```bash
git branch BRANCH_NAME          # Create branch
git checkout BRANCH_NAME        # Switch to branch
git checkout -b BRANCH_NAME     # Create and switch at once
git merge BRANCH_NAME           # Merge into current branch
git branch -d BRANCH_NAME       # Delete branch
```

---

## 📝 Commit Message Format

```
<type>(<scope>): <short summary>
```

| Type | When to Use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code restructure |
| `chore` | Config, dependencies |

---

## 🗂️ Folder Structure

```
GitHub_Management/
├── setup/
├── workflow/
├── branching/
├── commit-standards/
└── troubleshooting/
```

---

## 🙋 About

Personal notes and commands I use day-to-day for managing GitHub repositories.
Always evolving as I learn more. PRs and suggestions are welcome!
