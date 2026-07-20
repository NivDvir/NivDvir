# Niv Dvir

On-device ML systems engineer — Swift · Apple MLX · vision-language models · full-stack (Python/TypeScript).

I work on the low-level end of running VLMs natively on Apple silicon: model internals, inference correctness, and the tooling that makes on-screen AI actually usable.

## Upstream fixes merged into Apple's MLX Swift stack

Found and fixed a series of correctness bugs in Qwen2.5-VL inference in [`ml-explore/mlx-swift-lm`](https://github.com/ml-explore/mlx-swift-lm) — all merged upstream:

- [#239](https://github.com/ml-explore/mlx-swift-lm/pull/239) — **Fix MROPE, `rope_deltas`, and `invFreq` loading in Qwen2.5-VL** (+322/−34). Multimodal rotary position embeddings were computed incorrectly, silently degrading vision-conditioned generation.
- [#238](https://github.com/ml-explore/mlx-swift-lm/pull/238) — **Fix vision-encoder attention mask being ignored in Qwen2.5-VL.** Window attention masks were built and then never applied.
- [#242](https://github.com/ml-explore/mlx-swift-lm/pull/242) — **Fix Qwen2-VL chat template** to emit vision tokens before text, matching the reference implementation.

Diagnosing these meant tracing generation divergence between the Python reference (`transformers`) and the Swift port down to individual tensor ops — positional-embedding math, mask plumbing, and weight-loading order.

## Building

- **[GroundingKit](https://github.com/NivDvir/screen-overlay-toolkit)** — on-device screen-region grounding for macOS. Point a local VLM at your screen, get back grounded regions with a native overlay. Swift + MLX, no cloud.
  - [`groundingkit-mcp`](https://github.com/NivDvir/groundingkit-mcp) — MCP server exposing a single `ground_region` tool to any MCP-compatible agent
  - [`groundingkit-osaurus`](https://github.com/NivDvir/groundingkit-osaurus) — Osaurus plugin for the same capability
- **Reticle** — an on-screen guidance engine built on GroundingKit (in development).
- **[Synesthesia](https://github.com/NivDvirDev/visualization)** — psychoacoustic audio visualization using cochlear-spiral spectrograms. The [YouTube channel](https://youtube.com/@NivDvir-ND) built on it has passed 1M views.

## Background

Full-stack engineer (Python, TypeScript/React, Java/Spring) — Motorola, SoftYa, Tadiran Telecom. These days focused on the intersection of native Apple development, on-device inference, and computer-use agents.

📫 [LinkedIn](https://www.linkedin.com/in/niv-dvir/) · Israel
