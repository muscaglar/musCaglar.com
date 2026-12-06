---
title: "haso-mcp, a policy server in front of Home Assistant"
date: 2026-09-23
summary: "A server that stands between voice assistants and a house: each client gets its own key, and the server decides what that key may do."
kind: software
tags: [Python, Model Context Protocol, Home Assistant, Security]
status: ongoing
links:
  - name: Code on GitHub
    url: https://github.com/muscaglar/haso-mcp
  - name: Security model
    url: https://github.com/muscaglar/haso-mcp/blob/main/docs/SECURITY-MODEL.md
featured: true
figure: figure.svg
figure_caption: "The three tiers. What is small and easy to undo needs the key alone, what is wider needs a witness at a button, and what lies outside the wall is never done."
---

A voice assistant in a room, or a diagnostic tool on a laptop, never talks to the house itself. It talks to haso-mcp, a Model Context Protocol server, with a key of its own that can be taken away. Only the server holds the credential for the house. [voice-node](../voice-node/) is the voice assistant written to speak to it.

The server assumes a client can be wrong or hostile: a language model that has read a poisoned web page, or a stolen node. So nothing a client says about itself counts. It works out which things a request would touch, and decides on those.

{{< drawing file="architecture.svg" caption="The path of a request. It passes a gate, is resolved to the things it would touch, and is put to the policy. The decision is written down first. Only then does anything run, and only a fixed list of services can." wide=true >}}

## Three tiers

What is near, small and easy to undo needs the key alone: the lights in the client's own room, the volume, a set-point inside limits I chose. Anything wider needs a witness: a press of a button that the server sees for itself, through Home Assistant. Nothing a client sends can stand in for it. And some things are never done, for anyone: locks, alarms, doors, cameras.

## Dry runs, undo and the audit log

A dry run decides a request in full and then stops, so you can replay yesterday's conversations against a new model and compare what each would have done, without anything moving. "No, undo that" puts back what the last action changed, within five minutes.

Every decision is written to an audit log before anything runs. If the log can't be written, nothing runs.

## Try it without a house

The server comes with a made-up house, Elm Cottage, held in memory. One command starts the real server in front of it and walks through the rules in a few seconds:

```sh
uv run haso-mcp-demo tour
```

The kitchen speaker turns on its own lights. It asks to open the blind in the lounge and is told to wait for a button, which the tour then presses. It asks for the front door lock and is refused. A conversation that has read a web page is refused too. The lounge speaker asks for a kitchen light it can't reach, and gets the same answer, word for word, as for a light that doesn't exist. `uv run haso-mcp-demo serve` keeps the house running for an assistant of your own.

## The security model

A one-page [security model](https://github.com/muscaglar/haso-mcp/blob/main/docs/SECURITY-MODEL.md) sets out who the server defends against, and what it doesn't protect. A copied key can do only what its own room allows, and can't learn what lies beyond it. A conversation that has read outside text can't act.

## Local, by design

The server listens only on the machine it runs on. There is no remote access, no cloud relay and no companion app, and none is planned: to control a house through it you have to be in the room.

## Where it stands

An alpha, in daily use. It runs on a Raspberry Pi 5 beside [voice-node](../voice-node/), which talks to it in spoken turns. Its tests run the whole server in memory against the made-up house, and a second harness runs it against the real voice assistant in one process, with deliberate breakages that must be caught.

Some of it has only been tried in those tests. Nobody has pressed a real confirm button yet, and nobody outside the project has reviewed the code for security. The README lists what is still to be proven.
