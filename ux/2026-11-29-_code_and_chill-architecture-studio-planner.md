---
title: "Talmo architecture studio planner dashboard (@_code_and_chill)"
date: 2026-11-29
source: https://x.com/_code_and_chill/status/2126836918109495350
author: "@_code_and_chill"
tags: [agent-ux, vendor-pitch]
status: current
---

# Talmo architecture studio planner dashboard (@_code_and_chill)

Source: [@_code_and_chill, 29 Nov 2026, 00:33 Europe/London](https://x.com/_code_and_chill/status/2126836918109495350). A 14-second product demo for [Talmo](https://codeandchill.store/templates/talmo), a paid React app template sold from the author's store. The store page pitches it at $97.50 (regular $130, 25% off). That is a vendor pitch. The demo ships with sample data for one working week; treat every figure, session and person in the stills as mock, and do not copy the mock people's names.

The account of the views and interactions below comes from a video-model analysis of the MP4, checked against the stills. By the evening of 29 Nov 2026 (around 21:19 Europe/London) the post had on the order of 400 likes, 5 replies, 21 reposts and 425 bookmarks. That is reach, not evidence that the template works in production.

## The claim

The post itself is a one-line caption, "Architecture studio planner dashboard", plus the store link and a hashtag list (dashboard, productivity, react, webdesign, frontend). The store page describes a complete app for an architecture or interiors studio to plan people's days, track projects and keep drawings in one place, with a light and a dark theme. It says you can drag a session (it snaps to 15 minutes) or drag its edge, and any session booked to follow it moves after it, with the link redrawn and an Undo. It also lists a home screen, a planner, a month calendar, a task board, project cards, files, people, a capacity grid, reports and settings. Those store claims were not checked against the source zip.

What the video actually shows, in order:

- Studio: a top row of summary cards (hours booked this week, open tasks, files, fees), a "Today on the floor" timeline with a row of sessions per person, and a dark "Next up" card for the current user's next session, with a +15 min action and an Open button.

![Studio home with KPI cards, a per-person session timeline and a Next up card.](agent-components/2026-11-29-_code_and_chill-talmo-studio.jpg)

- Planner: a week strip, discipline filters, Timeline and Agenda toggles, the same per-person rows on a longer day grid, and a right-hand "in numbers" sidebar (hours booked against a daily cap, session counts, and a "Still has room" list of people with free hours). A bottom toast from the earlier +15 min action is still visible, with Undo. A 4.0 s frame was a fade into this view, so the still is from 4.5 s, once the layout had settled.

![Planner before the drag, with a capacity sidebar and a toast plus Undo.](agent-components/2026-11-29-_code_and_chill-talmo-planner.jpg)

- Mid-drag: dragging a session along the grid shows live start and end times. A thin "Follows" line joins it to a session on another row, and that follower shifts later as the dragged block moves. The subtitle on the page says that dragging a session moves its followers with it.

![Mid-drag: time labels on the moved session, a dependency line, and the follower already shifted later.](agent-components/2026-11-29-_code_and_chill-talmo-mid-drag.jpg)

- Reports, light mode: tabs for hours logged, billable share, on-time and fees earned; a dark KPI card for the selected metric, with lighter comparison cards beside it; a line chart and a bar chart. At 11.0 s the fees totals were still mid-change after a tab click, so the still is from 11.5 s. A leftover toast from the drag, still offering Undo, remains at the bottom. The last two seconds of the video switch Reports to dark mode with a diagonal wipe from the theme toggle; that frame is not included here.

![Reports in light mode, with a dark KPI card, a line chart and a bar chart.](agent-components/2026-11-29-_code_and_chill-talmo-reports.jpg)

The transferable patterns are the ones the analysis flagged, and the stills support them:

- A timeline row per person, with pill blocks on a shared time axis.
- Dependency lines and a cascading reschedule: move an upstream session and the booked follower moves with it.
- A toast plus Undo after +15 min or after a drag (the later toast says the followers moved too). The Undo is shown, not proved against a real backend.
- A capacity sidebar of booked hours against a cap, and who still has room.
- Block styles as status: the planner legend marks Booked, Pencilled, Done and Follows (solid, outlined or lighter fills).
- A dark KPI card that carries the main metric against lighter comparison cards.

## What checks out

The X post, the 14-second video and the public store page are real. The behaviours in the stills (Next up +15 min, planner capacity, mid-drag dependency line, Reports KPI card) match the video-model analysis. The store's file list, stack (React, CSS, GSAP, Vitest), code size, licence, update policy and 14-day refund wording were not checked against a purchased zip or a running build. The price is the store's own pitch on the day it was read. All dashboard numbers are mock sample data.

The five replies were short compliments with 0 or 1 like: [@crypto_ninjas](https://x.com/crypto_ninjas/status/2126983584737305042), [@NazmulCreates](https://x.com/NazmulCreates/status/2126949989893214299), [@uixalamin](https://x.com/uixalamin/status/2126901600459657436), [@TajkimM](https://x.com/TajkimM/status/2126878719419834752) and [@UISufian0](https://x.com/UISufian0/status/2126848856075997648). The only quote was a full stop from [@jihading0](https://x.com/jihading0/status/2127030626381345021). @_code_and_chill posted no follow-ups in the thread. Treat the replies as praise, not a review of the template.

## Related notes

- [Agent activity log and undo (@iliasconfidency)](2026-11-02-iliasconfidency-agent-activity-undo.md): typed Undo after an agent act, which is the factory form of the toast-plus-Undo pattern here.
- [Agent Fleet (@flohoeller)](2026-11-02-flohoeller-agent-fleet.md): a fleet tree with cost and time; the capacity sidebar here is the same idea as "who has room", applied to people rather than agents.
- [Maple Factory (@afomera)](2026-11-02-afomera-maple-factory.md): a software-factory inbox with proofs before merge, closer to the work Sam actually ships than a studio planner, but the same need for a single operational view.
- [CarePath show-your-work (@iliasconfidency)](2026-11-02-iliasconfidency-carepath-show-your-work.md): show the evidence behind a number or a suggested change, which this demo does not attempt.
- [Needs-you decision inbox (@kevinkern)](2026-11-08-kevinkern-needs-you-inbox.md): also uses a short Undo window, there as a sending countdown before a decision is dispatched.
- [Attention bottleneck and generated UI (@odysseus0z)](2026-11-01-odysseus0z-attention-bottleneck-gen-ui.md): a dense planner can still bury the one slipped dependency that needs a person; keep the cascade visible, and do not treat a pretty timeline as a substitute for an inbox of decisions.
- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): a Knowns UI run board with an agent tree, budget, needs-you pipeline and traces (companion note in the same commit).

## Copilot mapping

Do not buy the template for Sam's GitHub Copilot factory. Steal the patterns and build them against GitHub data.

Give the factory dashboard a row per agent or per issue, with coding-agent sessions drawn as blocks on a shared time axis (queued, running, waiting, done). When an upstream issue or pull request slips, push the downstream work back and show the link, the same way a followed session moves here; a dependency that only lives in a project comment will be missed. Put a capacity view beside the board: remaining Copilot premium requests, Actions minutes, or how many coding-agent runs are already in flight, and who or which agent still has room. Where an action is reversible (a schedule nudge, a label, a draft comment), offer a short toast with Undo, in the spirit of the activity-log note; do not promise Undo for a merge, a deploy or anything already on the default branch.

Keep pstack's checks as the gate. A timeline of sessions is a way to see load and slip, not a proof that the work is correct.
