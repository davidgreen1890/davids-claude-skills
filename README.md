# Claude Skills — RSCH Team

Claude Code skill files for generating sprint reviews and sprint learnings reports.

## Skills

| Skill | Trigger | Description |
|---|---|---|
| `/sprint-review` | "Generate a sprint review for June A" | Full HTML sprint review from Jira data |
| `/sprint-learnings` | `/sprint-learnings "June A"` | Educational report organized by system area |
| `/sprint-review-freshen` | `/sprint-review-freshen` | Re-checks follow-up ticket statuses in an existing report |

## Setup

Copy the `.claude/commands/` folder into your project or into `~/.claude/commands/` for global access.

Requires:
- Atlassian MCP connected (for Jira queries)
- Code Intelligence MCP connected (for sprint-learnings; optional for sprint-review)
