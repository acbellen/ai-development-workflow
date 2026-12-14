# Review policy for a busy repo

Optional companion to [delivery.md](delivery.md). Delivery decides *how much process* a change gets (quick, standard, gated). This file decides *who reviews it, at what effort, how many rounds, and what evidence a merge needs* when many PRs compete for a few reviewers and limited quota. Install as `docs/ai/review-policy.md`; model choices stay in `docs/ai/vendors.md`.

## Review tiers

Every PR body states `Review tier: <tier> — <one-line reason>`. The Lead checks it; doubt moves a PR up.

| Tier | Covers | Reviewer | Rounds |
| ---- | ------ | -------- | ------ |
| **SENSITIVE** | Auth/2FA, permissions and tenant access, sanitising or untrusted input, money, personal data or SQL built from user criteria, migrations, public/unauthenticated endpoints, IAM/infra/deploy, the guard rules themselves | Strong code reviewer, high effort round 1 (see *Effort* for the riskiest kinds) | Max 3, then the same-seam stop. Delivery's gate allows one discovery and one verification automatically; a round 3 is delivery's "explicitly authorized additional focused verification" and follows its rules (human triage of the remaining blockers first, the blocked `round-2.md` moved aside, a fresh one at the current head) |
| **Behaviour** | Other backend behaviour: endpoints, queries, jobs, schedules, realtime, concurrency, caching, email rendering; frontend stores and services that change API calls or data flow | Strong code reviewer at medium, or the default reviewer when quota is short | Max 2 |
| **Skip** | Docs, plans, copy, CSS/layout and UI-only work with no store/API change, tests-only, mechanical changes, dependency bumps with green CI, local scripts not touching guards, hooks or secrets | No model review. Gate: fresh green CI at the head plus changed-area checks (and the UI lane's visual check for UI) | — |

A tier never overrides delivery's path: a change delivery routes to the gated path (for example a change to the workflow, its gate or evidence rules) still needs its review artifacts, whatever its tier.

Touching any file on the SENSITIVE list rules Skip out. A migration or criteria-SQL change goes in its own small PR at SENSITIVE; the feature PR keeps its own tier, unless the migration only makes sense with its code.

Tiers map onto delivery paths: Skip is usually *quick*, Behaviour *standard*, SENSITIVE *gated* or a narrow gated fix.

## Reviewer order

Write the order as roles; the concrete models live in `vendors.md` with a date (see [model-preferences.md](model-preferences.md)). One reviewer per code round: no second opinions, no shadow reviews running alongside. A shadow reviewer is useful for a short trial of a new reviewer; once the trial decides, end it.

- **Behaviour code:** the strong reviewer while its weekly use is under a set threshold (for example 60%). Above it: the default reviewer (high round 1, medium after), then the backup (high round 1, medium after).
- **SENSITIVE code:** the strong reviewer. Past a higher weekly threshold (for example 80%) only round 1 goes to it and later rounds go to the default reviewer. Its weekly limit reached, or the change can't go to it (independence): the default reviewer at high, then the backup at high. Its short-window limit means *wait*, not fall back.
- **Default reviewer unavailable:** its quota out means the backup at once, same brief; note the switch in the review comment. Never wait for the default's reset. For non-sensitive rounds only, a busy default-reviewer lock may also go to the backup.
- **Spec reviews:** the spec reviewer (high round 1, medium after), backup only when its quota is out; the backup's effort is set by the Lead by size and risk (high for sensitive or design-heavy specs).
- **Specialist reviews** (email deliverability, UI/UX, domain experts) run alongside the code review, never instead of it, and their reports go on the PR as comments.

**Independence wins over convenience.** The reviewer's model differs from every author of the change (the same model through another provider counts as the same). An artifact the strong planning model wrote that can't go to the strong reviewer goes to the next reviewer in the order, same brief.

## Effort

- SENSITIVE round 1: high. Rounds 2+: medium, on the fix commits only.
- **The riskiest kinds** (tenant isolation, auth/2FA/tokens, who gets sent to, money, destructive migrations): round 1 on the *strongest* reviewer model at *low* effort, while that vendor's weekly use is under the threshold the profile sets (otherwise as SENSITIVE). In a side-by-side test on one such change (2026-12-14), the strongest model at low effort found every blocker that the same model at high effort found, using much less of the allowance; a cheaper model at high effort also found them but rated one blocker as a should-fix. In that test, model strength mattered more than effort for judging severity.
- **High effort on the strongest model** only for very sensitive and complex work (a new auth or token scheme, the tenant-isolation core, money movement), on the Lead's call per task, with the reason written in the review comment.
- Behaviour on the strong reviewer: medium round 1; low for a fix-only round 2 or a change under about 100 lines. Fallback reviewers keep their own effort (high round 1, medium after).
- Never fast variants. Top effort settings only where the profile allows them for that vendor, and then only on the Lead's call.

## Running reviews

- **One review at a time per reviewer, across lanes.** Run every review call inside a per-vendor lock (for example `lockf -k locks/review-<vendor>.lock <command>`) in a background shell. Don't poll or retry; set the lane status to "waiting: review queue". Never hold a lock while waiting for a usage limit: wait first, then take the lock.
- **Close stdin** on non-interactive review CLIs (`</dev/null`) or they can hang silently. No output after 20 minutes means stuck: check it.
- **Log every review** through a thin wrapper that records session, PR or plan, round, tier, model, effort and the reviewed head sha (one JSON line per call). The board counts reviews and cost from it; the merge guard checks a marker against it.
- **Brief, not docs.** Every review prompt uses one brief file: goal, files, diff, the rules that apply, accepted residuals, checks run, and the shared components the changed files use (reviewers miss issues in files they are not shown). Never point a reviewer at process docs.
- **Round 2+** reviews only `<last reviewed sha>..HEAD` against the prior findings.
- **Batch:** checks green and all fixes committed before a round.
- **Every review posted on a PR is ready for an agent to act on.** Up top: reviewer, model, effort, round and the reviewed sha. Each finding has an id (B1 for blocking, S1 for should-fix), `file:line`, what is wrong, a concrete failure scenario, whether it happens in a normal flow, the expected fix and how to check it (a test or command). It ends with what the author does next (which ids to fix, which can wait as follow-ups, what the next round covers) and the verdict or marker line. No vague findings, and no local machine paths.

## What blocks

**Strict blockers** are only: a cross-tenant leak; an auth/2FA/token weakness; a wrong, duplicate or missing send; data loss; money; a crash, contract break or wrong result in a **normal** user or operator flow. Rare races and odd click sequences are should-fix: one follow-up issue per PR, queued at once, no extra round. The product or visual check runs **before** round 1, not after.

**Realistic goals.** Each plan states its goal, done-when and the normal flows in a few lines; very rare cases go to a *Later* list or a follow-up issue unless they hit the blocker list.

**Same seam twice: cut scope.** When round 2 finds another case on the same spot, don't run round 3. The same stop applies when each round finds a rarer compound failure of the same guarantee (the fault model is missing or too wide). The lane sends the options to the Lead, who accepts the residual with a follow-up issue or locks the edge case out (scope decisions; a residual that accepts material risk is the owner's decision, not the Lead's), or runs one more focused round under delivery's rules for an authorized extra verification (a further finding on the same seam then needs the scope cut, not another round), then logs "Lead decided X; veto by reopening" in the owner inbox. Residuals on the *Owner decides* list ([team.md](team.md)) go to the owner instead.

**Query timing.** A PR that adds or changes a query or index on the big tables puts `EXPLAIN (ANALYZE, BUFFERS)` (or the engine's equivalent) and the timing on staging-sized data in the PR body before round 1: a seeded throwaway database at staging row counts, or a read-only plan the owner runs from a paste-ready command. Work that runs per sync, inside a lock or in a request has a stated time budget, and the PR shows it holds. Missing timing blocks the merge. Reviewers reading SQL can't see row counts.

## Merge evidence

- **Merge only at the reviewed head with green CI.** A PR is ready when a comment names the current full head sha with a marker, `<Reviewer> CLEAN at <40-char sha>` (or `SKIP (<reason>) at <sha>` for Skip), and a fresh PR CI run at that head is green. A push hides the PR until markers name the new head.
- **Before posting a CLEAN marker from a review run**, check the logged review recorded that exact head sha; a run that couldn't read the head logs no sha and its marker is worthless. A SKIP marker has no run; it rests on the fresh green CI at that head.
- **Never post a marker for a sha that didn't pass.**
- **Clean integration merge carries the marker:** when merging the base branch in shows no conflict hunks (`git diff-tree --cc`) and the base's changes don't overlap the reviewed hunks, post `<Reviewer> CLEAN at <new sha> (carried: base merge)` without a new round. This carries a tier marker only; on delivery's gated path a base merge still needs the fresh tests and review its gate asks for.
- **The merge command pins the head:** `gh pr merge <N> --merge --match-head-commit <full sha>`, run as one command, so a late push can't slip in. Only the Lead merges, and only where a guard allows it (base is the integration branch, PR open and non-draft, marker present, checks green). Every other merge, and promotion to production, is the owner's.
- SENSITIVE PRs list the files to check by eye in the PR body.

## CI

- **Fewer runs.** Finish locally first: run the changed-area checks, fold late fixes in before the first push, aim for one CI run per PR. No refresh merge just because the base moved, unless the host shows a conflict.
- **CI queue gate** for self-hosted runners: before a push that starts the full CI, wait in a background shell until the queue is short (for example fewer than two queued runs) and your own PR has no run queued or in progress. Docs-only and web-only pushes can skip it if CI is path-filtered.
- **Rerun only for outside causes** (runner, cache, a flaky test that has its own issue), using the host's "rerun failed jobs", and say why in the merge ask. A rerun counts as fresh only if the base branch hasn't moved. Never rerun to get past a real failure.
- **Deploy gate:** if merges to the integration branch don't run CI themselves, the deploy job runs the full suite on the sha it ships and deploys only if it passes. A red deploy CI stops further merges until fixed.
- A new CI image goes to the owner as a pre-pull command first.
