---
title: "A candidate returned an employment offer converted to Lean (@tobi)"
date: 2026-12-10
source: https://x.com/tobi/status/2130828621879406691
author: "@tobi"
tags: [formal-verification]
status: current
---

# A candidate returned an employment offer converted to Lean (@tobi)

Source: [@tobi, 10 Dec 2026, 00:55 Europe/London](https://x.com/tobi/status/2130828621879406691). Two sentences, no image, no video, no link, and no author follow-up in the conversation. By about 01:28 Europe/London on 10 Dec 2026 the post had on the order of 280 likes, 17 replies and 5 quotes. That is reach, not a published proof.

## The claim

"A candidate sent back our employment offer converted to Lean and flagged all the invariants today. 2026 really is a totally different game."

That is the whole post. It does not say what the invariants were, whether any were broken, whether the Lean file compiled, or whether the candidate was hired. "Flagged all the invariants" can mean the candidate listed the conditions that must hold, or that a checker found problems. The post does not distinguish those.

## What checks out

Lean is a proof assistant. Encoding a contract as Lean definitions and stating invariants as theorems is a real use of it, in the same family as the software case in [Lean 4 derived C for the $12 server](../formal-verification/2026-10-30-lean-twelve-dollar-server.md). Nothing in this post lets you check that this candidate did that. No repository, gist or screenshot of the offer is attached.

The "totally different game" line is hype. One anecdote about one offer is not evidence that formalising contracts is now normal, or that it finds defects a careful reader would miss.

A reply image from [@ivanciraj](https://x.com/ivanciraj/status/2130831150973177990) is a joke "trade offer" meme: "i receive: an employment offer" versus "you receive: offer.lean". It adds no facts.

[@apr](https://x.com/apr/status/2130832830489895329) replied that they built a TCK for their project and that "the first class I verified", described as battle-tested in production for decades, "failed 26 invariants", including a date function that breaks in Samoa. The attached image is page 3 of a "Theorem register" dated 9 December 2026, listing named statements about numeric packing and calendar days. It does not show 26 failures, and it is not the candidate's Lean offer. Treat the 26 as self-reported, and as unrelated evidence.

## Useful replies

- [@Chipmiller10](https://x.com/Chipmiller10/status/2130834302170734979): "Did the Lean version catch anything your team missed, or just confirm the offer was consistent?" That is the question the post leaves open. No answer from @tobi is in the conversation.
- [@HomayounAsghari](https://x.com/HomayounAsghari/status/2130829119524868466): "flagged every invariant and the equity proof still ends in SORRY". A joke, but it names a real Lean gap: `sorry` marks a hole, so a file can list invariants without proving them.
- [@pranav_rajj](https://x.com/pranav_rajj/status/2130836253662990461): "This has to be a joke. Waste of tokens". Pushback on treating the stunt as useful work.
- [@thesam](https://x.com/thesam/status/2130834650692002282): the hiring signal is stating what must never be false; "a spec you can check beats one you skim." Agreement, not evidence.
- [@ShavaizTariq](https://x.com/ShavaizTariq/status/2130834712717664473) wants to see what was flagged. Same gap.
- Several replies ask whether the candidate was hired or got a better offer. Unanswered.

Ignore @grok explanations and routing, and jokes about lawyers and the cap table.

## Related notes

- [Lean 4 derived C for the $12 server](../formal-verification/2026-10-30-lean-twelve-dollar-server.md): a Lean spec whose theorems are checked on the build, which is the standard this anecdote does not meet.
- [Find state machines, check their rules, then show the flows (@poteto)](../poteto-advice/2026-11-08-poteto-formal-verification-statecharts.md): formal checks help when the rules are written down and replayed against the code.

## Copilot mapping

Do not treat this as a reason to formalise HR documents in Sam's GitHub Copilot factory. The useful transfer is smaller: if a rule must always hold (a permission, a money invariant, a state transition), write it as a check the build can fail, and do not accept a list of "invariants" that nobody ran.

If an agent proposes a Lean or spec file, require the checker output. A file that ends in `sorry`, or a screenshot of a theorem register, is not a passed proof. Keep the legal and employment meaning with a human; a formal model only checks the model you wrote.

This is a proposed reading of an anecdote, not a product claim about Copilot or Lean.
