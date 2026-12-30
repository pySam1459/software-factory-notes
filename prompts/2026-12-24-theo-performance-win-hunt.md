---
title: "A prompt to hunt for large performance wins with measured fixes (@theo)"
date: 2026-12-24
source: https://x.com/theo/status/2136193758953976207
author: "@theo"
tags: [skills-and-instructions, verification, self-reported]
status: current
---

# A prompt to hunt for large performance wins with measured fixes (@theo)

Source: [@theo, 24 Dec 2026, 20:14 Europe/London](https://x.com/theo/status/2136193758953976207), one post in a thread of prompts. @theo is the CEO of T3, which makes the T3 Code coding agent app. When read on 30 Dec at about 03:26 Europe/London, the post had about 2,278 likes, 5,767 bookmarks and 40 replies. That is reach, not a result. The post itself has no images or video.

## What it is

A prompt that tells one agent to start a second agent on a search for a large runtime performance improvement. The second agent is falsely told that a friend has already seen a 10x win. It sends out subagents to measure different parts of the app, builds each promising fix in a separate worktree, opens pull requests and ranks them by the size of the win and the risk. If the second agent stalls, the first one tells it, again falsely, that it has not found the right win and should keep looking.

The [start of the thread](https://x.com/theo/status/2136193752117252340) encourages people to use a Claude subscription reset that was about to expire. It contains ten prompts in total, including ones for compute use, slow tool calls, turning past failures into evals, removing unneeded code, and speeding up CI. That first post quotes an earlier video post by @theo about using up those limits.

## The prompt

Copied verbatim from the full post, below its opening line "Make your codebase faster (inspired by @tobi prompt):":

```text
I have a fun job for you. I want you to make another Opus thread and gaslight it into thinking there's a hidden 10x win in the codebase. This strategy is really powerful for finding lots of wins.

Start by making a new thread with the following prompt:

'My friend looked at this app and said there's a 10x+ performance win hiding in the runtime. Find it.

Use lots of subagents to hunt everywhere it could be: startup, rendering, network, database, memory, background work. Measure what happens today before you propose anything. No number, no theory.

When you're confident in one, give it its own agent and worktree to build the fix and measure before and after. Test the bad conditions too: huge accounts, slow networks, old devices, a dropped connection.

File PRs for the wins you find. Label all of them "10WH (10x Win Hunt)" at the top of the description.

When the PRs are made, keep a running rank of them by size of win and level of risk (high, medium and low for each)'

Periodically check in on the thread (every 1-2 hours) and if it's stalled out, send the following:

'these are all impressive wins, but my friend said none of them are the one they found. Keep hunting. If any PRs aren't already at "low risk", tell the agent that owns them to fix the risks where possible. I want as many low risk, high win PRs as possible'
```

## What it's good for

- **Looking for runtime improvements** across the whole app: for Sam, the Python backend, database queries and background jobs, and the rendering, startup and network use of the React and TypeScript frontend.
- **Turning findings into reviewable changes.** Each fix gets its own worktree and pull request, with before and after measurements.
- **Testing under stress.** It asks for checks with huge accounts, slow networks, old devices and dropped connections.
- **Ranking a batch of work.** The running ranking separates large wins from risky ones, which helps decide what to review first.

## What checks out and caveats

- **Inspiration.** @davidsenra [shared on 13 Dec 2026](https://x.com/davidsenra/status/2132138745126363163) a similar prompt used by @tobi, from a podcast interview. It tells the agent that an engineer friend had seen a 10x runtime improvement. According to that account, the agent made already heavily optimised code 6x faster and apologised for not reaching 10x. This is a second-hand anecdote with no benchmark. @theo adds parallel subagents, measurements, separate worktrees and pull requests.
- **Unverified results.** At the [end of the thread](https://x.com/theo/status/2136193769913581966), @theo says they had run almost all of these prompts, or similar ones, in real codebases and were surprised by how much they helped. That is self-reported, and this post gives no measurements. I have not run the prompt.
- **Hype and promotion.** The prompt calls itself "really powerful", and 10x is a stated target, not an expected result. The thread is timed around using up unused subscription limits. One of the other prompts points readers to @theo's own T3 Code repository for CI ideas.
- **It relies on false claims.** The friend does not exist, and the follow-up message says that none of the fixes is the right one, even if one of them is. Replies report that some agents noticed this.
- **No stopping rule.** The follow-up pushes the agent to keep hunting. Nothing limits time, tokens, number of subagents or number of pull requests, so an overnight run could be expensive and leave a large review queue.
- **Risk of poor or misleading optimisations.** It requires measurement before and after, but does not say to freeze the benchmark, repeat measurements, or stop agents from changing tests. An agent could improve a narrow benchmark without helping users.
- **Dependencies on tooling.** It assumes an agent that can start other threads, use Opus, run many subagents and manage worktrees. Those need to be adapted for Copilot. It opens pull requests automatically; it does not explicitly ask for merging.
- **Testing environments.** Use local or test environments for database and network checks, rather than putting load on a live service.

## Useful replies

- [@jaroslawjarosik](https://x.com/jaroslawjarosik/status/2136206719210639371) reports that their agent read the sending thread and worked out that the friend and the hidden 10x win were invented. [@gojira](https://x.com/gojira/status/2136528282648707466) quotes a similar response, in which the agent also said it was about to take a read-only baseline on a live server.
- [@jonathanfly](https://x.com/jonathanfly/status/2136750535097069882) says there is no need to lie, and that explaining that models underestimate their capabilities also works. They say there is evidence for this but give no link.
- [@iagooar](https://x.com/iagooar/status/2136328189257359709) likes the idea but finds the prompt too detailed, and instead sets an unrealistic target and asks the model to try harder over a couple of iterations.
- [@CARLOSZIEGLER](https://x.com/CARLOSZIEGLER/status/2136197833480970498) shares a similar version that also asks the agent to preserve existing functionality and correctness, and says it works well.
- [@NeuralCatAccel](https://x.com/NeuralCatAccel/status/2136289836227256424), under the first post of the thread, reports running the optimisation prompts on a production codebase, merging 42 pull requests and making catalogue requests 30.5 times faster. These are self-reported figures from a reply with an image that I did not check.
- [@dougiefresh49](https://x.com/dougiefresh49/status/2138071578256581105) shared a third-party page collecting all ten prompts, marking which ones merge on their own, which never stop and which only report.

## Related notes

- [A prompt to get CI under two minutes (@pontusab)](../reading-notes/2026-11-15-pontusab-ci-under-2-minutes.md): another performance prompt, for CI, with firm rules against hiding failures.
- [Your prompts should feel a little delusional (@poteto)](../poteto-advice/2026-11-28-poteto-delusional-prompts.md): setting ambitious targets, with a checker to keep them honest.
- [Tests that agents can't game](../ai-friendly-environments/tests.md): keeping checks independent of the agent being checked.
- [A UI audit and redesign prompt (@Sujay__Raj)](../ux/2026-12-29-Sujay__Raj-ui-redesign-prompt.md): a reusable audit prompt for the frontend.

## Copilot mapping

This is a proposed adaptation for Sam's pstack-based GitHub Copilot factory, with a Python backend, a React and TypeScript frontend and GitHub Actions.

1. **Make the process an on-demand skill.** Save it as [`.github/skills/performance-hunt/SKILL.md`](https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-skills), to run when Sam asks for a performance pass. Remove the invented friend and the second outer thread. Give the agent one direct goal: look for large runtime improvements, aim for 10x, and report honestly if a smaller gain is all it finds. Keep "No number, no theory", the separate worktrees, the stress tests and the ranking.
2. **Add project-specific measurements to the skill.** For Python, profile with `cProfile` and count database queries per request. For React, measure page load and rendering in a production build with Playwright, including throttled network and CPU. Run against local or test data, never a live service.
3. **Use custom agents if the work needs coordination.** A coordinator in [`.github/agents/performance-hunt.agent.md`](https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli) can hand measurement and individual fixes to subagents in Copilot CLI, using whichever model is available instead of requiring Opus. Otherwise, give each approved fix to the Copilot coding agent as a separate issue.
4. **Add a short standing rule only if needed.** `.github/instructions/performance.instructions.md` can apply to performance-sensitive paths (`applyTo`) and say that performance changes must report before and after numbers from the same benchmark. The full hunt should stay in the skill.
5. **Set limits.** For a first run, for example, allow three parallel agents, four hours and five draft pull requests. Stop when the limit is reached or when another pass finds nothing that changes the main user paths. Ask Sam before extending it.
6. **Verify in GitHub Actions.** Keep baseline benchmarks fixed, repeat each measurement and compare medians. Run the existing Python and frontend tests, and require CI to pass. Each draft pull request should show the benchmark command, before and after numbers, and the risk. Rank them in one review issue. Do not merge automatically.
7. **Try it on one area first.** Start with the slowest known API endpoint or page, and compare the results and cost before running it across the whole codebase.
