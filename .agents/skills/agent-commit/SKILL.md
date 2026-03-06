---
name: agent-commit
description: A skill to enforce that all git commit messages start with the prefix "agent". Use this skill whenever you need to commit code to the repository or when the user asks you to make a commit.
---

# Agent Commit Skill

When you are committing code to the repository, you must format your commit message such that it starts with the prefix "agent".

## Commit Rules

1. Every commit message MUST start with the exact prefix "agent: " or follow conventional commits like "agent(scope): " or "agent <type>: ".
2. The simplest and preferred format is: `agent: <description of changes>`.
3. If following Conventional Commits, you can format it as: `agent: <type>(<scope>): <description>` (e.g., `agent: feat(auth): implement JWT`).
4. Ensure the rest of the commit message accurately and concisely describes the changes.
5. Use this convention for both single-line commit messages (`-m`) and multi-line commit messages.

## Examples

**Example 1: Basic commit**
Input: We need to commit the updated README file.
Output: `git commit -m "agent: update README with installation instructions"`

**Example 2: Conventional commit style**
Input: Commit the bug fix for the login page.
Output: `git commit -m "agent: fix(login): resolve crash on empty username"`

**Example 3: Multi-line commit**
Input: Commit the new feature with detailed description.
Output:

```
agent: feat(api): add new user endpoints

- Added GET /users
- Added POST /users
- Added unit tests for new endpoints
```
