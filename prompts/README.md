# Prompts

Reusable prompts worth stealing for the Copilot factory. Each note records the verbatim prompt, what it is for, its caveats, and a Copilot mapping that says how to turn it into a `.github/instructions` file, a skill, or a custom agent.

Each file is named `YYYY-MM-DD-handle-slug.md`, using the date of the post. New notes should follow the [note template](../templates/note.md), with the original prompt in a `text` code block.

## Index

Newest first.

- [A prompt to hunt for large performance wins with measured fixes (@theo)](2026-12-24-theo-performance-win-hunt.md): tells agents to measure startup, rendering, network, database, memory and background work, then build separate fixes and rank them by size of win and risk; the prompt motivates agents with an invented claim and has no stopping rule.

## Prompt notes elsewhere

These notes stay in their original folders.

- [A UI audit and redesign prompt: consistency, tokens, usability and editing (@Sujay__Raj)](../ux/2026-12-29-Sujay__Raj-ui-redesign-prompt.md): a full prompt for auditing and redesigning a UI.
- [Unstructured agent-facing text is a liability (@poteto)](../poteto-advice/2026-12-04-poteto-unstructured-text-liability.md): includes a prompt to replace agent instructions with code, types, lints and tests, and to check the rest with evals.
- [Your prompts should feel a little delusional (@poteto)](../poteto-advice/2026-11-28-poteto-delusional-prompts.md): four short, ambitious example prompts, such as making something 100x faster.
- [OpenClaw's CI cut, turned into a 46-technique agent playbook (@yonasbe)](../reading-notes/2026-11-24-yonasbe-openclaw-ci-playbook.md#the-attached-prompt): a prompt for applying a CI playbook to another repository, with safeguards.
- [A prompt to get CI under two minutes (@pontusab)](../reading-notes/2026-11-15-pontusab-ci-under-2-minutes.md): a full prompt for speeding up CI without weakening its checks.
- [CI audit prompt (@Voxyz_ai)](../reading-notes/2026-10-31-owengretzinger-ci-20x.md#appendix-voxyz_ai-ci-audit-prompt-merged-18-nov-2026): an appendix on a prompt that audits CI and reports before changing anything.
- [Prompts worth stealing (@poteto)](../poteto-advice/compilation/tips-from-posts.md#prompts-worth-stealing): a short collection, including aligning on goals, catching up across agents and making a codebase agent friendly.
