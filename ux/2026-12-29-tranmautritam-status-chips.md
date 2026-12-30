---
title: "Neutral status chips with progress icons and layered shadows (@tranmautritam)"
date: 2026-12-29
source: https://x.com/tranmautritam/status/2137876554999054456
author: "@tranmautritam"
tags: [agent-ux, skills-and-instructions]
status: current
---

# Neutral status chips with progress icons and layered shadows (@tranmautritam)

Source: [@tranmautritam, 29 Dec 2026, 11:41 Europe/London](https://x.com/tranmautritam/status/2137876554999054456), a short post with two images: "Okay, this is how I polish status chips. Steal it." @tranmautritam's bio describes a product designer who sells UI themes. When read on 30 Dec at about 02:57 Europe/London, the post had 189 likes and 205 bookmarks. That is reach, not a result. The post quotes no other post.

## The claim

The author shares a visual recipe for status chips. The first image shows the finished chips and the second shows the design settings. There is no linked code, file or tutorial.

## What the images show

![Five neutral status chips from Todo to Done with progressively filled circular icons](agent-components/2026-12-29-tranmautritam-status-chips-neutral.jpg)

*Five chips for Todo, In Progress, In Review, Testing and Done. Every chip has the same light background, rounded shape and dark text. A circular icon fills further as the task moves along.*

![Design tool panels showing corner radius, fill and four shadow settings](agent-components/2026-12-29-tranmautritam-status-chips-settings.jpg)

*The appearance, fill, corner smoothing and shadow panels for the design.*

| Setting | Value shown |
|---|---|
| Opacity and corners | Opacity 100%; radius 10 on all four corners; corner smoothing 60% (iOS) |
| Fill | `#F9F9F9` at 90% |
| Inner shadow | X 0, Y 1, blur 4, spread 0, white `#FFFFFF` at 25% |
| Drop shadow 1 | X 0, Y 4, blur 10, spread -4, black at 20% |
| Drop shadow 2 | X 0, Y 0, blur 0, spread 1, black at 2% |
| Drop shadow 3 | X 0, Y 1, blur 1.1, spread 0, black at 5% |

## Key patterns

- **Same container for every state.** Only the icon and label change, so a list of chips stays visually quiet.
- **Progress shown by shape.** Todo is an empty circle. In Progress, In Review and Testing fill roughly a quarter, a half and three quarters of the circle. Done has a tick. The filled amount marks the stage in the workflow; nothing says it measures actual completion.
- **Text always accompanies the icon.** Each chip can be read without relying on colour.
- **Depth from several faint layers.** A wide, soft shadow lifts the chip, a smaller shadow sits close to its lower edge, a 1 px spread acts like a very faint outline, and a white inner shadow adds a highlight.
- **Rounded rectangles rather than pills.** The corners are moderately rounded and smoothed.

## What checks out

- **Design tool.** The post does not name the tool. The panels match [Figma's documentation](https://help.figma.com/hc/en-us/articles/360050986854-Adjust-corner-radius-and-smoothing), which describes corner radius in pixels and says the iOS option sets corner smoothing to 60%.
- **Translating to CSS.** [Figma says](https://help.figma.com/hc/en-us/articles/360041488473-Apply-effects-to-layers) drop shadows and inner shadows translate to the CSS `box-shadow` property. [MDN documents](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/box-shadow) the order of offset, blur, spread and colour, and `inset` for inner shadows.
- **Corner smoothing needs extra care.** A plain CSS `border-radius` does not reproduce Figma's smoothing. MDN describes [corner-shape](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-shape), which can create squircle-like corners, but lists it as having limited availability across browsers.
- **Accessibility.** Using a label and an icon as well as colour agrees with [WCAG 2.2 use of colour](https://www.w3.org/TR/WCAG22/#use-of-color), which says colour must not be the only visual means of conveying information.
- **Missing details.** The original post does not show font, padding, icon size, dark mode, hover, focus or disabled states. The chips are shown large and in isolation, so it is unclear how well the quarter and half filled icons can be told apart in a dense table. The raised shadows also make the chips look a little like buttons.
- **No tests or plugs.** The author presents personal design taste and gives no measurements or user tests. The post itself promotes no product, although the author sells UI designs. I did not implement or compare the CSS below against the original.

## Author follow-ups and replies

On 30 Dec at 00:03 Europe/London, @tranmautritam published a [separate post](https://x.com/tranmautritam/status/2138063281503994357) about coloured status badges. It keeps the same five labels and icons but gives each state a tinted background and matching coloured text and icon: grey, amber, orange, blue and green. Its settings show 14 px text, a 6 px gap between icon and text, 8 px padding, and a single inner shadow, so it is flatter than the neutral version.

![Later coloured version of the same five statuses with pale tinted backgrounds](agent-components/2026-12-29-tranmautritam-status-chips-coloured.jpg)

*Coloured status badges from the author's later post.*

The replies under the original post are only short praise from [@proskuaaa](https://x.com/proskuaaa/status/2137890526498349449), [@mykola_kk](https://x.com/mykola_kk/status/2137899109474320659) and [@EduardoRui39746](https://x.com/EduardoRui39746/status/2137988673463615649). @tranmautritam thanked two of them. There is no criticism or discussion of accessibility.

## Related notes

- [Bark shell state grid (@makisuo)](2026-12-14-makisuo-bark-effect-ui-state-grid.md): rendering named UI states side by side to review a component.
- [Agent ops dashboard (@howznguyen)](2026-11-29-howznguyen-agent-ops-dashboard.md): a dense dashboard where consistent run and task statuses matter.
- [Agent Fleet (@flohoeller / AffectUI)](2026-11-02-flohoeller-agent-fleet.md): an agent tree showing status for each agent and sub-agent.
- [A UI audit and redesign prompt (@Sujay__Raj)](2026-12-29-Sujay__Raj-ui-redesign-prompt.md): tokens for variants, elevation, radius and shadows.
- [Ten texture styles for the same shape (@volkanakielle)](2026-12-28-volkanakielle-texture-styles.md): visual treatments that can carry state alongside colour.
- [Fixora dashboard (@nizamdesign)](2026-11-03-nizamdesign-fixora-dashboard.md): dark and light modes sharing tokens.

## Copilot mapping

This is a proposed adaptation for Sam's React and TypeScript frontend in the pstack-based GitHub Copilot factory.

1. **Use one shared `StatusChip` component.** Add it to the existing component library, or extend the current status component. Type its status as a union matching the states returned by the Python backend, and map each state to one label, one inline SVG icon and, optionally, one colour. Add factory states that the design does not cover, such as Failed, Blocked, Cancelled and Awaiting approval, with distinct icons.
2. **Tell Copilot to reuse it.** In `.github/instructions/ui.instructions.md`, say that every agent run, task, check or pull request status must use `StatusChip`, with a visible text label. Hide the decorative SVG from screen readers with `aria-hidden`. Render the chip as a `<span>` unless it is actually interactive.
3. **Store the styling as tokens.** Keep radius and shadow values in CSS custom properties and reuse existing tokens first. A starting translation of the design, which has not been rendered here, is:

```css
.status-chip {
  border-radius: 10px;
  background: rgb(249 249 249 / 90%);
  box-shadow:
    inset 0 1px 4px 0 rgb(255 255 255 / 25%),
    0 1px 1.1px 0 rgb(0 0 0 / 5%),
    0 0 0 1px rgb(0 0 0 / 2%),
    0 4px 10px -4px rgb(0 0 0 / 20%);
}
```

4. **Choose variants deliberately.** Use the neutral version in dense tables, and either the coloured version or a stronger warning treatment for states that need a person, such as Failed or Awaiting approval. Add separate dark theme tokens, because these light fills and black shadows were shown only on a light background.
5. **Announce only important changes.** If a run changes to Failed or needs approval, expose that change through a single live region rather than making every chip announce updates. [WCAG 2.2 status messages](https://www.w3.org/TR/WCAG22/#status-messages) requires such messages to be available to assistive technology without moving focus.
6. **Review and test.** Add a render of every status to the existing UI review step in pstack. In GitHub Actions, run a TypeScript check, unit tests for each status label, and Playwright screenshots in light and dark themes at the normal table size.
