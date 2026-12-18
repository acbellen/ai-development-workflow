# What changed and why

## 2026-12-18: a prompt to build the agent board

New file: [prompts/agent-board.md](prompts/agent-board.md).

| Practice | Replaces or adds | Why |
| -------- | ---------------- | --- |
| Ready-to-paste prompt for a local agent board (inbox plus agent status) | Adds | `operations.md` describes the inbox and the board but ships no board, so a team adopting the bundle had nowhere to start. A prompt keeps the bundle dependency-free and lets each team build it in the language it already uses |

## 2026-12-14: running several agents on one project

The bundle was written for one session adding a feature to an existing repo. A project that adopted it then ran a Lead session plus several lane sessions for weeks, with one human owner reviewing PRs and answering a single inbox. These practices came out of that. Each reason below is either something the project recorded at the time or, where nothing was measured, the design reason, worded as such and are now part of the bundle as optional companions. `delivery.md` and the gate are unchanged: one run still follows quick, standard or gated.

New files: [team.md](team.md) (roles, lanes, lane rules, token and limit handling, sub-agent tiers), [review-policy.md](review-policy.md) (tiers, reviewer order, effort, locks, blockers, merge evidence, CI), [operations.md](operations.md) (owner inbox, human-only steps, production guard, prompt-free commands, reference tools).

| Practice | Replaces or adds | Why |
| -------- | ---------------- | --- |
| Lead plus lanes with owned areas | Adds | One session per area stops two agents editing the same files and gives every decision one owner |
| One task per lane, capped number of active lanes | Adds | The cap was raised and lowered with the owner's usage window and the CI runner's capacity; each lane adds review, CI and owner load |
| Decide-then-veto | Replaces "ask for consequential decisions" for routine ones | Lanes run unattended; an open question stopped work for hours. A short owner-decides list still waits |
| Queue every issue at once | Adds | The owner wants every pending item visible on one plan, none unassigned |
| Rules travel by file; dated claims | Adds | One written copy of each rule; a date shows whether a hold or decision still applies |
| Handoff notes to the Lead | Adds | A lane resumes from an 8 KB note instead of a long conversation |
| Review tiers SENSITIVE / Behaviour / Skip | Adds, alongside quick/standard/gated | Delivery depth and reviewer choice are different questions; tiers spend the strong reviewer only where it matters |
| Cost-aware reviewer order with backups, one reviewer per round | Replaces a single code-review route | One allowance couldn't serve every lane. Shadow reviews were used for a short trial of a new reviewer and ended once it was adopted |
| Strongest model at low effort for round 1 of the riskiest changes | Adds | Side-by-side test: same blockers as high effort, using much less of the allowance; a cheaper model at high effort under-rated one |
| Agent-ready review reports: ids, file:line, expected fix, how to check, author's next steps | Adds | The next step after a review is often an agent's; a report it can act on without asking saves a round trip |
| Per-vendor review locks; logged reviews | Adds | Locks keep one review per vendor at a time, so lanes don't compete for one vendor's limits. A marker posted for a review that never read the head was caught only because the merge guard checks the log |
| Head-sha markers; merge pinned to the reviewed head with green CI | Adds | Moving a branch while a reviewer was reading it invalidated the review; a push after review must not merge unreviewed |
| Strict-blocker definition; rare cases become follow-ups | Replaces open-ended "blocking" | Long runs of review rounds and follow-up issues took a lane's time away from the main work; the list ties blocking to real harm in normal flows |
| Round caps and the same-seam stop | Works inside delivery's bounded review (a round 3 is its authorized extra verification) | A third finding on the same spot means the design or scope is wrong, not that another round will fix it |
| Query-timing evidence on big tables | Adds | A correct, indexed query passed review but took minutes on real data and stalled a sync; reviews checked correctness, never size |
| Owner inbox with paste-ready human steps | Replaces asks in chat | Asks got lost in chat scrollback; paste blocks with a success line and undo let the owner act from a phone |
| Production guard hook | Adds | Agents must not push to protected branches, deploy, edit their own settings or merge outside the one pinned merge the guard allows the Lead, whatever a prompt says |
| Prompt-free command forms | Adds | A permission prompt in an unattended lane stops it, unseen, until the owner looks |
| Message the Lead only for merge, decision, blocker, handoff; sub-agents for mechanical work | Adds | Over five days, most of the Lead's token use went on relaying progress messages |
| Limits: wait for the reset, don't fall back (except where the profile names a reviewer that switches at once); resume lanes after | Adds | A short-window limit clears within hours; falling back would trade that wait for a different, often weaker, reviewer |
| Fewer CI runs; CI queue gate; reruns only for outside causes | Adds | The self-hosted runner was overloaded; one PR took three runs from a catch-up merge and a late fix |
| Default profile = the reference project's routes, written as roles with dated ids; account thresholds split out | Replaces the unresolved generic table and the old personal example | A new project starts from routes in daily use; vendors change, so the roles and their order are what carries over |

Kept as they were: quick/standard/gated routing, the evidence gate and its artifact contract, author/reviewer independence, the improvement loop, and the optional harness.
