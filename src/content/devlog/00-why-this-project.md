---
title: "Why I'm Building This"
date: 2026-06-01
summary: "The pitch, the disclaimer, and why Tauri + Rust felt like the right (terrifying) place to start."
tags: ["intro", "planning"]
---

I've sunk more hours into EVE Online than I'd like to admit, and for a long time I've wanted to
understand *how* something like it actually works under the hood — not just play it, build a
small piece of one.

A few things up front:

- This is **not** a competitor to EVE Online, and it never will be. It's a solo learning project.
- I'm not affiliated with CCP Games in any way.
- I have basically no prior experience with Rust. I've written games before, but always in
  garbage-collected languages. This is my first real attempt at systems programming.

## Why Tauri

I wanted a native-feeling client without committing to a full Electron-sized binary, and Tauri's
pitch — a Rust backend with a web-based frontend — meant I could lean on web tech for UI while
forcing myself to write the actual simulation logic in Rust. No escape hatches.

## What's next

The plan for the first few devlog entries is to cover:

1. Getting a bare Tauri shell running and talking to a Rust backend.
2. Modeling the first pass at a solar system / entity data structure.
3. Whatever the borrow checker breaks me on along the way.

Expect this devlog to be as much about mistakes as milestones.
