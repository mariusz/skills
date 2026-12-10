---
name: mariusz-git-worktrees-setup
description: Mariusz's preferred bare-repo + git worktrees setup workflow for cloning any repository. Use when the user asks to clone a repo, set up a new repository locally, initialize a workspace with worktrees, set up bare clone, or mentions "worktree setup", "clone with worktrees", or wants the standard repo layout for a new project.
---

# Mariusz Git Worktrees Setup

Use this workflow instead of a plain `git clone` whenever you clone a repository for Mariusz, so every project gets the same layout.

## Quick start

Given a repo URL `git@github.com:user/repo.git` and a target folder name `repo`:

```bash
# Create and enter the workspace folder
mkdir repo && cd repo

# 1. Clone the repo into a hidden .bare folder
git clone --bare git@github.com:user/repo.git .bare

# 2. Tell the root folder where the Git history is hidden
echo "gitdir: ./.bare" > .git

# 3. Fix the fetch configuration to see all remote branches
git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"

# 4. Fetch all remote branches
git fetch origin

# 5. Create the main worktree (use the repo's actual default branch: main, master, develop, etc.)
git worktree add main

# 6. Optionally create additional worktrees for branches you'll work on
git worktree add <branch-name>

# 7. Drop an AGENTS.md at the repo root explaining the layout (see template below)
```

## AGENTS.md (always create at repo root)

After step 6, write `AGENTS.md` in the workspace root (next to `.bare` and the worktrees, **not** inside any worktree). This tells future agents that the directory is a worktree workspace and not a normal git checkout, so they don't get confused by the `.git` pointer file or commit into the wrong place.

Template:

````markdown
# Worktree Workspace

This directory is a **bare-repo + git worktrees** setup, not a normal `git clone`.

## Layout

```
./
├── .bare/                  # Bare repo — all Git internals live here. Do not modify directly.
├── .git                    # Plain text file: "gitdir: ./.bare". Tells Git where the bare repo is.
├── main/                   # Worktree for the default branch
└── <branch>/               # One folder per active worktree
```

## Rules for agents

- **Work happens inside a worktree folder** (e.g. `main/`, `feature-x/`), never in the workspace root.
- **`cd` into a worktree before running git commands** — `git status`, commits, branches all operate on that worktree.
- **Never edit `.bare/` or the `.git` pointer file.**
- **Never `rm -rf .bare/` or `.git`** — that destroys the entire workspace.
- **Adding a worktree:** from any worktree or the root, run `git worktree add <branch>`. New folder appears at the workspace root.
- **Removing a worktree:** `git worktree remove <branch>` (run from another worktree, not the one being removed).
- **Listing worktrees:** `git worktree list`.

## Why this layout

- One clone, many simultaneous branches checked out — no `git stash` / branch-swap dance.
- `.bare/` shares objects across all worktrees, so disk usage stays small.
- The workspace root acts as a hub; each subfolder is a fully working tree on its own branch.
````

## Workflow checklist

When the user asks to clone or set up a repo:

1. Take the repo URL from the request (SSH preferred: `git@github.com:...`).
2. Use the repo name as the folder name unless the user gave one.
3. Find the default branch with `git ls-remote --symref <url> HEAD` unless the user named it.
4. Run steps 1–5 above.
5. Ask which additional branches (if any) need worktrees and add them with `git worktree add <branch>`.
6. Write `AGENTS.md` at the workspace root (step 7 in Quick start). Use the template above; substitute the actual branch names you created.
7. Report final layout to the user.

## Resulting layout

```
repo/
├── .bare/          # Bare repo — Git internals live here
├── .git            # Plain text file: "gitdir: ./.bare"
├── main/           # Worktree for main branch
└── <branch>/       # Additional worktrees as needed
```

## Common operations after setup

```bash
# Add a worktree for an existing remote branch
git worktree add <branch-name>

# Add a worktree for a new branch off main
git worktree add -b feature/x feature-x main

# List worktrees
git worktree list

# Remove a worktree
git worktree remove <branch-name>

# Update all branches (run from any worktree)
git fetch origin
```

## Troubleshooting

- **`fatal: '<branch>' is not a commit`** → run `git fetch origin` (step 4 was skipped).
- **Remote branches missing** → re-run step 3, then `git fetch origin`.
- **`.git` not recognized** → must be a plain file containing exactly `gitdir: ./.bare`, no trailing content.
