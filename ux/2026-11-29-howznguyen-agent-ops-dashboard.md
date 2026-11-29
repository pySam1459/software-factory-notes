---
title: "Agent ops dashboard (@howznguyen)"
date: 2026-11-29
source: https://x.com/howznguyen/status/2127054065603674129
author: "@howznguyen"
tags: [agent-ux, vendor-pitch, identity-and-permissions, review-and-merge]
status: current
---

# Agent ops dashboard (@howznguyen)

Source: [@howznguyen, 29 Nov 2026, 14:56 Europe/London](https://x.com/howznguyen/status/2127054065603674129). The author builds Knowns ([knowns.sh](https://knowns.sh/)) and Knowns UI ([knowns-ui.com](https://knowns-ui.com/)). The post is a 40.4 second demo of a dark-mode agent operations board. This note is based on a video-model analysis, checked against stills. Every agent, ticket, cost, token count and command on screen is mock data. Mock people's names from the activity graph are not repeated here.

## The claim

The post says `"it's thinking…" is not a UI`, then shows what the author thinks an agent dashboard should show instead of a spinner: the work, the cost, the waits, and the failures, on one board.

The board is a dense bento grid. Colour is used as status: blue for active or info, green for done or approved, red for failure or high risk. The pieces, in the order they appear, are:

- An agent tree for a "Pricing page" run (seven agents, five working, one failed, $0.81 in the mock). The tree lists Orchestrator, Researcher, Scraper, Writer, Coder, Tester and Linter, each with a status such as Working, Done or Posting the draft, an elapsed time and a cost. Hovering a failed Tester row reveals Retry (the analysis also reports Approve and Decline on other rows).
- A context-window treemap for the Coder, labelled 56% and 113k / 200k tokens, split into Free, Conversation, Files, Tool results, Output reserve, and Tools, with a Compact control.
- A token and budget panel: a running dollar total and token count, input / cached / output with a cost for each, and a budget bar. At 14.5 seconds the still shows $1.960 of Budget $5.000 and 39% used (three decimal places, so five dollars in the mock, not five thousand). The percentage keeps rising in later frames. The video never reaches 100%, and it does not show what happens if the bar fills.
- A "Thinking..." step log, fed by a voice prompt in the demo ("Pause the Coder and send me the test log"). Each step has short text, a duration, and a snippet of context (for example events read, or a percentage that changed). A later row shows the Coder still running tests.
- A failed handoff from Writer to Docs (1.1s, Failed) with a plain reason, "Page not shared with this workspace", a Retry control, and a fold of JSON arguments.
- A pipeline that "Needs you" (3 of 5 steps in the stills): done steps are ticked, and the pending "Deploy to production" step shows the exact command, `bun run deploy --prod`, with Decline and Approve. A separate permission card from a release agent asks to run migration 0042 and shows the SQL (`ALTER TABLE orders ADD COLUMN refunded_at timestamptz;`) with Deny and Approve. Below that, a "Slide to deploy" knob for "Deploy v2.4 to production" (31 changes, all checks green, 2 approvals), with the hint "Slide to the end to run, or hold Space or Enter for 1.2 seconds." The knob later reads Deploying... and then Deployed. Approving the SQL collapses that card to "Approved just now."
- A "Waiting on you" inbox. A schema agent (High risk, 1 of 2) asks how to roll out an orders change: a measured backfill, a duration and a rate, then four options, one marked Recommended, each with trade-offs, plus an Other choice and a Later control. The analysis, and a later cropped "Next decision" control, show that picking an option expands in place and leads to the next wait. The 4.2 second still already has this inbox in the right column; a later frame (about 24 seconds, not saved) shows the full card.
- A live activity graph: in the demo, six people, four working with agents, three agents and twelve tasks, with curves from a selected person to an agent (Fixer, and elsewhere Reviewer or Triage) and to ticket columns. The people are mock; their names are omitted.
- A "Why did the Tester fail?" summary with three cited sources (the Tester run log, the Tester context window, and `checkout.test.ts`). The plain explanation, read from a 32 second frame, is that the Tester read a whole fixture file (52k tokens on every retry), the window hit 200k, and the run stopped. The suggested fix is to retry with a fresh context and only the failing tests, which should fit in about 60k. The saved 36.5 second still shows the tail of that plan, then a Gantt-style tool-call trace (Run 418, six calls, two failed, 10.8s: `search_code`, `read_file`, a Tester span, `run_tests`) and a handoff pipeline (Researcher and Writer handed off, Editor working, Publisher waiting) with timestamps and what was passed (brief and sources; a draft of 840 words).

![Agent tree with time and cost per agent, a context-window treemap, and the edge of the waiting-on-you inbox](agent-components/2026-11-29-howznguyen-knowns-agent-tree.jpg)

![Token and budget panel, thinking step log, and the failed Writer to Docs handoff](agent-components/2026-11-29-howznguyen-knowns-step-log.jpg)

![Pipeline that needs you, SQL permission card, and the Slide to deploy control](agent-components/2026-11-29-howznguyen-knowns-pipeline-deploy.jpg)

![Tail of the failure summary, tool-call trace, and the handoff pipeline](agent-components/2026-11-29-howznguyen-knowns-trace-handoff.jpg)

The stills are at 4.2s, 14.5s, 16.0s and 36.5s, each 1080px wide. The third still was nudged from 20.5s: by then the SQL had collapsed to "Approved just now" and the slider had been cropped off the bottom. At 16.0s the SQL and the labelled "Slide to deploy" control are both on screen.

## Author follow-ups

In the thread, the author fills in two pieces the video barely shows, and then pitches the kit:

- To [@hyeokStory](https://x.com/hyeokStory/status/2127064682876014701) ([15:41 Europe/London](https://x.com/howznguyen/status/2127065477851779392)): long runs should show what each step is doing, and anything the agent needs (an approval, a question, a diff to review) should land in one agent inbox instead of hiding behind a spinner.
- To [@mindinpanic](https://x.com/mindinpanic/status/2127070644604915895) ([16:05 Europe/London](https://x.com/howznguyen/status/2127071446057079287)): a change summary lists every file the agent changed, with plus and minus counts and a diff per file; a permission request shows the exact command and its risk, and you can allow it once, for the session, or always. The change-summary layout, and the once / session / always choices, were not visible in the frames checked. The demo's permission cards show the command or the SQL with Approve or Deny, not those three durations.
- A [self-reply at 16:35 Europe/London](https://x.com/howznguyen/status/2127079104084410725) says every piece in the video is a Knowns UI component you can install with the shadcn CLI, and links to [the Agent Ops Dashboard docs](https://knowns-ui.com/docs/dashboard-agent-ops?utm_source=x&utm_medium=social&utm_campaign=bento2). Treat that as a vendor plug.

## What checks out

| Claim | Verdict | Source |
|---|---|---|
| The dashboard pieces above appear in the demo | Checks out, with the still corrections below | Video-model analysis, checked against stills |
| All on-screen numbers and names are a real run | Mock data | The demo itself; treat it as a product tour |
| You can install the pieces with the shadcn CLI | Close, with caveats | [Agent Ops Dashboard docs](https://knowns-ui.com/docs/dashboard-agent-ops): `npx knowns-ui@latest add dashboard-agent-ops`. Knowns UI is a [shadcn registry](https://knowns-ui.com/docs/agent-fleet), and items land as source files, but the documented command is the Knowns UI CLI, not `npx shadcn@latest add`. Installation is part of Pro (a licensed registry). The live preview is public. Individual blocks such as [Agent Tree](https://knowns-ui.com/docs/agent-tree), [Usage Meter](https://knowns-ui.com/docs/usage-meter) and [Run Budget and Board](https://knowns-ui.com/docs/run-budget-board) have their own install pages. |
| The budget stops the agent at the limit | Not shown, and not stated as a stop | The video never fills the bar. The dashboard docs say the budget meter "Warns at 80%." The Usage Meter docs add a default `warnAt` of 0.8, a "Limit reached" label at 100%, and an "Add credits" call to action. That is a UI state, not documentation that the agent is halted. |

The video-model analysis said the budget was $5,000 and 38% used. The 14.5 second still shows Budget $5.000 and 39% used, which matches $1.960 as 39% of five dollars. Use the still.

This note did not install the Pro registry, did not run the live preview, and did not inspect the component source.

## Useful replies

- [@hyeokStory](https://x.com/hyeokStory/status/2127064682876014701): "'Thinking…' is fine for ten seconds. After a minute I'd like to know if it's waiting on me." The author's inbox reply above is the useful part of that exchange.
- [@mindinpanic](https://x.com/mindinpanic/status/2127070644604915895) wanted to see which files the agent touched and what it was about to run. That is the change-summary and permission-request follow-up above.
- [@m_alrokhayes](https://x.com/m_alrokhayes/status/2127136304748179915) (20:23 Europe/London) asked whether the budget limit actually stops the agent, or only warns. The video does not show this, the author had not answered when the thread was read, and the Knowns UI docs only document a warning at 80% plus a "Limit reached" label. Treat the question as open.
- [@durdy1](https://x.com/durdy1/status/2127079100204675505) only posted an emoji.

## Related notes

- [Needs-you decision inbox (@kevinkern)](2026-11-08-kevinkern-needs-you-inbox.md): a closer look at a decision inbox with options, consequences, a recommended choice and an Undo window; keep merge and deploy approval separate.
- [Fixora dashboard (@nizamdesign)](2026-11-03-nizamdesign-fixora-dashboard.md): an ops home with a needs-attention count and an insight card that states evidence, risk and cost of acting or not.
- [Agent activity log and undo (@iliasconfidency)](2026-11-02-iliasconfidency-agent-activity-undo.md): a unified log of agents and people, with policy-cleared acts and typed Undo.
- [Agent Fleet (@flohoeller)](2026-11-02-flohoeller-agent-fleet.md): a two-level fleet tree with Needs you, inline Approve or Reject, and per-agent cost and time (AffectUI, not Knowns UI).
- [Maple Factory (@afomera)](2026-11-02-afomera-maple-factory.md): a factory review inbox with proofs before merge.
- [CarePath show-your-work (@iliasconfidency)](2026-11-02-iliasconfidency-carepath-show-your-work.md): a failure or extraction card that cites sources and splits verified from needs-your-eyes.
- [Attention bottleneck and gen UI (@odysseus0z)](2026-11-01-odysseus0z-attention-bottleneck-gen-ui.md): personal agents converge on a router plus workers; the scarce resource is attention.
- [Architecture studio planner (@_code_and_chill)](2026-11-29-_code_and_chill-architecture-studio-planner.md): a Talmo planner template with dependency lines and cascading reschedule (companion note in the same commit).

## Copilot mapping

Steal the information design, not the Knowns UI kit, unless you have a reason to take a Pro licence for a TypeScript dashboard. On Sam's GitHub Copilot factory, most of these panels already have a native hook, and a few do not.

- The step log and the tool-call trace map onto Copilot coding-agent session logs on the pull request, plus Actions run logs. GHCP does not ship a Gantt waterfall of `search_code` / `read_file` / `run_tests` spans, and it does not show a live multi-agent tree (Orchestrator, Researcher, Writer and so on) with a cost on each node. A factory dashboard would have to assemble that from session logs, if the logs are rich enough; do not assume they are.
- The change summary the author described (plus and minus per file, and a per-file diff) is a pull request files view. You do not need a new component for that; you need the agent to open a PR rather than hide edits in a session.
- "Needs you" and the waiting-on-you inbox map onto an issue- or Teams-based queue: a structured question, options, a recommended choice, risk, and a link to the PR or session. GitHub search, labels and Projects can list those items; they are not a decision inbox with trade-offs and a next-decision flow. Custom agents, skills and instructions should force the wait into that shape instead of a spinner or a vague comment. Keep merge and deploy off the same button as "answer the question."
- The permission card maps onto the coding-agent firewall and allow-list, plus any tool that already asks before it runs. GHCP does not, in the product UI, show the exact SQL or shell command with Allow once, for the session, or always, as a first-class card. If you need that, build it in front of a tightly scoped Action or environment, and log the grant.
- "Slide to deploy" maps onto [Actions environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) with required reviewers, not a slider. The gate should stay in GitHub: required checks, environment protection, and a human review of the PR. A dashboard knob that deploys around those rules is a downgrade.
- The failure summary maps onto Actions logs and the coding-agent session, rewritten as a short "why it failed" with cited sources (the log, the test file, the context limit). That write-up is not a native GHCP view; an Agentic Workflow or a skill can draft it under the failing check, and a human should still open the log.
- Budgets are the open question in the thread, and GitHub's answer is clearer than Knowns UI's. Copilot is now billed in [AI credits](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing) (premium-request budgets were converted). [Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) draws on included compute, then on paid usage. In both cases, [budgets](https://docs.github.com/en/billing/how-tos/set-up-budgets) can either warn (email and a banner at 75%, 90% and 100%) or hard-stop, and the hard stop is not the default: if you do not select "Stop usage when budget limit is reached," usage continues. Exceptions: user-level Copilot budgets always hard-stop, and an account with no payment method is blocked once included Actions compute is gone. On Copilot Business and Enterprise, additional credit usage is allowed by default until an admin turns that policy off. The factory dashboard can show remaining AI credits and Actions spend, but the session UI does not show a live per-run bar like the demo, and a Knowns-style "Limit reached" label is not the same as GitHub actually stopping the agent.

Keep pstack's deterministic checks as the merge gate. A prettier ops board does not replace tests, lints or environment protection. Use it to route attention (what is running, what is waiting, what failed and why) and to make the human's yes or no apply to a named command, a named environment, or a named PR.
