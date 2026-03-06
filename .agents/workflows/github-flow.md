---
description: A workflow to branch, pull, commit, push, and create a Pull Request using GitHub MCP.
---

# GitHub Flow Workflow

This workflow manages the end-to-end Git process from checking out code to creating a pull request via GitHub MCP.

## Inputs

To run this workflow effectively, ask the user for (or determine from context) the following inputs:

- `checkout_from`: The base branch to checkout from and pull latest code (e.g., `main`, `master`, or `develop`).
- `branch`: The new or existing working branch name for the current feature or fix.
- `push_to`: The remote branch to push to (typically the same as `branch`).
- `pr_title`: The title for the Pull Request.
- `pr_body`: The description/body for the Pull Request.
- `commit_message`: A summary of the changes for the commit message.

## Steps

1. **Update and Checkout Base Branch**
   Fetch the latest changes from the remote repository, checkout the base branch, and pull any new commits.

```bash
git fetch origin
git checkout <checkout_from>
git pull origin <checkout_from>
```

2. **Create/Checkout Working Branch**
   Switch to the working branch (create it if it doesn't already exist).

```bash
git checkout -b <branch> || git checkout <branch>
```

3. **Make and Commit Changes**
   _(If the user has code changes to make, do them here before committing.)_
   Stage all changes and commit. Remember to adhere to the repository's commit rules (e.g., if the `agent-commit` skill is active, prefix the commit message with "agent: ").

```bash
git add .
git commit -m "agent: <commit_message>"
```

4. **Push to Remote**
   Push the working branch to the specified remote branch.

```bash
git push -u origin <push_to>
```

5. **Create Pull Request**
   Using the integrated GitHub MCP server, initiate a request to create a Pull Request.
   Execute the appropriate MCP tool call to submit the pull request mapping:

- `head` -> `<push_to>`
- `base` -> `<checkout_from>`
- `title` -> `<pr_title>`
- `body` -> `<pr_body>`

6. **Merge Pull Request (Optional)**
   If the user also requested to merge the PR, you can use the GitHub MCP merge tool along with the Pull Request number retrieved in Step 5.
