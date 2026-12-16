# Concept recipes: AI / ML / CV mechanisms as motion

Each recipe: tensors and shapes, the motion, timings, and the honest caption. Compute all values in code.

## Convolution (2D)
- Input H×W, kernel k×k, stride s, padding p → output ⌊(H + 2p − k)/s⌋ + 1.
- Motion: amber window slides; projection lines to the output cell; first 3 positions with "(right col) − (left col) = v" style arithmetic; then accelerate.
- Pick teaching positions where the output is interesting (an edge, a flat region giving 0), not the empty corner.
- Multi-channel: show input as RGB slabs; kernel as a k×k×C cube; sum across channels with a short collapse animation.

## Receptive field
- Stack 3 conv layers; pick one output cell; back-project its window through each layer; the input-region square grows (3 → 5 → 7 for 3×3 stride 1).

## Activation functions
- ReLU: negative cells fade to zero colour (0.8 s), graph of max(0, x) in a corner.
- Sigmoid/tanh: values squash toward bounds; show the curve with the moving value as a dot.

## Pooling
- 2×2 max: violet window per block; the max cell lifts and moves into the smaller grid; others fade. Average pooling: cells blend into one colour.

## Fully connected / MLP
- Flatten: grid unrolls into a column (cells keep colours). Dense layer: one output neuron at a time draws weighted lines (width ∝ |w|, colour sign).

## Embeddings
- Tokens → lookup rows in an embedding table (highlight row), row flies out as a vector column.
- 3D space: Three.js points; similar words cluster; arrows show vector offsets. Caption: "projected to 3D with PCA; distances approximate".

## Self-attention (one head)
- Q, K, V as three columns per token. Score matrix Q·Kᵀ/√d fills cell by cell for one row (slow), then all rows.
- Causal mask: upper triangle cells drop to flat dim tiles.
- Softmax per row: bars renormalise; row sum "= 1.00" appears.
- Weighted sum: V columns scale by weights and merge into the output column.
- Template: `templates/three-attention.html` (bar field, focus row sweep).

## Transformer block
- Slab diagram: input → LayerNorm → Multi-head attention → add (skip arc) → LayerNorm → MLP → add. Tokens travel as a strip of columns. Repeat the block × N with a counter; do not animate all N.

## Training and gradient descent
- Loss landscape as a 3D surface or 2D contour; a ball steps downhill with step size ∝ learning rate; show overshoot with a too-large rate.
- Backprop: orange pulses right → left; weights update with a small flash.

## Object detection
- Grid over the image (e.g. 13×13 for a YOLO-style head as a concept); each cell proposes boxes with confidence (opacity).
- IoU: two boxes, intersection hatched, union outlined; IoU = area(∩)/area(∪) computed live.
- NMS: sort by score; take the best; remove boxes with IoU > threshold (0.5 is a common example value; label as example); repeat.
- Show one failure (two adjacent objects merged by NMS) when discussing limits.

## Segmentation
- Semantic: per-pixel class colour overlay at 45 % opacity, boundaries 2 px white.
- Instance: same class, different hues per instance; mask grows from the box.
- Encoder–decoder: down-sampling slabs shrink, up-sampling slabs grow, skip arcs connect matching sizes.

## Vision Transformer (ViT)
- Image cut into 16×16 patches (grid lines draw), patches fly into a row of tokens, + position embedding (small coloured strip), [CLS] token in amber.

## Diffusion (concept)
- Forward: image + noise in 5 steps (seeded noise). Reverse: noise → image with a "denoiser" block between steps. Caption: "conceptual; real samplers use many steps".

## Pacing
- 1 concept ≈ 20–45 s in long-form; ≈ 8–15 s in Shorts (only the slow step and the result).
