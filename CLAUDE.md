# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`bingo-image` — a single-page tool that generates a 4×4 bingo card image from user-entered numbers and downloads it as a PNG.

## Stack
- Vanilla HTML/CSS/JS
- HTML5 Canvas API for image rendering
- No build process, no dependencies

## Structure
- `index.html` — the entire app (markup, styles, and script in one file)

## Conventions
- Client-side only; open `index.html` directly in a browser
- Canvas renders an 880×880 px image with 40 px padding and a 4×4 grid
- Numbers are drawn in blue (`#4A90D9`), grid lines in dark gray (`#333333`)
- Download triggered via a programmatic `<a>` click (`bingo.png`)