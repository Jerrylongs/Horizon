---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 12 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 扩展模型与推理后端](#item-tech-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 扩展模型与推理后端](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 已发布，汇集 1,055 次提交和 427 位贡献者（其中 107 位为新贡献者），重点扩展 Qwen4 MoE、Molmo3、Cohere Transcribe 2.0 等模型以及 NVIDIA、AMD ROCm、Intel XPU 支持。新增 Hopper SM90 的原生 FP8-KV attention、NVFP4 KV cache、CAKE attention backend、Intel XPU \`XPU\_ATTN\`，并引入 Cohere DSpark 等推测解码与 Rust 前端 API。项目公布 GLM-5.3-Flash 在 Hopper 上端到端吞吐提升 11.8%–12.0%、Humming WNA16 提升 1.1–3.4 倍等结果；这些是发布方在特定配置下给出的基准，不能视为所有硬件上的独立验证。安装方面，PyPI 默认 wheel 面向 CUDA 13.2，另有 ROCm 10.1（Python 3.14）与 XPU 安装源；Docker 提供 CUDA 13.2、ROCm 10.1、CPU 和 XPU 镜像。

github · khluu · 12月25日 10:21

**「技术背景」** 理解此次版本需区分三类机制：KV 缓存格式（FP8-KV、NVFP4）、attention 实现（CAKE、XPU\_ATTN）以及推测解码（先由 draft 计算候选，再进行验证）。Qwen4 MoE 等模型还分别列出 NVFP4、SlimQuant W8A8、DGX Spark preset，以及针对 Hopper、MI350X/MI355X 的专用路径，因此功能矩阵是按模型和硬件组合给出的。

**「采用影响」** 实际采用时，CUDA 用户可运行 \`pip install vllm\` 或拉取 \`vllm/vllm-openai:v0.36.0\`，ROCm 10.1 和 Intel XPU 则需按发布页指定的 \`extra-index\` 与索引策略安装；使用 \`latest\` 标签的部署宜固定为 \`v0.36.0\`，避免后续标签变化影响构建。升级前还应检查兼容性：Rust 前端已移除 \`oss-harmony\` parser，改用统一 parser；\`CAKE\` 必须通过 \`--attention-backend CAKE\` 显式选择，\`XPU\_ATTN\` 和 NVFP4 KV cache 也只适用于发布说明列出的后端或硬件组合。

**标签**: `#vLLM`, `#LLM Inference`, `#Multimodal Models`, `#GPU Acceleration`, `#Open Source`

---
{% endraw %}
