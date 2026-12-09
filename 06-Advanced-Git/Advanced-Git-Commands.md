
# Advanced Git Commands

This document covers advanced Git commands and practical workflows.

## 1. Git Rebase

Rebase moves or replays commits onto another base commit.

```bash
git switch feature-branch
git rebase main
```

### Rebase Conflict

```bash
git status
# Resolve conflicts manually
git add <file>
git rebase --continue
```

Useful commands:

```bash
git rebase --abort
git rebase --skip
git rebase -i HEAD~3
```

Interactive Rebase options:

- `pick`: Keep a commit.
- `reword`: Change its commit message.
- `edit`: Stop to modify a commit.
- `squash`: Combine commits and edit the message.
- `fixup`: Combine commits and discard the later message.
- `drop`: Remove a commit.

Rebase rewrites commit history and creates new commit hashes.

## 2. Git Cherry-pick

Cherry-pick applies a specific commit to the current branch.

```bash
git switch main
git cherry-pick <commit-id>
```

Useful commands:

```bash
git cherry-pick --no-commit <commit-id>
git cherry-pick --continue
git cherry-pick --abort
```

Cherry-pick creates a new commit. It does not merge the entire source branch.

## 3. Branch Management

List branches:

```bash
git branch
git branch -a
```

Check merged and unmerged branches:

```bash
git branch --merged
git branch --no-merged
```

Rename a branch:

```bash
git branch -m old-name new-name
```

Delete a merged branch:

```bash
git branch -d branch-name
```

Force-delete a branch:

```bash
git branch -D branch-name
```

The `-D` option can delete a branch containing unmerged commits.

## 4. Git Bisect

Bisect uses binary search to find the commit that introduced a bug.

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

Test the version checked out by Git, then mark it:

```bash
git bisect good
```

or:

```bash
git bisect bad
```

When the culprit is found:

```bash
git bisect reset
```

## 5. Git Blame

Shows who last changed each line of a file.

```bash
git blame src/app.js
```

Show a specific line range:

```bash
git blame -L 1,20 src/app.js
```

## 6. Git Grep

Search for text inside tracked project files.

```bash
git grep "function"
git grep "searchTask" -- src/app.js
git grep -i "task"
```

The `-i` option makes the search case-insensitive.

## 7. Git Worktree

Worktree allows multiple working directories connected to one Git repository.

List worktrees:

```bash
git worktree list
```

Create a new worktree and branch:

```bash
git worktree add -b feature/new-task D:\New-Task main
```

Remove a worktree:

```bash
git worktree remove D:\New-Task
```

Prune stale worktree references:

```bash
git worktree prune
```

Removing a worktree does not automatically delete its branch.

## 8. Git Submodule

A submodule is an independent Git repository included inside another repository.

Add a submodule:

```bash
git submodule add <repository-url> <folder>
```

Inspect submodules:

```bash
git submodule status
git submodule
```

Initialize and update submodules:

```bash
git submodule init
git submodule update
```

Clone a repository with its submodules:

```bash
git clone --recurse-submodules <repository-url>
```

Update a submodule to the latest commit on its configured remote branch:

```bash
git submodule update --remote
```

After updating, record the changed submodule pointer in the parent repository:

```bash
git add .gitmodules <submodule-folder>
git commit -m "Update submodule"
```

## 9. Advanced Git Stash

Save tracked and untracked changes:

```bash
git stash push -u -m "Temporary changes"
```

List stashes:

```bash
git stash list
```

Inspect a stash:

```bash
git stash show -p stash@{0}
```

Apply without removing the stash:

```bash
git stash apply stash@{0}
```

Apply and remove the stash after success:

```bash
git stash pop stash@{0}
```

Delete one stash:

```bash
git stash drop stash@{0}
```

Delete all stashes:

```bash
git stash clear
```

Create a branch from a stash:

```bash
git stash branch new-branch stash@{0}
```

## 10. Important Notes

- Rebase rewrites commit history.
- Cherry-pick applies selected commits.
- Use `git branch -d` for safer branch deletion.
- Bisect helps identify bug-introducing commits.
- Blame and Grep help investigate source code.
- Worktree supports parallel development.
- Submodules connect independent repositories.
- Stash temporarily stores unfinished changes.
- Always inspect `git status` before destructive operations.

## Practice Repository

Repository: Git-Advanced-Practice

Main topics:

- Rebase and conflict resolution
- Cherry-pick
- Branch management
- Bisect
- Blame and Grep
- Worktree
- Submodule
- Stash
