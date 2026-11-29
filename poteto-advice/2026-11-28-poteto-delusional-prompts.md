---
title: "Your prompts should feel a little delusional (@poteto)"
date: 2026-11-28
source: https://x.com/poteto/status/2126754224843473374
author: "@poteto"
tags: [skills-and-instructions, verification, formal-verification, self-reported]
status: current
---

# Your prompts should feel a little delusional (@poteto)

Source: [@poteto, 28 Nov 2026, 19:04 Europe/London](https://x.com/poteto/status/2126754224843473374). A short advice post, no image or video. There were no @poteto follow-ups that expanded the method. The only reply from her in the hours after the post was a one-word agreement with [@trashh_dev](https://x.com/poteto/status/2126766061781717219) ("truege"), who had said the asks were a lot for a smaller setup. By the next afternoon (29 Nov 2026, around 18:00 Europe/London) the post had on the order of 24,000 likes, 830 replies and 18,000 bookmarks. That is popularity, not evidence that the prompts work.

## The claim

@poteto wrote: "your prompts should feel a little delusional", then listed four examples:

- make this 100x faster
- delete half the codebase without breaking anything
- turn every bug we've ever fixed into a property test
- find all implicit invariants, formally prove them or find counterexamples

This is advice about how ambitious an ask should sound, not a report of a measured 100x speed-up or a halved codebase. The first two bullets are forcing functions (a target so large that tweaking will not do). The last two, and the clause "without breaking anything," are checks. The post does not say that the model will hit 100x, or that you should merge whatever it produces.

That reading fits earlier @poteto advice: trust comes from checks in the repo, not from a bolder sentence. A search for `from:poteto conversation_id:2126754224843473374` returned only the original post, so she did not come back in-thread to add that caveat.

## What checks out

There is nothing here to re-measure except the text of the post, which is as quoted. "100x" is a target in a prompt, not a result. Property tests and proofs or counterexamples of invariants are real techniques (for example Hypothesis in Python, fast-check in TypeScript, model checks or a proof assistant for the last bullet). They only work if you already have, or are willing to build, something that can fail.

The useful split in the thread is the same one. [@LanceZPF1](https://x.com/LanceZPF1/status/2127095025745998241) put it plainly: ambition is cheap if you cannot check it, and "100x faster" or "delete half the codebase" only become useful once a property test or an invariant can still fail if the model got lucky. "The prompt is the easy part; the checker is the product." [@WMIcode](https://x.com/WMIcode/status/2127088770428363064) would start with the last two bullets for that reason. [@tweekdev](https://x.com/tweekdev/status/2126959338732269882) wrote that a crazy prompt is only as safe as the check behind it, and that two of the four bullets are already checks. [@samir_sawarkar](https://x.com/samir_sawarkar/status/2127091761445261437) called the good case "impossible-sounding engineering goals" turned into testable tasks.

[@DanielMiessler](https://x.com/DanielMiessler/status/2126767186270470290) agreed that people hobble agents by not expecting enough, and that you should "assume it's a super-genius," while admitting it will let you down sometimes. That is opinion, and it drops the checker. [@cu30rry_](https://x.com/cu30rry_/status/2126999613815353773) also argued that larger prompts raise quality, and offered extras such as asking for 120- or 200-point work. Also unmeasured.

A community skill, `/be-delusional`, appeared the same night from [@daniel_mac8](https://x.com/daniel_mac8/status/2126853908005876195) (about 1,000 likes by the next day). It is not a pstack skill. The source is [DannyMac180/skills/be-delusional](https://github.com/DannyMac180/skills/tree/main/be-delusional), with a write-up on his own site. The skill, checked on `main`, is a meta-prompt in the same family as `/sharpen`: it names the modest ceiling, picks an order-of-magnitude lever, pairs it with a hard invariant and a proof bar, rewrites the prompt, and stops for approval. It does not run the task. A later post from the same account claimed it was used to process "1GB" of transcripts; that number is self-reported and was not checked.

## Useful replies, and the caveats

The most common push-back was cost. [@slashslashdjk](https://x.com/slashslashdjk/status/2126899774620065928) said this style spends "a fuck ton of tokens" unless you have unlimited usage or sell them (72 likes). Several other replies said the same, more briefly. That is a fair factory concern, especially beside [pstack's panel costs](../reading-notes/2026-10-30-pstack-panel-token-cost.md). The other side of it is also in the thread: [@0xKrome](https://x.com/0xKrome/status/2126901252202393777) noted that turning old bugs into property tests can save investigation tokens later, and [@mohithkumar808](https://x.com/mohithkumar808/status/2126772151453925603) would run that one bullet first and leave the rest for cheaper tokens.

The "it failed for me" replies were mostly jokes, not evals. [@motatoeshq](https://x.com/motatoeshq/status/2126894616515576225) (773 likes) posted a rude one-line refusal to "make it 100x faster"; it is a meme, not a benchmark. [@mynameisyahia](https://x.com/mynameisyahia/status/2126864927914926427) quoted the post with "your mileage may vary" and a one-second "bro what" reply to "delete half the codebase without breaking anything":

![A one-line agent reply, "bro what", to the prompt "delete half the codebase without breaking anything," finished in one second.](2026-11-28-poteto-delusional-prompts-mileage.jpg)

That is a fair warning about firing the second bullet with no tests and no plan, and it is still a joke. A more serious caution, without a screenshot, is [@ymtuanlive](https://x.com/ymtuanlive/status/2127095583752216862): sometimes the model really will delete half the codebase, fail to keep the behaviour, and apologise.

[@BrenBuilds](https://x.com/BrenBuilds/status/2127097130217001375) posted the only before-and-after chart in the early quotes: a Playwright suite in which the slowest test went from 270.5s to 7.4s, with "all 351 tests kept, identical build output," after asking "Neon" (Gemini 4 Neon, in the chart title) to make browser QA faster without dropping a test. The chart itself attributes the worst case to `.getAttribute().catch(() => null)` waiting 30s per missing element. That is a useful bug pattern, and the numbers are self-reported from one suite, not a 100x proof.

![Self-reported Playwright timings from @BrenBuilds: four slow tests, all 351 tests kept, with the slowest falling from 270.5s to 7.4s.](2026-11-28-poteto-delusional-prompts-brenbuilds-qa.jpg)

## Related notes

- [Find state machines, check their rules, then show the flows (@poteto)](2026-11-08-poteto-formal-verification-statecharts.md): the fourth bullet is the same programme (find implicit invariants, prove them or find counterexamples).
- [All code is slop (except mine) (@poteto)](2026-11-11-poteto-all-code-is-slop.md) and [Deterministic engineering over "software factory" (@poteto)](2026-11-06-poteto-deterministic-engineering.md): checks in the codebase beat a bolder prompt on its own.
- [You can only prompt what you can imagine: /reframe (@poteto)](2026-11-24-poteto-reframe-skill.md): `/reframe` and `/sharpen` already rewrite a vague or shallow ask; `/sharpen` in particular demands an outside check. A "delusional" target belongs after that, not instead of it.
- [Claude Code verifiers](../reading-notes/2026-11-01-ray-amjad-claude-code-verifiers.md) and [Tests that agents can't game](../ai-friendly-environments/tests.md): the property-test bullet only helps if the new tests can fail.
- [pstack panels and tstack council: multi-agent comparison burns tokens](../reading-notes/2026-10-30-pstack-panel-token-cost.md): ambitious, wide prompts have a token bill.

## Copilot mapping

Treat this as a way to set the target, not as a standing instruction to paste into every coding-agent task. On Sam's GitHub Copilot factory the load-bearing parts are "without breaking anything," "turn every bug we've ever fixed into a property test," and "prove the invariant or find a counterexample." Those map onto tests the coding agent can add and that Actions can run: Hypothesis (or similar) tests generated from the bug history for the Python backend, and equivalent property tests for the TypeScript frontend, plus the statechart and invariant work already noted for formal checks. "Make this 100x faster" is only useful with a measured baseline, a profile or benchmark in the pull request, and the existing suite still required to pass. "Delete half the codebase" belongs on a branch, after the tests exist, and never as an auto-merge.

Do not install `/be-delusional` as official pstack, and do not auto-run a third-party skill that rewrites prompts and then starts work. If you want a GHCP skill in that shape, make it a meta-prompt that stops for approval, like `/sharpen`: name the modest ceiling, the larger target, the invariant, and the proof bar, then wait. Keep `/reframe` for when you cannot yet name the problem, and use a delusional target only when the axis is already clear (speed, size, coverage, or proof).

Budget the tokens. A 100x ask can wander through rewrites and tooling for a long time if nothing forces a stop. Prefer one ambitious, checkable task per pull request, with CI as the gate, over a standing "be delusional" rule in the repo instructions. The @BrenBuilds chart, if the lesson is real, is also a reminder to forbid swallowed errors and long default timeouts in Playwright tests, independently of how bold the prompt was.
