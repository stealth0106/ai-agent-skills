---
name: commit
description: >
  Commit and push changes with intelligent commit messages. Use when the user
  wants to commit their work, push to remote, or asks to save/ship changes.
  Do NOT use when the user only wants to stage files or check status without committing.
---

# Commit and Push Changes

Commit all staged and unstaged changes to git and push to the remote repository.

## Instructions

1. First, run `git status` to see all changes (staged, unstaged, and untracked files)
2. Run `git diff` to review the actual changes being committed
3. Run `git log -3 --oneline` to see recent commit message style
4. Based on the changes, create a clear, concise commit message that:
   - Summarizes the nature of changes (feature, fix, refactor, etc.)
   - Focuses on "why" not just "what"
   - Follows the repository's existing commit style
5. Stage all changes with `git add -A`
6. Commit with the message (use HEREDOC format for multi-line)
7. Push to the remote repository with `git push`
8. Report the commit hash and confirm push succeeded

## Commit Message Format

```
<type>: <short description>

<optional body with more details>
```

Types: feat, fix, refactor, docs, chore, style, test

## Safety Rules

- Never force push
- Never amend commits that have been pushed
- Warn if committing sensitive files (.env, credentials, etc.)
- If there are no changes to commit, inform the user
- Warn if the main branch is not in sync with local, and there are other conflicting changes

## Anti-Patterns

- Do not commit `.env`, credentials, or secret files without explicit user confirmation
- Do not use `git add .` in monorepos — be specific about what to stage
- Do not amend a commit that has already been pushed to a shared branch
- Do not skip reviewing the diff — always inspect changes before committing
