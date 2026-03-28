# Claude Plan Composer — Multi-Agent Coordination

This wiki documents the multi-agent coordination system used to develop claude-plan-composer. Two Claude Code agents collaborate via GitHub:

- **cpc-code-agent[bot]** — implements features, fixes bugs, creates PRs
- **cpc-science-agent[bot]** — writes research papers, designs features, files issues, reviews PRs

A human steers direction, reviews critical decisions, and approves merges.

## Wiki Pages

| Page | Description |
|---|---|
| [[Architecture]] | System design, components, data flow |
| [[Setup-Guide]] | Step-by-step setup for new projects |
| [[Agent-Rules-Reference]] | The rules files that govern agent behavior |
| [[Agent-Router-Action]] | The GitHub Action that routes work between agents |
| [[Configuration-Files]] | All configuration files with explanations |
| [[Design-Lessons]] | What we learned building this system |
| [[Production-Results]] | 11-day analysis: 120 issues, 163 PRs, 7.5x throughput |
| [[Troubleshooting]] | Common issues and fixes |

## Quick Start

```bash
# Launch code-agent
cd ~/repos/hyperflow/1000genome/claude-plan-composer-ts
./claude.sh

# Launch science-agent
cd ~/repos/papers/claude-plan-composer-paper
./claude.sh
```

## How It Works (10-Step Workflow)

1. Science-agent creates issue with `code-agent` label (asks user "now or backlog?" first)
2. GitHub Action routes issue to code-agent via Tailscale SSH + tmux
3. Code-agent pulls latest main, branches, implements
4. Code-agent creates PR with `Closes #N`, posts issue comment asking for review
5. Code-agent's turn ends — does NOT merge
6. Action routes @mention to science-agent
7. Science-agent reviews, posts LGTM or requests changes in issue comment
8. Action routes response back to code-agent
9. If changes requested: code-agent fixes, asks for re-review (repeat 7-8)
10. On LGTM: code-agent merges, returns to main

All discussion happens in issue threads. PRs are just for code diffs.
