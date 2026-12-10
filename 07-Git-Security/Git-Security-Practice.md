# Git Security — Practical Guide

## Introduction

This document covers practical Git security techniques, including protecting sensitive files, detecting exposed secrets, and removing sensitive files from Git history.

All credentials used in these exercises are fake test values.

---

## 1. Protect Sensitive Files with .gitignore

Sensitive files such as `.env` should not be committed to Git.

Example `.env`:

```env
SECRET_KEY=FAKE_TEST_SECRET_123456
DATABASE_PASSWORD=FAKE_PASSWORD_123456
API_TOKEN=FAKE_TOKEN_123456
```

Create a `.gitignore` file:

```gitignore
.env
```

Check Git status:

```cmd
git status
```

Verify ignored files:

```cmd
git status --ignored
```

Check which rule ignores `.env`:

```cmd
git check-ignore -v .env
```

### Important Commands

```cmd
git add .env
```

Git refuses to add the ignored file normally.

```cmd
git add -f .env
```

This forces Git to add the ignored file. Avoid this for sensitive files.

Commit the security rule:

```cmd
git add .gitignore
git commit -m "Add security rules to ignore sensitive files"
```

**Important:** `.gitignore` does not remove files that are already tracked by Git.

---

## 2. Secret Scanning with Git Grep

Create a test configuration file:

```python
API_KEY = "FAKE_API_KEY_123456"
DATABASE_PASSWORD = "FAKE_DB_PASSWORD_789"
SECRET_TOKEN = "FAKE_SECRET_TOKEN_ABC"
```

Search for suspicious values:

```cmd
git grep -n -i -E "password|secret|token|api_key"
```

This command searches tracked files for suspicious terms.

It is a basic text search, not a complete secret scanner. It does not validate whether a credential is real or active.

---

## 3. Why Deleting a Secret from a File Is Not Enough

Changing the current file does not remove old versions from Git history.

For example, change the configuration to:

```python
API_KEY = ""
DATABASE_PASSWORD = ""
SECRET_TOKEN = ""
```

Commit the change:

```cmd
git add config.py
git commit -m "Remove test secrets from configuration"
```

Search the current tracked files:

```cmd
git grep -n -i -E "password|secret|token|api_key"
```

Inspect the file's history:

```cmd
git log -p --all -- config.py
```

The previous version can still appear in the commit history.

**Security rule:** If a real credential is exposed, revoke or rotate it immediately. Removing it from Git history alone is not enough.

---

## 4. Install git-filter-repo on Windows

Install the tool using Python:

```cmd
py -m pip install --user git-filter-repo
```

The executable may be installed in:

```text
%APPDATA%\Python\Python313\Scripts
```

If Git cannot find the command, add the actual Scripts directory to the Windows User PATH.

For a temporary CMD session:

```cmd
set "PATH=%PATH%;%APPDATA%\Python\Python313\Scripts"
```

Verify installation:

```cmd
where git-filter-repo
git filter-repo --version
```

If necessary, execute the `.exe` directly using its full path.

---

## 5. Back Up the Repository Before Rewriting History

Before changing Git history, create a mirror backup:

```cmd
git clone --mirror D:\Git-Advanced-Practice\securitu-practice D:\Security-Practice-Backup.git
```

Inspect the backup:

```cmd
dir D:\Security-Practice-Backup.git
```

A mirror backup preserves Git references and history. It may also preserve the exposed secrets, so protect it and delete it securely when it is no longer needed.

---

## 6. Remove a Sensitive File from All Git History

Return to the original repository:

```cmd
cd /d D:\Git-Advanced-Practice\securitu-practice
```

Check the current state:

```cmd
git status
git log --oneline
```

Remove `config.py` from all rewritten history:

```cmd
git filter-repo --path config.py --invert-paths --force
```

This rewrites the repository history and removes the specified file from the rewritten commits.

Commit IDs may change.

---

## 7. Verify the Cleanup

Run:

```cmd
git log --oneline
```

Search all references for the removed file:

```cmd
git log --all -- config.py
```

List tracked files:

```cmd
git ls-files
```

Check repository status:

```cmd
git status
```

Expected results in this practice repository:

- `config.py` no longer appears in the rewritten history.
- `git log --all -- config.py` returns no output.
- `.gitignore` remains tracked.
- The working tree is clean.

---

## 8. Security Lessons Learned

| Technique | Purpose |
|---|---|
| `.gitignore` | Prevent accidental tracking of sensitive files |
| `git check-ignore` | Identify why a file is ignored |
| `git status --ignored` | Display ignored files |
| `git grep` | Search tracked files for suspicious strings |
| `git log -p` | Inspect historical file changes |
| `git clone --mirror` | Back up repository history and references |
| `git-filter-repo` | Rewrite history and remove sensitive files |

## Important Security Principles

1. Never commit passwords, API keys, tokens, or private keys.
2. Use environment variables for application secrets.
3. Use `.gitignore` to prevent accidental file tracking.
4. Rotate or revoke exposed credentials immediately.
5. Back up a repository before rewriting its history.
6. Coordinate history rewrites with collaborators.
7. Remember that old clones and backups may still contain exposed secrets.
8. Use dedicated secret-scanning tools for more comprehensive detection.

---

**Practice Repository:** `D:\Git-Advanced-Practice\securitu-practice`

**Completed Topics:** `.gitignore`, Secret Scanning Basics, Git History Inspection, Repository Backup, and History Cleanup with `git-filter-repo`.