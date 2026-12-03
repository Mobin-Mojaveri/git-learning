# Git Bisect – Complete Guide

## 1. What is Git Bisect?

Git Bisect is an advanced Git debugging tool used to identify the commit that introduced a bug.

It uses Binary Search to find the first bad commit between a known good commit and a known bad commit.

Instead of checking every commit manually, Git automatically selects commits to test.

## 2. Important Commands

### Start Bisect

```cmd
git bisect start
```

Starts the bisect process.

### Mark the current commit as bad

```cmd
git bisect bad
```

Indicates that the current commit contains a bug.

### Mark a known commit as good

```cmd
git bisect good <commit>
```

Indicates that the specified commit does not contain the bug.

### Mark the current commit as good

```cmd
git bisect good
```

Marks the currently checked-out commit as good.

### Mark a commit as bad

```cmd
git bisect bad
```

Marks the currently checked-out commit as bad.

### Skip a commit

```cmd
git bisect skip
```

Skips a commit that cannot be tested.

### View the bisect log

```cmd
git bisect log
```

Displays the decisions made during the bisect session.

### Reset Bisect

```cmd
git bisect reset
```

Ends the bisect session and returns to the original branch position.

## 3. Practical Example

We created a repository named `Bisect-Practice` and made seven commits.

The bug was introduced in commit 4.

### Commit history

| Commit | Description | Status |
|---|---|---|
| Commit 1 | Initial version | Good |
| Commit 2 | Add version 2 | Good |
| Commit 3 | Improve application | Good |
| Commit 4 | Introduce bug | Bad |
| Commit 5 | Add new feature | Bad |
| Commit 6 | Update application | Bad |
| Commit 7 | Final update | Bad |

### Step 1: Start the process

```cmd
git bisect start
```

### Step 2: Mark the current commit as bad

```cmd
git bisect bad
```

### Step 3: Mark the initial commit as good

```cmd
git bisect good 9a37799
```

Git automatically checks out a commit in the middle of the history.

### Step 4: Test the selected commit

```cmd
type app.txt
```

If the file contains `BUG=YES`, mark it as bad:

```cmd
git bisect bad
```

Otherwise, mark it as good:

```cmd
git bisect good
```

Repeat until Git identifies the first bad commit.

### Step 5: Review the result

Git identified:

```text
3599b611 is the first bad commit

Commit 4 - Introduce bug
```

### Step 6: End the process

```cmd
git bisect reset
```

## 4. Automated Bisect

Git can run tests automatically using `git bisect run`.

Example:

```cmd
git bisect start
git bisect bad
git bisect good <known-good-commit>
git bisect run python test.py
```

Exit codes:

| Exit code | Meaning |
|---|---|
| `0` | Good |
| `1` to `127`, except `125` | Bad |
| `125` | Skip this commit |

The test script must return the correct exit code.

## 5. Important Notes

- Bisect uses Binary Search.
- A good