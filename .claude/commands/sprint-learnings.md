# Sprint Learnings Generator

Generate an educational HTML sprint report for the RSCH team — same sprint data as /sprint-review but organized by system area, with context explaining what each system does and why the changes matter. Geared toward building re:Search/Batch/CourtData product knowledge.

## Usage

```
/sprint-learnings
/sprint-learnings "May Sprint B"
```

- No args: uses the most recently closed sprint
- One arg: short sprint name to find

## Output

`~/Documents/Sprint Learnings/{YYYY-MM-DD}/sprint-learnings-{slug}.html`

Same date-folder behavior as /sprint-review.

## Instructions

> ⚠️ **Before starting**: Check that the `mcp__code-intelligence__ask` tool is available. If it is not (disconnected or requires authorization), **stop and tell the user immediately** before proceeding. Code intelligence verification is a mandatory step — do not run this skill without it unless the user explicitly says to proceed anyway.

### Step 1 — Fetch sprint data

Same as /sprint-review Steps 1–3: discover sprint names, fetch all Done Stories and Bugs across all three team sprints. Pull `summary`, `description`, `customfield_11107` (AC), `assignee`, `issuelinks`, `labels`, `issuetype`, `fixVersions`.

You do NOT need to run the full /sprint-review synthesis. Just collect the raw ticket data.

### Step 2 — Organize tickets by system area

Map each completed story and bug into one or more of these system areas based on its content:

| Area ID | Area Name | What belongs here |
|---|---|---|
| `batch` | Batch Integration | Anything touching batch files, CMSEvents, CMSPublisher, ResearchPublisher, EJ data flow, B.E.R.T., batch package |
| `indexing` | Search & Indexing | OpenSearch, security preprocessing, MatchingRulesIDs, Protection Compiler, indexes, common tracking |
| `display` | Case Display & UI | Frontend, Angular, charge cards, judgment/sentence components, print preview, modals, dashboard |
| `security` | Security & Access | Security rules, party access, security labels, sealed/confidential cases, role management |
| `datamodel` | Data Model & Common Tracking | Common Tracking implementation, entity model changes, prerequisites for security rules |
| `platform` | Platform & Infrastructure | Deployments, .NET upgrades, DataDog, CloudWatch, ECS, Terraform, VPC, Lambda, performance |
| `bgcheck` | Background Check API | BackgroundCheck API, HireRight, InformData, sentence components in API responses |
| `export` | re:Search Export Pipeline | Historical Extract, Bloomberg, S3 delivery, export payload, data aggregators |

A ticket can appear in multiple areas if it spans them.

### Step 3 — Write educational content for each area

**`primer`** (2-3 sentences): Explains the technical mechanics of this system area. Written for someone who knows re:Search from a support/user perspective but not the engineering side. Skip basics — jump straight to the mechanism.

**Important — state-specific display work follows a 3-step flow**: (1) batch package updated → (2) backend indexes it → (3) frontend displays it. Each step is a separate ticket.

**For each ticket**, write an `explanation` (3-5 sentences):
- What changed and why it was needed
- How it connects to the broader system
- Any terminology worth knowing

**`goodToKnow`** (1-3 bullet strings): Practical things worth knowing for support tickets or client calls.

### Step 4 — Write an overall learning summary

**`sprintStory`** (1 sentence): Captures the sprint's character. No preamble.

**`keyTerms`** array of `{term, definition}`: 5-8 technical terms from this sprint's work. 1-2 sentence definitions.

### Step 4b — Verify technical claims with code intelligence (MANDATORY)

Use `mcp__code-intelligence__ask` with `caller_application: "research"` to verify structural claims before writing.

**Known terminology traps:**
- "Security labels" is a deprecated access mechanism — don't use it to mean MatchingRulesIDs
- Batch pipeline: CMSEvents (Phase 0) → CMSPublisher (Phase 1) → ResearchPublisher (Phase 2). S3 is a handoff store, not a stage.
- Protection Orders: a distinct entity type on a case, not a case type or event type
- "Export pipeline": the Historical Extract job sending data to S3 for partners

### Self-QA checklist

1. No ticket numbers in primers
2. Correct team assignment
3. Correct area assignment
4. No cross-team primer references
5. Explanation accuracy (what it does, not what it enables)
6. Linked follow-on work in goodToKnow, not explanation body

### Step 5 — Write the HTML file

**Output path:**
```
~/Documents/Sprint Learnings/{YYYY-MM-DD}/sprint-learnings-{slug}.html
```

**LEARNINGS_DATA schema:**
```js
const LEARNINGS_DATA = {
  sprintName: "...",
  sprintStartDate: "YYYY-MM-DD",
  sprintEndDate: "YYYY-MM-DD",
  generatedDate: "YYYY-MM-DD",
  jiraBaseUrl: "https://tylertech.atlassian.net/browse/",
  sprintStory: "...",
  keyTerms: [{term, definition}],
  areas: [
    {
      id: "batch",
      name: "Batch Integration",
      icon: "&#9881;",
      primer: "...",
      goodToKnow: ["..."],
      tickets: [
        {
          jiraNumber: "RSCH-XXXXX",
          title: "...",
          assignee: "...",
          explanation: "...",
          tags: ["batch", "EJ"],
          team: "counties",
          fixVersion: "RSCH 2026.06.01"
        }
      ]
    }
  ]
};
```

The HTML uses expandable area cards with primers, ticket explanations, goodToKnow bullets, key terms grid, and per-team tabs. Warm/Dark/Standard theme toggle. Self-contained single file.

### Step 6 — Report to user

- Output file path (clickable link)
- How many system areas were populated
- How many key terms were identified
- Total tickets covered
