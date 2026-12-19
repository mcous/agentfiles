---
name: tickets
description: >
  Writing and filing tickets and issues, including in Linear. Use whenever a
  ticket is about to be drafted or filed, however phrased ("write a ticket", "log this",
  "track this", "have them file a ticket"). Covers structure, principles, and filing
  rules.
user-invocable: true
---

# Writing Tickets

## Structure

Title: a short, scannable statement of the task in plain language. No "Ticket:" prefix, no bold decorators.

Every ticket's description has 2–3 sections, in this order:

1. **Overview** (required, ~80 words): a brief description of the task. Describe the user-facing impact of the change, if applicable.
2. **Acceptance Criteria** (required, no word budget): a bulleted list of conditions that must be true to close the ticket, each concrete and verifiable. Where uncertainty exists, include a timeboxed investigation item rather than leaving it open-ended. More than ~7 items means the ticket is too big, so split it.
3. **Implementation Notes** (optional, ~80 words): a bulleted list, only when there are hard technical constraints, known gotchas, or scaffolding decisions that shouldn't be left to the engineer. Suggest, don't prescribe.

## Principles

- Each ticket is a task with a clear, defined outcome: shipped behavior, a design, a document, or a decision. Scope it around what someone can observe when it's done, not an internal building block.
- Small enough to hold in your head; large enough to deliver something observable and testable.
- Leave implementation to the engineer unless the task is extremely specific.
- Point to prior art (existing code, notebooks, or scripts that define expected behavior) rather than re-specifying working code.
- Prefer clarity over completeness. A short, clear ticket beats a long, exhaustive one.
- Flags, rollout, and dependencies go in Implementation Notes.

## Filing

Load the tracker's own skill, if one is installed (e.g. `linear`), for the team, IDs, and
handles.

Preflight, every time:

- Overview and Acceptance Criteria present
- Status Triage unless Michael says otherwise
- Priority and estimate (S/M/L/XL) proposed
- Searched for an existing ticket, archived and completed included. Report a match instead of filing a duplicate.

## Example

```markdown
---
title: Export saved reports as CSV
team: TECH
status: Triage
priority: Medium
estimate: M
assignee: none
---

## Overview

Users can download a saved report as a CSV to work with it in a spreadsheet, instead
of copying tables out of the report page.

## Acceptance Criteria

- The report page has an "Export CSV" action that downloads the current report
- [If large reports time out in the browser] timeboxed investigation on generating
  the export server-side

## Implementation Notes

- Requires investigation to see if client-side generation handles the largest reports
- Put behind a feature flag

🤖 LLM-generated
```
