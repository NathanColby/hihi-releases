# hihi — Releases

Signed, notarized macOS builds of **hihi**, a native app for local AI voice generation.

## Install

Grab the latest `.pkg` from the [Releases](https://github.com/NathanColby/hihi-releases/releases/latest) page and run it — it installs **hihi** into your Applications folder. No warnings: the app is signed with a Developer ID certificate and notarized by Apple.

## Requirements

- An **Apple Silicon Mac** (M1 or later) — the voice engines run on Apple's MLX / Metal.
- On first launch, hihi sets itself up — it builds its local voice engine and downloads a starter voice model (several GB). This **one-time** setup takes about **10–15 minutes**; give it a network connection and let it run (you'll see a setup screen until it's ready).

## Updates

hihi checks this repo for a newer version on launch and downloads any update in the background. When it's ready you'll get a *Restart and Install* prompt. You can also check manually via **hihi → Check for Updates…**.

## About

hihi generates speech locally and privately — your audio never leaves the machine. Built for post-production voice work. Source code lives in a separate private repository.
