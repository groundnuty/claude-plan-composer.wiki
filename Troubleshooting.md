# Troubleshooting

Every bug we encountered during development and testing, with root causes and fixes.

## Authentication

### Agent comments/commits as `groundnuty` instead of bot
**Cause**: `GH_TOKEN` expired (1 hour) and `gh` falls back to personal keyring token.
**Fix**: Token refresh is embedded in Finishing Work and Merging command blocks. Restart agent with `./claude.sh` for a fresh token.

### `401 Bad credentials` on `gh` commands
**Cause**: `GH_TOKEN` is set but expired or invalid.
**Fix**: Agent should follow `gh-token-refresh.md` rule. If it doesn't, restart with `./claude.sh`.

### `git push` fails with `Authentication failed`
**Cause**: Remote URL has an expired bot token embedded (`https://x-access-token:ghs_expired@...`).
**Fix**: `git remote set-url origin https://github.com/owner/repo.git && unset GH_TOKEN && git push`. Rules now use `git -c url.insteadOf` to avoid this.

### Agent unsets GH_TOKEN instead of refreshing
**Cause**: Agent sees invalid token and decides to clear it, falling back to keyring.
**Fix**: Embed token refresh in command blocks rather than relying on rules.

## Sandbox / TLS

### `tls: failed to verify certificate: x509: OSStatus -26276`
**Cause**: Claude Code's macOS sandbox blocks the `trustd` service needed for TLS verification by Go binaries (`gh`, `gcloud`).
**Fix**: Add `"enableWeakerNetworkIsolation": true` to sandbox settings. Requires agent restart.

### `gh token generate` fails with TLS error
**Cause**: Same sandbox TLS issue.
**Fix**: Same — `enableWeakerNetworkIsolation: true`. Science-agent once worked around it by generating JWT tokens via Python with `ssl.CERT_NONE`.

## tmux / Routing

### Agent doesn't receive routed prompt
**Cause**: tmux session exists but pane is gone (crashed/stale session).
**Fix**: Action now wraps entire SSH+tmux sequence in `if` — any failure triggers offline handling.

### Duplicate prompts to agent
**Cause**: Issue created with `--label` fires both `opened` and `labeled` events.
**Fix**: route-by-label job filters to `labeled` event only.

### Garbled tmux input
**Cause**: `tmux send-keys` appends to existing text in the input buffer.
**Fix**: Send `C-c` before each prompt injection to clear the input.

### `tmux: command not found` via SSH
**Cause**: Homebrew tmux (`/opt/homebrew/bin/tmux`) not in SSH login PATH.
**Fix**: Added `tmux_bin` field to agent-config.json. All SSH commands use the full path.

### SessionStart hook output not visible to agent
**Cause**: Claude Code does not inject SessionStart hook stdout into the conversation context.
**Fix**: Async hook detects tmux, generates token, lists issues, then uses `tmux send-keys` to inject as a prompt.

## Workflow

### Agent merges before review
**Cause**: Agent treats PR creation + review + merge as one continuous task.
**Fix**: Separate "Finishing Work" and "Merging" sections. Explicit instruction: "your turn is complete, do NOT merge."

### Agent skips review request comment
**Cause**: Steps were separate (1. create PR, 2. update labels, 3. post comment). Agent did 1-2 and stopped.
**Fix**: Chain all three with `&&` in one command block.

### Agent uses stale rules
**Cause**: Agent branched from old main, rules file on branch doesn't have latest changes.
**Fix**: Rules say `git checkout main && git pull origin main` before every new branch. Also `git checkout main && git pull` after merge.

### @mention in PR body not routed
**Cause**: Action didn't trigger on `pull_request: [opened]`.
**Fix**: Added `pull_request: [opened]` to the Action triggers. But the preferred path is now issue comments for review requests.

## Projects Board

### `unknown owner type` on `gh project item-list`
**Cause**: Classic PAT with `project` scope returns this error when using username as owner.
**Fix**: Use `@me` instead of the username.

### `missing required scopes [read:org read:discussion]`
**Cause**: Classic PAT needs more scopes than just `project`.
**Fix**: Regenerate PAT with `project`, `read:org`, `read:discussion` scopes.

## GitHub Actions

### `not a git repository` in Action
**Cause**: Sparse checkout doesn't create a full git repo context.
**Fix**: Add `--repo` flag to all `gh` commands in the workflow.

### Tailscale `403: calling actor does not have enough permissions`
**Cause**: OAuth client missing Auth Keys Write scope.
**Fix**: Recreate OAuth client with both Devices Write and Auth Keys Write scopes.
