# Sprint Review Report Generator

Generate a polished HTML sprint review report for the RSCH team, auto-populated from Jira.

## Natural-language triggers

This skill runs automatically when the user asks something like:
- "Can you generate a sprint review for June A?"
- "Generate a sprint review for the June A sprints"
- "Make a sprint review"
- "Run the sprint review for May Sprint B"

When you detect a request like this, behave exactly as if the user typed `/sprint-review [sprint name]`. You do not need to wait for an explicit slash command.

When a sprint name is mentioned (e.g. "June A", "May Sprint B"), treat it as the single-arg form and search for the matching County Team / State Team / Court Data Team sprint names in Jira. Always assume the three RSCH team sprints: Counties, State, and Court Data.

## Usage

```
/sprint-review
/sprint-review "June Sprint A"
/sprint-review "County Team June A 6/2-6/16" "State Team June A 6/2-6/16" "Court Data Team June A 6/2-6/16"
```

- No args: auto-detects the most recently closed sprint across all 3 RSCH teams
- One arg (short name like "June Sprint A"): searches for matching sprint names across all three teams
- Three args: explicit sprint names for each team

## What it does

1. Queries Jira (Atlassian MCP) for all Done tickets across the 3 team sprints
2. For each ticket, reads the summary, description, AC (customfield_11107), assignee, labels, and issue type
3. Uses Claude to synthesize a plain-English summary: what the goal was, what was completed, and any forward implications
4. Groups tickets by team, derives sprint-level themes and notable work
5. Writes a self-contained HTML file to `~/Documents/Sprint Reviews/{YYYY-MM-DD}/sprint-review-{slug}.html`
6. Reports the output path

## Instructions

> ⚠️ **Before starting**: Check that the `mcp__code-intelligence__ask` tool is available. If it **is** connected, use it in Step 7b to verify structural technical claims before writing the file. If it is **not** connected, proceed anyway — but add a visible disclaimer at the bottom of the generated report that technical claims in ticket summaries were not independently verified against the codebase. Do not block the user; just note it.

> **Output path**: Write to `~/Documents/Sprint Reviews/{YYYY-MM-DD}/sprint-review-{slug}.html`. Resolve `~` to the user's actual home directory at runtime (e.g. via `echo ~` or the platform equivalent). `mkdir -p` the date folder if it doesn't exist.

You are generating a sprint review report. Follow these steps carefully.

### Step 1 — Discover sprint names

Use `searchJiraIssuesUsingJql` with cloudId `tylertech.atlassian.net` to find the right sprints.

If the user passed explicit sprint names, use them directly.

If the user passed a short name (e.g. "June Sprint A"), search:
```
project = RSCH AND sprint in openSprints() ORDER BY created DESC
```
and also:
```
project = RSCH AND sprint in closedSprints() ORDER BY updated DESC
```
to find sprint names matching the pattern. The three team sprint names follow this pattern:
- `County Team {Month} {Letter} {dates}`
- `State Team {Month} {Letter} {dates}`
- `Court Data Team {Month} {Letter} {dates}`

If no args, find the most recently completed sprints by querying closed sprints and picking the latest set.

### Step 2 — Fetch all Done tickets

Run two queries per sprint — one for Stories, one for Bugs:

```
project = RSCH AND sprint = "{sprintName}" AND status = Done AND issuetype = Story ORDER BY created ASC
project = RSCH AND sprint = "{sprintName}" AND status = Done AND issuetype = Bug ORDER BY created ASC
```

Fields to request: `summary`, `description`, `status`, `assignee`, `customfield_11107`, `customfield_10020`, `issuetype`, `labels`, `fixVersions`

Page through results (maxResults=100) until `isLast = true`. Collect ALL tickets — do not stop at the first page.

**Stories** go into each team's `completedTickets` array and count toward `completedCount`.
**Bugs** go into the top-level `bugs` array with `{jiraNumber, title, assignee, team}` — no synthesis needed, just a clean table.

For tickets where the description or AC is important to the summary, use the description + customfield_11107 (Acceptance Criteria) to inform the synthesis. Strip image markdown (`![](blob:...)`) before reading.

### Step 3 — Synthesize summaries

For each ticket, write a `summary` field (2-4 sentences):
- **Sentence 1**: What was the goal / what problem was being solved
- **Sentence 2**: What was actually completed
- **Sentence 3** (if applicable): Forward implications, follow-on work, or why it matters to clients/partners

Keep language accessible — assume the reader may be newer to the team. Avoid internal jargon without explanation.

Shorten or minimize summaries for:
- Interrupt buffer / capacity tickets: "Interrupt buffer — no specific deliverable."
- Deployment tickets: "Deployed re:Search v{version} to {state} Stage environment per the deployment checklist."
- PagerDuty/alert response tickets: "Responded to {alert} on {date}; mitigated the condition."

For everything else, write a full synthesis.

### Step 3b — Check linked issues and next sprint

For each completed story, check the `issuelinks` field returned with the tickets. Look for:
- **Outward "blocks" or "is blocked by"** links to Open/In Progress issues — these are direct follow-ons
- **Inward dependency links** to issues that are still Open — the completed story may have unfinished upstream work
- Any linked issue **that appears in the next sprint** (see below) is high-priority for followUps

Also query the next sprint's stories:
```
project = RSCH AND sprint in ("{NextCountySprint}", "{NextStateSprint}", "{NextCourtDataSprint}") AND issuetype = Story ORDER BY created ASC
```
Fields: `summary`, `status`, `assignee`, `issuelinks`

Cross-reference: if any next-sprint story has an `issuelinks` reference back to a completed story, flag it as a direct continuation. Use the actual ticket status (In Progress, Test Backlog, Blocked, Open) to inform how you phrase the followUp.

**Key principle**: `followUps` must be grounded in real linked tickets or confirmed next-sprint stories — not inferred from the work alone. If you can cite a ticket key, do so.

### Step 4 — Derive team-level and overall summaries

For each team:
- Write a `teamSummary` (3-5 sentences) covering the dominant themes of the sprint
- Derive `majorThemes` (5-8 chip labels) from the ticket categories
- Write `majorActivities` (4-8 bullet points) covering the highest-impact work. Prefix routine items (deployments, alerts) with "ROUTINE:" so the renderer can visually de-emphasize them.

Overall:
- Write `overallSummary` (2-4 sentences) spanning all teams
- Derive `commonThemes` (4-5 bullets) — narrative arcs, not category labels
- Write `notableWork` as an array of `{headline, detail, tickets}` objects (3-5 items)
- Write `followUps` as an array of `{headline, detail}` objects (3-6 items), grounded in real linked tickets

### Step 5 — Determine category for each ticket

Assign one of these categories:
- `Court or State-Specific Work`
- `Bug Fixes`
- `Performance / Stability`
- `Configuration Updates`
- `Integrations`
- `Case Visibility / Security`
- `Reporting / Monitoring`
- `User Experience Improvements`
- `Data Refresh / Historical Extracts`
- `Background Check API`
- `Client Admin / Permissions`

### Step 6 — Build references array

For each ticket, extract a `references` array of short tags: state abbreviations, system names, partner names, feature names. Max 6 tags.

### Step 7 — Write the HTML file

**Output path:**
```
~/Documents/Sprint Reviews/{YYYY-MM-DD}/sprint-review-{slug}.html
```

**SPRINT_DATA schema:**
```js
const SPRINT_DATA = {
  sprintName: "...",
  sprintStartDate: "YYYY-MM-DD",
  sprintEndDate: "YYYY-MM-DD",
  generatedDate: "YYYY-MM-DD",
  jiraBaseUrl: "https://tylertech.atlassian.net/browse/",
  overallSummary: "...",
  commonThemes: [...],
  notableWork: [{headline, detail, tickets}],
  followUps: [{headline, detail, tickets}],
  bugs: [{jiraNumber, title, assignee, team}],
  teams: [
    {
      id: "counties",
      name: "Counties Team",
      sprintName: "County Team ...",
      completedCount: 32,
      totalPoints: null,
      teamSummary: "...",
      majorThemes: [...],
      majorActivities: [...],
      completedTickets: [
        {
          jiraNumber: "RSCH-XXXXX",
          title: "...",
          assignee: "First Last",
          status: "Done",
          points: null,
          category: "...",
          references: [...],
          summary: "...",
          fixVersion: "RSCH 2026.06.01"
        }
      ]
    }
  ]
};
```

The HTML file uses a tabbed layout with Overview, Counties, State, Court Data, Bugs, and Delivery tabs. Warm/Dark/Standard theme toggle. Self-contained single file. See the full HTML template in the skill's source if needed.

### Step 7b — Verify technical claims with code intelligence

If code intelligence is available, use `mcp__code-intelligence__ask` with `caller_application: "research"` to verify structural claims in summaries before writing. If unavailable, add a disclaimer banner to the report.

### Step 8 — Verify follow-up ticket statuses

Before writing, re-fetch current Jira status for every `RSCH-\d+` key in `followUps[].detail`. Update any that have changed (Done → rewrite detail; status changed → update wording).

### Step 9 — Report to user

- Output file path (clickable link)
- Total story and bug count
- Any follow-up items auto-updated
- Any sprints that returned 0 results
