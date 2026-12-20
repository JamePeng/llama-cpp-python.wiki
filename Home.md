# llama-cpp-python Wiki

<img width="800" height="400" alt="logo" src="https://github.com/user-attachments/assets/8a6822b4-a2ab-433a-842d-1d67bd7b99a8" />

Welcome to the `llama-cpp-python` wiki :)

First [install the library](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md) and [verify the installation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md#verify-installation).
Then use [`Llama`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md) to load a GGUF model and
[send your first message](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#create_chat_completion).

[Quick Navigation](#quick-navigation) · [Start with a task](#start-with-a-task) ·
[Recommended reading order](#recommended-reading-order) · [Completed pages](#completed-pages)

**What's changed?** Check the [changelog](https://github.com/JamePeng/llama-cpp-python/blob/main/CHANGELOG.md) for new
features and upgrade notes. This Wiki follows the source in this checkout.
Run `python -m pip show llama-cpp-python` in your project environment to
check your installed version. Features under **Unreleased** may be missing
from your installation.

## Quick Navigation

### Getting Started

| Page | Description |
|---|---|
| [Installation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md) | Build and source-installation guide covering Python setup, CMake options, native backends, hardware acceleration, rebuilds, and verification. |

### Core API

| Page | Description |
|---|---|
| [Llama](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md) | Load and [inspect a model](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#model-inspection), [start a chat](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#create_chat_completion), generate text, configure sampling and caching, or use embeddings and [decisions](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#create_decision). |

### Modules

| Page | Description |
|---|---|
| [Llama Multimodal](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md) | Review [shared handler settings](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#mtmdbasehandler), then [set up a chat handler](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#genericmtmdchathandler) for images, audio and video. |
| [Llama Cache](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCache.md) | Cache interfaces and implementations for reusing model state across repeated prompts. |
| [Llama Embedding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaEmbedding.md) | Text and multimodal embedding APIs, projector configuration, output formats, and batching behavior. |
| [Llama Batch](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaBatch.md) | Internal batch builders, per-entry inputs, range submission, output indices, and resource ownership. |
| [Llama Grammar](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaGrammar.md) | Grammar definitions, built-in rules, custom roots, lazy triggers, Schema intersections, depth limits, and sampler ownership. |
| [Speculative decoding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md) | Configure MTP, DFlash, DFlash2, DSpark, LiliCorr or n-grams, manage state and measure throughput. |
| [Logger](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/Logger.md) | Python and native logging configuration, callbacks, levels, filtering, and output routing. |
| [llama.cpp ctypes Bindings](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCppBindings.md) | Source-oriented reference for the low-level llama.cpp and ggml ctypes bindings. |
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
| [MTMD Speech Synthesis](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/audio/audio-tts.md) | Generate speech or YuE2 stereo songs; learn model options and explore CLI and Streamlit examples. |

### Troubleshooting

| Page | Description |
|---|---|
| [Runtime Troubleshooting](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/troubleshooting.md) | Cache misses, stale snapshots, cancellation, media failures, and embedding state changes. |

### Development

| Page | Description |
|---|---|
| [Git Commit Generation Agent](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/development/git-commit-generation-agent.md) | Maintainer workflow for producing clear, structured, and source-aware Git commit messages. |

### Wiki Maintenance

| Page | Description |
|---|---|
| [Wiki Schema](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/SCHEMA.md) | Page coverage, metadata, evidence and writing conventions. |
| [Contributing to the Wiki](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/contributing-to-wiki.md) | Choose where to document a change, maintain links and review examples. |

---

## Start with a task

| I want to… | Start here | What I get |
| --- | --- | --- |
| Set up the library | [Install](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md) and [verify the package](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md#verify-installation) | An import check and the installed version |
| Chat with a local model | [Send a message](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#create_chat_completion) | The assistant's reply as text |
| Describe a picture | [Load a vision model and an image](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#image-chat) | A text description |
| Ask another question about the same image | [Keep the image and previous replies in the conversation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#follow-up-questions-about-the-same-media) | An answer that uses the earlier context |
| Summarize a video | [Read sampled frames](https://github.com/JamePeng/llama-cpp-python/blob/main/README.md#loading-a-local-video-with-generic-mtmd) or [include the soundtrack with Gemma4](https://github.com/JamePeng/llama-cpp-python/blob/main/README.md#send-a-video-with-its-soundtrack) | A summary of the action and, with audio, the dialogue |
| Transcribe a recording | [Run speech recognition](https://github.com/JamePeng/llama-cpp-python/blob/main/README.md#speech-recognition-with-qwen3-asr-speech-to-text) | A text transcript |
| Read text aloud | [Generate speech](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/audio/audio-tts.md#usage) | A WAV file I can play |
| Extract fields from text | [Request structured JSON](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#structured-json-output) | A JSON string to parse in the next step |
| Find relevant documents | [Choose embeddings or reranking](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/embeddings-rerank.md#when-to-use) | Vectors for search or scores for sorting results |

### Build with a coding assistant

Share the relevant guide, your installed version and the files you have.
Describe a small input and how you'll check the result. Here's a request
you can use with the [image chat guide](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#image-chat).

> Write a Python script that describes a local photo and saves the description
> to a UTF-8 text file. I have a vision model, its matching projector and a
> JPEG. Accept their paths as arguments. Follow the image chat example, check that
> my installed version supports the calls, and show me how to run it. If a
> required file is missing, tell me which one. Close the model and handler
> even if the request fails.

Try one photo first. Open the text file and check that it describes the
photo before asking the assistant to process a whole folder.

---

## Recommended Reading Order

### Start with the basics

1. [Install the library](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md) and [verify the native runtime](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md#verify-installation).
2. Learn how [`Llama`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md) loads a model, then [send a chat request](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md#create_chat_completion) and read the reply.

### Image, audio and video chat

1. Review the [shared settings in `MTMDBaseHandler`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#mtmdbasehandler).
2. Use [`GenericMTMDChatHandler`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#genericmtmdchathandler) for a [first image request](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#image-chat).
3. For the Gemma4 examples, [load the model and projector once](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#load-once), then [try different attachments](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#images-audio-video-and-mixed-attachments).
4. [Ask follow-up questions](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#follow-up-questions-about-the-same-media) and [stream the reply](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md#stream-output-and-measure-response-time).

### Other workflows

For model configuration and reuse:

1. [Llama Cache](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCache.md)
2. [Caching and State Reuse](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/caching.md)
3. [Logger](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/Logger.md)

For embeddings and reranking:

1. [Llama Embedding](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaEmbedding.md)
2. [Embeddings and Reranking](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/embeddings-rerank.md)

For grammar-constrained generation:

1. [Llama Grammar](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaGrammar.md)
2. [Grammar and Constrained Generation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/grammar.md)

For speculative decoding:

1. [Choose an engine and configure it](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md)
2. [Run DSpark](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/speculative-decoding.md) or [configure DFlash2](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/dflash2-speculative-decoding.md)
3. [Check media and state reuse](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md#limitations-and-lifecycle-notes)
4. [Measure and tune performance](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md#benchmarking-and-tuning)

For RPC model offloading:

1. [Installation](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md#rpc-build-option)
2. [RPC Model Offloading](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/rpc.md)

For text-to-speech:

1. [MTMD Speech Synthesis](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/audio/audio-tts.md) — supported speech models, YuE2 songs, reference audio, generation controls, and output formats.
2. [CLI TTS Example](https://github.com/JamePeng/llama-cpp-python/blob/main/examples/high_level_api/mtmd_tts.py) — single requests, multilingual scenarios, and batch synthesis.
3. [Streamlit TTS Playground](https://github.com/JamePeng/llama-cpp-python/blob/main/examples/streamlit_tts/README.md) — reference upload/recording, playback, and downloads.

For documentation contributors:

1. [Wiki Schema](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/SCHEMA.md)
2. [Contributing to the Wiki](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/contributing-to-wiki.md)
3. [Git Commit Generation Agent](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/development/git-commit-generation-agent.md)

---

## Documentation Status

### Completed pages

These links cover the reviewed Wiki pages available in this checkout.
Paths are relative to `docs/wiki/`. Empty placeholders and planned topics
are excluded.

- [`install.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/install.md)
- [`core/Llama.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/core/Llama.md)
- [`modules/LlamaMultimodal.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaMultimodal.md)
- [`modules/LlamaCache.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCache.md)
- [`modules/LlamaEmbedding.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaEmbedding.md)
- [`modules/LlamaBatch.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaBatch.md)
- [`modules/LlamaGrammar.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaGrammar.md)
- [`modules/LlamaSpeculative.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaSpeculative.md)
- [`modules/Logger.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/Logger.md)
- [`modules/LlamaCppBindings.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/LlamaCppBindings.md)
- [`modules/MTMDCppBindings.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/modules/MTMDCppBindings.md)
- [`features/caching.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/caching.md)
- [`features/embeddings-rerank.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/embeddings-rerank.md)
- [`features/grammar.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/grammar.md)
- [`features/rpc.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/features/rpc.md)
- [`examples/vision/vision-qwen.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/vision/vision-qwen.md)
- [`examples/vision/vision-inkling2.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/vision/vision-inkling2.md)
- [`examples/speculative-decoding.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/speculative-decoding.md)
- [`examples/dflash2-speculative-decoding.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/dflash2-speculative-decoding.md)
- [`examples/audio/audio-tts.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/examples/audio/audio-tts.md)
- [`troubleshooting.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/troubleshooting.md)
- [`development/git-commit-generation-agent.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/development/git-commit-generation-agent.md)
- [`SCHEMA.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/SCHEMA.md)
- [`contributing-to-wiki.md`](https://github.com/JamePeng/llama-cpp-python/blob/main/docs/wiki/contributing-to-wiki.md)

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
