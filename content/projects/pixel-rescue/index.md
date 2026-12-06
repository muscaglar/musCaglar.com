---
title: "Pixel Rescue: finding and exercising dark pixels on an OLED TV"
date: 2026-12-06
summary: "A webOS Homebrew app for LG OLED TVs that tells cropped edges apart from dark pixels, maps defects and flashes them at the TV's native 4K, with nothing but the TV."
kind: software
tags: [JavaScript, webOS, Video encoding]
status: ongoing
links:
  - name: Code on GitHub
    url: https://github.com/muscaglar/webos-pixel-rescue
  - name: Latest release
    url: https://github.com/muscaglar/webos-pixel-rescue/releases/latest
figure: figure.svg
figure_caption: "The panel, and a few of its pixels at the right edge enlarged. The outermost column, in red, is what the edge frame lights and the edge mode flashes."
---

Dark pixels appeared along the edges of my LG CX, so I wrote an app to look at them properly and try what software can try. It runs on the TV alone, through the webOS Homebrew Channel, with no laptop or phone.

The first question is whether the pixels are dark at all. Screen Shift moves the picture a few pixels to spare the panel, and Just Scan or overscan crops it, so the outer rows can be hidden without anything being wrong. The app reads those settings, offers to change them, and shows a frame of white lines one physical pixel wide at the very edge of the panel. On my TV it was Screen Shift that hid the right edge.

For what is left, there are test patterns in each colour to show which subpixel is affected, a crosshair to mark each defect with its panel coordinates, and a log of how each one changes from session to session. The fix modes flash marked spots, the edges or the whole screen, in several patterns and speeds, and can put the TV in standby at the end so that LG's own short compensation runs.

The app's page is drawn at 1920 by 1080 and stretched to the 3840 by 2160 panel, so it cannot reach a single pixel. The app therefore carries its own small H.264 encoder in JavaScript. It writes a video of the pattern on the TV and plays it on the 4K video plane, where brightness is exact to the physical pixel and colour exact to each block of two by two. A test decodes its output with ffmpeg and checks it pixel by pixel. On a rooted TV it also reads the panel's compensation counters and hours of use; the calls that write to the compensation system are blocked.

Software cannot bring back a subpixel that has truly failed. What it can do is show what is really wrong, and give weak or stuck pixels a fair chance. It installs from the Homebrew Channel by adding `https://raw.githubusercontent.com/muscaglar/webos-pixel-rescue/main/repo/apps.json` as a repository. It was written with Claude Code and tested on my own TV.
