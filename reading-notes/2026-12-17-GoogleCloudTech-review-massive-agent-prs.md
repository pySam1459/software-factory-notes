---
title: "Seven layers for reviewing massive agent-generated PRs (@GoogleCloudTech)"
date: 2026-12-17
source: https://x.com/GoogleCloudTech/status/2133604470655180843
author: "@GoogleCloudTech"
tags: [review-and-merge, verification, skills-and-instructions, browser-tools, vendor-pitch, self-reported]
status: current
---

# Seven layers for reviewing massive agent-generated PRs (@GoogleCloudTech)

Source: [@GoogleCloudTech, 17 Dec 2026, 16:45 Europe/London](https://x.com/GoogleCloudTech/status/2133604470655180843), an X Article titled "7 practical ways to review massive agent-generated PRs", with about 9 minutes of embedded video. @GoogleCloudTech is Google Cloud's developer account, so treat the article, the video and the Google, Gemini and Antigravity tools in them as vendor material. This note combines a video-model analysis of the video with the article text. Times below are full-video times. When I read the post on 17 Dec at about 18:35 Europe/London it had 174 likes, 299 bookmarks, 7 replies and 2 quotes. That is reach, not a result.

## The claim

Agent loops can produce PRs of 10,000 to 200,000 lines, and reading them top to bottom does not scale. Small PRs are still best, so the first question is whether a large PR can be split, or rewritten with less code. The opening slide asks "Is a 200,000-Line PR Valid?" and offers 10 PRs of 20,000 lines, or simplifying the change to 50,000 lines (0:00 to 0:49).

If a large PR cannot be avoided, the article says to review it in seven layers. It uses a real 11,000-line, 24-file PR as the example, [devrel-demos PR #1567](https://github.com/GoogleCloudPlatform/devrel-demos/pull/1567), "Add repo-walkthrough".

1. **One-shot AI code review with severity voting.** Several AI reviewers run in parallel, and only issues that several of them agree on are flagged.
2. **Interactive code review.** Question the diff with a coding agent such as Antigravity.
3. **Audit test coverage through TESTING.md.** The assistant summarises every test suite, what it verifies and how it was run. Then open the suspect test files yourself.
4. **Inspect system structure with repo-walkthrough.** [repo-walkthrough](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/agents/repo-walkthrough) builds an interactive graph and a video walkthrough of a repo or a PR diff.
5. **Automated visual QA.** A web app is run on phone, tablet and laptop viewports. Gemini sub-agents inspect the screenshots and video, and a coordinator filters out false positives.
6. **Audio review.** Long text is turned into a page that pairs each paragraph with audio playback and a completion checkbox.
7. **Final reliability, simplicity and security pass.** Simplify over-engineered code, remove dead code and unused imports, and generate tests with varied data for data-heavy pipelines.

The article ends with a watermelon picture: a small PR can be eaten whole, but a large one has to be sliced in different ways.

![Merged PR #1567 with a gemini-code-assist inline comment marked High Priority about API rate limits](2026-12-17-GoogleCloudTech-review-massive-agent-prs-review-comment.jpg)

*Video at 1:34. The "Merged" badge is visible on PR #1567. Below the diff, a single gemini-code-assist bot comment carries a "High Priority" badge and warns that running heavy audio-transcription requests concurrently with `Promise.all` can trigger a 429 rate limit. No other reviewer is shown.*

## What checks out

**The example PR is real, and one account opened and merged it.** PR #1567 is closed and merged. It was created on 9 Oct 2026 at 21:45 Europe/London and merged at 22:22, about 37 minutes later. It adds 11,150 lines, deletes none, and changes 24 files in 2 commits. The account that opened it also merged it. There are no ordinary comments and 16 review comments, all from bots: 9 from github-advanced-security (CodeQL warnings about client-side XSS and open redirects in generated HTML examples, and incomplete sanitisation in a test) and 7 from gemini-code-assist with high, medium or security-medium badges. So the example PR shows bot review, but no human review trail before merge.

**Layer 1: the article claims voting, the video shows one bot.** The article describes several AI reviewers in parallel and severity voting, where only issues several reviewers agree on are flagged. The video (1:13 to 1:53) shows only a single gemini-code-assist bot leaving a summary and inline comments with priority badges, such as High Priority for the rate limit point and Medium for URL-encoding branch names. The PR's review comments match that: one bot with priority labels. Nothing shown supports the voting claim.

**Layer 2 and layer 3 are shown as described.** In the Antigravity CLI (1:54 to 3:06) the presenter asks for a one-sentence summary of each file and gets a list of 24 files, then asks how `fetch_repo.py` ranks files. [TESTING.md](https://github.com/GoogleCloudPlatform/devrel-demos/blob/main/agents/repo-walkthrough/TESTING.md) exists on GitHub, with "Quick Run" and "What Each Suite Verifies" sections, and the video shows it at 3:07 to 4:26.

![Interactive architecture graph for PR #1567, with files grouped into layers from skill and docs entry down to examples and test suite](2026-12-17-GoogleCloudTech-review-massive-agent-prs-architecture-graph.jpg)

*Video at 5:30. The repo-walkthrough graph for PR #1567 groups the changed files into layers, from "Skill & docs entry" down to "Examples & test suite", with arrows between files. A panel on the right shows the selected file's diff, and a step bar at the bottom walks through the PR. The right edge is cropped to remove the presenter's camera bubble.*

**Layer 4: repo-walkthrough is in the repo.** The skill is added by the same PR. The video shows its SKILL.md (4:40 to 5:02), the prompt asking the agent to turn the PR into "a walkthrough, visualizer, website, and video" (5:02), and the resulting dark-mode graph (5:25 to 6:07), where hovering a node shows its diff and a summary.

![Visual QA slide "Fix 2 Dock covers the radar", with before and after screenshots of a 3D demo app](2026-12-17-GoogleCloudTech-review-massive-agent-prs-visual-qa-before-after.jpg)

*Video at about 6:46. A slide from the visual QA section shows "Fix 2 Dock covers the radar": in the before image the dock and a speed readout cover part of the radar, and in the after image the radar is fully visible. This is a slide about a 3D demo app, not a run on the example PR.*

**Layer 5: visual QA is slides only, and its numbers are vendor numbers.** The visual QA section (6:08 to 7:01) is shown only on slides. It is not run on the PR. The slides use a 3D demo app on phone, tablet and desktop. Video and stills go to 6 critics, labelled on screen "Gemini 4 Hydrogen", and a merger labelled "Gemini 4 Carbon" outputs 3 fixes: the top bar covers the score, the dock covers the radar, and the top bar blocks UI text, each with before and after images. A chart shows 26/33 (79%) for Hydrogen against 23/33 (70%) for "Gemini 3.8 Flash". The fine print says: "Internal test: 33 real UI bug checks on internal apps, median of 3 runs, scored by 3 blinded judges". These are internal, self-reported vendor numbers, with the model names as shown on screen. The presenter says manual QA is still needed.

**Layer 6: audio review is shown, partly.** The audio review page (7:02 to 7:55) has an embedded architecture video, paragraphs and an audio bar, and paragraphs highlight in sync with playback. The article's per-paragraph completion checkbox was not seen in the analysis.

**Layer 7 differs between the article and the video.** In the article, layer 7 is a final reliability, simplicity and security pass: simplify over-engineered code, remove dead code and unused imports, and add varied data tests. In the video (8:14 to 9:00), the slide is "07 Application-Specific Testing" and "LAYER 7 CUSTOM RELIABILITY": UI-heavy web apps get browser e2e tests, CLIs get Linux e2e suites, and data pipelines get diverse data and volume suites. The video's version is about matching verification to the type of application. It does not mention the simplify and security pass.

**Not checked.** I did not run repo-walkthrough, the visual QA pipeline or the audio review page, and I did not check the internal 33-bug test.

## Useful replies

Read on 17 Dec at about 18:35 Europe/London.

- **Split the PR before a human reads it.** [@zazmic_inc](https://x.com/zazmic_inc/status/2133616566981771671): "Step zero is still the real lever here: if an agent can generate an 11,000-line PR, it can split it into reviewable chunks before a human opens it."
- **Separate refactors from logic changes.** [@wladefant](https://x.com/wladefant/status/2133630033625571503): "the biggest unlock we found is forcing the agent to split refactors from logic changes before opening the pr, otherwise any human or reviewer model misses subtle regressions buried in 4k lines of churn". Together these replies push the work back to the agent: make it split the PR, and keep refactors apart from logic changes, before review starts.
- **Show scope and tests first.** [@MrCat_T](https://x.com/MrCat_T/status/2133607066401190086), in Chinese, asks who can read a 10,000-line agent PR line by line, and says to lay out the scope of the change and the tests first.
- **A fast static pass, self-reported.** [@BenjaminFies1e](https://x.com/BenjaminFies1e/status/2133629712182505767) suggests a static pass of under a second before anyone reads the diff, checking for dead code after return, mutable default arguments, bare `except` and secret literals, with file and line. It claims 89 issues, 12 of them medium, found in 0.7s on the requests library. That timing and count are self-reported.
- **Vendor plug.** [@malucelli](https://x.com/malucelli/status/2133629596075471065), in a quote, says "been building exactly this" and links dffy.dev. Treat it as a vendor plug, not evidence.
- **Others.** @0xzouzou asks for a one-button version. @raphaelmalims quotes with "Nice piece". I ignored the @bot routing reply.

## Related notes

- [Three levers to cut review time on agent PRs (@BHolmesDev)](2026-11-13-BHolmesDev-three-review-levers.md): adversarial pre-review by a review agent before a human looks, end-to-end flow checks, and a merge-risk score, which overlaps with layers 1 and 5.
- [Auto-merge behind a merge-risk gate, running observe-only for now (@BHolmesDev)](2026-12-15-BHolmesDev-auto-merge-risk-gate.md): scoring PRs by risk so reviewers know where to look, and the question of who merges.
- [Bark shell state grid (@makisuo)](../ux/2026-12-14-makisuo-bark-effect-ui-state-grid.md): a fast grid of named UI states, a cheaper and more deterministic cousin of the visual QA screenshots in layer 5.
- [E2E tests can be fast and reliable: Ramp's 3,500 tests in about five minutes (@GergelyOrosz)](2026-12-16-GergelyOrosz-ramp-e2e-fast-reliable.md): browser e2e suites, as in the video's layer 7 for UI-heavy apps.
- [Headless e2e tests with digital twins (@peter_albert_)](2026-12-01-peter_albert_-headless-e2e-digital-twins.md): fast user-level tests against fakes of outside services.
- [UI hill climb with a model council (@kaelig, after @theo)](2026-11-05-kaelig-ui-hill-climb-council.md): several models judging UI output, close to the critic and merger setup in visual QA.
- [Tests that agents can't game](../ai-friendly-environments/tests.md): a passing test is not enough if the agent wrote a weak check, which matters when auditing coverage in layer 3.

## Copilot mapping

This is a proposed port for Sam's GitHub Copilot factory, with a Python backend and a React and TypeScript frontend. The agents involved should be GitHub Copilot agents. It is not a product claim.

0. **Split first.** Put a rule in the repository custom instructions, and in the Copilot coding agent's plan step, that a large change must be split into reviewable PRs, with refactors kept separate from logic changes, before a human is asked to review. This follows the replies and the article's own step zero.
1. **One-shot review and consensus.** Run Copilot code review on the PR, and add one or two custom reviewer agents with different briefs, for example correctness and security. A small script or workflow can group their comments and mark issues that more than one reviewer raised. Measure whether agreement filters noise before trusting it, since the source does not show voting.
2. **Interactive questions.** Use Copilot coding agent sessions, or Copilot Chat on the PR, to ask for a one-line summary of each changed file and to question specific files.
3. **Coverage audit.** Keep a `TESTING.md` per package or a testing skill that lists each suite, what it verifies and how to run it. Ask the reviewer agent to compare the diff with it and point to suspect tests. Check that the tests assert behaviour, not just that they pass.
4. **Structure walkthrough.** Add a walkthrough skill that groups changed files by layer and produces a diagram, for example Mermaid, plus a short written tour of the PR. Post it as a PR comment.
5. **Visual QA.** In Actions, start the React app, take Playwright screenshots at phone, tablet and laptop widths, and have a critic agent compare them with the base branch and report likely layout bugs with images. Keep a human check, as the presenter advises. A named state grid like the makisuo one is a good complement.
6. **Audio review.** Optional. A summary skill can write a short spoken-style summary of the PR. Audio is a nice extra, not a review gate.
7. **Final pass by application type.** For the frontend, run browser e2e tests. For Python services and CLIs, run integration and command-line tests. For data-heavy pipelines, test with varied and large data. Also run a simplify pass that flags dead code, unused imports and over-engineering, and let static analysis and code scanning cover security. This combines the video's and the article's versions of layer 7.
8. **Merge rules.** Do not let the account that opened an agent PR also merge it without another review. The example PR was merged by its author in about 37 minutes.
