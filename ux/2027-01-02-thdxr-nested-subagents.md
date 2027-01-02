---
title: "Nested subagent panel with curved guide lines (@thdxr)"
date: 2027-01-02
source: https://x.com/thdxr/status/2139166286458630302
author: "@thdxr"
tags: [agent-ux, skills-and-instructions]
status: current
---

# Nested subagent panel with curved guide lines (@thdxr)

Source: [@thdxr, 2 Jan 2027, 01:06 Europe/London](https://x.com/thdxr/status/2139166286458630302), a short post with one image: "new nested subagent ui is cute". @thdxr's bio says they build @opencode at @anomalyco. When read on 2 Jan at about 01:44 Europe/London, the post had 95 likes, 10 bookmarks and 13 replies. That is reach, not a result. The post quotes no other post.

## The claim

The author shares a new interface for nested subagents. The text does not name the product, but the screenshot shows OpenCode tasks, and the design matches the activity list in the [OpenCode repository](https://github.com/anomalyco/opencode), which is open source under the MIT licence.

## What the image shows

![OpenCode activity panel showing four subagents, with two nested under a dimmed parent, above a count button](agent-components/2027-01-02-thdxr-nested-subagents-overview.png)

*The full screenshot. A dark rounded panel sits above a small button reading "4 subagents".*

![Three rows showing a dimmed parent and two indented children joined by a thin curved line, with times aligned on the right](agent-components/2027-01-02-thdxr-nested-subagents-branches.png)

*Close view of the parent and its two children.*

![Close view of the button with a dotted grid icon and the text 4 subagents](agent-components/2027-01-02-thdxr-nested-subagents-count.png)

*The count button. The count includes all four visible rows, both parents and children.*

## Key patterns

- **One quiet panel.** All four subagents share a single dark surface with rounded corners, a faint border and a soft shadow. There are no dividers or separate cards between rows.
- **Task names first.** Each row has a small star icon, the task in plain words and a time. Times line up in one column on the right.
- **Hierarchy from indentation and thin lines.** Child rows sit slightly to the right. A thin grey line drops from below the parent's icon and curves into each child, stopping at the last one.
- **Idle work is dimmed.** The first row is noticeably darker than the others, while its two children remain brighter.
- **Details stay out of the way.** The main screen only needs the count button. The source code describes the larger panel as a popover above the message composer.

## What checks out

- **The hierarchy is in the code.** [PR 77065](https://github.com/anomalyco/opencode/pull/77065), merged on 29 Dec 2026, says nested subagents previously appeared flat, indistinguishable from top-level ones. It places each subagent under the one that started it. The [current layout code](https://github.com/anomalyco/opencode/blob/dev/packages/desktop/features/subagents/src/panel/nest.rs) uses a 16-unit indent per level, orders siblings by start time and draws 1-unit guide lines with a small curved elbow. The lines use a solid colour so that overlapping segments do not become darker, and they are hidden from screen readers.
- **Released.** Both the nested list and the idle-parent fix are listed in the [v2.7.0 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) from 29 Dec 2026. A [later change](https://github.com/anomalyco/opencode/pull/77383), merged on 30 Dec, puts scripts and the agents they start into the same hierarchy.
- **Controls not visible in the screenshot.** The [panel code](https://github.com/anomalyco/opencode/blob/dev/packages/desktop/features/subagents/src/panel/mod.rs) says hovering a row replaces its time with a Stop button, which asks for confirmation. The panel scrolls after 270 points in height, and long titles fade out before the time column, as the first title does in the screenshot.
- **Idle parents.** Before [PR 77069](https://github.com/anomalyco/opencode/pull/77069), a running child could appear under an unrelated row if its parent went idle. Idle parents now stay visible as dimmed context. The dimming alone does not say "idle", which relies on the reader knowing the convention.
- **Inconsistent times.** The idle parent shows 11m 47s, while both children show 12m 16s, 29 seconds longer. The current code calculates each row's time from that row's own recorded start. I could not find an explanation for this discrepancy.
- **Contrast.** Sampling the screenshot, the idle parent's label is about 3.9:1 against the panel, and the other labels are about 7:1. [WCAG 2.2](https://www.w3.org/TR/WCAG22/#contrast-minimum) asks for 4.5:1 for normal text. The idle parent's text therefore falls short if it is read as normal text.
- **What the panel leaves out.** The screenshot shows only a few running tasks. The image does not show failed agents, agents waiting for approval, cost or completed history.
- **Plug.** This is a casual look at the author's own product. The post has no sales link or portfolio pitch. About 15 minutes earlier, @thdxr [posted about OpenCode Link](https://x.com/thdxr/status/2139162614953279738), the multi-device feature named in the screenshot.

## Author follow-ups and replies

I found no reply from @thdxr under this post. In a [reply under the earlier OpenCode Link post](https://x.com/thdxr/status/2139172068025667927), @thdxr was asked about an orchestrator feature and said their team uses pinned sessions and tells the agent to do all work in subagents.

- [@sagredd](https://x.com/sagredd/status/2139175041510023595) asks why the children are older than the parent, referring to the times.
- [@deepak_twt_](https://x.com/deepak_twt_/status/2139172155359412619) asks how many levels the nesting can go. Nobody answered in the thread. The [current depth-limit code](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/session/subagent-depth.ts) defaults to two levels, configurable with `experimental.subagent_depth`.
- [@astahmer_dev](https://x.com/astahmer_dev/status/2139169462955970963) shares what they call a maximalist version, with running and waiting counts, models, errors and collapsed groups of finished agents. [@radarsu](https://x.com/radarsu/status/2139170607170515439) replies with another version that also shows usage and code changes, and says they distribute subagents across accounts and machines.
- [@zxcodes](https://x.com/zxcodes/status/2139170051421032911) says they will copy the design, and [@malipetek](https://x.com/malipetek/status/2139172079203127668) remarks that it is just a tree. The other direct replies are mostly short praise.

## Related notes

- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): a fuller run dashboard with an agent tree and a place for decisions.
- [@flohoeller Agent Fleet](2026-11-02-flohoeller-agent-fleet.md): another tree of agents and sub-agents, with cost, time and approvals.
- [Neutral status chips with progress icons and layered shadows (@tranmautritam)](2026-12-29-tranmautritam-status-chips.md): showing status with text as well as an icon, which would make idle and failed rows clearer.
- [Dense drone telemetry dashboard rendered as SVG (@JoshuaDavis)](2026-12-29-JoshuaDavis-svg-telemetry-dashboard.md): the opposite approach, with much more information on screen at once.
- [A UI audit and redesign prompt (@Sujay__Raj)](2026-12-29-Sujay__Raj-ui-redesign-prompt.md): cutting clutter and keeping spacing consistent.
- [A prompt to hunt for large performance wins with measured fixes (@theo)](../prompts/2026-12-24-theo-performance-win-hunt.md): launches many subagents whose progress such a panel could show.

## Copilot mapping

This is a proposed adaptation for Sam's React and TypeScript frontend in the pstack-based GitHub Copilot factory, with a Python backend.

1. **Add a compact activity panel.** Show a button such as "4 running agents" near the factory's message composer or at the bottom of a run view. Opening it shows one shared panel with each task, nested under the agent that started it, and elapsed times in a right-aligned column using tabular figures. Use existing design tokens: a 16 px indent per level and thin connector lines like the ones in OpenCode are a reasonable start.
2. **Send the hierarchy from the Python backend.** Return each run's id, parent run id, task title, state and start and finish timestamps. Sort siblings by start time and keep idle parents visible while any child is still active. Use one definition of elapsed time, for example time since the run was created, so a child does not appear older than its parent.
3. **Make important states explicit.** Reuse a shared status chip for Failed, Blocked and Awaiting approval, and put a count of agents needing attention on the outer button so they are visible when the panel is closed. Use written labels for idle agents as well as dimming, and keep dimmed text at 4.5:1 contrast or better.
4. **Borrow the confirmed stop.** Show details on selecting a row, and offer a Stop action that appears on hover and keyboard focus. Ask once before stopping, and say whether child agents will stop too.
5. **Write it down for Copilot.** Add the panel rules to `.github/instructions/ui.instructions.md`: one line per agent, hide decorative connector lines with `aria-hidden`, and render the hierarchy as nested lists so screen readers can follow it. Give the outer button `aria-expanded`, close the popover with Escape and return focus to the button. On narrow screens, cap the visual indent and expose full titles through a tooltip or the detail view. OpenCode's desktop code is Rust, so copy the pattern rather than the code.
6. **Test in GitHub Actions.** Add Playwright cases for a single agent, two levels of nesting, an idle parent with a running child, a missing parent, a long title, a long scrolling list and keyboard-only use. Take screenshots in light and dark themes.
