# Advanced Git Guide

A practical guide to advanced Git commands and workflows.

## 1. Git Reset

The `git reset` command moves the current branch pointer to another commit.

### Soft Reset
```bash
git reset --soft HEAD~1
```
- Removes the latest commit from the current branch history.
- Keeps changes staged.

### Mixed Reset
```bash
git reset --mixed HEAD~1
```
- Removes the latest commit.
- Keeps changes in the working directory as unstaged changes.
- This is the default reset mode.

### Hard Reset
```bash
git reset --hard HEAD~1
```
- Removes the latest commit from the current branch.
- Resets the staging area and working directory.
- Warning: can discard tracked changes permanently.

## 2. Git Restore

Restore a file in the working directory:

```bash
git restore filename
```

Unstage a file:

```bash
git restore --staged filename
```

## 3. Git Revert

Creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert HEAD
```

Unlike reset, revert preserves the existing commit history.

Recommended for undoing commits on shared branches.

## 4. Git Rebase

Rebase moves or replays commits onto another base commit.

```bash
git switch feature
git rebase main
```

Benefits:
- Creates a linear project history.
- Makes commit history easier to read.

Warning: Rebase rewrites commit history. Avoid rebasing shared branches without coordination.

## 5. Resolving Rebase Conflicts

When a conflict happens:

```bash
git status
```

1. Open the conflicted file.
2. Resolve the conflict manually.
3. Save the file.
4. Stage the resolved file:

```bash
git add filename
```

5. Continue the rebase:

```bash
git rebase --continue
```

To cancel the rebase:

```bash
git rebase --abort
```

## 6. Interactive Rebase

Interactive rebase allows you to edit, reorder, combine, or remove commits.

```bash
git rebase -i HEAD~3
```

For editing the complete history, including the initial commit:

```bash
git rebase -i --root
```

## 7. Interactive Rebase Commands

| Command | Description |
|---|---|
| `pick` | Keep the commit |
| `reword` | Change the commit message |
| `edit` | Pause to modify the commit |
| `squash` | Combine with the previous commit and edit messages |
| `fixup` | Combine with the previous commit and discard its message |
| `drop` | Remove the commit |

After editing a commit:

```bash
git commit --amend -m "New commit message"
git rebase --continue
```

## 8. Important Notes

- `HEAD~1` refers to the parent of the current commit.
- `git reset --hard` can discard tracked changes.
- `git revert` is generally safer for shared history.
- Interactive rebase is useful for cleaning up local commit history.
- If a rewritten branch must be pushed to a remote, coordinate first and prefer `git push --force-with-lease` over `git push --force`.

## 9. Practice Checklist

- [ ] Practice soft, mixed, and hard reset.
- [ ] Restore a modified file.
- [ ] Unstage a file.
- [ ] Revert a commit.
- [ ] Rebase a feature branch onto main.
- [ ] Resolve a rebase conflict.
- [ ] Squash multiple commits.
- [ ] Edit a commit message.
- [ ] Drop a commit.

## 10. Cherry-pick

Cherry-pick applies a specific commit from another branch to the current branch.

### Basic Cherry-pick

```bash
git cherry-pick <commit-hash>
```

Applies the selected commit and creates a new commit.

### Cherry-pick without Commit

```bash
git cherry-pick -n <commit-hash>
```

Applies changes without automatically creating a commit. Changes remain staged.

### Cherry-pick Options

```bash
git cherry-pick --continue
git cherry-pick --abort
git cherry-pick --skip
```

- `--continue`: Continues after resolving conflicts.
- `--abort`: Cancels an ongoing cherry-pick operation.
- `--skip`: Skips the current commit in a multi-commit cherry-pick sequence.

### Handling Conflicts

1. Open the conflicted file.
2. Resolve the conflict manually.
3. Stage the resolved file:

```bash
git add filename
```

4. Continue the cherry-pick:

```bash
git cherry-pick --continue
```

### Practice

- Create a branch.
- Make a new commit.
- Switch to another branch.
- Apply the commit using cherry-pick.
- Repeat using `cherry-pick -n`.
- Review and manually commit the staged changes.

**Important:** Cherry-pick creates a new commit with a different hash from the original commit.

## Author

Mobin-Mojaveri
