# Git Blame – Complete Guide

## 1. What is Git Blame?

Git Blame is a Git command used to identify who last modified each line of a file and which commit introduced that line's current content.

It is especially useful for:
- Understanding code history.
- Finding the author of a change.
- Investigating bugs.
- Tracking modifications to specific lines.

## 2. Basic Command

```cmd
git blame app.txt
```

Displays the last commit associated with each line of the file.

Example:

```text
a8d34e1b (Mobin-Mojaveri 2026-12-03 13:19:53 1) NAME=MyApp
^df74bce (Mobin-Mojaveri 2026-12-03 13:13:09 3) STATUS=ACTIVE
```

Each line contains:
- Commit hash
- Author
- Date
- Line number
- Line content

The `^` prefix indicates that the line is attributed to the file's boundary commit in the history being inspected.

## 3. Important Commands

### Show line numbers

```cmd
git blame -n app.txt
```

Displays line numbers explicitly.

### Inspect a specific range

```cmd
git blame -L 1,3 app.txt
```

Displays only lines 1 through 3.

### Show author email

```cmd
git blame -e app.txt
```

Displays the author's email address.

### Inspect a file at a specific commit

```cmd
git blame <commit> app.txt
```

Shows line attribution for the file at the specified commit.

### Inspect a specific line range

```cmd
git blame -L 2,5 app.txt
```

Shows attribution for lines 2 through 5.

## 4. Understanding Changes with Git Show

After finding a commit with Git Blame, inspect its changes:

```cmd
git show <commit>
```

This displays:
- Commit information
- Author and date
- Commit message
- Files changed
- Added and removed lines

Diff symbols:

| Symbol | Meaning |
|---|---|
| `+` | Added line |
| `-` | Removed line |
| No symbol | Unchanged line |

## 5. Track the History of Specific Lines

Use:

```cmd
git log -p -L 1,2:app.txt
```

This displays the history and patches for lines 1 and 2.

It helps track how a specific part of a file changed over time.

## 6. Author Statistics

```cmd
git shortlog -sn
```

Displays contributors ordered by the number of commits.

## 7. Practical Workflow

### Step 1: Inspect a file

```cmd
git blame app.txt
```

### Step 2: Identify the commit

Find the commit hash associated with the line you want to investigate.

### Step 3: Inspect the commit

```cmd
git show <commit>
```

### Step 4: Inspect a specific range

```cmd
git blame -L 1,3 app.txt
```

### Step 5: Review line history

```cmd
git log -p -L 1,2:app.txt
```

## 8. Important Notes

- Git Blame identifies the last commit that modified each line.
- It does not necessarily identify the original author of the code.
- Renames and copied code can affect attribution; options such as `-M` and `-C` help detect moved or copied lines.
- Git Blame is a diagnostic tool, not a measure of developer responsibility.

## 9. What I Learned

- How to identify the author of each line.
- How to inspect line-level history.
- How to find the commit responsible for a change.
- How to use Git Show with Git Blame.
- How to investigate bugs using Git history.