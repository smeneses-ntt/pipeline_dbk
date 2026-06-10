---
name: "sd3-engineer-taskstoissues"
description: "Convert existing tasks into actionable, dependency-ordered GitLab issues for the feature based on available design artifacts."
compatibility: "Requires sd3core project structure with .sd3/ directory"
metadata:
  author: "github-sd3core"
  source: "templates/commands/engineer.taskstoissues.md"
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Constitution Awareness

Before producing any artefact, **read `.sd3/memory/constitution.md`
if it exists** and honour every active project principle in the
output. In particular, any locale preset (e.g. `sd3-i18n-es`) MUST be
respected: every prose section, heading, label, human-readable comment
and message you emit must be in the declared language — for **every**
artefact this command produces, not only those listed by name in the
constitution.

## Pre-Execution Checks

**Check for extension hooks (before tasks-to-issues conversion)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_taskstoissues` key
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    Wait for the result of the hook command before proceeding to the Outline.
    ```
- If no hooks are registered or `.sd3/extensions.yml` does not exist, skip silently. Do **not** mention `.sd3/extensions.yml`, the hooks check, or the absence of hooks anywhere in your output to the user

## Outline

1. Run `.sd3/scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks` from repo root and parse FEATURE_DIR and AVAILABLE_DOCS list. All paths must be absolute. For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").
1. From the executed script, extract the path to **tasks**.
1. Get the Git remote and determine the GitLab project path by running:

```bash
git config --get remote.origin.url
```

Parse the remote URL to extract the GitLab namespace and project name. Supported formats:
- HTTPS: `https://umane.emeal.nttdata.com/git/<namespace>/<project>.git` → namespace/project
- SSH: `git@git-ssh.emeal.nttdata.com:<namespace>/<project>.git` → namespace/project
- SSH URL: `ssh://git@git-ssh.emeal.nttdata.com:766/<namespace>/<project>.git` → namespace/project

> [!CAUTION]
> ONLY PROCEED TO NEXT STEPS IF THE REMOTE IS A GITLAB URL (contains `emeal.nttdata.com` or is recognized as this GitLab instance)

1. For each task in the task list, create a GitLab issue using the REST API:

```bash
# Requires GITLAB_TOKEN environment variable with api scope
# GITLAB_URL: https://umane.emeal.nttdata.com/git
# PROJECT_PATH: URL-encoded namespace/project (e.g. "dna%2Fmy-project")

curl --silent --fail \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --header "Content-Type: application/json" \
  --data "{\"title\": \"<task title>\", \"description\": \"<task description>\"}" \
  "https://umane.emeal.nttdata.com/git/api/v4/projects/<PROJECT_PATH>/issues"
```

If `GITLAB_TOKEN` is not set, warn the user and stop:
```
[SD3] Error: GITLAB_TOKEN environment variable is not set.
Set it with: export GITLAB_TOKEN=<your-personal-access-token>
Required scope: api
```

Each issue should include:
- **Title**: the task title from tasks.md
- **Description**: task description, acceptance criteria, and a reference back to the spec (`spec.md`) and plan (`plan.md`) artifacts
- **Labels**: `sd3` (create if not exists) plus any relevant labels derived from the task category

> [!CAUTION]
> UNDER NO CIRCUMSTANCES EVER CREATE ISSUES IN REPOSITORIES THAT DO NOT MATCH THE REMOTE URL

## Post-Execution Checks

**Check for extension hooks (after tasks-to-issues conversion)**:
Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.after_taskstoissues` key
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
- If no hooks are registered or `.sd3/extensions.yml` does not exist, skip silently. Do **not** mention `.sd3/extensions.yml`, the hooks check, or the absence of hooks anywhere in your output to the user
