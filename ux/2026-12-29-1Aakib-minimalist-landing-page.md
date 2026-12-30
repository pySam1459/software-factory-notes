---
title: "Minimalist landing page with dark photographic and light sections (@1Aakib)"
date: 2026-12-29
source: https://x.com/1Aakib/status/2137838467786940456
author: "@1Aakib"
tags: [agent-ux, skills-and-instructions]
status: current
---

# Minimalist landing page with dark photographic and light sections (@1Aakib)

Source: [@1Aakib, 29 Dec 2026, 09:09 Europe/London](https://x.com/1Aakib/status/2137838467786940456), a short post with five images: "it's crazy how minimalism done right makes a startup feel like a $50M brand." @1Aakib's bio offers design and growth work for AI, YC-backed and enterprise startups and invites direct messages for projects. When read on 30 Dec at about 02:32 Europe/London, the post had 154 likes and 193 bookmarks. That is reach, not a result. Sam shared it as "clean website UIs".

## The claim

@1Aakib says that well-done minimalism makes a startup feel like a large, established brand. The post gives no explanation and does not name a tool, site or template. Three seconds later, @1Aakib [replied to their own post](https://x.com/1Aakib/status/2137838478868238615): "For project enquiries, book a call or dm me", with an image saying they were open for work. The post is therefore a portfolio piece and a sales pitch.

## What the images show

The five images show one landing page for "Syntirx", described as an AI productivity platform. The first four are close views; the fifth is an overview of the same page from top to bottom.

![Dark landing page hero over a misty forest, with two buttons, a row of muted logos and three benefits](agent-components/2026-12-29-1Aakib-minimalist-landing-page-hero.jpg)

*A dark hero over a misty forest, with one light primary button and one dark secondary button. Below it are a muted row of logos and three benefits in two aligned columns. Cropped to remove the lower feature cards, which show email addresses.*

![Light section with a four-step checklist beside a code panel, and an integration diagram below](agent-components/2026-12-29-1Aakib-minimalist-landing-page-steps-integrations.jpg)

*A light section pairs a four-step checklist (three complete, one pending) with a code panel. Under it, a diagram on a faint grid connects a central hub to several app icons.*

![Light pricing section with three plans separated by thin lines and one bright green graphic](agent-components/2026-12-29-1Aakib-minimalist-landing-page-pricing.jpg)

*Pricing for Free, Starter and Enterprise plans. Thin lines and spacing separate the groups instead of heavy cards, and a single bright green panel with a dotted globe provides decoration.*

![Closing call to action and dark footer with the Syntirx brand name in large letters](agent-components/2026-12-29-1Aakib-minimalist-landing-page-footer.jpg)

*The closing call to action repeats the forest image and the same two buttons. The footer repeats the forest and ends with a very large brand name. Cropped to remove the testimonial above it, which has faces and a name.*

## Key patterns

- **One strong image, reused.** The same forest photograph opens and closes the page, and it fades into near-black so the text and following sections sit calmly.
- **Clear primary and secondary actions.** Every repeated call to action uses a white filled button for "Book a demo" and a dark button for "Start free trial". On the light sections the main buttons are black.
- **Large changes between sections.** The page moves from dark to light and back to dark. Consistent type, alignment and wide spacing make the sections feel like one design.
- **Space and thin lines instead of nested cards.** Benefits use two columns of text, and pricing uses thin dividers. Large gaps separate sections.
- **Restrained colour.** Most of the page is black, white or grey. Colour appears in a few places: green check marks, the orange background behind the code, the integration diagram and the green pricing panel.
- **Abstract detail.** The light sections use faint dotted or grid backgrounds, and the pricing panel uses a dotted globe.
- **Show progress in a list.** The checklist distinguishes completed steps from a pending one with icons, text colour and a short description under the current step.

## What checks out

- **No primary source found.** The post does not link to a live site, repository or template, and names no design or AI tool. Web searches for the brand and phrases from the images did not find a matching site or template. It is unknown whether this is a shipped site or a concept, and who originally made each asset.
- **Unsupported branding claim.** The "$50M brand" line is hyperbole. The post gives no conversion data or user testing, and I found none.
- **Content inside the design is unverified.** The pricing section quotes a panel of "7M+" participants, and the integration section says the platform is trusted by thousands of businesses. Treat these, the prices, the 0.5 s timer on the code panel and the testimonial as part of the artwork only.
- **Inconsistent copy.** The hero describes an AI productivity platform, while parts of the pricing describe usability testing and user research. One feature preview under the heading about workflows shows email deliverability and clicked links. The code panel is a small machine learning example that does not relate to the text beside it. This suggests some content is placeholder material.
- **Contrast.** Some small grey text and the row of logos are very faint. [WCAG 2.2](https://www.w3.org/TR/WCAG22/#contrast-minimum) requires a contrast ratio of at least 4.5:1 for normal text and 3:1 for large text. I did not measure the colours in these images.
- **Static and desktop only.** The images show desktop layouts and cannot show interactions, mobile behaviour or accessibility.

## Useful replies

- [@heysabyasachi](https://x.com/heysabyasachi/status/2137936053373980675) says minimalism is mostly removing things until only what people pay for is left, and that this is harder than adding things.
- @afnanuii and @AfolabiDewale posted short praise, and @1Aakib thanked both.
- No one asked about or criticised the design. Besides the sales reply and a repost, I found no follow-up from @1Aakib about this page. A [later post](https://x.com/1Aakib/status/2137885630453674185) by the same account, describing another client's project, shows a different website.

## What transfers to the factory UI

This is a marketing page. The factory UI is a working tool for monitoring and reviewing agent runs, so it needs more information on screen and should not hide data behind large empty areas.

- **Transfer:** one clear primary action per area, a consistent pair of primary and secondary buttons, grouping with spacing and thin dividers, a mostly neutral palette with colour reserved for meaning, and a step list that separates done, current and pending work.
- **Transfer mainly to onboarding and empty states:** generous spacing and a single explanatory panel.
- **Do not transfer:** large photographs, faint text, decorative hero sections, vague marketing copy and placeholder data or logos.

## Related notes

- [A UI audit and redesign prompt (@Sujay__Raj)](2026-12-29-Sujay__Raj-ui-redesign-prompt.md): a prompt for consistent spacing and tokens, and for cutting redundant elements.
- [Ten texture styles for the same shape (@volkanakielle)](2026-12-28-volkanakielle-texture-styles.md): named textures, including dotted and dithered styles similar to the pricing graphic.
- [Good design vs AI slop](2026-10-31-good-design-vs-ai-slop.md): rules for avoiding generic agent-generated UI.
- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): a dense working dashboard, a useful contrast to this marketing page.
- [thenowhereway UI sites](../reading-notes/2026-10-31-thenowhereway-ui-sites.md): collections of UI references.

## Copilot mapping

This is a proposed adaptation for Sam's React and TypeScript frontend in the pstack-based GitHub Copilot factory.

1. **Add specific rules to `.github/instructions/ui.instructions.md`.** Say that each screen or panel has at most one filled primary button, secondary actions use the existing outline or subtle button, and groups are separated by the existing spacing and border tokens before any new card is added. Tell Copilot to use colour mainly for status and to pair every status colour with text or an icon.
2. **Create shared components if they do not exist.** Use typed React components such as `Button` with `primary`, `secondary` and `ghost` variants, and `StepList` with `done`, `current`, `pending` and `failed` states, using the factory's existing tokens. The step list fits an agent run timeline or a setup screen. Put keyboard focus styles in the components themselves.
3. **Give Copilot the reference selectively.** When asking Copilot CLI or the Copilot app to design an onboarding screen or empty state, attach the steps or pricing image and name the pattern to reuse. Add that it must keep the existing design system and write copy specific to the factory.
4. **Add a review check to the pstack UI review step or a review skill.** Have the reviewer flag more than one primary action, nested cards, vague copy, and any invented metrics, logos or testimonials. Keep merge approval and other consequential actions visually distinct, as in the existing factory rules.
5. **Verify in GitHub Actions.** Attach Playwright screenshots of the changed screen in light and dark themes and at narrow and wide widths. Run an accessibility check for contrast with axe if the frontend already uses it.
