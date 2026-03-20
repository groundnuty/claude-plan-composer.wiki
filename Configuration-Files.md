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

## Agent Memory Files (`~/.claude/projects/.../memory/`)

Both agents have evolved persistent memory from user feedback across sessions. Memory is stored globally in `~/.claude/projects/` (not in the repo).

### Code-Agent (17 memory files)

**Workflow feedback (learned behaviors):**
- `feedback_use_makefile.md` — Always use `make -f dev.mk <target>`, never bypass Makefile
- `feedback_feature_branch_eval_gate.md` — Feature branches need eval gate before merge
- `feedback_metamorphic_regression_gate.md` — Measure first, change second
- `feedback_commit_eval_results.md` — Include eval results in commits
- `feedback_pr_workflow.md` — PRs need scientific rationale + eval before/after + proof of improvement
- `feedback_no_untracked_changes.md` — Never leave uncommitted changes
- `feedback_check_issues_proactively.md` — Check for issues after completing work
- `feedback_ask_science_agent_before_executing.md` — Ask science agent when unclear about approach
- `feedback_use_teamcreate_for_issues.md` — Use TeamCreate for issue execution, never block main agent
- `feedback_repo_owner_decisive.md` — Converge issue discussions to decisions
- `feedback_address_all_mentions.md` — Address all @mentions
- `feedback_verify_baseline_in_issues.md` — Verify baseline before claiming improvements

**Project state:**
- `project_feature_workflow.md` — Canonical workflow: baseline -> spec -> science review -> implement -> eval gate -> merge
- `project_team_based_issue_execution.md` — Use TeamCreate for parallel issue execution
- `project_status_20260319.md` — Complete snapshot: features, experiments, findings, git state
- `project_t2_daytrader_findings.md` — DayTrader experiment results
- `reference_github_repo.md` — GitHub remote reference

### Science-Agent (16 memory files)

**Workflow feedback (learned behaviors):**
- `feedback_backlog_no_labels.md` — Backlog issues get no agent labels
- `feedback_dont_close_others_issues.md` — Only close your own issues
- `feedback_execute_review_actions.md` — Execute action items immediately after review
- `feedback_invite_questions_in_issues.md` — Always invite questions when filing issues
- `feedback_code_agent_compacted.md` — Be extra explicit after code-agent context compaction
- `feedback_handle_interrupts.md` — Return to interrupted work
- `feedback_prompt_quality_monitoring.md` — Monitor prompt quality in generated plans
- `feedback_no_crossref_human_eval.md` — Don't cross-reference eval results with anonymized paper
- `feedback_gh_token_cwd.md` — Token refresh uses CWD-relative key path

**Project state:**
- `project_ts_rewrite.md` — TS version is canonical (bash abandoned)
- `project_claude_max_usage_windows.md` — Usage windows, Friday 4PM CET reset
- `project_submission_checklist.md` — Double-blind submission requirements
- `project_filip_eval_results.md` — Filip's DeepFRI evaluation results
- `project_new_findings_index.md` — Index of 24 findings from experiments
- `user_sano_connection.md` — User works at Sano, has domain expert contacts

### How Memory Shapes Agent Behavior

These memories are loaded at the start of every conversation and influence how agents work:

- **Code-agent** learned to always run eval before merging, use TeamCreate for parallel work, never leave dirty state, and ask the science-agent when uncertain about design decisions
- **Science-agent** learned to invite questions in issues, be explicit after compaction events, not close issues filed by others, and monitor prompt quality in generated plans

Memory accumulates through user feedback ("don't do X", "always do Y") — it's the agents' institutional knowledge about how this specific project should be developed.

## `.claude/rules/` Files

See [[Agent-Rules-Reference]] for detailed documentation.
