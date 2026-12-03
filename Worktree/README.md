# Git Worktree – Complete Guide

## 1. What is Git Worktree?

Git Worktree allows us to work with multiple branches of the same Git repository in separate directories simultaneously.

Instead of switching branches repeatedly, we can have multiple working directories connected to one repository.

### Benefits
- Work on multiple branches simultaneously.
- Avoid repeatedly switching branches.
- Keep feature development separate from the main branch.
- Improve productivity when working on multiple tasks.

## 2. Important Commands

### List all worktrees

```cmd
git worktree list
```

Displays all working directories connected to the repository.

### Create a new worktree with a new branch

```cmd
git worktree add -b feature/login ../Project-Login main
```

Creates a new branch named `feature/login` and checks it out in `../Project-Login`.

### Add a worktree for an existing branch

```cmd
git worktree add ../Project-Hotfix hotfix
```

Creates a new working directory using the existing `hotfix` branch.

### Remove a worktree

```cmd
git worktree remove ../Project-Login
```

Removes the specified worktree.

### Remove a worktree with uncommitted changes

```cmd
git worktree remove --force ../Project-Login
```

Forcefully removes a worktree. Be careful: uncommitted changes may be lost.

### Prune stale worktree information

```cmd
git worktree prune
```

Removes administrative information about worktrees that no longer exist.

### Lock a worktree

```cmd
git worktree lock ../Project-Login
```

Prevents Git from automatically pruning the worktree.

### Unlock a worktree

```cmd
git worktree unlock ../Project-Login
```

Unlocks a previously locked worktree.

## 3. Practical Workflow

### Step 1: Create a feature worktree

```cmd
git worktree add -b feature/payment ../Payment-Project main
```

### Step 2: Enter the new directory

```cmd
cd ../Payment-Project
```

### Step 3: Make changes and commit

```cmd
echo Payment feature >> payment.txt
git add .
git commit -m "Add payment feature"
```

### Step 4: Return to the main worktree

```cmd
cd ../Main-Project
```

### Step 5: Merge the feature branch

```cmd
git merge feature/payment
```

### Step 6: Remove the worktree

```cmd
git worktree remove ../Payment-Project
```

### Step 7: Delete the merged branch

```cmd
git branch -d feature/payment
```

### Step 8: Verify worktrees

```cmd
git worktree list
```

## 4. Important Notes

- Multiple worktrees share the same Git repository data.
- Each worktree has its own working directory and checked-out branch.
- The same branch generally cannot be checked out in multiple worktrees simultaneously.
- A worktree can be in a detached HEAD state.
- Removing a worktree does not automatically delete its branch.

## 5. Useful Commands Summary

| Command | Description |
|---|---|
| `git worktree list` | List worktrees |
| `git worktree add` | Create a worktree |
| `git worktree remove` | Remove a worktree |
| `git worktree prune` | Clean stale records |
| `git worktree lock` | Lock a worktree |
| `git worktree unlock` | Unlock a worktree |

## 6. What I Learned

- How to create multiple working directories.
- How to work on multiple branches simultaneously.
- How to merge changes from a worktree.
- How to remove worktrees safely.
- How to manage worktrees professionally.										