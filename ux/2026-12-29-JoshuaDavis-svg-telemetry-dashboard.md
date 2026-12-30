---
title: "Dense drone telemetry dashboard rendered as SVG (@JoshuaDavis)"
date: 2026-12-29
source: https://x.com/JoshuaDavis/status/2137747710107378039
author: "@JoshuaDavis"
tags: [agent-ux, skills-and-instructions]
status: current
---

# Dense drone telemetry dashboard rendered as SVG (@JoshuaDavis)

Source: [@JoshuaDavis, 29 Dec 2026, 03:09 Europe/London](https://x.com/JoshuaDavis/status/2137747710107378039), a short post with two images: "testing the processing + HYPE animation sequence as a 100% SVG render every frame. so good." @JoshuaDavis makes generative art and maintains the HYPE library for Processing. Sam shared it as "cool inspiration".

## What it is

Two Illustrator screenshots of the same generated dashboard, headed "Drone diagnostic matrix". The file name in both is `TET_001_color_frame070.svg`. The first image is dark with cyan and orange-red accents; the second is black on white. HYPE makes generative graphics for [Processing](https://processing.org/reference/libraries/svg), which can export frames as SVG.

This is a visual reference, best suited to a factory overview or a monitoring display. Nothing in the post shows an interactive product.

![Dark drone telemetry dashboard with thin panel dividers, cyan charts and orange-red warnings](agent-components/2026-12-29-JoshuaDavis-svg-telemetry-dashboard-dark.jpg)

*The dark version. A contour map sits in the middle, surrounded by a drone diagram, charts, gauges and a fleet status list.*

![The same drone telemetry dashboard drawn in black on white, with hatching in place of coloured fills](agent-components/2026-12-29-JoshuaDavis-svg-telemetry-dashboard-monochrome.jpg)

*The same layout in black on white. The values are unchanged, but the warnings no longer stand out and the central map is harder to read.*

![Close view of a wireframe drone with labels attached to individual parts and one motor marked in orange-red](agent-components/2026-12-29-JoshuaDavis-svg-telemetry-dashboard-dark-drone-detail.jpg)

*Labels connect directly to parts of the drone diagram. The motor marked for attention uses orange-red in both the diagram and the motor bars below.*

![Fleet status list with battery rings and written status labels beside a histogram and a trace log](agent-components/2026-12-29-JoshuaDavis-svg-telemetry-dashboard-dark-status-detail.jpg)

*Each fleet row pairs a battery ring with a written status. The trace log beside it is mostly tiny text, which is hard to read outside a close view.*

## Key patterns

- **A central overview with supporting panels.** A gridded contour map takes the middle, with a hatched restricted zone and a drone track on it. Detail panels for one drone are on the left, and a radar, fleet status and logs are on the right.
- **Thin dividers and repeated panel headers.** Panels sit edge to edge with no shadows or heavy cards. Each header has a short uppercase title on the left and a small panel code on the right. Large key readings sit next to smaller monospace labels and units.
- **A narrow palette with warnings kept distinct.** Most chart marks are cyan or grey. Orange-red marks a motor to watch, the restricted zone and drones returning to base. The fleet list also writes each status in words, such as "IDLE", "DISPATCHED" and "ON STATION".
- **Labels placed on the thing they describe.** Lines connect the drone's body, motors and camera to short labels with a reading. This suits a diagram of a service, a repository or a group of agents.
- **Overview counts above repeated rows.** The drone status panel starts with "40/48" active, then lists individual drones in rows with the same fields and alignment.
- **One layout, two renderings.** Both versions keep the same panels and values. Hatched lines, dot patterns and contour lines add texture, as in a technical drawing.

## What checks out

| Claim or observation | Verdict |
| --- | --- |
| Made with Processing and HYPE | HYPE is a real graphics library. Its [GitHub repository](https://github.com/hype/HYPE_Processing) names @JoshuaDavis's GitHub account as maintainer, and the [changelog](https://github.com/hype/HYPE_Processing/blob/master/CHANGELOG.md) lists version 2.1.0 from 11 Dec 2026. No code for this dashboard was shared. |
| Every frame is rendered entirely as SVG | Processing's [SVG export documentation](https://processing.org/reference/libraries/svg) confirms that individual animation frames can be saved as scalable SVG files. It warns that many pixel-based methods do not make sense for SVG. The file name and the vector groups in Illustrator are consistent with the claim, but X only hosts JPEG copies of the screenshots, so the original SVG files were not checked. The post shows no animation. |
| The drone and readings | Illustrative artwork data. Treat all readings as mock. Some values look odd for a live tool: the two drones marked as returning to base show 22% and 96% battery, and the trace log's numbering restarts. |
| The monochrome version works as a light theme | Not as a direct UI theme. Removing the colour also removes the warning emphasis, and the dense black lines on the central map merge together. A light theme would need its own warning colours and contrast settings. |

The post includes no performance figures. "so good" is the author's own opinion. It is not marked as a paid partnership.

## Useful replies

- @bryanberger asked what @JoshuaDavis was making. @JoshuaDavis [answered](https://x.com/JoshuaDavis/status/2138086988548870519) "Pen plotter. 🤪", then [posted](https://x.com/JoshuaDavis/status/2138087237355004030) a finer line-art version with "Because... Why not... 😂". The monochrome output therefore seems intended partly for drawing on paper.
- @illone_pudra thanked the author for the inspiration and linked [TPOSYNTHOS](https://illsound-cmd.github.io/TPOSYNTHOS/), a browser synthesiser whose page reuses many of the same panel titles. It shows that the visual style can be adapted to something else. @JoshuaDavis replied approvingly.
- There was no critical feedback in the thread.

## Related notes

- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): a dense working dashboard for agent runs, with the actions and approvals this artwork lacks.
- [@flohoeller Agent Fleet](2026-11-02-flohoeller-agent-fleet.md): many agents and sub-agents in one view, with rows that need attention brought forward.
- [@nizamdesign: Fixora maintenance ops dashboard](2026-11-03-nizamdesign-fixora-dashboard.md): the same practical dashboard in dark and light, using shared tokens.
- [@odysseus0z: attention bottleneck and generative UI](2026-11-01-odysseus0z-attention-bottleneck-gen-ui.md): why an agent UI needs to point the user to what needs attention.
- [A UI audit and redesign prompt (@Sujay__Raj)](2026-12-29-Sujay__Raj-ui-redesign-prompt.md): a checklist for cutting clutter, the opposite pressure to this dense layout.
- [Ten texture styles (@volkanakielle)](2026-12-28-volkanakielle-texture-styles.md): a vocabulary for wireframe, contour and dither textures like those used here.

## Copilot mapping

This is a proposed adaptation for Sam's React and TypeScript frontend in the pstack-based GitHub Copilot factory. Use Copilot CLI or the Copilot app only.

1. **Borrow selected patterns for a factory overview.** A central view of services, repositories or agent runs, surrounded by small panels, could give Sam one place to watch the factory. Reuse the shared panel header, large readings with units, labels attached to diagram elements, and a count above a uniform status list. Do not copy the overall density into review, approval or merge screens, where the next action needs to be obvious.
2. **Add rules to `.github/instructions/ui.instructions.md`**, a [path-specific Copilot instruction](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) for the frontend. Say that dashboard panels use the existing design system tokens and one shared `Panel` component, that warning colours are reserved for problems, and that every status also has a text label or icon, following [WCAG on use of colour](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html). Require small text to meet [minimum contrast](https://www.w3.org/TR/WCAG22/#contrast-minimum) in both themes, and stack panels on narrow screens.
3. **Create an on-demand chart and dashboard skill** for Copilot, using [agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), or extend the existing pstack UI workflow. Attach the dark overview and the two close views, and list which patterns to take. Tell Copilot to build small charts and diagrams as typed React SVG components driven by data. The Python backend should supply the actual run state, test results and timings, so the charts never show invented values.
4. **Give the Copilot coding agent one component at a time**, for example a `Panel` or an `AgentStatusList` with a typed status union for queued, running, failed and needs review. Keep needs-review items at the top or in a separate queue. Limit any animation to changes in state, and respect [reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion). Processing and HYPE are not needed for this.
5. **Verify in GitHub Actions.** Use [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots) with fixed fixtures for empty, normal, failing and busy states, in light and dark themes and at narrow and wide widths, similar to the [Bark state grid](2026-12-14-makisuo-bark-effect-ui-state-grid.md). Add a pstack review check that fails a screen if warnings rely on colour alone or if decorative readouts have no real data behind them.
