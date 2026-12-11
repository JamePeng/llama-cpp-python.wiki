# llama-cpp-python Wiki

<img width="800" height="400" alt="logo" src="https://github.com/user-attachments/assets/8a6822b4-a2ab-433a-842d-1d67bd7b99a8" />

Welcome to the `llama-cpp-python` wiki :)

This wiki provides source-aligned documentation for the public APIs, core
classes, feature workflows, examples, and maintainer tooling in
`llama-cpp-python`. The latest code in `llama_cpp/` and the corresponding
vendored `llama.cpp` APIs remain the source of truth.

---

## Quick Navigation

### Getting Started

| Page | Description |
|---|---|
| [Installation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md) | Build and source-installation guide covering Python setup, CMake options, native backends, hardware acceleration, rebuilds, and verification. |
| [Runtime Troubleshooting](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/troubleshooting.md) | Cache misses, stale snapshots, cancellation, media failures, and embedding state changes. |

### Core API

| Page | Description |
|---|---|
| [Llama](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md) | GGUF loading and [model inspection](core/Llama.md#model-inspection), generation, [SystemOne decisions](core/Llama.md#create_decision), embeddings, sampling, caching and lifecycle management. |

### Modules

| Page | Description |
|---|---|
| [Llama Cache](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCache.md) | Cache interfaces and implementations for reusing model state across repeated prompts. |
| [Llama Embedding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaEmbedding.md) | Text and multimodal embedding APIs, projector configuration, output formats, and batching behavior. |
| [Llama Batch](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaBatch.md) | Internal batch builders, per-entry inputs, range submission, output indices, and resource ownership. |
| [Llama Grammar](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaGrammar.md) | Grammar definitions, built-in rules, custom roots, lazy triggers, Schema intersections, depth limits, and sampler ownership. |
| [Llama Speculative Decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md) | Stateful MTP, DFlash, DFlash2, DSpark, and n-gram engines; configuration, lifecycle, rollback, statistics, and benchmarks. |
| [Logger](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/Logger.md) | Python and native logging configuration, callbacks, levels, filtering, and output routing. |
| [llama.cpp ctypes Bindings](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCppBindings.md) | Source-oriented reference for the low-level llama.cpp and ggml ctypes bindings. |
| [Llama Multimodal](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md) | Media preprocessing, generic handlers, image/audio/video chat, Gemma4 MTP, [multimodal decisions](modules/LlamaMultimodal.md#multimodal-decisions), placeholders and custom decoders. |
| [MTMD ctypes Bindings](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/MTMDCppBindings.md) | Native setup, decoding options, media metadata, resource ownership and ABI requirements. |

### Feature Guides

| Page | Description |
|---|---|
| [Caching and State Reuse](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/caching.md) | Live prefixes, full snapshots, partial checkpoints, ownership, and cache misses. |
| [Embeddings and Reranking](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/embeddings-rerank.md) | Sentence and text/image/audio embeddings, token-level vectors, normalization, streaming batches, similarity output, and cross-encoder reranking. |
| [Grammar and Constrained Generation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/grammar.md) | GBNF and JSON Schema usage, numeric intersections, depth limits, reusable definitions, lazy sampling, and conversion limitations. |
| [RPC Model Offloading](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/rpc.md) | Build and start an RPC backend, select remote and local devices, handle registration failures, and use multimodal models. |

### Examples

| Page | Description |
|---|---|
| [Qwen3.5 Image Chat](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/vision/vision-qwen.md) | Matching model/projector setup, image requests, n-gram speculation, and prefill recovery. |
| [Inkling 2 Mini Image Chat](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/vision/vision-inkling2.md) | Run image chat with speculation off, DFlash2, or DSpark. Compare end-to-end latency and output throughput on the same requests. |
| [Stateful Speculative Decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/speculative-decoding.md) | Choose a draft source, run a DSpark sidecar, compare host/device feature transfer, and understand state reuse. |
| [DFlash2 Speculative Decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/dflash2-speculative-decoding.md) | Configure a DFlash2 sidecar, validate selector execution, compare ordinary and speculative output, and tune draft length. |
| [MTMD Speech Synthesis](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/audio/audio-tts.md) | Generate speech with Qwen3-TTS Base or Pocket TTS; configure reference audio and FA, and explore CLI and Streamlit examples. |

### Development

| Page | Description |
|---|---|
| [Git Commit Generation Agent](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/development/git-commit-generation-agent.md) | Maintainer workflow for producing clear, structured, and source-aware Git commit messages. |

### Wiki Maintenance

| Page | Description |
|---|---|
| [Wiki Schema](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/SCHEMA.md) | Documentation structure, page templates, source requirements, and maintenance rules. |
| [Contributing to the Wiki](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/contributing-to-wiki.md) | Contribution workflow for creating and updating documentation. |

---

## Recommended Reading Order

For general model loading and generation:

1. [Installation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md)
2. [Llama](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md)
3. [Llama Cache](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCache.md)
4. [Llama Grammar](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaGrammar.md)
5. [Logger](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/Logger.md)

For embeddings and reranking:

1. [Llama Embedding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaEmbedding.md)
2. [Embeddings and Reranking](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/embeddings-rerank.md)

For image, audio and video inputs:

1. [Llama Multimodal](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md)
2. [Qwen3.5 Image Chat](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/vision/vision-qwen.md)
3. [Inkling 2 Mini Image Chat](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/vision/vision-inkling2.md)
4. [MTMD ctypes Bindings](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/MTMDCppBindings.md) for native integrations

For grammar-constrained generation:

1. [Grammar and Constrained Generation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/grammar.md)
2. [Llama Grammar](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaGrammar.md)
3. [Llama](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md)

For speculative decoding:

1. [Stateful Speculative Decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/speculative-decoding.md)
2. [Llama](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md)
3. [Llama Speculative Decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md)
4. [DFlash2 Speculative Decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/dflash2-speculative-decoding.md)

For RPC model offloading:

1. [Installation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md#rpc-build-option)
2. [RPC Model Offloading](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/rpc.md)
3. [Llama](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md)

For text-to-speech:

1. [MTMD Speech Synthesis](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/audio/audio-tts.md) — Qwen3-TTS Base and Pocket TTS, reference audio, Flash Attention, output formats, and current cloning limitations.
2. [CLI TTS Example](https://github.com/JamePeng/llama-cpp-python/blob/main/examples/high_level_api/mtmd_tts.py) — single requests, multilingual scenarios, and batch synthesis.
3. [Streamlit TTS Playground](https://github.com/JamePeng/llama-cpp-python/blob/main/examples/streamlit_tts/README.md) — reference upload/recording, playback, and downloads.

For documentation contributors:

1. [Wiki Schema](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/SCHEMA.md)
2. [Contributing to the Wiki](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/contributing-to-wiki.md)
3. [Git Commit Generation Agent](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/development/git-commit-generation-agent.md)

---

## Documentation Status

Completed pages currently linked from this index:

- `install.md`
- `core/Llama.md`
- `modules/LlamaCache.md`
- `modules/LlamaEmbedding.md`
- `modules/LlamaBatch.md`
- `modules/LlamaGrammar.md`
- `modules/LlamaSpeculative.md`
- `modules/Logger.md`
- `modules/LlamaCppBindings.md`
- `modules/MTMDCppBindings.md`
- `modules/LlamaMultimodal.md`
- `features/embeddings-rerank.md`
- `features/grammar.md`
- `features/rpc.md`
- `features/caching.md`
- `examples/vision/vision-qwen.md`
- `examples/vision/vision-inkling2.md`
- `troubleshooting.md`
- `examples/speculative-decoding.md`
- `examples/dflash2-speculative-decoding.md`
- `examples/audio/audio-tts.md`
- `development/git-commit-generation-agent.md`
- `SCHEMA.md`
- `contributing-to-wiki.md`

The repository also contains empty placeholder files for planned documentation.
They are intentionally not linked as usable pages until content has been added
and checked against the implementation.

### Planned areas

- Basic and chat-completion examples
- Additional vision models and audio-input examples
- Multi-model and tool-call feature guides
- Common and MCP type references
- Additional backend diagnostics

---

## Documentation Principles

- Treat source code as the source of truth.
- Keep parameters, defaults, version availability, and behavior aligned with
  the latest implementation.
- Prefer complete, runnable examples without local machine-specific paths.
- Clearly mark deprecated APIs, preview features, and current limitations.
- Distinguish stable public interfaces from private implementation helpers.
- Do not link empty placeholder pages as finished documentation.
- Keep pages concise, practical, and easy to navigate.

---

## Project Links

- [llama-cpp-python on GitHub](https://github.com/JamePeng/llama-cpp-python)
- [Installation guide](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md)
- [Wiki schema](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/SCHEMA.md)
- [Contribution guide](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/contributing-to-wiki.md)
