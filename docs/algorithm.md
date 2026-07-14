# Long-screenshot stitching algorithm

This document describes the reference design behind WhiteYun's long-screenshot experiments. It is intentionally implementation-neutral: an Android app, desktop tool, browser worker, or native library can use the same contract.

## 1. Problem model

Input is an ordered sequence of frames `F0 ... Fn`. A frame contains a viewport of a longer document. Adjacent frames overlap, but the scroll distance may vary and the viewport may include static system chrome or dynamic indicators.

For seam `i`, find the overlap `o_i` between `F_(i-1)` and `F_i`. The emitted segment of `F_i` begins after that overlap. A correct result must avoid both duplicated content and missing content.

The algorithm must also represent uncertainty. A low-confidence seam is a valid result of analysis; silently choosing a visually plausible but wrong seam is not.

## 2. Normalize before matching

1. Decode only the frames needed for the current pair when operating in streaming mode.
2. Detect stable top and bottom edges across a small sample of frames.
3. Exclude static status/navigation regions and scrub narrow right-edge indicators when they are clearly chrome.
4. Keep the original frame bounds so the final crop can be explained and reproduced.

Static-edge detection is conservative: a region is removed only when its alignment and contrast remain stable across sampled pairs. Accessibility scroll deltas can be recorded, but they are hints rather than pixel-accurate displacement measurements in nested apps.

## 3. Overlap candidates

Let `R` be the feasible overlap interval after content cropping. Search `R` in three passes:

1. coarse scan to locate promising basins;
2. 4-pixel refinement around the best basins;
3. 1-pixel dense refinement around the strongest candidates.

For candidate `o`, compare the bottom `o` rows of the previous frame with the top `o` rows of the next frame. The fast score combines sampled grayscale/edge/texture differences. Lower is better. Keep up to eight candidates so a later confidence check can see whether the winner is decisive.

## 4. Visual confidence and block consensus

Divide the candidate overlap into blocks (the Android reference uses roughly 64×48 px blocks and a 12 px sample step). For each block, measure whether the local difference is compatible with the candidate. Define:

```text
visual_score(o)   = robust aggregate of sampled pixel/edge differences
consensus(o)      = 100 * matching_blocks / comparable_blocks
seam_score(o)     = alignment and ink cost near the proposed cut
lead              = score(second_best) - score(best)
```

The acceptance gate is deliberately joint: a candidate needs a strong visual score, enough block consensus, an acceptable seam score, and a meaningful lead over competing candidates. Low-texture regions require stronger consensus and may remain unresolved. A near-duplicate frame is detected separately with a sampled grid; the current Android calibration treats about 2% changed samples as the boundary, but this is a tunable parameter.

## 5. Repeated content and trajectory priors

Chat tiles, repeated cards, and sticky headers can produce multiple visually similar overlaps. The reference implementation handles this in two stages:

```text
for each adjacent pair (A, B):
    candidates = dense_overlap_search(A, B)
    best, runner_up = top_two_by_visual_score(candidates)
    expected = median(recent_confirmed_overlaps[-5:])

    if at_least_three_recent_seams_are_stable(expected):
        path_candidate = search(expected - 48 .. expected + 48)
        if path_candidate passes the normal visual gate:
            choose path_candidate
        else:
            keep the global candidate or mark manual review

    if the winner is not decisively better, mark manual review
```

The median suppresses one bad frame and handles small scroll jitter. The path window is a bounded retry, not permission to override visual evidence. A full Top-K/Viterbi path is a natural upgrade for deliberate variable-step scrolling.

## 6. Safe seam selection

Once an overlap is accepted, do not always cut at its midpoint. Search within a guarded interval and minimize:

```text
cut_cost = 4 * row_alignment_cost + previous_row_ink + next_row_ink
          + small_distance_penalty_from_overlap_midpoint
```

This avoids cutting through a dense text row or a viewport bottom edge. OCR/text-line detection is a future upgrade; the current rule is intentionally lightweight and explainable.

## 7. Streaming output contract

The streaming writer should:

- persist input frames or references so a background task can resume;
- decode adjacent pairs instead of holding the full session in memory;
- write rows/chunks into `output.part`;
- verify dimensions and readable PNG structure;
- atomically publish the final output only after verification;
- delete the part file on cancellation or failure.

This contract is independent of PNG. A tiled JPEG, WebP, PDF, or a GPU surface can implement the same segment plan.

## 8. Failure semantics

Return a plan containing, for every seam:

```text
overlap, score, consensus, seam_score,
expected_overlap, no_movement, manual_required, message
```

Consumers can display a review UI, retry with a different search range, or preserve a draft. They should not treat `manual_required=false` as proof of semantic correctness; it means only that the configured checks passed.

## 9. Calibration and reproducibility

Report device resolution, density, frame dimensions, static insets, overlap range, thresholds, candidate count, consensus, seam scores, output dimensions, and a hash of the generated artifact. Do not use personal screenshots in public fixtures. Prefer synthetic documents containing:

- repeated chat/card tiles;
- long text with punctuation and mixed scripts;
- low-texture panels;
- sticky headers and dynamic indicators;
- controlled variable scroll distances.

The numbers in the READMEs are observed Android sessions, not a claim that the same constants work on every platform.

## 10. Open research directions

- compare pixel/edge scoring with phase correlation, optical flow, and local features;
- learn a calibrated confidence model without hiding the reason for rejection;
- use OCR or line segmentation to make seams typography-aware;
- model a whole session with Top-K/Viterbi paths and explicit variable-step transitions;
- accelerate matching with SIMD, GPU, OpenCV, Rust, or WebAssembly;
- build a privacy-safe multilingual benchmark and adversarial periodic-content set.
