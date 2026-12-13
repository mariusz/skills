---
name: mariusz-git-worktrees-setup
description: Clone a repository or set up Mariusz's bare Git workspace with sibling worktrees and a root AGENTS.md.
---

Use this layout for Mariusz's clones. Prefer SSH and the repository name unless specified. Start in a new directory. Stop on errors.

```bash
mkdir "$repo" && cd "$repo"
git clone --bare "$url" .bare
printf 'gitdir: ./.bare\n' > .git
git config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
git fetch origin
default_branch=$(git symbolic-ref --short HEAD)
folder=${default_branch//\//-}
git worktree add "$folder" "$default_branch"
git -C "$folder" branch --set-upstream-to="origin/$default_branch"
```

These commands assume a populated remote with a valid default branch. For an empty repository, establish the initial branch in a worktree and defer tracking until the remote branch exists.

Ask which additional branches to check out if unspecified. Follow the same commands as the workspace instructions below. Pass branch names explicitly, flatten slashes in folder names (including a slashed default), and avoid folder collisions.

## Workspace instructions

Write untracked `AGENTS.md` beside `.bare/`. Substitute the actual default branch and list each folder and branch.

````markdown
# Worktree workspace

Shared Git data lives in .bare/ and the root .git file points to it. Leave both untouched. Work on code and commits inside the sibling worktrees.

- <folder>/ — <default-branch> (default)

Manage worktrees from this root to avoid nesting. Run `git fetch origin` before each addition.

- Existing branch — `git worktree add <folder> <branch>`
- If it exists on origin, set tracking with `git -C <folder> branch --set-upstream-to=origin/<branch>`
- New branch — `git worktree add --no-track -b <new-branch> <folder> origin/<default-branch>`
- For branch feature/foo use folder feature-foo.
- List with `git worktree list` and remove with `git worktree remove <folder>`.
````

Verify the bare entry and sibling paths with `git worktree list`, clean status and intended tracking with `git -C <folder> status -sb`, and the root instructions' location. Report the layout.
