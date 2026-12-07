---
title: "Typestate turns illegal transitions into type errors (@comfortablesoil)"
date: 2026-12-06
source: https://x.com/comfortablesoil/status/2129626290923925868
author: "@comfortablesoil"
tags: [verification, guardrails]
status: current
---

# Typestate turns illegal transitions into type errors (@comfortablesoil)

Source: [@comfortablesoil, 6 Dec 2026, 17:17 Europe/London](https://x.com/comfortablesoil/status/2129626290923925868). A short post, no image, no video, and no author follow-up or replies in the conversation when checked on 7 Dec 2026 (around 00:40 Europe/London). It had on the order of 12 likes and 20 bookmarks. That is a small amount of reach, not a measured cleanup.

## The claim

The whole post is two short sentences: deslopping a Rust codebase is "extremely easy"; just tell your agent to use ast-grep to find duplicates and move state machines to the typestate pattern.

"Extremely easy" is hype. There is no repo, no before-and-after, and no count of what the agent changed. The typestate half is the part worth keeping, and it already matches advice in this repo: put a rule in types so the checker, not a paragraph of prose, rejects the illegal path.

## What typestate is

Typestate means the current state of an object is part of its type. Methods that are legal in one state simply do not exist on the other. A transition consumes the old value and returns a value whose type is the next state. The [Embedded Rust Book](https://doc.rust-lang.org/embedded-book/static-guarantees/typestate-programming.html) describes this as encoding "information about the current state of an object into the type of that object," and shows a builder that can only become the finished type through a consuming constructor. A [later chapter](https://doc.rust-lang.org/embedded-book/static-guarantees/design-contracts.html) uses zero-sized marker types as generic parameters so, for example, you can set an output bit only on a pin whose type says it is an enabled output. [Google's Comprehensive Rust course](https://google.github.io/comprehensive-rust/bare-metal/microcontrollers/type-state.html) uses the same idea for GPIO pins: once a pin is moved into an input or output type, the old value is gone, and calling an input method on an output pin is a compile error.

Rust is unusually good at this because of move semantics. The compiler will not let you keep using the previous state after a transition. That is why typestate shows up so often in Rust hardware APIs and session-style libraries. Those two Rust references are the right primary sources for what the post is pointing at.

## How far it carries to Sam's stack

TypeScript and Python can encode the same idea, but they will not police reuse of the old binding.

In TypeScript, the closest tools are already in [TypeScript strictness](typescript-strictness.md): discriminated unions for data that must not combine (loading and failed at once), and branded or phantom types so two ids cannot be swapped. For a protocol, give each state its own type, or a generic wrapper with a marker, and type the methods so `send` only accepts an open connection. `tsc` will reject `send(closed)`. What it will not do, after you close an open connection and bind the result, is make the original variable unusable. The old name is still typed as open. The same gap exists in Python with `Generic` state parameters, `Literal` discriminators, frozen Pydantic models and `@overload` on Pyright or mypy: a method can be typed only on `Connection[Open]` and can produce a `Connection[Closed]`, but the previous object is still around unless the code drops it. That is why typestate in Sam's stack is a strong naming and API convention plus a type-check, not the same guarantee as Rust.

Use typestate for real protocols (a session, a checkout, a connection, a job that may only be cancelled in some states). Use discriminated unions for data shape. Do not invent a typestate API for every boolean. Keep the escape hatches banned, or an agent will "fix" a type error with a cast and the rule is gone.

## What checks out

[ast-grep](https://ast-grep.github.io/) is a real structural search, lint and rewrite tool. You write a syntax pattern (or a YAML rule) and it finds or rewrites matching AST nodes, in Rust, TypeScript, Python and other languages. It is not, by itself, a duplicate detector. Telling an agent to "use ast-grep to find duplicates" still leaves the agent to invent the patterns, or to use a different clone-finding tool. ast-grep is useful in CI as a lint for leftover flag soup or a forbidden call shape, once a human has approved the rule.

The typestate recommendation is sound as a direction, and it is the same move as step 2 of [@poteto's unstructured-text audit](../poteto-advice/2026-12-04-poteto-unstructured-text-liability.md): if a rule is mechanically enforceable, put it in a type or a lint, then delete the prose. "Do not send on a closed connection" belongs in the type of `send`, not in AGENTS.md. The agent then gets a type error in the editor or in CI, which is faster and more reliable than a forgotten instruction. It also fits [Find state machines, check their rules, then show the flows (@poteto)](../poteto-advice/2026-11-08-poteto-formal-verification-statecharts.md): typestate is the cheap, compile-time end of that work, not a substitute for a model-checked statechart on a payment or session race.

## Related notes

- [Unstructured agent-facing text is a liability (@poteto)](../poteto-advice/2026-12-04-poteto-unstructured-text-liability.md): the "move rules into types" step that typestate is a concrete case of.
- [TypeScript strictness](typescript-strictness.md) and [Python](python.md): discriminated unions, branded ids and "illegal states unrepresentable," which typestate extends from data shape to allowed operations.
- [Principles](principles.md): turn a rule into a check whose error names the fix.
- [Find state machines, check their rules, then show the flows (@poteto)](../poteto-advice/2026-11-08-poteto-formal-verification-statecharts.md): typestate catches illegal calls at type-check time; it does not explore concurrent or delayed events.

## Copilot mapping

Do not tell the coding agent that deslopping the factory is "extremely easy," and do not ask it to typestate-rewrite the whole Python backend or TypeScript frontend in one pass. Pick one real protocol (auth or session lifecycle, a job that can be cancelled only in some states, a connection-like wrapper) and encode the states as types. Gate the change on the existing Pyright strict and `tsc --noEmit` checks. Add tests for the transitions, because the type checker will not stop a caller from holding on to the old object.

A short instruction or skill is enough: when you find a state machine expressed as boolean flags, a status string plus comments, or prose that says "do not call X before Y," encode the states in types so the illegal call fails the type check, then delete the comment. That is the same prune-and-enforce step as the unstructured-text prompt. Leave `@typescript-eslint/no-explicit-any` and Ruff's ban on blanket type ignores in place, or the agent will bypass the new types.

ast-grep can sit in Actions as an extra lint once you have a concrete pattern to ban. Do not add it only so an agent can go looking for "duplicates." pstack's type-system discipline already says to make illegal states unrepresentable; typestate is that rule applied to sequences, not only to structs. For races and delayed events, keep the heavier statechart or test path. A neater type is not a substitute for a red test or a human on merge.
