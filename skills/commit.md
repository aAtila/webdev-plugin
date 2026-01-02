---
name: commit
description: Use when creating git commits - generates structured commit messages with conventional commits format, explains context, and stages files
---

# Commit

## Overview

Generate structured, informative commit messages following conventional commits. After generating, copy to clipboard and stage files.

## When to Use

- Creating a commit for completed work
- User asks to commit changes
- After finishing a feature, fix, or refactor

## Commit Format

```
<type>(<scope>): <short description>

- <technical change 1>
- <technical change 2>
- <technical change 3>
- <main issue/feature being addressed>
- <additional components/areas affected>

<Paragraph explaining the context, problem, and solution>

Modified files:
- <file path> (new/modified/deleted)
```

## Guidelines

### Types (conventional commits)

| Type | Use For |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructure (no behavior change) |
| `docs` | Documentation only |
| `style` | Formatting, whitespace (no code change) |
| `test` | Adding or updating tests |
| `chore` | Build, tooling, dependencies |

### Writing the message

- **Scope**: Keep concise (mobile, auth, api, ui, etc.)
- **Short description**: Imperative mood, lowercase, no period
- **Bullet points**: Key technical changes
- **Context paragraph**: Explain WHY the change was needed and HOW it solves the problem
- **Modified files**: List all with status (new/modified/deleted)

Focus on user impact and technical implementation. Keep it scannable but informative.

## Workflow

1. Run `git status` and `git diff` to understand changes
2. Analyze what changed and why
3. Generate commit message following the format
4. Copy message to clipboard using `pbcopy`
5. Stage the files listed in "Modified files"

## Code Comments (if adding any)

When adding comments during the commit, focus on WHY not WHAT:

**Good comments explain:**
- Complex logic or algorithms
- Non-obvious design decisions
- Business rules or constraints
- Purpose of functions/classes
- Edge cases being handled

**Never add comments about:**
- What changed (that's what git history is for)
- Edit history or dates
- Obvious code behavior

Comments should help someone understand the code 6 months later, not track edit history.
