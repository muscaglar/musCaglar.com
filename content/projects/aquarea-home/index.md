---
title: "Home Assistant integration for a cloud-only air conditioner"
date: 2026-09-21
summary: "The air conditioner can only be reached through the cloud service behind its maker's app, so the integration has to go through it too."
kind: software
tags: [Python, Home Assistant]
status: ongoing
links:
  - name: Code on GitHub
    url: https://github.com/muscaglar/ha-aquarea-home
figure: figure.svg
figure_caption: "The path of one command from Home Assistant to the air conditioner. There is no local interface, so everything goes by way of the cloud service."
---

This custom integration provides a climate entity with power, mode, fan speed, swing and target temperature, and sensors for room temperature and Wi-Fi signal. It polls the state every 30 seconds, and again about two seconds after a command. The interval is fixed on purpose, to keep the load on somebody else's service small.

Its tests run without Home Assistant installed. The integration is unofficial, and may break without notice if the service changes.
