---
title: "Software factory is a weasel word; here is the technique list (@poteto)"
date: 2026-12-07
source: https://x.com/poteto/status/2130046873268334977
author: "@poteto"
tags: [trust-pyramid, verification, factory-design]
status: current
---

# Software factory is a weasel word; here is the technique list (@poteto)

Source: [@poteto, 7 Dec 2026, 21:08 Europe/London](https://x.com/poteto/status/2130046873268334977). Full text from `note_tweet.text`. The post links her AI Engineer talk, ["All Code Is Slop (Except Mine)"](https://www.youtube.com/watch?v=O_zcc6Xl12g). The post itself is text, not a video, so this note is written from the post and her follow-ups. Six minutes later she [replied to herself](https://x.com/poteto/status/2130048297712636033) with a meme: one astronaut pointing a gun at another, captioned "wait \"software factory\" is just good software engineering?" By about 00:25 Europe/London on 10 Dec 2026 the original had on the order of 15,000 likes, 480 replies and 27,000 bookmarks. That is reach, not a measured result.

## The claim

"Software factory" has, she says, become "a meaningless weasel word" and she hopes the term dies off. It was "perhaps useful a couple of months ago"; now she wants concrete techniques that improve outcomes with agents. She lists things extracted from the AIE talk, "big (not exhaustive)", that you can ask an agent to research and explain, and that an engineer can learn and implement in their own codebase.

Most of those techniques, she says, push agent judgement into determinism, which leads to more predictable results and "much more token efficiency as your codebase governs itself." They do not lock you into a vendor's proprietary products, because the checks are code you own. A "tiny sliver" still needs agent judgement (rules or skills), and those need evals so you can confirm they improve outcomes. "The best \"factories\" are the ones you build and design yourself with your own code!"

The seven groups:

1. **Codebase shape (the right thing is the easy thing).** Type systems, making illegal states unrepresentable, refinement types. Refactoring, deep modules, clear module boundaries. Codemods that edit the syntax tree rather than find-and-replace. Deleting dead code and legacy APIs so agents cannot copy the wrong pattern.
2. **Static analysis (catches problems before anything runs).** Type checking, custom lint rules, formatters. Architecture and import-boundary checks, dependency rules. Dead code and unused-export detection.
3. **Testing (checks behaviour on examples).** Integration and end-to-end tests ("less unit tests"). Snapshot, expect and golden tests. Property-based testing and fuzzing. Model-based testing, differential testing, contract tests. Mutation testing, which checks whether the tests would catch a bug.
4. **Formal methods (proves behaviour on all inputs).** Model checking with TLA+. Proof assistants such as Lean or Coq. SMT solvers such as Z3, and design by contract.
5. **Runtime (checks what actually happens in production).** Runtime verification, assertions, invariants. Deterministic simulation testing (she names FoundationDB and Antithesis), record and replay. Observability and tracing, feature flags, canary releases.
6. **The feedback loop (what makes all of the above usable by agents).** CI gates, hermetic and reproducible builds, sandboxed environments. Fast test loops, evals.
7. **Agent judgement.** Rules, skills, prompts and code review, only for things no tool above can decide.

In the thread she added a gap herself. Replying to [@DavidKPiano](https://x.com/DavidKPiano/status/2130052023764615677), she wrote: ["ah forgot to add statecharts and state machines to my list"](https://x.com/poteto/status/2130052859177881847) (105 likes). That reply belongs with group 4, next to TLA+.

## What checks out

This is the same pyramid as the earlier notes, spelled out as a reading list rather than a new method. [Deterministic engineering over "software factory"](2026-11-06-poteto-deterministic-engineering.md) (6 Nov) already quotes her calling the term marketing, and shows the five-band pyramid: codebase, static analysis, verification, prose, human review. The [All code is slop (except mine)](2026-11-11-poteto-all-code-is-slop.md) note covers the talk this post links, including TLA+ on notification flows, Lean on a virtualisation library, runtime verification with feature maps, and her line that these are old software-engineering tools that agents have made cheaper. The new post regroups that material into seven numbered buckets and adds items the earlier pyramid labels did not spell out: refinement types, AST codemods, mutation testing, differential and contract tests, deterministic simulation, hermetic builds.

The linked YouTube upload is that talk (AI Engineer, title "All Code Is Slop (Except Mine)"). The existing talk note used the conference livestream URL with a timestamp. Same talk, different upload.

What is not shown: no token-efficiency measurement, no comparison of unit tests against end-to-end tests, and no evidence that dropping the phrase "software factory" changes outcomes. "Much more token efficiency" is her claim. "Less unit tests" is a preference, not a result. Formal methods do not, in general, prove behaviour "on all inputs" of the implementation: a TLA+ model checks a model, and keeping that model in step with the code is the hard part, which she herself says in a reply (below).

"Doesn't lock you into any vendor" is fair for lint, types, tests and CI you commit. A later reply in the same thread points at a product. To [@tomus_sherman](https://x.com/tomus_sherman/status/2130084399819673724), who said the factory metaphor is about logistics (how work flows) rather than engineering quality, she replied that Grok Bot and Grok Build projects "solve this for you natively in a model neutral way" and linked [Cursor's Projects blog](https://cursor.com/blog/projects). Treat that as a product plug, not as part of the technique list.

## Useful replies

- [@tomus_sherman](https://x.com/tomus_sherman/status/2130083756425797766) and the follow-up above: the word can still name the assembly line (intake, flow, coordination), which is a different question from whether the code is good. Her answer was the product plug.
- [@returncode0000](https://x.com/returncode0000/status/2130085480158896618): "I don't see what's unclear about software factories. The term is well-defined." Disagreement with the "weasel word" framing, no counter-definition attached.
- [@EliottTeiss](https://x.com/EliottTeiss/status/2130071136994242857) (16 likes): likes the formal-verification workflow, but worries about keeping a TLA+ spec in sync with the code. An agent can maintain the spec, yet there is little guarantee that what the proof checks is what the code does. Mentions Kani as interesting and not yet widely shown to work. [@poteto replied](https://x.com/poteto/status/2130101474701324401): "yep, i'm making a new programming language to fix this." No language, repo or timeline is given. Separately, [to @sbalujaish](https://x.com/poteto/status/2130051332526489634) she said they have started writing more TLA+ and Lean specs, that it is "still difficult to keep them in sync with the actual code," and that it has helped find distributed-system bugs in Grok Bot notifications. That bug-finding is self-reported.
- [@romaschick](https://x.com/romaschick/status/2130072717512868057): TLA+ and proof assistants may be overtaken by better adversarial reviewer models, and they slow you down. Opinion, no evidence.
- [@RealLuizParente](https://x.com/RealLuizParente/status/2130080637386215674): mutation testing is the sleeper on the list, because coverage says the code ran and a mutation score says a test would fail if the logic broke. Useful for agent-written tests. Not a measured result.
- [@archoslabsxyz](https://x.com/archoslabsxyz/status/2130071186101121295): an AI quality gate failed silently for three weeks and the agent kept posting on its own judgement. The fix was code ("no score, no post"), not a better prompt. Anecdote, but it matches group 6: the gate has to fail closed.

Ignore @bot and @grok routing replies, and praise that only restates the post.

## Related notes

- [Deterministic engineering over "software factory" (@poteto)](2026-11-06-poteto-deterministic-engineering.md): the earlier post with the same objection to the term, and the pyramid image.
- [All code is slop (except mine) (@poteto)](2026-11-11-poteto-all-code-is-slop.md): the AIE talk this post extracts from.
- [Find state machines, check their rules, then show the flows (@poteto)](2026-11-08-poteto-formal-verification-statecharts.md): the statecharts and state machines she says she forgot to list.
- [Unstructured agent-facing text is a liability (@poteto)](2026-12-04-poteto-unstructured-text-liability.md): the eval she asks for on the "tiny sliver" of rules and skills.

## Copilot mapping

Use the seven groups as a checklist for Sam's GitHub Copilot factory (Python backend, TypeScript frontend), not as a reason to rename anything. The factory label is irrelevant; the gates are not.

Put the cheap deterministic layers in required Actions checks: Pyright strict, `tsc`, ESLint and Ruff, import-boundary checks, and a ban on copying deleted legacy patterns. Prefer integration and end-to-end tests where they catch user-visible breaks, but do not delete unit tests on the strength of "less unit tests." Add mutation testing only on a small, important module first, because it is slow.

For formal methods, keep TLA+ or statecharts on one costly flow, and record how the model is kept in sync with the code. Do not treat a passing model as a proof of the implementation. Her "new programming language" reply is not something to wait for or adopt.

Runtime items (assertions, flags, canaries, traces) are the production safety net around the coding agent, not a substitute for the PR checks. Sandbox the agent and make the CI gate fail closed.

Keep skills and Copilot instructions for judgement calls, and eval them as the unstructured-text note describes. Do not add a Grok Bot or Grok Build project because of the logistics reply; that is a vendor suggestion beside a list whose point is that the checks are code you own.
