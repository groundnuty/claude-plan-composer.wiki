# Agent Router Action

The agent router (`.github/workflows/agent-router.yml`) is a single GitHub Action with 3 jobs that handles all agent coordination.

## Triggers

```yaml
on:
  issues:
    types: [opened, labeled]
  issue_comment:
    types: [created]
  pull_request:
    types: [opened]
  pull_request_review:
    types: [submitted]
  pull_request_review_comment:
    types: [created]
```

## Job 1: route-by-label

**Fires on**: `issues: [labeled]` (filtered to `labeled` only, not `opened`, to prevent duplicate routing)

**Flow**:
1. Load config from `.github/agent-config.json`
2. Check if the label matches an agent name in config
3. Skip if actor is the same agent (self-routing prevention)
4. Connect to Tailscale VPN (ephemeral `tag:ci-runner` node)
5. Set up per-agent SSH key from secrets
6. Clear tmux input (`C-c`) then inject prompt via `tmux send-keys`
7. If unreachable: add `agent-offline` label + comment

**Secret passing**: GitHub Actions can't resolve secrets dynamically. All SSH keys are passed as env vars (`SSH_KEY_CODE_AGENT`, `SSH_KEY_SCIENCE_AGENT`), then the correct one is looked up by name:
```bash
KEY_VAR="SSH_KEY_$(echo "$LABEL" | tr '-' '_' | tr '[:lower:]' '[:upper:]')"
printenv "$KEY_VAR" > ~/.ssh/id_"$LABEL"
```

## Job 2: route-by-mention

**Fires on**: `issue_comment`, `pull_request`, `pull_request_review`, `pull_request_review_comment`

**Flow**:
1. Extract comment body via `env:` variable (never inline `${{ }}` in `run:` blocks -- template injection prevention)
2. For each agent: check if `@<agent-name>[bot]` or `@<app-name>[bot]` appears in the body
3. Skip self-routing (commenter is the mentioned agent)
4. Connect to Tailscale, SSH, inject "You were mentioned in #N" prompt

## Job 3: sync-board

**Fires on**: `issues: [labeled]` with `action == 'labeled'`

**Flow**:
1. Check if label is a status label (in `label_to_status` map)
2. Look up issue on Projects board via `gh project item-list`
3. Update column via `gh project item-edit`

Uses `PROJECT_TOKEN` (classic PAT with `project` scope) and `@me` for the owner (classic PATs require this for user-owned projects).

## Security

- All user-controlled data accessed via `env:` variables, never inline `${{ }}` in `run:` blocks
- Per-agent SSH key files (`~/.ssh/id_<agent>`) -- no overwriting when routing to multiple agents
- `github.actor` checks prevent Action -> Action loops
- Self-mention check prevents agent -> self routing
- SSH: `StrictHostKeyChecking=accept-new` (no ssh-keyscan needed)
- Tailscale: ephemeral node, auto-removed after job

## Adding a New Agent

1. Create a GitHub App
2. Add entry to `.github/agent-config.json`
3. Add `SSH_KEY_<AGENT>` secret
4. Add one `env:` line to the workflow YAML for the SSH key
5. Create the agent label

## Configuration: `.github/agent-config.json`

```json
{
  "project": { ... board IDs ... },
  "agents": {
    "code-agent": {
      "app_name": "cpc-code-agent",
      "host": "100.86.5.117",
      "tmux_session": "code-agent",
      "tmux_bin": "/opt/homebrew/bin/tmux",
      "ssh_user": "orzech",
      "ssh_key_secret": "CODE_AGENT_SSH_KEY"
    }
  },
  "label_to_status": {
    "in-progress": "In Progress",
    "in-review": "In Review",
    "blocked": "Blocked"
  }
}
```

`tmux_bin` is needed because macOS Homebrew tmux is not in SSH login PATH.
