# Operations: the owner inbox, human-only steps and guards

Optional companion to [team.md](team.md). These patterns keep unattended agents moving without letting them do the things only a human should. They are described as patterns; build the small scripts in whatever language your workspace uses. Install as `docs/ai/operations.md` or fold the parts you use into the workspace guide.

## The owner inbox

Whenever an agent needs the owner to decide, run a command, review, test, provide something, log in, or approve infrastructure, it records **one item per ask** in a single inbox the owner reads (a small local board, an issue label, a shared file). Asks left only in chat are lost.

An item has: the asking session, a kind (`decide`, `command`, `review`, `test`, `provide`, `login`, `infra`, `other`), a one-line title that starts with a verb, optional why, link, and a command file with its expected result and undo. Mark it **blocking** only when the agent has stopped until it is done.

- Each agent turn starts by listing its own open items. On "owner done", act, verify, then close the item with a note, or reopen it with the reason the check failed.
- "Decided X; veto by reopening" items record decisions taken under the decide-then-veto rule.
- PRs awaiting review or merge, permission prompts and blocked lanes should reach the board by themselves (from the review log, the CI host and session status), not by an agent remembering to post them.
- A status-only reply never ends with a question.

Board items for the owner use numbered steps, exact UI paths and copyable command blocks, so the owner can follow them top to bottom on a phone.

## Human-only steps

Do everything you can first. Then hand over a fenced block the owner can paste into their shell as-is:

- full absolute paths, nothing to fill in;
- a backup first when changing a file;
- no comments or backticks inside the block (they break some pastes);
- one line on what success looks like, and the undo command.

Verify the result yourself afterwards and record the item in the inbox with its command file. Interactive steps (a TUI menu, a login) give the exact keys and the expected screen.

## Production guard

Install a pre-tool hook in every agent host (and an adapter for each other CLI that supports hooks) that **blocks** by default:

- merging or approving PRs, except the one pinned merge form the guide allows into the integration branch;
- pushes to protected branches, plain force pushes, tag pushes, deleting remote branches;
- ssh/scp/rsync to servers; deploy, cloud and publish CLIs;
- repo settings changes;
- edits to the agent's own settings, hooks or the guard adapter.

If the guard blocks something a task needs, the agent stops and says so in its PR or report; it never works around the guard. Changes to the guard, hooks or settings are owner-merged. Servers stay read-only unless the owner explicitly says otherwise, and local copies of a project don't relax the repo's rules.

## Prompt-free commands

Unattended lanes must not stall on a permission prompt, so write commands the allow-list can match:

- PR and issue bodies and comments go through a file: write the body, then `gh pr comment <N> --body-file <file>` as a bare command. No `cd … &&`, no `VAR=…;` prefix, no inline multi-line `--body`.
- Use absolute paths instead of `cd`.
- Keep words that trigger ask-rules (for example "merge" when the guard watches `gh pr merge`) out of command text and file names that don't need them.

## Reference tools

Small, single-purpose helpers that made the workflow work. Each is a short script; none is required.

| Tool | Does |
| ---- | ---- |
| inbox `add/list/close/reopen` | The owner inbox above |
| `status-set` | Writes a lane's one-line status, next step and what it waits on for the board |
| `queue add` | Puts an issue on a lane's queue so nothing sits unassigned |
| `<vendor>-logged` | Wraps each review CLI: adds round/tier/PR flags, records model, effort and head sha, enforces read-only mode |
| `<vendor>-wait` | Sleeps until the vendor's limit resets (plus a minute); exits non-zero if no reset time is known |
| `ci-gate` | Waits until the CI queue is short and the PR has no run in flight; fails closed |
| `scratch-up/down` | Starts and stops a throwaway full stack on reserved ports from a worktree, one at a time, health-checked |
| board | A local page showing lanes, status, the inbox, open PRs with markers, the queue, review counts and limits |
| limit watcher | Notices a cleared limit and tells the Lead to resume lanes |

Keep a ports file as the single source of truth for local ports (one block per project, fixed offsets for web, API, workers and metrics) and never hard-code a port in scripts.
