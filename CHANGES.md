# What changed and why

## 2026-12-14: running several agents on one project

The bundle was written for one session adding a feature to an existing repo. A project that adopted it then ran a Lead session plus several lane sessions for weeks, with one human owner reviewing PRs and answering a single inbox. These practices came out of that and are now part of the bundle as optional companions. `delivery.md` and the gate are unchanged: one run still follows quick, standard or gated.

New files: [team.md](team.md) (roles, lanes, lane rules, token and limit handling, sub-agent tiers), [review-policy.md](review-policy.md) (tiers, reviewer order, effort, locks, blockers, merge evidence, CI), [operations.md](operations.md) (owner inbox, human-only steps, production guard, prompt-free commands, reference tools).

| Practice | Replaces or adds | Why |
| -------- | ---------------- | --- |
| Lead plus lanes with owned areas | Adds | One session per area stops two agents editing the same files and gives every decision one owner |
| One task per lane, capped number of active lanes | Adds | Throughput was limited by reviewers, CI and the owner, not by agents; more lanes made queues |
| Decide-then-veto | Replaces "ask for consequential decisions" for routine ones | Lanes run unattended; an open question stopped work for hours. A short owner-decides list still waits |
| Queue every issue at once | Adds | Follow-ups filed but not assigned were silently lost |
| Rules travel by file; dated claims | Adds | Chat copies of rules drifted; undated holds kept blocking work after they lapsed |
| Handoff notes to the Lead | Adds | A lane resumes from an 8 KB note instead of a long conversation |
| Review tiers SENSITIVE / Behaviour / Skip | Adds, alongside quick/standard/gated | Delivery depth and reviewer choice are different questions; tiers spend the strong reviewer only where it matters |
| Cost-aware reviewer order with backups, one reviewer per round | Replaces a single code-review route | One allowance couldn't serve every lane. Shadow reviews were a trial device for adopting a new reviewer and ended once it was adopted |
| Strongest model at low effort for round 1 of the riskiest changes | Adds | Side-by-side test: same blockers as high effort at roughly 40% of the cost; a cheaper model at high effort under-rated one |
| Per-vendor review locks; logged reviews | Adds | Parallel calls to one vendor hit limits and hung; the log lets a guard check that a marker has a real review behind it |
| Head-sha markers; merge pinned to the reviewed head with green CI | Adds | A push after review must not merge unreviewed |
| Strict-blocker definition; rare cases become follow-ups | Replaces open-ended "blocking" | Rounds kept growing on rare races; the list ties blocking to real harm in normal flows |
| Round caps and the same-seam stop | Tightens delivery's bounded review | A third finding on the same spot means the design or scope is wrong, not that another round will fix it |
| Query-timing evidence on big tables | Adds | Reviewers reading SQL can't see row counts; slow queries passed review |
| Owner inbox with paste-ready human steps | Replaces asks in chat | Chat asks were missed; paste blocks with success line and undo let the owner act from a phone |
| Production guard hook | Adds | Agents must not merge, push to protected branches, deploy or edit their own settings, whatever a prompt says |
| Prompt-free command forms | Adds | Unattended lanes stalled on permission prompts triggered by inline bodies and chained commands |
| Message the Lead only for merge, decision, blocker, handoff; sub-agents for mechanical work | Adds | Relayed progress messages were most of the Lead's token use |
| Limits: wait for the reset, don't fall back; resume lanes after | Adds | Falling back on a short-window limit traded a short wait for a weaker review |
| Fewer CI runs; CI queue gate; reruns only for outside causes | Adds | Self-hosted runners overloaded; refresh merges and late fixes tripled runs per PR |
| Default profile = the reference project's routes, written as roles with dated ids; account thresholds split out | Replaces the unresolved generic table and the old personal example | A new project starts from routes that have been used for weeks; vendors change, so the roles and their order are what carries over |

Kept as they were: quick/standard/gated routing, the evidence gate and its artifact contract, author/reviewer independence, the improvement loop, and the optional harness.
