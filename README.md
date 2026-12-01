# note-to-notion

A Claude skill that saves what you learn in AI conversations to Notion.

Learning by chat is fast, but it fades quickly and ends up scattered, so you re-ask the same questions or dig through old chats. `/note` collects what is worth keeping into a Notion `Learning Notes` database.

## Usage

| Command | Behavior |
|---|---|
| `/note` | Review the whole conversation and save what is worth keeping |
| `/note only the React rendering part` | Save only the topics you name |
| `/note --title "JWT Explained"` | Set the page title yourself |
| `/note indexing only -t "DB Index Basics"` | Pick a topic and a title |
| `/note --source` (or `-s`) | Also record when and from which session the note came |

Asking in plain words ("save this to Notion") works too.

## What gets saved

- One-line takeaway, explanation, examples/code, common confusions, review questions, references
- Sections with no content are skipped
- `Review Questions` are there so you recall the note instead of just rereading it
- If a note on the same topic already exists, it is appended to rather than duplicated
- Passwords, API keys and other sensitive data are never recorded

### `Learning Notes` database properties

Title, Summary, Tags (multi-select), Date, Review Status (`New` / `Reviewing` / `Done`), Source (only filled with `--source`)

With `--source`, the note also gets a footer with the save time and a session reference (session link or ID when available, otherwise the conversation topic). It never invents a session ID.

If the database does not exist, it is created in your private space on first use.

## Install

1. Connect the Notion connector to Claude.
2. Copy the `note` folder into your skills directory.

```bash
# All projects (personal)
mkdir -p ~/.claude/skills
cp -r note ~/.claude/skills/

# One project only
mkdir -p .claude/skills
cp -r note .claude/skills/
```

3. Restart Claude Code, then use `/note`.

For the Claude app (web/desktop), zip the `note` folder and upload it as a skill.

## Layout

```
note/
└── SKILL.md   # skill definition: trigger, selection rules, page format, save flow
```

To change the note format, edit `3. Page format` and `4-2. Database schema` in `SKILL.md`.
