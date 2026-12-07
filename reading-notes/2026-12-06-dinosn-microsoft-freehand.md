---
title: "Microsoft Freehand leaves harness decisions to the model (@Dinosn)"
date: 2026-12-06
source: https://x.com/Dinosn/status/2129464187109654584
author: "@Dinosn"
tags: [plugins, copilot-platform, vendor-pitch, self-reported]
status: current
---

# Microsoft Freehand leaves harness decisions to the model (@Dinosn)

Source: [@Dinosn, 6 Dec 2026, 06:33 Europe/London](https://x.com/Dinosn/status/2129464187109654584), linking [microsoft/FreeHand](https://github.com/microsoft/FreeHand). He is sharing the GitHub description, not posting from a Microsoft account. The post text is that description, cut off mid-sentence at "beats". There is no image or video on the post. The repo README includes a demo video that this note does not use. Early on 7 Dec 2026 (Europe/London) the post had 288 likes, 12 replies and 450 bookmarks. That is reach, not a measured win.

## The claim

[Freehand](https://github.com/microsoft/FreeHand) is a Microsoft Research agent harness, also on [PyPI as `freehand-ai` 0.1.3](https://pypi.org/project/freehand-ai/) (MIT, Python 3.10+, macOS and Linux only, marked Alpha). The idea is the Bitter Lesson applied to harnesses: a runtime prompt of about 200 words, one `bash` tool, a transcript the model can edit, and a meter for context size, tokens, cost and elapsed time. Strategy, tool choice, command timeouts and what stays in context are left to the model. Automatic compaction exists but is off by default.

The [paper](https://arxiv.org/abs/2612.02442) (1 Dec 2026) and README claim that, with frontier models, this scored highest and cost least in every setting they ran, and was fastest on average. The comparisons are against Codex, Claude Code, Gemini CLI, OpenCode, Pi, DeepSeek Harness and bash-only mini-swe-agent, on five benchmarks (Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1 and AutomationBench) and three model families (GPT-6-astra, Claude Opus 5.5 and Gemini 4 Carbon). Against first-party harnesses they report a 5.1 point higher mean score at 49% lower cost. They also say the order reverses with weaker models, where the first-party harness still wins.

## What checks out

The repo, security docs, usage docs, changelog, the checked-in system prompt and the paper line up with the post's description of the design. These scores and times are the authors' own evaluation, not an independent rerun. This note did not re-run the benchmarks.

| Claim | Verdict | Primary source |
|---|---|---|
| About 200 words and one bash tool | Checks out for the runtime prompt. [`src/freehand/prompt.md`](https://github.com/microsoft/FreeHand/blob/main/src/freehand/prompt.md) is 202 words and seven lines, plus a description of bash, an editable transcript path, and the meter. In a trusted folder, `AGENTS.md` or `CLAUDE.md` and one line per skill are also loaded. MCP servers are reached with bash, not added as extra tools. | prompt.md, [docs/usage.md](https://github.com/microsoft/FreeHand/blob/main/docs/usage.md) |
| The model edits its own context, and sees a meter | Checks out. After each turn the framework appends context size, tokens, cost and elapsed time to the prompt the model sees, not only to the operator's footer. `/context` opens the same transcript in an editor. | prompt.md, README, usage.md |
| Beats first-party harnesses on score, cost and time in every setting they ran | Self-reported. Point estimates in the paper's Table 2 do put Freehand first on official score and cost in all 11 settings. Some gaps are small: on Terminal-Bench Science with Claude Opus 5.5 the lead over Claude Code is 0.9 points (55.2% against 54.3%). The authors themselves say 2 to 6 point leads on the smaller benches (63 and 70 tasks) are underpowered on their own and should be read through the cross-benchmark tests. | Paper Table 2, Appendix G |
| 49% lower mean cost, and other harnesses 17 to 62% slower | Self-reported, with method caveats. Costs use a unified list-price table, not invoices. Some baseline usage logs were incomplete, which the paper says can only understate the baselines, so the cost gap is presented as conservative. The "17 to 62% longer" figure is not the full 191-round table. It comes from a same-machine, same-API lockstep rerun on 44 common completed tasks chosen as non-long-tail (including only two Terminal-Bench Science tasks). Main-table times are also normalised across hosts, concurrency and API speed. | Paper Appendix C, G and H; [docs/benchmarks.md](https://github.com/microsoft/FreeHand/blob/main/docs/benchmarks.md) |
| Weaker models still do better in a heavy harness | Reported by the authors, not independently checked here. On Terminal-Bench 4 they have Codex ahead with GPT-6 Sol (34.9% against 29.2%), Claude Code ahead with Claude Sonnet 5.5 (41.6% against 34.9%), and DeepSeek Harness ahead with DeepSeek V4.1 Flash (28.9% against 23.8%). | README, paper |
| Ready to drop onto a workstation | Does not check out as a production claim. The README and [docs/security.md](https://github.com/microsoft/FreeHand/blob/main/docs/security.md) are blunt: there is no sandbox and no approval prompt; commands run with your permissions, network and credentials. A `pre_bash` hook can refuse a command, and `/undo` is not a backup. They tell you to use a container or VM for code you do not trust. Experiments in the paper were run in Docker or QEMU/KVM. Install targets macOS and Linux; native Windows is listed as coming soon. Table 4 pins the other harness versions but lists Freehand with no version. GitHub Copilot sign-in is marked experimental. | README, security.md, paper Appendix C, changelog 0.1.3 |

Vendor framing to keep in view: the GitHub description itself says Freehand "beats" the first-party tools, the repo is part of a Microsoft Research AgentOpt series, and the README carries a Trendshift badge. Treat the headline numbers as a vendor eval until someone else reproduces them.

## Useful replies

@Dinosn did not follow up. The useful pushback is about safety and about not over-reading the scores.

- [@tinytiny241241](https://x.com/tinytiny241241/status/2129481370728841274) and [@EmunaEliran](https://x.com/EmunaEliran/status/2129551307333603734) point at the official security page: no sandbox, no approval prompt, container or VM for untrusted code, and macOS and Linux only. That matches the docs.
- [@blackpromptsec](https://x.com/blackpromptsec/status/2129715992003752185) puts it plainly: one bash tool is maximum capability and maximum blast radius. In production you want a sandbox, no network egress by default, and no secrets in the environment, because anything the model reads can steer the shell.
- [@getAgenticOS](https://x.com/getAgenticOS/status/2129563962056585519) warns against skipping the meter, and still wants budgets and an approval step for destructive commands.
- [@BenjieMalinao](https://x.com/BenjieMalinao/status/2129571164465045758) says the real story is the authors' own caveat: this pays off with frontier models, and with weaker ones a heavy harness still holds up, so extra rules were often crutches.
- [@DaviesZao](https://x.com/DaviesZao/status/2129574312025718842) agrees a short prompt and one bash tool is the right direction, but ownership does not disappear: who reviews a bad bash sequence, what is the rollback, and which acceptance check runs before "done"? The bitter lesson, in this view, is for the shell, not for the eval.
- [@partrita](https://x.com/partrita/status/2129670027712602539) asks whether the meter feeds back into the prompt or is only for the operator. The docs say it is appended for the model after every turn.
- [@wjmxqvp](https://x.com/wjmxqvp/status/2129733416861974964) and [@ProlabCH](https://x.com/ProlabCH/status/2129597817698336791) repeat the no-sandbox point, then plug their own products (a supervised DeepSeek Harness plugin, and Sibyl Memory). Treat those plugs as claims.

## Related notes

- [OpenAI's mcpfs mounts MCP servers as a filesystem (@mathieu_brglt)](2026-12-04-mathieu_brglt-openai-mcpfs.md): the same "use the shell, do not stuff every schema into the prompt" idea, also unsandboxed if the process can run a tool.
- [Programmatic tool calling is a layer on MCP, not a replacement](2026-11-20-programmatic-tool-calling.md): Code Mode and similar still sit on MCP; Freehand reaches MCP the same way, through bash.
- [The bitter lesson for agent memory (@arjunkmrm)](2026-12-02-arjunkmrm-bitter-lesson-agent-memory.md): keep a raw, searchable log. A model that prunes its own context is useful for the next turn, but it is not a substitute for an append-only record you can audit.
- [DeepSeekHarness super-agent design](2026-11-01-deepseekharness-super-agent-design.md): one of the baselines Freehand compares against.
- [Folder setup that is meant to stop lazy "fixed" claims (@bebuu_ai)](2026-11-11-bebuu_ai-claude-harness.md): a heavier, more prescriptive harness layout; useful contrast, not the Freehand pattern.

## Copilot mapping

Steal the pattern, not the Freehand runtime. Do not drop an unsandboxed, approval-free bash loop onto the factory laptop or into a GitHub-hosted coding-agent session. The experimental `freehand login copilot` path is not the same thing as the GitHub Copilot coding agent, and it does not remove that risk.

What is worth copying into the pstack-based factory (Python backend, TypeScript frontend, hosted on GitHub) is the small model-facing surface. Keep the coding agent's runtime instructions short and descriptive: say what the repo is and where the checks live, and do not prescribe a long workflow in prose. Prefer skills and a shell over stuffing every MCP schema into the prompt, in the same spirit as the mcpfs note. After a turn, show the model its own context size, token use, cost and elapsed time, so it can prune failed attempts instead of dragging them through a fixed window. Keep the raw transcript, Actions logs and pull request discussion as an append-only store for review, even when the model is allowed to edit what it sees next.

Hooks, Actions and the execution environment should hold the boundary the harness refuses to hold: a sandbox, no secrets in the shell environment, no network egress unless the task needs it, and an approval step for destructive commands. pstack's deterministic checks stay the gate. A shorter prompt is not a substitute for tests, review or a human on merge. If you try the idea, measure it on factory tasks with the models you actually use. The paper's own weaker-model results are a reason not to strip guidance until those numbers exist.
