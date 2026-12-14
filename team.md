# Running several agents at once

Optional. Use this when one human owner runs several long-lived agent sessions on the same project at the same time. A single session doing one task at a time needs only [delivery.md](delivery.md). Review routing and merge evidence for multi-agent work are in [review-policy.md](review-policy.md); the owner inbox, human-only steps and the production guard are in [operations.md](operations.md).

Install as `docs/ai/team.md` (or a section of a workspace-level guide above several repos). Keep one source of truth: the repo's root guide points here, and a repo's own guide wins over a workspace guide.

## Roles

- **Owner:** the human. Decides product questions, money, security residuals, production and anything listed under *Owner decides* below. Reads one inbox, not every chat.
- **Lead:** one session that sequences work, picks which lane takes each task, assigns shared resources (migration numbers, preview ports, scratch environments), writes owner rules into the guide **once**, settles cross-lane conflicts and lands merges the guide allows. The Lead writes no feature code.
- **Lanes:** one session per area. A lane owns its files and decisions; other lanes ask it instead of editing its area. Session names start with the lane name so the board, logs and messages line up.

Typical lanes; keep only the ones the project needs:

| Lane | Owns | Never |
| ---- | ---- | ----- |
| Lead | Sequencing, shared-resource numbers, merge asks, owner rules, conflicts | Feature code |
| Builder (one per area) | One plan step at a time in its own worktree | Shared infrastructure; another builder's branch |
| UI | UI patterns doc, polish PRs, the visual check before other lanes' merge asks | Backend code |
| Infra | CI, deploy and cloud config, as PRs; every cloud change goes to the owner as a paste-ready command | Applying anything |
| Ops tooling | Local scripts, the board, ports | Product repos |
| Data | Record fixes on request: dry-run count, backup, checked transaction, changelog | Code, schema, production |
| Docs | Operator guide, tracking merged UI work | Changing app behaviour to suit the docs |

Each lane gets a short brief file (`.ai/brief-<session>.md` in the workspace): goal, sources to read, hard rules, done-when. The brief is the lane's only context at start; write it like a handover to a peer.

## Lane rules

1. **One task per lane.** The next task starts only when the previous one reaches its merge ask or is parked on an owner decision, and on the Lead's go.
2. **Cap active lanes.** Set a number (three is a sound default: two builders plus one UI or docs lane) and change it only on the owner's say, with a date and an end condition. More lanes than the reviewers, CI and the owner's attention can serve produce queues, not throughput.
3. **Never stall on a question.** Lanes often run unattended. No lane sends a command that would hit a permission prompt. When a decision is needed, pick the recommended option, carry on, and post it to the owner inbox as "Decided X; veto by reopening" (not blocking). Only the *Owner decides* list waits.
4. **Owner decides** (the list is short on purpose): a residual that leaks data across tenants, weakens auth/2FA or token checks, sends to the wrong recipients, or loses money; destructive migrations; production changes; anything the Lead is unsure about.
5. **Queue every issue at once.** A bug, follow-up or review finding filed as an issue goes on some lane's queue the same turn. An issue nobody has queued is a gap; the board should show that count as zero.
6. **Rules travel by file.** The Lead writes an owner rule into the guide (or memory) and sends one message pointing at it. Nobody re-broadcasts rules in chat, so there is one copy to keep current.
7. **Handoffs go to the Lead**, as a note in the worktree's `.ai/` (state, next steps, open ids, under about 8 KB). A lane picking up work reads the note, not the old conversation.
8. **Dated claims.** Every status, hold or decision in the guide, memory or a handoff note carries its date; never "currently" or "now". On change, add a dated line and mark the old one superseded in the same edit. Rules that read the same any day carry no date.
9. **Bulletin on every step change** (started, review round, waiting, merge ask, idle) with a one-line status command the board reads. A status line is not an ask.
10. **Worktrees.** Every builder works in its own worktree off the integration branch. Before removing a worktree, check no live lane's handoff note or board entry names it.
11. **Single-owner resources.** The main dev ports, local database migrations (one migration author per database; the Lead hands out numbers), shared caches (no flush), and the shared env files each have one owner. Previews and scratch stacks get their own ports, assigned by the Lead, one at a time.
12. **Retros become fixes.** When something goes wrong, the Lead writes the fix into a rule, script or check. Changes to rules, permissions or repo settings go to the owner first as a decision.

## Spending tokens and limits

- **Message the Lead only for a merge ask, a decision, a blocker or a handoff.** Progress ("CI running", "round 2 started") goes on the status line. Over one measured five-day stretch, the Lead's token use was mostly spent relaying progress messages, because every turn re-reads a long context.
- **The lane plans, decides and checks; sub-agents do the mechanical work.** Hand each task a cheaper model can do (one task of a reviewed plan, tests, lint fixes, log extraction, searches, docs) to a sub-agent with a tight brief; read the diff and check output before committing. The lane's own context stays small.
- **Sub-agent briefs say: run checks in the foreground, never wait on your own background shell.** A lane waiting on a sub-agent sets a fallback wake-up (30 minutes is reasonable) and takes the work over if no report arrives. The Lead pings a working lane with no commit or status change for two hours.
- **Wait, don't poll.** Wait on CI or a review in one background wait. An idle lane stops its own watchers.
- **Usage limits: wait, don't fall back.** When a vendor's short-window limit is hit, pause only that call, do the other steps or the next queued task, and resume at reset plus a minute. Never hold a review lock while waiting for a limit. Exceptions are written per reviewer in the profile: a reviewer on a personal quota may switch to its backup at once instead of waiting. Weekly limits follow each reviewer's thresholds in the reviewer order ([review-policy.md](review-policy.md)), never a weaker check.
- **Resume after a limit.** The Lead keeps a limit watcher; when the limit clears it resumes itself and tells every lane that had a task. A lane that hears "limit cleared: resume" picks up from its handoff note without asking.
- **Fresh starts at task boundaries:** update the handoff note, stop every background shell and server you started, then start clean. Never reset a lane with a review round or merge pending. The owner can pause fresh starts (for example when nobody can reset sessions overnight); while paused, lanes still update the note and stop their shells, then go straight on and let auto-compaction handle context, until the owner lifts the pause.

## Sub-agent tiers

Write the models as roles in `docs/ai/vendors.md`; [model-preferences.md](model-preferences.md) has the reference project's choices.

| Role | Use for | Not for |
| ---- | ------- | ------- |
| Strong model | Plans, specs, design choices, review-finding decisions, the self-review before a merge ask, anything sensitive, concurrency and ordering bugs | Mechanical edits it could hand off |
| Mid model | One task of a reviewed plan, mechanical work, UI per the patterns doc, tests, lint, read-only research, docs. Redo on the strong model after two failures, if sensitive, or on a reviewer blocker | Sensitive work, final decisions |
| Small model | Find-and-report lookups, extracting a failure from a log. Check its result | Code, facts the plan relies on, sensitive work |
| Escalation | One diagnosis when the same-seam stop fires, a pre-code review of core schemas, permissions, auth or untrusted-input parsers, a race or flaky test after the strong model failed twice. One per task (a second needs an owner decision), on the strongest model at low effort; high effort only for very sensitive and complex work, on the Lead's call | Implementation, routine review, a merge gate |

Effort: low for the small model and mechanical mid-model tasks, medium for mid-model implementation, high only for strong-model plans, review decisions and sensitive work. Every report names each sub-agent's model.

### Sub-agent brief template

```
Repo: <folder>   Worktree: <path>   Branch: <name>
Goal: <one sentence>        Done when: <observable result>
Read first: <repo>/AGENTS.md (+ the docs it names)
Touch only: <files/dirs>    Don't: edit env files, write to shared DBs, start/stop shared services
Checks: <exact commands>, run in the foreground
Report: diff summary, what you verified and how, what you did NOT verify
```

## Mockups for the owner

Mockups for the owner go out as shareable pages (whatever document host the team uses), linked from the inbox item. A wall of text in chat is not a review request.
