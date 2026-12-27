---
title: "Agents making 3D data maps: a nice idea, with the numbers left off (@dakdevs)"
date: 2026-12-27
source: https://x.com/dakdevs/status/2137295494305206621
author: ["@dakdevs", "@zxckjp"]
tags: [agent-ux, vendor-pitch]
status: current
---

# Agents making 3D data maps: a nice idea, with the numbers left off (@dakdevs)

Source: [@dakdevs, 27 Dec 2026, 21:12 Europe/London](https://x.com/dakdevs/status/2137295494305206621): "This is how I'm doing all my visualizations now wowowowow". It quotes [@zxckjp, 26 Dec 2026, 22:11 Europe/London](https://x.com/zxckjp/status/2136948140297330742): "Opus 5.6 has revolutionized data presentation", with a 21-second video. @dakdevs's post has no media of its own. When I read it on 27 Dec at about 23:10 Europe/London, @dakdevs's post had 13 likes and 6 bookmarks and no replies, and the quoted post had 607 likes, 315 bookmarks, 26 replies and 6 quotes.

Sam's angle: this is an interesting idea about how agents can make rich visualisations using techniques that used to be too expensive or impractical for most platforms, such as 3D modelling. This note follows that angle and does not treat it as something to adopt.

The video description below comes from a video-model analysis. I checked the three stills and the end card by eye.

## The idea

The video-model analysis describes nine 3D maps of the United States, each built from small cubes, in this order: Population, Wildfires, Rainfall, Hurricanes, Corn, Tornadoes, Earthquakes, Wind turbines and Night lights. Between maps, the cubes fly up and swirl into a shape linked to the next topic, such as a flame, a raindrop, a hurricane symbol, an ear of corn or a tornado funnel, before settling into the new map. Height and colour change together: taller stacks seem to mean higher values, and the colour shifts with height. The analysis says it looks like a rendered motion-graphics animation rather than a screen recording, and there is no voiceover.

This is the interesting part. A 3D, animated map like this used to need a specialist, a 3D tool and a lot of time, so most teams stuck to flat charts. If an agent can produce one from a dataset in minutes, richer ways of showing data become cheap enough to try.

![3D map of the US built from small cubes, titled Population, with taller coloured stacks along the coasts and in the east](2026-12-27-dakdevs-3d-data-maps-population.jpg)

*The Population map at about 0:01. Taller, warmer stacks sit on the coasts and across the eastern US.*

![3D map of the US built from small cubes, titled Rainfall, shaded from green to blue and purple](2026-12-27-dakdevs-3d-data-maps-rainfall.jpg)

*The Rainfall map at about 0:05. The wetter east and Pacific Northwest stand out in blue and purple.*

![3D map of the US built from small cubes, titled Corn, with yellow and orange stacks across the Midwest](2026-12-27-dakdevs-3d-data-maps-corn.jpg)

*The Corn map at about 0:09. The Midwest is picked out in yellow and orange.*

## What checks out, and what is missing

**Opus 5.6 is real.** Anthropic's [changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) says Claude Opus 5.6 and Sonnet 5.6 were generally available on 21 Dec 2026, and describes Opus 5.6 as better at understanding charts, diagrams and 3D designs. Anthropic's [Opus page](https://www.anthropic.com/claude/opus) calls it its strongest Opus model for 3D development and animated explainers. So the model named in the post exists, but nothing in the video shows which model or tool made it.

**No legends, units or numbers.** The analysis found that none of the maps has a legend, units, a scale, numbers or a data source. The only text on each map is its title. You can see where values are higher or lower, but not by how much, or for which period.

**The method is not shared.** Neither post gives a prompt, code, data source or tool. @ilyapantsyr asked @zxckjp for the prompt, and I saw no answer. @dakdevs says this is how they do "all my visualizations now", but shows none of their own.

**A vendor angle.** The video ends on a logo captioned "Physical world data API". @zxckjp's bio says "Scaling @westkitedotcom", and West Kite sells a real estate and geospatial data API. The exact caption is @zxckjp's own wording: asked what West Kite is, they [replied](https://x.com/zxckjp/status/2136827481420095522) "A physical world data API", and the [West Kite site](https://westkite.com/) headline is "Data for the Physical World". The site's catalogue lists datasets that match several of the maps, including population, wildfire, tornadoes, hurricanes, earthquakes, crops and night lights. An earlier @zxckjp post says "Opus 5.6 visualises the US with our data". So the video also works as a showcase for West Kite's data. That does not make the visualisations less interesting, but it is worth knowing.

**Hype.** "Revolutionized data presentation" is enthusiasm. The video is a polished demo, not evidence that the figures are accurate.

## Useful replies

All replies are on the quoted @zxckjp post. Read on 27 Dec 2026.

- **Keep the numbers honest.** [@ai_daily_digest](https://x.com/ai_daily_digest/status/2137233686185857317): the impressive part is not prettier slides but "whether the model preserves numerical relationships while changing representation. A chart that looks better but subtly changes scale or units is worse than a plain table. Verification still needs to stay in the loop."
- **Can it be regenerated?** [@FrontierNotify](https://x.com/FrontierNotify/status/2137212411870580751) suggests changing one number in the source CSV and checking whether the chart and every label regenerate without disturbing the layout, which would decide whether it works for a weekly report.
- **Height or colour?** [@designbyakram](https://x.com/designbyakram/status/2137179519849275531) asks: "is the height showing the same number as the colour, or a second one?" Without a legend, the video does not say.
- **Map projection.** [@cartonaut](https://x.com/cartonaut/status/2137085356440965468) asks why it uses "such a shitty map projection", and [@Tunnelsnakefool](https://x.com/Tunnelsnakefool/status/2137116314078707935) asks "Wtf is the grid tho".
- **Say what to compare.** [@Rachel_hkz](https://x.com/Rachel_hkz/status/2137191010778402888), in Japanese, says that before choosing bars or lines, they give the model one sentence on what the reader should compare.
- The rest is praise.

## Related notes

- [thenowhereway UI sites](2026-10-31-thenowhereway-ui-sites.md): a collection of UI references.
- [UI hill climb with a model council (@kaelig, after @theo)](2026-11-05-kaelig-ui-hill-climb-council.md): grading visual output with screenshots.
- [Cheap code, precious trust](2026-10-26-cheap-code-precious-trust.md): generating output is easy, trusting it is the hard part.

## Copilot mapping

This is an idea to keep in mind for Sam's GitHub Copilot factory, with a Python backend, a React and TypeScript frontend, pstack and GitHub Actions, using the Copilot CLI and app. It is not a recommendation to adopt anything.

1. **Try it for a one-off.** When a report or dashboard would benefit from a richer view, ask Copilot in the CLI or app to build a 3D or animated visualisation from real data already in the repo, for example with a WebGL library in the React frontend or a Python plotting library that exports HTML.
2. **Keep legends and units.** Ask for a legend, units, a scale, the time period and the data source on every visual, and say whether height and colour show the same value or two different ones.
3. **Check the figures.** Have Copilot, or a small script, compare the rendered values with the source data, and try @FrontierNotify's test: change one source value and check that only the matching part of the visual changes.
4. **Keep a plain fallback.** Pair any 3D view with a simple table or 2D chart, so readers can check the numbers.
5. **Optional, not required.** Nothing here needs to change the factory. It is a reminder that agents can now make visuals that used to be too costly to bother with.
