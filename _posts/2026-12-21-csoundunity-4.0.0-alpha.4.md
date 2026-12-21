---
layout: post
title: "CsoundUnity 4.0.0-alpha.4"
date: 2026-12-21 21:13:45 +0100
categories: site news
---

This release brings `#include` inside `<CsInstruments>`: one library of User Defined Opcodes can now serve a whole project, on every platform, Android and WebGL included.

There is also a new sample collection, Procedural Sound Effects, ten scenes to play with: material impacts, objects breaking apart, elemental auras and energy charges, and Spell Forge, which puts them together and has you throwing spells at targets made of different materials. A new component came out of writing them: MacroControl, one control wired to several Csound channels, each with its own range and offset, so a single knob moves everything that serves the same purpose. Feedback on the samples is especially welcome: whether the sounds convince you, which ones you would reach for in a game, and what is missing from the set.

The API is still being finalised, so comments on that are welcome too: read the [API reference](https://rorywalsh.github.io/CsoundUnity/html/), try the calls you would use, and say what reads wrong or is missing. CsoundUnity 4.0 requires Unity 2022.3 LTS or newer. See the [alpha.4 release notes](https://github.com/rorywalsh/CsoundUnity/releases/tag/v4.0.0-alpha.4) for the full list of changes and upgrade instructions.
