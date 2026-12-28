# Python Day 10 Notes: Git Basics

## 1. What is Git?

**Git** records versions of your code. A **repository** is a project Git tracks. A **commit** is a saved snapshot. **GitHub** hosts repositories online.

## 2. First-time setup

```bash
git config --global user.name "Suresh"
git config --global user.email "you@example.com"
```

## 3. Daily workflow

```bash
git init                       # start a repository
git status                     # what changed
git add .                      # stage changes
git commit -m "Add calculator" # save a snapshot
git log --oneline              # history
git diff                       # unstaged changes
```

## 4. .gitignore

List files Git should skip. Never commit passwords or API keys.

```text
.venv/
__pycache__/
.env
*.pyc
```

## 5. Branches

A **branch** is a separate line of work.

```bash
git switch -c feature/search   # create and move
git add .
git commit -m "Add search"
git branch                     # list
git switch main
git merge feature/search
```

If your first branch is named `master`, use that in place of `main`. In a **merge conflict**, edit the marked lines, then `git add` and `git commit`.

## 6. GitHub

```bash
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
git pull
git clone https://github.com/<user>/<repo>.git
```

## 7. Undoing

| Command | Effect |
| --- | --- |
| `git restore file.py` | Discards unsaved-to-Git edits in the file |
| `git restore --staged file.py` | Unstages, keeps edits |
| `git revert <commit>` | New commit that reverses an old one |

## 8. Practice

- [ ] Commit your calculator
- [ ] Make a branch, change it and merge
- [ ] Push to GitHub
