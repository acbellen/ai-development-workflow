# Prompt: build a local agent board

When several agent sessions work on one project, the human needs two things in one place: **what is waiting on me**, and **what each agent is doing**. Paste the prompt below into your coding agent to build a small board on your own machine. It needs no login, no cloud and no database server.

See [operations.md](../operations.md) for how the inbox is used day to day.

## The prompt

```text
Build a small, locally hosted "agent board" for this machine. It has two parts:
an inbox of things the human must do, and a one-line status per agent.

Shape
- Localhost only: bind the web page to 127.0.0.1, never 0.0.0.0. No login,
  no cloud services, no external calls.
- Storage: plain files (one JSON file per item) or one SQLite file, in a data
  folder outside any project repository. Pick one and say why.
- A tiny CLI is the only way to write. The page is read-only.
- One page that refreshes itself every 10-15 seconds. No build step and no
  framework: a single script using only the standard library of the language
  the project already uses (Python or Node are fine).

1. Inbox (left side of the page)
- Command: inbox add --from <agent> --kind <kind> --title "<verb first>"
  [--why "<one or two lines>"] [--link <url>] [--blocking]
- Kinds: decide, approve/merge, run a command, review, provide.
- Each item has: id, kind, title, why, link, from (agent name), blocking flag,
  created time, status, and a history of notes.
- Status flow: open -> done (the human marks it done on the page or with
  `inbox done <id>`) -> closed (the agent that asked verifies the result and
  runs `inbox close <id> --from <agent> --note "<what it checked>"`).
  If the check fails: `inbox reopen <id> --from <agent> --note "<why>"`.
- Decisions an agent took on its own are listed for veto: kind decide, title
  "Decided <X>; veto by reopening", not blocking.
- `inbox list [--from <agent>] [--status open|done|closed]` prints a short table.
- The page shows open and done items: blocking first, then oldest first. Each
  row shows a kind chip, the title, the age (for example "3h"), a blocking
  flag, who asked, and the link.

2. Agent status (right side of the page)
- Command: status set --from <agent> "<doing, plain words>"
  [--next "<next step>"] [--waiting "<who or what>"]
- One line per agent: name, doing, next, waiting on, last updated.
- Mark an agent "stale" when its line has not changed for a set time
  (default 2 hours, configurable).
- `status list` prints the same lines in the terminal.

Safety
- Never store secrets: refuse a title, why or note that looks like a key,
  a token or a password (for example long random strings, "sk-", "ghp_",
  "AKIA", "BEGIN PRIVATE KEY"), and say why.
- Escape all text on the page; never render item text as HTML.
- Writes only through the CLI. The page has a single "mark done" action, sent
  as a POST to 127.0.0.1 only.
- File writes are atomic (write a temp file, then rename), so two agents writing
  at once never corrupt the store.

Deliver
- The script(s), a README with the commands, and one example per command.
- A start command that runs the page in the background and prints its URL,
  and a stop command that stops only that process.
- A few tests: add, list, done, close, reopen, stale detection, secret refusal,
  and the bind address.
- Run the tests and report what passed. Do not install packages globally,
  change shell profiles or open firewall ports.
```

## After it is built

Tell every agent, in your instruction file:

- Record every ask for the human as one inbox item; asks left only in chat are lost.
- Start each turn with `inbox list --from <your name>`; on a done item, verify it and close or reopen it.
- Update your status line at every step change (started, review round, waiting, ready to merge, idle).
- Never stall on a question: decide, carry on, and post "Decided X; veto by reopening".
