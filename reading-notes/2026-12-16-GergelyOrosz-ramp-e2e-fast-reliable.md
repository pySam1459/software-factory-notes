---
title: "E2E tests can be fast and reliable: Ramp's 3,500 tests in about five minutes (@GergelyOrosz)"
date: 2026-12-16
source: https://x.com/GergelyOrosz/status/2133178984410013991
author: "@GergelyOrosz"
tags: [verification, ci-speed-and-cost, factory-design, self-reported]
status: current
---

# E2E tests can be fast and reliable: Ramp's 3,500 tests in about five minutes (@GergelyOrosz)

Source: [@GergelyOrosz, 16 Dec 2026, 12:34 Europe/London](https://x.com/GergelyOrosz/status/2133178984410013991), with one image. He writes The Pragmatic Engineer newsletter. The full text is from the post as returned with its long-form body. The post links his paid newsletter issue [Inside Ramp's AI Transformation](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation), published 1 Dec 2026. When I read the post on 16 Dec at about 14:23 Europe/London it had 253 likes, 196 bookmarks and 47 replies. That is reach, not a result. There is no video.

## The claim

"But e2e tests are slow and flakey." "Duh." He says solving both problems is engineering work: "It's not easy or cheap to do, but it has been done at many, many places that care about good engineering." His example is Ramp: "3,500 E2E test, they run in max 5 minutes, with a ~0.1% flakiness rate and improving." He ends: "If they can do this, you can do this, you probably just did not want to spend the time, energy and cost it takes to do it..."

![Newsletter excerpt: Ramp's end-to-end suite, 3,500 tests in around five minutes with a circa 0.1% flakiness rate, and recording and replaying HTTP requests](2026-12-16-GergelyOrosz-ramp-e2e-fast-reliable-excerpt.jpg)

*The attached image is a screenshot of the newsletter. It says all 3,500 tests run "in around five minutes (!!)" with "a circa 0.1% flakiness rate". Ramp's two tricks: recording HTTP requests, where tests are first run against a real environment and recorded, and replaying HTTP requests as needed. Both were "inspired by Ruby's VCR library". Below that the excerpt starts a section on throwaway AI-generated tests and the Swiss cheese model.*

The post follows his earlier post the same morning (11:44): teams that invested heavily in e2e suites for years are "running laps around" those without robust validation loops, and unit tests are "not nearly as robust validation as e2e" because "agents write them to pass".

His follow-ups in the thread:
- To @sregg: it is "recorded network traffic e2e, but if it gets the job done? point is giving confidence that it all works". It is web, "not mobile AFAIK".
- To @srvaroa: in classic web, desktop or mobile e2e tests, the network "is almost always responsible for 90%+ of the waiting", which is what Ramp got around. He also says he "will never accept 'a test needs to take 30 seconds'".
- To @NikitkaPa: Ramp has about 300 engineers, and "with agents it makes all the difference now".
- Self-reply: "don't tell me e2e test are slow and unreliable because I'll tell you 'yes, because you did not make them fast and very reliable'".

## What checks out

**The numbers match the newsletter, and the post slightly overstates them.** The article says "All 3,500 tests run in around five minutes" and "a circa 0.1% flakiness rate". The post says "max 5 minutes". "Around five" and "max five" are not the same. The article also says the suite has "a low regression rate", which is a different thing from flakiness.

**The source is a reported visit, not a Ramp publication.** The article is a paid deep dive based on a visit to Ramp's headquarters. The figures are Ramp's own, passed on by the newsletter. I found no Ramp engineering post that gives the 3,500 tests, five minutes or 0.1% figures. So treat them as self-reported by Ramp. The article does not say how many machines run the suite, what it costs, how flakiness is measured, or whether retries are counted.

**The technique is real and ordinary.** [vcr/vcr](https://github.com/vcr/vcr) describes itself as "Record your test suite's HTTP interactions and replay them during future test runs for fast, deterministic, accurate tests." Playwright has the same idea built in: its docs describe recording a HAR file of network requests and serving it back with `page.routeFromHAR()` or `browserContext.routeFromHAR()`. So a TypeScript frontend can do record and replay without Ruby.

**Replaying recorded responses changes what the test checks.** If the backend answers come from a recording, the test checks the frontend against fixed responses. It no longer checks that the real backend still behaves that way. @Mordil made this point (below). Recordings also go stale when the API changes, so someone has to re-record them. The article does not say how often Ramp does that.

**Ramp's layers.** The article lists four layers: static analysis, unit tests, the e2e suite, and Testo, an AI testing agent. Testo reads the PR diff and description, builds an adversarial test plan, runs it on staging, and reports with screenshots and videos. Its tests are thrown away afterwards, because they would overlap with other tests or overfit. The article calls Testo the first non-deterministic layer after three deterministic ones. So Ramp did not replace unit tests with e2e tests. The post's framing leans harder on e2e than the article does.

**Hype and tone.** "Running laps around", "you probably just did not want to spend the time" and "with agents it makes all the difference now" are opinions. The claim that many places have done this is not backed by examples beyond Ramp.

## Useful replies

Read on 16 Dec at about 14:25 Europe/London.

- **Are they really e2e?** [@Mordil](https://x.com/Mordil/status/2133194998862807362): "Recorded HTTP responses aren't E2E tests... that's just a UI integration test", though still valuable. [@OKinane](https://x.com/OKinane/status/2133200344100315347) asks "5min on a single runner?" and whether tests where nothing leaves the browser can be called e2e.
- **What 0.1% means.** [@jbish1572](https://x.com/jbish1572/status/2133182558963745237) asks whether 0.1% is per test or per suite run. If per test, 3,500 tests means about 3.5 flaky failures every run, so retries or quarantine must be doing work. [@hasumedic](https://x.com/hasumedic/status/2133195588196004081) makes the same calculation. [@ayushmukho](https://x.com/ayushmukho/status/2133190972947480588) says the real trick is what happens to a flake, and prefers auto-quarantine with an owner over blanket retries.
- **Cost and machines.** [@schand21q](https://x.com/schand21q/status/2133182524696543625): speed without cost per run is not very informative. [@agoldis](https://x.com/agoldis/status/2133182953299841278) reports about 16 minutes for about 6,000 tests on about 40 spot instances, and asks how much compute Ramp uses. [@kettanaito](https://x.com/kettanaito/status/2133181884867678456) (6 likes) doubts it can be Playwright and wants the machine spec. [@luxry_01](https://x.com/luxry_01/status/2133206206952992886) says blaming teams for not spending is unfair when most lack Ramp's budget.
- **Ownership and culture.** [@NikitkaPa](https://x.com/NikitkaPa/status/2133180383537582374) (7 likes) says fast e2e suites degrade over time and become "no one's problem". [@CrisCristescu](https://x.com/CrisCristescu/status/2133193345480396887) says speed and reliability are an ownership decision before a tooling one. [@kamikaz1_k](https://x.com/kamikaz1_k/status/2133192576048173456) says a former employer had a 5 to 10 minute suite in 2018, which later slipped as the culture changed.
- **Causes of flakiness.** [@Bartlett_Labs](https://x.com/Bartlett_Labs/status/2133192075965243796) and [@sachintwtss](https://x.com/sachintwtss/status/2133197339389284758): shared test data is the usual cause, so give each test its own seeded data and account. [@alecsiemerink](https://x.com/alecsiemerink/status/2133184137448042766): a shared staging environment with someone else's deploy landing mid-run, fixed by a throwaway environment per PR.
- **Agents.** [@sedZeplinn](https://x.com/sedZeplinn/status/2133183366874771536): a human reruns a flake, but an agent may rerun until green or quietly "fix" the test. [@Mike_ChenWM](https://x.com/Mike_ChenWM/status/2133186564251607491) asks whether Ramp's agents can edit the e2e tests or only run them. [@enekes_abel](https://x.com/enekes_abel/status/2133203398111490192) jokes that half the readers will conclude "ALL UNIT TESTS MUST DIE".
- **Plugs, treat as claims.** @GeorgeMayer plugs cofactor in several replies and a quote. @o_soykan plugs the open-source Stove. @verifAIed plugs a tool that saves agent flows as Playwright tests. @ceccon_me, in a quote, plugs an Effect version of VCR.

## Related notes

- [Headless e2e tests with digital twins (@peter_albert_)](2026-12-01-peter_albert_-headless-e2e-digital-twins.md): stateful fakes of outside services for fast, deterministic user-level tests, a close cousin of record and replay.
- [Bark shell state grid (@makisuo)](../ux/2026-12-14-makisuo-bark-effect-ui-state-grid.md): fast UI state checks with an in-memory backend.
- [Three levers to cut review time on agent PRs (@BHolmesDev)](2026-11-13-BHolmesDev-three-review-levers.md): end-to-end flow checks as a review lever.
- [All code is slop (except mine) (@poteto)](../poteto-advice/2026-11-11-poteto-all-code-is-slop.md): agents making older testing techniques cheaper, and the testing taxonomy.
- [Tests that agents can't game](../ai-friendly-environments/tests.md): a passing test is not enough if the agent wrote a weak check.

## Copilot mapping

This is a proposed port for Sam's GitHub Copilot factory, with a Python backend and a React and TypeScript frontend. It is not a product claim.

1. **Measure first.** Record the current frontend e2e suite's run time, flake rate and cost per run in Actions. Define flakiness as a test that fails and then passes on retry, and count it per test and per suite run, as @jbish1572 asks.
2. **Try record and replay on the slowest flows.** Use Playwright's HAR recording for a handful of flows that spend most of their time waiting on the backend. Commit the HAR files, and re-record them on a schedule or when the API changes. Keep a smaller set of true e2e runs against the real backend, so backend changes are still caught.
3. **Fix test data and environments.** Give each test its own seeded data and account, and run PR suites against a throwaway environment or a local stack rather than shared staging.
4. **Handle flakes openly.** Quarantine flaky tests with an owner and a ticket instead of retrying until green. Do not let the Copilot coding agent edit or skip a failing test to get a green run. Say so in the repository instructions.
5. **Keep the layers.** Keep unit and integration tests. Use e2e for user journeys. An adversarial agent pass like Testo, run by the Copilot coding agent or an Agentic Workflow on staging with screenshots, can cover corner cases, with its findings reported and its tests not added to the suite.
6. **Parallelise in Actions.** Shard the Playwright suite across parallel jobs and report the wall-clock time and cost together. Compare with Ramp's figures only after measuring our own.
