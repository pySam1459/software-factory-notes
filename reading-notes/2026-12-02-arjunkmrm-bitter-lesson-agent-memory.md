---
title: "The bitter lesson for agent memory (@arjunkmrm)"
date: 2026-12-02
source: https://x.com/arjunkmrm/status/2128150195246661867
author: "@arjunkmrm"
tags: [always-on-agents, self-reported, vendor-pitch]
status: current
---

# The bitter lesson for agent memory (@arjunkmrm)

Source: [@arjunkmrm, 2 Dec 2026, 15:32 Europe/London](https://x.com/arjunkmrm/status/2128150195246661867), pointing at the essay [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) on hatchery.build. The full text of the post is in `note_tweet.text`. There is no image or video on the post, and no author follow-ups in the thread by early evening the same day (around 18:00 Europe/London). Reach was on the order of 300 likes, 29 replies and 15 quotes. That is not evidence the scores hold.

The author builds [Tardigrade](https://tardigrade.sh/), a TypeScript actor framework over an immutable event log, and Hatchery, a product for running custom memory benchmarks. The essay ends with a pitch to try Hatchery. Treat the scores as a vendor-affiliated write-up, not as an independent leaderboard audit.

## The claim

The tweet is sharper than the essay. It says an agent running SQL on its own event logs "achieves SOTA on all major memory benchmarks, and scales with model intelligence," and that "dreaming doesn't add meaningful gains over raw logs as models get more capable." Engineered memory stores, it argues, lose task-relevant information at compression time; searching the uncompressed log defers that loss until query time. As models get better at search, a hand-built store becomes the bottleneck. The essay also sketches a hierarchy of derived views over an immutable event log (a hot cache, an index of pointers, and the log itself), but says that design is not implemented or measured here.

The essay's wording is more careful: raw-log search "beats or matches" specialised stores, and "sets the Pareto frontier on cost and accuracy." The setup is Tardigrade's `log` and session libraries: no encoding or consolidation, only closed-loop [SQLite FTS5 search and read-only SQL](https://tardigrade.sh/docs/libraries/log) over append-only events. Multi-session benches get four tools (`sessions_list`, `sessions_search`, `sessions_read`, `sessions_query`). Single-session benches get `describe`, `search` and `query`. A separate "dreaming" arm, modelled on Anthropic's idle-time wiki, writes notes after each task.

Five benches are cited: [DolphinBench](https://github.com/mem0ai/dolphinbench) (600 tasks, about 500K tokens), LongMemEval V1 and V2, BEAM (100K to 10M tokens), and Continual Learning Bench (`database_exploration`, 40 episodes, with a wiki arm). Prompts for BEAM-100K, 500K and 1M were tuned on 20 questions from the BEAM-100K set, which the authors say matches how others run those benches. Models compared include GPT-6 Luna, GPT-6.1 Terra and GPT-6.1 Sol, plus Opus 5.5, Sonnet 5.5 and Haiku 5.5 on the continual-learning suite.

The headline numbers in the essay (all theirs, unless noted):

- DolphinBench, leaderboard model GPT-5.6 Luna: raw logs 85.7% at $4.73, against Graphon 84.0% at $11.84 and Mem0 70.7% at $96.21. The essay itself marks Graphon V1 as self-reported.
- LongMemEval V1: 94.6% on S and 92.2% on M, claimed as the lead.
- LongMemEval V2: 79.8%, "close behind" AgentRunbook-C at 81.2%, which also searches raw transcripts, with `grep` over files rather than SQL over events.
- Scores rise with a stronger model on every bench. On DolphinBench, GPT-6 Luna to GPT-6.1 Sol is 87.2% ($2.47) to 93.8% ($36.38). The gain from a stronger model grows with history size (for example +6.4 points on BEAM-100K and +13.8 on BEAM-10M, 53.2% to 67.0%).
- On Continual Learning Bench, raw logs roughly double a stateless baseline on frontier models (0.422 to 0.768 mean reward on Opus 5.5; 0.282 to 0.727 on GPT-6.1 Terra; means over five runs). Adding the dreaming wiki helps smaller and mid-tier models, shrinks to noise on GPT-6.1 Sol, and is slightly negative on GPT-6.1 Terra and Opus 5.5. Wikis are a scaffold for weaker models; stronger models reconstruct what they need from the log. One worked example: after a schema migration, a weaker model with a wiki still guesses the wrong price column, while a stronger model with only the log finds the post-migration field and answers in one query.

The 2019 essay [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) is the named frame: general search and learning tend to beat systems packed with human domain knowledge. The author applies that to memory stores.

## What checks out

The cited benches are real: DolphinBench is a public Mem0 repo, and the essay links official result trees for Built-in, Hindsight, Mem0, Honcho and Supermemory. [Graphon V1](https://github.com/mem0ai/dolphinbench/pull/12) is an open pull request titled as a self-tested 504/600 (84.0%) result, which matches the essay's own caveat. Tardigrade and its log library are real products. Anthropic's write-up of agent memory and dreaming, Codex's session summaries, and the Letta sleep-time compute paper are cited as background, not re-run here.

The tweet's "SOTA on all major memory benchmarks" does not match the essay. On LongMemEval V2 the raw-log system is second to another raw-transcript search method. "Beats or matches" and "Pareto frontier on cost and accuracy" are the claims to discuss, and even those are the authors' own runs. The setup code is said to live at [clavia-labs/agent-memory-benchmarks](https://github.com/clavia-labs/agent-memory-benchmarks), but that repo returned 404 from a public fetch, so the numbers could not be re-run from this note. Dollar costs and the percentage points above are self-reported. Tuning BEAM prompts on questions from BEAM-100K is a leakage risk, even if it is common practice. The L0/L1/L2 hierarchy is a design sketch only.

Useful limits from the thread, mostly unanswered by the author:

- [@ludamad_](https://x.com/ludamad_/status/2128176886375149686) wants a more pessimistic bench: raw-log search may fail when the history is full of misleading noise.
- [@AnshSaxena96338](https://x.com/AnshSaxena96338/status/2128183637120364643), [@dmalmros](https://x.com/dmalmros/status/2128156331005624537) and [@jurlycat](https://x.com/jurlycat/status/2128166023073509592) ask what happens to latency and query cost once the log is huge (millions of rows, or until queries "choke"). The essay admits that searching the log on every turn may be too slow for user-facing work, which is why it wants cheaper derived views, but it does not measure p95 or a size cliff.
- [@feynwarrwen](https://x.com/feynwarrwen/status/2128157522154647917) still finds dreaming useful when facts change over time, as a careful compaction that clears conflicts. That is a different job from the 40-episode SQL suite, and it does not refute the "strong models, no extra gain" result on that suite.
- [@willium](https://x.com/willium/status/2128186312062894396) asked whether the SQL is a vector lookup. It is not: the tools are lexical FTS5 search plus read-only SQL, with a `describe` tool for the schema.
- [@_svs_](https://x.com/_svs_/status/2128184655916757318) describes a related index: a tree-sitter outline of markdown that the agent must read before the full file. That is closer to the essay's L1 "scent" pointers than to a compressed store that replaces the log.
- [@chenj7](https://x.com/chenj7/status/2128186456761901317) noted the overlap with event sourcing. [@cleverhoods](https://x.com/cleverhoods/status/2128167249747820551) argued this is progressive disclosure, not learning. Both are fair readings of a log-plus-search design.
- Ignore vendor plugs for other memory or "state modelling" products, and quotes that only restate the DolphinBench figures.

## Related notes

- [Always-on agents sleep between short runs (@TekonBurns)](2026-11-13-TekonBurns-always-on-agents.md): Anthropic's idle-time memory and dreaming, with the gap that a dreaming pass should stay reviewable. This essay is evidence that, on stronger models, that pass may add little if the raw log remains searchable.
- [Long-lived data, short-lived code (@smehmood)](2026-11-08-smehmood-choreography-over-durable-workflows.md): keep a causal log of what happened; do not throw away history when the running code is cheap to replace.
- [Folder setup that is meant to stop lazy "fixed" claims (@bebuu_ai)](2026-11-11-bebuu_ai-claude-harness.md): a small, static MEMORY.md is the opposite pattern (compression with no raw log behind it).

## Copilot mapping

Steal the pattern, not the Tardigrade runtime and not Hatchery. Sam's factory already has transcripts, pull request discussion, Actions logs and Copilot session history. Keep those as an append-only store the coding agent can search, instead of relying only on a compressed memory file. A first version can be `rg` or a small SQLite FTS index over session transcripts, plus a tool that can read a verbatim window, in the same spirit as AgentRunbook-C's file search. Do not delete the raw log when you add a summary or a wiki.

Use sleep-time "dreaming" only as an optional, reviewable index for weaker models or for busy user-facing turns, and measure it on your own traces. On strong models, prefer query-time search. Do not treat the published DolphinBench or BEAM figures as a reason to skip an eval on factory tasks, and do not tune prompts on the questions you will later score. Watch cost and latency as the log grows; the essay does not give a p95. pstack's deterministic checks stay the gate. A better memory search is not a substitute for tests, review or a human on merge.
