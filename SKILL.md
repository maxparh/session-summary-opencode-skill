---
name: Session Summary
description: Turn a raw OpenCode session JSON export into a short, human-readable Markdown summary that the user can read and that doubles as a hand-off note to resume the conversation in a fresh session.
metadata:
  opencode/autoinvoke: false
---

# Skill: Session Summary

You receive a `.json` file that is an **export of an OpenCode session**
(produced with `opencode session export <sessionID> [--sanitize]`). Your job is
to read it, understand what happened, and write a **concise Markdown summary** in
two files — one in Russian, one in English — so the person can skim it and, if
they want, hand it back to a new session to continue where things left off.

The summary is a *digest*, not a transcript. Keep it short: the reader should be
able to stop after a minute and still know the goal, what was done, what is still
open, and what to do next.

## Where to write the summary files

Write the two summary files into the **working directory of the session** — that
is the `info.location.directory` from the export (the project folder the session
ran in), its root. Put them there so they can be opened with a click:

- `summary.ru.md` — Russian
- `summary.en.md` — English

Do **not** put them under the skills directory or any other location: only files
inside the session's working directory can be shown to the person with
`browser.tabs.open`. If the export's directory is unknown, ask the person which
folder to use, or create the export from the current working directory so its
directory is the one you already know.

If the export was sanitized, the written files are sanitized too — say so in the
summary headers.

## When to apply

- The person gives you a `.json` session export and asks for a summary / a
  "what did we do?" recap / a note to continue later.
- You are resuming work and want to compress a long session into a hand-off.

## When not to apply

- You already have the session loaded in the current conversation — just answer
  naturally, do not run the export-and-summarize ritual.
- The request is a narrow question about one message — read that message and
  answer it directly.

---

## Step 0. Fix the context

1. Confirm the file is the export and is valid JSON. Read its first ~60 lines.
   If it does not start with `{`, tell the person how to get one:
   ```text
   opencode session export <sessionID> > session.json
   ```
   List available sessions first with `opencode session list --format json`
   and pick the right ID.
2. Note the working directory the person is in and whether the export was
   produced with `--sanitize` (sensitive data redacted). This affects what you
   say about tools, files, and credentials.
3. Record three facts up front:
   - **Session id** — `info.id`.
   - **Scope** — `info.location.directory` (the project/directory the session ran
     in) and `info.projectID`.
   - **Volume** — how many messages and roughly how much text. This tells you how
     much time to spend reading.

## Step 1. Read the session metadata (`info`)

These fields give you the frame without reading every message:

| Field | Meaning |
| --- | --- |
| `info.id` | Session identifier |
| `info.title` | Human-readable title |
| `info.agent` | Agent that ran the session |
| `info.model.id`, `info.model.providerID`, `info.model.variant` | Model used |
| `info.cost`, `info.tokens.input/output/reasoning` | Work done / tokens |
| `info.outcome` | `succeeded` / `failed` / `interrupted` |
| `info.time.created`, `.updated`, `.busy`, `.idle`, `.viewed` | Timestamps (ms epoch) |
| `info.permissions` | Permission grants/denials during the session |

Convert the epoch-millisecond timestamps to a human-friendly date/time.

## Step 2. Walk the messages

Go through `messages` in order. Message objects carry a `type`:

- **`user`** — has `text` (the prompt) and optional `files`/`agents`
  attachments. This is what the person asked for.
- **`assistant`** — has `content`, an array of parts, plus `finish`
  (`tool-calls`, `stop`, ...) and its own `tokens`/`cost`.
- **`idle`** — a session lifecycle event; skip it.

For each **assistant** turn, read its parts in order:

1. **`reasoning`** part (`{ type:"reasoning", text }`) — the model's private
   thinking. Use it to understand *why* it chose a path, but do not quote it
   verbatim; fold it into the narrative.
2. **`text`** part (`{ type:"text", text }`) — what the model said to the person.
3. **`tool`** part (`{ type:"tool", id, name, state, time }`) — an action taken.
   The important bits are `state.status` (`completed` / `failed`), `state.input`
   (what was requested), and `state.content` (the result, when present). See
   "Reading tool calls" below for what each tool means.
4. **`skill`** part (`{ type:"skill", metadata:{name,directory} }`) — a skill the
   model loaded; note the skill name if it mattered.

Do **not** copy messages verbatim. Extract, in order:

- the person's request,
- the model's plan and decisions,
- each action (tool call) and its outcome,
- anything unresolved (errors, refusals, open questions).

For a long session, work in *themes* instead of message-by-message: group the
turns into a few logical arcs (e.g. "diagnosis", "implementation", "verification")
and summarize each arc.

### Reading tool calls

Interpret each tool by its `name`:

- `read` — file read. `state.content[0].text` starts with `Read file <path>
  lines 1-N`. Summarize: file, size in lines, and (if it was meaningful) what it
  revealed.
- `write` — `state.content[0].text` is the full file content that was written.
  Record the path and, briefly, what the file is.
- `edit` — `state.content[0].text` is a diff. Summarize what changed.
- `shell` / `execute` — `state.content` is one entry per output chunk; each has
  `type:"text"` and `type:"error"` entries. `state.metadata.exit` is the exit
  code. Record the command, its output (summarized), and whether it failed.
- `glob` / `grep` / `search` / `skill` — information-gathering tools. Record what
  they found (paths, matching lines, skill names), summarized.
- `question` — the model asked the person something. `state.input.questions` holds
  the question and the offered options. Note it as an **open decision** and, when
  the transcript shows the person's answer (the following `user` message with
  `answers`), record the chosen option.
- `browser.tabs.open` — a URL or a workspace file path was opened. Note which.
- `opencode.session.*` — session management (rename, move, continue). Record the
  effect.

If an important tool call has `state.status:"failed"`, flag the failure explicitly.
Never invent results that are not in the export.

## Step 3. Synthesize

Before writing, form a one-line mental model of the session: **goal → what was
done → what is still open → what to do next.** Make sure the two summary files
carry the same facts; only the language differs.

---

## Step 4. Write the two summary files

Produce two Markdown files side by side:

- `summary.ru.md` — Russian
- `summary.en.md` — English

Use the templates in `references/summary.ru.md` and `references/summary.en.md`.
The structure is identical in both; only the prose changes.

### Always expose the files as clickable hyperlinks (required)

At the **very end** of the task you must not just create the files — you must also
present them to the person as clickable links so they can open them with one
click. Do this with the `browser` tool:

```text
tools.browser.tabs.open({ path: "<working-dir>/summary.ru.md" })
tools.browser.tabs.open({ path: "<working-dir>/summary.en.md" })
```

That shows each file in the app's file panel as a clickable item; the person can
then open it directly. Requirements:

- The path is the **absolute path** of the written file inside the session's
  working directory.
- If the session's working directory is not the current one, use the absolute
  path from the export (`info.location.directory`), not the current folder.
- Open **both** files. If the person asked for only one, open that one, and
  mention the other so they can open it if they want.
- The target must be inside the working directory — otherwise `browser.tabs.open`
  will not be able to show it.

In your final message, also write the two paths as plain Markdown links so the
person can open them in their editor too:

```markdown
- 📄 [summary.ru.md](<working-dir>/summary.ru.md)
- 📄 [summary.en.md](<working-dir>/summary.en.md)
```

### Output format

```markdown
# <Short title of the session>

- Session: `ses_XXXX`
- Project: <directory>
- Agent / model: <agent> / <provider/model>
- Duration: <busy time> · Created: <created> · Updated: <updated>
- Outcome: <outcome> · Tokens: <input> / <output>
- Sanitized: <yes|no>

## Goal

<One or two sentences: what the person wanted.>

## What we did

<Short, chronological bullet list of the main actions and their results.>

## Key decisions

<Notable choices, questions asked, and the answers chosen.>

## Still open / blockers

<Errors, unresolved items, open questions, failed tool calls.>

## Next steps

<Concrete things to do next in a new session.>

## Files

<Main files created or changed, with one-line descriptions.>
```

Keep every section tight. Prefer a few well-chosen bullets over long prose.

## Advanced handling

- **Large sessions.** Do not read every message. First skim `info` and the
  `user` messages to learn the goal, then read the assistant turns that produced
  the most important tool calls. Read full file contents (`write`/`edit`) only
  when they are central to the summary.
- **Multiple themes.** When the session wanders across topics, split
  "What we did" into sub-headings (diagnosis, implementation, verification) so the
  reader can navigate.
- **Decisions vs. actions.** A *decision* is a choice the model made or the person
  picked (often surfaced by a `question` tool call). An *action* is a concrete
  change to the world (file written, command run). Keep them separate.
- **Accuracy.** Only state outcomes you can see in the export. If the export was
  sanitized, say so and do not fabricate redacted details.
- **No export available.** If the person points you at a session but no file is
  present, generate one with `opencode session export <sessionID> > session.json`
  (add `--sanitize` if they want secrets removed), then summarize.

## Privacy and redaction

- Do not paste sensitive content (credentials, tokens, personal data) into the
  summary. If the export is not sanitized, redact secrets before summarizing.
- Treat prompts, file contents, and diagnostics as private unless the person
  explicitly asks to keep them.

## Notes

- OpenCode session exports come from the CLI:
  `opencode session export <sessionID> [--sanitize]`.
- The export is `{ info, messages }`: `info` is session metadata, `messages` is
  the ordered conversation (user / assistant / idle). Assistant turns hold
  `content` parts: `reasoning`, `text`, `tool`, and `skill`.
- This skill is a utility — load it explicitly when you have an export to turn
  into a summary, and skip the ritual when the session is already in front of
  you.
