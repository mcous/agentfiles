---
name: stack
description: >
  Building and reviewing a stack of PRs with jj, linked on GitHub with `gh stack link`. A lone
  PR is a one-entry stack. Use whenever a PR is drafted or work lands in a stack, at the
  end of every chunk of agent work on one, and when
  asked to "open the review pane", "refresh the stack review", or submit a stack.
  Covers per-entry PR description drafts, a Hunk review pane in Rex, and posting the
  drafts. Invoked with /stack.
user-invocable: true
---

# Stacks

A stack is an ordered list of jj bookmarks, each one a PR. Michael
reviews one entry at a time in a Hunk pane, with that entry's PR description at the top
of the diff.

Every history change here goes through `jj`. The only `git` call is the
`git diff --no-index` below, which touches no repo. No `gh stack` command other than
`link`. If the repo has no `.jj/`, ask before running `jj git init --colocate`.

## After every chunk of work

Run all three steps before reporting back, even if only one entry changed. A pane
showing a stale diff is worse than no pane.

1. **Restack** per *Git history* in AGENTS.md. The stack is the bookmarks between
   `trunk()` and the top entry, listed top first:

   ```sh
   jj log --no-graph -r 'bookmarks() & trunk()..<top>' \
     -T 'local_bookmarks.map(|b| b.name()).join(" ") ++ "\n"'
   ```

   Each entry's base is the entry below it; the bottom entry's base is `trunk()`.
   With nothing reviewed, `jj rebase -b <bottom> -d 'trunk()'` restacks the whole
   stack and its bookmarks follow. Once any entry is reviewed, use the jj column of
   the table in *Git history* instead.
2. **Refresh each description draft** that the chunk touched, following the
   `pr-description` skill. Drafts live outside the repo, one per bookmark:

   ```
   ~/.local/state/agentfiles/stack/<repo>/<bookmark>.md
   ```

   The draft is frontmatter with the PR's `title` and `base`, plus anything else the
   PR sets (`draft`, `reviewers`, `labels`), per `draft-review`, then the PR body,
   footer included. A renamed bookmark moves its draft.
3. **Open or refresh the review pane** below. When Michael asked for a draft, this
   step always runs, whatever pane preference is on record (see `draft-review`).

## Review pane

Each entry's patch puts a diffstat first, then the description, then the code. Rebuild
the stat with the patch every time, before reloading the pane:

```sh
state=~/.local/state/agentfiles/stack/<repo>
jj diff --stat --from <base> --to <bookmark> > "$state/<bookmark>.stat.txt"
{ (cd "$state" && git diff --no-index /dev/null "<bookmark>.stat.txt")
  (cd "$state" && git diff --no-index /dev/null "<bookmark>.md")
  jj diff --git --from <base> --to <bookmark>
} > "$state/<bookmark>.patch"
```

Review panes sit beside the chat, as many as the window fits: read the tab width
and allow one pane per 90 columns past the first 90, minimum one. A width under 100
is Michael's phone; count against his 165-column laptop tab instead.

```sh
cols=$(rex block call -b "$REX_BLOCK" size | jq .columns)
frac=$(rex session inspect "$REX_BLOCK" --json |
  jq --arg b "$REX_BLOCK" '[.. | objects | select(.block_id == $b and has("rect")) | .rect[2] - .rect[0]][0]')
jq -n "$cols / $frac | floor"
```
 Fill them with the
entry Michael named, else the lowest entries this chunk changed. Open, refresh, and
carry notes across reloads per the `draft-review` skill, with `<repo>` as each pane's
`--cwd`. A note on code counts as addressed the same way a note on the description
does.

When there are more entries than panes, switching is a reload with the other entry's
patch, and only once the current entry has no unaddressed notes; otherwise ask.

## Submitting

Opening PRs waits until Michael, having reviewed the pane, asks to push or submit. A
task that says "open a PR" ends at an open review pane, not here. Entries that already
have a PR push and update their descriptions without asking.

jj pushes; `gh` only creates PRs and links them. Never pass bookmark names to
`gh stack link` or run `gh stack submit`, since both push.

1. `jj git push -b <bookmark>` for every entry, bottom first.
2. For each entry without a PR, bottom first, with the frontmatter's fields as flags
   and the body on stdin:
   `sed '1,/^---$/d' <state>/<bookmark>.md | gh pr create --head <bookmark> --base <base-bookmark> --title "<title>" --body-file -`.
   For one that has a PR, run `gh pr edit <bookmark>` the same way, only for fields or
   a body that changed.
3. `gh stack link <pr> <pr> …` with PR numbers, bottom to top. Skip for a lone PR.

From a jj workspace, add `-R <owner>/<repo>` to every `gh` call.

The drafts never enter the repo, so nothing needs stripping before a push.
