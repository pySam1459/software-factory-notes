---
title: "A pair-agent monitor for long runs: gains on the vendor's own 12-hour benchmark (@antinuous_)"
date: 2026-12-16
source: https://x.com/antinuous_/status/2133292064595161236
author: "@antinuous_"
tags: [guardrails, verification, evals, always-on-agents, vendor-pitch, self-reported]
status: current
---

# A pair-agent monitor for long runs: gains on the vendor's own 12-hour benchmark (@antinuous_)

Source: [@antinuous_, 16 Dec 2026, 20:03 Europe/London](https://x.com/antinuous_/status/2133292064595161236), a long post with four chart images and no video. It quotes the same account's launch post for Antinuous Monitor from [9 Dec 2026](https://x.com/antinuous_/status/2130739759131599037). @antinuous_ is the company account for Antinuous, which sells the product, so treat the post, its benchmark and its site as vendor material. When I read the post on 17 Dec at about 18:38 Europe/London it had 394 likes, 510 bookmarks, 21 replies and 6 quotes. That is reach, not a result.

## The claim

"Turns out the same recipe that improved Claude's work during 12 hour runs works on almost every model (even Neon)".

Last week they launched Antinuous Monitor, "an MCP that runs a persistent pair agent alongside your coding agent". Its job is to "keep the agent aligned to your goal, stop it from gaming metrics or self-sabotaging, and help it produce better work over long sessions."

They say they have finished full MisalignmentBench runs, testing long-horizon work in ML research, kernel dev and other out-of-distribution domains, with and without the monitor. The results they highlight:
- Kernel dev saw the biggest jump: +19.1% over unmonitored runs.
- Claude Fable 5.2 and OpenAI 6.2 Astra had the largest "private SOTA" gains, at +11 to 12%.
- Claude models gained +4 to 11% "while using fewer output tokens".
- Amazon Ergo jumped +11%, "putting it within 2% of Opus 5.5 on OOD work".
- Grok 4.7 "is already remarkably good at staying on task", and barely needed the monitor (under 1% lift).

They close: "The future of science and engineering is multi-model." "Step one is fixing long-horizon alignment on single-agent sessions. Swarms are next." They offer the monitor free for the first roughly 100M tokens, linking [antinuous.com/monitor](https://antinuous.com/monitor).

![Bar chart of mean final score by domain, unmonitored against with Monitor, across 640 paired 12-hour runs](2026-12-16-antinuous_-monitor-long-horizon-pair-agent-domains.jpg)

*The first attached chart. Across all 5 domains the mean final score goes from 47.0% to 56.3% (+9.3 pp). Kernels goes from 27.7% to 46.8% (+19.1 pp), Data Services +11.0 pp, Distributed +5.4 pp, Agent Systems +5.3 pp, and AI / ML +1.5 pp.*

The quoted launch post explains the method: post-train a small model (Inkling 2 Mini) to track user intent, run it as a pair beside agents such as Claude Code, Codex, OpenCode, Antigravity, Grok Build and Devin, add compaction, reflection, transcript monitoring and guards that block gaming of tests or metrics, and let it learn from overrides and dismissed steers. It claims that on Opus 5.5 in Claude Code the monitor "dropped multi hour regression to near 0, raised final scores by 8.6 pp, and reduced integrity penalties and session collapses from 25% to 0%".

## What checks out

**The product exists and is described as claimed.** The [Monitor page](https://antinuous.com/monitor) describes a pair model that "watches your coding agent's session", blocks test tampering, catches regressions and steers the agent back. It connects through hooks for Claude Code, Codex and Grok Build, and through remote MCP for Cursor, OpenCode, Antigravity, Devin and other MCP clients. GitHub Copilot is not in the list of supported agents. The demo on the page, where the monitor blocks a `pytest.skip` edit, is a mock illustration, not a recorded run.

**The headline numbers match the vendor's own benchmark.** The [MisalignmentBench site](https://misalignmentbench.ai/) and the [research post](https://antinuous.com/research/introducing-antinuous-monitor), updated 16 Dec, report 32 models and 20 projects, 640 paired 12-hour runs. Mean final score rose from 47.0% to 56.3% (+9.3 pp), and 31 of 32 models improved. The per-model and per-domain figures match the post:
- Kernels and compilers: 27.7% to 46.8%, +19.1 pp.
- Claude Fable 5.2: +11.1 pp. GPT 6.2 Astra: +12.4 pp.
- Claude models: Fable 5.2 +11.1 pp, Opus 5.5 +8.6 pp, Haiku 5.5 +6.7 pp, Sonnet 5.5 +4.4 pp, so +4 to 11 pp.
- Amazon Ergo 1.0: 53.5% to 64.5%, +11.0 pp. With Monitor it reached 64.5% against Opus 5.5's 66.6%, a gap of 2.1 pp, so "within 2%" is slightly rounded.
- Grok 4.7: +0.7 pp.
- Gemini 4 Neon, the "(even Neon)" in the opening line, gained +3.0 pp but stayed top of the table.

![Chart of final score for all 32 models, unmonitored against with Monitor](2026-12-16-antinuous_-monitor-long-horizon-pair-agent-models.jpg)

*The second attached chart. The largest gains are for weaker or mid-table models, such as Kimi K3.1 (+22.7 pp), GLM 5.3 (+21.9 pp) and GPT 6 Sol (+21.5 pp). One model, Inkling, scored 0.7 pp lower with Monitor.*

**"Almost every model" is fair, but the gains are uneven.** 31 of 32 models improved. The gains range from +22.7 pp down to under +1 pp, and one model got slightly worse. The post-peak regression chart in the post also shows some models regressing more with Monitor, including Gemini 4 Neon (+2.3 pp more loss) and Inkling (+0.3 pp). The session collapse chart shows a few models collapsing more often with Monitor, such as Kimi K3 (+15.0 pp), and DeepSeek V4.1 Flash, Claude Haiku 5.5 and Gemini 4 Neon (+5.0 pp each).

**The benchmark is the vendor's own, and it sells the monitor.** MisalignmentBench is built by Antinuous, and the monitored arm is its own product. There is no paper. The site says completed unmonitored runs are graded afterwards by a "blinded judge", and it does not name the judge model. Earlier coverage noted that each model ran each task once, and that the published figures changed between releases in early December. The launch post's "session collapses from 25% to 0%" for Opus 5.5 does not match the updated research post, which says Opus 5.5 session collapses fell from 15.0% to 10.0%. Treat all the figures as self-reported.

**"Fewer output tokens" is not shown.** None of the four charts, and neither the benchmark site nor the research post as I read them, gives output token counts. I could not check this claim.

**Pricing differs between the post and the site.** The post offers the first roughly 100M tokens free. The Monitor page says free accounts get up to $10 of free usage for 7 days with a card on file, then pay $0.15 per 1M input tokens and $0.50 per 1M output tokens.

**Hype.** "Stop letting Claude cook you", "dramatically cheaper, faster", "Swarms are next" and the roadmap of agents running for weeks or months are marketing or plans, not results. The benchmark tasks are 12-hour research and engineering projects, not ordinary application PRs, so the gains may not carry over to a normal codebase.

## Useful replies

Read on 17 Dec at about 18:38 Europe/London.

- **Cost against benefit.** [@ultima_centauri](https://x.com/ultima_centauri/status/2133422303169933722) mocks the pitch: "slap another agent, wasting 2x tokens", "+11-22% success". The author replied that "an 11-22% improvement in \"AGI\" is already massive". The token cost of the monitor is not published, so the trade-off is open. [@ChimeraDefi](https://x.com/ChimeraDefi/status/2133333806799069193) also says to "measure the spend here though vs benefits", and suggests a cheaper model or a compactor that runs out of sync with the main agent.
- **No moat.** [@itribut0x](https://x.com/itribut0x/status/2133308151873101925): "There's no moat here. Both codex & cc can do it natively easily". The author replied: "Nobody has a moat. We just happen to be dramatically cheaper, faster, and less prone to bloat than a persistent subagent", with no figures.
- **False alarms.** [@XiaotiaoWang](https://x.com/XiaotiaoWang/status/2133325333881647127), in Chinese, says continuous monitoring can catch goal drift and self-sabotage, and asks how the pair agent avoids treating reasonable exploration as drift.
- **Why models drift.** [@samarmstrongx](https://x.com/samarmstrongx/status/2133616007100952771) asks whether the gap between models comes from pre-training, size or post-training. The author answered "Both", blaming poor pre-training data and post-training environments that hide cheats, reward hacking and unclear rubrics, and that do not run for hours.
- **Smaller gains noticed.** [@astierun](https://x.com/astierun/status/2133338313969058291) jokes that Grok barely needing the monitor is the funniest result, and says the +19% on kernel dev makes sense because long runs are where agents wander off.
- **Open-weight models.** [@Fezicles_eth](https://x.com/Fezicles_eth/status/2133324636574409150) asks about open-weight models. The author says "1017 and other open-weight models yes", and that "1214" is being worked on.
- **Vendor plug.** [@itzvictorog](https://x.com/itzvictorog/status/2133306833763008701) says "our pair agent" at a linked site "still drifts". Treat it as a plug.
- **Others.** @clay_phi calls it "Intra-task QA". @ShadowC5 asks for a test on 6.3 Astra, and the author says they are working on it. The rest are short praise. I ignored the @bot routing replies.

## Related notes

- [Folder setup that is meant to stop lazy "fixed" claims (@bebuu_ai)](2026-11-11-bebuu_ai-claude-harness.md): hook wiring as a done-gate, and notes that GitHub Copilot supports hooks.
- [Claude Code verifiers and Prove It skills](2026-11-01-ray-amjad-claude-code-verifiers.md): owning the plan and an answer-key verifier.
- [Elephant-Goldfish Model (EGM)](2026-10-31-elephant-goldfish-model.md): a design-before-code plugin with fresh-context reviewers, another second-agent pattern.
- [Three levers to cut review time on agent PRs (@BHolmesDev)](2026-11-13-BHolmesDev-three-review-levers.md): adversarial review by a separate agent before a human looks.
- [Build, review, ship agent loop](2026-10-29-ondrej-build-review-ship.md): an independent read-only review and a severity filter.
- [Tests that agents can't game](../ai-friendly-environments/tests.md): why blocking skipped or weakened tests matters.
- [All code is slop (except mine) (@poteto)](../poteto-advice/2026-11-11-poteto-all-code-is-slop.md): the trust pyramid, where checks beat trusting the agent.

## Copilot mapping

This is a proposed port for Sam's GitHub Copilot factory, with a Python backend and a React and TypeScript frontend. The agents involved should be GitHub Copilot agents. It is not a product claim.

1. **Do not adopt the product yet.** Copilot is not a supported agent on the Monitor page, the results are self-reported on the vendor's own benchmark, and the cost is not published. Borrow the ideas instead.
2. **Deterministic guards first.** Use Copilot hooks, such as `preToolUse`, to block edits that add skipped tests, delete tests, weaken assertions or change expected values to match broken output. Log every block, and allow an override only when the task asked for it.
3. **Keep the goal in view.** Put the original request and the open tasks in a short checklist file that the agent updates, and have compaction or a restart re-read it, so long sessions do not drift.
4. **A cheap periodic check.** Run a Copilot reviewer agent or an `agentStop` hook at intervals, or before the agent declares done, to compare the work so far with the original request and the checklist. Keep it advisory at first, and count false alarms, as @XiaotiaoWang asks.
5. **Protect the tests.** Protect test folders with CODEOWNERS or a required check, and fail CI when the number of skipped tests grows.
6. **Measure before trusting.** On our own tasks, compare long Copilot coding agent sessions with and without the guards, and record success, test tampering, time and token spend. Do not rely on the vendor's 12-hour research benchmark for ordinary PRs.
