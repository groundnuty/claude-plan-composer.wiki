# Setup Guide

Step-by-step guide to set up the multi-agent coordination system for a new project.

## Prerequisites

- GitHub account with repo admin access
- `gh` CLI authenticated
- `jq` installed
- Tailscale account (for SSH routing from GitHub Actions)
- macOS with Homebrew (for tmux)

## Step 1: Create GitHub Apps

For each agent, go to https://github.com/settings/apps/new:

- **App name**: `<project>-code-agent` (e.g., `cpc-code-agent`)
- **Webhook**: Uncheck "Active" (Actions handles events)
- **Permissions**: Contents R/W, Issues R/W, Pull requests R/W, Actions Read, Statuses Read, Metadata Read
- **Install on**: Your target repository

After creation, note:
- **App ID** (top of General settings)
- **Installation ID** (from URL after installing: `github.com/settings/installations/<id>`)
- **Private key** (generate and download `.pem` file)
- **Bot user ID**: `gh api '/users/<app-name>%5Bbot%5D' --jq '.id'`

## Step 2: Create Labels

```bash
REPO=owner/repo
gh label create "code-agent"     --repo "$REPO" --color "1d76db" --description "Assignment: for code agent"
gh label create "science-agent"  --repo "$REPO" --color "5319e7" --description "Assignment: for science agent"
gh label create "in-progress"    --repo "$REPO" --color "0e8a16" --description "Status: actively working"
gh label create "in-review"      --repo "$REPO" --color "fbca04" --description "Status: PR created"
gh label create "blocked"        --repo "$REPO" --color "b60205" --description "Status: needs help"
gh label create "agent-offline"  --repo "$REPO" --color "e4e669" --description "Status: agent VM unreachable"
```

## Step 3: Create Projects V2 Board

```bash
gh project create --owner <owner> --title "Agent Coordination"
```

Configure status columns: Backlog, In Progress, In Review, Blocked, Done.

Enable workflows:
- Auto-add to project: `is:issue,pr repo:owner/repo`
- Item closed -> Done
- Item reopened -> Backlog
- PR merged -> Done

## Step 4: Set Up Tailscale

1. Create OAuth client at https://login.tailscale.com/admin/settings/oauth
   - Scopes: Devices Write, Auth Keys Write
   - Tag: `tag:ci-runner`
2. Add `tagOwners` to ACL: `"tag:ci-runner": ["autogroup:admin"]`
3. Enable Remote Login (SSH) on agent machines

## Step 5: Add Repo Secrets

```bash
# Tailscale
gh secret set TS_OAUTH_CLIENT_ID --repo owner/repo
gh secret set TS_OAUTH_SECRET --repo owner/repo

# SSH keys (generate with ssh-keygen, add public key to agent machine's authorized_keys)
gh secret set CODE_AGENT_SSH_KEY --repo owner/repo < /path/to/private/key
gh secret set SCIENCE_AGENT_SSH_KEY --repo owner/repo < /path/to/private/key

# Projects token (classic PAT with project, read:org, read:discussion scopes)
gh secret set PROJECT_TOKEN --repo owner/repo
```

## Step 6: Create Agent Config

Create `.github/agent-config.json`:

```json
{
  "project": {
    "id": "<PVT_...>",
    "number": 2,
    "owner": "<owner>",
    "status_field_id": "<PVTSSF_...>",
    "status_options": {
      "Backlog": "<opt_id>",
      "In Progress": "<opt_id>",
      "In Review": "<opt_id>",
      "Blocked": "<opt_id>",
      "Done": "<opt_id>"
    }
  },
  "agents": {
    "code-agent": {
      "app_name": "<project>-code-agent",
      "host": "<tailscale-ip>",
      "tmux_session": "code-agent",
      "tmux_bin": "/opt/homebrew/bin/tmux",
      "ssh_user": "<username>",
      "ssh_key_secret": "CODE_AGENT_SSH_KEY"
    },
    "science-agent": {
      "app_name": "<project>-science-agent",
      "host": "<tailscale-ip>",
      "tmux_session": "science-agent",
      "tmux_bin": "/opt/homebrew/bin/tmux",
      "ssh_user": "<username>",
      "ssh_key_secret": "SCIENCE_AGENT_SSH_KEY"
    }
  },
  "label_to_status": {
    "in-progress": "In Progress",
    "in-review": "In Review",
    "blocked": "Blocked"
  }
}
```

## Step 7: Add Agent Router Workflow

Copy `.github/workflows/agent-router.yml` from this repo. See [[Agent-Router-Action]] for details.

## Step 8: Configure Agent Machines

For each agent, create `.claude/settings.local.json` and `.claude/rules/` files. See [[Configuration-Files]].

Store the GitHub App private key as `.github-app-key.pem` in the working directory (add to `.gitignore`).

Install `gh-token` extension: `gh extension install Link-/gh-token`

## Step 9: Create Launcher Script

Create `claude.sh` in each agent's working directory:

```bash
#!/bin/bash
DIR="$(cd "$(dirname "$0")" && pwd)"
SETTINGS="$DIR/.claude/settings.local.json"
APP_ID=$(jq -r '.env.APP_ID' "$SETTINGS")
INSTALL_ID=$(jq -r '.env.INSTALL_ID' "$SETTINGS")
KEY_PATH=$(jq -r '.env.KEY_PATH' "$SETTINGS")
GH_TOKEN=$(gh token generate --app-id "$APP_ID" --installation-id "$INSTALL_ID" --key "$DIR/$KEY_PATH" | jq -r '.token')
tmux new-session -s <agent-name> -c "$DIR" "GH_TOKEN=$GH_TOKEN claude --permission-mode acceptEdits -c"
```

## Step 10: Test

See [[Home#how-it-works-10-step-workflow]] for the end-to-end test procedure.
