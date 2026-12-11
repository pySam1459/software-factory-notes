---
title: "A discussion on software factories: don't automate a bad loop, the cost axis, ship at 85% (@mattyp, @poteto)"
date: 2026-12-11
source: https://x.com/mattyp/status/2131403649116979420
author: "@mattyp, @poteto"
tags: [trust-pyramid, factory-design, verification, always-on-agents, vendor-pitch, self-reported]
status: current
---

# A discussion on software factories: don't automate a bad loop, the cost axis, ship at 85% (@mattyp, @poteto)

Source: [@mattyp, 11 Dec 2026, 15:00 Europe/London](https://x.com/mattyp/status/2131403649116979420). The post is a video of a live stream with @poteto, 92 minutes long, with chapter timestamps in the post text. The on-screen date is 9 Dec 2026, so the stream was two days before the post. The note is dated 11 Dec, the post date. By 16:47 Europe/London on 11 Dec the post had about 820 likes. That is reach, not a result.

**How this note was made.** It comes from a video-model analysis of the stream, not a transcript. The model watched the 92 minutes in six pieces at 360p. Quotes are close paraphrase unless a slide is named, and slide text was read off the screen at that resolution. The four stills below are frames from the same file. I did not hear the audio myself. Anything that matters should be checked against the video at the timestamps given. Times are full-stream times (mm:ss or h:mm:ss).

## The claim

The stream is a long, relaxed conversation, not a talk. The thread through it is that "software factory" means automation on top of a trusted loop, and that most people who try to build one skip the trust step.

What the two said, grouped by idea:

**The weasel word (0:00 to 2:54, then 31:11).** @poteto says "software factory" is so broad you can make it mean anything. She still uses it, but argues you do not need to buy one: build your own from type checking, tests and formal methods. On screen is her 7 Dec seven-group technique list (see [the weasel-word note](2026-12-07-poteto-software-factory-weasel-word.md)).

**The roles stack and the language as harness (2:54 to 10:42, and 1:27:51).** An on-screen post of hers asks whether a new framing of the engineer's job resonates, and says the language you choose is "a form of agent harness".

![The roles stack from her post: language designer, library maintainer, framework author, product engineer, consumer with taste](2026-12-11-mattyp-poteto-software-factories-discussion-roles-stack.jpg)

*Still at about 3:35. The graphic has five boxes top to bottom: language designer, library maintainer, framework author, product engineer, consumer with taste, with "uses shift from" arrows between the upper boxes. The top three are marked "software engineers need to move up here to have more leverage/impact". The bottom two are marked "anyone can build, so these are merging". I cropped the frame to the graphic, which also removes the post header, and enlarged it. The text is soft but readable. The post's own timestamp on screen reads 9 Dec 2026, and I did not open the original post.*

Her point: agents let anyone do product work, so the product engineer and the consumer with taste merge, and engineers gain leverage by moving up to framework, library and language level. @mattyp adds that engineering becomes "like gardening": building the environment so agents write good code. He describes an internal framework that encodes the team's taste so PMs and designers can build features end to end safely (self-reported, internal; the model heard the name as "dune"). Near the end (1:27:51) she says a programming language is an agent harness, the way Rust forces memory safety, and that a domain language could restrict an agent to valid actions in that domain. She gave no repo, spec or date.

**Don't automate a bad loop (20:56, and again at 47:59).** A hand-drawn slide with three loops. Low trust, "most people get stuck here": the agent writes slop, the human verifies it, issues are found, repeat. High trust, "after the poteto pyramid": the agent writes good code, the agent verifies it. "Factory", "trust enables scale": an automated trigger starts the same high-trust loop. The footer reads "improve your loop before automating!".

![Don't automate a bad loop: low trust, high trust and factory loops](2026-12-11-mattyp-poteto-software-factories-discussion-bad-loop.jpg)

*Still at about 22:31, with the red annotation on "human verifies it". The webcam inset covers part of the third loop. The slide text is readable.*

Her warning is that automating only the writing gives you "a thousand pull requests that are all crap" (hyperbole). @mattyp's short form, at 47:59: "A factory is a trigger and a loop." Triggers they list: cron, email, crash reports. His example is an iOS crash event sent by webhook to an agent with debugging skills. He also describes "no broken windows": when an agent is inconsistent, make a durable fix, such as a static-analysis rule, not a one-off patch. He likes measurable targets, such as cutting database latency from 100 ms to 10 ms.

**The pyramid "v2" and the cost axis (39:25 to 47:58).** The chapter is titled "the poteto pyramid v2". The slide, "how do i trust my agents more?", is the same inverted pyramid with a "cost" arrow pointing down.

![The poteto pyramid slide with a cost arrow pointing down: codebase, static analysis, verification, prose, human review](2026-12-11-mattyp-poteto-software-factories-discussion-pyramid-v2.jpg)

*Still at 39:25. Layers, widest to narrowest: codebase (good api design, architecture, refactoring), static analysis (lints, types, compilers, tests, CI), verification (formal, runtime), prose (rules, skills, AGENTS.md), human review. The small sub-labels are only just legible at 360p; the layer names are clear.*

Later she draws on it live.

![The same pyramid annotated: hella expensive on prose and human review, saves money on the upper layers](2026-12-11-mattyp-poteto-software-factories-discussion-pyramid-annotated.jpg)

*Still at about 47:38. Red "hella expensive" arrows point at prose and human review. Green "saves money" arrows point up at codebase, static analysis and verification. The webcam inset covers the lower right corner only.*

Her cost argument, in her words as closely as the analysis allows:

- **Prose is expensive.** Token bloat: her illustration is that 1,000 skills in the system prompt could take about 10% of the context on every turn. That only holds if all the skills are always loaded, so treat it as an illustration, not a measurement. Prose also needs constant LLM-as-judge evals, where a second agent scores a transcript against a rubric.
- **Move prose into deterministic generators.** For example a UI template or script the agent runs, instead of a page of design rules. This is the "saves money" arrow, from prose back up towards the codebase.
- **Human review is the most expensive.** Salary divided by working hours gives a cost per PR reviewed.
- She says she has effectively unlimited tokens at her employer and has been called a "token princess". Her cost advice comes from a high-budget setting (self-reported).

**Observability as the best trigger (49:37 to 53:58).** @poteto says observability (Sentry, Datadog) is the best automated trigger. Track baseline metrics, as a repair shop tracks wait times, and let an agent investigate when a threshold is breached. @mattyp's example is Cloudflare rules that watch sensitive paths for bot traffic and trigger a cloud agent to read the logs (self-reported, project unnamed). He then points at his employer's webhooks and routines, and an X post of her article "Automate Anything with Grok Bot" is on screen. Both are vendor material.

**Agent fuzzing and UI property tests (33:10, 36:02 to 37:55).** She says that before every client release their orchestrator spawns a project that boots a VM and uses computer use to click around the production build looking for crashes (self-reported, internal; no numbers). She also describes a UI runner that clicks randomly and fires every keyboard shortcut, and names Antithesis and its open-source tool Bombadil. @mattyp's line: "Given enough tokens, all bugs are shallow" (hype). A blurry on-screen list covers property-based testing, mutation testing, formal methods and runtime verification.

**DevEx triangle for agents (53:54 to 58:38).** @mattyp shows the three dimensions of developer experience (flow state, feedback loops, cognitive load; the slide is titled "FIGURE 1: THREE CORE DIMENSIONS OF DEVELOPER EXPERIENCE") and says agents need the same tooling as humans: Cloudflare logs, PlanetScale insights, test runs and formal verification, to shorten their feedback loop. For cognitive load, a bot that moves calendar events and answers Slack keeps you in flow. Red annotations on the slide read "agent verifies it" and "factory", and one the model could not read.

**Taste and vocabulary (10:42 to 18:11, 58:24 to 1:05:00).** The differentiators, they say, are taste and domain vocabulary: "you are limited in what you can prompt by what you can imagine". Her example is knowing a term such as "border radius" or what a design guideline says. @mattyp's are film terms such as "jump cut" and "storyboard". She says taste is "making a lot of mistakes". She reads the well-known Ira Glass quote on the gap between taste and ability and the need to produce a volume of work on a deadline. @mattyp says "embrace the cringe", recommends a book on creativity (the cover is on screen), and describes posting one video a week with only a laptop camera. "Latency to knowledge is practically zero" and AI having "levelled the playing field" are hype.

**Buyhards and tool-tweaking (1:05:56 to 1:10:43).** A term from a chat member for people who buy expensive gear instead of building skill, such as a beginner with a $5,000 tennis racket. Applied to agents: do not keep tweaking your tool setup instead of shipping output. @mattyp, close paraphrase: the software factory is a byproduct of improving the thing you are making, and not the product.

**Ship at 85% (1:13:03).** @mattyp: when it is 85% done it is good enough to show the world. She adds that startup advice applies: launch early, do things that do not scale.

**Mute the word factory (1:16:21).** Asked how to balance factory and product, @mattyp says they improve together: take feedback by hand, prompt an agent, ship the fix, then automate that loop over time. His example is user feedback sent by webhook to a cloud coding agent that opens a PR (vendor product named). She says: no product, no factory; you are the manual factory until product-market fit; "mute the word factory" and focus on the customer (close paraphrase). Both agree with a chat comment that software factories are often something bored engineers build for fun.

**Cloud agents (1:24:55).** Both run agents in the cloud, so work continues overnight or with the laptop shut. She stopped using local agents because of the disk space for worktrees and the heat (self-reported).

## What checks out

**The pyramid and the cost axis are not new in this video.** The five bands and the "cost" arrow match the slide described in [All code is slop (except mine)](2026-11-11-poteto-all-code-is-slop.md) (11 Nov), which lists the same layers in the same order and says the cost arrow points down. The bands also match [Deterministic engineering over "software factory"](2026-11-06-poteto-deterministic-engineering.md) (6 Nov). The analysis did not find a spoken explanation of what "v2" changes, and I could not see one in the stills. What is new here is the spoken cost argument and the two annotations ("hella expensive", "saves money"). So read "v2" as "the same pyramid, now argued in terms of money", not as a changed ordering.

**Don't automate a bad loop is the same slide as the 11 Nov talk.** That note describes the same three loops and the same "improve your loop before automating!" caption, and links the same warning in [Lessons from running a software factory (@andrestaltz)](../reading-notes/2026-11-10-andrestaltz-software-factory-lessons.md). What this stream adds is the short form "a factory is a trigger and a loop" and the explicit link to cost: more slop means more tokens.

**The weasel-word line is consistent with her 7 Dec post.** She says the same things: the term is too broad, the useful content is the technique list, and you build it yourself from code you own. The same pattern as in that note appears again: right after saying the checks are yours to own, the hosts point at their employer's products for the trigger and routine layer.

**Prose cost and evals match the 4 Dec note.** [Unstructured agent-facing text is a liability](2026-12-04-poteto-unstructured-text-liability.md) already argues that prose needs evals and that shrinking it helps. The new part is the money framing, plus the idea of replacing prose with a generator. No measurement of token savings was shown.

**"No broken windows" matches the 11 Nov "quick fixes considered harmful" slide.** In that talk a copied `setTimeout` workaround grew to 183 timers. The durable fix, a lint rule, is the same remedy.

**Observability as a trigger matches the Lightcone episode.** [The Rise Of AI Coworkers, Lightcone episode](2026-11-14-poteto-lightcone-ai-coworkers.md) has a whiteboard loop where an alert feeds repros into the run step, and the 11 Nov slide lists Datadog and Sentry among the triggers. See also [Always-on agents sleep between short runs (@TekonBurns)](../reading-notes/2026-11-13-TekonBurns-always-on-agents.md) for the always-on side.

**Bombadil exists.** I checked on 11 Dec: [antithesishq/bombadil](https://github.com/antithesishq/bombadil) is MIT licensed, described as "property-based testing for web and terminal UIs", and published on npm as `@antithesishq/bombadil`. Its manual documents `bombadil browser test` with `--headless`, `--time-limit` and `--exit-on-violation`, which is the shape you would want in CI. The 11 Nov note had already confirmed the repo and her claim that it caught a few UI bugs.

**The DevEx triangle is a published framework.** Flow state, feedback loops and cognitive load are the three dimensions in the 2023 ACM Queue article "DevEx: What Actually Drives Productivity". The new idea is only the application to agents, which is an opinion.

**Taste.** The Ira Glass passage is a well-known quote, and the advice (make a volume of work on a deadline) comes from that quote, not from the hosts.

**What does not check out, or is unproven:**

- The pre-release fuzzing project (VM plus computer use) is new in this stream. There is no repo, no bug counts and no run time, so it is self-reported. Bombadil is the only part you can inspect.
- The internal framework that lets PMs and designers ship features safely is self-reported. The 11 Nov note describes the framework as three rules for engineers (one folder per feature, import bans, no comments). It says nothing about non-engineers shipping with it.
- The "1,000 skills is 10% of context" figure is an illustration that assumes every skill is always loaded. Many harnesses load skill names and descriptions only, and read the body on demand.
- "Given enough tokens, all bugs are shallow", "levelled the playing field", "latency to knowledge is practically zero" and "a thousand pull requests that are all crap" are slogans or hyperbole.
- Unlimited tokens at her employer. Her cost advice may not transfer to a metered budget, though the advice (cheap deterministic checks first) is still sound there.
- The new language has no repo, spec or timeline, as with her 7 Dec reply.
- The Cloudflare-triggered cloud agent and the "I stopped using local agents" claim are self-reported and unnamed.
- "Ship at 85%" and "mute the word factory" are opinion. They sit a little oddly beside a 92-minute stream about factories, but the point (find the product first) is the same as the loop warning.

**Vendor plugs to treat as claims.** Both hosts repeatedly point at their employer's own bot and cloud-agent products as the way to set up triggers, routines, webhooks and cloud coding agents, and the on-screen "Automate Anything with Grok Bot" article is a vendor article. These are product pitches placed next to genuine advice. The technique list itself needs none of them.

## Useful replies

Read at about 16:50 Europe/London on 11 Dec. Most of the roughly 50 replies are praise, requests for summaries and bot-routing replies, which I ignored. The replies from the @grok account are summaries of the video and are not evidence. Several replies are complaints about the vendor's bot (support delays, memory, usage limits). They are off topic here, but they show who is reading.

- [@flanagse](https://x.com/flanagse/status/2131407885015900504): verification and QA at scale is the bottleneck now, and generating code stopped being the hard part a while ago. Opinion, but it agrees with the pyramid.
- [@thesevenmind](https://x.com/thesevenmind/status/2131417144747229684): software factories make code abundant and verification scarce, so the winners will be the teams that can reliably tell what should ship. Same point, put as an economic claim, with no evidence.
- [@fuzz_loop](https://x.com/fuzz_loop/status/2131420264722235747): asks whether the second reviewer goes before merge, after, or both. A good question, because the stream says human review is the most expensive layer and leaves unclear where an agent reviewer sits. No answer in the thread when I read it.
- [@manohhorse](https://x.com/manohhorse/status/2131414690987479362): says some of the takes seem counter to the day-to-day of many working software engineers, and questions whether speaking and promoting is her real work. The second half is a personal dig. The first half is a fair flag: the unlimited-token budget and the vendor setting are the reason much of the advice may not carry over.
- [@McDonaghMatthew](https://x.com/McDonaghMatthew/status/2131413907705401545): asks which tools and eval processes they use to evaluate models. Unanswered when I read it, and relevant because the stream treats evals as a cost.

## Related notes

- [Software factory is a weasel word; here is the technique list (@poteto)](2026-12-07-poteto-software-factory-weasel-word.md): the seven-group list shown on screen at about 31:11.
- [Deterministic engineering over "software factory" (@poteto)](2026-11-06-poteto-deterministic-engineering.md): the first pyramid image and the same objection to the term.
- [All code is slop (except mine) (@poteto)](2026-11-11-poteto-all-code-is-slop.md): the talk with the same pyramid, loop slide, Bombadil and outer-loop triggers.
- [Unstructured agent-facing text is a liability (@poteto)](2026-12-04-poteto-unstructured-text-liability.md): why prose needs evals and ablation.
- [The Rise Of AI Coworkers, Lightcone episode (@poteto)](2026-11-14-poteto-lightcone-ai-coworkers.md): the write, run, find loop and the Datadog trigger.
- [Lessons from running a software factory (@andrestaltz)](../reading-notes/2026-11-10-andrestaltz-software-factory-lessons.md): the warning against premature automation.
- [Don't vibe code your software factory (@zachlloydtweets)](../reading-notes/2026-11-04-zachlloydtweets-dont-vibe-code-your-factory.md): the same "build the loop before the factory" point from another author.
- [Always-on agents sleep between short runs (@TekonBurns)](../reading-notes/2026-11-13-TekonBurns-always-on-agents.md): triggers and always-on runs.
- [Applying it at Microsoft](compilation/applying-at-microsoft.md): the Copilot, ADO and headless CLI setup the mapping below builds on.

## Copilot mapping

This is a proposed port for Sam's GitHub Copilot factory (Python backend, TypeScript frontend), not a product claim and not something the stream says. Nothing here needs the hosts' products.

1. **Price the layers before adding any.** Measure, for one month, what each layer costs in your setup: CI minutes per PR, tokens spent on eval runs, and reviewer minutes per PR. Her "salary over hours" formula for human review is simple enough to run. Keep the pyramid order: codebase, then static analysis, then verification, then prose, then people. This is a measurement task, so nothing in the stream tells you the numbers.
2. **Move prose into checks and generators.** For each rule in `copilot-instructions.md` and any path-specific instruction files, ask whether Ruff, Pyright, ESLint, an import-boundary check or a template could enforce it instead. Where a rule is about "how it should look", try a generator or scaffold script that Copilot runs. Delete the prose rule once the check lands. Eval the rules that remain, as the unstructured-text note says.
3. **Do not copy the "1,000 skills" figure.** Count how much of your actual context the instructions and skills use in a real Copilot session, and use that number.
4. **Gate the automation on the human-verifies loop.** Before you add a schedule or webhook trigger, show that the manual loop (Copilot writes, a person reviews) has a low rework rate on a sample of recent PRs. If a person is still finding slop, add a lint rule, not a trigger. This is the three-loop slide as a checklist.
5. **Start with one trigger.** The best candidate, per the stream, is an observability alert. Route it to the repo as an issue or work item with the alert payload attached, and let the Copilot coding agent or the headless Copilot CLI investigate. On GitHub that is an Actions workflow on a webhook or schedule. On Azure DevOps it is a service hook or pipeline that runs the CLI, as the Microsoft compilation note describes. Start read-only: it comments or opens a draft PR, and a person decides. Check what your ADO setup allows before assuming cloud agents are available there.
6. **Try Bombadil on a staging web build.** The manual shows a headless run with a time limit and exit on first violation, so a nightly or pre-release CI job is straightforward. Do not run it on every PR. Keep it to the frontend, and keep the computer-use VM idea from the stream as something to watch, since nothing about it can be inspected.
7. **Give the agent human-equivalent read access, with least privilege.** From the DevEx slide: logs, query-performance views and the test runner, all read-only, in the agent's sandbox. This shortens its feedback loop and cuts what a reviewer has to chase.
8. **Answer the reviewer question explicitly.** Following @fuzz_loop: decide whether an agent reviewer runs before the human, after merge, or both, and record the cost of each. A reasonable default is before the human, scoped to what the checks cannot decide, with a person still approving.
9. **Keep a manual loop for the product.** Her "no product, no factory" point and the "ship at 85%" point are a prompt to keep factory work small. Cap the time on tool tweaking, as the buyhards segment suggests, and judge the factory by the product's output.
