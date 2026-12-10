---
name: mariusz-git-worktrees-setup
description: Clone or initialize a Git repository using Mariusz's bare-repo + git worktrees layout and generate a workspace-root AGENTS.md. Use when asked to clone a repo, set up a local repository workspace, or initialize a project with git worktrees.
---

# Mariusz Git Worktrees Setup

Use this bare-repo + worktrees layout instead of a plain `git clone` whenever cloning a repository for Mariusz, so every project gets the same layout.

## Setup procedure

1. Take the repo URL from the request (SSH preferred: `git@github.com:...`) and use the repo name as the folder name unless the user gave one.
2. Create the workspace, bare clone, pointer file, and fetch refspec:

```bash
mkdir <repo> && cd <repo>

# 1. Bare clone into hidden .bare/
git clone --bare <repo-url> .bare

# 2. Point the workspace root at .bare/
echo "gitdir: ./.bare" > .git

# 3. Map remote branches into origin/* and fetch
git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
git fetch origin
```

3. Detect the default branch (`main`, `master`, etc.) and create its worktree with upstream tracking so `git pull` and `git status` work immediately:

```bash
default_branch=$(git symbolic-ref --short HEAD)
git worktree add "$default_branch" "$default_branch"
git -C "$default_branch" branch --set-upstream-to="origin/$default_branch" "$default_branch"
```

4. Ask which additional branches (if any) need worktrees and add them from the workspace root. Always run `git fetch origin` first so every new branch starts from the latest `origin/<default-branch>` (never a stale local branch). Pass both an explicit folder name and branch name so slashed branches (`feature/foo`) check out the right branch instead of creating a new branch named `foo`:

```bash
# Refresh remote refs first
git fetch origin

# Existing remote/local branch (flatten slashes in the folder name)
git worktree add <folder> <branch-name>
git -C <folder> branch --set-upstream-to="origin/<branch-name>" "<branch-name>"

# New branch off latest origin/<default-branch> (--no-track prevents pushing to origin/<default>)
git worktree add --no-track -b <new-branch> <folder> "origin/$default_branch"
```

5. Write `AGENTS.md` at the **workspace root** (next to `.bare/` and the worktree folders, outside every worktree) using the template below, substituting the actual default branch and worktrees created.

## AGENTS.md template

````markdown
# Worktree Workspace

This directory is a **bare-repo + git worktrees** setup, not a normal `git clone`.

## Layout

```
./
├── .bare/                  # Bare repo — Git internals live here; do not edit directly
├── .git                    # Plain file containing "gitdir: ./.bare"
├── AGENTS.md               # Workspace instructions (lives at root, untracked)
├── <default-branch>/       # Default branch worktree
└── <folder>/               # One sibling folder per active worktree
```

## Rules for agents

- **Do all code and git work inside a worktree folder** (e.g. `<default-branch>/`, `feature-x/`), not in the workspace root.
- **Keep `.bare/` and `.git` untouched** — deleting or modifying them destroys every worktree.
- **Always fetch latest `origin/<default-branch>` before creating a branch or worktree** (`git fetch origin`, then branch from `origin/<default-branch>` rather than a potentially stale local branch).
- **Add a worktree from the workspace root** (or prefix the folder path with `../` when running from inside a worktree, otherwise Git nests the new folder inside the current worktree):
  - Existing branch: `git fetch origin && git worktree add <folder> <branch>` then `git -C <folder> branch --set-upstream-to=origin/<branch> <branch>`
  - New branch: `git fetch origin && git worktree add --no-track -b <new-branch> <folder> origin/<default-branch>`
- **Remove a worktree** from the workspace root (or another worktree): `git worktree remove <folder>`.
- **List worktrees:** `git worktree list`.
- **Fetch updates** from any worktree or the root: `git fetch origin`.

## Why this layout

- Multiple branches checked out simultaneously with zero stashing or branch switching.
- `.bare/` shares Git objects across all worktrees, keeping disk usage small.
````

## Verification

Before reporting back, verify from the workspace root:

1. `git worktree list` shows `.bare` as `(bare)` plus each created worktree as a direct sibling under `<repo>/`.
2. `git -C "$default_branch" status -sb` shows `## <default-branch>...origin/<default-branch>` (tracking configured) and clean status.
3. `AGENTS.md` exists at `<repo>/AGENTS.md` and not inside any worktree.

Report the final directory layout and created worktrees to the user.

## Troubleshooting

- **`There is no tracking information for the current branch`** → run `git branch --set-upstream-to=origin/<branch> <branch>` inside the worktree.
- **Slashed branch created a wrong branch name (e.g. `foo` instead of `feature/foo`)** → remove the worktree and re-add with the two-argument form `git worktree add feature-foo feature/foo`.
- **`fatal: '<branch>' is not a commit`** → confirm step 2 (`remote.origin.fetch`) and run `git fetch origin`.
- **`.git` not recognized** → `.git` at the workspace root must be a plain file containing only `gitdir: ./.bare`.
