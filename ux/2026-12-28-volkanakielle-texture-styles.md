---
title: "Ten texture styles for the same shape, each with a mood, a use and a tone ramp (@volkanakielle)"
date: 2026-12-28
source: https://x.com/volkanakielle/status/2137616067833012285
author: "@volkanakielle"
tags: [agent-ux]
status: current
---

# Ten texture styles for the same shape, each with a mood, a use and a tone ramp (@volkanakielle)

Source: [@volkanakielle, 28 Dec 2026, 18:26 Europe/London](https://x.com/volkanakielle/status/2137616067833012285): "texture really does most of the emotional work in design." The post has ten images and no video, link or quoted post. @volkanakielle's bio describes a software designer at @rueyasupply. When I read it on 28 Dec at about 21:05 Europe/London it had 272 likes, 229 bookmarks and 4 replies. That is reach, not a result.

Sam's comment: "nice ui examples". This is a visual style reference rather than an agent UI or dashboard, but it fits the `ux/` collection as a catalogue of surface treatments.

## What the images show

The ten images are narrow vertical strips, 191 by 1197 pixels each. Placed side by side in post order they form one poster, 1910 by 1197, split into ten columns. Each column is one texture style applied to the same sphere, with the same layout:

- **Header.** A number such as "01/10", a small tag (FILL, STROKE, 3D, DOT, NOISE, CELL, 1-BIT, GLYPH, LINE, TONE), the style name, and a line naming the technique and its ink colour, for example "Fill, ink #2D55D2".
- **Sphere.** The style drawn on a sphere with a soft shadow, which shows how it handles light and volume.
- **Three rows of notes.** "Feels" (the mood), "Use for" (suggested uses) and "Made with" (how the texture is built).
- **Tone ramp.** A "LIGHT + HEAVY" strip of five bands labelled 10%, 30%, 50%, 70% and 90%, showing how the texture gets denser as the tone gets darker.

![The full poster of ten texture styles, from Flat to Cel shade](agent-components/2026-12-28-volkanakielle-texture-styles-overview.jpg)

*All ten strips joined in post order, scaled to 1600 px wide. The labels are small at this size; the two halves below are at full size.*

| # | Style | Tag | Feels | Use for | Made with |
|---|---|---|---|---|---|
| 01 | Flat | FILL | Calm, modern | UI, icons, brands | Solid fills |
| 02 | Line art | STROKE | Light, precise | Icons, diagrams | Strokes only |
| 03 | Wireframe | 3D | Technical | Tech, product | Mesh lines |
| 04 | Halftone | DOT | Retro print, comic | Posters, merch | Dots by tone |
| 05 | Grain | NOISE | Warm, filmic | Hero visuals | Noise over tone |
| 06 | Pixel | CELL | Playful, 8-bit | Games, avatars | Big square cells |
| 07 | Dither | 1-BIT | Retro computer | Covers, retro UI | Error diffusion |
| 08 | ASCII | GLYPH | Nerdy, raw | Dev, terminals | Characters by tone |
| 09 | Contour | LINE | Map, data | Tech, outdoors | Equal-tone lines |
| 10 | Cel shade | TONE | Bold, cartoon | Illustration, 3D | 3 flat tones |

![Left half of the poster: Flat, Line art, Wireframe, Halftone and Grain](agent-components/2026-12-28-volkanakielle-texture-styles-flat-to-grain.jpg)

*Columns 01 to 05 at full size. Flat uses solid fills that darken down the ramp. Line art draws horizontal strokes that get closer together. Wireframe draws a grid that gets finer. Halftone uses dots that grow. Grain adds noise over a warming tone.*

![Right half of the poster: Pixel, Dither, ASCII, Contour and Cel shade](agent-components/2026-12-28-volkanakielle-texture-styles-pixel-to-cel-shade.jpg)

*Columns 06 to 10 at full size. Pixel uses flat bands of big square cells. Dither uses scattered black and white pixels. ASCII uses denser characters. Contour uses vertical lines that bunch up. Cel shade uses three flat tones, so its ramp has hard steps.*

## Why it is useful for UI work

- **One variable at a time.** The shape, layout, labels and tone steps stay the same, and only the texture changes. That makes it easy to compare moods side by side, and it is a good format for asking an agent to show style options.
- **Named styles with a mood and a use.** Each style comes with words for how it feels and where it fits. That gives a shared vocabulary, so a brief can say "wireframe, technical" or "grain, warm" instead of "make it nicer".
- **Tone ramps as a scale.** Each ramp shows five steps from light to heavy. A ramp like this could show a quantity, such as load, usage or coverage, through density rather than colour alone, which also helps when colour is hard to tell apart. The poster does not suggest this; it is my reading.
- **Texture as a second signal.** Texture can mark a state or a category alongside colour, for example hatched for pending or dotted for estimated. Again, this is an idea from the poster, not something it shows.

## What checks out, and caveats

- **It is a design study, not a product.** There is no site, repo, code or tool linked, and no claim to verify beyond what is drawn. The "Feels" and "Use for" rows are the author's taste, not rules.
- **Not an agent UI.** None of the images shows an interface, a component or an agent. Treat it as a style reference for surfaces, illustrations and empty states.
- **Legibility.** Several textures, such as dither, ASCII and dense line art, would make small text or fine detail hard to read if used behind content. Keep them to backgrounds, illustrations and large areas.
- **Low resolution source.** Each strip is only 191 px wide, but the joined poster is readable at full size.

## Useful replies

Read on 28 Dec 2026.

- [@designbyakram](https://x.com/designbyakram/status/2137629444416442635): "same circle, five moods. halftone's the one for me". A neat summary of the post: the same shape, different moods.
- [@GTROCKET](https://x.com/GTROCKET/status/2137654243029086231): "I love these break downs so much."
- [@CatcherRye73](https://x.com/CatcherRye73/status/2137654406891856136): "This set's going straight into the reference folder."
- [@SimplySaylee](https://x.com/SimplySaylee/status/2137642835839266833): "Texture is so underrated!"

There are no follow-ups from the author and no criticism in the replies.

## Related notes

- [Good design vs AI slop](2026-10-31-good-design-vs-ai-slop.md): rules for agent-generated UI, where a named style vocabulary helps steer agents away from generic output.
- [Bark shell state grid (@makisuo)](2026-12-14-makisuo-bark-effect-ui-state-grid.md): another grid of variants laid out side by side for review.
- [Fixora dashboard (@nizamdesign)](2026-11-03-nizamdesign-fixora-dashboard.md): dark and light modes sharing tokens, a related question of consistent visual treatment.
- [thenowhereway UI sites](../reading-notes/2026-10-31-thenowhereway-ui-sites.md): UI catalogues and component libraries.

## Copilot mapping

This is a style reference for Sam's React and TypeScript frontend, built with pstack, a Python backend, GitHub Actions and the Copilot CLI and app. It is not a product claim.

1. **Give Copilot a named style list.** If a surface needs texture, such as an empty state, a hero panel or a chart background, name the style in the prompt ("wireframe", "halftone", "contour") and say the mood and use, rather than asking for something "nice".
2. **Ask for a comparison sheet.** Ask Copilot in the CLI or app to render the same component in three or four named styles side by side, like this poster, and pick one. Save the sheet with the PR as a record of the choice.
3. **Build textures in code.** Most of these can be done with CSS gradients, SVG patterns or a small canvas, so they stay sharp and themeable. Keep the ink colours as design tokens.
4. **Use density for data carefully.** If a texture ramp shows a value, add a legend and the number, and never rely on texture alone.
5. **Check legibility.** Keep textures away from small text, and check contrast in light and dark themes, for example with a screenshot review in Actions.
