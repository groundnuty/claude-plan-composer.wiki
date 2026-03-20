# Design Lessons

Everything we learned building the multi-agent coordination system, organized by theme.

## Rules vs Hooks vs Env

**The fundamental lesson**: Rules are advisory (~80% adherence). Hooks and env vars are deterministic. If something must happen 100% of the time, don't rely on rules.

| Mechanism | Reliability | Use For |
|---|---|---|
| `.claude/rules/` | ~80% | Workflow preferences, conventions, label protocol |
| SessionStart hooks | 100% | Environment setup, pending issue injection |
| `env` in settings | 100% | Credentials, git identity |
| `claude.sh` env vars | 100% | Bot token at launch |
| Embedded in command blocks | ~95% | Token refresh before gh commands |

### Why Rules Get Ignored

Claude Code's system prompt adds: *"this context may or may not be relevant to your tasks"* after loading CLAUDE.md/rules. The model treats rules as optional context, not mandatory configuration.

More rules = each rule gets less attention (uniform degradation). The code-agent has 5 rules files; the science-agent has 2. The science-agent follows rules more reliably.

### The Command Block Pattern

Instead of:
```
Step 1: refresh token
Step 2: create PR
Step 3: post review comment
```

The agent skips steps 1 and 3. Fix: chain everything:
```bash
export GH_TOKEN=... && gh pr create ... && gh issue edit ... && gh issue comment ...
```

One command block = one unit of execution. Can't skip the middle.

## Turn-Based Workflow

**Problem**: The code-agent treated "create PR, request review, merge" as one continuous task. It merged immediately without waiting for review.

**Solution**: Explicit turn boundaries. The agent's turn ends after creating the PR and posting the review request. Merging is a separate section triggered only by receiving a LGTM comment (which arrives as a new prompt via the router).

The key instruction: *"After running these commands, your turn is complete. Do NOT merge. Do NOT do anything else."*

## Identity and Token Management

**Problem**: `gh` CLI falls back to the user's personal keyring token when `GH_TOKEN` is invalid or expired. The agent then acts as `groundnuty` instead of the bot. No 401 error occurs because the personal token works.

**Solution layers**:
1. `claude.sh` generates fresh bot token at launch (handles session start)
2. Token refresh embedded in command blocks (handles 1-hour expiry)
3. `GIT_AUTHOR_NAME/EMAIL` env vars in settings (handles commit identity)

**Failed approaches**:
- Rules saying "refresh token before every task" — ignored 50% of the time
- `GH_TOKEN=invalid-force-refresh` in launcher — agent unset it and used keyring
- Strong CAPS/CRITICAL language in rules — no measurable improvement

**What worked for science-agent but not code-agent**: Science-agent hit 401 errors naturally (cross-repo access edge cases) which triggered the refresh rule. Code-agent never hit 401 because the personal token had full repo access.

## Routing

### All Discussion in Issues

PR comments get lost after merge. Issue threads are visible on the Projects board and persist. All @mentions, LGTM, change requests, and discussion go in issue comments.

### @mention in Every Comment

The routing Action only fires when `@agent-name[bot]` appears in the text. A comment without an @mention is invisible to other agents. This must be in every comment — not just review requests.

### Deduplicate Events

Creating an issue with `--label code-agent` fires both `opened` and `labeled` events. Filter route-by-label to `labeled` only to prevent duplicate tmux injections.

### Clear tmux Input

`tmux send-keys` appends to whatever text is in the input. Always send `C-c` first to clear.

## Offline Handling

### tmux Session vs Pane

`tmux has-session` can return success even if the pane is gone (stale session). `send-keys` then fails with "can't find pane." Wrap the entire SSH+tmux sequence in an `if` — any failure triggers offline handling.

### SessionStart Hook for Pickup

SessionStart hook stdout is NOT visible to the agent. Use async tmux send-keys from within the hook to inject pending issues as a prompt.

## Git Workflow

### Don't Modify Remote URL

`git remote set-url origin https://x-access-token:TOKEN@github.com/...` persists the token in the remote URL. When it expires, manual pushes break. Use `git -c url.insteadOf` for one-time pushes instead.

### Return to Main After Merge

Agent stays on the feature branch after merge. Rules from `main` aren't loaded until the agent switches back. Always `git checkout main && git pull origin main` after merge.

### Pull Main Before Branching

Rules changes only take effect when the working tree has them. Agent must `git checkout main && git pull` before every new branch.

## Sandbox

### `enableWeakerNetworkIsolation`

Required for Go-based CLI tools (`gh`, `gcloud`, `terraform`) to verify TLS certificates in Claude Code's macOS sandbox. Without it, all HTTPS requests fail with `x509: OSStatus -26276`.

## Scaling

### Adding Agents

Adding a third agent requires: config entry + SSH secret + one `env:` line in YAML + label + GitHub App. No structural changes.

### Parallel Execution

The code-agent supports `TeamCreate` for spawning workers with dedicated git worktrees. Workers handle long-running tasks while the main agent stays responsive.
