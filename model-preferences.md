# Model preferences — default profile

Copy/adapt this profile into the target repo's `docs/ai/vendors.md`. These are editable operator settings, separate from the shared workflow. The routes below are the ones the reference project uses (as of 2026-12-14); keep the roles and the order, and swap any vendor you don't have for one you can verify. Existing user preferences win. Account-specific limits and how the owner wants to be asked are in [model-preferences.abi.md](model-preferences.abi.md).

Model names are the ids in the reference project's routes on that date, not a promise of current availability or price. Resolve the exact id on your account before the first call.

## Roles and routes

| Role | Route (id) | Effort | Fallback |
| ---- | ---------- | ------ | -------- |
| Orchestration, planning, lane sessions | Claude Opus (`claude-opus-5-5`) | High for plans, review decisions and sensitive work | — (lanes stay on the strong model) |
| Mid sub-agent | Claude Sonnet (`claude-sonnet-5-5`) | Medium for implementation and UI, low for mechanical work | Redo on Opus after two failures, if sensitive, or on a reviewer blocker |
| Small sub-agent | Claude Haiku (`claude-haiku-5-5`) | Low | Lookups and log extraction only; never code or sensitive work |
| Implementation, default lane | Composer via Cursor (`composer-2.5`, not `-fast`) | Standard | Sonnet sub-agent |
| Implementation, stronger lane | Claude sub-agent in the same worktree: Sonnet, Opus when the plan flags the task as hard | Medium / high | — |
| Spec review | Gemini (`gemini-4-neon-<effort>`) | High round 1, medium after; never low or `xhigh`. Hydrogen only if the account lacks Neon | Grok 4.7 at once when Gemini's quota is out; effort set by the Lead (`-high` for SENSITIVE or design-heavy, `-medium` default, `-low` small) |
| Code review, Behaviour tier | Codex (`gpt-6.2-sol`) | Medium round 1; low for a fix-only round or a change under ~100 lines | When Codex weekly use is 60%+: Gemini (high round 1, medium after), then Grok 4.7 (same). Gemini's lock busy or quota out: Grok 4.7 high round 1, medium after |
| Code review, SENSITIVE | Codex (`gpt-6.2-sol`) | High round 1, medium for rounds 2+ | Past 80% Codex weekly use, rounds 2+ go to Gemini; weekly limit reached or not independent: Gemini high, then Grok 4.7 high |
| Code review, riskiest kinds, round 1 | Codex (`gpt-6.2-astra`) | **Low**, while Codex weekly use is under 60%; high only for very sensitive and complex work, on the Lead's call | Sol high, as SENSITIVE |
| Escalation | Codex (`gpt-6.2-astra`) | **Low**, one per task (a second needs an owner decision); high only for very sensitive and complex work, on the Lead's call, reason named in the report | Claude Fable (`claude-fable-5-2`) when Astra can't settle it or Codex weekly use is 60%+ |
| Specialist review (email, UI/UX, domain) | Claude sub-agent | Per the specialist's own brief; a different model from the artifact's author | — |

Skip-tier PRs get no model review, unless delivery routes the change to its gated path. The tiers, the "riskiest kinds" list, and the effort reasoning are in [review-policy.md](review-policy.md). Short-window (5-hour) limits on Claude, Codex or Cursor mean wait for the reset; Gemini's quota out means switch to the fallback at once. Never Grok `-fast` or Gemini `xhigh`; Codex `xhigh`, `max` or `ultra` only on the Lead's call.

Why this shape: the strong reviewer's allowance is the scarcest, so routine and mechanical work runs on separate pools (Composer, Gemini, Claude sub-agents) and the strong reviewer is spent on Behaviour and SENSITIVE rounds. The riskiest round 1 runs on the strongest model at low effort because, in a side-by-side test, model strength mattered more than effort.

A single-session repo doing quick and standard work normally uses only the current assistant plus one independent code reviewer; it can ignore the tier rows.

## Fill in your choices

Record the actual canonical model id, backend, effort setting, verification date/result, and a short fallback order for each route when it is used. Use installed help or current official documentation for configuration. Do not infer absence from truncated model listings or probe unused fallbacks speculatively.

Choose implementation based on demonstrated fit and total delivery cost: implementation plus review, repairs, context transfer, and human effort. Prefer available allowances when they help, but do not assume they mean zero resource cost. Name a default implementer lane and at least one stronger lane; the accepted plan assigns a lane per task, using the default when it suffices. If the same substantive error survives one focused repair, inspect the cause and consider switching once with a concise handoff.

## Independence and fallback

Before dispatch, compare the resolved reviewer against every relevant author. The optional Claude role files use `model: inherit`; that is a convenience default, not proof of independence. Explicitly select a non-author reviewer when inheritance would reuse an author model. For an Opus-authored artifact, select a non-Opus reviewer; with several authors, differ from all of them. Independence wins over "the best reviewer for this kind of change": an Opus-written change that can't go to the strong reviewer goes to the next reviewer in the order, same brief. Never use a reviewer vendor's hosted copy of an author model (for example a Claude model inside another vendor's CLI); a model served through a different provider remains the same model.

Keep all actual author ids when an orchestrator or fallback makes changes. Reserve a reviewer before selecting fallback implementers; do not turn an already-used reviewer into an author during the same review cycle.

Use one bounded real call first, on the exact id you are about to dispatch: availability and limits are per model id and account tier, so a cheaper id refused with an account-tier error reads as a dead vendor and a working one proves nothing about the route you will actually buy. Diagnose a failed call before choosing a fallback; a timeout does not prove exhausted credit. Preserve rejected output and any valid unresolved findings. Never automatically repeat implementation after partial edits: inspect and resume the actual worktree. If no independent route is available, leave the review pending/draft and report the limitation.

Keep credentials and private account configuration outside this file. Never stamp a preferred identity over the actual fallback. Maintain private measurements using the delivery guide's improvement loop; revise these preferences when comparable results justify it.
