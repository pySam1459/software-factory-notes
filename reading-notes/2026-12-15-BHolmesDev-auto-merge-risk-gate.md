---
title: "Auto-merge behind a merge-risk gate, running observe-only for now (@BHolmesDev)"
date: 2026-12-15
source: https://x.com/BHolmesDev/status/2132853493459484988
author: "@BHolmesDev"
tags: [review-and-merge, evals, factory-design, vendor-pitch, self-reported]
status: current
---

# Auto-merge behind a merge-risk gate, running observe-only for now (@BHolmesDev)

Source: [@BHolmesDev, 15 Dec 2026, 15:01 Europe/London](https://x.com/BHolmesDev/status/2132853493459484988), with a 12.7 second silent video. He is Factory Foreman at Warp, so this is vendor material. A [self-reply three seconds later](https://x.com/BHolmesDev/status/2132853505367191765) links the open-source risk assessment skill at [warp.dev/merge-risk](https://www.warp.dev/merge-risk). When I read the post on 15 Dec at about 22:23 Europe/London it had 117 likes and 147 bookmarks. That is reach, not a result.

**How this note was made.** What the video shows comes from a video-model analysis, checked by me against extracted frames. I did not watch the clip play. The three stills below are frames from it. The post text is complete, from `note_tweet.text`.

## The claim

Warp is "experimenting with an auto-merge step" in its software factory. A separate agent with its own context window assesses the risk of a PR across five criteria: impact, verification, alignment, error detection and rollback cost. Auto-merge is limited to changes assessed as low risk, and also requires UI verification checks, avoidance of security surfaces, and a small overall scope, such as flag flips and small UI fixes.

They are tracking the revert rate for auto-merged PRs against manually merged ones, and using reverts as a signal to tune the stage over time. The goal is to "build trust and ramp up the amount of work that gets merged without human approval, where policy allows." They promise updates. No numbers are given.

![Factory diagram with a standalone merge-gate node linked to and from the foreman](2026-12-15-BHolmesDev-auto-merge-risk-gate-diagram.jpg)

*Still at 1.0 s. The `merge-gate` node sits outside the task-worker and foreman boxes, with arrows to and from the foreman. Below it, unconnected, is a `staging-qa` box.*

![Merge gate procedure panel](2026-12-15-BHolmesDev-auto-merge-risk-gate-procedure.jpg)

*Still at 4.5 s. The panel says the stage "is executed by the independent merge-gate worker, dispatched by the foreman after engineering/end", that it is "a root-level leaf", and: "Report only to the foreman; do not implement, review-approve, directly merge, or communicate with the requester." Step 1 reads `auto-merge`, `security-check` and `github`, and says to "Preserve explicit human holds and open human-decision findings."*

![Merge gate PR comment: observe-only, ineligible, risk medium, with a risk breakdown and a how to revert line](2026-12-15-BHolmesDev-auto-merge-risk-gate-pr-comment.jpg)

*Still at 12.0 s, cropped to the comment body to leave out the bot avatar and the merge event below it, which shows a handle and an avatar. The comment reads "Merge gate: Observe-only: ineligible, Risk: medium". The reason is that the diff adds executable benchmark content outside the allowlist and matches a missed security surface: ten new `tasks/*.yaml` entries that supply shared prompts and scoring instructions to agents. The breakdown is impact medium, verification decent (all 27 named checks passed, but launch-time attachment and execution untested), rollback low (one commit), error detection N/A, alignment good. A "How to revert" line follows. The PR looks like real internal Warp work. In the uncropped clip a person merges it by hand afterwards.*

What the video adds to the post:

- **Independent gate.** The merge-gate worker is dispatched by the foreman and reports only to it. It is told not to implement, approve, merge or contact the requester.
- **Eligibility is more than the risk grade.** The comment cites a path allowlist and a security surface, and the procedure says to preserve human holds.
- **Shadow mode.** "Observe-only" means the gate comments and recommends but does not merge. The PR was merged by a person anyway.

## What checks out

**The skill is real, open and not new.** The self-reply's link leads to [`.agents/skills/merge-risk/SKILL.md`](https://github.com/warpdotdev/common-skills/blob/main/.agents/skills/merge-risk/SKILL.md) in `warpdotdev/common-skills`, which is MIT licensed. The skill was added on 18 Oct 2026 and last changed on 20 Oct. The [13 Nov note on three review levers](2026-11-13-BHolmesDev-three-review-levers.md) already covered it as lever 3. What is new in this post is using the grade to decide auto-merge, and running it in shadow mode.

**The five criteria, from the skill:**

| Criterion | Verdicts | Low risk means | Weight |
|---|---|---|---|
| Alignment | poor, decent, good | The code matches the description and source issue; assumptions and drive-by edits are documented | 1x |
| Impact | large, medium, small | Scope is contained and away from sensitive paths such as auth, permissions, payments, PII, secrets, migrations, dependency bumps and infra | 2x |
| Verification | poor, decent, good | Behaviour is verified; UX changes need screenshots or recordings, and performance changes need profiling | 2x |
| Rollback cost | high, medium, low | The change is reversible, a two-way door rather than a one-way door | 1.5x |
| Error detection | poor, decent, good, N/A | If it breaks in production, someone finds out before users report it | 1x |

Poor or its equivalent scores 3, decent 2, and good or N/A 1. The score is the weighted average. Low is below 1.5, medium is 1.5 to below 2.25, and high is 2.25 or above. The skill says to keep the number internal.

**A grade is not eligibility.** The post adds three conditions on top of "low risk": UI verification checks, no security surfaces, and small scope. The video adds an allowlist and human holds. So a low grade alone would not auto-merge a PR. The one comment shown is medium risk and ineligible, so the clip does not show a low-risk or eligible case.

**Shadow mode is the sensible order.** A reply on the 13 Nov thread, recorded in that note, suggested running the risk score in shadow mode for weeks and comparing it with what reviewers found before using it for routing. This post does that.

**Revert rate as the signal, with no results yet.** The post says they are tracking revert rates, not that the signal works. In a reply he wrote: "Not yet, but we'll be evaling rollback rate first to see if it's solid signal." Nothing is published on how many PRs were assessed, how often the gate agreed with humans, or how revert rates compare.

**Vendor flags.** Warp sells Warp Factories, and the closing line, "We want to bring best practices like this to every software factory", is a pitch. The [warp.dev/merge-risk](https://www.warp.dev/merge-risk) page shows an example output (alignment good, impact small, verification poor, rollback cost low, error detection decent, overall medium). Treat it as a mock illustration, not a measured run. The page also pitches computer use and early access.

## Useful replies

Read on 15 Dec at about 22:23 Europe/London.

- **Quiet follow-up fixes.** [@its_luis_sch](https://x.com/its_luis_sch/status/2132875452192874720) asks whether they track follow-up fixes, since a bad merge is often fixed without a revert. [@ehizarci](https://x.com/ehizarci/status/2132862585296863369) suggests counting follow-up commits that touch the same lines within about a week, or the auto-merged bucket will look cleaner than it is. [@markfenner](https://x.com/markfenner/status/2132864878943654141) and [@Bagdex](https://x.com/Bagdex/status/2132954352537219406) make the same point, and Bagdex adds that a fix in another PR can hide the regression. The author's "Not yet" reply is above.
- **Revert rate bias.** [@DanielLenton1](https://x.com/DanielLenton1/status/2132864892072018049) says low-risk PRs might be reverted more often simply because they are easier to undo. That would make revert rate a poor comparison between buckets.
- **Incidents.** [@Dinamo51648539](https://x.com/Dinamo51648539/status/2132861921263337577) would also track post-merge incidents, especially for flag flips that look tiny in the diff. In a quote post, [@zachlloydtweets](https://x.com/zachlloydtweets/status/2132884577538457643) (12 likes) says auto-merging should be data-driven, using signals like incidents and revert rate.
- **Rollback cost or irreversible state as a hard veto.** [@drunk_vibecoder](https://x.com/drunk_vibecoder/status/2132854741747069285): if a change cannot be reverted in a single commit, it should never auto-merge, whatever the other four say. [@marchoeffl](https://x.com/marchoeffl/status/2132941632895144041) (3 likes): anything touching a schema or deleting data should never be low risk. [@shibbalfarooq](https://x.com/shibbalfarooq/status/2132948147181887582) would add a criterion for state that is hard to undo, such as migrations or anything that messages users. The skill weights rollback cost at 1.5x but has no veto, so a high rollback cost can be offset by good scores elsewhere.
- **Independence of the reviewer.** [@RossKovt](https://x.com/RossKovt/status/2132878806113530020) asks whether the risk agent uses a different model family from the one that wrote the PR, since otherwise "low-risk" can mean the same blind spot signed off twice. [@fuzz_loop](https://x.com/fuzz_loop/status/2132873620116427071): "My merge gate never sees the worker's write-up. Just the issue, the diff and the check result." [@moshimoshimo_ev](https://x.com/moshimoshimo_ev/status/2132874941422838232) notes that several models can agree on the same wrong assumption. The same-model worry was also raised on the 13 Nov thread.
- **SHIP, SHOW, ASK.** [@intellectronica](https://x.com/intellectronica/status/2132854813776044409) describes a cheaper review that classifies each PR as "SHIP" (just merge), "SHOW" (do a proper, expensive review before merging) or "ASK" (needs a human sign-off). That is a three-way version of the gate.
- **Cost and thresholds.** [@leomaaaaaa](https://x.com/leomaaaaaa/status/2132870853591462343) would watch token cost per PR and asks which criterion flags the most. [@DjeblounMohamed](https://x.com/DjeblounMohamed/status/2132906434929340915) asks whether there is a line limit or whether the agent decides, and how long before it was trusted beyond small UI changes. Neither was answered when I read the thread.
- **Plugs.** [@Halfcycleai](https://x.com/Halfcycleai/status/2132872610291626038) says you "became the factory's maintainer" and plugs "npx halfcycle". [@talwar_divyam](https://x.com/talwar_divyam/status/2132894771698110546) plugs a product that turns incidents into tested PRs. Treat both as vendor claims.

## Related notes

- [Three levers to cut review time on agent PRs (@BHolmesDev)](2026-11-13-BHolmesDev-three-review-levers.md): the same `/merge-risk` skill as lever 3, with the scoring, and the shadow-mode suggestion.
- [Don't vibe code your software factory (@zachlloydtweets)](2026-11-04-zachlloydtweets-dont-vibe-code-your-factory.md): the same author's factory advice, and his quote above on data-driven auto-merge.
- [A discussion on software factories (@mattyp, @poteto)](../poteto-advice/2026-12-11-mattyp-poteto-software-factories-discussion.md): the pyramid puts human review as the dearest layer, and a reply asks whether a second reviewer goes before merge, after, or both.
- [All code is slop (except mine) (@poteto)](../poteto-advice/2026-11-11-poteto-all-code-is-slop.md): do not automate a loop that still produces slop.
- [Self-improvement and benchmarking loops for a software factory (@BHolmesDev)](2026-10-30-bholmes-factory-two-loops.md): the same author's earlier factory loops.
- [Maple Factory (@afomera)](../ux/2026-11-02-afomera-maple-factory.md): proof-before-merge in a factory inbox.

## Copilot mapping

This is a proposed port for Sam's GitHub Copilot factory, not a product claim. Sam's team rule is that agents must be GitHub Copilot, so every agent step below uses Copilot.

1. **Run the rubric as a Copilot step on PR events.** Put the five criteria, verdicts and weights from the MIT skill into a skill or a custom agent at `.github/agents/`. Trigger it from a GitHub Agentic Workflow or an Actions workflow on `pull_request` events. Start in observe-only mode: it posts a comment with the grade, the per-criterion reasons and a "How to revert" line, and changes nothing else.
2. **Keep the gate independent.** Give it a separate context from the coding agent. If the Copilot setup lets you choose, use a different model from the one that wrote the PR. Have it read the issue, the diff and the check results, not the coding agent's summary or PR write-up, as @fuzz_loop suggests.
3. **Make eligibility deterministic where possible.** Use path rules and `CODEOWNERS` for security surfaces such as auth, permissions, payments, secrets, migrations and infrastructure, so a PR touching them is never eligible, whatever the grade. Keep an allowlist of paths that can ever be auto-merged, and treat a human "hold" label as a block.
4. **Add hard vetoes.** Never auto-merge a PR that changes a migration, a schema, stored data or anything that messages users, even if the weighted score is low. This follows the replies above and does not rely on the model to weigh it.
5. **Turn on merging only when trusted.** Once the shadow data supports it, allow GitHub auto-merge only for PRs labelled low risk and eligible, behind branch protection or rulesets that require the checks and the needed reviews. Keep the scope to flag flips and small UI fixes at first, as the post does. Start with frontend changes that have Playwright evidence.
6. **Measure more than reverts.** Using the GitHub API, record for each merged PR whether it was reverted, and whether a later PR or commit touched the same files or lines within N days, for example 7. Compare auto-merged and manually merged PRs, and add incidents if you have them. Report the counts before widening the scope.
7. **Review the shadow log.** Each week, compare the gate's grade and eligibility with what human reviewers decided, and adjust the allowlist and thresholds. Do not treat agreement as proof: seed a few known-bad PRs and see whether the gate flags them.
