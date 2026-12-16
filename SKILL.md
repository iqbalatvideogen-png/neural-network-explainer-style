---
name: neural-network-explainer-style
description: >-
  Visualises how AI, machine learning, deep learning and computer vision models work: convolution
  kernels sliding over image grids, feature maps, ReLU and pooling, attention matrices, token
  embeddings in 3D, transformer blocks, training and gradient descent, object detection boxes with
  IoU and non-max suppression, and segmentation masks. Provides a visual grammar (tensors as grids and
  slabs, consistent colour for data, weights and gradients), honest-numbers rules, shot recipes per
  concept, a runnable Canvas2D convolution scene and a Three.js 3D attention scene, in 16:9 and 9:16.
  Use when the user asks for "neural network animation", "explain CNNs / transformers / attention
  visually", "computer vision explainer", "YOLO / IoU / NMS animation", "how ChatGPT works video",
  "3Blue1Brown-style deep learning", "AI paper breakdown visuals" or "visualize embeddings".
---

# Neural Network Visualization

Show what a model actually computes, with numbers the viewer can check. Tensors become grids and slabs, operations become motion (a kernel slides, a softmax re-normalises, boxes are suppressed), and every value on screen is computed by the scene code from the same arrays that drive the drawing.

## When to use

- Deep learning and CV education: CNNs, pooling, receptive fields, attention, transformers, ViTs, embeddings, training dynamics, detection (anchors, IoU, NMS), segmentation, diffusion steps at a conceptual level.
- AI paper breakdowns that need one or two exact mechanism animations.
- Channels following the `computer-vision-education-playbook`.

## When not to use

- Pure maths intuition without a model (eigenvectors, derivatives): `3blue1brown-style`.
- Serving infrastructure, GPUs in racks, inference APIs: `bytebytego-system-design-style` or `branch-education-cutaway-style`.
- Charts of benchmark results over time: `visual-capitalist-data-style`.
- Screen-recorded coding tutorials: `claude-code-mastery-playbook`.

## Inputs

Read `brief.md`, `research/ledger.md`, `story/outline.md`, `script/script.md` if present. Otherwise ask once:

1. The concept or paper, and audience level (beginner, practitioner, researcher).
2. Whether real model outputs are needed (then: model name, version, licence of weights and images) or toy examples are fine.
3. Aspects, length, theme (see Variations).
4. Images to use: own photos, licensed datasets (record licence), or synthetic.

## Workflow

1. **Mechanism spec.** Fill `templates/tensor-spec.md`: every tensor shown (name, shape, what one cell means), every operation (input → output shapes), and which numbers are real vs toy. Verify shapes with a small numpy/PyTorch script if available. **Gate:** user approves concepts, shapes and the real-vs-toy decision.
2. **Visual mapping.** Map each tensor to a form (grid, slab stack, point cloud, bar field) and each operation to a motion using `references/concept-recipes.md`. Fix the colour roles. **Gate:** user approves the mapping table.
3. **Representative sample (10–20 s).** Adapt `templates/scene.html` (Canvas convolution) or `templates/three-attention.html` (Three.js attention) to the topic. Render both aspects into `review/samples/`. **Gate:** user approves look and pacing.
4. **Shot list.** One shot per operation in `storyboard/shots.json`; show the slow version (3 steps with arithmetic) before the fast version (all steps).
5. **First full scene, then production.** Build, approve, then the rest. Export `events`. Run the checklist. Hand off to `video-assembly-render`.

## Style bible

### Colour roles (default "Lab Dark")

| Role | Hex | Use |
| --- | --- | --- |
| Background | `#0D1117`, dot grid `#1A212C` | |
| Panel / empty cell | `#151B24` / `#1A212C` | |
| Text | `#E6EDF3`, secondary `#8B98A8` | |
| Input data (pixels, tokens) | greyscale 40–255, tokens `#C9D4E0` | real image colours allowed for photos |
| Positive activation / weight | `#3DD6C6` teal | diverging scale with zero = panel colour |
| Negative activation / weight | `#FF6B6B` coral | |
| Focus / sliding window / current step | `#FFD166` amber | glow 12–16 px |
| Pooling / aggregation | `#B48CFF` violet | |
| Gradients / loss signal | `#FF9F1C` orange | always flows backward (right → left) |
| Predictions / boxes | class colours from `#4CC9F0`, `#F72585`, `#B5E48C`, `#FFD166` | |

- One diverging scale for all signed values in the video. Scale saturation with |v| / max|v| and a 0.7 gamma.
- Colour is never the only cue: add the number in the cell when the cell is ≥ 40 px, or a legend.

### Forms

- 2D tensor: grid of rounded cells (gap 3 px, radius 12 % of cell). Cell ≥ 40 px when numbers are printed, ≥ 20 px otherwise.
- 3D tensor (C × H × W): stack of slabs with 8–12 px offset per channel; or Three.js boxes.
- Sequence of vectors: columns of cells (one column per token), token text above.
- Attention: T × T grid or 3D bar field; rows = query, columns = key; causal mask cells flat and dim.
- Embeddings: points in 3D (Three.js) with a PCA/UMAP note; keep labels for ≤ 12 points.
- Network diagrams: layers as slabs left → right; skip connections as arcs above.

### Motion grammar

- **Slow then fast.** First 2–3 steps of any repeated operation at 1.2–1.8 s each with arithmetic on screen; then accelerate (cubic ease-in) through the rest in 3–5 s.
- **Projection lines** from the receptive field corners to the output cell (35 % amber).
- **Shape changes** (pooling, reshape, flatten) are continuous morphs of the cell grid, 0.8–1.2 s.
- **Softmax**: bars rise from raw logits, then renormalise to sum 1 with a short squash (0.6 s); show the sum.
- **Backprop**: orange pulses travel right → left along the same edges used in the forward pass.
- **Detection**: candidate boxes appear (40–200), scores as box opacity, then NMS removes overlapping lower-score boxes one by one with the IoU value shown on the pair being compared.
- Camera (3D): slow orbit ≤ 20° per shot; lock the camera while numbers are read.

### Type

- Titles 50–64 px 800 weight; captions 28–32 px; numbers in a monospace font (JetBrains Mono / SF Mono / Consolas), 20–34 px.
- Every scene states its toy setup in one small line ("Toy 12×12 image · stride 1, no padding").

### Sound

- Soft ticks per slow step, a rising whoosh for the accelerated scan, a "snap" for nonlinearities, a collapse sound for pooling/NMS removals, a chime for the final prediction. Minimal synth bed, ducked −9 dB.

### Honesty rules

- Toy numbers must be labelled toy. Real model outputs must name the model and version, and record weights/image licences in `review/credits.md`.
- Attention maps are not explanations of reasoning; say "where this head puts weight", not "what the model thinks".
- Show shapes truthfully even when values are toy (a 3×3 kernel over 12×12 with stride 1 and no padding gives 10×10).
- Never present a cherry-picked success as typical; show at least one failure case when discussing accuracy.

## Variations

1. **Lab Dark** (default): navy-black, teal/coral diverging, amber focus.
2. **Paper Figure**: white `#FFFFFF`, ink `#1B1F24`, diverging `#2B8CBE` / `#E34A33`, focus `#FDB863`. For research-paper breakdowns that should look like figures.
3. **Neon Tensor**: `#07070D`, cyan `#00E5FF`, magenta `#FF2E97`, lime focus `#C6FF00`, bloom on active cells. For hype-free but energetic Shorts.
4. **Chalk Grid**: slate `#1E2A2A`, chalk `#F2F0E6`, pastel diverging `#8FD6C8` / `#F28B82`. For classroom tone.
5. **Photo Overlay**: real image full-bleed, darkened 45 %, grids and boxes drawn on top with 2 px white outlines. For CV detection/segmentation on real photos.

## Quality checklist

- [ ] `templates/tensor-spec.md` filled; every shape on screen matches it.
- [ ] Every number on screen is computed by the scene from its arrays (no typed-in results).
- [ ] Toy vs real labelled in every scene; model/version/licences recorded for real outputs.
- [ ] Slow-then-fast pattern used for repeated operations; arithmetic visible for at least one step.
- [ ] Colour roles consistent across scenes; legend present where colour encodes sign.
- [ ] Text inside safe areas; numbers ≥ 20 px; no label overlaps (check `__scene.texts(t)`).
- [ ] Both aspects composed natively; deterministic (seeded PRNG only).

## Common mistakes

- Showing a convolution as glowing lines between neurons instead of the actual sliding sum.
- Random numbers in cells that do not add up.
- Attention heatmaps without saying which layer/head or that weights are toy.
- Animating everything at once; the eye needs one moving operation.
- Ignoring padding/stride so output sizes are wrong.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Grid unreadable in 9:16 | Reduce the toy size (8×8 input, 3×3 kernel) or show a crop with a "…" edge marker. |
| Diverging colours look muddy | Use the panel colour as zero and a 0.6–0.8 gamma; avoid grey midpoints. |
| Three.js bars too tall/clipped | Lower the height scale; fit camera distance to the field diagonal; lock look-at slightly above the base. |
| Transparent bars sort wrongly | Keep dimmed bars opaque with a darker colour, or set `depthWrite: false` only on the dimmed set. |
| Real model output differs between runs | Fix seeds and run once offline; store the tensors as JSON and load them in the scene. |

## Works with

- Receives from: `computer-vision-education-playbook`, `video-explainer`, `deep-topic-research`, `source-verification`, `story-architecture`, `storyboard-shot-planning`.
- Uses: `deterministic-canvas-engine` (render), `manim-animation-engine` (if the maths section is built in Manim), `3blue1brown-style` (maths interludes).
- Hands off to: `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Alternatives: `bytebytego-system-design-style`, `visual-capitalist-data-style`, `whiteboard-sketch-style`.

Files: `templates/scene.html` (convolution → ReLU → pooling), `templates/three-attention.html` (3D attention bars), `templates/tensor-spec.md`, `references/concept-recipes.md`, `examples/yolo-nms-request.md`.
