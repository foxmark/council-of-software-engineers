---
name: git-init
description: Initializes a git repository and pushes an initial commit to a remote GitHub repo. Use whenever the user provides a GitHub repo URL and wants to set up git for the first time, or says things like "init git", "initialize repo", "set up git remote", "push to new repo", "connect to github", "link to remote". Even if the user just pastes a GitHub URL or says "push this to github", invoke this skill.
---

# Git Init

Initialize a local git repository and connect it to an existing remote GitHub repository.

## Usage

The user should provide the remote repository URL, e.g.:
- `git@github.com:username/repo.git`
- `https://github.com/username/repo.git`

## Steps

### 1. Check if git is already initialized

```bash
git rev-parse --is-inside-work-tree 2>/dev/null
```

If this returns `true`, git is already initialized — skip step 2 and go straight to step 3.

If the command fails or returns nothing, git is not initialized — proceed with step 2.

### 2. Initialize and make the first commit

First, ensure a `.gitignore` exists:

```bash
[ -f .gitignore ] || echo '.vscode' > .gitignore
```

Then initialize and stage everything:

```bash
git init
git add .
git commit -m "first commit"
git branch -M master
```

### 3. Add the remote and push

Replace `<REPO_URL>` with the URL provided by the user:

```bash
git remote add origin <REPO_URL>
git push -u origin master
```

If a remote named `origin` already exists, check whether it points to the right URL:

```bash
git remote get-url origin
```

- If it matches the provided URL, skip `git remote add` and just push.
- If it differs, warn the user before changing it.

## What to report when done

Tell the user:
- Whether git was already initialized or freshly initialized
- The remote URL that was connected
- The branch and tracking info (`-u origin master`)
- Any errors (e.g., push rejected, SSH key issues)

## Common issues

| Problem | What to do |
|---------|------------|
| Remote already exists with different URL | Show both URLs, ask for confirmation before overwriting |
| Push rejected (non-fast-forward) | Don't force-push; tell the user and ask how to proceed |
| SSH auth failure | Suggest checking `ssh -T git@github.com` |
