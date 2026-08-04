# Git Workflow

This guide describes the development workflow used in Project Atlas. It will evolve as the project adopts testing, automated checks, and release processes.

## Mental model

```text
Working directory → Staging area → Local history → GitHub
                    git add        git commit      git push
```

- The **working directory** contains files currently being edited.
- The **staging area** contains changes selected for the next commit.
- A **commit** is a named checkpoint in local repository history.
- A **push** publishes local commits to GitHub.

## Standard workflow

### 1. Start from an up-to-date `main`

```shell
git switch main
git pull --ff-only
```

### 2. Create a focused branch

```shell
git switch -c <type>/<short-description>
```

Example:

```shell
git switch -c docs/add-git-workflow
```

### 3. Inspect and review changes

```shell
git status
git diff
```

### 4. Stage only the intended files

```shell
git add <file>
```

Prefer explicit filenames over `git add .` to avoid staging unrelated changes.

### 5. Review the staged snapshot

```shell
git diff --staged
git status
```

### 6. Create a clear commit

```shell
git commit -m "Add concise description of change"
```

Commit messages should be written in English, use the imperative mood, and describe one coherent change.

### 7. Publish the branch

```shell
git push -u origin <branch-name>
```

### 8. Open a pull request

Explain:

- What changed
- Why it changed
- How it was verified
- Any relevant trade-offs

Review the pull request before merging it into `main`.

## Safety habits

- Run `git status` whenever the repository state is unclear.
- Review both `git diff` and `git diff --staged`.
- Never commit passwords, private keys, tokens, or personal health data.
- Keep commits small and focused.
- Do not use destructive or force commands without understanding their consequences.
- Look up unfamiliar commands rather than guessing.

## Setup commands versus regular commands

Commands such as `git init`, SSH-key generation, and `git remote add` are setup operations. They are not part of everyday development.

The commands used most frequently are:

```shell
git status
git diff
git add <file>
git diff --staged
git commit -m "<message>"
git push
```
