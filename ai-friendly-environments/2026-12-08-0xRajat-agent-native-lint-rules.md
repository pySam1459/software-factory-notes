---
title: "59 lint rules for an agent-native codebase (@0xRajat)"
date: 2026-12-08
source: https://x.com/0xRajat/status/2130248604271161623
author: "@0xRajat"
tags: [guardrails]
status: current
---

# 59 lint rules for an agent-native codebase (@0xRajat)

Source: [@0xRajat, 8 Dec 2026, 10:30 Europe/London](https://x.com/0xRajat/status/2130248604271161623). A long post with no image, no video and no linked repo or article. The X API `text` field stops mid-list ("1/ no business logic inside"); the full text was read from the public fxtwitter copy of the same post, which is a note post. The author did not reply in the thread. By the afternoon of 8 Dec 2026 (around 15:00 Europe/London) the post had on the order of 100 likes, 18 replies, 2 quotes and 165 bookmarks. That is reach, not a measured quality gain.

## The claim

Custom lint rules are "one of the highest leverage ways to scale code quality with coding agents." Most people use linters for formatting and syntax; the post says to go much further, and lists 59 rules for an "agent-native" codebase, in seven groups:

| Group | Rules |
|---|---|
| Architecture (1 to 8) | No business logic in controllers; no database queries in UI components; no imports of another module's private internals; no circular dependencies between features; no cross-layer imports; no direct construction of external service clients; complexity limits on files and functions; versioned names for durable workflows |
| Database and performance (9 to 15) | No queries inside loops or map callbacks (n+1); no `select *` in production queries; pagination on collection endpoints; transaction wrappers for multi-step writes; no unbounded promise concurrency; explicit timeouts on external API calls; no synchronous filesystem calls in request handlers |
| Security and privacy (16 to 23) | Authorization middleware on protected routes; schema validation at API boundaries; no sensitive fields in logs; no raw SQL string interpolation; no hardcoded secrets; no direct environment-variable access outside the config module; no unsanitized HTML; no `eval` or dynamic function construction |
| Reliability (24 to 32) | No empty catch blocks; no floating promises; idempotency keys for payments; explicit retry policies; no silent error swallowing; cleanup for listeners and subscriptions; failure handling for background jobs; one error taxonomy; structured logging with error metadata |
| Design and frontend (33 to 39) | No arbitrary Tailwind values; no hardcoded colours, spacing or typography; no raw HTML buttons where a design-system component exists; no hardcoded z-index; accessible labels on interactive elements; no duplicated inline SVG icons; loading, empty and error states for designated data-fetching components |
| Code quality and organisation (40 to 51) | No `any` or unsafe assertions without an approved exception; no `ts-ignore`; no lint disable without justification; no skipped tests without an issue reference; no placeholder implementations in production; no mock data outside test and development directories; no deprecated API use; named exports; branded ids at domain boundaries; predictable file naming and placement; colocated unit tests for designated logic files; one function-declaration style |
| AI application development (52 to 59) | No direct LLM calls outside a shared model gateway; structured output schemas; token budgets for agent loops; execution limits for recursive agent calls; permission checks for destructive tools; versioned prompt identifiers; no hardcoded model names outside a model registry; cost and latency instrumentation for model calls |

The method after the list: every review comment, recurring bug or architectural violation is a candidate for a new rule. Identify the recurring mistake, turn it into a custom lint rule, give the rule a clear and actionable error message, let agents fix existing violations, and enforce it in CI so the mistake does not come back. The post admits that some items need type-aware or framework-specific rules, and that others need runtime checks alongside linting. The closing line is ambition plus rigour: be ambitious about what you ask agents to build, and rigorous about how you let them build it.

## What checks out

The method is the same programme as [Principles](principles.md): turn a repeated correction into a check, and make the error name the fix. It is not a new result, and the post does not claim a number of bugs prevented.

The "59 lint rules" label is too broad. A syntax linter can catch some of the list (empty catch, `eval`, `ts-ignore`, `any`, floating promises, synchronous filesystem calls in a handler). Several others are import-graph checks ([python.md](python.md) already uses import-linter for layer direction). Branded ids (rule 48) are a type-system rule, already covered in [TypeScript strictness](typescript-strictness.md). Others are behaviour or runtime policy: authorization middleware, idempotency keys, pagination, retry policy, token budgets, execution limits, permission checks on destructive tools, and cost or latency instrumentation. Those can be tests, middleware or gateway checks. Calling all 59 "lint rules" hides that split. The post itself says some need type-aware rules and some need runtime checks, so the caveat is in the source, but the headline still says lint.

There is no implementation, no config and no repo. [@hypnoglow](https://x.com/hypnoglow/status/2130277534910554344) asked which ecosystem, and which linter, supports a rule like "no business logic inside controllers", and how it is configured. No answer from the author is in the conversation. "Business logic" is a judgement about meaning, not a syntax shape, unless you define a proxy such as "controllers may not import the ORM".

"Highest leverage" is an opinion. No before-and-after is given.

## Useful replies

The sharpest pushback is about enforcement, not the list itself.

- [@hamza72x](https://x.com/hamza72x/status/2130252225461293436): "rule 0" should ban inline disable comments, or the agent adds `eslint-disable-next-line` and reports zero lint errors. [@pveloso31](https://x.com/pveloso31/status/2130265377913360704) asked the same question. The post's rule 42 is "no disabling lint rules without justification", which is close, but it does not say who may approve the justification.
- [@mvwi](https://x.com/mvwi/status/2130290720254963991), quoting the post: agents are very good at finding hacks around lint rules. Do the list, but add a regular hunt for places where they bent the rules.
- [@justinle96](https://x.com/justinle96/status/2130253564287271265) and [@agenticnexai](https://x.com/agenticnexai/status/2130269235272417755): the message should say what to do instead. "Move this into services/" gets fixed; "no business logic here" or "rule 14 failed" gets worked around. This matches [Principles](principles.md) section 3.
- [@Exori_AI](https://x.com/Exori_AI/status/2130256405353648253): a rule only counts if it runs where you commit. Their claim-check hook lived in one clone, and they say 9 commits from another clone skipped it. Self-reported anecdote, but the point stands: a local hook is not a merge gate.
- [@Nich01as_cn](https://x.com/Nich01as_cn/status/2130251978198704539): agents like "fixing" the linter instead of the code, so architectural import gates need read-only lint and harness config.
- [@gagu_sh](https://x.com/gagu_sh/status/2130256384004682049): on Java, ArchUnit can check layers and cycles, and Error Prone or PMD can check risky patterns. Useful as a reminder that the architecture items are often a dependency check, not a style rule.
- [@pekosong](https://x.com/pekosong/status/2130251650778726781): on a bug bench, three runs tried to lint on their own and all three stopped because there was no ESLint config. Self-reported.

Ignore routing replies from @bot and replies that only restate the post.

## Related notes

- [Lint rules and the ratchet](lint-rules.md): ESLint flat config, disable-directive reporting, and failing only on new violations.
- [Principles](principles.md): turn a rule into a check, error messages that name the fix, and exceptions with a reason, an expiry and an approver.
- [Python](python.md): import-linter layers, banned APIs, and one paved road.
- [TypeScript strictness](typescript-strictness.md): `any`, `@ts-ignore` and branded ids.
- [Typestate turns illegal transitions into type errors (@comfortablesoil)](2026-12-06-comfortablesoil-typestate.md): another case of moving a rule out of prose and into a checker.
- [Unstructured agent-facing text is a liability (@poteto)](../poteto-advice/2026-12-04-poteto-unstructured-text-liability.md): the same "replace prose with a type, lint or test" step.

## Copilot mapping

Treat the 59 as a candidate catalogue, not a backlog to switch on. For Sam's Python backend and TypeScript frontend, sort each item by what can actually fail the PR:

- Syntax or import: ESLint, typescript-eslint, Ruff, import-linter. Examples already in this folder: `any`, `@ts-ignore`, private internals, cross-layer imports, `eval`.
- Types: branded ids, and discriminated unions where a status flag allows impossible combinations.
- Behaviour and policy: tests or a gateway. Authorization, idempotency, pagination, retries, token budgets, recursive-call limits, destructive-tool permissions, and model-call instrumentation.

Add rules one at a time, from a repeated review comment, and write the message so it names the replacement. Put the check in Actions (or the required PR check), not only in a local hook. Keep the existing guards against suppressions: `reportUnusedDisableDirectives`, the `agent-exception` format (reason, expiry, approver), and the hook that blocks agents from editing lint config or rerunning bulk suppressions. On a legacy tree, ratchet with `eslint-suppressions.json` so only new violations fail.

Do not add a Copilot instruction that lists all 59 as prose. That recreates the reminder the post wants to remove. Do not let the coding agent invent custom rules for judgement calls such as "business logic in controllers" without a mechanical proxy a human has agreed. pstack's deterministic checks stay the gate.
