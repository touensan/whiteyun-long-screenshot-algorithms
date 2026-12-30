# WhiteYun Long Screenshot: Stitching Algorithm Notes

This is a standalone research and collaboration repository, separate from the Android app. It describes how to turn a sequence of scrolling screenshots into one trustworthy long image, with replaceable modules and reproducible measurements.

The solution is continuously maintained and has been iterated through extensive Android long-screenshot practice. It works in most ordinary continuous-scroll cases, while animated, periodic, or low-texture content remains explicitly reviewable when confidence is insufficient.

The Android implementation lives in [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot). This repository focuses on the solution: overlap search, repeated-content disambiguation, safe seams, streaming output, and failure handling.

Other languages: [中文](README.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

## Design in one sentence

**Visual evidence is primary; scroll events are only a prior; when evidence is ambiguous, fail closed instead of guessing.**

The pipeline detects stable system edges, searches overlap candidates at coarse and dense resolutions, scores visual agreement and block consensus, uses a short trajectory prior to resolve repeated tiles, selects a viewport-safe seam, and writes the result through a verified temporary file.

See [`docs/algorithm.md`](docs/algorithm.md) for formulas, pseudocode, calibration notes, and open research questions.

Algorithm evolution is recorded in [`CHANGELOG.md`](CHANGELOG.md). These entries describe solution and experiment changes, not Android app release numbers.

## Current engineering observations

- Candidate pool: up to 8 visual candidates.
- Stable path prior: median of the most recent 3–5 accepted seams.
- Bounded path retry: about ±48 px around the expected overlap.
- Strong block consensus target: about 95%; accepted Android sessions measured roughly 96–98%.
- Near-duplicate grid-change threshold: about 2%.
- Stress samples: 80 frames produced approximately 1440×103301; 32 frames produced approximately 1440×25502.

These are Android engineering measurements, not universal benchmarks. Device scale, content density, dynamic chrome, and image encoding require recalibration.

## Contribution ideas

Phase correlation, optical flow, feature matching, Top-K/Viterbi paths, OCR-aware seams, confidence calibration, synthetic periodic-content datasets, OpenCV/Rust/WebAssembly/GPU ports, and translations are all welcome. Please use synthetic or redacted frames; never upload private chats or notifications.

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening an issue or pull request.

Feedback · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="WeChat QR code">

</details>
