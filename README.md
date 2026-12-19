<h1 align="center">✦ termforge-rattle</h1>

<p align="center"><em>A pure-Rattle terminal 3D engine demo inspired by <a href="https://github.com/KakiGit/termforge">Termforge</a>.</em></p>

<p align="center">
  <img src="assets/preview.png" alt="termforge-rattle terminal output: a faceted crown crystal rendered with a software z-buffer as coloured half-block cells." width="1000">
</p>

A single-file, dependency-free Rattle program that spins a low-poly crown crystal in the terminal. It is a compact demonstration of the ideas Termforge brings to terminal games — one pixel framebuffer, software 3D rasterization, HD terminal cells, and a fixed-timestep loop — written in [Rattle](https://github.com/anthropics/rattle)'s Rust dialect.

> **Rattle is a research preview from Anthropic.** This is an independent community demo, not affiliated with or endorsed by Anthropic. Rattle currently targets x86-64 Linux only.

## ▶ Run it

Rattle has no official binary releases yet. The demos were built, proved in Rust-dialect safety mode, and tested with the prebuilt community toolchain [rattleup](https://github.com/mikamika06/rattleup) pinned to upstream commit `3237c1496`:

```sh
# Install the prebuilt compiler/runtime (unofficial, x86-64 Linux)
curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh
export PATH="$HOME/.rattle/bin:$PATH"

# Run the demo (~4 seconds, 30 fps, needs a 100 × 24 terminal)
rattle-run --release .

# Check the Rattle safety verdict first, then run
rattle-run --proved --release .
```

You can also build Rattle from source with the [official instructions](https://github.com/anthropics/rattle/tree/main/rattle#building-from-source) and use its `rattle` compiler/Bazel rules. `src/main.rt` is the entire demo.

## ✨ What the demo shows

- **Software 3D rasterizer** — an elongated octahedron crystal with eight flat-shaded triangular faces, a perspective camera, a per-pixel depth buffer, and per-face diffuse lighting.
- **Half-block terminal pixels** — a 100 × 44 pixel framebuffer is packed into 100 × 22 terminal cells using `▀`, with foreground/background colours chosen per cell.
- **256-colour ANSI output** — true-colour lighting is quantized to the xterm 6×6×6 colour cube and emitted as compact SGR sequences with style run caching per scanline.
- **Terminal presentation** — alternate screen, hidden cursor, cursor-addressed frame updates, no flicker, and clean terminal restoration on exit.
- **Fixed-timestep loop** — 120 frames at 30 fps with a drifting camera/tilt, twinkling procedural stars, orbiting glints, and a passing glint sweep.
- **Rattle safety verdict** — `rattle-run --proved --release .` compiles the program and returns an executable only after Rattle's safety check passes. No hand-written functional contracts are used in this demo; the verdict proves memory safety, not the picture on screen.

At 100 × 44 pixels the rendered animation is roughly 1.3 MB of ANSI output over 4 seconds — small enough for SSH and tmux, and it runs the same in any 256-colour terminal.

## 🧩 How it relates to Termforge

[Termforge](https://github.com/KakiGit/termforge) is the real Rust engine behind [Termagotchi](https://github.com/KakiGit/Termagotchi) and [Termpire](https://github.com/KakiGit/Termpire): it owns the terminal, input thread, event-integrated game loop, GPU/CPU renderer, HD quadrant/half-block display and Kitty graphics presentation.

This repository is a **from-scratch Rattle sketch of the same ideas**, not a binding or a port:

- Rattle's single-file toolchain has no `crossterm`, EGL/GLES, Kitty graphics, termios raw-mode keyboard input or external crate graph, so this demo uses portable ANSI output and a software z-buffer.
- The full Termforge feature set remains in the Rust engine above; this repo exists to explore what a terminal 3D engine looks like when written in Rattle.

## 🗂 Project layout

```text
src/main.rt        the complete Rattle engine demo
assets/preview.png captured from the running terminal output
MODULE.bazel       optional Bazel module (edit the Rattle checkout path)
BUILD.bazel        optional rattle_binary target
```

## 📜 License

Demo code: MIT. Rattle itself is Copyright 2026 Anthropic PBC and licensed under Apache-2.0.
