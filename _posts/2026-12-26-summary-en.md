---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 12 items, 1 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 adds models, cache formats, and backends](#item-tech-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 adds models, cache formats, and backends](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 has been released with 1,055 commits from 427 contributors, adding Qwen4 MoE support across NVIDIA, AMD ROCm, and Intel XPU alongside Molmo3 multimodal, Cohere and Sirocco ASR, SigLIP2 embedding, and decision models. Its engine updates include native FP8-KV attention on Hopper SM90 through FlashAttention 4, NVFP4 KV cache for full-attention layers, CAKE and Intel XPU\_ATTN backends, and new speculative-decoding paths. The release notes report end-to-end throughput gains of 11.8–12.0% for specialized GLM-5.3-Flash decoding, 4.2% for grouped CuTeDSL MoE, and 1.1–3.4x for Humming WNA16, plus roughly 3x faster Triton top-k/top-p sampling; these are project-reported results rather than independent benchmarks. The Rust frontend and API also gain Anthropic \`/v1/messages\` and \`/v1/messages/render\`, \`/v1/responses/render\`, client-executed tool search, beam search, and gRPC KV-cache event streaming.

github · khluu · Dec 25, 10:21

**「Hardware-specific optimizations」** vLLM organizes model support around accelerator-specific attention, KV-cache, and decoding kernels. Consequently, the optimizations in this release are not universally interchangeable: native FP8-KV targets Hopper SM90, CAKE uses FlashInfer Cake FMHA, and Intel support is exposed through the XPU\_ATTN backend.

**「Deployment and compatibility」** The release publishes a CUDA 13.2 PyPI wheel for \`pip install vllm\` or uv, a Python 3.14 ROCm 10.1 wheel, an XPU wheel, and Docker images for CUDA, AWS EFA, ROCm, CPU, and XPU. Operators should match the artifact, model, and backend to their accelerator, especially when enabling native FP8-KV, and should not treat the reported model-specific throughput gains as general vLLM performance guarantees.

**Tags**: `#vLLM`, `#LLM Inference`, `#Multimodal Models`, `#GPU Acceleration`, `#Open Source`

---
{% endraw %}
