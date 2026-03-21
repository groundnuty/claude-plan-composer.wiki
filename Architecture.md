# Architecture

## System Overview

```
+---------------------------------------------------------------+
|                          GitHub                                |
|                                                                |
|  Projects V2 Board (human view)                                |
|  | Backlog | In Progress | In Review | Done |                  |
|                                                                |
|  agent-router.yml Action (3 jobs):                             |
|    1. route-by-label    -- issues:[labeled] -> SSH agent VM    |
|    2. route-by-mention  -- comments/reviews -> SSH mentioned   |
|    3. sync-board        -- status label -> Projects column     |
|                                                                |
|  GitHub Apps: cpc-code-agent[bot], cpc-science-agent[bot]      |
|                                                                |
+----------+------------------------+---------------------------+
           |                        |
    Tailscale VPN + SSH      Tailscale VPN + SSH
    + tmux send-keys         + tmux send-keys
           |                        |
    +------v------+          +------v------+
    |   VM / Mac  |          |   VM / Mac  |
    |             |          |             |
    | code-agent  |          | science-    |
    | [bot]       |          | agent[bot]  |
    | Claude Code |          | Claude Code |
    | in tmux     |          | in tmux     |
    +-------------+          +-------------+
```

## Components

### 1. GitHub Apps (Identity)

Each agent is a separate GitHub App with its own `[bot]` identity:

| Field | cpc-code-agent | cpc-science-agent |
|---|---|---|
| App ID | 3102516 | 3102532 |
| Installation ID | 116694960 | 116695024 |
| Bot User ID | 268495866 | 268496271 |
| Permissions | Contents R/W, Issues R/W, PRs R/W, Actions Read, Statuses Read | Same |

Commits by each app are auto-signed (Verified badge). Bot identity is established via `GH_TOKEN` from `gh token generate`.

### 2. Agent Router Action (Coordination)

Single GitHub Action (`.github/workflows/agent-router.yml`) with 3 jobs:

- **route-by-label**: Issue gets `code-agent` label -> SSH to agent VM -> tmux inject prompt
- **route-by-mention**: Comment with `@cpc-science-agent[bot]` -> SSH to mentioned agent
- **sync-board**: Status label (`in-progress`, `in-review`, `blocked`) -> update Projects V2 column

Networking: GitHub Actions runner joins the Tailscale VPN as an ephemeral `tag:ci-runner` node to reach agent machines.

**Why `tmux send-keys`?** Claude Code has no built-in mechanism to send a prompt to a running session from outside. There is no `claude inject` command — it's the [#1 requested feature](https://github.com/anthropics/claude-code/issues/24947) (issue #24947, labeled `high-priority`, `area:core`, open since Feb 2026). The alternatives we evaluated:

| Approach | Why it doesn't work |
|---|---|
| `--resume` flag | Starts a new process, doesn't inject into running one |
| `-p` flag | One-shot headless mode, creates new process |
| Hooks | Reactive to internal events only, cannot initiate new turns |
| Agent Teams `SendMessage` | Intra-team only, not cross-session or cross-machine |
| File watching | Claude Code has no file-watcher trigger |

`tmux send-keys` via SSH is the widely-used workaround — it types text into the Claude Code input as if the user typed it. When `claude inject` ships, it will replace this hack.

### 3. Agent Config (`.github/agent-config.json`)

Registry of agents, their VM addresses, tmux sessions, and Projects board mappings. Adding a new agent = one entry here + SSH secret + label.

### 4. Agent Rules (`.claude/rules/`)

Markdown files auto-loaded by Claude Code every session:
- `agent-identity.md` — who the agent is, workflow steps, label convention
- `gh-token-refresh.md` — token refresh on 401 errors

### 5. SessionStart Hook

Async hook that generates a bot token, checks for pending issues, and injects them into the tmux session via `send-keys`. This is how agents pick up work after being offline.

### 6. `claude.sh` (Launcher)

Reads credentials from `settings.local.json`, generates a fresh bot token, starts Claude Code in a named tmux session. Single entry point for launching agents.

### 7. Projects V2 Board

Human-facing view of all work. Auto-populated via "Auto-add" rules. Agents interact via labels only — never with the Projects API directly.

## Data Flow: Issue to Merge

```
Science-agent          GitHub               Code-agent
    |                    |                      |
    |-- gh issue create ->|                     |
    |   (label:code-agent)|                     |
    |                    |                      |
    |                    |-- Action fires ------>|
    |                    |   SSH + tmux inject   |
    |                    |                      |
    |                    |<-- gh pr create ------|
    |                    |<-- gh issue comment --|
    |                    |   (@science-agent)    |
    |                    |                      |
    |<-- Action fires ---|                      |
    |   SSH + tmux inject|                      |
    |                    |                      |
    |-- gh issue comment->|                     |
    |   (LGTM @code-agent)|                    |
    |                    |                      |
    |                    |-- Action fires ------>|
    |                    |                      |
    |                    |<-- gh pr merge -------|
    |                    |   issue auto-closes   |
    |                    |   board -> Done       |
```

## Labels

| Label | Color | Purpose |
|---|---|---|
| `code-agent` | #1d76db | Assignment: for code agent |
| `science-agent` | #5319e7 | Assignment: for science agent |
| `in-progress` | #0e8a16 | Status: actively working |
| `in-review` | #fbca04 | Status: PR created |
| `blocked` | #b60205 | Status: needs help |
| `agent-offline` | #e4e669 | Status: agent VM unreachable |
