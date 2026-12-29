---
title: "A UI audit and redesign prompt: consistency, tokens, usability and editing (@Sujay__Raj)"
date: 2026-12-29
source: https://x.com/Sujay__Raj/status/2137911182065639748
author: "@Sujay__Raj"
tags: [agent-ux, skills-and-instructions]
status: current
---

# A UI audit and redesign prompt: consistency, tokens, usability and editing (@Sujay__Raj)

Source: [@Sujay__Raj, 29 Dec 2026, 13:58 Europe/London](https://x.com/Sujay__Raj/status/2137911182065639748), a long post containing a redesign prompt. It quotes [@yasirahmadnoori, 29 Dec 2026, 13:12 Europe/London](https://x.com/yasirahmadnoori/status/2137899655421956531), "Unslopping a vibecoded dashboard", with a 10-second video. When I read the post on 29 Dec at about 20:24 Europe/London it had 172 likes, 312 bookmarks and 4 replies in the conversation (the post itself showed 1). That is reach, not a result. Sam shared it as "looks like a decent UI prompt".

## What it is

A prompt that asks a model to act as a product designer and design-systems lead, audit a UI and redesign it. It sets four numbered goals and three deliverables. The quoted video shows another designer's redesign of a project dashboard called Tessera. Neither post says this prompt produced that redesign.

The video description comes from a video-model analysis, checked against still frames I extracted myself. It runs in three audit passes over the greyscale original: red alignment lines across columns (0:00), pixel measurement pills for spacing (0:01 to 0:02), and pink columns showing indentation in the Projects sidebar (0:04). It then fades to colour and animates into the redesign (0:05 to 0:09).

![Original grey Tessera dashboard with sidebar, overview cards, workload cards and a priority chart](agent-components/2026-12-29-Sujay__Raj-ui-redesign-prompt-before.jpg)

*The original dashboard at 0:00. It is mostly grey, with separate cards for Backlog, Not started and Working on, and a bar chart of work items by priority.*

![Original dashboard overlaid with pink spacing measurements](agent-components/2026-12-29-Sujay__Raj-ui-redesign-prompt-spacing-audit.jpg)

*During the spacing pass, measurements mark uneven gaps across the original layout. The video-model analysis read values such as 49 px, 32 px, 28 px and 20 px, none of which follow a strict 8 pt scale.*

![Redesigned dashboard with breadcrumb, ring indicators for workload and a cycle capacity bar](agent-components/2026-12-29-Sujay__Raj-ui-redesign-prompt-after.jpg)

*The redesign near the end, at 0:09. It adds a breadcrumb, coloured icons, a single workload strip with ring counters and due dates, and a cycle capacity panel (240h, split into logged, planned and free) and a team performance chart in place of the priority bar chart and donut. The heavy grey highlight on the active sidebar item becomes a small blue dot. I hid a small profile picture and a partial name.*

## The prompt

Copied verbatim from the full post:

```text
Act as an expert product designer & design-systems lead. Audit and redesign this UI with 4 non-negotiable goals:

1. Consistency first
Audit every component, color, state, and hierarchy. Pay obsessive attention to alignment, borders, and gaps. Enforce a strict 4/8pt spacing scale (4/8/12/16/24/32/48) eliminate all arbitrary values.

2. Strengthen the system
Propose concrete token upgrades (variants, elevation, radius, shadows, interaction states). Recommend a refined type scale (sizes, weights, line-heights) and a cohesive icon style.

3. Usability principles
Apply Don Norman (affordance, feedback, constraints, mapping) and Steve Krug (Don’t Make Me Think). Remove anything that makes users pause, decode, or hunt.

4. Ambition & editing
Delete aggressively. Cut redundant labels, weak hierarchy, and decorative noise. Prefer fewer, stronger elements.

Deliver:
- Before/after rationale for major changes
- Updated spacing, typography & icon specs
- A cleaner, more confident redesign that feels inevitable rather than designed.
```

## Key patterns

- **Fixed spacing scale.** The prompt gives a short list of allowed values (4, 8, 12, 16, 24, 32 and 48) and asks the model to remove everything else. Of all the rules here, this is the easiest to check automatically.
- **Shared tokens.** It asks for concrete upgrades to component variants, elevation, radius, shadows and interaction states, plus a type scale and one icon style. The aim is a reusable system, not a one-off restyle.
- **Usability checks.** It names four interaction principles (affordance, feedback, constraints and mapping) and asks to remove anything that makes users pause, decode or hunt.
- **Cutting clutter.** It prefers fewer, stronger elements and tells the model to cut redundant labels, weak hierarchy and decoration.
- **Reviewable output.** It asks for a before and after rationale and updated specs alongside the redesign, so a reviewer can see why each change happened.
- **Same structure, clearer layout in the video.** The quoted redesign keeps the sidebar and main sections, groups the workload counts into one strip, and makes the large numbers the visual anchors. These are improvements in presentation; the video does not show how they were made.

## What checks out

- **The prompt is complete.** The full text above comes from the long-post field of the post. There is no linked site or repo. I did not find an earlier source for the same text, but that does not prove it is original.
- **The video is not evidence that the prompt works.** The quoted video was posted about 46 minutes before the prompt, by a different account. Asked how they came up with the concept, @yasirahmadnoori [replied](https://x.com/yasirahmadnoori/status/2137912260786094426) "To have fun". @Sujay__Raj [said](https://x.com/Sujay__Raj/status/2137914271652851726) they loved the redesign.
- **Unverified effect.** The post gives no before and after made with this prompt and no test results. I have not run the prompt.
- **Demo data.** The dashboard figures are an illustration, and some differ between versions. Not started shows 3 before and 1 after, and Working on shows 6 before and 3 after. A smaller number can therefore come from changed data rather than a clearer design.
- **The redesign adds as well as removes.** It adds icons to every tab, info icons, dotted decoration on the overview cards and coloured icons in the sidebar. That sits a little awkwardly with the prompt's call to delete aggressively.
- **Gaps in the prompt.** It does not mention accessibility, keyboard use, responsive layouts, dark mode, or preserving existing behaviour and data. It invites the model to propose token upgrades without saying to reuse an existing design system first. "Feels inevitable rather than designed" cannot be checked objectively, and "Delete aggressively" could remove labels or help text that some users need.
- **No direct sales pitch.** The prompt itself promotes no product. @yasirahmadnoori's profile offers design services, so the quoted video also serves as portfolio work.

## Useful replies

- [@xjlevx](https://x.com/xjlevx/status/2137956364248822168), on the quoted video: "41px spacing? rule of 4px spacing would make it cleaner". This supports the prompt's spacing rule and questions whether the redesign followed it.
- [@sharearux](https://x.com/sharearux/status/2137944174964220235) says splitting Workload into Backlog and Not started next to the priority chart makes the queue feel calmer. In the final frame I checked, though, the priority chart has been replaced by cycle capacity.
- [@carlosprada0x](https://x.com/carlosprada0x/status/2137968473972334937) asks @yasirahmadnoori to "drop skills", saying nobody will pay for Figma classes.
- Under @Sujay__Raj's post, @yasirahmadnoori [thanked them for sharing](https://x.com/yasirahmadnoori/status/2137913048430248429), and @Sujay__Raj replied with praise. There are no reported tests of the prompt.

## Related notes

- [Good design vs AI slop](2026-10-31-good-design-vs-ai-slop.md): earlier rules for cleaning up agent-generated UI, already framed for Copilot skills and UI lints.
- [Ten texture styles for the same shape (@volkanakielle)](2026-12-28-volkanakielle-texture-styles.md): a named vocabulary for texture, useful when deciding which visual treatment survives a redesign.
- [Bark shell state grid (@makisuo)](2026-12-14-makisuo-bark-effect-ui-state-grid.md): rendering named UI states side by side to review changes.
- [Fixora dashboard (@nizamdesign)](2026-11-03-nizamdesign-fixora-dashboard.md): an ops dashboard where dark and light modes share tokens.
- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): a dense agent run dashboard that could be audited with this prompt.

## Copilot mapping

This is a proposed adaptation for Sam's pstack-based GitHub Copilot factory, with a Python backend, a React and TypeScript frontend and GitHub Actions. Nothing here requires changing the factory.

1. **Put the baseline rules in `.github/instructions/ui.instructions.md`.** Scope it with `applyTo: "**/*.tsx"` plus any CSS files, adjusted to the real frontend paths. Keep it short: reuse existing React components and design tokens, use the spacing scale already in the repo (or 4, 8, 12, 16, 24, 32 and 48 px if none exists), use the existing icon library, and keep visible focus, hover, disabled and error states.
2. **Make the full audit an on-demand skill.** Save the four goals as `.github/skills/ui-redesign/SKILL.md`, for Copilot CLI or the Copilot app to load when Sam asks for a redesign. GitHub's [docs](https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-skills) recommend instructions for simple rules that apply often and skills for more detailed tasks. If the pstack skills already include a UI review step, link the new skill from there rather than duplicating it.
3. **Split audit from implementation.** First have Copilot capture screenshots and list the problems, with the component or file for each. Review that list before it edits code. Propose new tokens separately, and only when existing ones do not fit.
4. **Add the missing constraints to the skill.** Preserve data, permissions and user flows. Keep accessible names, keyboard navigation, focus order and contrast. Check narrow screens and dark mode. Remove only labels that are genuinely redundant.
5. **Check results in GitHub Actions.** Use the existing frontend lint rules to flag arbitrary spacing values. Run Playwright with the same fixtures before and after, attach both sets of screenshots to the PR, and run the existing tests. If the redesigned screen reads from the Python backend, check that the displayed values still match the API response.
6. **Try it on one screen first.** Run the skill on one internal dashboard and compare the result with the current UI before making it the default for frontend work.
