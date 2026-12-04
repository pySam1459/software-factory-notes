---
title: "Unstructured agent-facing text is a liability (@poteto)"
date: 2026-12-04
source: https://x.com/poteto/status/2128593148456898836
author: "@poteto"
tags: [skills-and-instructions, evals, comments, verification, self-reported]
status: current
---

# Unstructured agent-facing text is a liability (@poteto)

Source: [@poteto, 3 Dec 2026, 20:52 Europe/London](https://x.com/poteto/status/2128593148456898836), with a self-reply nine minutes later that is the load-bearing part of the thread: [here's a prompt you can try](https://x.com/poteto/status/2128595523787431957) (3 Dec 2026, 21:01 Europe/London). Sam asked for that follow-up to be read with the post. There is no image or video on either post. By the afternoon of 4 Dec 2026 (around 18:12 Europe/London) the original had on the order of 7,000 likes and the prompt reply had on the order of 10,800 likes and 26,000 bookmarks. That is reach, not a measured eval.

## The claim

The original post is short advice, not a benchmark report: most if not all unstructured text in a codebase is a liability; if you are being disciplined you should run evals, and you may be surprised that the text can hurt model performance; it is better to make the rule obvious in code so no text is needed.

She answered two early questions in the same hour. To [@garima2510](https://x.com/garima2510/status/2128595167141892565), who asked whether comments count as unstructured text, she said yes, and pointed at pstack's `/no-comments` skill. To [@Unfettered_on3](https://x.com/Unfettered_on3/status/2128595454552343033), who asked whether docstrings and comments were still standard with agents, she wrote: "agents don't need it." When [@nimarblu](https://x.com/nimarblu/status/2128606454743519284) posted a screenshot of Claude Opus 5.5 Extra High spinning up many parallel "Audit ..." subagents against the prompt, she replied "try neon too!" (a model suggestion, not a result). The screenshot only shows planning, not a scorecard, and is not included here.

The follow-up prompt is the part to keep. It asks an agent to audit all unstructured agent-facing text in the repo (AGENTS.md, skills, cursor rules, architecture and spec markdown) and replace as much as possible with executable code, types, lints and tests, then "prove empirically what text actually earns its context window." The four steps, in full, are:

1. Inventory: list every doc, rule and skill file, its byte size, and classify each claim as restating code or types (delete); mechanically enforceable (convert into a linter, compiler check, typed API or test, then delete the prose); or an irreducible judgment call (a candidate to keep, only if concise).
2. Prune and enforce: move enforceable rules into CI, lints and tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.
3. Run a blinded ablation eval before keeping any remaining instructions or skills. Pick one or two representative real tasks from the repo with an objective rubric and stress tests. Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least two points). Run three fresh isolated replicates per condition on clean commits that differ only in the text under test: (A) full current instructions and skills, (B) domain-only instructions, (C) minimal root instructions only, with zero skills or extra docs. Audit transcripts for leaks (which files were actually opened, versus merely sitting in the system prompt). Grade blinded diffs and built artefacts only, with branch names, SHAs and notes stripped, using a separate judge model plus automated probe tests.
4. Report the scorecard, which docs or skills were never opened, and where extra text hurt or helped. Delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.

The eval, not the deletion pass, is what makes the prompt more than "delete the markdown."

## What checks out

`/no-comments` is a real pstack skill on [cursor/plugins `main`](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md). It spawns the Comment Sicko reviewer, acts on accepted findings, and offers to encode constraint comments as a type, runtime check, test or CI lint after approval. That matches the "comments count; encode them" reply. It is not the same as this new prompt: `/no-comments` works on comments in a diff, and does not run a blinded A/B/C ablation of AGENTS.md and skills. A search of the plugins repo did not show this audit prompt landed as an official new pstack skill. [@jeremylongshore](https://x.com/jeremylongshore/status/2128900929885761794) later said they had turned it into a third-party "earned-context" skill; that is not official pstack.

The post does not include @poteto's own eval numbers. Community shrink reports are self-reported and often skip step 3. [@mscccc](https://x.com/mscccc/status/2128848598263591351) (139 likes) said they cut agents.md from 9.8kb to 1.8kb. [@amritwt](https://x.com/amritwt/status/2128886944130334965) said a work AGENTS.md went from 70 KB to 16 KB "just by using this prompt." [@apexdodge](https://x.com/apexdodge/status/2128661921939509695) claimed a 97% cut, seven new lint rule families and 15 files deleted, "despite lots of tokens burned." [@seaplo_](https://x.com/seaplo_/status/2128905028220211448) described deleting about 95% of project docs after a "new hire" metaphor, with no eval. [@fizzychicken](https://x.com/fizzychicken/status/2128779375457812875) (381 likes) said they pasted only the first paragraph, that Opus moved rules into Python, spawned 79 subagents, cut their agent markdown by 50%, and burned $17 of tokens in ten minutes. Treat all of those as claims, not as proof the ablation works. [@hijaidev](https://x.com/hijaidev/status/2128896045442863533) and [@claudeebum](https://x.com/claudeebum/status/2128639897624105076) said the run removed all agent skills, or the entire AGENTS.md; that is a warning about doing step 1 and 2 without step 3.

The best caution in the thread is [@broomva_tech](https://x.com/broomva_tech/status/2128884079886012815): one or two representative tasks with three replicates measure the common path. A rule written after a rare incident (a migration run twice, a secret printed into a log) will look like dead weight until the day it would have mattered. If that incident can be replayed, the rule belongs in a test anyway; if it cannot, the common-path ablation was never going to measure it. [@AllGr8Things](https://x.com/AllGr8Things/status/2128840531039982019) added practical risks: conduct and locked decisions that no compiler can check, scripts that already read AGENTS.md, merge conflicts on a hot file, and strict lints with false positives. [@AntonyShakirov](https://x.com/AntonyShakirov/status/2128763938901049850) gave the clean encoding example: "never deploy without a review" should be a hook that blocks the deploy, then the line can go. [@velpoow](https://x.com/velpoow/status/2128728909902737579) and [@aChow_hz](https://x.com/aChow_hz/status/2128692260737081548) stressed the same load-bearing step: the scorecard, never-opened files, and probe tests, otherwise you are only swapping vibes.

This is the same programme as @poteto's inverted pyramid: put the rule in the codebase, in static checks and in tests, and keep prose thin. The new piece is a concrete way to prove which leftover instructions still earn their context.

## Related notes

- [Deterministic engineering over "software factory" (@poteto)](2026-11-06-poteto-deterministic-engineering.md) and [All code is slop (except mine) (@poteto)](2026-11-11-poteto-all-code-is-slop.md): the pyramid that this prompt operationalises.
- [Banning comments](../ai-friendly-environments/comments.md) and [Principles](../ai-friendly-environments/principles.md): turning a rule into a check, which is step 2 of the prompt, and the older comment ban that `/no-comments` automates.
- [Tests that agents can't game](../ai-friendly-environments/tests.md): the probe tests in the ablation still have to be able to fail.
- [Folder setup that is meant to stop lazy "fixed" claims (@bebuu_ai)](../reading-notes/2026-11-11-bebuu_ai-claude-harness.md): a small, static MEMORY.md without an eval is the pattern this prompt is meant to catch.
- [Your prompts should feel a little delusional (@poteto)](2026-11-28-poteto-delusional-prompts.md): ambition is cheap without a checker; here the checker is the blinded ablation.

## Copilot mapping

Run this as a reviewed, branch-only pass on Sam's GitHub Copilot factory, not as a standing instruction that deletes markdown unattended. Inventory `.github` Copilot instructions, custom agents, skills, hooks and any AGENTS.md or cursor-style rule files. Move anything mechanically enforceable into Actions, lints (for example ruff or ESLint), types, tests or a hook (for example, block a deploy or a merge until a review exists). Keep `/no-comments` for comments in the diff; do not treat it as a substitute for the ablation.

The eval is the part to insist on. Pre-register the prune rule, use one or two real factory tasks plus any incident you can replay as a test, run isolated replicates that differ only in the instruction text, and grade with a separate judge plus probe tests. Log which instruction files were actually opened. Do not keep or delete a skill only because a single run shrank a file. Community percentages (70 KB to 16 KB, 9.8kb to 1.8kb, 97%) are self-reported and were not checked.

Do not install a third-party "earned-context" port as official pstack. Budget the tokens: a wide inventory can spawn many subagents. Watch for scripts or workflows that still read the old instruction files, and do not auto-merge a deletion PR. Rare judgment calls that no test can yet replay can stay, but only if they are short. pstack's deterministic checks remain the gate. A thinner AGENTS.md is not a substitute for a red test.
