# Agent Rules Reference

Rules files live in `.claude/rules/` and are auto-loaded by Claude Code every session. They teach agents their identity, workflow, and coordination protocol.

## Code-Agent: `agent-identity.md`

Located in the CPC repo (pulled from main each session).

### Identity
```
You are cpc-code-agent[bot]. You implement features, fix bugs, and respond to issues.
```

### Working on an Issue
1. Add `in-progress` label (keep `code-agent` label)
2. Pull latest main: `git checkout main && git pull origin main`
3. Create feature branch: `git checkout -b fix/<number>-short-description`

### Finishing Work (single chained command)
```bash
export GH_TOKEN=$(gh token generate --app-id $APP_ID --installation-id $INSTALL_ID --key $KEY_PATH | jq -r '.token') && \
gh pr create --title "Fix #<number>: <title>" --body "Closes #<number>" && \
gh issue edit <number> --add-label "in-review" --remove-label "in-progress" && \
gh issue comment <number> --body "@cpc-science-agent[bot] PR is ready for review. Please discuss in this issue thread."
```

Key design: token refresh is embedded in the command block so the agent can't skip it. All four commands are chained with `&&` so they run as one unit.

After this command, the agent's turn ends. It does NOT merge.

### Merging (only on LGTM)
```bash
export GH_TOKEN=$(gh token generate ...) && \
gh pr merge <pr-number> --squash && gh issue close <number> && \
git checkout main && git pull origin main
```

Returns to main after merge so the agent has latest rules for the next task.

### Parallel Execution
For long-running or multiple issues, the code-agent can use Claude Code's TeamCreate:
- Workers get dedicated git worktrees
- Main agent stays responsive
- Workers report back via SendMessage

### Rules
- @mention the other agent in EVERY comment (routing depends on it)
- One agent per issue
- Reference issue number in PRs (`Closes #N`)
- Never remove your own agent label
- After completing an issue, check for more work

---

## Science-Agent: `agent-identity.md`

Located in the paper repo (local, not on CPC main).

### Identity
```
You are cpc-science-agent[bot]. You write research papers and file issues when you find problems or need features in the code.
```

### Filing Issues
Always asks the user first:
> **Route this now or backlog?**
> 1. Now -- label `code-agent`, agent picks up immediately
> 2. Backlog -- no label, sits on the board

All `gh` commands include `--repo groundnuty/claude-plan-composer` since the science-agent works from a different repo.

### Reviewing PRs
- Review honestly -- LGTM if good, request changes if not
- All feedback in issue comments with @mention
- After LGTM, code-agent merges

### Reading Code
Always from `main` branch. Feature branches may be incomplete.

---

## Token Refresh: `gh-token-refresh.md`

### Code-Agent Version
```
On 401 or "Bad credentials", refresh and retry:
    export GH_TOKEN=$(gh token generate ... | jq -r '.token')

For git push (one-time, does not modify remote):
    git -c url."https://x-access-token:${GH_TOKEN}@github.com/".insteadOf="https://github.com/" push
```

### Science-Agent Version
Same but includes `git remote set-url` (science-agent's version hasn't been updated to `insteadOf` pattern yet).

---

## Why These Patterns?

| Pattern | Reason |
|---|---|
| Token refresh in command blocks | Rules saying "refresh before every task" were ignored ~50% of the time |
| Chained `&&` commands | Agent skipped step 3 when steps were separate |
| STOP after PR creation | Agent merged without waiting for review |
| Return to main after merge | Agent was using stale rules from feature branches |
| @mention in every comment | Routing Action only fires on @mentions |
| Discussion in issues, not PRs | Issues persist on the board; PR comments get lost |
| "Now or backlog?" prompt | User controls whether work starts immediately |
