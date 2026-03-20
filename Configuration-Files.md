# Configuration Files

Complete reference of all configuration files for both agents.

## `claude.sh` (Launcher)

Identical structure for both agents — reads settings, generates token, launches tmux:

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

**Why token in launcher**: Rules telling the agent to refresh tokens were ignored ~50% of the time. Generating at launch ensures bot identity from the start. Token lasts 1 hour; embedded refresh in command blocks handles expiry.

## `.claude/settings.local.json`

### Code-Agent

```json
{
  "env": {
    "APP_ID": "3102516",
    "INSTALL_ID": "116694960",
    "KEY_PATH": ".github-app-key.pem",
    "GIT_AUTHOR_NAME": "cpc-code-agent[bot]",
    "GIT_AUTHOR_EMAIL": "268495866+cpc-code-agent[bot]@users.noreply.github.com",
    "GIT_COMMITTER_NAME": "cpc-code-agent[bot]",
    "GIT_COMMITTER_EMAIL": "268495866+cpc-code-agent[bot]@users.noreply.github.com"
  },
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "if [ -n \"$TMUX\" ]; then TOKEN=$(gh token generate --app-id $APP_ID --installation-id $INSTALL_ID --key $KEY_PATH 2>/dev/null | jq -r '.token'); ISSUES=$(GH_TOKEN=$TOKEN gh issue list --repo groundnuty/claude-plan-composer --label code-agent --state open --json number,title --jq '[.[0:5] | .[] | \"#\\(.number): \\(.title)\"] | join(\"; \")' 2>/dev/null); if [ -n \"$ISSUES\" ]; then sleep 3 && /opt/homebrew/bin/tmux send-keys \"Pick up pending issues: $ISSUES\" Enter & fi; fi",
        "async": true
      }]
    }]
  },
  "sandbox": {
    "enableWeakerNetworkIsolation": true,
    "enabled": false
  }
}
```

### Science-Agent

Same structure but with science-agent credentials, `--label science-agent` in the hook, and broader permissions (sandbox disabled, all domains allowed).

## Key Design Decisions

### `env` field
- `GIT_AUTHOR_NAME/EMAIL` and `GIT_COMMITTER_NAME/EMAIL` set via env vars, not `git config` — env vars don't persist after the tmux session ends, keeping your global git config clean.
- `APP_ID`, `INSTALL_ID`, `KEY_PATH` are used by the token refresh rule and the SessionStart hook.

### SessionStart Hook
- **Problem**: SessionStart hook stdout is not visible to the agent (Claude Code limitation).
- **Solution**: Hook detects tmux (`$TMUX`), generates a fresh bot token, lists pending issues, then uses `tmux send-keys` to inject them as a prompt.
- **Async**: Runs in background so it doesn't block Claude startup.
- **Semicolons**: Multiple issues joined with `;` to avoid multiline tmux injection (each newline = separate Enter).

### Sandbox
- `enableWeakerNetworkIsolation: true` is required for `gh` CLI (Go binary) to verify TLS certificates inside Claude Code's macOS sandbox. Without it, all `gh` commands fail with `x509: OSStatus -26276`.

### `.github-app-key.pem`
Stored in each agent's working directory, added to `.gitignore`. Not in `~/.config/` — keeps the key close to where it's used.

## `.claude/settings.json` (Code-Agent Project Settings)

The code-agent's CPC repo has project-level settings with:
- Extended thinking enabled
- ESLint + tsc hooks on PostToolUse (Edit/Write/MultiEdit)
- Stop hook: `make -f dev.mk check` (must pass)
- SessionStart compact reminder for project conventions
- Plugin configuration (superpowers, commit-commands, etc.)

## `CLAUDE.md` / `AGENTS.md`

### Code-Agent: `AGENTS.md`

The CPC repo uses `AGENTS.md` as its CLAUDE.md. Contains:
- Project purpose (TypeScript SDK for Best-of-N plan generation)
- 4-phase pipeline architecture (Generate -> Evaluate -> Merge -> Verify)
- Source tree layout, development workflow (Makefile-first via `dev.mk`)
- Key conventions (ESM-only, Zod v4, immutable interfaces, `import type`)
- Hook descriptions (PostToolUse linting, Stop CI gate, compact reminders)

### Science-Agent: `CLAUDE.md`

The paper repo's CLAUDE.md (~184 lines) is a rich project state document:
- Current phase: ASE 2026 Research Track paper writing
- Paper status, session history, key file locations
- 5 key competitors to cite and differentiate
- Research documents index (50+ files across publication strategy, literature, experiments, evaluation)
- 24 new findings from evaluation sessions
- Human eval results from domain experts

This gives the science-agent full research context when filing issues and reviewing PRs.

### Code-Agent Memory: `feedback_use_makefile.md`

Always use `make -f dev.mk <target>`. Never bypass the Makefile with direct `devbox run` commands.

## `.claude/rules/` Files

See [[Agent-Rules-Reference]] for detailed documentation.
