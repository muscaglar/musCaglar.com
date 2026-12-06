---
title: "voice-node, a voice assistant built to be read"
date: 2026-09-23
summary: "A small Python voice assistant I can read end to end. It hears, thinks and speaks; everything else comes from servers it is pointed at, through one guarded door."
kind: software
tags: [Python, Voice, Model Context Protocol]
status: ongoing
links:
  - name: Code on GitHub
    url: https://github.com/muscaglar/voice-node
featured: true
figure: figure.svg
figure_caption: "Hear, think, speak. Whatever the node does beyond talking leaves through one door."
---

I wanted a voice assistant I could read end to end and trust in my own house. What I found was either a cloud product I couldn't see into, or a pile of scripts in which the model decided everything. voice-node is my attempt at something in between: a small Python program that hears, thinks and speaks, and does nothing else by itself.

Everything it can do comes from connectors: Model Context Protocol servers I point it at, plus a handful of tools of its own (timers, volume, a web search, a memory). Point it at a server that runs a house and it runs a house. The source names no room, device or brand, and a test fails if one creeps in. At home it talks to [haso-mcp](../haso-mcp/), which decides what may be done to the house.

{{< drawing file="architecture.svg" caption="The path of a turn, from the microphone to the loudspeaker. A sentence the servers know is answered on the fast path, before any model is asked. Every call to a tool, whoever proposes it, leaves through the one door." wide=true >}}

## One pure function in the middle

Every part (the wake gate, endpointing, playback, the engine) reports what happened as an event. One pure reducer takes the state and an event, and returns the new state and a list of effects, which a runner then carries out. No part calls another. That is what makes everything else possible: the same node runs in a test, in a terminal and on a speaker, and a simulator on virtual time plays a ten-second conversation in a few milliseconds, the same way every time.

I test the reducer by mutation. Each of its 139 rules can be taken out mechanically, and for every one a test has to go red. Seventy golden cases, scripted conversations against fake servers, run the whole node on every push.

## The model doesn't decide what's safe

Every tool call passes through one executor. Whether a tool reads, acts, or reads text that other people wrote comes from my configuration, never from the server's description of itself. Once a conversation has read outside text, a web page say, it is tainted: it can no longer reach a tool that acts, a wake word can't continue it, and the taint only goes when the history does. The check happens at dispatch, before the request leaves the node.

## A turn, quickly

The usual path is speech to text, a chat model with tools, and text to speech, each with its own provider. At home all three are Gemini Flash-Lite models, at about half a second a call. Speech to text starts a quarter of a second into the silence after you stop, while the node is still deciding whether you've finished; if you carry on, that transcript is thrown away. A fast path catches sentences the servers already know, such as "lights off", and answers them before any model is asked. There is also a live engine, in which one model hears the request and speaks the answer itself, but the fast path still goes first.

## The prompt is built, not written

The system prompt used to be one template. It is now a set of named sections, Jinja2 in a sandbox, in a fixed order: the persona, my own sections, the rules, what it remembers about whoever is speaking (more on that below), what is unavailable right now, and the time. A section can say when it applies. The part about scenes and moods only appears when the house is connected, and the part about searching only when the web search is switched on. If a section fails to render, it is dropped and the rest still go. Every prompt carries a short sha256 fingerprint in the trace of its turn, so when a reply is odd I can see exactly which words the model had.

## Teaching it its own name

A custom wake word model usually starts out trained on synthetic speech, and ours sits in a room with a television. The first one woke for the telly far too often. So the node builds the training loop around the model, rather than the model itself.

With capture on, it keeps about two and a half seconds of sound around every wake and every near miss, on the Pi only. Then the labels mostly arrive on their own:

- "I wasn't talking to you", said straight after a false wake, ends the conversation and marks that clip a false accept: the hard negative a trainer wants most.
- A programme labels itself. Speech still running twelve seconds after a wake is a television, not somebody asking. Every real request I measured was over in about seven, and the telly's false wakes ran thirteen to twenty-two. No turn runs, and the clip goes into the negatives.
- A wake that nothing followed goes in too, as a false wake at a quarter of the weight, because about half of those turned out to be the word said before a pause.
- A False wake button on a Home Assistant dashboard catches the rest, and recent wakes can be ticked by ear.

`voice-node wake export` writes the set out as 16 kHz WAV folders for the usual trainers, which run on a laptop, not the Pi, and `wake eval` compares a candidate with the current model before I switch. The first model trained on our own clips woke for 39% of held-out television false wakes. The one before it woke for 92%.

## Who's talking

A speaker-embedding model (sherpa-onnx) turns each turn's voice into a vector and compares it with the profiles it holds. From 0.6 similarity up it names the person; from 0.4 it's a guess; below that, nobody it knows.

Building the profiles is the same loop as the wake word. There is an enrolment command, but you don't need it. The node keeps the embedding of each recent turn (never the audio), and the dashboard shows the last twenty with its guess. Tap a name and that turn's vector joins the person's profile; tap Other for a visitor or the telly. A household can start from labels alone. Label one wrongly, label it again, and it moves cleanly from one profile to the other. So far every guess it has made has been right.

A voice is a hint, not a key. A recording could fool it, so who is speaking changes how it answers and never what it may do.

## What it remembers

With memory on, the chat model has a `remember` tool. When someone says something lasting ("call me this", "keep answers short", "I don't take sugar"), it keeps one short sentence about them, quietly. "Forget that" drops it, and a correction replaces the old line. Only a voice it is sure of gets anything kept or read back. An uncertain or unknown voice, and guest mode, get nothing. Each person's memory is one small text file that the dashboard shows and one command edits, and the running node picks up changes on the next turn.

Where those lines go in the prompt turned out to matter. At first they came after the persona, and the persona won: a nickname someone had asked for was ignored. They now sit straight after the core rules: a wish shapes how it answers, but can't talk it out of a rule. Conversations also change hands. Early on, a nickname meant for one of us turned up in a reply to the other, and the prompt now tells the model, in so many words, to carry nothing across.

## Reading the traces

Most of the recent work came from reading what it actually did. Each turn leaves a trace, and I go through them. One example: asked for a device's IP address, it said it couldn't find anything, and a moment later gave the answer. The house server had turned down the first lookup with a sentence of its own, which the node played at once, while the model went on to try a better query. Now a lookup that finds nothing goes back to the model unheard; only a refused action is spoken straight away.

Silences were the other complaint. A web search can take a few seconds, so after one second a soft cue plays, again every four, until the answer is ready.

Saying "that was wrong" keeps the turn. `voice-node feedback export` turns it into a test case, and `voice-node replay` runs past conversations against another model as dry runs, so I can compare what each would have done without anything moving.

## Where it stands

An alpha, in daily use. It runs on a Raspberry Pi 5 with a XMOS XVF3800 microphone array, beside haso-mcp, in a room with a television. Because of the television you can't talk over it, and it only listens for a follow-up after it has asked a question.

Some of it is proven only by living with it. Telling our voices apart and the wake word work at home, but the tests in the repository run them against stand-ins, not real voices. The README says which parts are still to be proven.
