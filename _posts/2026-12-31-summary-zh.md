---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 178 条内容中筛选出 10 条重要资讯。

---

**AI 与开源工具**
1. [llama.cpp b13841：HY4 Flash 原生 DFly2 推测解码与批量草稿](#item-jerry-ai-1) ⭐️ 8.0/10
2. [llama.cpp b13844：Granite Docling V2 核心支持落地](#item-jerry-ai-2) ⭐️ 7.0/10
3. [llama.cpp b13842 优化 speculative decoding 的 yield 调度](#item-jerry-ai-3) ⭐️ 6.0/10
4. [llama.cpp b13815：Intel Xe2 Mesa 的 K-quant Vulkan 双行处理](#item-jerry-ai-4) ⭐️ 6.0/10

**理财与财经**
1. [12 月官方制造业 PMI 微升至 49.5](#item-finance-news-1) ⭐️ 8.0/10
2. [人民银行开展 9935 亿元隔夜逆回购，单日净投放 7820 亿元](#item-finance-news-2) ⭐️ 8.0/10
3. [美联储会议纪要：几乎所有官员支持加息，通胀上行风险仍高](#item-finance-news-3) ⭐️ 8.0/10

**生活健康**
1. [国家卫健委：常住人口 6 万人以上的县均能提供血透服务](#item-health-life-1) ⭐️ 7.0/10
2. [全国超 620 万名适龄女孩已接种 HPV 疫苗](#item-health-life-2) ⭐️ 7.0/10
3. [没睡够可能影响胰岛素敏感性：4 个方法减轻代谢负担](#item-health-life-3) ⭐️ 7.0/10

---

## AI 与开源工具

<a id="item-jerry-ai-1"></a>
### [llama.cpp b13841：HY4 Flash 原生 DFly2 推测解码与批量草稿](https://github.com/ggml-org/llama.cpp/releases/tag/b13841) ⭐️ 8.0/10

llama.cpp b13841 实际合入了面向 HY4 Flash 的原生 DFly2 speculative decoding：使用目标的 normalized state 与 sparse MLA rows 每块起草五个 token，并将临时块放在 target cache 之外，由现有 verifier 负责回滚。版本支持跨 slots 批量执行 HY4 Flash DFly2 草稿，同时解除 DFly2 与 AngelSlim layout 的耦合；draft 文件不再包含 context 或 KV cache headers，目标 K rows 和 rotation settings 改由 \`llama\_dfly\_inputs\` 传入。该版本还加入 HY4.1 Flash 的 DFly2.1 草稿路径：修正 logits 而非 hidden state，在前三个位置加入目标 hidden state，并从 anchor position 给出首个 proposal；\`convert\_hf\_to\_gguf.py\` 新增 \`--dfly\`，可导出 HY4 Flash 与 HY4.1 Flash 的 draft，gguf-py 同步整理了 DFly metadata/writer，并加入配对架构测试。

github · github-actions\[bot\] · 12月30日 19:45

**「前置背景」** 本次改动接入的是 llama.cpp 已有的 speculative decoding、verifier 回滚和多 slot 管线，重点不是发布新的模型权重，而是补齐 HY4 Flash 的原生草稿实现。HY4.1 Flash 走独立的 DFly2.1 草稿逻辑，HY4 Flash 则使用 DFly2；两者都需要配套的 draft 转换与架构测试。

**「本地部署影响」** 对本地推理工作流而言，sidecar draft 与 target context 的解耦、跨 slot 批处理，以及更完整的目标模型一致性检查，降低了将 HY4 Flash/HY4.1 Flash 接入推测解码的集成复杂度；发布页还提供 Linux/Windows 的 CUDA 12/13、Vulkan、Windows ROCm 和 CPU 构建包。发布内容没有给出 HY4 Flash、DFly2 draft 的模型大小、量化、VRAM 占用或 tokens/s 基准，因此目前不能据此确认是否适合 16GB 单卡或承诺加速，仍需按实际 GGUF、上下文长度和并发 slot 实测。

**标签**: `#llama.cpp`, `#speculative-decoding`, `#DFly2`, `#HY4 Flash`

---

<a id="item-jerry-ai-2"></a>
### [llama.cpp b13844：Granite Docling V2 核心支持落地](https://github.com/ggml-org/llama.cpp/releases/tag/b13844) ⭐️ 7.0/10

llama.cpp b13844 为 Granite Docling V2 500M/2B 合入 mtmd 核心支持，覆盖图像预处理、切片、视觉 token 排序、vision graph 和 deepstack 集成。最终运行路径保持 coarse-only：500M 每个 tile 使用 64 个 token（由 256 下调），2B 保留 2×2 shuffle；density router、fine route 和 MTP 执行均未启用。转换器仍会写入 checkpoint 中可用的 fine tensors，并保留 MTP/router tensors，供后续接入使用。同批还修复了 ggml HRX matmul 和 Metal fusion CI 失败，但发布说明没有给出量化格式、峰值显存、速度或端到端质量基准。

github · github-actions\[bot\] · 12月31日 00:04

**「背景」** 此前 llama.cpp issue \#33596 已提出为 Granite Docling V2 2B 增加原生支持，诉求是以轻量、量化方式在本地评估真实文档，包括一份 44 页测试文档。

**「实战影响」** 500M 与 2B 两档 compact VLM 为 16GB 单卡上的本地文档解析和视觉自动化提供了现实入口，发布包也包含 CUDA 12/13、Vulkan 等构建；但 b13844 的 llama.cpp 运行时目前固定走 coarse connector，不能把 density router、fine route 或 MTP 当作已启用功能。第三方上手文章声称 500M 在 DocLayNet 上可达 94.9% accuracy、18.5 pages/s，但这不是 b13844 的 llama.cpp 量化端到端基准；实际显存、速度和质量仍需结合量化格式、上下文长度及后端实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/issues/33596">Feature Request: Add Support for Granite Docling V 2 2B in llama.cpp...</a></li>
<li><a href="https://arxiv.org/pdf/2611.37727">Granite Docling V 2 : Technical Report</a></li>
<li><a href="https://dev.to/aairom/hands-on-with-ibm-granite-docling-v2-building-a-local-document-intelligence-studio-5f70">Hands-On with IBM Granite Docling V 2 : Building a Local Document ...</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#Granite Docling V2`, `#multimodal-models`, `#local-inference`, `#model-conversion`

---

<a id="item-jerry-ai-3"></a>
### [llama.cpp b13842 优化 speculative decoding 的 yield 调度](https://github.com/ggml-org/llama.cpp/releases/tag/b13842) ⭐️ 6.0/10

llama.cpp b13842 已发布一项 server 调度改动：speculative decoding 一轮中的三次 yield 不再无条件唤醒 worker；worker 会跨 yield 保持循环，在自身 condition variable 上等待，直到 yield 生效且有任务入队，yield 结束只等待当前正在运行的任务。该版本还加入 test-server-component 的 yield\_to\_queue 测试，覆盖 yield 中执行任务、yield 间投递任务、declined task 顺序、yield 结束、异常和终止路径。发布页附有 CPU、Vulkan、CUDA、SYCL、OpenVINO、ROCm 及移动端构建，但没有提供端到端延迟、吞吐量或提速幅度数据。

github · github-actions\[bot\] · 12月30日 20:01

**「改动背景」** 旧实现每次 yield 都会唤醒 worker，并在每次 yield 末尾等待它再次醒来并报告 idle，可能阻塞两次 decode 之间的主线程。本次修改仅涉及 server 调度与测试，不包含新模型权重或量化格式变更。

**「本地部署价值」** 对 16GB 单卡本地 llama-server 用户，这是运行时调度优化而非模型更新：它能减少 speculative decoding yield 之间的无效唤醒和主线程等待，但不会改变模型能否装入显存，实际端到端收益仍取决于模型、请求形态和并发负载。Linux 发布物提供 x64 CUDA 12.8/13.5、Vulkan 与 CPU 包，适合常见 NVIDIA 单卡部署；由于官方没有基准数据，应按本机 CUDA 驱动选择构建并自行压测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/releases">Releases · ggml-org/ llama . cpp · GitHub</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#speculative decoding`, `#local LLM`, `#server optimization`

---

<a id="item-jerry-ai-4"></a>
### [llama.cpp b13815：Intel Xe2 Mesa 的 K-quant Vulkan 双行处理](https://github.com/ggml-org/llama.cpp/releases/tag/b13815) ⭐️ 6.0/10

llama.cpp b13815 已发布一项面向 Intel Xe2 Mesa 的 Vulkan 后端改动：多列 K-quant MMVQ 改用双行处理，其中 Q6\_K 路径仅在列数不少于 4 时启用。该版本提供 Linux 与 Windows x64 的 Vulkan 预编译包，也包含 CUDA 12/13、CPU、OpenVINO、SYCL 和 ROCm 10.0 等构建。发布条目未提供速度、显存或 16GB GPU 基准，因此可确认的是代码和二进制包已发布，尚不能宣称具体加速幅度。

github · github-actions\[bot\] · 12月30日 10:31

**「背景」** 目标环境是使用 Mesa 的 Intel Xe2 Mesa 设备，并让 llama.cpp 走 Vulkan 后端的多列 K-quant MMVQ 路径。本次调整属于量化计算内核，不是新模型、量化格式或模型权重发布。

**「实际影响」** 对于 Intel Xe2 Mesa、Vulkan 与 K-quant 组合的本地量化推理用户，这项改动可能改善特定多列 MMVQ 路径的执行效率；但它不改变模型权重、KV cache 或显存需求，发布也未给出 tokens/s、延迟及 16GB GPU 成绩，不能据此推断 CUDA/ROCm 独显会加速或能装入更大的模型。现有 Vulkan 讨论仅征集带 git hash 和 Vulkan info 的 llama-bench 结果；另一篇博客所称 Intel Arc“最高 2×”针对 SYCL 下的 MXFP4 MoE 另一补丁（PR \#29809），不能当作 b13815 的性能结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/discussions/10879">Performance of llama . cpp with Vulkan · ggml-org llama . cpp ...</a></li>
<li><a href="https://runaihome.com/blog/intel-arc-llama-cpp-2x-speed-optimization-2026/">Intel Arc Just Got Up to 2x Faster in llama . cpp — If You Run the Right...</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#local-llm`, `#quantization`, `#Vulkan`, `#Intel-Xe2`

---

## 理财与财经

<a id="item-finance-news-1"></a>
### [12 月官方制造业 PMI 微升至 49.5](https://news.rthk.hk/rthk/ch/component/k2/1883486-20261231.htm) ⭐️ 8.0/10

国家统计局与物流和采购联合会公布，2026 年 12 月内地官方制造业采购经理指数（PMI）为 49.5，较 11 月上升 0.1 点并创近 3 个月新高，但仍低于 50 的扩张门槛；生产指数升至 51.2，新订单指数降至 49.3。

rss · RTHK 财经 · 12月31日 01:56

**「背景」** 官方制造业 PMI 以 50 为扩张与收缩分界，2026 年 11 月为 49.4，而 2025 年 12 月为 50.1，显示本次虽环比回升，景气水平仍未回到扩张区间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stats.gov.cn/sj/zxfb/202512/t20251231_1962218.html">2025 年 12 月 中 国 采 购 经 理 指 数 运 行 情 况 - 国 家 统 计 局</a></li>
<li><a href="https://www.news.cn/fortune/20261130/f80eb68d23444497ba9dc3eb2fd186ed/c.html">2026 年 11 月 中 国 采 购 经 理 指 数 运 行 情 况 -新华网</a></li>

</ul>
</details>

**标签**: `#中国制造业PMI`, `#官方宏观数据`, `#非制造业景气`, `#企业规模分化`

---

<a id="item-finance-news-2"></a>
### [人民银行开展 9935 亿元隔夜逆回购，单日净投放 7820 亿元](https://news.rthk.hk/rthk/ch/component/k2/1883484-20261231.htm) ⭐️ 8.0/10

人民银行 12 月 31 日开展 9935 亿元人民币隔夜逆回购，操作利率维持 1.25%，单日规模创 12 月 1 日以来最大；扣除到期量后，当日净投放 7820 亿元。

rss · RTHK 财经 · 12月31日 01:52

**「背景」** 人民银行于 11 月 2 日宣布将主要政策利率从 7 天期逆回购利率切换至隔夜逆回购利率，本次 1.25%的隔夜逆回购操作处于这一新框架下。

**「影响」** 这次净投放直接增加年末银行间市场的短期资金供给，影响资金面和短期利率预期，但不代表市场利率必然下行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.xinhuanet.com/fortune/20261102/3ce2357fbd0d4dcc981825f3b993f8f2/c.html">财经深一度丨主要政策利率“换锚”，隔夜逆回购利率缘何担重任</a></li>
<li><a href="https://news.qq.com/rain/a/20261231A06BCN00">央行开展9935亿元隔夜逆回购操作 利率1.25% 净投放7820亿元</a></li>
<li><a href="https://fe.10jqka.com.cn/20261231/c683458879.shtml">12月31日人民银行开展9935亿元隔夜逆回购操作</a></li>

</ul>
</details>

**标签**: `#中国人民银行`, `#公开市场操作`, `#逆回购`, `#流动性投放`

---

<a id="item-finance-news-3"></a>
### [美联储会议纪要：几乎所有官员支持加息，通胀上行风险仍高](https://news.rthk.hk/rthk/ch/component/k2/1883459-20261231.htm) ⭐️ 8.0/10

美联储 12 月政策会议纪要显示，几乎所有与会者都支持加息，认为通胀风险仍高且偏向上行；上次会议已一致投票加息 25 个基点，将联邦基金利率目标区间上调至 4.00%—4.25%。市场据此预计美联储 1 月再加息，并可能在 3 月或 4 月再次加息，但后两次加息时间属于市场预测。

rss · RTHK 财经 · 12月30日 21:28

**「背景」** 纪要称，多数与会者认为通胀回到 2%目标的进展已经停滞，价格压力近期还扩散到更多领域；官员同时将劳动力市场描述为稳定且接近充分就业，少数人警告过度加息可能令就业市场转弱。

**标签**: `#联储局政策`, `#加息路径`, `#通胀风险`, `#人民币与港股传导`

---

## 生活健康

<a id="item-health-life-1"></a>
### [国家卫健委：常住人口 6 万人以上的县均能提供血透服务](https://www.chinanews.com.cn/jk/2026/12-30/10757363.shtml) ⭐️ 7.0/10

国家卫生健康委在 12 月 30 日新闻发布会上介绍 2026 年为民服务实事进展时表示，全国范围内常住人口 6 万人以上的县均已能提供血液透析服务，县域血透服务的可及性进一步提高。现有报道正文只呈现记者关于偏远地区人员、设备和交通短板的提问，尚未列出具体保障措施、服务质量、费用及就医路径，因此不能据此判断各地服务水平和保障程度是否完全一致。

rss · 中新网健康 · 12月30日 09:07

**「发布会披露年度服务进展」** 此次发布会的主题是介绍“2026 年为民服务实事进展成效”，血液透析服务覆盖是记者关注的问题之一。偏远县域在人员、设备和交通条件方面存在困难，是推进血透服务下沉时需要解决的实际问题；具体落实情况仍应以完整发布会信息为准。

**「有需要的家庭可核实当地服务」** 需要血液透析的患者及家属可向当地县级医院或卫生健康部门核实是否具备血透服务，并通过转诊或定点就医渠道了解办理流程。若当地交通、人员和设备条件有限，也可一并咨询基层医院提供的转诊协助以及费用、报销政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nhc.gov.cn/xcs/c100122/202612/de8d0ad482e0430189fed33343fa486d.shtml">国家卫生健康委员会2026年12月30日新闻发布会文字实录</a></li>

</ul>
</details>

**标签**: `#国家卫健委`, `#血液透析`, `#县域医疗`, `#医疗服务可及性`

---

<a id="item-health-life-2"></a>
### [全国超 620 万名适龄女孩已接种 HPV 疫苗](https://www.chinanews.com.cn/jk/2026/12-30/10757361.shtml) ⭐️ 7.0/10

国家卫生健康委在 2026 年为民服务实事进展成效新闻发布会上表示，全国已有 620 多万名适龄女孩接种 HPV 疫苗，接种率超过 70%。通报未说明具体适龄范围、疫苗种类、接种剂次及后续安排，因此不能据此判断完成全程接种的比例。

rss · 中新网健康 · 12月30日 08:53

**「国家免疫规划稳步推进」** 这是我国推进国家免疫规划中 HPV 疫苗接种的进展：7 部门已将 HPV 疫苗纳入国家免疫规划，适龄女孩可免费接种，但推广仍需过程。官方此前曾通报超过 520 万名适龄女孩完成首剂接种；本次“620 多万名已接种”未明确是否完成全程，也未交代适龄范围和疫苗种类。

**「按当地安排咨询接种」** 符合当地接种条件的女孩，可向当地疾控部门或正规接种门诊查询免费接种时间、适用年龄和所需剂次；错过集中接种安排时，也应主动咨询能否补种。现有资料显示，纳入国家免疫规划的国产二价疫苗针对 HPV 16、18 型，其安全性和有效性已在十余个国家的儿童免疫规划中应用；具体疫苗选择及既往剂次应结合个人情况由接种医生判断，避免购买来源不明产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.nbd.com.cn/articles/2025-12-05/4169544.html">国 产九价 HPV ...</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/5182171545/134e1a99902002j8qs">直通部 委 ｜ 超 520 万 适 龄 女 孩 完成 HPV ...</a></li>
<li><a href="https://www.hzzx.gov.cn/cshz/content/2024-05/23/content_8733421_2.htm">HPV 疫 苗 十问十答 今年起浙江省将为所有 适 龄 女 性免费 接 种 二价 HPV ...</a></li>
<li><a href="https://m.163.com/dy/article/L7K8P3H70519DDQ2.html">免费 的 HPV 疫 苗 ，百人报名仅20人 接 种 |流感 疫 苗 |疾控_手机网易网</a></li>

</ul>
</details>

**标签**: `#国家卫健委`, `#HPV疫苗`, `#宫颈癌预防`, `#疫苗接种率`, `#中国公共卫生`

---

<a id="item-health-life-3"></a>
### [没睡够可能影响胰岛素敏感性：4 个方法减轻代谢负担](https://heho.com.tw/archives/391010) ⭐️ 7.0/10

一项 2022 年发表于《Sleep Medicine Reviews》的系统综述与荟萃分析纳入 21 项睡眠限制研究，结果提示睡眠限制会降低胰岛素敏感性；报道未提供合并效应量，因此下降幅度和个体差异仍无法从本文判断。文章同时强调，偶尔少睡并不等于必然患糖尿病，但长期睡眠不足和作息紊乱可能累积代谢负担，空腹血糖正常也不能单独排除胰岛素抵抗。

rss · Heho健康 · 12月30日 07:51

**「睡眠与血糖调节的关系」** 胰岛素既帮助肌肉摄取葡萄糖，也促使肝脏减少释放葡萄糖；当胰岛素敏感性下降时，身体可能需要增加胰岛素分泌来维持血糖稳定。睡眠时长不足、睡眠质量下降和昼夜错位均可能损害胰岛素敏感性相关指标；HOMA-IR 需由空腹血糖和胰岛素计算，常见参考值并非人人通用，解读时应结合年龄、性别及整体代谢风险。

**「没睡够后这样减轻负担」** 前一晚没睡够时，可把第一餐按“211 餐盘”搭配：1/2 蔬菜、1/4 优质蛋白、1/4 全谷杂粮，少吃精制淀粉和添加糖；起床后尽快接触自然光，夜间调暗灯光并减少睡前用手机，餐后散步 10—15 分钟，困倦时只在午后较早时段小睡约 20 分钟，避免日夜颠倒，并尽量恢复每晚至少 7 小时睡眠。若经常熬夜，同时出现腰围增加、血糖或甘油三酯偏高、脂肪肝等情况，应就医评估睡眠、饮食、体成分及代谢指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S1087079222000077">Effects of sleep manipulation on markers of insulin ...</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/35189549/">Effects of sleep manipulation on markers of insulin ... - PubMed</a></li>
<li><a href="https://www.mdcalc.com/calc/3120/homa-ir-homeostatic-model-assessment-insulin-resistance">HOMA - IR (Homeostatic Model Assessment for Insulin Resistance )...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4016563/">Insulin resistance (HOMA-IR) cut-off values and the metabolic ...</a></li>

</ul>
</details>

**标签**: `#睡眠不足`, `#胰岛素敏感性`, `#血糖管理`, `#211餐盘`, `#昼夜节律`

---
{% endraw %}
