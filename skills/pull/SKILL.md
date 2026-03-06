---
name: pull
description: >
  Smart git pull that fetches, shows incoming changes with context, and pulls.
  Use when the user wants to pull changes, sync with remote, or check what's new
  on the remote branch. Do NOT use when the user wants to push or commit.
---

# Smart Git Pull with Change Context

Fetch remote changes, explain what changed, and pull updates while preserving context.

## Instructions

### Step 1: Fetch Remote Changes
Run `git fetch origin` to get the latest remote state without modifying local files.

### Step 2: Check for Changes
Compare local branch with remote using:
- `git rev-parse HEAD` to get local commit
- `git rev-parse @{u}` to get remote tracking branch commit (handle error if no upstream)
- `git rev-list --count HEAD..@{u}` to count incoming commits

If there are no new commits, inform the user that the local repo is up to date.

### Step 3: Show Incoming Changes (if any)
Display:
1. **Commit summary**: Run `git log --oneline HEAD..@{u}` to show incoming commit messages
2. **Files changed**: Run `git diff --stat HEAD..@{u}` to show which files changed
3. **Detailed diff summary**: For each significantly changed file, briefly explain what changed using `git diff HEAD..@{u} -- <file>`

### Step 4: Pull Changes
Run `git pull origin <current-branch>` to update the local repository.

### Step 5: Provide Context Summary
After pulling, provide a clear summary:
- Number of commits pulled
- Key changes made (new features, bug fixes, refactors)
- Any files that might affect current work
- Suggest reviewing specific files if they contain important architectural changes

## Error Handling
- If there are uncommitted local changes, warn the user and suggest stashing or committing first
- If there are merge conflicts, explain what files conflict and how to resolve
- If no upstream is set, explain how to set it with `git branch --set-upstream-to=origin/<branch>`

## Output Format
Use clear sections with headers for readability:
```
## Remote Status
[status info]

## Incoming Changes (X commits)
[commit list]

## Files Modified
[file diff stats]

## Change Summary
[human-readable summary of what changed and why it matters]

## Recommendations
[any suggested actions or files to review]
```

## Anti-Patterns

- Do not pull without fetching first — always check what's incoming
- Do not pull with uncommitted changes without warning the user
- Do not silently swallow merge conflicts — always explain and offer resolution steps
