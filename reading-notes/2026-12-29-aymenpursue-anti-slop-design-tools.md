---
title: "Ten tools to make AI-generated UI less generic (@aymenpursue)"
date: 2026-12-29
source: https://x.com/aymenpursue/status/2137866272474050893
author: "@aymenpursue"
tags: [agent-ux, skills-and-instructions, review-and-merge]
status: current
---

# Ten tools to make AI-generated UI less generic (@aymenpursue)

Source: [@aymenpursue, 29 Dec 2026, 11:00 Europe/London](https://x.com/aymenpursue/status/2137866272474050893), a long post with a 35.7-second video. @aymenpursue's bio says "AI tools and guides". When read on 29 Dec at about 22:30 Europe/London, the post had 928 likes, 1,832 bookmarks and 97 reposts. That is reach, not evidence. The post does not quote another post.

## The claim

Under the heading "No more AI slop", the post lists ten GitHub repositories, each with a one or two word label. It gives no further explanation, comparison or test results.

| # | Repository as linked | Label in the post |
|---|---|---|
| 1 | [flohoeller/affectui](https://github.com/flohoeller/affectui) | Components |
| 2 | [prathameshagrawal/design-anti-slop](https://github.com/prathameshagrawal/design-anti-slop) | Layout structure |
| 3 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Self review |
| 4 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UX rules |
| 5 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Landing pages |
| 6 | [LeoStehlik/no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) | Dashboards |
| 7 | [anthropics/skills](https://github.com/anthropics/skills) | Official |
| 8 | [agshinrajabov/no-slop-design](https://github.com/agshinrajabov/no-slop-design) | Moodboard first |
| 9 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Brand pages |
| 10 | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Motion polish |

## What the video shows

This description comes from a video-model analysis; the video has no audio. It is a showcase of translucent, glass-like components laid out on a large canvas, not a real product. It does not show an agent using any of the listed tools.

- **0:00 to 0:06:** the view pans across sliders, toggles, a date picker set to December 2026, file drop zones, accordions and a dark phone mock-up.
- **0:07 to 0:11:** an overlay reads "Controls spring 0.35 · damping 0.80" while cursors hover over buttons, raise a counter from 3 to 5, flip a toggle and use pagination.
- **0:12 to 0:18:** a mock Dynamic Island, labelled "spring 0.42 · damping 0.76", expands into a music player, then shows a glowing assistant gradient with "Set a timer for 10 minutes".
- **0:19 to 0:23:** a button emerges from the phone's edge and cycles through Silent, Flashlight and Focus.
- **0:24 to 0:28:** under "Field and gallery spring 0.45 · damping 0.86", an email field and a photo carousel appear.
- **0:29 to 0:32:** under "Liquid tab bar edge refraction" and a time of 0.44 s, the tab bar turns into a search field and "sunset" is typed.
- **0:33 to 0:35:** the view zooms back out to the whole canvas.

![Wide canvas of glass-like components, including a date picker, photo carousel and phone mock-up](2026-12-29-aymenpursue-anti-slop-design-tools-wide.jpg)

*At 0:05, a wide view of the component canvas. The left side, which contained sample names and avatars, is cropped out, and a small row of initials avatars is hidden.*

![Close-up of buttons, a counter, a notification bell, a toggle and pagination controls](2026-12-29-aymenpursue-anti-slop-design-tools-controls.jpg)

*At 0:10, cursors interact with buttons, a counter, a toggle and pagination.*

![Dark phone screen with a Dynamic Island above weather and calendar widgets](2026-12-29-aymenpursue-anti-slop-design-tools-dynamic-island.jpg)

*At 0:14, a cursor is on the Dynamic Island mock-up, below a label showing its spring and damping values.*

![Translucent tab bar over a photograph of the sea](2026-12-29-aymenpursue-anti-slop-design-tools-tab-bar.jpg)

*At 0:30, a translucent tab bar labelled "Liquid tab bar", with an edge refraction effect timed at 0.44 s.*

## What checks out

All ten repositories were public and not archived when checked on 29 Dec 2026. Descriptions below are from each project's own README and GitHub metadata; I did not install or run any of them.

| # | What the repository says it does | Fit with the post's label | Licence |
|---|---|---|---|
| 1 | affectUI: React 19 components for agent runs, tool calls, traces, handoffs, approvals and general UI. Each component is one `.tsx` file with its own styles, installed with shadcn or through MCP. | Good. This is a component library; the other nine are skills or skill collections. | MIT for the repo; a separate paid Pro tier holds more components, including Agent Tree and Trace Waterfall |
| 2 | design-anti-slop: asks four questions before building a landing page or dashboard, or runs a visual, structural and conceptual audit of an existing design. Lists 25 named patterns. | Partly. Layout is only part of it; it also covers visual styles and content. Last push 10 May 2026. | MIT per README (GitHub metadata shows none) |
| 3 | Impeccable: design commands such as `bolder`, `quieter`, `critique` and `audit`, plus a detector that the project says has 63 deterministic rules. | Good, and broader than self review: it also builds new pages. | Apache 2.0 |
| 4 | UI UX Pro Max: searches a database of styles, palettes, fonts and product types to generate a design system, with a pre-delivery checklist covering contrast, focus and responsive widths. | Partly. It is mainly a design system generator; the post's "UX rules" is a narrow description. | MIT; a separate Premium tier adds brand and asset features |
| 5 | Taste Skill: chooses a layout, writes copy and checks the result in a browser. The current README says it builds websites, portfolios and dashboards. | Good, though broader than landing pages. | MIT |
| 6 | no-slop-ui: rules and a review checklist for dashboards, forms and tables. Its review prompt asks for checks at phone, tablet and desktop widths and a PASS, REVISE or ESCALATE verdict with evidence. | Good. | MIT |
| 7 | Anthropic's general collection of Agent Skills for Claude, across creative, technical, enterprise and document tasks. It includes [frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md), which is presumably the one meant, but the post links to the whole repository. | Good only if read as Official Anthropic skills. It is not a dedicated design tool. | Anthropic says many skills are Apache 2.0; check each skill |
| 8 | no-slop-design: researches the market and competitors, builds a direction from annotated references, adopts any existing design system, sets tokens and reviews rendered pages. | Good. Its wide scope may be heavy for a small change to an existing dashboard. | MIT |
| 9 | Hallmark, made by Together AI: offers themes, builds the page around the visitor's task, lints it in a browser and ends with a fresh-context review. Each new page is self-contained HTML and CSS. | Good. The standalone output is less suited to adding a screen to an existing React app. | MIT |
| 10 | emilkowalski/skills: animation and design skills, including deciding whether something should animate at all, plus research, prototyping, layout shifts and testing with extreme data. | Good, and broader than motion. | MIT |

Other caveats:

- **Hype.** "No more AI slop" is an unsupported promise. The post gives no comparison between the tools. The examples, counts and before and after results in the READMEs are supplied by the projects themselves. For instance, no-slop-ui says its redesign shows eight releases where the first draft showed three, and also says its walkthroughs include human design decisions and edits.
- **Origin of the video.** The video does not show which tool, if any, made it, and I found no link from it to any of the ten listed repositories or to @aymenpursue. It shows an email address at `lumen.app` and the command `$ swift run glass-kit`. That command alone suggests a Swift project, but both identifiers also appear in [Lumen Glass UI Kit](https://github.com/biezz-2/crawler-skill-library/tree/main/skills/lumen-glass-ui-kit), a separate React 18 and TypeScript component kit not included in the list. There, `swift run glass-kit` is the default sample text of a copyable command component. This does not establish that the React kit is the original source of the video.
- **The video may not match the tools.** Two of the listed projects, design-anti-slop and no-slop-ui, name glassmorphic or frosted panels as patterns to avoid or block. The whole video showcases translucent, glassy surfaces.
- **Overlap and conflicting rules.** Several skills offer their own guidance for the same job, such as generating a new design direction or reviewing a finished page. Some forbid decorative effects that others may allow. Installing all of them could give an agent conflicting instructions.
- **Commercial links.** The post itself had no paid partnership label, and no sponsorship was stated. affectUI and UI UX Pro Max have paid tiers, and other READMEs promote related products or sponsors.
- **Hooks and scripts.** Impeccable's docs warn that, in Claude Code, its installed hooks run outside model approval and that the first edit can download its engine. It recommends reviewing hooks before unattended runs. It also has optional telemetry and network fetches.
- **Anthropic's own disclaimer.** Anthropic describes its repository as being for demonstration and education and says to test skills before relying on them.

## Useful replies

- [@quyet1010](https://x.com/quyet1010/status/2137936667738845565) says starting with a moodboard and adding a self-review pass made the real difference, because components alone just give the agent nicer parts for the same generic layout.
- [@0xaigod](https://x.com/0xaigod/status/2137974151982010837) highlights Impeccable, arguing that a required second pass against actual criteria matters more than a better first draft. Several other replies make a similar point without showing evidence.
- [@prognosismarket](https://x.com/prognosismarket/status/2138009243332628752) argues that once everyone uses the same tools from this list, their output will also become generic.
- [@t0sses](https://x.com/t0sses/status/2137899559657275516) suggests a brutalist library, [BrutUI](https://brutoui.space), as another way to avoid generic design. I did not check that site.
- [@_dorsr](https://x.com/_dorsr/status/2137972682951983283) suggests adding [Ori Notebook](https://github.com/orinotebook/ori-notebook-releases) as a "context layer". That repository is described as downloads and release notes; I did not verify how the product works.
- [@kuvoncx](https://x.com/kuvoncx/status/2137966922993906057) jokes about the high number of bookmarks compared with replies, and [@islablackus](https://x.com/islablackus/status/2138009802949452197) asks which repositories the author had actually tried for UX audits. I found no answer from the author.

There were no replies from @aymenpursue in the conversation. A later post by the same account shared a separate list of AI design resources from @neropursue, without adding details about this one.

## Related notes

- [Good design vs AI slop](../ux/2026-10-31-good-design-vs-ai-slop.md): rules for agent-generated UI, framed for Copilot skills and UI lints.
- [A UI audit and redesign prompt (@Sujay__Raj)](../ux/2026-12-29-Sujay__Raj-ui-redesign-prompt.md): a single prompt covering much of the same ground.
- [Agent Fleet (@flohoeller / AffectUI)](../ux/2026-11-02-flohoeller-agent-fleet.md): an earlier example from the first repository.
- [thenowhereway UI sites](2026-10-31-thenowhereway-ui-sites.md): another collection of UI resources.
- [UI hill climb with a model council (@kaelig, after @theo)](2026-11-05-kaelig-ui-hill-climb-council.md): repeated review of generated interfaces.
- [pstack: plugin vs copied skills](2026-10-28-pstack-plugin-vs-copied-skills.md): choosing how to bring external skills into the factory.

## Copilot mapping

This is a proposed adaptation for Sam's pstack-based GitHub Copilot factory, with a Python backend and a React and TypeScript frontend. Do not install the whole list.

1. **Keep the factory's own design system as the baseline.** In `.github/instructions/ui.instructions.md`, tell Copilot to reuse existing React components and tokens, and to treat any external design skill as secondary to those rules.
2. **Start with one build skill and one review step.** For internal dashboards, try no-slop-ui, or copy its checklist into `.github/skills/ui-review/SKILL.md`. Its PASS, REVISE and ESCALATE verdicts fit a review custom agent, and it escalates conflicts with accessibility or the existing design system.
3. **Trial Impeccable as an optional detector.** Its README explicitly lists GitHub Copilot, including a hook and an install into `.github/`. Start with its CLI in GitHub Actions in report-only mode, using `--github` or `--sarif`. Review any hook before enabling it for unattended agents.
4. **Use affectUI selectively for agent screens.** Check that the frontend uses React 19 and that the needed component is free rather than Pro. Bring in individual components after reviewing them, adapted to the existing tokens.
5. **Save the landing-page tools for new public pages.** Taste Skill, Hallmark and no-slop-design are better suited to new sites than to routine changes in an established React app. Borrow Hallmark's check that a redesign keeps every existing link, field, handler and heading.
6. **Compare on one screen.** Give Copilot the same dashboard task with the current instructions and with one candidate skill, using the same data. Compare screenshots at phone and desktop widths, accessibility, test results and token use. Pin reviewed third-party skills to a commit and fit any adopted one into the existing pstack workflow.
