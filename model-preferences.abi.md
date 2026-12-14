# Abi's account settings and preferences — optional

The routes themselves are in [model-preferences.md](model-preferences.md); they are the ones my project uses. This file adds what is specific to my accounts and to how I want sessions to work with me. Select it explicitly; the default profile's identity, fallback, and measurement rules apply here too.

## Quota thresholds (as of 2026-12-14)

These tie the default routes to my allowances. Set your own from your plans.

- **Codex weekly use under 60%:** Behaviour and SENSITIVE code reviews, round 1 of the riskiest kinds (Astra low) and escalations go to Codex, as in the default table.
- **60% or more:** Behaviour goes back to Gemini, then Grok 4.7; escalations go to Fable.
- **Past 80%:** only SENSITIVE round 1 goes to Codex; its later rounds go to Gemini.
- **100%:** SENSITIVE goes to Gemini high, then Grok 4.7 high. There is no reset credit to buy.
- **Gemini** runs on a personal account with a 5-hour and a weekly limit, so I never use its top effort. When either limit is out, that round goes to Grok 4.7 at once. Agents never sign in to an account themselves; switching accounts is my call.
- **Claude 5-hour window:** pace lanes so it reaches its limit close to the reset; if it runs out well before, drop back to fewer lanes.

## How the routes got here

- **As of 2026-12-07:** Grok for spec review, Codex for all code review, Composer as the default implementer.
- **2026-12-09:** a single shared review lock became one lock per vendor. Code review became a tiered order with one reviewer per round: Gemini for non-sensitive code, Codex for SENSITIVE. Gemini also ran as a shadow reviewer for a short trial.
- **2026-12-10:** after the trial I made Gemini the spec reviewer, with Grok as the backup, and ended shadow reviews.
- **2026-12-11:** Gemini's quota had run out, so Behaviour-tier code moved to Codex Sol, for as long as Codex weekly use stays under 60%. The escalation route moved from Fable to Codex Astra.
- **2026-12-14:** round 1 of the riskiest kinds moved to Astra at low effort (while Codex weekly use is under 60%; the earlier 40% limit was dropped), after a side-by-side test (see [review-policy.md](review-policy.md)). Astra at high effort is kept for very sensitive and complex work, on the Lead's call.

## My plugins

The workflow requires no plugin, and the shared procedure never depends on one. I run it with three Claude Code plugins, and the bundle names them where that is useful, so you can see exactly what is in play:

| Plugin | Where I use it | What it contributes |
| ------ | -------------- | ------------------- |
| superpowers | Claude Code | Process skills. Quick and standard work skips its interviews, design pauses, and blanket TDD, as the delivery guide states. Gated planning may use its planning skills inside the plan step. The implementer brief preloads `systematic-debugging` and `verification-before-completion`; without the plugin those entries are skipped and the brief's own rules apply. When I triage spec or code findings, I apply `receiving-code-review`: verify each finding against the code before acting, and decline with reasoning when it is wrong. |
| context7 | Claude Code, Codex, Cursor | Current library documentation on demand, so plans and implementation check real API behavior rather than training memory. |
| ponytail | Claude Code and Codex through hooks; Cursor through rules | A minimal-solution stance: reuse before writing, standard library before a dependency, the smallest correct change. It shapes what gets built, not the delivery procedure. |

## How I want to be asked and handed off to

These cover how the session talks to me. They do not change the delivery procedure.

- **Anything that needs my answer goes in a numbered list.** That includes questions, decisions, and confirmations. Each gets its own item, so I can reply to each one by number. This applies whenever there is more than one, and to anything the run is waiting on.
- **Anything I must run myself comes as numbered steps.** That means sudo, a login or credential only I hold, or a step in a GUI or account. Each step gives the exact command or action, what I should see when it works, and what to send back if I see something else. I should be able to follow the steps top to bottom without waiting on another reply.
- **The session runs what it can run itself.** It hands me only the steps that need me.
- **Don't stop to ask what you can decide.** Pick the recommended option, carry on, and post the decision to my inbox for veto. Wait only for the owner-decides list in [team.md](team.md).
- **Brief replies.** Status goes on the board; chat replies are short.

For these to take effect, they belong in instructions the interactive session always loads, such as a user-level instruction file. Copying them into `vendors.md` alone is not enough.
