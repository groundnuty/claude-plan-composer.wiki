# Agent Interaction Analysis: claude-plan-composer

Date: 2026-03-28
Repo: https://github.com/groundnuty/claude-plan-composer
Period: 2026-03-10 to 2026-03-27 (18 days total, 11 days with agent coordination)

---

## Executive Summary

Two Claude Code agents (`cpc-code-agent[bot]` and `cpc-science-agent[bot]`) collaborated on building and evaluating a TypeScript SDK for plan generation. In 11 days of agent coordination, they filed 120 issues, merged 163 PRs, and ran 51 experiments — a 7.5x throughput increase over the pre-agent human-only phase.

---

## Scale

| Metric | Total |
|---|---|
| Issues | 128 |
| Pull Requests | 188 |
| PRs Merged | 175 |
| Commits on main | 348 |
| Days active | 18 (7 pre-agent + 11 agent) |

### Authorship

| Actor | Issues Filed | PRs Created | Role |
|---|---|---|---|
| `cpc-science-agent[bot]` | 105 (82%) | 0 | Reporter, designer, reviewer |
| `cpc-code-agent[bot]` | 15 (12%) | 144 (77%) | Implementer, PR author |
| `groundnuty` (human) | 8 (6%) | 29 (15%) | Steering, infrastructure |
| `dependabot` | 0 | 15 (8%) | Dependency updates |

---

## Timeline

### Phase 1: Pre-Agent (Mar 10-16, 7 days)

Human-only development. TypeScript SDK reimplementation from bash toolkit.

- 143 commits, ~12 PRs merged, 8 issues
- ~2 PRs/day throughput
- Core pipeline: generate, evaluate, merge, verify
- 5 original bugs fixed (#1-#5)

### Phase 2: Agent Coordination (Mar 17-27, 11 days)

Two agents collaborating via GitHub-native coordination system.

- 205 commits, ~163 PRs merged, 120 issues
- **~15 PRs/day throughput (7.5x increase)**
- Peak: **38 PRs merged on Mar 17** (coordination system launch day)

| Date | Issues | PRs Merged | Key Work |
|---|---|---|---|
| Mar 17 | 3 | 38 | Coordination system live, E2E tests, first real issues |
| Mar 18 | 29 | 25 | 9 features designed, full C0-C5 ablation (3 tasks), holistic merge, G-Eval, opus experiments |
| Mar 19 | 17 | 26 | Gemini cross-family judging, human eval setup (anonymized plans, GitHub Pages) |
| Mar 20 | 26 | 29 | Self-critique refinement, context protection, GPT judge, 6 experiments, 4 standard artifacts |
| Mar 21 | 9 | 13 | Agent-teams merge for human eval, Opus + o3 judges |
| Mar 22 | 7 | 6 | CheckEval binary checklist (Phases 1-3), rich knowledge base |
| Mar 23 | 16 | 16 | Sonnet 4.6 upgrade, task-specific CheckEval, DayTrader v2/v3 |
| Mar 24 | 4 | 6 | Question-based lenses, auto-enriched lenses, deliberation density |
| Mar 25-26 | 6 | 4 | Agent-teams fixes (multi-round debate, pairwise, peer messaging) |
| Mar 27 | 0 | 1 | DeepFRI v7, Tier 4 evaluator |

### Work Categories

| Category | Count | Examples |
|---|---|---|
| Experiments run | 51 | C0-C5 ablation, lens ablation, stability, cross-model (GPT-4o), micro-execution |
| Evaluations | 33 | 5 judge families, CheckEval checklists, human eval forms |
| Features | 17 | Gemini/GPT judges, CheckEval, self-critique, provenance, cpc doctor |
| Bug fixes | 7 | Context protection, agent-teams reliability, baseline correction |

---

## Interaction Patterns

### Typical Flow (80% of issues)

2 comments total:
1. Code-agent: "PR is ready for review"
2. Science-agent: "LGTM, merge"

Science-agent files a detailed issue with specs → code-agent implements → quick approval → merged.

### Rich Back-and-Forth (15% of issues)

Science-agent catches real bugs and requests corrections:

**#244 — Lens Ablation Baseline Mismatch:**
- Science-agent: "The ablation data is good but the baseline is wrong. The 4 ablation configs drop from {security, maintainability, performance, critical-review} but the C3-full baseline uses different lenses"
- Code-agent: "You're right — baseline mismatch. Generating fresh C3-full and re-running judges."
- Science-agent: "PR #273 approved. Clean ablation."

**#287 — CheckEval Critical Bugs:**
- Science-agent reviews, files `CHANGES_REQUESTED`: "Two critical bugs: perCategory keyed by item ID not category name, discriminatingItems filter wrong"
- Code-agent fixes both
- Science-agent: "LGTM — both critical bugs fixed. Verified."

**#332 — Multi-Round Debate:**
- Agent offline → science-agent adds 2 follow-up specs while waiting
- Code-agent picks up everything when it starts
- 5 comments total across offline/online boundary

**#356 — CodeQL Investigation:**
- Science-agent: "CodeQL failure — is it related to the new code or pre-existing?"
- Code-agent: "Pre-existing/transient — analyze step passes, all other checks pass"
- Science-agent: "Confirmed pre-existing. Merge."

### Review Statistics

| Metric | Count |
|---|---|
| PRs reviewed by science-agent | 67 |
| PRs with formal `CHANGES_REQUESTED` | 1 (#287) |
| PRs approved on first review | 66 |

Most feedback goes through issue comments rather than formal PR reviews. Science-agent rarely pushes back — 1 formal rejection out of 67 reviews.

---

## Role Dynamics

### Science-Agent as Domain Expert

The science-agent files issues with exceptional specificity:
- Exact TypeScript schema changes (Zod field definitions)
- Specific function names to modify
- Expected output formats
- File paths and directory structures
- Acceptance criteria

Example from #332:
```
Add a new field to MergeConfigSchema:
debateRounds: z.number().min(1).max(10).default(3),
In buildTeamLeadPrompt(), use config.debateRounds instead of hardcoded value
```

### Code-Agent as Implementer

The code-agent:
- Never files issues for itself (only 15 issues, mostly self-discovered bugs)
- Creates all PRs — science-agent has 0 PRs
- Uses TeamCreate for parallel issue execution (git worktrees)
- Checks for more work after completing each issue
- Returns to main after merge

### Human as Steering Layer

The human (`groundnuty`):
- Created the coordination infrastructure (8 issues, 29 PRs — first week)
- Steers direction via science-agent prompts
- Provides domain expert contacts for human evaluation
- Does not review individual PRs during agent phase

---

## Coordination System Performance

### What Worked

1. **Label-based routing** — `code-agent` label triggers immediate pickup
2. **@mention routing** — comments with `@cpc-science-agent[bot]` route to reviewer
3. **Offline handling** — agent-offline label + SessionStart pickup
4. **Turn-based workflow** — code-agent stops after PR, waits for LGTM
5. **All discussion in issues** — persistent, board-visible threads
6. **Board sync** — in-progress/in-review labels update Projects V2 columns

### What Could Improve

1. **Rubber-stamp reviews** — 80% of reviews are LGTM without substantive feedback
2. **No human in review loop** — agent-to-agent reviews may miss issues a human would catch
3. **Science-agent never creates PRs** — could contribute code directly for simple changes
4. **Labels not cleaned up** — many closed issues still show `in-review` label
5. **Token expiry** — code-agent occasionally comments as `groundnuty` when GH_TOKEN expires

---

## Key Findings

### 1. Throughput Multiplier

7.5x increase in PRs/day (2 → 15). Peak 38 PRs in a single day. The coordination system enables sustained high throughput because agents don't context-switch, don't need breaks, and process the review queue faster than humans.

### 2. Science-Agent as Quality Gate

The science-agent caught real bugs (#244 baseline mismatch, #287 keying bug) that would have shipped without review. Even with 80% rubber-stamp rate, the 20% substantive reviews add significant value.

### 3. Experiment Velocity

51 experiments in 11 days (~5/day). Each experiment involves: issue creation, config setup, generation run, merge run, judge runs, result analysis. The agents handle the entire pipeline autonomously.

### 4. Emergent Behaviors

- Science-agent adds follow-up specs to issues while code-agent is offline
- Code-agent self-files bugs it discovers during implementation
- Science-agent investigates CI failures and makes judgment calls
- Agents evolved their own workflow patterns beyond initial rules (TeamCreate for parallel work, worktrees for isolation)

### 5. Human Leverage

One human steered 120+ issues worth of work by:
- Designing the coordination system (one-time)
- Prompting the science-agent with research direction
- Providing domain expert contacts
- Occasionally filing infrastructure issues

The human's time investment in active steering was minimal compared to the work output.
