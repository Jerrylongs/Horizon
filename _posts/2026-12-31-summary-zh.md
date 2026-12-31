---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 87 条内容中筛选出 10 条重要资讯。

---

**AI 与开源工具**
1. [llama.cpp b13844：Granite Docling V2 2B 核心多模态支持（coarse-only）](#item-jerry-ai-1) ⭐️ 7.0/10
2. [llama.cpp b13841：HY4 Flash 原生与批处理 DFly2 推测解码](#item-jerry-ai-2) ⭐️ 7.0/10
3. [llama.cpp b13842 优化 Speculative Decoding 的 Yield-Worker 调度](#item-jerry-ai-3) ⭐️ 6.0/10
4. [llama.cpp b13836：CUDA 融合测试与 CI 加固](#item-jerry-ai-4) ⭐️ 6.0/10
5. [llama.cpp b13815 为 Intel Xe2 Vulkan K-quant MMVQ 启用双行路径](#item-jerry-ai-5) ⭐️ 6.0/10

**理财与财经**
1. [美联储纪要指向进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [预测市场对美联储 2027 年加息路径分歧明显](#item-finance-news-2) ⭐️ 7.0/10
3. [2027 年价值股相对成长股的轮动仍待确认](#item-finance-news-3) ⭐️ 7.0/10

**生活健康**
1. [结肠镜质量与结直肠癌风险：十年回顾性队列结果](#item-health-life-1) ⭐️ 6.0/10
2. [高强度间歇训练或可改善年轻人情绪与抑郁症状](#item-health-life-2) ⭐️ 5.0/10

---

## AI 与开源工具

<a id="item-jerry-ai-1"></a>
### [llama.cpp b13844：Granite Docling V2 2B 核心多模态支持（coarse-only）](https://github.com/ggml-org/llama.cpp/releases/tag/b13844) ⭐️ 7.0/10

llama.cpp b13844 随 release 合入 Granite Docling V2 的 mtmd 核心支持（第 1 部分），实现图像预处理、切片、视觉 token 排序、vision graph、deepstack 集成及回归测试。转换器加入 density router 过滤、coarse/fine projection 与 deepstack merger 映射、connector norm 的 embedding scale 折叠，并在权重存在时保留 MTP、router 和 fine tensors，但不启用 MTP 执行。最终运行路径仍为 coarse-only：500M checkpoint 每 tile 使用 64 tokens，2B 保留 2×2 shuffle，serialization 保持 v5、实验性 v6 artifacts 仍被拒绝；开发过程中加入的 --fine-route / LLAMA\_ARG\_FINE\_ROUTE 最终已被移除，因此当前并非可配置的 fine routing。同一 release 还包含 ggml HRX matmul 与 Metal fusion CI 修复。

github · github-actions\[bot\] · 12月31日 00:04

**「前置背景」** Granite Docling V2 包含 500M 与 2B 两档文档视觉语言模型；本次不是模型权重发布，而是 llama.cpp 运行时与模型转换链的支持。改动以“part 1”方式接入 mtmd，先完成文档视觉处理与 coarse connector 路径，density router 尚无运行时实现，MTP 也不执行。

**「本地工作流影响」** 这使 Granite Docling V2 可以进入 llama.cpp/mtmd 的本地文档解析流水线，减少自行实现图像预处理、切片和视觉 token 编排的工作。对 16GB 单卡，官方技术报告将 500M 和 2B 都定位为紧凑型视觉语言模型，但 b13844 没有给出具体量化下的 VRAM、速度或质量实测；第三方页面估算 500M 模型为 INT4 约 1.4GB、FP16 约 3.4GB，这只能作为量级参考，不能直接外推到 2B 或该 release。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apxml.com/models/granite-docling-v2-500m">Granite Docling v 2 500 M Size, VRAM &amp; Hardware Requirements</a></li>
<li><a href="https://arxiv.org/pdf/2611.37727">Granite Docling V 2 : Technical Report</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#multimodal-document-AI`, `#Granite-Docling-V2`, `#local-inference`, `#model-conversion`

---

<a id="item-jerry-ai-2"></a>
### [llama.cpp b13841：HY4 Flash 原生与批处理 DFly2 推测解码](https://github.com/ggml-org/llama.cpp/releases/tag/b13841) ⭐️ 7.0/10

llama.cpp b13841 已发布原生与跨 slot 批处理的 HY4 Flash DFly2 推测草稿：每个 block 草拟 5 个 token，临时 block 保持在目标 cache 外，由现有 verifier 负责回滚。DFly2 draft context 已从 AngelSlim 布局解耦，改由目标模型 hparams 决定 top-k 与 pool size，并在加载和挂载时校验 sidecar 一致性。该版本还发布 DFly2.1 对 HY4.1 Flash 的支持（改为修正 logits、在前三位置加入目标 hidden state、首提案位于 anchor）、\`convert\_hf\_to\_gguf.py --dfly\` 导出、GGUF metadata writer 和成对架构测试；这些是代码与测试变更，不是性能承诺。

github · github-actions\[bot\] · 12月30日 19:45

**「背景」** DFly2 是 HY4 Flash/HY4.1 Flash 的配套 draft 路径，运行推测解码需要目标模型与匹配的 draft GGUF。转换环节现可通过 \`convert\_hf\_to\_gguf.py --dfly\` 从相应 checkpoint 导出草稿权重。

**「影响」** 对 16GB 单卡构建者，b13841 提供 CUDA 12/13、Vulkan、ROCm 10.0 等二进制，跨 slots 草稿批处理可服务并行 slot 场景；但发布说明没有目标模型、draft、KV cache 与运行时的合计显存或 tok/s，不能据此保证 HY4 Flash 完整装入或获得加速。外部 \`ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF\` 模型卡列出 1.71GB 的 BF16 DFly2.1 draft（仅草稿权重，非 b13841 实测）；另一段非本发布视频在 RTX PRO 6000 Blackwell 上报告 Qwen 3.8 27B 的 DFlash 2 从 68 提至 154 tok/s、配合 n-gram 从 65 提至 305 tok/s，只能作为相邻方案参考，不能外推到 HY4 Flash 或 16GB 消费卡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/releases">Releases · ggml-org/ llama . cpp · GitHub</a></li>
<li><a href="https://www.youtube.com/watch?v=RBlRTUwJMI4">Fastest Qwen 3.8 27B in Llama . cpp ? DFlash 2 + n-gram... - YouTube</a></li>
<li><a href="https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF">ISTA-DASLab/ Hy 4 .1- flash -GSQ-RCO-GGUF · Hugging Face</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#speculative decoding`, `#DFly2`, `#HY4 Flash`, `#GGUF`

---

<a id="item-jerry-ai-3"></a>
### [llama.cpp b13842 优化 Speculative Decoding 的 Yield-Worker 调度](https://github.com/ggml-org/llama.cpp/releases/tag/b13842) ⭐️ 6.0/10

llama.cpp b13842 落地了 server 的 yield-worker 调度优化：Speculative Decoding 的一轮 yield 不再反复唤醒 worker，worker 会跨 yield 保持循环，并仅在 yield 活跃且有任务排队时通过条件变量等待。Yield 结束时只等待当前运行的任务，剩余排队任务交由下一次 yield 或主循环处理；同时新增 test-server-component 测试，覆盖 yield 内执行、yield 间投递、拒绝任务顺序、yield 结束、异常与终止。该版本没有公布吞吐、延迟或显存基准，因此目前只能确认调度与测试代码已发布，不能将其等同于已量化的性能提升。

github · github-actions\[bot\] · 12月30日 20:01

**「此前的阻塞路径」** 此前每次 Speculative Decoding yield 都会唤醒 worker；yield 结束还需等待 worker 再次唤醒并报告空闲，使主线程在两次 decode 之间阻塞。b13842 调整的是这条并发调度路径，不涉及模型权重、量化格式或推理算子变更。

**「对本地部署的影响」** 对使用本地 llama.cpp server 和 Speculative Decoding 的 16GB 单卡配置，这一改动可减少冗余线程唤醒及主线程等待，且不改变模型或显存需求；发布页同时提供 Linux、Windows x64 的 CUDA 12/13 构建。外部报告说明收益仍依环境而变，例如 M1 上 160M draft model 搭配 7B target model 的示例从约 12 提升至 16 tok/s，而 M2 Ultra 的讨论也强调内容类型差异；这些均不是 b13842 的基准，不能据此量化本次改动的收益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/issues/3649">Speculative Decoding is slower than expected on A100 · Issue #3649...</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp/discussions/23053">Per-request speculative decoding toggle: could increase...</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#speculative decoding`, `#local LLM serving`, `#server performance`

---

<a id="item-jerry-ai-4"></a>
### [llama.cpp b13836：CUDA 融合测试与 CI 加固](https://github.com/ggml-org/llama.cpp/releases/tag/b13836) ⭐️ 6.0/10

llama.cpp b13836 已发布，主要改动是为 CUDA kernel fusion 增加 test-fusion 调试 API，并在创建 context 前设置 fusion state，修复状态沿用导致分配依赖及 graph\_optimize 的 convert scratch 缓冲区尺寸错误、进而在 GGML\_SCHED\_NO\_REALLOC 构建中触发解码重分配中止的问题。MMVQ group label 现包含 group size，标签字符串也只在启用 fusion stats 时构建；CI 同时加入 T4 runner 基线及 CUDA fusion counts 校验。该版本属于开发者与 CI 导向的代码发布，没有新模型、权重、量化档位、性能基准或终端用户部署结果。

github · github-actions\[bot\] · 12月30日 16:02

**「背景」** CUDA 图融合会改变分配依赖和 graph\_optimize 所需的 convert scratch 大小，因此 test-fusion 必须在创建 context 前应用本轮 fusion state。

**「实际影响」** 对 16GB 单卡本地推理用户，普通运行收益有限，主要价值是提升 CUDA 融合回归测试和 no-realloc 构建的稳定性。发布页提供 Linux 与 Windows 的 CUDA 12/13 x64 构建，但本次没有显存占用、吞吐量或模型兼容性数据，不能据此推断消费级 GPU 性能提升。

**标签**: `#llama.cpp`, `#CUDA`, `#kernel fusion`, `#CI testing`, `#local inference`

---

<a id="item-jerry-ai-5"></a>
### [llama.cpp b13815 为 Intel Xe2 Vulkan K-quant MMVQ 启用双行路径](https://github.com/ggml-org/llama.cpp/releases/tag/b13815) ⭐️ 6.0/10

llama.cpp b13815 已发布，核心代码变更是在 Intel Xe2 + Mesa 的 Vulkan 后端中，让多列 K-quant MMVQ 采用 2-row 执行路径；Q6\_K 则仅从 4 列开始启用该路径。本次未发布新模型或权重，发布页主要提供 CPU、Vulkan、CUDA、ROCm、OpenVINO、SYCL、OpenCL 等后端的构建产物。发布说明没有提供吞吐、延迟或显存基准，因此目前只能确认代码路径已落地，无法量化实际收益。

github · github-actions\[bot\] · 12月30日 10:31

**「背景」** 改动位于 llama.cpp 的 Vulkan 后端，针对 K-quant MMVQ 矩阵向量计算路径，并将适用范围限定为 Intel Xe2 显卡与 Mesa 驱动组合。它属于后端执行路径调整，不涉及新增量化格式或模型能力。

**「实际影响」** 对 Intel Xe2 + Mesa 用户，这一改动可能影响多列 K-quant、尤其是 Q6\_K 的 MMVQ 吞吐，但 b13815 未提供固定加速幅度，发布说明也未给出显存占用变化。它不是面向所有 Intel GPU 的通用加速开关；16GB 显存机器是否获益仍需结合模型、量化格式和 Vulkan 驱动环境实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.remio.ai/articles/llama-cpp-b13815-tunes-vulkan-for-intel-xe2">llama.cpp b13815 Tunes Vulkan for Intel Xe2 | remio</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#Vulkan`, `#Intel Xe2`, `#K-quant`

---

## 理财与财经

<a id="item-finance-news-1"></a>
### [美联储纪要指向进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月会议纪要显示，几乎所有与会者认为基准预测下可能需要继续加息；联邦基金利率目标区间已在会上被一致上调 25 个基点至 4%-4.25%。少数官员认为，若通胀未能明显向 2%目标靠拢，50 个基点的加息幅度也可能合适，而 12 月点阵图指向 2027 年至少再加息两次。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 美国通胀已连续近六年高于美联储的 2%目标，多数官员称通胀范围广泛、降通胀进展停滞，并认为金融条件虽较 10 月会议时收紧，却仍未抑制总需求。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#Asset Allocation`

---

<a id="item-finance-news-2"></a>
### [预测市场对美联储 2027 年加息路径分歧明显](https://www.cnbc.com/2026/12/30/prediction-market-traders-are-split-on-rate-outlook-for-2027.html) ⭐️ 7.0/10

预测市场交易员对美联储 2027 年利率路径看法不一：Kalshi 对全年累计加息 50 个基点的概率略低于三分之一，而美联储 FOMC 成员的中位预测是年内再加息两次、每次 25 个基点（0.25 个百分点）。

rss · CNBC Finance · 12月30日 19:47

**「背景」** 美联储在 2026 年 9 月和 12 月累计加息 50 个基点，将联邦基金利率目标区间推至 4%–4.25%；11 月个人消费支出价格指数（PCE）同比上涨 3.8%，仍高于 2%的目标。12 月 FOMC 会议纪要称几乎所有与会者认为基线情景下继续加息可能合适；CNBC 同时披露其与 Kalshi 存在客户获取和少数股权投资关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.federalreserve.gov/monetarypolicy/files/fomcminutes20261209.pdf">Minutes of the Federal Open Market Committee, December 8-9, 2026</a></li>

</ul>
</details>

**标签**: `#Federal Reserve policy`, `#interest-rate outlook`, `#inflation`, `#prediction markets`, `#2027 rate hikes`

---

<a id="item-finance-news-3"></a>
### [2027 年价值股相对成长股的轮动仍待确认](https://www.cnbc.com/2026/12/30/the-market-is-shifting-away-from-growth-stocks-heres-what-to-watch-in-2027.html) ⭐️ 7.0/10

CNBC Pro 撰稿人 Todd Gordon 表示，价值股在 2026 年第四季度一度领先成长股，但 Vanguard Morningstar 价值 ETF 与成长 ETF 之比已回落至 2024 年春季以来的下降趋势线，尚不能确认轮动会延续至 2027 年。他指出，10 年期美国国债收益率约 5%、通胀保值债实际收益率接近 2.9%，可能使投资者更不愿为遥远未来增长支付高价。

rss · CNBC Investing · 12月30日 18:00

**「背景」** 自 10 月 9 日以来，标普 500 的 11 个行业中有 10 个跑赢指数，科技行业是唯一例外；但指数同期下跌约 5%，部分行业只是跌幅较小，而科技股自 12 月中旬起又领涨反弹。

**标签**: `#asset allocation`, `#value vs. growth rotation`, `#US equity sectors`, `#Treasury yields`, `#portfolio concentration`

---

## 生活健康

<a id="item-health-life-1"></a>
### [结肠镜质量与结直肠癌风险：十年回顾性队列结果](https://medicalxpress.com/news/2026-12-patients-high-endoscopists-colorectal-cancer.html) ⭐️ 6.0/10

一项约十年随访的回顾性队列研究发现，接受由较高腺瘤检出率（ADR）内镜医师实施结肠镜的患者，后续结直肠癌发生风险显著较低。原报道未提供风险比、置信区间等效应量，无法量化具体降幅；这是观察性关联，不能单独证明选择高 ADR 医师会直接减少癌症。

rss · Medical Xpress · 12月30日 13:20

**「背景与局限」** 腺瘤检出率用于反映结肠镜发现癌前腺瘤的质量，减少漏诊理论上可能降低后续结直肠癌风险。检索到的补充报道显示，该队列纳入 137,289 名患者，并以 ADR 至少 25%作为较高检测水平；报道还指出研究仅覆盖一个医疗系统中的平均风险患者，因此结果仍不能证明因果。

**「行动建议」** 准备接受结肠镜筛查或复查时，可向医生或医疗机构了解 ADR 等质量指标，并在有条件时优先选择质量控制较好的服务；无论检查者表现如何，都应按当地指南完成应有的筛查和随访。高 ADR 与较低结直肠癌风险相关，但现有观察性证据不能保证个人一定获益，也不应成为延迟筛查的理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eurekalert.org/news-releases/1157069">Patients of high-performing endoscopists have lower ...</a></li>
<li><a href="https://imedic.health/en/health/news/colonoscopy-detection-rate-colorectal-cancer-risk">Colonoscopy quality linked to later colorectal cancer | iMedic</a></li>
<li><a href="https://thegoodnewsbrief.com/stories/higher-endoscopist-adenoma-detection-linked-to-lower-cancer-incidence-1bv45v4">Higher endoscopist adenoma detection linked to lower cancer ...</a></li>
<li><a href="https://www.researchgate.net/publication/361162008_Adenoma_Detection_Rate_and_Colorectal_Cancer_Prevention_by_Colonoscopy">Adenoma Detection Rate and Colorectal Cancer Prevention by...</a></li>
<li><a href="https://www.academia.edu/34551277/Adenoma_Detection_Rate_and_Risk_of_Colorectal_Cancer_and_Death">Adenoma Detection Rate and Risk of Colorectal Cancer and Death</a></li>
<li><a href="https://www.drozdogan.com/en/how-much-does-the-doctor-performing-colonoscopy-influence-colorectal-cancer-prevention/">Colonoscopy Quality and the Adenoma Detection Rate</a></li>

</ul>
</details>

**标签**: `#colorectal cancer screening`, `#colonoscopy quality`, `#adenoma detection rate`, `#observational study`

---

<a id="item-health-life-2"></a>
### [高强度间歇训练或可改善年轻人情绪与抑郁症状](https://medicalxpress.com/news/2026-12-high-intensity-young-adults-mood.html) ⭐️ 5.0/10

这则简短新闻以因果性措辞称，高强度间歇训练（HIIT）可改善年轻人的情绪，并减少愤怒、敌意、焦虑、悲伤及抑郁症状。但报道未说明研究设计、样本量、效应量、随访时间或训练方案，因此无法评估证据质量，也不能仅凭该简讯确认改善的实际幅度与因果效应。

rss · Medical Xpress · 12月30日 19:20

**「研究背景与局限」** 检索到的相关 BEER-HIIT 背景研究是一项为期 10 周、每周训练 2 天的受控人体试验：71 名 18 至 40 岁的健康年轻人被分至 5 组，包括 1 个不训练组和 4 个 HIIT 组，并以心率变异性作为生理观察指标。所给摘要未交代随机化方式、情绪量表结果、效应量或长期随访，因此只能说明研究框架，不能验证新闻所列各项心理结局的幅度和持续时间。

**「实际启示」** 对有规律运动习惯且身体条件允许的成年人，可把 HIIT 视为一种可能有利于情绪和抑郁症状的运动方式；由于报道没有公开具体强度、频率和效果大小，应按自身体能循序渐进，不必追求一开始就用最大强度。若抑郁症状持续、明显或影响生活，不要用运动或饮酒替代专业评估；报道本身也提醒，饮酒可能带来其他健康危害。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.frontiersin.org/journals/cardiovascular-medicine/articles/10.3389/fcvm.2026.1920023/full">Frontiers | Moderate alcohol intake and heart rate variability...</a></li>

</ul>
</details>

**标签**: `#high-intensity interval training`, `#mental health`, `#depression symptoms`, `#young adults`, `#alcohol caution`

---
{% endraw %}
