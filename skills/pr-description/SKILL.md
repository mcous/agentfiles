---
name: pr-description
description: >
  Drafting, posting, or updating a pull request description. Use whenever a PR body is about to be
  written, however phrased ("open a PR", "write the PR description", "draft a PR body",
  "update the description", "fill in the template") — including drafts requested in chat
  rather than posted, including a PR in a stack, and including when the drafting is
  delegated to a subagent. Covers medium selection, mermaid diagrams, code-block
  discipline, and the delete pass. Invoked with /pr-description.
user-invocable: true
---

# Writing PR Descriptions

A reviewer opens a PR knowing nothing and reads the description to decide where to
look. Everything they can get by clicking Files Changed is wasted words. The
description's whole job is the part the diff can't tell them: why, what shape it
has, and what to distrust.

## Before writing a word

1. **Read the template.** `.github/pull_request_template.md` (either case), or the
   files under `.github/PULL_REQUEST_TEMPLATE/`. Check; don't assume there is none.
   Keep every section it defines, in order, and add no top-level heading of your
   own — a fact that needs its own heading gets an `###` nested inside the section
   it belongs to. A section that truly doesn't apply gets one line saying so, never
   a silent deletion. No template in the repo means the default below.
2. **Read the diff**, not just your memory of writing it — `git diff main...HEAD
--stat` (in jj, `jj diff --stat --from <base> --to <bookmark>`), then the
substantive files.
3. **List the facts a reviewer needs.** Then assign each one a medium from the table
   below _before_ drafting. Whatever is left over after that assignment is the prose,
   and it is usually a third of what you expected to write.

Facts, not sections, are the unit. A single fact lands in one section only.

## The default template

A repo with no template gets these headings, in this order, and nothing else. No
Summary, no Next steps, no Alternatives considered.

```markdown
## Overview

<"This PR <does what> <rather than / because ...>." in one sentence, then any detail and the ticket link.>

## Change log

<Past-tense bullets, each leading with what changed, grouped by what a reviewer would
go check — never file by file, never the diff restated. Blocks and diagrams live here.>

## Notes

<Only when there is something to distrust, a scope boundary, a repro the reviewer
should run, or a follow-up someone must act on. Cut the heading otherwise.>
```

Overview leads with a single "This PR …" sentence. Name the change the way a reviewer
would say it out loud ("makes the comment sticky"), not by its mechanism. The why is
often just the old behavior: "rather than <what it did before>" beats a forced
"because". Each further change gets its own sentence in the same shape: the change,
not the symptom it fixes.

Reference a ticket by its bare identifier (`ABC-123`). Every repo I post to has
autolinks configured, so never expand it to a URL or markdown link yourself.

> This PR moves common Node + npm + cache setup to a shared action for consistency.

- Bad: This PR keeps the affected apps list in one comment per PR because the workflow
  posts a new comment on every push. It also stops the raw `[]` comment when no apps
  are affected.
- Good: This PR makes the "affected apps" comment sticky rather than posting a new
  comment on every push. It also formats the list as bullets rather than raw JSON.

Change log bullets start with a past-tense verb and the thing changed, then the one
property a reviewer should check. Mechanics stay in the diff.

- Bad: New `.github/actions/init-node`: `setup-node` (npm cache as before), restore
  `node_modules` by exact key, `npm ci` on a miss, and save after a miss when
  `seed-cache: true`
- Good: Added `.github/actions/init-node` without changing `setup-node`, `npm ci`, or
  caching behavior

Overview and Change log always ship. Notes is earned — a heading with nothing under
it worth a reviewer's time is noise, so cut it rather than fill it.

## Pick the medium

| The fact is…                                                | Medium                                                            |
| ----------------------------------------------------------- | ----------------------------------------------------------------- |
| a payload, response, or config shape                        | fenced `json`/`yaml` — a minimal constructed example              |
| a type or class relationship                                | mermaid `classDiagram`, or three lines of ASCII if that's clearer |
| a request crossing 2+ services, or async/ordered steps      | mermaid `sequenceDiagram`                                         |
| branching logic, a pipeline with a fork, a retry path       | mermaid `flowchart`                                               |
| a status/lifecycle field and its transitions                | mermaid `stateDiagram-v2`                                         |
| table or entity relationships                               | mermaid `erDiagram`                                               |
| a changed call site                                         | before/after, two short blocks                                    |
| verification CI doesn't cover (manual repro, staging check) | the command, and its real output                                  |
| a fixed value set, or behavior per case                     | markdown table                                                    |
| the why, the tradeoff, the scope boundary, what to distrust | prose                                                             |

Nothing outside that last row is prose. "The request schema splits off from the
stored record, which extends it" is a shape described in words — three ASCII lines beat
it and are shorter.

## Code blocks are constructed, not copied

The failure mode is pasting the diff back at the reviewer. It looks like effort and
carries nothing.

- **Never copy from the diff.** If a reviewer gets the same information from Files
  Changed, delete the block.
- A block shows the change **from outside**: the wire payload a client now receives,
  the call shape a caller now writes, the command and what it printed.
- **≤10 lines.** Elide with `…`. Needing more means it's the wrong artifact.
- No imports, no boilerplate, no full function bodies, **no test bodies**. Name the
  test file and say what it pins; don't paste it.
- One block per fact. Two blocks showing the same thing at different zoom levels is
  one block.

Bad — lifted from the diff, and the reviewer has already seen it:

```ts
export async function renameProject(id: string, name: string): Promise<Project> {
  const project = await projects.get(id);
  assertCanRename(project, name);
  return projects.update(id, { name, slug: toSlug(name) });
}
```

Good — constructed, and answers a question the diff doesn't:

```text
PATCH /projects/42 { "name": "Q3 Roadmap" }
→ 200 { "id": "42", "name": "Q3 Roadmap", "slug": "q3-roadmap" }
```

## Mermaid

GitHub renders a fenced `mermaid` block natively. Reach for one when the change has
a shape prose flattens: an ordering, a fan-out, a cycle, a state machine, three or
more participants.

Skip it for two nodes and one arrow — that's a sentence. Skip it for a picture of
the file tree. Skip it when three lines of ASCII say the same thing, since ASCII
diffs legibly on a later edit and a diagram doesn't.

Keep the syntax boring: you cannot preview it before posting, and a syntax error
renders as a raw error box in the description. No `classDef`, no styling, no themes,
no nested subgraphs. Node ids stay alphanumeric; punctuation lives inside a quoted
label. ≤8 nodes. Label edges with the verb.

````markdown
```mermaid
sequenceDiagram
    participant W as web
    participant S as api
    participant D as db
    W->>S: PATCH /projects/42
    S->>D: update name + slug
    D-->>S: project
    S-->>W: 200 with new slug
```
````

## The delete pass

Before posting, one pass. Each item is a cut, not a rewrite:

- A fact stated in two sections → keep the better home, delete the other.
- A sentence defending a decision nobody challenged → one clause, or gone. Search
  your draft for _deliberately_, _worth noting_, _worth stating_, _to be clear_,
  _it's important to_. Each hit is a paragraph arguing with an imaginary reviewer.
- Process narrative — earlier drafts, review rounds, what this laptop couldn't run →
  gone, unless a reviewer must act on it. Then one line.
- A block copied from the diff → replace with a constructed artifact, or delete.
- Evidence CI already reports — test counts, "all tests pass", lint or typecheck
  results → gone. The checks tab shows it, and it goes stale on the next push.
- First person ("I added", "I verified") → the PR is the subject ("This PR adds"),
  or "Michael's agent" per *Voice* in CLAUDE.md.
- Prose describing a shape → convert to the medium above.
- Every sentence that doesn't change what the reviewer does or decides → gone.

Then: checkboxes unchecked unless Michael verified that item this session. A falsely
checked box is a lie to the reviewer; an unchecked one is his job.

## Budgets

~80 words of prose per section, blocks and diagrams free — under the default
template too, which lands around ~250 words total. Exceed a budget for ordered migration steps, an exact repro, or a
decision with real alternatives to weigh — not for symmetry, not to seem thorough.

## Footer

Every posted PR description carries the LLM-attribution footer from CLAUDE.md,
once, at the end, in place of the harness's "Generated with Claude Code" line.
A PR labels code and description separately:

```markdown
Code: 🦾 LLM-assisted · Description: 🤖 LLM-generated
```

Derive the code level from the branch, not from memory: read
`git log --format='%h %(trailers:key=Co-Authored-By,valueonly)' <base>..HEAD`
(in jj, `jj log --no-graph -r '<base>..<bookmark>' -T 'commit_id.short() ++ " " ++ trailers.filter(|t| t.key() == "Co-Authored-By").map(|t| t.value()).join(",") ++ "\n"'`)
and count the commits whose trailer names an LLM (human co-authors don't count). A part I wrote entirely is 🧑‍💻 human-written; omit the footer if both are mine.

Include it in drafts shown for approval, so what Michael approves is what gets
posted. Changing or removing it is his call alone. Never ask whether to add it.

## Drafts and review

Every PR keeps its draft and review pane where the `stack` skill says, not in
chat. A lone PR is a one-entry stack. "Draft me a PR locally" means the draft plus an
open review pane showing the description above the diff.

## Delegating

A subagent inherits none of this. Write the body yourself and hand off only the
`gh pr create` / `gh pr edit` step. Never let a subagent invent its own section
layout or "improve" the wording.
