---
title: "Rubix"
slug: "rubix"
date: 2026-11-23T12:00:00-05:00
draft: false
weight: 7
description: "Rubix is an arcade-style Rubik's cube solver, 3D orbit controls, and persistent best times."
summary: "Rotate cube slices directly in 3D perspective, orbit the camera 360°, and solve all six faces to set a browser best time."

playable: true
aspect_ratio: "16/9"

cover:
  image: "/images/games/rubix/cover.webp"
  alt: "Rubix scrambled 3D cube in perspective view"
  caption: "Rubix — arcade cube solver"

screenshots:
  - image: "/images/games/rubix/screenshot-1.webp"
    alt: "Rubix 3D cube captured mid-rotation as the top slice twists"
    caption: "Top slice caught mid-rotation during an active solve"
  - image: "/images/games/rubix/screenshot-2.webp"
    alt: "Rubix view sliders moved to 226 degrees vertical and 248 degrees horizontal"
    caption: "Vertical and horizontal view sliders rotating the 3D camera"
  - image: "/images/games/rubix/screenshot-3.webp"
    alt: "Rubix title screen featuring the 3D cube and Arcadic Cube Solver subtitle"
    caption: "Title screen with slice rotation and camera orbit tips"

genres: ["Puzzle"]
tags: ["rubiks-cube", "3d", "spatial", "speedcubing", "time-trial"]
developer: ""
engine: "HTML5"
version: "v0.2.1"
repo_url: "https://github.com/lytecade/rubix"
operating_system: "Web Browser"
application_category: "Game"

controls:
  - "**Tap / click** anywhere on the title screen to start."
  - "**Drag any cubie face** up, down, left, or right to rotate that row or column slice."
  - "**Drag empty background** or use the **vertical / horizontal view sliders** to orbit the cube."
  - "Use **RESET VIEW** to return to the default 35° angle, **SHUFFLE** for a new scramble, or **QUIT** to exit to the menu."
---

## About this game

Rubix is a Rubik's cube solver built completely from scratch in pure HTML5 Canvas and vanilla JavaScript with zero external libraries or assets.

Each run starts with a freshly scrambled cube at an angular 35° perspective. Drag directly on any cubie face to turn rows or columns, freely orbit the camera around the cube, and race the timer from your first move—your best times and move records persist in your browser.

## Color Palette

This game strictly uses the **Resurrect 64** palette (64 colors) from [Lospec](https://lospec.com/palette-list/resurrect-64):

`#2e222f`, `#3e3546`, `#625565`, `#966c6c`, `#ab947a`, `#694f62`, `#7f708a`, `#9babb2`, `#c7dcd0`, `#ffffff`, `#6e2727`, `#b33831`, `#ea4f36`, `#f57d4a`, `#ae2334`, `#e83b3b`, `#fb6b1d`, `#f79617`, `#f9c22b`, `#7a3045`, `#9e4539`, `#cd683d`, `#e6904e`, `#fbb954`, `#4c3e24`, `#676633`, `#a2a947`, `#d5e04b`, `#fbff86`, `#165a4c`, `#239063`, `#1ebc73`, `#91db69`, `#cddf6c`, `#313638`, `#374e4a`, `#547e64`, `#92a984`, `#b2ba90`, `#0b5e65`, `#0b8a8f`, `#0eaf9b`, `#30e1b9`, `#8ff8e2`, `#323353`, `#484a77`, `#4d65b4`, `#4d9be6`, `#8fd3ff`, `#45293f`, `#6b3e75`, `#905ea9`, `#a884f3`, `#eaaded`, `#753c54`, `#a24b6f`, `#cf657f`, `#ed8099`, `#831c5d`, `#c32454`, `#f04f78`, `#f68181`, `#fca790`, `#fdcbb0`
