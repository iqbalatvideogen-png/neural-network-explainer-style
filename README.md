# Neural Network & AI Architecture Visualization

> 3D matrices, attention, convolutions, embeddings and model architecture animation for AI/ML/CV.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.2.0.

Visualises how AI, machine learning, deep learning and computer vision models work: convolution kernels sliding over image grids, feature maps, ReLU and pooling, attention matrices, token embeddings in 3D, transformer blocks, training and gradient descent, object detection boxes with IoU and non-max suppression, and segmentation masks. Provides a visual grammar (tensors as grids and slabs, consistent colour for data, weights and gradients), honest-numbers rules, shot recipes per concept, a runnable Canvas2D convolution scene and a Three.js 3D attention scene, in 16:9 and 9:16. Use when the user asks for "neural network animation", "explain CNNs / transformers / attention visually", "computer vision explainer", "YOLO / IoU / NMS animation", "how ChatGPT works video", "3Blue1Brown-style deep learning", "AI paper breakdown visuals" or "visualize embeddings".

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/neural-network-explainer-style.git ~/.claude/skills/neural-network-explainer-style
```

Project-only install: clone into `<your-project>/.claude/skills/neural-network-explainer-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `neural-network-explainer-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the neural-network-explainer-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  yolo-nms-request.md
references/
  concept-recipes.md
templates/
  scene.html
  tensor-spec.md
  three-attention.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of 3Blue1Brown LLM series. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
