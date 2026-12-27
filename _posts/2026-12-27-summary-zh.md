---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 53 条内容中筛选出 9 条重要资讯。

---

**AI 与开源工具**
1. [llama.cpp b13723：Vulkan 合并 KDA subgroup reduction](#item-jerry-ai-1) ⭐️ 7.0/10
2. [Show HN：MaxGramser 的 Home Assistant 触摸屏项目（ESPHome / LVGL）](#item-jerry-ai-2) ⭐️ 6.0/10
3. [Tencent 发布 Hy4.1 Flash：面向办公与 computer use 的开放权重模型](#item-jerry-ai-3) ⭐️ 6.0/10
4. [ProgramBench Pro 测试无源码克隆开源软件](#item-jerry-ai-4) ⭐️ 6.0/10
5. [Project Cale：Qwen3-35B 的 97% MoE 神经元剪枝实验](#item-jerry-ai-5) ⭐️ 6.0/10

**理财与财经**
1. [巴菲特遗产继续控制伯克希尔](#item-finance-news-1) ⭐️ 6.0/10
2. [年度现金赠与：19,000 美元免税额与附带条件](#item-finance-news-2) ⭐️ 6.0/10
3. [39 岁、3 万美元退休储蓄的追赶问题](#item-finance-news-3) ⭐️ 5.0/10

**生活健康**
1. [父母睡眠时长与子女后续睡眠相关](#item-health-life-1) ⭐️ 5.0/10

---

## AI 与开源工具

<a id="item-jerry-ai-1"></a>
### [llama.cpp b13723：Vulkan 合并 KDA subgroup reduction](https://github.com/ggml-org/llama.cpp/releases/tag/b13723) ⭐️ 7.0/10

llama.cpp b13723 已发布，核心改动是在 Vulkan 后端的 GATED\_DELTA\_NET 中，把每 token 的状态更新与注意力计算合并为一次 vec3 subgroup reduction（PR \#35618），并规避一个 NVIDIA 编译器性能问题；这是已随版本交付的代码。发布说明中的 KDA prefill op 基准显示，RTX 5090 从 150→90 μs、591→348 μs，RTX 4070 从 183→167 μs、581→450 μs，耗时约降低 9%–41%。端到端收益有限：Kimi-Linear-48B-A3B IQ1\_M 在 RTX 5090 上的 pp512 为 9607→9994 t/s、tg128 在噪声范围内，RTX 4070 两项均在 0.4% 内；Qwen3.6-35B-A3B 的每 token GATED\_DELTA\_NET 从 111→102 μs，tg128 同样在噪声范围内。

github · github-actions\[bot\] · 12月26日 18:47

**「技术背景」** 此前 Vulkan shader 需要串行完成 sum\(g\*s\*k\) 与 sum\(q\*s'\) 两次归约；新实现利用 sum\(q\*s'\) = sum\(g\*s\*q\) + delta\*sum\(k\*q\)，将三项合并为一次 vec3 reduction。coopmat shader 没有改动且仍不支持 KDA，因此 Kimi-Linear 的 prefill 继续使用这条 shader 路径。

**「实际影响」** 对使用 Vulkan 运行 Kimi-Linear、Qwen3.6 等 KDA 工作流的本地用户，该版本可降低 prefill 内核延迟，Windows x64 和 Linux x64/arm64 均提供 Vulkan 构建；但端到端提升通常只有几个百分点或落在噪声内，不能把 9%–41% 的 op 降幅等同于整轮吞吐提升。它不改变权重大小或显存占用，来源也未提供 16GB 显卡的内存与性能数据，因此不能据此断言某款模型必然适配 16GB。

**标签**: `#llama.cpp`, `#Vulkan`, `#GATED_DELTA_NET`, `#Kimi-Linear`, `#GPU optimization`

---

<a id="item-jerry-ai-2"></a>
### [Show HN：MaxGramser 的 Home Assistant 触摸屏项目（ESPHome / LVGL）](https://github.com/MaxGramser/homeassistant_espscreen) ⭐️ 6.0/10

MaxGramser 在 Show HN 发布 homeassistant\_espscreen，这是一个用 ESPHome/LVGL 搭建 Home Assistant 触摸屏界面的开源项目，作者同时向社区征询更优的替代方案。讨论中已有人指出该项目已更名为 Tessera。目前给出的证据只有项目简介与几条评论，缺少具体硬件清单、发布版本节奏和成熟度指标，因此无法据此判断其稳定性或刷写成功率。

hackernews · tuct · 12月26日 10:26 · [社区讨论](https://news.ycombinator.com/item?id=51059526)

**「仓库与版本背景」** 仓库页显示该项目现名 Tessera，主体为 Python，提供拖拽式界面编辑器，无需编写 YAML、也无需自建 MQTT broker，适配 2.8–10.1 英寸的 CYD、Guition、Waveshare 等 ESP32 面板（tool-1-3）。最新版本新增 10.1 英寸 Guition（ESP32-P4）支持，但作者明确说明该机型尚未经过自家验收测试：硬件在真实面板上完成了刷写与调试，屏幕自带软件在各板型上相同，但两者尚未在同一台设备上共同验证（tool-1-1）；上一版发布说明则记录有用户使用 10.1 英寸 Guition（ESP32-P4）、固件 0.76.0，通过 Wi-Fi 接管后页面与设置保持原样，全宽时钟显示无需重启（tool-1-2）。

**「实用价值与替代路线」** 对自托管 Home Assistant 用户，它的价值在于用廉价 ESP32 面板替代官方平板屏：仓库提供 10.1 英寸 Guition JC8012P 4A1 的 Home Assistant 平板底座（圆形底座 30 度倾斜、无需螺丝），并在 ESP32-P4 上支持实时摄像头、音乐与 Assist，每页可放 25 个磁贴（tool-2-2）。生态里也有并行替代：ESPHome-touch-display-mount 把 2.8 英寸 Cheap Yellow Display 改造成可倾斜的 HA 控制面板（tool-2-3），社区中还有人直接在 GUITION 4 英寸 480x480 ESP32-S3 上用 LVGL 做按钮面板与天气显示，完全不依赖 Home Assistant 本体（tool-2-1）。主要风险是新支持的 10.1 英寸机型尚未通过验收测试，实际体验取决于具体面板批次与刷写过程。

**「开发者实测反馈」** alias\_neo 用 Guition 4 英寸屏实测认为能用，但整个 UI 未遵循任何 UX 规范、细节有些偏差，他自己打的本地补丁每次更新都要重做，而更新又太频繁，导致它成了他 HA 部署里第一个不能无脑点更新就继续用的组件。simfoo 走另一条路：把旧 Samsung S 8.4 Wifi（2K 屏）刷上 LineageOS 后用 LVGL 实现完全自定义的 HA 界面，kiosk 模式取代原启动器，并用前置摄像头做移动侦测自动调暗屏幕，现挂在厨房墙上。kayodelycaon 推荐旧 iPhone 单应用模式方案（Apple Configurator 2 经 USB 设置，改网络前须先退出单应用模式）；另有评论对项目改名 Tessera 表示遗憾，名称与既有的 tesserae 项目撞车；HA 创始人 balloob 则强调其开源、数据归用户所有正是这类折腾得以成立的前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MaxGramser/homeassistant_espscreen">GitHub - MaxGramser/homeassistant_espscreen: Tessera ...</a></li>
<li><a href="https://github.com/MaxGramser/homeassistant_espscreen/releases">Releases · MaxGramser/homeassistant_espscreen · GitHub</a></li>
<li><a href="https://platform.beeknoee.com/github/MaxGramser/homeassistant_espscreen">MaxGramser/homeassistant_espscreen — GitHub repository | Beeknoee</a></li>
<li><a href="https://community.home-assistant.io/t/guition-4-480x480-esp32-s3-4848s040-smart-display-with-lvgl/729271">GUITION 4&quot; 480x480 ESP32-S3-4848S040 Smart Display with LVGL</a></li>
<li><a href="https://github.com/MaxGramser/homeassistant_espscreen">GitHub - MaxGramser/homeassistant_espscreen: Tessera: beautiful...</a></li>
<li><a href="https://github.com/akuehlewind/ESPHome-touch-display-mount">GitHub - akuehlewind/ESPHome-touch-display-mount: ESP32 Cheap ...</a></li>

</ul>
</details>

**标签**: `#home-assistant`, `#esphome`, `#lvgl`, `#touchscreen`, `#self-hosting`

---

<a id="item-jerry-ai-3"></a>
### [Tencent 发布 Hy4.1 Flash：面向办公与 computer use 的开放权重模型](https://the-decoder.com/tencent-claims-hy4-1-flash-nearly-matches-deepseek-on-office-work-for-far-less/) ⭐️ 6.0/10

Tencent 已发布 Hy4.1 Flash，这是一款面向办公任务与 computer use 的开放权重模型；报道转述的腾讯主张是，其办公任务表现接近 DeepSeek，而单任务成本显著更低。原报道未列出模型规模、量化方式、显存或速度需求、benchmark 方法、许可证以及权重仓库链接，因此“接近 DeepSeek”和“低成本”目前应视为厂商主张，尚不能视为经过独立验证的结论。

rss · The Decoder · 12月26日 09:48

**「背景」** Tencent 的 Hugging Face 页面已列出 \`tencent/Hy4.1-flash\`，并显示 \`tencent-hy-license\`、model card 与文件；OpenRouter 将其描述为具备 12B active parameters、约为旗舰 Hy4 四分之一规格的开放权重多模态推理模型，支持文本和图像输入、1M-token context，并可切换 reasoning。另有资料将其定位为面向日常办公、前端开发和 computer-use agents 的轻量 mixture-of-experts 模型。

**「影响」** 作为面向办公与 computer use 的开放权重模型，Hy4.1 Flash 被建议用于 deep research、文档处理、PowerPoint 生成、简单前端展示和 computer use，复杂的长周期软件工程则更适合 Hy4。转述的厂商 benchmark 显示其每任务成本约为 5 美分，而 DeepSeek V4.1-Flash-1214 接近 40 美分；OSWorld 2.1 得分则为 74.9%，低于 DeepSeek 的 83.3%，这些不是本地实测结果，而且缺少量化、总参数、显存和速度数据，因此尚不能确认它适合 16GB 单卡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>
<li><a href="https://openrouter.ai/tencent/hy4.1-flash:tee">Hy 4 . 1 flash (TEE) - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://mmlong818.github.io/ai-pulse/articles/tencent-hy41-flash-open-weights.html">Tencent open -sources Hy 4 . 1 Flash for faster agent work — Uncle Cat...</a></li>
<li><a href="https://www.arageek.com/en/tencents-hy4-1-flash-targets-office-work-at-a-fraction-of-deepseeks-cost">Tencent’s Hy4.1 Flash targets office work at a fraction of ...</a></li>
<li><a href="https://www.tencent.com/tencent-launches-hy4-flash-to-power-high-speed-cost-efficient-ai-deployment-for-everyday-workflows/">Tencent Launches Hy4 flash to Power High-Speed, Cost ...</a></li>
<li><a href="https://www.bpinfo.ca/en/news/2026-12-26-tencent-releases-hy-flash-open-office-model/">Tencent releases Hy4.1 Flash, a low-cost open-weight model ...</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#computer-use`, `#office-automation`, `#Tencent`

---

<a id="item-jerry-ai-4"></a>
### [ProgramBench Pro 测试无源码克隆开源软件](https://the-decoder.com/researchers-test-ai-agents-on-cloning-popular-open-source-software-without-source-code/) ⭐️ 6.0/10

ProgramBench Pro 让 11 个 AI 模型各自使用 8 小时，在不接触源代码的条件下重建 37 个开源应用；据 The Decoder 报道，Claude Sonnet 5.5 完成了 69% 的测试用例，平均每个应用成本 580 美元，GPT-6.1 Sol 表现接近，但平均成本仅为 38 美元。报道同时指出这些克隆仍会在细节上出错；当前材料没有提供可运行的基准代码、生成仓库或本地部署方式，因此这是一项已报道的测试结果，而不是已发布的开源代理实现。

rss · The Decoder · 12月26日 08:12

**「模型代际背景」** 参与测试的 Claude Sonnet 5.5 被模型目录列为 Claude Sonnet 5 的直接升级版，但现有材料未提供两代模型在 ProgramBench Pro 上的对照数据，因此不能把本次 69% 的成绩直接归因于代际升级。

**「对本地 AI 开发的实际意义」** 对 16GB 单卡本地 AI 装机者，这组数字更像云端代理的应用重建能力与调用成本参考，不能据此推断 Claude Sonnet 5.5 或 GPT-6.1 Sol 可在本地运行；报道也没有提供克隆产物、基准仓库或本地推理路径。ProgramBench Pro 瞄准了完整真实软件独立构建能力仍缺乏评测这一问题，并覆盖 Audacity、Zotero 和 Gitea 等项目，可用于比较自动化代理工作流，但细节缺陷以及两款领先模型每个应用 38–580 美元的成本，仍不足以证明其能够可靠替代成熟软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/anthropic/claude-sonnet-5.5">Claude Sonnet 5 . 5 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://arxiv.org/abs/2612.33947">[2612.33947] ProgramBench Pro: Can Coding Agents Rebuild Real ...</a></li>
<li><a href="https://creati.ai/ai-news/2026-12-26/ai-agents-put-to-the-test-cloning-open-source-apps-without-source-code/">AI Agents Put to the Test Cloning Open-Source Apps Without ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#software cloning`, `#developer tools`, `#agent benchmarks`, `#cost efficiency`

---

<a id="item-jerry-ai-5"></a>
### [Project Cale：Qwen3-35B 的 97% MoE 神经元剪枝实验](https://the-decoder.com/researchers-strip-97-of-neurons-from-alibabas-qwen-model-and-find-its-reasoning-core-still-intact/) ⭐️ 6.0/10

Project Cale 据报道在未重训的情况下移除了 Qwen3-35B 中 97% 的 MoE 神经元，留下一个约 3B 参数的“推理核心”。核心仍能解决逻辑题并使用工具，但损失了事实知识。报道未提供可运行权重、代码、16GB 显存占用或推理速度实测，因此目前属于研究结果，而非已经发布的本地模型。

rss · The Decoder · 12月26日 08:00

**「技术背景」** Project Cale 走的是直接删除 MoE 神经元且不做再训练的剪枝路线，保留能够执行推理与工具调用的子网络。其明确目标是把大模型能力带到笔记本电脑和智能手机等端侧设备。

**「本地部署影响」** 如果约 3B 参数核心后续以可下载权重和可复现运行时发布，其权重、显存与算力成本有望明显低于完整 Qwen3-35B，使 16GB 单卡上的本地逻辑任务和 agent 工具自动化更可行；但目前尚无实际 token/s 或峰值显存数据。由于事实知识被牺牲，它更适合作为推理与工具执行副引擎，而非完整问答模型。

**标签**: `#local-llm`, `#model-pruning`, `#MoE`, `#small-language-models`

---

## 理财与财经

<a id="item-finance-news-1"></a>
### [巴菲特遗产继续控制伯克希尔](https://www.cnbc.com/2026/12/26/buffetts-children-remain-in-control-at-berkshire-for-now.html) ⭐️ 6.0/10

美国证券交易委员会（SEC）文件显示，巴菲特遗产已成为伯克希尔·哈撒韦股份的所有者，控制 29.6%的总投票权；巴菲特的三名子女已获法院任命共同管理遗产，并按遗嘱在另有规定前共同投票和处置股份。

rss · CNBC Investing · 12月26日 13:52

**「背景」** 伯克希尔的 B 类股经济权益仅为 A 类股的 1/1,500，但投票权为 A 类股的 1/10,000，因此上述控制并非依靠多数经济所有权。公司自 1967 年以来未派发普通股股息，长期将利润留存用于回购或再投资。

**「影响」** 近 4,000 亿美元的现金和长期不派息立场可能促使部分股东要求伯克希尔开始派息；治理专家劳伦斯·坎宁安预计，针对该公司的激进行动更可能要数年才会出现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investopedia.com/ask/answers/021615/why-doesnt-berkshire-hathaway-pay-dividend.asp">Berkshire Hathaway&#x27;s Strategy: Reinvesting Instead of Dividends</a></li>
<li><a href="https://www.cnbc.com/2025/01/19/berkshire-hasnt-paid-a-dividend-in-60-years-could-that-ever-change.html">Berkshire hasn&#x27;t paid a dividend in 60 years — Could that ...</a></li>

</ul>
</details>

**标签**: `#Berkshire Hathaway`, `#corporate governance`, `#succession planning`, `#activist investors`, `#capital allocation`

---

<a id="item-finance-news-2"></a>
### [年度现金赠与：19,000 美元免税额与附带条件](https://www.marketwatch.com/story/gifting-19-000-tax-free-sounds-simple-until-family-expectations-and-strings-attached-get-in-the-way-fc0ad235?mod=mw_rss_topstories) ⭐️ 6.0/10

《MarketWatch》提醒，退休规划中的年度现金赠与虽可利用 19,000 美元的免税门槛，但受赠者的期待和赠与可能附带的条件会让安排并非真正“无条件”。

rss · MarketWatch Top Stories · 12月26日 17:56

**「背景」** 2026 年规则下，19,000 美元是每位受赠者对应的年度赠与免税额；发给非美国公民配偶的年度免税额为 194,000 美元，因此具体资格仍需按受赠人身份判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tool-lifes.com/compound/en/guide/gf-us-estate-tax-15m-gift-step-up-basis-studio/">US 2026 Federal Estate Tax ($15M / $30M), Annual Gift ... | Tool-Lifes</a></li>
<li><a href="https://www.irs.gov/businesses/small-businesses-self-employed/frequently-asked-questions-on-gift-taxes">Frequently asked questions on gift taxes | Internal Revenue Service</a></li>
<li><a href="https://www.growthcapital.ae/insights/us-citizens-in-the-uae-still-file-with-the-irs">US Citizens in the UAE: What Still Gets Filed with the IRS</a></li>

</ul>
</details>

**标签**: `#personal finance`, `#tax planning`, `#retirement planning`, `#cash gifting`

---

<a id="item-finance-news-3"></a>
### [39 岁、3 万美元退休储蓄的追赶问题](https://www.marketwatch.com/story/she-has-no-plans-for-marriage-my-daughter-39-earns-115-000-lives-rent-free-but-only-has-30-000-for-retirement-what-should-she-do-923c358a?mod=mw_rss_topstories) ⭐️ 5.0/10

《MarketWatch》专栏讨论一名 39 岁女性的退休储蓄缺口：她年薪 11.5 万美元、住房无需支付房租，却仅有 3 万美元退休资金，而雇主不提供任何退休计划。

rss · MarketWatch Top Stories · 12月26日 19:30

**「背景」** 这是《MarketWatch》理财专栏作者 Quentin Fottrell 回应的家长求助，核心问题是女儿还能通过哪些渠道补上退休储蓄缺口。

**「影响」** 她目前 39 岁，不符合 2027 年工作场所退休计划中 50 岁及以上才可使用的追加缴款条件；由于雇主没有退休计划，可用的个人渠道包括个人退休账户（IRA），美国国税局（IRS）将其与工作场所计划都列为退休缴款方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marketwatch.com/story/she-has-no-plans-for-marriage-my-daughter-39-earns-115-000-lives-rent-free-but-only-has-30-000-for-retirement-what-should-she-do-923c358a">My daughter, 39, earns $115,000, lives rent-free — and has ...</a></li>
<li><a href="https://www.marketwatch.com/author/quentin-fottrell">Latest from Quentin Fottrell - MarketWatch Top Stories Mom Says Her Daughter, 39, Earns $115,000 and Lives at Home ... The Moneyist - MarketWatch 39-Year-Old Earning $115,000 Lives Rent-Free With $30,000 ... Earning $115,000 With $30,000 Saved: Can a 39-Year-Old Catch ... My daughter, 37, earns $120K and lives with us rent-free but ...</a></li>
<li><a href="https://www.irs.gov/retirement-plans/plan-participant-employee/retirement-topics-ira-contribution-limits">Retirement topics - IRA contribution limits | Internal Revenue Service</a></li>
<li><a href="https://www.fidelity.com/learning-center/smart-money/401k-contribution-limits">401(k) contribution limits for 2026 and 2027 | Fidelity</a></li>

</ul>
</details>

**标签**: `#retirement planning`, `#employer benefits`, `#personal finance`, `#catch-up contributions`

---

## 生活健康

<a id="item-health-life-1"></a>
### [父母睡眠时长与子女后续睡眠相关](https://medicalxpress.com/news/2026-12-parents-children.html) ⭐️ 5.0/10

新闻摘要报道称，父母的睡眠时长可以预测子女日后的睡眠时长，提示亲子睡眠之间存在跨时间的关联。所给材料没有说明研究设计、样本量、随访时长或效应大小，因此无法判断其证据强度，也不能据此认定父母睡眠会直接导致孩子睡眠。

rss · Medical Xpress · 12月26日 13:00

**「家庭睡眠与情绪健康」** 睡眠问题、焦虑和抑郁常共同出现，亲属之间也可能共享这些困难，因此家庭评估不宜只关注单一症状。当前摘要没有测量具体机制，也未披露研究设计和关键效应量，尚不足以解释关联产生的原因或判断结果的稳健性。

**「家庭行动建议」** 可把父母与子女的睡眠时长、睡眠质量及焦虑或抑郁情绪一并记录，作为家庭健康随访线索；若困扰持续或相互影响，可咨询医生或睡眠、心理健康专业人员。后续评估显示亲子睡眠指标存在相互预测关系，但报道没有检验具体干预，不能把“父母多睡一些”说成已获证实能改善全家睡眠的办法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medicalxpress.com/news/2026-12-parents-children.html">How long parents sleep predicts how long their children later ...</a></li>
<li><a href="https://medicalxpress.com/news/2026-12-parents-children.html">How long parents sleep predicts how long their children later ...</a></li>
<li><a href="https://www.msn.com/en-us/news/other/how-long-parents-sleep-predicts-how-long-their-children-later-sleep-study-finds/ar-AA2kmT05">How long parents sleep predicts how long their children later ...</a></li>

</ul>
</details>

**标签**: `#sleep health`, `#parent-child sleep`, `#family health`, `#mental health`

---
{% endraw %}
