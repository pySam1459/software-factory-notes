---
title: "You can only prompt what you can imagine: /reframe (@poteto)"
date: 2026-11-24
source: https://x.com/poteto/status/2125029185379008573
author: "@poteto"
tags: [skills-and-instructions, plugins, vendor-pitch]
status: current
---

# You can only prompt what you can imagine: /reframe (@poteto)

Source: [@poteto, 24 Nov 2026, 00:50 Europe/London](https://x.com/poteto/status/2125029185379008573). A short post launching a new `/reframe` skill in pstack, with a link to the [pstack listing for Grok Bot](https://x.ai/bot/plugin/9717366). There is no attached image or video; the link opens a marketplace page, not the skill file. A search for `from:poteto conversation_id:2125029185379008573` returned only this post, so there were no @poteto follow-ups in the thread at the time it was read (24 Nov 2026, shortly after 02:00 Europe/London).

## The claim

@poteto wrote: "you can only prompt what you can imagine", then "try the new /reframe skill in pstack - for when you know what you want but are struggling to communicate it. works great with /sharpen!"

The implied argument is that a vague prompt is often a vocabulary problem, not a willpower problem. If you cannot name the thing you want, an agent will fill in a nearby, generic version of it. `/reframe` is offered as a way to get better words before you ask for the work. "Works great with `/sharpen`" is @poteto's own recommendation, not a measured result.

The Grok Bot plugin link is a product plug for pstack on that marketplace. The skill itself lives in the public pstack plugin.

## What the skill actually does

The primary source is [`pstack/skills/reframe/SKILL.md`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) in [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack), on `main` as pstack 0.15.48. The README row matches the skill body.

`/reframe` is a meta-prompt. It does not implement the task. It starts from the operator's own files, code and description, not from a summary, and it is meant to teach expert words for what they are already building:

1. If the description could name more than one problem, list the two or three it could be, each with the term that names it and the sign that would tell it apart, then teach the words for the most likely one and say why.
2. Give 8 to 12 terms, ranked by how much each would change what gets built. For each term: a plain-sentence meaning, the part of the description it names, one real project, paper or system that uses it that way (with a link), and what it lets the operator ask an agent for.
3. Pick two or three neighbouring fields that solved the same shape of problem under other names. Say what carries over, where the analogy breaks, and which terms come back.
4. Name what they did not mention but should care about.
5. Rewrite their description with the new words.

The skill says to open every citation and confirm it uses the term that way, and to cut any link that cannot be confirmed. The front matter sets `disable-model-invocation: true`, and the README says it "runs only when you type `/reframe`".

`/sharpen` is the companion skill ([`pstack/skills/sharpen/SKILL.md`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md)). It also does not do the task. It asks for a deeper version of the same task, not a bigger one: what a top professional would do that was not asked for, the raw material they would start from, their methods and tools, and what other than the operator or the model would show the result is right. It then rewrites the prompt. The rewritten prompt is supposed to make the agent prototype any choice an experiment can settle, and leave product or preference choices to the operator. It also has `disable-model-invocation: true`.

That pairing matches the post: `/reframe` changes the words (and therefore the frame) for *what* you are asking; `/sharpen` then deepens *how* you ask, without doing the work.

## What checks out

| Claim | Verdict | Source |
|---|---|---|
| `/reframe` is a new pstack skill | Checks out. It was added on 23 Nov 2026, 22:32 Europe/London, in [commit 2dd5c0c](https://github.com/cursor/plugins/commit/2dd5c0ccc5b207dc23a69759871a35954082cbf7) / [PR #1324](https://github.com/cursor/plugins/pull/1324), first drafted as `/name-it` and then renamed to `/reframe` and written as a meta-prompt like `/sharpen`. | cursor/plugins `main` |
| The post is timely | Checks out. A further change, listing the two or three problems a vague description could be, landed in [commit 9e278fe](https://github.com/cursor/plugins/commit/9e278fe4d4ecd8bfe98b1b79bf4be662efb338cc) / [PR #1326](https://github.com/cursor/plugins/pull/1326) at 00:41 Europe/London on 24 Nov 2026, about nine minutes before the post. The commit message names pstack 0.15.48, which is the version on `main`. | cursor/plugins `main` |
| It is for when you know what you want but cannot say it clearly | Checks out against the README: "you can't name what you're building, so you can't ask an agent for it clearly." | pstack README |
| "Works great with `/sharpen`" | Opinion. The two skills are designed to be used in sequence, but this note did not run them together or measure quality. | Post only |
| The t.co link is the skill | It is not. It resolves to the Grok Bot plugin page, whose public text is a short pstack blurb and an "Add to Grok Bot" button. The skill text is in the GitHub repo above. | https://x.ai/bot/plugin/9717366 |

This note did not run `/reframe` or `/sharpen` on a real task, and it did not check whether the Grok Bot plugin snapshot is the same commit as `main`.

## Useful replies

Most early replies were "add this skill" messages to @bot, which routing replies then acknowledged. Those are not reviews of the skill.

A few replies are worth keeping, all as other people's opinions:

- [@binbinyiyilili](https://x.com/binbinyiyilili/status/2125046812604330494) agreed that `/reframe` then `/sharpen` is more useful than stacking adjectives, and added that it cannot invent a requirement you never thought of. That limit is real: the skill rewrites the operator's description, it does not discover a new product idea from nothing.
- [@haifeng1974](https://x.com/haifeng1974/status/2125045921625071904) treated the hook as a loop (let the model help you imagine, then let it help you prompt) and said it was useful for a client who only has "that feeling". The loop is a fair reading of the post, but it is also how you can fool yourself if you accept the new words uncritically.
- [@rainwaterJay](https://x.com/rainwaterJay/status/2125043418229559428) said the use case matched their own experience: knowing what they want and expressing it badly.
- [@uehaj](https://x.com/uehaj/status/2125045492803608783) wrote a long Japanese quote-post that tracks the skill closely: `/reframe` changes the frame so you can name what to build; `/sharpen` deepens the prompt without changing the frame; the skill does not do the work; citations must be opened and unconfirmed ones cut. That is a community explanation, not @poteto's text, but it matches `SKILL.md`.

## Related notes

- [pstack: plugin vs copied skills](../reading-notes/2026-10-28-pstack-plugin-vs-copied-skills.md): why pstack ships as a plugin, and what it means when a GHCP factory has to copy skills instead.
- [@_nogu66 on `/automate-me` (vs `/poteto-mode`)](2026-11-03-_nogu66-pstack-automate-me.md): another pstack skill that rewrites how you work, rather than doing the feature itself.
- [Tooling: pstack, verification and agents](compilation/tooling.md): the compiled pstack skill list. It will be stale on `/reframe` until that compilation is updated.
- [All code is slop (except mine) (@poteto)](2026-11-11-poteto-all-code-is-slop.md): the wider argument that better prompts do not replace checks in the codebase.

## Copilot mapping

GitHub Copilot documents [agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) as a directory with a `SKILL.md` (name and description in the front matter, plus instructions). You can add them for the [coding agent](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) and for [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills). There is no documented `disable-model-invocation` field like the one in the Cursor skill front matter. If you port these two skills, keep the description narrow (for example "Use when the operator invokes /reframe") and invoke them by name, so Copilot does not load `/reframe` on every vague request and burn tokens.

Adopt the pair as prompt-shaping skills, not as a substitute for `/poteto-mode` or the coding agent. A practical order on a Python or TypeScript task is: messy goal plus the relevant files into `/reframe`, check the terms and open the citations yourself, run `/sharpen` on the rewritten description, then hand that prompt to the coding agent or to a custom agent that will actually change the code. Leave product and preference choices with you, as `/sharpen` already asks.

Do not treat the rewritten prompt as ground truth. The skill can still pick the wrong frame, and "open every link" is an instruction to the model, not a guarantee. Skip auto-running either skill in a hook or an unattended workflow. They are for the moment when you know the outcome you want and cannot yet name it; they are the wrong tool once the task is already sharp, or when the missing thing is a test, a lint rule or a review, not a better noun.
