---
title: "Headless e2e tests with digital twins (@peter_albert_)"
date: 2026-12-01
source: https://x.com/peter_albert_/status/2127679990468669698
author: "@peter_albert_"
tags: [verification, self-reported]
status: current
---

# Headless e2e tests with digital twins (@peter_albert_)

Source: [@peter_albert_, 1 Dec 2026, 08:23 Europe/London](https://x.com/peter_albert_/status/2127679990468669698). A long X post (full text in `note_tweet.text`). The author is a co-founder of Viktor ([viktor.com](https://viktor.com/), [@viktor_com](https://x.com/viktor_com)), a workplace AI employee that talks to many third-party tools. There is no image or video, and no linked repo or engineering article for the setup described. By early afternoon the same day (around 15:02 Europe/London) the post had on the order of 300 likes, 27 replies and 500 bookmarks. That is reach, not evidence.

## The claim

The opening claim is self-reported and strong: going all-in on "headless e2e tests with digital twins" was "the biggest enabler for us to ship hundreds of PRs per day per engineer and stop reading any code." Unit tests, the author says, "mostly became useless," because current agents rarely get local logic wrong. What matters is tests of user-level behaviour in a deterministic, realistic environment, so that agents find it hard to break production.

"Headless e2e" here does not mean a headless browser. It means extra API routes in the product that represent user actions, so an agent can drive the product in a programmatic way without the UI. The author still wants a layer of UI tests, but calls those slower and much more flaky.

The "digital twins" are fully functioning mock versions of every integrated service (the post names Stripe, Slack, Gmail, "and hundreds more"). For each test they run a FastAPI server that mirrors those API routes, seed it with the state the test needs, and point the app at the mock base URLs. The fakes are stateful: a message you send can later be read back from a search endpoint. The point is to avoid flaky live OAuth and hard-to-reproduce Stripe races. The closing line is that this is "very easy to build all this in a day" if you give the post itself as a prompt to your agents.

Author follow-ups in the thread, all later that morning:

- To [@ceccon_me](https://x.com/peter_albert_/status/2127711800762454497): the headless tests use additional API routes in the product that represent user actions.
- To [@etticat](https://x.com/peter_albert_/status/2127712330259870197), who asked how they keep track of tested surface and catch missing edge cases: a testing skill makes the agents list common cases and edge cases and add or extend a separate headless e2e case for each. "You will have a ton of tests this way, but you can then trust them more."
- To [@enekes_abel](https://x.com/peter_albert_/status/2127713032608653341): read-after-write cases can be tested in the same headless suite by making some systems slower at certain points, so the test is less flaky.

There were no later author replies in the thread by the time it was read, including to questions about mock drift, Salesforce, Step Functions, or downstream interface changes.

## What checks out

The useful idea is real and not new, even if the branding is. What the post describes is a hermetic, stateful service fake (a working stand-in, not a call-recording mock), plus a headless control surface for user actions. [@shafty023](https://x.com/shafty023/status/2127773046303818149) called it a hermetic test. [@ben_rapaport](https://x.com/ben_rapaport/status/2127719229986046055) and [@grosscode](https://x.com/grosscode/status/2127769664290005201) asked why say "digital twin" when the usual words are fake or mock, and "digital twin" already means something else (a data model of a physical system). [@RJaksebaga](https://x.com/RJaksebaga/status/2127755428532515181) made the same terminology point. The mechanism in the post is closer to a fake: seeded, stateful, route-compatible, with the app's base URLs swapped for the test.

Nothing in public primary sources confirms the operational claims. No repo, fixture set, or CI log was linked. "Hundreds of PRs per day per engineer," "stop reading any code," "hundreds" of twins, and "build all this in a day" are self-reported. Viktor's own marketing numbers (team counts, tools connected, run rate) were not used as evidence here and were not re-checked. The FastAPI-plus-swapped-base-URL pattern is a normal way to do this in a Python backend, but that does not prove their suite exists at the scale described.

The "unit tests are useless" line drew the best push-back. [@enekes_abel](https://x.com/enekes_abel/status/2127693201435734021) (the most liked reply) agrees that e2e is closest to real behaviour, but would still keep unit tests at business-logic seams. Retries and temporal bugs (a read coming back before a write is visible) are hard to reach in a realistic e2e environment; bending the environment far enough to force them stops it being realistic. After the author's "make some systems slower" reply, [@enekes_abel](https://x.com/enekes_abel/status/2127715592798929134) argued that slowing a service cannot guarantee order, and that mocking the network for a race starts to defeat the point of e2e. [@singh_yuvee](https://x.com/singh_yuvee/status/2127778567522332842) added that unit tests are still how the code author (including an agent) iterates without waiting for a human or a full e2e run.

Other limits in the thread, unanswered by the author:

- [@kevin_moechel](https://x.com/kevin_moechel/status/2127741849993408837): you cannot prove the real API still matches the fake. [@ykrishansrangra](https://x.com/ykrishansrangra/status/2127745277134250178) asked about downstream interface changes and separate canaries.
- [@0x1una](https://x.com/0x1una/status/2127725231485620653): the hard part is stopping the twin from becoming a second codebase you have to maintain.
- [@tah_zem](https://x.com/tah_zem/status/2127755959116161488): if the product calls models, a "deterministic" suite also needs record and replay of those calls in CI, with live models only in a separate eval run.
- [@viper_fx](https://x.com/viper_fx/status/2127760849863684191) worried that e2e is slow because of browsers; that misses the author's split (programmatic headless routes first, UI tests as the slower layer), but the cost of a large e2e suite is still real. [@chrisdudekdev](https://x.com/chrisdudekdev/status/2127728576875159699) reported liking the path only if the tests stay fast.
- [@grosscode](https://x.com/grosscode/status/2127768962427670735) asked what you do when the system cannot run locally (for example Step Functions). No answer.
- [@nazbrainner](https://x.com/nazbrainner/status/2127691181635125495) offered a self-reported counter-example on the data side: a tool that wrote into a CRM let three wrong values through on the first real-records run, and only reading the actual records caught them. That is one anecdote, but it cuts against "stop reading any code."
- [@etticat](https://x.com/etticat/status/2127715857597907396) asked how they gain confidence the surface is covered, and whether they visualise it. The author had already described the testing skill; there was no later reply about a coverage map. [@pcofilada](https://x.com/pcofilada/status/2127712854673605099) would have a separate agent review coverage against the requirements, rather than trusting the agent that wrote the feature.

[@sprnv](https://x.com/sprnv/status/2127764392993603729) described a similar split (unit tests only for complex internal logic, otherwise user-journey e2e, plus browser smoke tests with screenshots). That is another team's claim, not a check of Viktor's suite. A couple of other "we use this" replies were treated as agreement, not evidence. Ignore routing replies and anyone asking whether to buy a named e2e product.

## Related notes

- [Tests that agents can't game](../ai-friendly-environments/tests.md): a green suite is not enough if the agent wrote weak assertions; headless e2e still needs tests that can fail.
- [Claude Code verifiers](2026-11-01-ray-amjad-claude-code-verifiers.md): own the plan and an independent check, rather than trusting only the tests the implementing agent just added.
- [Cheap code, precious trust](2026-10-26-cheap-code-precious-trust.md) and [All code is slop (except mine) (@poteto)](../poteto-advice/2026-11-11-poteto-all-code-is-slop.md): cheaper generation does not remove review or deterministic checks; "stop reading any code" is the part not to take from this post.
- [Three levers to cut review time on agent PRs (@BHolmesDev)](2026-11-13-BHolmesDev-three-review-levers.md): end-to-end flow checks as a review lever, which is the same instinct as user-level tests, without dropping the rest of the pyramid.
- [Make agents complain about the codebase (@kentcdodds)](2026-11-15-kentcdodds-agents-complain.md): another self-reported high PR count in a day; treat throughput numbers as claims until they are measured in your own repo.

## Copilot mapping

Adopt the test shape, not the slogan. On Sam's GitHub Copilot factory (Python backend, TypeScript frontend, Actions, pstack), the portable pieces are: stateful service fakes with swapped base URLs for third-party APIs; extra backend routes that represent user actions, so the fast suite does not need a browser; UI tests (Playwright or similar) kept as a slower, separate lane; and a testing skill that makes the coding agent list common and edge cases and add or extend tests for each, then stop for review. A second pass, not the same agent, should look for missing cases, as [@pcofilada](https://x.com/pcofilada/status/2127712854673605099) suggested.

Do not drop unit tests at business-logic seams, and do not treat a green fake suite as a reason to stop reading the change or to auto-merge. Keep pstack's checks as hard gates. Add something that detects drift between the fakes and the real APIs (contract tests or a periodic canary against the live service), or the twins will rot. If a task calls a model, record and replay those calls in the PR suite, and run live-model evals separately. Budget the suite so the headless lane stays fast enough for every pull request; a "ton of tests" that takes too long will be skipped.

Skip "hundreds of PRs per day per engineer," "stop reading any code," and "build all this in a day" as planning targets. Those were not checked. Build the fakes for the integrations you actually have, starting with the flakiest ones, rather than aiming at "hundreds more" in a single prompt.

## Keeping digital twins reliable and low-maintenance

To avoid the "second codebase" trap (`@0x1una`) and silent drift (`@kevin_moechel`, `@nazbrainner`), combine a "well-trodden paths" scope (only modeling the high-traffic, stable core of an API) with the following practices:

- **Generate Pydantic schemas from upstream specs:** Generate FastAPI request/response models directly from OpenAPI or JSON Schema definitions (for example via `datamodel-code-generator`) rather than hand-writing DTOs. Keep handwritten twin code focused on minimal state transitions.
- **Fail loudly with a strict `501` catch-all:** Never let unmodeled routes, unexpected query parameters, or unknown headers return `200 {}`. Add a fallback route that returns `501 Not Implemented` with diagnostics, and log twin route hit counts in CI so dead handlers can be pruned.
- **Wrap integrations in a narrow Anti-Corruption Layer (ACL):** Put third-party calls behind a small internal adapter so the twin only has to emulate the narrow surface the app actually uses.
- **Run dual-target contract canaries:** In a scheduled job outside the PR path, send the same canonical requests (including invalid enums and bad field types) to both the twin and the real vendor sandbox, diffing status codes, response schemas, and validation errors.
- **Hybridize stateful core + record-replay edges:** Keep stateful FastAPI routes only for core workflows (auth, CRUD, idempotency, webhooks); use scrubbed record-replay cassettes for read-heavy long-tail endpoints and model calls, refreshed on a schedule.
- **Use `/__control/` barriers instead of artificial delays:** Replace `sleep()` or "make some systems slower" (`@enekes_abel`'s pushback) with deterministic control endpoints: async/webhook flush gates (`POST /__control/flush`), virtual clock advances (`POST /__control/advance-time`), header-driven fault injection (`X-Twin-Fault: 429`), and per-test state isolation (`X-Test-Run-Id` or `POST /__control/reset`).
- **Protect twin contracts from implementing agents:** Require separate review (`CODEOWNERS` or an independent verifier pass) when a PR modifies a twin's validation or state rules so an agent cannot weaken a twin to make a broken feature pass. Maintain a lightweight fidelity manifest per integration tracking which endpoints are stateful, which are replayed, and when the last live canary passed.
