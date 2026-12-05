# Git Grep – Search Text in Git Repositories

## 1. Introduction

`git grep` is a powerful Git command used to search for text, words, and patterns inside tracked files in a Git repository.

It is especially useful in large projects when searching for variables, functions, configuration values, and specific code patterns.

## 2. Basic Syntax

```bash
git grep "PATTERN"
```

Example:

```bash
git grep "DEBUG"
```

Searches for the word `DEBUG` in tracked files.

## 3. Important Options

| Option | Description |
|---|---|
| `-i` | Ignore uppercase and lowercase differences |
| `-n` | Show line numbers |
| `-C` | Show context before and after matching lines |
| `-A` | Show lines after a match |
| `-B` | Show lines before a match |
| `-e` | Search for multiple patterns |
| `-E` | Use extended regular expressions |
| `-w` | Match whole words |
| `-l` | Show only filenames containing matches |
| `-L` | Show filenames without matches |

## 4. Practical Examples

### Case-insensitive Search

```bash
git grep -i "debug"
```

Finds `DEBUG`, `Debug`, and `debug`.

### Show Line Numbers

```bash
git grep -n "DEBUG"
```

Displays matching lines with their line numbers.

### Show Context

```bash
git grep -n -C 1 "DEBUG"
```

Shows one line before and after each match.

```bash
git grep -n -A 2 "DEBUG"
git grep -n -B 2 "DEBUG"
```

### Search in a Specific File

```bash
git grep "DATABASE" -- app.py
```

Searches only inside `app.py`.

### Search Multiple Patterns

```bash
git grep -n -e "DEBUG" -e "DATABASE"
```

Finds lines containing either pattern.

### Extended Regular Expressions

```bash
git grep -n -E "= (True|False)"
```

Finds assignments with either `True` or `False`.

### Whole Word Search

```bash
git grep -n -w "APP"
```

Searches for the whole word `APP`.

### Show Matching Filenames

```bash
git grep -l "DATABASE"
```

Displays only filenames containing `DATABASE`.

### Show Files Without Matches

```bash
git grep -L "DATABASE"
```

Displays filenames without a matching occurrence.

## 5. Important Notes

- By default, `git grep` searches tracked files.
- Newly created untracked files are not included by default.
- Use `git add` to stage new files so they become tracked.
- The `--` separator distinguishes search options from file paths.
- Git grep is useful for searching source code without opening files individually.

## 6. Practical Project

Created a practice repository named `Grep-Practice`.

Files used:

- `app.py`
- `config.py`
- `README.md`

Practiced searching for:

- `DEBUG`
- `DATABASE`
- `True` and `False`
- Case-insensitive patterns
- Multiple patterns
- Regular expressions
- Matching filenames and line numbers

## 7. Summary

`git grep` is an essential command for developers working with Git repositories. It provides fast and flexible text searching directly from the command line.

Mastering its options makes code investigation, debugging, and configuration analysis much easier.