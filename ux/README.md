# ux/

Agent UI component references for designing agent frontends (for example the TypeScript frontend of Sam's work project). Stills and marketing cards collected from X posts and the AffectUI agents category; see `agent-components/` for images and per-source notes.

## Notes

- [Bark shell state grid (@makisuo)](2026-12-14-makisuo-bark-effect-ui-state-grid.md): two short clips (from a video-model analysis) of the Bark browser shell rendered as a grid, 46 named states in 1.32 s and 102 Effect UI Play tests in 782 ms; "every app state" means a hand-listed catalogue, the timings are self-reported, most Play tests sit on the open PR 53 branch, and the speed gain is credited by the author to an in-memory storage layer.
- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): Knowns UI demo of a run board (agent tree, context treemap, budget, step log, needs-you pipeline, inbox and traces); all data is mock, the install path is a Pro shadcn-style registry, and the docs warn at 80% without proving a hard budget stop.
- [Talmo architecture studio planner dashboard (@_code_and_chill)](2026-11-29-_code_and_chill-architecture-studio-planner.md): paid React template (store pitch $97.50, vendor pitch, mock sample data) with a timeline row per person, dependency lines and cascading reschedule, toast plus Undo, a capacity sidebar and a dark KPI card.
- [Needs-you decision inbox (@kevinkern)](2026-11-08-kevinkern-needs-you-inbox.md): cross-project questions with reviewed options, consequences and a sending Undo window; hide trace noise, retain evidence, and keep merge/deploy approval separate.
- [Fixora dashboard (@nizamdesign)](2026-11-03-nizamdesign-fixora-dashboard.md): ops home with needs-attention count, backlog-gap chart, health heatmap, and an AI insight card (evidence, risk, cost of acting vs not, one primary action); dark and light share tokens.
- [Limit-change replay (@iliasconfidency)](2026-11-02-iliasconfidency-limit-change-replay.md): before widening an approval limit, replay the last 90 days with Would clear / Still asks, then wait for the owner to confirm.
- [Auton approvals flow (@jubayer6910)](2026-11-02-jubayer6910-auton-approvals.md): agent permission escalations with scope diff, approve-with-limits, ask-the-agent, and deny-with-reason chips.
- [Agent activity log and undo (@iliasconfidency)](2026-11-02-iliasconfidency-agent-activity-undo.md): Acts on its own vs Always asks you, % cleared by policy, unified agent and people log with sources and typed Undo.
- [CarePath show-your-work (@iliasconfidency)](2026-11-02-iliasconfidency-carepath-show-your-work.md): source-grounded extraction review with verified vs needs-your-eyes, best guess plus reason, duplicate and routing preview.
- [Agent Fleet (@flohoeller / AffectUI)](2026-11-02-flohoeller-agent-fleet.md): two-level fleet tree with Needs you, inline Approve/Reject, per-agent cost and time; Pro page on affectui.com.
- [Maple Factory (@afomera)](2026-11-02-afomera-maple-factory.md): Mac software-factory inbox with Done When proofs, Builder and Sentinel agents, Scout scheduled jobs and a Slack bot; public maplefactory.dev and Maple-Factory-Dev/maple-factory, though the author says it is not ready yet.
- [odysseus0z attention bottleneck and gen UI](2026-11-01-odysseus0z-attention-bottleneck-gen-ui.md): personal agents converge on a router plus workers; gen UI prediction with thread caveats, mapped to GHCP interrupt policy.
- [Good design vs AI slop](2026-10-31-good-design-vs-ai-slop.md): rules from the @uiwithjay unslopping video plus AI Design Tells, framed for Copilot skills and UI lints.
