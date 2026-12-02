# Skill: Session Summary

🤖 A short, human-readable Markdown summary of an OpenCode session that doubles as a hand-off note to resume the conversation in a fresh session.

This skill turns a raw OpenCode session JSON export into a concise Markdown digest in two languages — Russian and English.

## What it does

- **Reads a session export** — a `.json` produced with `opencode session export <sessionID> [--sanitize]`.
- **Understands what happened** — reads the session metadata and walks through every message.
- **Writes a short summary** in two files:
  - `summary.ru.md` — Russian
  - `summary.en.md` — English
- **It's a digest, not a transcript.** After a minute, the reader should understand the goal, what was done, what is still open, and what to do next.

## When to apply

- You have a `.json` session export and want a summary / a "what did we do?" recap / a note to continue later.
- You're resuming work and want to compress a long session into a hand-off.

## When not to apply

- The session is already loaded in the current conversation — just answer naturally, skip the export-and-summarize ritual.
- A narrow question about one message — read that message and answer it directly.

## How it works

1. **Validate the export.** Make sure it's valid JSON, and note whether it was sanitized with `--sanitize` — this affects what you say about files and credentials.
2. **Session metadata (`info`).** ID, title, agent, model, cost, tokens, outcome, and timestamps. These give the overall picture without reading every message.
3. **Walk the messages.** Go through `messages` in order: the user's request, the model's plan and decisions, each action (tool call) and its outcome, and anything left unresolved.
   - For long sessions, group by *themes* (e.g. "diagnosis", "implementation", "verification") instead of message-by-message.
4. **Synthesize.** Form one mental model: **goal → what was done → what is still open → what to do next**. Both versions carry the same facts.
5. **Write the files.** Place the summary in the session's working directory (its root) so they can be opened with a click. At the end, the files are shown as clickable links.

## Key principles

- **Accuracy.** Only state outcomes that are visible in the export. Never invent results.
- **Privacy.** Do not paste secrets (credentials, tokens, personal data). If the export is not sanitized, redact secrets before summarizing.
- **Two languages, one structure.** Headers and sections are identical in Russian and English — only the prose changes.

## Repository files

| File | Purpose |
| --- | --- |
| `SKILL.md` | The main skill file: instructions, rules, and the processing template |
| `references/summary.ru.md` | Russian summary template |
| `references/summary.en.md` | English summary template |

## Installation

Install this directory as an OpenCode skill (see the skill installation docs), then activate it.

## Example output

```markdown
# Session Summary: setting up auto-sync

- Session: `ses_XXXX`
- Project: `<your-path>/my-project`
- Agent / model: `Ornith 1.5` / `ollama`
- Duration: `12 min` · Created: `Dec 02 2026` · Updated: `Dec 02 2026`
- Outcome: `succeeded` · Tokens: `45 210` / `12 880`
- Sanitized: `no`

## Goal

Set up auto-sync between two repositories and make sure pushes are not lost.

## What we did

- Confirmed the file was a valid JSON session export.
- Reviewed metadata (`info`): model, tokens, outcome `succeeded`.
- Split the session into three arcs — diagnosis, setup, verification.
- Wrote the sync configuration under `references/`.
- Produced the summary in two languages: `summary.ru.md` and `summary.en.md`.

## Key decisions

- Grouped by themes because the session covered three distinct phases.
- Did not use `--sanitize`: the project is private and contained no secrets.

## Still open / blockers

- Nothing failed: all tool calls completed successfully.

## Next steps

- Start a new session from the project and continue the setup.
- Re-sanitize the export if credentials ever show up.

## Files

- `session.json` — the raw session export.
- `summary.ru.md` — the Russian summary.
- `summary.en.md` — the English summary.
```

## Example: reading tool calls

Each tool call becomes a short line in the summary:

| Tool | What we record |
| --- | --- |
| `read` | File, line count, what it revealed |
| `write` | Path and a one-line description |
| `edit` | What changed (diff) |
| `shell` / `execute` | Command, output, exit code, whether it failed |
| `glob` / `grep` / `search` | What was found (paths, lines, names) |
| `question` | Open question and the chosen answer |
| `browser.tabs.open` | Which URL/file was opened |

## License

MIT
