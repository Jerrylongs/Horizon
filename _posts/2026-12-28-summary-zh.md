---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 53 条内容中筛选出 9 条重要资讯。

---

**AI 与开源工具**
1. [llama.cpp b13733：可选 BF16 激活与 Qwen 架构支持](#item-jerry-ai-1) ⭐️ 8.0/10
2. [llama.cpp b13729：Vulkan 新增 IQ2/IQ3/IQ4\_NL 的 MMVQ 内核，AMD 单 token 改走 dequant 路径](#item-jerry-ai-2) ⭐️ 7.5/10
3. [llama.cpp b13735：Top-k 采样加入 logits 快速路径](#item-jerry-ai-3) ⭐️ 7.0/10
4. [llama.cpp b13732：CUDA 少列瘦矩阵专用内核](#item-jerry-ai-4) ⭐️ 6.0/10
5. [llama.cpp b13731：CUDA MUL\_MAT 广播改用 strided batched GEMM](#item-jerry-ai-5) ⭐️ 6.0/10

**理财与财经**
1. [出售 250 万美元房产后如何替代租金收入](#item-finance-news-1) ⭐️ 5.0/10
2. [购买 SUV 或使车险费率锁定失效](#item-finance-news-2) ⭐️ 5.0/10
3. [夫妇花 3.5 万美元改造住宅养老](#item-finance-news-3) ⭐️ 5.0/10

**生活健康**
1. [美国成人含钾盐替代品使用率偏低](#item-health-life-1) ⭐️ 6.0/10

---

## AI 与开源工具

<a id="item-jerry-ai-1"></a>
### [llama.cpp b13733：可选 BF16 激活与 Qwen 架构支持](https://github.com/ggml-org/llama.cpp/releases/tag/b13733) ⭐️ 8.0/10

llama.cpp b13733 已发布代码和预编译包，新增由 \`--act-type bf16\` 控制的 BF16 激活路径，并在设备支持时启用。实现覆盖 Qwen35、Qwen35moe 与 Qwen4exp，其中 gated delta net、gate/state、MTP head 等关键部分按设计保留 F32；\`common\` 与 \`llama-bench\` 均新增 \`--act-type\`，后者还支持 \`-at\`。本次没有发布新模型权重，发布说明也未给出显存占用、吞吐量或速度提升数据。

github · github-actions\[bot\] · 12月27日 14:53

**「技术背景」** 该版本扩展了 llama.cpp 既有的计算图与设备执行框架，新增 \`type\_act\`、无 scheduler 的保留图构建以及设备能力检查。BF16 激活由用户显式选择，而不是替换现有默认执行路径。

**「本地单卡价值」** 对 16GB 单卡用户，新增开关可用于在 Qwen35、Qwen35moe 和 Qwen4exp 推理中直接 A/B 测试 BF16 激活，并通过 \`llama-bench -at/--act-type\` 比较性能；设备检查也被纳入实现。由于发布页没有实际显存和速度基准，是否适合特定模型仍需结合模型权重占用自行测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/releases">Releases · ggml-org/llama.cpp · GitHub</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#Local LLMs`, `#BF16 activations`, `#Qwen`, `#GPU inference`

---

<a id="item-jerry-ai-2"></a>
### [llama.cpp b13729：Vulkan 新增 IQ2/IQ3/IQ4\_NL 的 MMVQ 内核，AMD 单 token 改走 dequant 路径](https://github.com/ggml-org/llama.cpp/releases/tag/b13729) ⭐️ 7.5/10

llama.cpp b13729（2026-12-27）带来两项 Vulkan 改动：为 iq2\_xxs、iq2\_xs、iq2\_s、iq3\_xxs、iq3\_s、iq4\_nl 实现了 MMVQ（量化矩阵-向量乘）内核（PR \#34121）；同时让 AMD GPU 在单 token 解码时把 IQ2/IQ3 的 mat-vec 保留在 dequant 路径上，并让 IQ4\_NL 在 AMD 上沿用 IQ4\_XS 的选择规则，批处理场景仍保留 MMVQ。改动原因是 Qwen3.8-27B UD-IQ3\_XXS 在 RX 6800 XT（RDNA2、RADV）上出现回退：ffn\_down 与 attn\_output 上的损失超过了大矩阵上的收益。预编译包覆盖 macOS arm64、iOS XCFramework、Ubuntu x64/arm64（CPU、Vulkan、CUDA 12.8/13.5、SYCL FP32/FP16、OpenVINO、Snapdragon）、Android arm64，以及 Windows（CPU、CUDA 12.4/13.5、Vulkan、SYCL、ROCm 10.0）；本次 macOS KleidiAI 构建与 Ubuntu x64 ROCm 10.0 包被禁用。发布说明中没有提供任何速度或显存占用基准数据，辅助工具署名显示改动由 Claude Opus 5.5 与 OpenAI Codex \(GPT-6\) 协助完成。

github · github-actions\[bot\] · 12月27日 06:10

**「背景」** llama.cpp 采用连续滚动版本号（build number）发布，本次 b13729 是 Vulkan 后端量化 mat-vec 内核扩展工作的一部分（PR \#34121）。IQ2/IQ3 系列是 llama.cpp 中的低比特量化类型，通常用于把更大的模型压进有限显存的本地推理场景；本次改动把 MMVQ 路径扩展到这些类型，同时收窄了 AMD 单 token 路径上的适用范围。

**「实际影响与注意事项」** 对 16GB 单卡本地推理，Vulkan 后端新增 IQ2/IQ3/IQ4\_NL 的 MMVQ 内核意味着在 Intel Arc、AMD RDNA2/3 等非 CUDA 显卡上跑 UD-IQ2/IQ3 低比特量化模型时有望拿到更快的 mat-vec 路径，这也直接关系到 27B 级 IQ 量化模型能否塞进 16GB 显存后的实际吞吐；但 AMD 上单 token 的 IQ2/IQ3 仍走 dequant 路径，性能收益主要体现在批处理，且不要把 b13729 当成对 RX 6800 XT 的全面提速。已知的 Vulkan llama-bench 在 AMD RDNA2（RX 6800 XT）上自 build b139 起段错误的问题（issue \#22992）提示后续升级需单独验证，b13729 早于该版本、尚未受影响；另外 Vulkan 后端的性能对比仍依赖在官方性能讨论区按要求提交 llama-bench 结果并附 git hash 与 Vulkan info string。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/releases">Releases · ggml-org/llama.cpp · GitHub</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp/discussions/10879">Performance of llama.cpp with Vulkan - GitHub</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp/issues/22992">Eval bug: Vulkan: llama-bench segfault on AMD RDNA2 (RX 6800 XT)</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#Vulkan`, `#quantization`, `#AMD GPU`, `#local LLMs`

---

<a id="item-jerry-ai-3"></a>
### [llama.cpp b13735：Top-k 采样加入 logits 快速路径](https://github.com/ggml-org/llama.cpp/releases/tag/b13735) ⭐️ 7.0/10

llama.cpp b13735 已合入 \#32458：采样器在条件允许时直接从 logits 提取 top-k 候选，在两处 set\_logits 调用中传入 k，并在快速路径中保留 tied logits。官方发布说明给出的 Gemma 3 270M 微基准采用 f16 logits、k=40，记录为 486→105 微秒/位置，同时列出无快速路径时为 283 微秒/位置，相对后者约快 2.7 倍。该数字是采样阶段的组件级结果，并非端到端生成、消费级 GPU 或 16GB 显存模型基准。

github · github-actions\[bot\] · 12月27日 17:59

**「改动背景」** 此前的 top-k 采样路径需要先对 logits 做额外处理，而本次改动把候选筛选直接建立在 logits 上。目标是减少解码采样阶段的无效计算，不涉及新模型权重或量化格式。

**「实际影响」** llama.cpp 以低依赖 C/C++ 覆盖本地、云端及多种硬件；升级 b13735 后，现有 16GB 单卡栈可获得更短的 top-k 采样路径，发布包也覆盖 CUDA 12/13 与 Vulkan。该发布没有模型权重或量化格式变化；但现有数字只是 Gemma 3 270M、f16 logits 的采样组件微基准，不能外推为 7B/14B 模型的端到端 tokens/s 或 16GB GPU 延迟改善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/releases">Releases · ggml-org/llama.cpp · GitHub</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#local LLM`, `#top-k sampling`, `#inference optimization`

---

<a id="item-jerry-ai-4"></a>
### [llama.cpp b13732：CUDA 少列瘦矩阵专用内核](https://github.com/ggml-org/llama.cpp/releases/tag/b13732) ⭐️ 6.0/10

llama.cpp b13732 已合入并发布 NVIDIA CUDA 专用 \`mul\_mat\` 路径，面向少列的 BF16/F16/F32 瘦矩阵。新增 \`gemv16\`（单 src1 列、BF16 权重、16-byte loads，按权重行选择 1–8 个 warps）和 \`small-M\`（最多 256 个权重行、2–16 列，按行及 K slice 分 warp，再由第二个 kernel 归约），两者均支持 F32/BF16 的 src1 与 dst。发布说明未提供 tokens/s、延迟、显存或端到端基准，因此目前只能确认代码与构建已发布，无法确认实际加速幅度。

github · github-actions\[bot\] · 12月27日 14:31

**「技术背景」** 此前的 MMVF 路径每线程每步仅读取 4 bytes，并为每个权重行只启动一个 block；当行数少、行较短或 block 数少于 SM 数时，内存并行度不足。b13732 通过增加少列形状专用的调度和归约内核来覆盖这一场景。

**「本地部署影响」** 对 16GB 单卡 NVIDIA 机器，这项改动主要针对少列计算吞吐；b13732 没有引入量化格式或权重文件变化，不能据此期待降低模型显存占用。外部技术解析指出，CUDA GEMV 相比 GEMM 需要为每个 hidden state 单独承担权重读取成本，与此次优化方向一致；发布页提供 Linux x64 CUDA 12.8/13.5 和 Windows x64 CUDA 12.4/13.5 构建，但缺少 tokens/s 与端到端数据，实际收益仍需用目标模型和运行设置自行 A/B 测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bishmoypaul.github.io/blog/2026/llama-cpp-gemv-cuda/">How llama.cpp GEMV Kernel Works on CUDA | Bishmoy Paul</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#CUDA`, `#GPU-inference`, `#matrix-multiplication`

---

<a id="item-jerry-ai-5"></a>
### [llama.cpp b13731：CUDA MUL\_MAT 广播改用 strided batched GEMM](https://github.com/ggml-org/llama.cpp/releases/tag/b13731) ⭐️ 6.0/10

llama.cpp 发布 b13731，其中最实质的改动是 CUDA 后端的 MUL\_MAT 广播路径优化（PR \#35989）：当 src0 只在 dim 3 上广播时，不再对每个矩阵调用一次 cublasGemmEx，而是对每个 dim 3 索引调用一次 cublasGemmStridedBatchedEx。改动动机来自 qwen4exp 的 PLE conv——CUDA 上走 BF16 kernel（im2col + MUL\_MAT，8192 x n\_seqs 个 4 元素矩阵），旧的逐矩阵 cuBLAS 调用在 48 条并发序列时占据了 43% 的 prefill 时间。随后的提交按 JohannesGaessler 的评审意见，把该分支的检查提前到普通 strided batch 之后，因此指针 16 字节对齐时同样生效，而 Qwen4 PLE conv 自身的 prefill 耗时保持不变（既未变快也未变慢）。发布说明未给出新路径带来的整体 prefill 提速幅度。

github · github-actions\[bot\] · 12月27日 12:22

**「前置背景」** 此前的行为记录在 issue \#35567：当 batch 指针未做 16 字节对齐时，带广播的 batched MUL\_MAT 会退化为每个矩阵一次 cublasGemmEx 调用。类似的“按 slice 循环调 GEMM”开销在 SYCL 后端也有独立记录（issue \#33940，关闭 oneDNN 后 Q4\_K\_M 吞吐从 4.8 t/s 升到 10.5 t/s，仍低于 Unified Detached 约 6 倍），说明这一 GEMM 调用粒度问题在多个后端都存在。

**「实战价值」** 对 16GB 单卡本地推理栈来说，这是纯 CUDA 吞吐层面的窄范围优化：直接收益落在 qwen4exp 实验性 PLE conv 的多序列 prefill 上，未涉及新模型或新功能，普通 Qwen/Qwen3 路径基本无感知，实际提速需自行 benchmark。同一发布线仍在活跃迭代 qwen4 exp（同期有 BF16 activation 与 PLE F32 的改动），社区已有针对 qwen4 exp merged PLE 的第三方补丁与基于 b13669（Windows CUDA 13.5、IQ3\_XXS 量化）跑 Muse Glimmer 1.5 的评测实践，说明这条实验线正在被真实使用和维护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newreleases.io/project/github/ggml-org/llama.cpp/release/b13731">ggml-org/llama.cpp b13731 on GitHub - NewReleases.io</a></li>
<li><a href="https://releasebot.io/updates/ggml-org/llamacpp">llama.cpp Updates by ggml - December 2026 - Releasebot</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp/issues/33940">Eval bug: SYCL: BF16 batched MUL_MAT falls back to ... - GitHub</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp/releases">Releases · ggml-org/ llama . cpp · GitHub</a></li>
<li><a href="https://habr.com/ru/articles/1124732/">Battle: Muse Glimmer 1.5 vs Qwen 4 35B. Basalt 0.11.0 vs llama . cpp ...</a></li>
<li><a href="https://huggingface.co/beanscrack/Qwen4-35B-A3B-NVFP4-GGUF/blob/main/llama.cpp-qwen4exp-merged-ple.patch">llama . cpp - qwen 4 exp -merged- ple .patch...</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#CUDA`, `#local-LLM-inference`, `#performance-optimization`, `#Qwen4`

---

## 理财与财经

<a id="item-finance-news-1"></a>
### [出售 250 万美元房产后如何替代租金收入](https://www.marketwatch.com/story/im-no-warren-buffett-i-just-sold-a-property-for-2-5-million-how-do-i-replace-the-150-000-a-year-rental-income-490148c3?mod=mw_rss_topstories) ⭐️ 5.0/10

一名退休者以 250 万美元出售了一处此前每年带来 15 万美元租金收入的房产，考虑用出售所得和其他资产替代这笔收入；他表示除 62 岁开始领取的社会保障金外没有其他收入。

rss · MarketWatch Top Stories · 12月28日 01:02

**「背景」** 这位读者 65 岁、已退休，拥有 100 万美元的个人退休账户（IRA）及其他应税投资账户，相关投资组合按 80/20 配置；最近的房地产出售带来 250 万美元净额。

**「影响」** 售房使这位退休者失去每年 15 万美元的租金现金流，需要用出售所得、现有投资账户和社会保障金安排退休收入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marketwatch.com/story/im-no-warren-buffett-i-just-sold-a-property-for-2-5-million-how-do-i-replace-the-150-000-a-year-rental-income-490148c3">‘I’m no Warren Buffett’: I just sold a property for $2.5 ...</a></li>
<li><a href="https://www.marketwatch.com/story/im-no-warren-buffett-i-just-sold-a-property-for-2-5-million-how-do-i-replace-the-150-000-a-year-rental-income-490148c3">‘I’m no Warren Buffett’: I just sold a property for $2.5 ...</a></li>

</ul>
</details>

**标签**: `#retirement income`, `#asset allocation`, `#real-estate income`, `#Social Security`, `#cash management`

---

<a id="item-finance-news-2"></a>
### [购买 SUV 或使车险费率锁定失效](https://www.marketwatch.com/story/im-tired-of-being-gouged-buying-an-suv-could-break-my-rate-lock-and-double-my-1-700-car-insurance-what-can-i-do-1638e5f8?mod=mw_rss_topstories) ⭐️ 5.0/10

一名读者担心，购买 SUV 可能打破其与大型车险公司维持多年的费率锁定，使目前每年 1,700 美元的车险保费翻倍，并询问购车前如何避免这项成本。

rss · MarketWatch Top Stories · 12月28日 00:15

**「背景」** 该读者称其费率锁定（在一段时间内维持保险费率）已持续数年；每年 1,700 美元的保费覆盖两辆车，一辆仅投责任险，另一辆为 2014 年款日产，车险还与房屋险捆绑，但报道未给出所在地或具体锁定条款。

**「影响」** 如果购车触发保费重新定价，这个家庭在增加车辆的同时会承受年度车险预算上升；目前尚未确认保险公司是否会终止锁定及最终涨价幅度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marketwatch.com/story/im-tired-of-being-gouged-buying-an-suv-could-break-my-rate-lock-and-double-my-1-700-car-insurance-what-can-i-do-1638e5f8">‘ I ’ m tired of being gouged ’: Buying an SUV could break my ‘ rate ...</a></li>
<li><a href="https://www.archyde.com/buying-an-suv-could-break-rate-lock-and-double-1700-car-insurance-premium/">Buying an SUV Could Break Rate Lock and Double $1,700 Car ...</a></li>
<li><a href="https://thefactum.ai/articles/995a0c69-cf81-4c50-9466-d4661f45df96">SUV purchase could double $1,700 car insurance premium</a></li>

</ul>
</details>

**标签**: `#personal finance`, `#auto insurance`, `#rate lock`, `#household risk management`

---

<a id="item-finance-news-3"></a>
### [夫妇花 3.5 万美元改造住宅养老](https://www.marketwatch.com/story/the-house-feels-hostile-as-we-age-we-spent-35-000-making-our-forever-home-safe-for-our-retirement-dc9fb13f?mod=mw_rss_topstories) ⭐️ 5.0/10

MarketWatch 报道的一对夫妇称，他们实际支出 3.5 万美元改造住房，以便退休后继续居住；他们表示，房子并不适合养老，而搬家又负担不起。

rss · MarketWatch Top Stories · 12月27日 21:54

**「背景」** 这是一则个人理财轶事，聚焦“原居养老”（在现有房屋中随年龄增长继续生活）所面临的住房成本与负担能力冲突，不能代表更广泛家庭的平均支出。

**标签**: `#retirement planning`, `#aging in place`, `#home modifications`, `#housing affordability`

---

## 生活健康

<a id="item-health-life-1"></a>
### [美国成人含钾盐替代品使用率偏低](https://www.sciencedaily.com/releases/2026/12/261221080327.htm) ⭐️ 6.0/10

一项美国成年人使用情况分析显示，到 2020 年，盐替代品的使用率降至 2.5%，说明这种减钠、增钾的策略仍很少被采用。使用率属于行为观察结果，不能证明盐替代品与血压下降之间的因果关系；报道还缺少研究设计、样本量、血压效应量和完整引文，因此无法据此判断具体降压幅度。

rss · ScienceDaily Nutrition · 12月27日 16:03

**「背景与局限」** 盐替代品通常以氯化钾替代部分氯化钠，其作用思路是减少钠摄入并增加钾摄入，从而帮助控制血压。现有医学共识支持减钠、适量增钾的方向，但本次报道未交代研究设计和随访时长；2.5%的低使用率也不能被解读为疗效不足。

**「如何安全尝试」** 没有慢性肾病、且未使用可能升高血钾药物的人，可先咨询医生或营养师，再逐步用含钾盐替代品替代部分普通食盐，而不是额外加盐；使用前应查看配料表，并避免与含钾补充剂自行叠加。慢性肾病患者或正在服用影响血钾药物者发生高钾血症的风险更高，国际指南也因这一风险将其排除在一般推荐之外，因此应先获得专业评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sciencedaily.com/releases/2026/12/261221080327.htm">Hardly anyone uses this surprisingly simple way to lower ...</a></li>
<li><a href="https://www.ahajournals.org/doi/10.1161/HYPERTENSIONAHA.123.21343">Potassium-Enriched Salt Substitutes: A Review of ...</a></li>
<li><a href="https://www.thelancet.com/journals/langlo/article/PIIS2214-109X%2825%2900235-9/fulltext">Potassium-enriched salt substitutes: supporting global ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10863666/">Potassium-Enriched Salt Substitutes: A Review of ...</a></li>

</ul>
</details>

**标签**: `#blood pressure`, `#salt substitutes`, `#sodium reduction`, `#cardiovascular health`, `#adult dietary behavior`

---
{% endraw %}
