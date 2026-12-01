---
name: note
description: Save what was learned in this conversation to a Notion notes database. Use for /note, or when asked to record or save notes to Notion.
argument-hint: "[topic or instructions] [--title \"Title\"] [--source]"
---

# note

User input: `$ARGUMENTS`

## Input

| Input | Behavior |
|---|---|
| (empty) | Pick what is worth saving from the whole conversation |
| `<instructions>` | Save only the topics named |
| `--title "X"` / `-t "X"` | Use X as the page title |
| `--source` / `-s` | Also record when and from which session (see Source) |

Plain-language equivalents ("title it X", "record the session") count too. Options combine with instructions.

- No title given: write a short, searchable noun-phrase title.
- No instructions and unrelated topics: one page per topic. Explicit title with several topics: one page, one section per topic.

## Content

Keep what is worth looking up later: concepts and their reasoning, solutions that worked, decisions with the reason, and points the user got wrong then corrected. Skip dead ends and one-off details. Never record secrets or personal data.

## Page format

Omit sections that have no content.

```
> One-line takeaway

## Explanation
## Examples / Code
## Common Confusions      (what was misunderstood, and the correct version)
## Review Questions       (2-3 questions, no answers)
## References
```

Always include `Review Questions` if possible. Their purpose is active recall, so the user does not just reread.

## Database

Find a database named **`Learning Notes`**. If missing, create it in the user's private space and say so in the report.

| Property | Type | Note |
|---|---|---|
| Title | title | |
| Summary | text | The one-line takeaway |
| Tags | multi-select | Reuse existing tags first |
| Date | date | Today |
| Review Status | select | `New` / `Reviewing` / `Done`; start at `New` |
| Source | text | Only filled with `--source`; add the property if missing |

## Saving

- Search for an existing page on the same topic first. If one exists, append to it (with the date) instead of creating a new page. With `--title`, always create a new page.
- Called via `/note`: save immediately, no confirmation.
- Suggested by you without a command: show topic and title in one line and wait for approval.

## Source (`--source` only)

Record the save time (with timezone) in `Date` and in a page footer, plus the session, using the best identifier available:

1. A session link in context (e.g. `claude.ai/code/session_...`)
2. A session ID or transcript file name readable from the environment
3. Fallback: the conversation's topic

Footer, placed under each appended section when appending:

```
---
Source: <session> · saved <YYYY-MM-DD HH:mm TZ>
```

Never invent a session ID. If none is found, say so in the report.

## Report

Reply with the page title and link, plus one line on which topics were chosen/skipped (when no instructions were given), a newly created database, or the recorded source. Do not repeat the note in chat.

If Notion is not connected, output the note as markdown in chat instead.
