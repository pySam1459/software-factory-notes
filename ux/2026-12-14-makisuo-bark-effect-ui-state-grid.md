---
title: "Bark shell state grid: 46 named UI states in 1.32 s, and 102 Play tests in 782 ms (@makisuo)"
date: 2026-12-14
source: https://x.com/makisuo/status/2132451063848689931
author: "@makisuo"
tags: [verification, agent-ux, browser-tools, self-reported]
status: current
---

# Bark shell state grid: 46 named UI states in 1.32 s, and 102 Play tests in 782 ms (@makisuo)

Source: [@makisuo, 14 Dec 2026, 12:22 Europe/London](https://x.com/makisuo/status/2132451063848689931), with an 8 second video. A follow-up, [14 Dec 2026, 18:55 Europe/London](https://x.com/makisuo/status/2132550078225363439), quotes it and adds a 1.8 second video. @makisuo's bio says he is a founding engineer at Superwall and works on @mapledotdev (Maple, an observability product for Effect apps). The app in the clips is [Bark](https://barkbrowser.com/), his own open-source browser ([Makisuo/bark](https://github.com/Makisuo/bark)). By about 18:57 Europe/London on 15 Dec the post had 691 likes and 858 bookmarks. That is reach, not a result.

**How this note was made.** What the clips show comes from a video-model analysis, checked by me against extracted frames. I did not watch the clips play. The three stills below are frames from the same files. Text I quote from the clips is on-screen text. Times are clip times.

## The claim

"Rebuild the shell of barkbrowser.com with an Rune @EffectTS_ UI adapter and it's FAST. Can test every app state in less than 2 sec."

![Grid of 46 UI states with the timer at 1.32 s and the counter at 46 / 46 states](agent-components/2026-12-14-makisuo-bark-effect-ui-state-grid-grid-46-states.jpg)

*Clip 1 at 1.4 s. The timer reads 1.32 s, the middle label "real time, not sped up", and the counter "46 / 46 states". The grid has light and dark tiles of the browser shell.*

What the analysis and the frames show:

- **Clip 1 (8.2 s).** A grid fills with UI snapshots. The timer stops at 1.32 s and the counter reads 46 / 46 states. From about 1 to 6 s the clip zooms into single states, with a name and number bottom left, such as "settings privacy light" (21/46), "downloads light" (11/46) and "downloads dark" (34/46). At the end an overlay reads "46 states in 1.3 s", "light + dark - every sheet, menu and popover" and "native Metal renderer, no window, no clicking".
- **Clip 2 (1.8 s), the follow-up.** A denser grid labelled "Bark / Effect UI Play". The timer runs to 782 ms and the counter reads "102 / 102 tests". There is no zoom and no overlay. The post says "You can just make things even faster double the tests half the time".
- **No verdict shown.** Neither clip shows a terminal, a file name, or a pass or fail line. Nothing on screen says what makes a state or a test pass.
- **Mock content.** The address bar shows example.org, the tabs are "Document 0", "Document 1" and so on, and the downloads are placeholders. Treat the content as mock data.

![Zoomed state "settings privacy light", 21 of 46](agent-components/2026-12-14-makisuo-bark-effect-ui-state-grid-settings-privacy.jpg)

*Clip 1 at 4.5 s. The Settings sheet on its Privacy tab, light theme, over the sidebar with the mock tabs.*

![Grid labelled "Bark / Effect UI Play", 782 ms, 102 / 102 tests](agent-components/2026-12-14-makisuo-bark-effect-ui-state-grid-play-102-tests.jpg)

*Clip 2 at 1.6 s. The follow-up grid, with the counter at 102 / 102 tests.*

**His own explanation of the speed.** Asked where the speed comes from, he replied: "build a in memory storage layer for the tests setup now which was most of the gains here" (14 Dec, 19:23). Asked whether the tests are in the repo, he said "not yet but soon hopefully by tmrw!" (14 Dec, 14:28).

## What checks out

**What this is.** Snapshot or state-catalogue testing of a UI. Someone names a set of UI states (sheets, menus, popovers, settings tabs, in light and dark), the renderer draws each one without a window or clicks, and the results are laid out as a grid. It is made fast by rendering headlessly with a native renderer, and, by his account, by an in-memory storage layer in the test setup. The useful idea for agents is that an agent can render every named state cheaply and look at the grid to check its own work.

**"Every app state" means a list, not the state space.** The clip counts 46 named states, and the follow-up 102 tests. These are hand-enumerated cases. The number of states a browser shell can be in, across tabs, profiles, settings and content, is far larger. [@59thProfile](https://x.com/59thProfile/status/2132689856845566380) replied "It's not even close to every app state", and in quote posts wrote "theres over a trillion" and "there's 9.4 trillion at a depth of 56". The trillion figures are not backed by anything shown, but the point stands: a catalogue covers the states someone listed. It is not exhaustive, and it says nothing about states nobody thought to name.

**The repo, checked on 15 Dec.**

| Item | What I found |
|---|---|
| [Makisuo/bark](https://github.com/Makisuo/bark) | Exists. Described as "An Arc-style Chromium browser, but designed to support other browser engines in the future, with its UI in Effect UI". |
| [PR 53](https://github.com/Makisuo/bark/pull/53), "Render Bark's macOS shell natively with Effect UI and Rune" | Still open, not merged, last updated 15 Dec 18:02. Its description reports its own frame timings, such as 1.24 ms p95 for native update and encode. Those are self-reported. |
| Play tests on `main` | Three `*.play.test.ts` files, 22 tests by my count, from PR 48 merged on 13 Dec. |
| Play tests on the PR 53 branch | 19 `*.play.test.ts` files, about 100 tests by my count. Close to the 102 in clip 2, but I could not match them exactly, and the clip may be from a different commit. |
| In-memory storage | On the PR 53 branch, `volatileProfiles` keeps profile saves in a `Map` in memory, and `CONTRIBUTING.md` says "Single-session tests keep profile saves in memory". A commit on 14 Dec at 18:07, "Run independent Play tests concurrently with session-local profile saves", turned on concurrent Vitest runs. This fits his reply, but I did not run anything, so I cannot say how much of the speed it explains. |
| The 46-state grid generator | I did not find a script that builds the grid. Not checked beyond a file-name search. |

So the tests he said were not yet in the repo are partly on `main` and mostly on an unmerged branch. The claim that this is reproducible by others is not yet true for the full suite.

**Rune.** [anomalyco/rune](https://github.com/anomalyco/rune), "Rune: Native UI framework", exists. A reply from @thefubhy says the browser is "effect & effect ui backed by rune as a effect ui host". I did not check how Rune and Effect UI fit together beyond that.

**Timings are self-reported.** 1.32 s for 46 states and 782 ms for 102 tests are read off the clips. There is no hardware, no run count and no baseline, and "real time, not sped up" is a caption, not proof. "Double the tests half the time" compares clip 2 with clip 1, but the two clips count different things (states and tests).

**What the tests check.** The Play tests I read on the branch are interaction tests in Vitest. They drive the UI through Effect UI's test host with a virtual clock and assert on roles, text and browser state, for example that a delete-profile confirmation appears. That is a real check. The grid in clip 1 looks like rendered pictures, and no assertion is visible, so I cannot say whether the 46 states are checked by code or only shown.

**Plugs in the replies.** [@UzaAft](https://x.com/UzaAft/status/2132799113276084469) promotes a coming Bombadil release with third-party driver support, and [@timmaier02](https://x.com/timmaier02/status/2132564157367238933) links peachsim.com. Treat both as plugs. Bombadil itself is real, as the [poteto stream note](../poteto-advice/2026-12-11-mattyp-poteto-software-factories-discussion.md) records.

**Maple.** @mapledotdev is Maple, an observability product, not the Maple Factory UI in [the Maple Factory note](2026-11-02-afomera-maple-factory.md) by @afomera. I found no link between the two, so I have not treated them as related.

## Useful replies

- [@rizzrark](https://x.com/rizzrark/status/2132478594593255795): "are the tests in the repo?" The right question. His answer was "not yet".
- [@59thProfile](https://x.com/59thProfile/status/2132689856845566380): "every app state" is an overclaim, as above.
- [@stephen_rayner](https://x.com/stephen_rayner/status/2132890830675534110): "Sounds like snake oil. How can this be this good?" Scepticism with no detail.
- [@andrewvijay](https://x.com/andrewvijay/status/2132735672171790470), on the follow-up: "Is this property based testing? Is it rendered in different browser tabs in parallel?" Unanswered when read. From the branch, the Play tests are example-based interaction tests run concurrently, not property tests.
- [@ericjuta](https://x.com/ericjuta/status/2132466552662343869): "slap some model based testing on top!" A fair next step: generate states from a model instead of listing them.
- [@jedintech](https://x.com/jedintech/status/2132519360115917239): asks for something like this for iOS simulators, where testing is slow.
- [@powlymoli](https://x.com/powlymoli/status/2132768431174762565): asks whether a full Effect stack with a TanStack frontend should move to Effect UI. [@ribelo_](https://x.com/ribelo_/status/2132811584946983043) answers that he moved 200 files and tests went green first try. Self-reported.
- [@danvdm](https://x.com/danvdm/status/2132499622312735188) and [@unboundedchanne](https://x.com/unboundedchanne/status/2132586970048282952) ask what Effect UI and Rune are. Many viewers did not know the stack.
- @refactorordie, in a quote post: "We have the same thing and it works for multiplayer state testing as well." No link checked.

I ignored @bot routing replies and plain praise.

## Related notes

- [Headless e2e tests with digital twins (@peter_albert_)](../reading-notes/2026-12-01-peter_albert_-headless-e2e-digital-twins.md): stateful fakes of outside services so tests are fast and deterministic, the same idea as the in-memory storage layer.
- [A discussion on software factories (@mattyp, @poteto)](../poteto-advice/2026-12-11-mattyp-poteto-software-factories-discussion.md): UI property testing and Bombadil, the exploring counterpart to a fixed state catalogue.
- [All code is slop (except mine) (@poteto)](../poteto-advice/2026-11-11-poteto-all-code-is-slop.md): Bombadil for UI property-based testing, and feature maps.
- [Find state machines, check their rules, then show the flows (@poteto)](../poteto-advice/2026-11-08-poteto-formal-verification-statecharts.md): listing states and flows from the user's point of view.
- [Tests that agents can't game](../ai-friendly-environments/tests.md): a grid or a green run is not enough without a check that can fail.

## Copilot mapping

This is a proposed port for Sam's TypeScript frontend, not a product claim. Nothing here needs Bark, Rune or Effect UI.

1. **Keep a named-states fixture file.** List each UI surface and its meaningful states (empty, loading, error, long text, permission denied, light and dark) in one file, for example `ui-states.ts`, with a name, a route or component, and the seed data. This is the catalogue the grid comes from. Review it when a surface changes.
2. **Render the catalogue with Playwright in Actions.** Use Playwright's component or page tests with a fixed viewport, seed each state, and save a screenshot per state. Build one contact-sheet image from them and upload it as a workflow artefact, so a reviewer sees every state at once. Compare against approved baselines only for states that are stable, and expect to review diffs by eye.
3. **Use an in-memory backend fake.** Point the frontend at a fake API backed by in-memory data, seeded per state, as the digital-twins note does for outside services. This removes disk, network and login from the run and keeps states repeatable. Bark's `volatileProfiles` is the same idea.
4. **Add assertions, not just pictures.** For each state, assert on roles and text with Playwright locators, as the Bark Play tests do. A screenshot shows a change; an assertion says whether it is wrong.
5. **Instruct the Copilot coding agent.** Add to the repository instructions: for every new or changed UI surface, add its states to the named-states file, run the catalogue, and attach the grid image to the PR with a list of states added or changed. The coding agent can read the grid and fix visible breaks before asking for review.
6. **Say "named states", not "every state".** In PR descriptions and agent instructions, report the catalogue size and what it leaves out. Use exploratory checks, such as a Bombadil-style run on staging, for states nobody listed.
7. **Measure on our own hardware.** Time the catalogue run in Actions before and after the in-memory fake. Do not plan around 1.32 s or 782 ms.
