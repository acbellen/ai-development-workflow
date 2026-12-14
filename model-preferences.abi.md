# Abi's model preferences — optional example

This is my personal starting point, separate from the workflow's general rules. Select it explicitly or edit [model-preferences.md](model-preferences.md) for your own setup. The generic profile's identity, fallback, and measurement rules apply here too.

These names describe preferences carried over from my working setup, not verified current availability, exact invocation ids, pricing, or benchmark rankings. Resolve actual models and account access when used, and record them in the target repo's `docs/ai/vendors.md`.

## Roles (as of 2026-12-14)

Swap any vendor for your own; the roles and the order are the part worth keeping. Review tiers and the reviewer order are defined in [review-policy.md](review-policy.md).

| Role | My route | Effort / when |
| ---- | -------- | ------------- |
| Orchestration, planning, lane sessions | Claude Opus | All lanes stay on the strong model; they hand mechanical work to sub-agents |
| Mid sub-agent | Claude Sonnet | One task of a reviewed plan, tests, docs, research; medium effort for implementation, low for mechanical work |
| Small sub-agent | Claude Haiku | Find-and-report lookups only |
| Implementation, default lane | Composer via Cursor (standard, not `-fast`) | Mechanical tasks with a decisive check |
| Implementation, stronger lane | Claude sub-agent in the same worktree: Sonnet, Opus when the plan flags the task as hard | The riskiest task, design judgment, cross-cutting change |
| Spec reviewer | Gemini (Neon) | High round 1, medium after. Backup: Grok 4.7 |
| Default code reviewer (non-sensitive) | Gemini (Neon) | High round 1, medium after. Backup at once when its quota is out or its lock is busy: Grok 4.7 |
| Strong code reviewer, Behaviour tier | Codex Sol | Medium round 1; low for a fix-only round or a change under ~100 lines. Only while Codex weekly use is under 60%; above that, the default reviewer |
| Strong code reviewer, SENSITIVE | Codex Sol | High round 1, medium for rounds 2+ |
| Riskiest kinds, round 1 | Codex Astra | **Low** effort. High only for very sensitive and complex work, on the Lead's call |
| Escalation | Codex Astra low; Fable when Astra can't settle it | One per task |
| Specialist reviewers | Claude sub-agents (email deliverability, UI/UX, domain expert), non-author model | Alongside the code review, posted on the PR |

Above 80% of Codex weekly use, only SENSITIVE round 1 goes to Codex; at 100%, SENSITIVE goes to Gemini high, then Grok high. A short-window limit on any vendor means wait for the reset, never a fallback.

Why these: Composer and Gemini run on separate allowances from the Codex pool, so routine work doesn't spend the quota the riskiest reviews need. The Astra-low choice comes from a side-by-side test described in review-policy.md. These are account-specific reasons, not claims that a vendor is universally cheapest or best.

## Earlier choices, kept for comparison

Before 2026-12-07: Grok for spec review, Codex for all code review, Composer as the default implementer. Code review moved to a tiered order once many lanes competed for one Codex allowance; spec review moved to Gemini on 2026-12-10 after a trial, keeping Grok as the backup.

## Independence

For an Opus-authored artifact, I select a non-Opus reviewer. If both Opus and another fallback authored it, the reviewer must differ from both. Independence wins over "the best reviewer for this kind of change": an Opus-written concurrency fix that can't go to the strong reviewer goes to the next reviewer in the order. A role name is not an identity; I keep the actual cumulative authors in state and verify which model reviewed the work.

## My plugins

The workflow requires no plugin, and the shared procedure never depends on one. I run it with three Claude Code plugins, and the bundle names them where that is useful, so you can see exactly what is in play:

| Plugin | Where I use it | What it contributes |
| ------ | -------------- | ------------------- |
| superpowers | Claude Code | Process skills. Quick and standard work skips its interviews, design pauses, and blanket TDD, as the delivery guide states. Gated planning may use its planning skills inside the plan step. The implementer brief preloads `systematic-debugging` and `verification-before-completion`; without the plugin those entries are skipped and the brief's own rules apply. When I triage spec or code findings, I apply `receiving-code-review`: verify each finding against the code before acting, and decline with reasoning when it is wrong. |
| context7 | Claude Code, Codex, Cursor | Current library documentation on demand, so plans and implementation check real API behavior rather than training memory. |
| ponytail | Claude Code and Codex through hooks; Cursor through rules | A minimal-solution stance: reuse before writing, standard library before a dependency, the smallest correct change. It shapes what gets built, not the delivery procedure. |

Quick edits do not dispatch this roster. The plan assigns a lane per task, so the stronger lane is chosen up front where it reduces repair cycles rather than after a failed round. I compare total cost and human effort per accepted change rather than assuming the lowest-cost implementation call wins. These choices are meant to be revisited, not treated as universal rules.

## How I want to be asked and handed off to

These cover how the session talks to me. They do not change the delivery procedure.

- **Anything that needs my answer goes in a numbered list.** That includes questions, decisions, and confirmations. Each gets its own item, so I can reply to each one by number. This applies whenever there is more than one, and to anything the run is waiting on.
- **Anything I must run myself comes as numbered steps.** That means sudo, a login or credential only I hold, or a step in a GUI or account. Each step gives the exact command or action, what I should see when it works, and what to send back if I see something else. I should be able to follow the steps top to bottom without waiting on another reply.
- **The session runs what it can run itself.** It hands me only the steps that need me.
- **Don't stop to ask what you can decide.** Pick the recommended option, carry on, and post the decision to my inbox for veto. Wait only for the owner-decides list in [team.md](team.md).
- **Brief replies.** Status goes on the board; chat replies are short.

For these to take effect, they belong in instructions the interactive session always loads, such as a user-level instruction file. Copying them into `vendors.md` alone is not enough.
