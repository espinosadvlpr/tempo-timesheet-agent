---
name: catch-up-timesheet
description: Use when the user asks to log time for the past week, last 3 weeks, or catch up on old unlogged time. Automates historical git scanning across all workspace repos and generates a bulk timesheet.
---

# Catch-Up Timesheet Logger

Reconcile historical activity with confirmed Tempo worklogs, then propose exact creates or corrections for approval. Reading and drafting never write to Tempo.

## 1. Gather evidence and confirmed records

Ask for the inclusive date range and absolute paths of the repositories to scan. Preserve any existing local `timesheet.md` draft; its rows are not proof of a successful sync. If absent, create a table with Date, Start Time, Ticket, Time, and Description columns when drafting.

- In Pi, call `tempo_get_historical_git_activity` with `repo_paths`, `since`, and `until`; in other clients use the configured historical Git activity tool. Also call Pi `tempo_get_github_activity` (or its configured equivalent) with `since` and `until`, optionally `repos`. Group commits, opened PRs, reviews and comments by day. If GitHub is unavailable, tell the user once and continue with other evidence. Timestamps do not establish durations; ask the user. Conventional commit hints can suggest a ticket or description, but not hours. A Smart Commit alone is not proof that a worklog was created.
- Before drafting, list the configured author's confirmed worklogs for the whole range using Pi `tempo_list_worklogs` or MCP `list_tempo_worklogs`, with inclusive `start_date` and `end_date`. These are confirmed worklogs, not unconfirmed My Work cards. If the lookup fails, stop: do not propose or apply writes based on an assumed empty list.
- For each relevant record retain `tempoWorklogId`, `review_revision`, `issue.id`, `startDate`, `startTime`, `timeSpentSeconds`, and `description`. Resolve a numeric `issue.id` to its Jira issue using Pi `tempo_get_jira_issue` or the configured Jira issue detail tool, passing the ID as a string. If resolution fails, leave it unresolved and do not apply the affected row.

## 2. Interview and reconcile

For each day, summarize the evidence and ask for the ticket, actual hours, and start time or enough information to determine it; never invent hours or times. If the ticket is unclear, use Pi `tempo_search_jira_projects` and `tempo_search_jira_issues` (or their configured equivalents) and let the user choose. Ask about review duration rather than deriving it from timestamps.

Compare each activity with confirmed records and any local draft. Same ticket and date alone do not establish the same work block: ask whether an apparent match is the same block or separate work. Classify each item:

| Classification | Action in draft |
| --- | --- |
| Recorded | Show the matching confirmed worklog; no write. |
| Needs confirmation | Show ambiguity or unresolved sync; ask the user, no write. |
| Create | Propose a new worklog only when confirmed to be separate and not already recorded. |
| Recommended update | For the same confirmed block, propose corrections or additions to that exact worklog. |

Do not convert a missing edit target, failed lookup, or ambiguous sync into a create. Draft professional technical English descriptions without inventing facts. Preserve existing local draft content; append or revise relevant draft rows without losing unrelated rows, and distinguish proposals from confirmed records.

## 3. Review exact rows

Show every proposed create with date, ticket, start time, duration and description. For each recommended update show the exact Tempo ID and before/after values for date, ticket, start time, duration and description, plus the duration delta (new total minus recorded total; 1h → 1.5h is +0.5h, description-only is 0h). Keep unchanged fields visibly unchanged. Updates cannot change date or ticket through this workflow.

Resolve start times **before** approval, using user-provided information; check proposed intervals against confirmed worklogs and other proposed rows for each day, excluding the old interval of the worklog being edited from its own check. Resolve known overlaps with the user. Do not silently assign `08:00` or calculate an unapproved time after review. If a time or conflict remains unresolved, mark that row needs confirmation and do not apply it.

Ask the user to approve the exact create and update rows. **Stop: no Tempo writes until explicit approval**, and apply only approved rows; recorded and needs-confirmation items are not writes.

## 4. Apply approved rows

Before applying, re-list the relevant inclusive date range and recheck identities, revisions and scheduling against the approved draft. If a record changed, is missing, lookup or issue resolution fails, a conflict appears, or any approved value needs changing, do not apply the affected row: show current information, resolve it and obtain fresh approval. Do not automatically retry an uncertain write or turn it into a create; first reconcile the outcome with the user and confirmed records.

- Create: call Pi `tempo_log_work` or the configured Tempo work-log tool with the exact approved date, ticket, start time, hours and description.
- Update: call Pi `tempo_update_worklog` or MCP `update_tempo_worklog` with the exact `tempo_worklog_id` and reviewed `expected_revision`; pass only changed fields: `start_time`, `time_spent_hours` (the new total, not the delta), and/or `description_en`. Leave all other fields intact. A stale rejection requires showing the current record and obtaining fresh approval, not retrying automatically.

The server compares revisions before writing, but that check is not atomic; avoid concurrent Tempo edits. Report each confirmed success, failure, or uncertain outcome separately, and preserve the local draft for reconciliation.
