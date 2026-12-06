---
title: "Burro, a way to choose where to live in a city"
date: 2026-09-25
summary: "A tool that ranks a city's neighbourhoods against stated preferences and the places to reach, and shows the sources behind its numbers."
kind: software
tags: [Python, TypeScript, Swift, Open data]
status: ongoing
links:
  - name: Code on GitHub
    url: https://github.com/muscaglar/burro
featured: true
figure: figure.svg
figure_caption: "A plan of a made-up city of twenty-four areas, with journeys drawn from two places to reach to one area. The area outlined in red is the one ranked first for that search."
---

Burro is for deciding where in a city to rent, buy or stay, before looking at properties. It shows the ranking on a map, how each neighbourhood does on what was asked, and the source and date of the figures.

The ranking is arithmetic over published data, so the same question should give the same answer. Rules, or a language model where one is switched on, turn a sentence into structured preferences. The model is not used to rank places or to describe them from memory. Data sources are registered with their licence before they are fetched, and gaps are left as gaps.

I built it with coding assistants, which wrote most of the code. The engine, data pipeline, API and website are built, and were first deployed on a made-up city of 24 areas. A first build on a real city exists as a preview. Real journey times and checked neighbourhood names are still to do, and I haven't yet run the iPhone app.
