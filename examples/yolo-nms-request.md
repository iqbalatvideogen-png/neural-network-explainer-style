# Worked example: "Animate how object detectors pick one box per object (IoU + NMS)"

## Request

> For my computer vision channel: a 6-minute explainer on IoU and non-max suppression, plus a 45 s Short. Use a street photo I took.

## Questions asked

1. Real detector outputs or toy? → Real boxes from a detector run once offline; user will name the model and version in `brief.md`. Store outputs as JSON.
2. Photo licence → user's own photo; recorded in `review/credits.md`.
3. Theme → Photo Overlay.

## Tensor spec (gate 1, excerpt)

| Name | Shape | Meaning | Form | Real/toy |
| --- | --- | --- | --- | --- |
| image | 1080×1920×3 | the photo | full-bleed, darkened 45 % | real |
| candidates | N×6 (x1, y1, x2, y2, score, class) | raw boxes before NMS | outlined boxes, opacity = score | real (stored JSON) |
| kept | M×6 | after NMS | thick boxes with class colour | computed in scene from candidates |

Operations: sort by score → take best → compute IoU with the rest → drop IoU > threshold → repeat. Threshold shown as "0.5 (example setting)". The NMS loop runs in the scene code on the stored candidates, so the kept boxes are reproducible.

## Visual mapping (gate 2)

| Concept | Form | Motion |
| --- | --- | --- |
| Candidate boxes | 1 px outlines, opacity ∝ score | fade in by score rank (0.02 s stagger) |
| IoU | two boxes; intersection hatched amber; union outlined white | number counts up to the computed value |
| Suppression | lower-score box turns coral, shrinks 10 %, fades | 0.35 s each; slow for the first 3, then fast |
| Failure case | two close pedestrians; one suppressed wrongly | hold 2 s; caption "a known NMS failure: crowded scenes" |

## Representative sample (gate 3), 15 s

| t (s) | Shot | Text | SFX |
| --- | --- | --- | --- |
| 0–2 | Photo darkens; 120 candidate boxes flicker in | "Too many boxes" | rising shimmer |
| 2–6 | Best box (amber) vs neighbour: IoU computed | "IoU = 0.71" (computed) | ticks |
| 6–9 | Neighbour suppressed; next comparison | "0.71 > 0.5 → remove" | collapse |
| 9–13 | Fast loop removes the rest | counter "120 → 9" (computed) | accelerating ticks |
| 13–15 | Final boxes with class labels | — | chime |

## Build notes

- Start from `templates/scene.html` structure (Canvas, slow-then-fast schedule) with the photo drawn via `drawImage` after `__scene.ready` resolves the image load.
- Keep the IoU function and the NMS loop in the scene; never type results by hand.
