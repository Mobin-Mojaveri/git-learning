# Git Reflog – Complete Practice

## 1. What is Git Reflog?

`git reflog` records changes to the HEAD reference in the local repository.

It helps recover commits that may no longer be visible in the current branch history.

## 2. Git Log vs Git Reflog

- `git log`: Shows the commit history reachable from the current branch.
- `git reflog`: Shows recent local movements of HEAD and branch references.

## 3. Important Commands

```bash
git reflog
git reflog --oneline
git reflog show
git log --oneline
git status
```

## 4. Recover a Lost Commit

### Step 1: View Reflog

```bash
git reflog
```

### Step 2: Find the lost commit

Copy the commit hash from the reflog output.

### Step 3: Recover the commit

```bash
git reset --hard COMMIT_HASH
```

Replace `COMMIT_HASH` with the actual commit hash.

### Alternative: Create a recovery branch

```bash
git branch recovery-branch COMMIT_HASH
git switch recovery-branch
```

## 5. Practice Workflow

```bash
git init
git add .
git commit -m "Initial commit"

git add .
git commit -m "Second commit"

git log --oneline
git reset --hard FIRST_COMMIT_HASH

git reflog
git reset --hard SECOND_COMMIT_HASH

git log --oneline
```

## 6. Important Notes

- Reflog is local and is not pushed to GitHub.
- Reflog entries expire eventually.
- `git reset --hard` can permanently discard uncommitted changes.
- Always check `git status` before using reset.
- Reflog is useful for recovering lost commits, but it is not a backup.

## 7. Main Lesson

`git log` helps you inspect commit history.

`git reflog` helps you find previous HEAD positions and recover commits.
