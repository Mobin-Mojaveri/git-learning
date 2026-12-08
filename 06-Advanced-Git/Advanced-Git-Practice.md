
# Advanced Git Practice

## 1. Merge

Merge is used to combine changes from different branches.

### Fast-Forward Merge

A fast-forward merge moves the target branch forward when there are no independent commits on it.

```bash
git switch main
git merge feature/add-task
```

### Three-Way Merge

A three-way merge combines independent branch histories and creates a merge commit.

```bash
git switch main
git merge feature/change-title
```

## 2. Merge Conflict

A merge conflict happens when Git cannot automatically combine changes.

Conflict markers:

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> feature-branch
```

Steps to resolve:

```bash
git status
# Edit the conflicted file and remove conflict markers
git diff
git add index.html
git commit -m "Resolve merge conflict"
```

## 3. Inspecting Git History

```bash
git log --oneline
git log --oneline --all --graph
git show <commit-id>
git show --stat <commit-id>
git show --pretty=fuller <commit-id>
```

A merge commit has two parent commits.

## 4. Git Revert

Revert creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert <commit-id>
```

To reverse a previous revert:

```bash
git revert <revert-commit-id>
```

### Reset vs Revert

| Command | Purpose |
|---|---|
| git reset | Moves HEAD and may change staging/working files |
| git revert | Creates a new commit that reverses an earlier commit |

Revert is generally safer for shared history.

## 5. Git Stash

Stash temporarily stores changes without creating a regular commit.

### Save changes

```bash
git stash push -u -m "Temporary changes"
```

The `-u` option includes untracked files.

### List stashes

```bash
git stash list
```

### Apply a stash

```bash
git stash apply stash@{0}
```

Apply restores changes but keeps the stash entry.

### Pop a stash

```bash
git stash pop stash@{0}
```

Pop restores changes and removes the stash entry if successful.

### Important Stash Notes

- `git stash apply` does not remove the stash.
- `git stash pop` removes the stash after successful restoration.
- Git may refuse to restore a stash if an untracked file with the same name already exists.
- In that situation, protect or move the existing file before restoring the stash.

## 6. Useful Commands Summary

```bash
git branch
git switch <branch>
git merge <branch>
git status
git diff
git diff --staged
git log --oneline --all --graph
git show <commit-id>
git revert <commit-id>
git stash push -u -m "message"
git stash list
git stash apply
git stash pop
```

## Practice Result

Topics practiced:

- Branch merging
- Fast-forward merge
- Three-way merge
- Merge conflict resolution
- Merge commit inspection
- Revert and revert of revert
- Stash, apply, and pop
- Handling untracked files during stash restoration
