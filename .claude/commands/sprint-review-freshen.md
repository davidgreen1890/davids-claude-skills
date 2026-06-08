# Sprint Review Freshen

Re-checks the current statuses of all follow-up tickets in an existing sprint review report and updates the "Coming up next" section in place with any changes.

## Usage

```
/sprint-review-freshen
/sprint-review-freshen "~/Documents/Sprint Reviews/2026-06-04/sprint-review-may-sprint-b.html"
```

- No args: finds the most recently modified sprint review HTML file under `~/Documents/Sprint Reviews/`
- One arg: path to a specific sprint review HTML file

## Instructions

You are freshening an existing sprint review report. Follow these steps carefully.

### Step 1 — Locate the file

If no path provided, use Glob to find the most recently modified HTML under `~/Documents/Sprint Reviews/`. Resolve `~` to the user's actual home directory at runtime (e.g. via `echo ~` or the platform equivalent).

### Step 2 — Extract follow-up ticket keys

Read the HTML file. Find the `followUps` array in the `SPRINT_DATA` object. Extract every Jira key matching `RSCH-\d+` from the `detail` fields across all follow-up items.

Also extract any ticket keys from `notableWork[].tickets` arrays, since linked follow-on work may affect those too.

Deduplicate the full list.

### Step 3 — Fetch current status from Jira

For each unique ticket key, call `getJiraIssue` with:
- `cloudId`: `tylertech.atlassian.net`
- Fields: `summary`, `status`, `assignee`, `comment` (last comment only)

Run these in parallel where possible.

### Step 4 — Diff against current report content

For each follow-up item in the report, compare the current Jira status against what the detail text implies:
- If a ticket is now **Done** but the detail says it's in progress → flag as resolved
- If a ticket's **status changed** → flag as updated
- If a ticket was **reassigned** → note it
- If there's a **new comment** that changes the picture → summarize it

### Step 5 — Rewrite changed followUps entries

For any follow-up item where something material changed:
- Update the `detail` text to reflect current reality
- Keep the `headline` unless the situation has fundamentally changed
- If a follow-up is now fully resolved (Done), consider removing it or changing the headline to reflect completion

For items with no change, leave them exactly as-is.

### Step 6 — Write the updated file

Overwrite the same HTML file with the updated `followUps` array. Do not change anything else in the file.

### Step 7 — Report to user

- Which follow-up items changed and how (before → after)
- Which items had no change
- The file path (as a clickable link)
- The timestamp of the refresh

Keep it concise — this is a quick status check, not a full re-generation.
