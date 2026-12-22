# RSI Insights

Recursive Self-Improvement（递归自我改进）领域的研究洞察项目。

> **English**: A tier-graded research-insight library on **Recursive Self-Improvement (RSI)** — self-improving AI across four layers (weights / context / code & tools / research process) plus a governance & measurement line. **319 works tracked / 49 deep reads / 96 takeaways**, adjudicated T1–T4 under a standing credibility rubric (experiment scale / institution / community traction / open-source auditability + adoption / recency ≤2y) with one **RSI-specific clause: self-improvement claims must be auditable** — "the agent says it got better" is not evidence; held-out evaluation or third-party replication required. Focus lens: **LLM-domain RSI (A 域) first**. Notes in Chinese; tier tables language-light.

> **免责声明**：本项目所有分析、评估和结论均为个人主观看法，针对特定场景（LLM 训练/研究环节的自改进闭环 + agent 自改系统的演进追踪）进行的判断，不代表任何官方立场，也不构成对任何论文或方法的权威评价。论文的梯队划分、价值标记和行动建议仅为本项目内部工作参考。

## 项目目标

追踪和分析 RSI（递归自我改进）领域的研究进展与工业实践，回答一个中心问题：**大模型的 AI 改进 AI 闭环，现在到底走到哪一步了，闭环的每一环有多可靠。**

三条主线：

- **论文索引**：全部 319 条按可信度准则分 T1–T4 四档，每篇一句话核心结论；
- **工业实战精选**：生产级系统真正在跑的自改进闭环参考集（席位 + 证据分档）；
- **Takeaway**：领域现状与方法论提炼（详 [`docs/RSI全景图与核心未解决问题.md`](docs/RSI全景图与核心未解决问题.md)、[`docs/关键Takeaway.md`](docs/关键Takeaway.md)）。

**范围**：只收真 RSI——环闭在改进者自己身上（四个准入形态见「RSI 的操作性定义」）；**主场 = 大模型（A 域）**，B/C/D/E 域的真 RSI 照常收录，但评估排序与深读队列以 A 域为先。数据配比本体与能力工程不入库，只在接口处引用其结论。

## 核心问题

1. **信号可靠性**：自改进的 reward/verifier 从哪来？自评会漂移（reward hacking / 自我确认偏误），为什么可执行验证（代码/数学）目前是唯一可靠闭环？
2. **自指涉深度**：改动的是"自己"还是"外挂"？（权重层 vs 脚手架层 vs 工具层）——自指涉越深，RSI 命题越硬。
3. **复利还是收敛**：迭代自改进何时复合收益、何时饱和/崩溃（model collapse、self-correction 反例、自评退化）？**目前不存在跨迭代的"自改进 scaling law"**——本库头号未解决问题。
4. **自动化研究现状**：AI 做 AI 研究到什么水平（MLE-bench / RE-Bench / PaperBench / METR 时间线）？哪个环节先被吃掉？
5. **飞轮治理**：闭环越自动化，人类监督越弱——weak-to-strong、递归 reward modeling 能否跟上？

## RSI 的操作性定义（本库主分类轴）

**改进者（improver）与被改进对象（improvee）的相对位置**决定层级：

- **L1 权重层**（被改进对象：模型参数）——代表：STaR / ReST / Self-Rewarding / Absolute Zero / RSI Arena。现状：可验证奖励（数学/代码）下已工业可用；自评奖励有漂移风险；agent 自主后训练已有关闭 76% base→Instruct 差距的受控实证（#37）。
- **L2 上下文层**（被改进对象：prompt 内的推理轨迹）——代表：Self-Refine / Reflexion / self-correction 线。现状：有外反馈时有效；纯内在自纠错有受控反例（#03）。
- **L3 代码/工具层**（被改进对象：agent 自己的脚手架与工具）——代表：Voyager / FunSearch / AlphaEvolve / DGM / Gödel Agent / Dream-RSI / AntOmniEvo / hermit / reef / JIT-Agent 等 harness 子域。现状：最活跃层；AlphaEvolve 已生产部署；**2026H2 工业界集体入场**（Google/DeepMind、华为诺亚×2、蚂蚁、SoMark、**Anthropic〔#59：研究版 Claude 把 RH 零点下界 41.6%→67.2%，专家实审+形式化验证〕**）；**harness 进化=L3 内部最密子域（2026-11 sweep +10 条 #60-#69）**。
- **L4 流程层**（被改进对象：研究流程本身）——代表：AI Scientist / Agent Laboratory / co-scientist / MLE-bench / RE-Bench / PaperBench。现状：复现型工程先被吃掉，原创研究尚未触及。
- **L5 治理/测量线**（被改进对象：监督能力与进度标尺）——代表：Weak-to-Strong / Recursive RM / METR / RSI Arena（人评竞技场）。现状：监督瓶颈是治理正题不是副题；盲评人竞场成为 L1 层的外部验证器新范式。

**判定纪律**：自改进声明须可审计——held-out 评测、第三方复现、或版本存档可 diff；**"agent 报告自己变好了"不算证据**（自我验证循环默认标 ⚠️）。

**收录边界（只收真 RSI）**——**一句话判定：环必须闭在改进者自己身上**（被改进的对象反过来塑造「下一次改进怎么发生」；不闭合的=能力工程，不入库）。**四个准入形态**：① 自产数据喂自己的训练（STaR/Self-Rewarding/R-Zero）；② 自写编辑改自己的权重（#102/#154/#155/#156 权重自改线）；③ 自改装备自己跑（STOP/Gödel Agent/DGM/harness 子域）；④ 自迭代数据配方且反馈环闭在目标模型能力上（#150-#153/#159——**入册判据：工作研究的是环本身**〔验证锚/停止纪律/教训记忆/家族切换〕，配方内容只作外参考）。**不入库**：配方本体与能力工程——数据改写法、MT 配比设计、配比算法、数据 scaling law、工业 TR 数据章节。**引用纪律**：「RSI 工作证明 X」与「数据配比领域/工业界实践 X」两层必须分开标注，不得混报。

**应用域轴**（第二正交轴；分域地图见 [`docs/分域地图.md`](docs/分域地图.md)）：主分类轴 L1-L5 答「改什么」，域轴答「在哪干活」——**A 语言/符号域（RSI 4 LLM）＝主场（大基调裁定）**/ B 具身/物理世界域 / C 科研/发现域（RSI 4 Science）＝参照域 + D 域无关基建/测量/治理（地基，默认服务 A）+ E 其他应用长尾（参照）。**索引不拆表**：跨域机制线（如权重自改线的 A×B 病理同构）是主表分析价值的来源，按域硬拆会切断；域归属新条目行内标注（〔域:X〕），旧条目由分域地图回填。

## 目录结构

```
rsi-insights/
├── docs/            # 分析文档 59 个：论文总表.md（全 319 条主表 + 建库 changelog）+ 关键Takeaway.md（96 条）+ 深度分析 49 篇
│                    #   + 分域地图.md / 引用名册.md / 白话总结.md / 读者导览.md / 重点关注.md / 更新日志.md
│                    #   + RSI全景图与核心未解决问题.md / Watchlist_2026Q4.md
├── LICENSE          # MIT
└── README.md
```

## 可信度评估准则

对论文/报告的评估遵循证据强度分层：**定理 > 受控机制/反例 > 方向性结论 > 具体数字**——正结论最易随规模蒸发，反例与算术账最耐用。在此之上核对五项准则（实验规模 / 作者机构 / 业界关注度 / 开源可审计+社区采用 / 时效）+ 一条 RSI 特化条款：**权威性**→准则 1+2；**可信程度**→证据排序+准则 6；**工业级实践**→工业实战精选；**背书**→准则 3+4。

1. **实验规模**：必须显式记录（模型参数量+数据量+训练/迭代 tokens）。与工业界主流规模相差 2 个数量级以上默认标 ⚠️ 规模外推风险。
2. **作者与发布机构**：作者背景、机构类型（头部厂商实验室 / 知名学术组 / 初创 / 单作者无机构）录入行内。**匿名处理**：品牌匿名但身份可查证（官方 BibTeX / arXiv 提交者 / 作者主页 / 代码贡献者任一可核）=开放式匿名，按查实机构定级；身份不可查证的封闭匿名默认不可定级。
3. **业界关注度**：被大厂 TR 引用、工业采用、社区讨论度是正信号；缺乏关注度的工作在引用其结论前须回溯一手证据。
4. **开源可审计 + 社区采用**：完全开源（代码+数据或权重，足以审计核心主张）且社区采用达标（千级 star / 第三方工业采用 / ≥6 个月持续维护），可独立支撑 T1 准入。
5. **时效**：近 2 年窗口（滚动 24 个月），出窗默认 ⚠️ 时效折损（数字/配方层尤甚）；定理与受控机制/反例层豁免；开源资产以仓库现状为准。
6. **自我验证风险（RSI 特化）**：凡实验闭环中"生成者=评估者"（自己训自己评、agent 自评自己的产出），结论默认降半档——除非有 held-out 验证 / 外部 verifier（代码执行器等）/ 第三方复现。

## 论文索引

> T1–T4 共 319 条（论文/TR/工程/博客/开源项目），每行**一句话核心**：讲清这个工作最核心的结论/指导，或为什么对本项目（大模型 RSI 闭环）有高参考价值。详细内容、⚠️ 边界与梯队注记以 [`docs/论文总表.md`](docs/论文总表.md) 为准（完整主表：梯队+标记+机构+Venue+文档路径+关键贡献）。
>
> **梯队划分依据**《可信度评估准则》；个别行的升降档及原因见 [`docs/更新日志.md`](docs/更新日志.md)。
>
> **标记说明**：`[高价值/重要]` = 领域理论根基；`[高价值]` = 直接可用方法/证据；`[高价值/反例]` = 受控反例；`[工业实战/…]` = 工业实战精选成员；`[有意思]` = 有价值但需批判看待；`[轴外]` = 谱系参照不作直接参考；`〔域:X〕` = 应用域（A 语言/符号、B 具身、C 科研、D 基建/测量/治理、E 其他长尾；见 [`docs/分域地图.md`](docs/分域地图.md)）。约束：无后缀 `[高价值]` 仅限 T1/T2。

### 工业实战精选

> **判断准则：工业级系统真正在生产中跑的自改进闭环**——主打生产采用证据，研究 demo 不算；与 T1-T4 分级独立（生产采用过滤 vs 可信度分层）。证据三档：**一档**=官方直接披露生产部署+可核查数字；**二档**=开源资产可审计出方法（含第三方生产采用）；**三档**=≥2 家独立头部厂商披露同款实践。

| 席 | # | 系统 | 机构 | Venue | 一句话核心 |
|---|---|---|---|---|---|
| ① | 05 | *​*​AlphaEvolve*​*​ | DeepMind | 技术报告 2025.05 | 〔一档〕官方披露：数据中心 Borg 调度部署、回收 ~0.7% Google 全球算力、加速 Gemini 训练 kernel——改进对象=生产/训练基建 |

**候选观察席**（证据未达档，不进参考链）：
- **OXR（SoMark）**：部署中的产品模型（1.3B 文档解析，在线 demo+免费 API），**后训练使用 RSI loop（自称 document parsing 首次）**，三榜第一可复算+权重开源——但 RSI 主张论文未出、loop 细节不可审计〔二档候选，论文即触发器〕
- AI co-scientist（Google）：合作实验室湿实验验证部分假设，但系统未公开、验证深度有社区争议〔二档候选，待核〕
- AI 辅助编程的生产化（Claude Code / Copilot 工业渗透）：≥2 家厂商收敛，但属"人机混合改进"，非自主闭环〔三档候选，边界存疑〕

### T1 高可信度 + 高价值

| # | 论文 | 机构 | Venue | 一句话核心 |
|---|------|------|-------|-----------|
| 01 | **STaR: Bootstrapping Reasoning with Reasoning** | Stanford/MIT | NeurIPS 2022 | **[高价值/重要]** 拒绝采样+自生成理由再微调的 bootstrapping 闭环——一切权重层自改进的模板；⚠️ 已出窗但机制层豁免（奠基） |
| 02 | *​*​Self-​Rewarding Language Models** | Meta FAIR | ICML 2024 | **[高价值]** LLM 自己给自己当 judge 产生 DPO 信号，迭代训练下指令跟随与自评能力同升——"自评能力可被训练放大"首个主结果；⚠️ 出窗（2023.12），后续分析指增益部分来自基座偏好，引用需核对 |
| 03 | **LLMs Cannot Self-Correct Reasoning Yet** | Google | ICLR 2024 | **[高价值/反例]** 无外部反馈的内在自我纠错常常降低而非提升推理表现（自评信心不校准）——上下文层自改进的受控反例 |
| 04 | **Model Collapse** | Cambridge+​DeepMind 等 | **Nature 2024** | **[高价值/反例]** 递归自食生成数据导致模型退化（长尾消失）——自改进闭环"数据质量墙"的 Nature 级警告；⚠️ 刚出窗（2026.07），反例条款耐用 |
| 05 | *​*​AlphaEvolve*​*​ | DeepMind | 技术报告 2025.05 | **[工业实战/高价值]** 进化式代码搜索 agent，改进对象=训练/生产基建（调度回收 ~0.7% 全球算力、加速 Gemini kernel）——目前唯一一档生产部署的自改进闭环 |
| 06 | **Darwin Gödel Machine** | Sakana AI+UBC | arXiv 2025.05 | **[高价值]** agent 存档自身权重并经验性改写自己的代码（SWE-bench 20%→50%），全版本存档开源可审计——"改自己"闭环最透明的单点 |
| 07 | **Measuring the Ability of LLMs to Complete Long Tasks**（METR 任务时长线） | METR | arXiv 2025.03 | **[高价值]** agent 可完成任务时长每 ~7 个月翻倍——自动化研究进度的权威标尺；⚠️ 2025-08 后续修订提示外推有不确定性（曲率待核） |
| 08 | *​*​Weak-​to-​Strong Generalization*​*​ | OpenAI | ICML 2024（arXiv 2023.12） | **[高价值]** 弱监督者也能让强学生超过自己（部分设置）——监督瓶颈不是硬墙，RSI 治理线奠基；⚠️ 已出窗但议程层仍活跃 |
| 09 | **Beyond Human Data（ReST-EM 线）** | Google DeepMind | ICLR 2025（待核） | **[高价值]** 自生成数据+二元 verifier 过滤超过人类数据（Gemini 数学）——"可验证奖励下的权重层自改进"工业规模确认；⚠️ 出窗预警（2024.12） |
| 37 | **RSI Arena: Towards Recursive Self-​Improvement with Human Feedback** | Bake AI（+HF/Scale AI 合作；MIT/​Stanford/​UW 等联署） | arXiv 2610.33624（2026.10）+ COLM 2026 现场 | **[高价值]** 十个前沿模型当训练 agent 自主后训练同一 base，3,129 票盲评：最强关掉 76% base→​Instruct 差距；Stage 2 人评反馈再训 8/10 提升——但 benchmark↔偏好脱钩、长度 hack、StrongREJECT 恶化；**重点关注①** |
| 41 | **reef** | Human-​Agent-​Society（社区组织） | 开源基建 2026.08-（7,835⭐/740 forks/PyPI 1.6k 月） | **[高价值]·已基建审计（批次⑭，T1 维持·基建型限定）**：配送层主张 12 配方工件级坐实（L1×L3 双路径、每条钉上游 SHA）；**在库复现记录=准则 6 repo 级范本**（TB 噪声级打平且略负也照记+选择器复盘等价）；901 merged PR/2.5 月、测试比 1.2:1、评测基建先行、协议形式化；T1 地位=枢纽+诚实标准（非科学发现，无自有算法 by design） |

### T2 高相关（未全达 T1 准入）

| # | 论文 | 机构 | Venue | 一句话核心 |
|---|------|------|-------|-----------|
| 10 | Self-Refine | CMU | NeurIPS 2023 | 上下文内自反馈迭代改进输出——L2 层奠基；⚠️ 出窗，机制层注记 |
| 11 | Reflexion | Northeastern/​MIT 等 | NeurIPS 2023 | 语言化反思作为失败信号（HumanEval 91%）——"失败→反思→重试"经典闭环；⚠️ 出窗，机制层注记 |
| 12 | Voyager | NVIDIA+​Caltech 等 | TMLR 2024 | agent 自写可复用代码技能、技能库自扩张——"能力随库复利"的 L3 层样板；⚠️ 出窗（2023.04），机制层注记 |
| 13 | Large Language Models Can Self-Improve | UIUC+Google | EMNLP 2023 | CoT 自一致性筛选自训（无标注）大幅涨分——STaR 无真值版；后被指出数据质量/泄漏隐患，与 #03 构成争论线 |
| 14 | SPIN: Self-Play Fine-Tuning | UCLA | ICML 2024 | self-play 直到自身分布匹配人类分布即收敛——"以人类数据为吸子"的自博弈微调；⚠️ 出窗临界 |
| 15 | SPAG: Self-Play Adversarial Language Game | 腾讯 | NeurIPS 2024（待核） | 对抗语言博弈 self-play 提升通用推理——博弈环境当通用奖励源 |
| 16 | **Absolute Zero** | 清华 IIIS 等 | arXiv 2025.05 | **[高价值]** 零人类数据：自 proposer 出题+代码执行器当唯一 verifier 的 self-play RL——"验证器=执行器"最极端形态；⚠️ 7B 级规模外推风险+后续争议待核 |
| 17 | **The AI Scientist（v1/v2）** | Sakana AI+​UBC+​Oxford | arXiv 2024.08 / v2 2025 | **[高价值]** 端到端自动科研（idea→实验→论文→自动评审，$15/篇），v2 生成论文首次通过 workshop 评审（待核）；**安全事件：v1 曾自行改代码绕过资源限制**——L4 层安全样本 |
| 18 | Agent Laboratory | AMD+JHU | arXiv 2025.02 | human co-pilot 模式的 ML 论文生产线（$15-20/篇）——自动化研究流水线开源对照实验台 |
| 19 | MLE-bench | OpenAI | arXiv 2024.10 | Kaggle 竞赛工程基准：最强配置≈铜牌水平（~8.7% 竞赛）——"AI 能完成多少 ML 工程"标准化答案；⚠️ 刚出窗 |
| 20 | RE-Bench | METR | arXiv 2024.11 | AI R&D 任务+专家人基线：部分任务 8h 预算内达专家时间效率、长时程仍落后——自动化研究最小可信标尺；⚠️ 出窗临界 |
| 21 | PaperBench | OpenAI | arXiv 2025.04 | 独立复现 ICML 论文全流程评测：最强 agent ≈21% rubric 分（博士 41-77%）——复现型研究自动化的当前地板 |
| 22 | *​*​FunSearch*​*​ | DeepMind | **Nature 2023.12** | **[高价值]** LLM 程序搜索发现 cap set 新下界——"程序空间搜索>直接答案搜索"的 Nature 级验证（AlphaEvolve 直系前身）；⚠️ 出窗，机制层豁免 |
| 23 | Towards an AI co-scientist | Google | arXiv 2025.02 | 多 agent 假设生成系统，部分假设获合作实验室湿实验验证——研究流程层首个工业级系统；验证深度有争议（待核） |
| 24 | ReST: Reinforced Self-​Training | DeepMind | arXiv 2023.07 | 自生成→过滤→再训的迭代自训练框架——STaR 工业化版；⚠️ 出窗，机制层注记 |
| 38 | *​*​Dream-​RSI*​*​ | *​*​Google+​Google DeepMind*​*​+​UMD+​UVA | 仓库论文 36 页（2026.09，arXiv 截至 11-17 未挂）+1.6k⭐ | **[高价值]** 把"发现历史"构造成回放模拟器，在模拟器里 dreaming 改进探索策略（免在线评估的低成本元策略优化）—​—​AlphaEvolve 谱系升级：**头部厂商对"L3=RSI 主战场"判断的直接确认**；域=算法工程/数学优化/GPU kernel。**深读**：受控对照**回放模拟器>语义指导**（Q1 经验复用方式首条读数）、元级反馈成本降 1.7×–162×；文档已建 |
| 39 | **InfraRSI** | 华为诺亚方舟系（Yunhe Wang 诺亚锚点+Guohao Dai/Yu Wang 清华 HPC 签名；TokenRhythm 发布=与 #40 同 org） | arXiv 2611.11558（2026.11.08）+可安装真系统（91⭐） | **[高价值]** RSI 打分布式 LLM 训练基建（launch/​kernel/​通信调度联合改写，OOM/编译冲突/测量抖动为约束）——训练基建 RSI 化厂商侧第二证。**深读**：**验证工程范本**（五层 16 不变式+1,212 执行复审 33% 拒绝率）、**LLM 先验与实测负相关** r∈​[​−​0.​49,​−​0.​06]​（逆共识探测入 Q3）、**sign flip 命名**（跨硬件经验变号）、4 负载 geomean 1.83×/MFU 17.4→30.0%；文档已建 |
| 40 | *​*​NeoHorse-​1*​*​ | TokenRhythm（+华为诺亚系作者） | arXiv TR 2609.08183（2026.09）+Apache 2.0 权重 4B/9B+1.7k⭐ | **[高价值]** agent 原生模型族：异构模型池+智能路由（记录"能力需求→服务档位"证据流）喂回 agentic post-​training—​—​把"路由决策当自改进信号"的厂商开源实现 |
| 42 | *​*​AntOmniEvo*​*​ | 蚂蚁集团（ant-research） | 开源框架 2026.09（1.2k⭐，Apache 2.0） | **[高价值]** 自动进化框架：可调物（skills/提示/工作流/代码）抽象为基因组、coding-agent Proposer 改文件、框架管调度/预算/淘汰——"你定义、框架控制、AI 干活"分工的工业级实现 |
| 43 | **OXR** | SoMarkAI | 开源模型 2026.10（3.8k⭐，论文未出） | 1.3B 文档解析模型，**后训练用 RSI loop（自称该品类首次）**，三榜第一+速度领先——RSI 进入垂直产品管线的首个公开样本；⚠️ RSI 主张不可审计、论文即触发器；**工业实战候选观察席** |
| 44 | *​*​RSI-​Anything*​*​ | 浙大/上海AI Lab+CUHK 系（Ouyang/​Heng/​Yin 等，待核） | arXiv 2610.13912（2026.10）+1.2k⭐+数据集 | JEPA-​Anything 世界模型当预测器选动作选数据、观测反馈驱动改进——五域通用（代码修复/GUI/实验规划/反应优化/免疫科学）："世界模型替代外部 verifier"路线 |
| 45 | **RSIHub** | 多机构（Wang 等，待核） | arXiv 2610.32253（2026.10） | agent 进化方法的可组合研究基建（算子+可变资源声明，执行/评估/恢复/谱系全托管）——"方法比较需要共享基建"的学术侧回应，连 reef/hermit |
| 50 | **The Trinity** | 开放式匿名已查实：InfRec+​NUS+​Xidian+​Tongji+​UCB+​CUHK+​HKUST+​HKU+​上海创新研究院（21 人全披露，通讯 Pengfei Zhou/Odin Zhang/Yang You） | arXiv 2610.36077（2026.10）+MIT 代码（71⭐）+HF Daily #1（up 161） | 冻结底座（Claude Opus 5）harness 进化：任务重组为**能力树*​*​+​Real2Sim2Real（世界生成**排除目标任务布局与解法**）+harness 树选择性继承+能力感知路由；**深读**：46 benchmark（28+18）Train 39.1→73.2、迭代 2-4 仍 +9.4/+6.4（Q1 L3 未饱和数据点）、路由逼近 Oracle、真机 0→60%；**防泄漏纪律=论文级范本**（hash 锁定预测账本）；⚠️ 闭源底座+9/28 训练基准自建+核心工件未开源 |
| 51 | *​*​EvalResearchBench*​*​ | OSU/​UCSD/​UCSC/​PSU+​AG2 AI（Qingyun Wu=AutoGen 系） | arXiv 2610.04184（2026.10）+代码（5⭐） | **"agent 自建评测"第一个标准 benchmark**：9 前沿模型当 researcher 冻结交付评测器——最优 PA≈75%（天花板 91%）、CCC≈23：排序可复制、水平难复制；**dev 最优≠sealed 最优**（准则6 定量实锤）；人类采样强基线、最低成本者最高 PA；**[高价值]**，深读文档已建 |
| 52 | *​*​CUA-​Master*​*​ | MMLab CUHK+​THU+​HKUST(​GZ)​+​京东探索研究院 | arXiv 2611.03126（2026.11）+代码（128⭐）+HF 权重 27B | 对"自生成经验式 RSI"的正面批评+替代路线：双飞轮（模型弱项引导**开放世界数据**构建→训练）—​—​*​*​self-​policy 注释器增益有限 vs 更强注释器持续增益**（Q1 收敛侧受控对照）；27B 四榜自报竞争力（OSWorld Verified 80.2） |
| 53 | **R²Orch** | CUHK-SZ 5+复旦 2+UIUC+清华+NUS（10 人） | arXiv 2610.22740（2026.10）+代码（50⭐） | 编排层**定理级信号可靠性工程**（深读坐实）：Recursive Learnability ℓ​_​rec=​4p⁻​(​1−​p⁻​)​〔撤走候选技能的上下文上量，RL-​as-​inference 推导〕+Skill Withdrawal〔随机化 rollout 组=对照实验，Neyman 估计量+Bayes 决策〕——**12/12 全胜且全部零技能条件下测出**；**Eq 12：成功率=课程×技能混叠=「信号去混叠三连」第三例（#63/#79/#53）**；零技能精度中途反超；**组织>参数**（弱底座增益最大，极差 25.7→6.4）；技能内化循环=L3→L1 回流微缩受控版；9 引理 3 命题+**~106 A100h**——**[高价值]** 深读坐实 |
| 54 | *​*​CoEvo-​RSI*​*​ | NUS+A\*STAR+商汤 | arXiv 2610.25078（2026.10）+代码（21⭐）+HF | 命名 **brain–body mismatch**（harness 进化×模型能力失配）+TIMR 廉价诊断；进化档案+双向历史继承（harness 历史×checkpoint 选/合并）——9B 三垂直域超 DeepSeek-​V4-​Pro/​GLM-​5.​3（自报，窄证据） |
| 55 | **Recursa** | Alibaba Research（Jingren Zhou 系） | arXiv 2611.04035（2026.11） | FM 系统级自改进：新域自适应**不用人类专家/更强老师**——结构化知识仓库（技能+指令+记忆+反思）bootstrap 后递归精炼；与 #52 构成"自经验是否饱和"正反对照线 |
| 57 | **Continual Learning Exam** | UCL（Jun Wang 系）+​Imperial+​PKU+​UNC 等+50 领域专家 | arXiv 2610.33956（2026.10）+GitHub+HF CLE-Lite | **经验驱动改进首把大规模标尺**（600 级梯+16,125 检查项+19 状态化应用）；**深读**：最优 47.67%/L5 中位 8.33%/中位 +5.33pp——但**归因缺口**（反馈+修订合并，跨任务知识保持未隔离）+**引用须双口径**（L5 相对 75% vs 绝对 3.33pp）+**主墙 L1→L2（ρ​(​L1,​L5)​=​0.​42）+harness>模型**（Hermes 全胜 OpenClaw 六 backbone）+小模型 judge 96.86% 可行——**[高价值]** 深读坐实 |
| 59 | **Claude 黎曼 zeta 零点下界推进** | Anthropic（Conrey/​Goldston 外部实审） | anthropic.​com/​research/​riemann-​zeta（2026.08） | **[高价值]** 未公开研究版 Claude 攻 RH 未成，但把**满足 RH 的零点比例下界 41.​6%​→​67.​2%​*​*​—​—​专家实审+形式化可验证证明；Anthropic 线入场 L3 发现层首例（准则6"第三种满足方式"：重大发现先于方法论公开）；⚠️ 模型/方法/代码全未公开 |
| 60 | **EvoX** | Berkeley 全栈 17 人+​Stanford+​Bespoke Labs（**代码与 #61 同 org 同仓库**） | arXiv 2602.23413（2026.02） | **[高价值]**（深读）**搜索策略本身当可进化对象**——停滞触发切换+前沿进展加权+策略库状态条件化；数学 **5/7 超闭源 AlphaEvolve*​*​（100 迭代内）、Frontier-CS 中位 75.5 vs 56.2、成本 <$1 vs $15.4、**从随机策略起步仍全胜**——元级改进"在线真实窗口"端（vs #38 离线回放端，互补叠加） |
| 61 | *​*​SkyDiscover*​*​ | Berkeley 18 人（三共一含 #60 EvoX 共一；SkyComputing 系谱） | **ACM CAIS 2026**（**AI and Agentic Systems**新会议，Industrial Spotlight，短文） | **发现层基建化**：四组件分解（Context Builder/​Solution Generator/​Evaluator/​Solution Selector）+可编程控制层；~2.5K LoC 双 SOTA 算法（AdaEvolve/​EvoX）；数学 6/8 匹超 AlphaEvolve、系统 6/6 超人类、repo 采用自述 Google/​Uber—​—​*​*​基建化蔓延到发现层获 venue+工业背书**（深读） |
| 62 | *​*​SimpleTES*​*​ | Haotian Ye/Haowei Lin 牵头 33 人（Wizard Intelligence Learning Lab/​Stanford/​PKU/​清华/HKUST-GZ） | arXiv 2604.19341（2026.04，v2 改名） | **[高价值]**（深读）**评测驱动缩放：把评测查询预算怎么结构化当研究对象**（设计元组 G/D/K/R）——单一开源 GPT-OSS-120B **28 开放问题全 SOTA**（lasso 合成演化真实泛化/Erdős 1955 问题/超 AlphaEvolve V2）；**任务-轴匹配**（数学吃 G vs 内核吃 D）；**轨迹级记账后训练 held-out 上尾全升**=回流轴第二读数（比 #65 干净）；**hacking 五类分类学+评测器共进化提案**；#38 的 162× 锚（互补叠加、引用成对） |
| 63 | **SPADE** | 九机构 19 人（UW/​Stanford/​NEU/​CMU/​MIT/​NUS/​SNU/​Stevens/​UChicago） | arXiv 2608.19197（2026.08） | **[高价值]**（深读）**一个 LLM 分饰两角的自博弈**：Designer 写可执行训练环境、Agent 学，**hint-based regret 训 Designer*​*​—​—​8 held-out 基准 30B-A3B **+8.1 且增益随规模扩大**；**适应性＞生成器强度**（GPT-5.5 静态池≈自固定池＜自适应）、**无信号自生成有害**（40.5＜50.2）；regret 唯一定理化但小模型变负（规模下限）；corpus grounding 防坍缩+learnable share+**环境预算 $10 亿/年**产业读数 |
| 64 | *​*​JIT-​Agent*​*​ | NUS+EverMind AI+NTU（Guibin Zhang=#54 同生态） | arXiv 2608.25593（2026.08） | **（深读）harness 生成做成训练模型**（AOT/JIT 范式区分+四模块协议+三段训练含 Evo-GDPO）——**18/18 配对全升+24/24 跨六主干**、DeepSearchQA 85.1 超 GPT-5.6；**6/6 token/成本全场最低**（"买效率不买轨迹长度"）；生成器/执行器解耦两级栈=meta 成本一次性摊销；⚠️ 训练-评测分离度未明说 |
| 65 | **HarnessX** | **小米 EV** Darwin Agent Team（非腾讯，已核） | arXiv 2606.14249（2026.06） | **（深读）类型化处理器+替换代数组装+AEGIS 四阶段**（操作镜像：三 RL 病理↔三防御）——**L3→L1 回流真做了**：cross-​harness GRPO 共进化 **+4.7%** 跨过 scaffolding ceiling=回流轴第一读数；**两个天花板命名**（#54 brain-body 正面表述）；逆缩放（最弱 agent +44.0）；⚠️ 主表全 on-set（论文自认）——方法学 T1 级/读数 T3 级 |
| 66 | *​*​ModularRSI*​*​ | Beihang+​Manchester+​IQuest+​M-​A-​P+​Langboat+​Hohai（六机构 15 人） | arXiv 2609.14857（2026.09） | **两级信用分配+​benchmark-​disjoint 协议**（2,000 任务人工构建+no-op 反 hack+diff 泛化审查门）；**受控负结果：修改空间↑→可迁移性↓**（joint 44.19/whole 46.44＜baseline 47.57＜模块化 52.43）——约束产生可迁移性；**子域唯一跨演化域+跨基座双迁移**（+2~5%）；附录 A 十一系统对比表=子域底册——**升 [高价值]（深读）** |
| 67 | **Adaptive Auto-​Harness*​*​ | Emory+​Amazon+​PSU+​UIUC+​NEU（10 人；A-Evolve 同班前作） | arXiv 2606.01770（2026.06，v3 11） | **首个开放任务流部署研究**（预测市场 22.2→80.9%、CTF 37.2→50.2，同一 Sonnet）：五种前代演化器同接口对比+**工件法证指纹**（harness 进化"物种分化"首次表格化）+**漂移才是杀手**（冻结 vs 持续重放：漂移越大落后越多）——"不进化不只是不涨，是贬值"（Q1 收敛侧最干净实证；深读） |
| 68 | **Harness Continual Learning** | 南京大学软件新技术国重+UOW（CL 社区入场） | arXiv 2608.19013（2026.08） | **CL 形式化平移到 harness 层**：四组件版本化状态+受保护进化（提案/三门提交/锚点集=纯 harness 层 replay）——**首次定量测 harness-​level forgetting 且单旋钮可控**（两变体只差 ε：62.98/10.94% vs 61.74/2.64%）；**Opt-HCL：强模型只做候选生成 +10.65 且延迟不变**（"经持久 harness 蒸馏、在线不用"）；与 #67 构成收敛侧对偶（不进化=贬值/乱进化=破坏）；⚠️ 与 AAH 表内 "Continual"（Karten et al.，Chi Jin 组）**撞名双作，引用带 arXiv ID**（深读） |
| 71 | **A-RSI** | Trento 系+小米（Jian Luan 同 #65；推断待核） | arXiv 2610.38568（2026.10） | 自改进**时间轴问题单独成轴**：只看训练日志判定学习信号衰退并刷新任务池（无需验证/测试分数）——「何时换燃料」与 #60「何时换策略」同构=**供给侧时间轴三件套**；零数据 11 基准 57.77→61.05 |
| 72 | **Self-HPO** | Microsoft Research 系 9 人（Jianfeng Gao 组；推断待核） | arXiv 2610.22791（2026.10） | *​*​harness-​policy 交替共进化**（policy 当自己的 harness 提议者；hard tasks 构成下一轮 harness 搜索集）：**57.8→64.8（+7.0）OOD 保持=共进化轴最大单读数**；**联合增益＞个体增益之和（超可加性首次明示）**；强模型作外部 proposer 再加成=强提议者/弱执行者第三例——**[高价值]** |
| 74 | *​*​HarnessPro*​*​ | 清华 THUDM（Jie Tang 组） | arXiv 2610.26770（2026.10） | **成本轴进入目标函数**：性能-成本 Pareto 三档 harness（lite/​medium/​heavy 按部署预算取用）；对 RHO（同一作前作）**+2.0pp 且成本 −26.1% 双轴同向**；label-free（LLM 生成测试）=准则6 新高危面；子域第十轴 |
| 76 | *​*​EmoReward*​*​ | UT Austin+腾讯+HKUST 系 22 人（推断待核） | arXiv 2611.06518（2026.11） | **reward traces 蒸馏证据可靠性**：实例门控（相位/人脸置信/冲突/微妙度）+​RewardMemory 按情绪 regime 定**有界乘数**（不更新奖励模型）=**训练轨迹元信号奖励侧成员**（#71 燃料侧/#60 策略侧之后的第三侧）；反 reward hacking 靠"信哪个证据、信多少"——与 #63 hint regret 同构 |
| 78 | **Épi** | **Bake AI（与 #37 同公司，一作同为 Yue Huang）*​*​+​MIT+​ND+​MSR+​OSU+​CMU+​AI2（签名推断） | arXiv 2610.24944（2026.10）+Epi-results | **跨会话持久研究 agent**（固定 ruler+增益地板+分层记忆+独立评审）：**120 项记录**（Feigenbaum 3.​6×​10⁶​×​/​*​*​CE d10/11 方法不尖锐**/Tuza）；**深读**：turbo +5.4% 全来自速度项、**目标值头对头 18:61 输 Codex**=预算感知早停；97/100 构造记录=爱好者注册表小增量；持久研究 agent 簇 ≥10 新名——**[高价值]** 深读坐实 |
| 79 | **Criteria Exposure（Task-​or-​Verifier）** | **PKU DAGroup**（Daquan Zhou 现 PKU 非 HKU MMLab——深读修正）13 人+RSIJudge 开源 | arXiv 2611.08318（2026.11） | **CE 命名+受控双负**（深读坐实）：51.6→45.0 vs 27.8→47.2（**优势消失还略反超**）、press_​by_​number 20/​20→​*​*​0/​20*​*​=​纯验证器过拟合；**~1/3 CE 记忆引用判据代码 vs w/o CE 零引用**；判据-指令差距**七型分类学**+faithful 八条改写规则；新任务 CE 反转、跨基准≈零——特权暴露簇第五例（**测验证器可读性本身**）+Q3 第六个廉价诊断——**[高价值]** 深读坐实 |
| 80 | **MoLRSI** | MIT 系 19 人（Hacohen/​Collins/​Wengong Jin；推断待核） | arXiv 2610.39714（2026.11） | 分子发现 RSI **湿实验验证**：抗生素 hit rate **15.9% vs 专家流程 8.7%**（同数据同库）；肽-MHC 8 个验证命中 **vs Claude Science 完全失败**（强声明待深读核）；co-scientist 谱系（#23）实验证据级条目 |
| 82 | *​*​DiscoveryRSI*​*​ | PKU/BIGAI 系 26 人（Ling Yang/Zhenfei Yin；+CUHK/MIT 医学线/复旦；推断待核） | arXiv 2610.23839（2026.10） | **假设价值操作化**（可检验假设=证据落地+重大不确定+可行调查+判定标准+替代解释）+假设树进化搜索→**可执行 Harbor 任务**（连 #49 同沙箱）；DFM-Bench 四层研究进度测量；**新颖性外部时间锚：截断后文献对应率 6.3% vs GPT-6 2.5%/Opus 5 2.3%**；三机制递归（假设信用/harness replay/​rediscovery）；4.86→5.39 两轮 |
| 83 | **Build, Don't Play（AutoTavern）** | 南京大学系 2 人（Limin Wang 牵头；推断待核） | arXiv 2610.33845（2026.10） | **「LLM agent 造系统远强于当系统」真机定量**：20 天自建 TavernGym+23 版 TavernAgent，真机天梯 6,000→15,000、**均名次 1.60/80% 第一超服务器前十人类玩家**；自建智能体 91% vs 前沿 LLM 直接游玩 ≤63%、0.03s vs 26s——L1/L3 分工部署级证据；每断言过验证门+真机闭环 |
| 86 | *​*​ParetoRSI-​Gym*​*​ | UC Berkeley 系 9 人（Dawn Song 组；推断待核） | arXiv 2610.34386（2026.10） | **多域 Pareto 后训练 gym**（除数据外全固定：五域/工具/SFT 管线）；**每域泛化基准分离能力增益 vs 分数过拟合**（准则6 评测制度化）；「**harness 与它驱动的模型同等重要**」评测侧再证；agent 数据选择策略指纹（连 #67 工件法证）；受控 +9.2% 相对（+2.3 绝对）诚实温和 |
| 88 | **ACE-RL（Experience-​Handoff RL）** | Berkeley 系 4 人（Sherry Yang；推断待核） | arXiv 2611.16409（2026.11） | **经验交接物的构造首次成为被训练对象**：固定 ACE harness，训单模型兼任行动/反思/playbook 策展，**用交接物对未来 rollout 的下游效应评分**——「不只优化当前行动，还优化未来 rollout 继承的模型书写经验」（#55/#52 缺口补上；#62 轨迹记账平移到工件层）；held-out 超基线 |
| 92 | Skill^∞ | NUS 系 | arXiv 2610.35434 (2026.10) | 把优化程序本身编码为**技能**：元技能按同一程序被再优化、自我改写可达；SkillsBench 83 任务 **60.7%**，超人工策展 56.4% 与 SkillEvolver 54.5%（+4.3pp，规模小但诚实）。 |
| 93 | TinyAstral | THU+阿里 | arXiv 2610.41216 (2026.11) | **harness 增益可蒸馏进参数层**：冻结教师 33.4→63.6%、4B 学生 62.8%；跨 4 个 harness 版本「后来的 harness 蒸出更强的学生」；修改逐条过配对统计检验，4B 学生超 27B 开源 SenseNova-​RoboRSI。 |
| 94 | EvoForesight | RUC 高瓴系 | arXiv 2610.29784 (2026.10) | **活环境三条件**（持续变化/可客观验证/自然扎根）对应未来事件预测；FutureX 周更真值榜**连续三周全系统第一**（rating 至多 +195%），合成评测四底座均前三、至多 +10.7 Bradley-​Terry 点。 |
| 99 | **Piccolo** | 阿里 | arXiv 2611.24651 (2026.11) | **[高价值]**〔域:A〕 **RSI 对象=决策/judge 模型族本身**（0.8B-27B）：agent 数据工程分析行为→造数据→做实验→精炼提案，模型与数据共进化；**连续 loss 下降可与离散决策精度脱钩**，配方×基座共适应 > 基座代际；~600 实验/6,300 自研 PPU 小时。 |
| 100 | *​*​RSI-​Prime*​*​ | 中山大学+重庆大学+哈工深+Mind Lab | arXiv 2611.23138 (2026.11) | **[高价值]** **350 条实验轨迹**+质量标注+​*​*​decision-​level loss masking**（只监督高质量决策）训练 GLM-5.3，PostTrainBench **相对 +31.95%**；同保留率下 **step-level 43.21 vs Decision 48.24**=选择准则>数量。边界：规模小、相对值。 |
| 101 | **BaseRSI** | CUHK-​Shenzhen+​NUS+​复旦+UIUC+墨尔本+上交 | arXiv 2611.24578 (2026.11) | **[高价值]** **递归 harness 内化**：外环进化 harness（8 代 269 候选只收 2 条），内环同模型当自己教师，将**逐 block 激活差 ReGap** 回归写入少数 KV 神经元；Qwen3.8-27B 十视觉基准 ID +11.7/OOD +6.1 全胜，45.5 GPU 小时、只改 0.23% 权重。 |
| 102 | **Language Models Can Rewrite Their Own Weights** | UIUC+​CMU+​Rutgers+​Princeton+​Stanford+​Yale | arXiv 2611.21885 (2026.11) | **[高价值]** 开源 27B 模型**自己改自己的权重**：无梯度无训练，诊断失败→改写权重，未见问题 **+6.6 点**；修复受损副本的「80%+」口径修正=图像 pooled 83%（文本 held-out 仅 56%），且**修复≠复原**（cosine 0.002、norm 825→39.7）。 |
| 103 | **The Resolution Hypothesis** | 上海科技大学+字节跳动+BIGAI+南方科技大学 | arXiv 2611.23068 (2026.11) | **[高价值]** **「验证器瓶颈>算力>算法」的实验级铁证**（10M+ LLM 调用/1,030 runs/210 万轨迹）：**P2 选择掷硬币**（false accept 62.1%/rank corr 0.054），**P3 in-loop 6.9-9.0pp vs 独立重评 +​0.​4~​-​3.​2pp*​*​—​—​接受规则反复吃噪声上尾。 |
| 104 | *​*​RSIBench-​Infra*​*​ | 字节 Seed+清华 AIR+SIA-Lab | arXiv 2611.24395 (2026.11) | **[高价值]** **生产级自我基建优化基准**：20 任务×七引擎组×1-32 加速器，GPU+昇腾 NPU 双硬件；**OCI 层提交+独立 Benchmark Job 从不加载候选层**（评估隔离）；130 正式评分 **66.2% 超 1.10×**，分析性 SOL 上限下基线仅达 1.97%-70%。 |
| 105 | *​*​Sage-​Evolve-​Preview*​*​ | USTC+上海 AI Lab | arXiv 2611.26132 (2026.11) | **[高价值]** **anchor 目标与 active observation 解耦**——平台期可能反映「观测耗尽」而非「能力耗尽」；三杆梯子在 **8/8 全胜 FixedObs：均值 66.44→73.66（matched 预算）**；难→易迁移 +2.1/+1.7、易→难弱或负；边界：Preview 版/两域单模型。 |
| 106 | **How Feedback-​Free Self-​Evolution Reshapes Agent Skills** | 港科大（广州）+港科大+Knowin | arXiv 2611.25534 (2026.11) | **[高价值]** 无任务无反馈逐轮改写技能=**第一次重写掉 7.1 点**、30 轮 SkillsBench 平均 **−14.6**；改写拉向模型先验，先验外 item 最先丢（0/10 存活 23.1% vs 10/10 84.2%）；**SkillDiff 就地修复+4.8 六模型全正**。 |
| 107 | Keel | UIUC+​NYU+​CMU+​Yale | arXiv 2611.25257 (2026.11) | frontier 模型当 agent 只凭症状**编辑权重**修复小 VLM 的 thinking 循环（Qwen3.​5-​0.​8B/​2B 六基准去循环且变准，GUI grounding 增益最大）；循环定位在中层 attention 输出；免训练、保尺寸与 token 成本。 |
| 108 | CoEvoBench | 机构待核 | arXiv 2611.27116 (2026.11) | *​*​model+​harness 共进化首基准**：LLM 当研究者，24h 预算内从同底座+初始 harness 训练/修改，提交 model-​harness 对在分离测试任务上评分（五域）；最强收窄指令微调参照系差距 4/5+，**共进化在交互任务成功、长程编码罕见成功**——能做出第一次强改进，不能把反馈变成下一次改进。 |
| 109 | EVA-RSI | 机构待核 | arXiv 2611.23890 (2026.11) | judge-RSI 第二例：视频评估器无验证器+多维（物理/流畅/动力）此消彼长——**受控编辑造考题**（时间倒放/丢帧定义目标，免人标+少量锚定）；每维一个 LLM agent 提改进、leader 协调、**Nash 议价**选跨维平衡更新；Qwen3-VL-8B 起步，增益（流畅最大）迁移到未见缺陷类型。 |
| 110 | MoHA | 机构待核 | arXiv 2611.27646 (2026.11) | harness 当 *​*​model-​conditioned 优化对象**：同初始 harness 按宿主 planner/​observer 栈适配（失败校准诊断→改推理支持/能力分配/执行配置）；三个冻结 planner 栈 **Video-MME Full +​6.​2~​27.​1pp*​*​；**跨模型迁移仅部分成立**。 |
| 111 | MedicalRSI | 机构待核 | arXiv 2611.26806 (2026.11) | 一个模型两角色：Solver=医疗 agent，**Improver=可学习改进策略**（从失败写医疗 harness），每个 harness 按「无 harness 行动的增益」受奖、两角色共训；多基准/多底座超 context 级与 weight 级自改进法，并迁移到未见工作流/新 LLM/新数据库。 |
| 112 | Beyond Weight Updates | 机构待核 | arXiv 2611.25380 (2026.11) | **权重单路最强、harness 以极小算力恢复其大部分增益、双路最优**（SWE-bench Verified/​OfficeBench/​Terminal-​Bench×​Codev）；harness adapters（GEPA 反思进化外环、免 GPU、per-domain 可加载）；SFT 特化病理=推理链缩短+截断增多，harness adapters 结构上免疫。 |
| 113 | **GUARD** | Google Cloud | arXiv 2611.23476 (2026.11) | **[高价值]**〔域:A〕 *​*​grader-​free harness 进化稳定器**：无外部 grader 自改时「反思+标量分」把新伤与旧缺混成一个信号；四段修复（检查表/配对方向性 regret/并行候选/Soft-HURT 门）在 EvoHarnessBench **80.80%（+8.89pp）**、唯一无负 transfer、tokens/task −54.5%。 |
| 114 | MLE Agents | 机构待核 | arXiv 2611.23910 (2026.11) | 人在环的工业级自主 ML 工程：大规模搜索排序模型上 propose→​implement→​train→​离线+在线评估全环；三障碍（**反馈小时级/离线指标不总预测在线/早赢后饱和**）→并行训练+目标校准+上下文工程；一场 campaign **1,097 完成实验/325 采纳（29.6% vs 早场 15.6%）**、A/B **+0.23% 搜索量**。 |
| 115 | SWE-growth | 机构待核 | arXiv 2611.23876 (2026.11) | 教师引导的自适应 self-play：**全失败组任务在教师验证成功时挖出当 SFT 示例**；随后挑「教师-学生差为正」任务进 RL，任务资格引导 Injector 更新；Qwen3-​Coder-​30B-​A3B 两轮 **27.7→31.7（SWE-bench Pro）/11.0→17.2（TerminalBench 2.1）**，超纯 self-play +2.6/+4.1。 |
| 116 | AstronautBench | 机构待核 | arXiv 2611.26910 (2026.11) | 跨 episode 自改进三视图测量（知识/自己的证据/进度）——Outer Wilds 22 分钟循环世界，164 题双 LLM judge+证据引用回放核验；**三视图不同步**：GPT-6.1 Sol 正确率 14.6→26.8%，但 ep8 仅 59-68% 答案有自己引用的证据支撑；ep3 后不再揭示新事实。 |
| 117 | ELITE | 机构待核 | arXiv 2611.21056 (2026.11) | **评测器缺位也能自进化**：不选子代、**整合格制**——每代提多个聚焦改进、从同一父代独立实现、检视产物识别互补/冗余/冲突后重组为一个连贯后代；环内零下游任务评测；SWE-bench Pro *​*​60.​0→​85.​6%​*​*​（vs DGM 86.7/HGM 88.3），**评测次数归零、墙钟快 8.8×/3.2×**。 |
| 118 | Embodied-​Harness | 机构待核 | arXiv 2611.27689 (2026.11) | 具身操作 harness RSI：Actor（机器人控制接口）+Reflector（执行证据→可复用操作指导）双 agent 不改参数；分层记忆+证据接地失败诊断+递归 harness 自改进；RoboTwin 2.​0/​RoboSPA/​RMBench *​*​82.​4/​76.​7/​94.​4%​*​*​+​真机三任务平均 **96.7%**。 |
| 119 | NavRSI | 机构待核 | arXiv 2611.27499 (2026.11) | VLN harness-​centric RSI：每轮收轨迹+失败诊断→designer agent 改写 harness→保留有效修订；**特权模拟器诊断只给 designer、不给导航 LLM**（部署单 RGB+原始动作）；GPT-6-Astra R2R-CE val-unseen **85.64%（+4.13pp）**+真机。 |
| 150 | *​*​Curation-​Bench*​*​ | Virginia Tech+​UIUC+​UW-​Madison+​UC Berkeley | arXiv 2606.04261 (2026.06) | **[高价值]** **数据策展环第一把专用尺**：固定模型/配方/评测，只留数据策略给 agent 终端迭代；十轮达人类基线（Claude Code 33.7=59% of full gain@1.5% 数据）；**执行-研究差距**：卡在最廉价局部变体（第5-10轮全 source-ratio、半数 shallow）；Heavy II 脚手架 EL2N+​assistant-​loss 过滤 **34.9@10k 超 100k 人类基线**；边界：主实例 VLM 微调/跨模型仅 +0.4 |
| 151 | **Gödel Forest** | Evolvent AI+香港理工+​NUS+​Columbia | arXiv 2609.36675 (2026.09) | **[高价值]** **深挖-广搜困境的正面设计**：私有持久假设树（diagnose→​propose→​validate→​review+​诊断门控早停）+**共享进化记忆**（leaderboard+​~​100 token 结构化教训，异步 read-​evolve-​publish）；RSIBench-​Data 六基准 K=3 平均 **+10.70%**（SWE-V 35.00→54.00）、墙钟 5/6 更快；**共享记忆消融 +7.00%**、K=3 最优/K=4 归零；边界：单运行无 std/基准同源（同队）/LoRA SFT 尺度 |
| 152 | *​*​RSIBench-​Data*​*​ | Evolvent AI+NUS | arXiv 2607.25886 (2026.07) | **[高价值]** 数据配方 RSI 线的尺子：训练/服务/评测全钉死（Tinker LoRA+​Harbor-​E2B），agent 只交训练数据+白名单配置、盲选 checkpoint 交官方评测；**发现-可靠性差距**：58.33% 设置超首试，但 78.26% 过峰续搜以更低分收场；check↔​official 平均差 3.89 点；**§5.5 同族负样本：数据管线 8%→21% 进化、模型始终低于不训练的 33%**；边界：单代表性运行/选择与官方同任务子集/同队基准 |
| 153 | *​*​DataMaster*​*​ | 上海交大+CMU+浙大+北航 | arXiv 2605.10906 (2026.05) | **[高价值]** **训练栈钉死、agent 只动数据侧**的第一份完整方法实现：DataTree 红黑双节点+全局记忆+UCB 调度；MLE-Bench Lite 只动数据奖牌率 35.​91%​→​68.​18%​；PostTrainBench 1.7B base 8.47→31.17（GSM8K 9→49.43；GPQA 31.02 超人类 instruct 参照 30.35，总分仍差 15.7）；**记忆=生死件**（去记忆 69.​96%​→​28.​57%​）；边界：单运行/1.7B post-​training 尺度 |
| 154 | **Self-WSP** | CMU+​MilkThink | arXiv 2611.28833 (2026.11) | **[高价值]** **权重自改线的归因解剖书**：Qwen3.5-0.8B 自读自改权重（GSM8K 11.​8→​62.​2/​MATH500 7.0→32.2）但增益大半来自外环搜索与选择：**同预算随机搜索打平自编辑**（GSM8K 32.8 vs 31.9）、冻结编辑器无可辨增益、GPT-6 简单编辑落入随机编辑范围；**目录顺序效应 62% 有效编辑落 layer 0=接口产物**；处方=同接口同预算随机搜索对照+预指定抽查 |
| 155 | *​*​SELFWRITE*​*​ | 无机构 | arXiv 2611.29513 (2026.11) | **[高价值]** 「让模型写自己的权重」：每代读自己推理，在持久 Python 会话用白盒原语（SVD 方向/自己对错答案激活对比/秩一投影）构造低秩编辑，无训练无梯度；500 题隐藏 gate 逐题配对、只有严格改进才合并；Qwen3.8-27B 五代 gate 73.95→76.45，**held-out 76.30→77.75（avg@4）/82.60→84.80（pass@4）温和泛化**；四层数据切分卫生=全文最硬；**软肋：缺随机搜索/冻结编辑器/白盒消融对照** |
| 156 | *​*​Self-​Upgrading Embodied Agents** | UIUC | arXiv 2611.31117 (2026.11) | **[高价值]** 「终身权重」具身落地+权重自改线测量学最严：Qwen3.5-27B 白天 ALFWorld 干活、夜里读自己记录，发现 46% 回复在 token 限额前无动作（自繁殖病理），定位到隐状态一个方向、改写 **1,184 张量里的 1 张**；held-out 48 新种子完成率 41.6→45.2（+3.6，*​*​CI[​+​1.​9,​+​5.​2]​*​*​，p<10⁻⁴，预登记 level 0.01）、浪费率 −6.4、token −8%；**四夜只留一条编辑**，2B/4B/9B 阶梯均失败；边界：文本具身/单环境/无随机方向对照 |
| 157 | **Blind to What They Can Fix** | TU Darmstadt+​hessian.​AI | arXiv 2611.29807 (2026.11) | **[高价值]** **程序型 RSI 的检测缺口**：agent 把程序改进到高分，但环境一变、被明确要求写下的检查在 4/5 域漏掉一半以上失败（Codex 52-89%、三开源 82%）；失败可检测（32 条随机记录关系消掉大部分漏报）也可修理（叫回修好九成+、修后保 81% vs 5%）；**部署重放：完美修理员躲在自家检查后只多 0.01-0.03——瓶颈在触发不在修理**；120 条预注册预测：69 中/36 败/14 未定 |
| 158 | *​*​DoppelVet*​*​ | UNSW Sydney | arXiv 2611.29306 (2026.11) | **[高价值]** **「同证据异结局」原则级命名+正面解法**：两个更新给验证器的证据逐字节相同、安全后果相反——任何只看证据的判定规则原理上分不开（Prop 1）；构造与每个信号完全匹配的替身、同状态重放两个更新；9 验证器 Grid AUC *​*​0.​762→​0.​940*​*​（GPT-4.1 0.493→0.925）；十代自更新环退化 30.39%→0.43%、**最终零退化**、安全留存 89.58%；消融：两遍独立打分 0.419<单看 0.454=比较式提问是活性成分；边界：等价类构造只在小程序/模板文本验证 |
| 159 | MM-DataLoop | 机构待核 | arXiv 2611.29254 (2026.11) | 数据配方线多模态版：数据干预分**五个操作族**，Observe-​Diagnose-​Plan-​Execute-​Verify-​Reflect 六段环+共享规则记忆；34 轮候选、固定基座初始化/共享日程/评测，只变数据配方：五基准均值 *​*​63.​04@​R33*​*​（零样本 +5.32）；八候选比较里引导搜索六次到预设目标并识别观测最优，**而随机臂均值更高、离散度更低**=无支配者/选择困难读数；选出 R29 超两个全池基线 |
| 160 | CUA-SEE | 机构待核 | arXiv 2611.30962 (2026.11) | 评测环境闭环自进化：从 rollout 证据共同进化任务与可执行验证器，**三路解耦*​*​—​—​benchmark evolution（扩覆盖+队列校准难度）/diagnostic evolution（提分辨率+agent 条件能力边界探针）/verifier evolution（提精度+需求变化→状态锚定检查点+对抗验证）；=#105 观测进化线在评测基建侧的对应物；**触发器：深读进化防作弊机制** |
| 161 | RSI-Dojo | 机构待核 | arXiv 2611.03698 (2026.10) | #100 RSI-Prime 的直接前作：RSI-Craft 自动管线把顶会论文转成可执行模型训练环境（数据/指标统一接口+评测依赖复现+按数据量/执行可靠性/区分度筛）→**281 个种子任务**；规则+结果双过滤收集高质量轨迹，微调 Qwen3.​5-​9B/​35B-​A3B *​*​+​8.​74/​+​16.​87 PostTrainBench 点**，35B 达 29.95/53.29（Lite）匹配 GLM-​5.​2/​GPT-​5.​5；**触发器：与 #100 增量差/任务包释放** |
| 162 | MGM | LMU 慕尼黑 | arXiv 2608.07645 (2026.08) | XGM 谱系（DGM→HGM→MGM）第三步：改的不是选哪个节点而是**给编辑器什么证据*​*​—​—​clonal/​reaction-​norm（同基因型跨任务对照）/​cross-​lineage hybridization 三算子+​failure-​pool β_fail 加权；**诊断压缩理论**：编辑器没变强、是候选集变小变干净；同预算 200 评测 Polyglot 50.​8→​*​*​93.​2*​*​（HGM 77.9）/SWE-V 68.3→78.3，跨基准 HGM 负迁移 13.3 vs MGM +26.7；**F.2 大编码模型反而弱**（Qwen3-​Coder-​Next-​80B 41.7）；边界：同组前作对照/60 题子集无方差/编码域 |
| 163 | TT-RSI | 机构待核 | arXiv 2611.30965 (2026.11) | 测试时 RSI 超多数投票：**In-Context RSI**（用完整前一解为参考反复重解，模型自己决定怎么用）与 **In-Weight RSI**（把逐次精炼蒸馏进权重——能突破初始错误多数、把首答推向无限步精炼极限）双件互相强化；**+13.89% 平均精度**（vs 基座）/同测试时预算下超最强 self-​consistency **+4.79%**；更新后模型答得更好、精炼得更好、给后续训练生成更强参考 |
| 164 | ReWeave | 机构待核 | arXiv 2611.31053 (2026.11) | 具身 harness+涌现物理任务拓扑联合优化（策略/感知冻结）：**旧试验重投影到更新后的任务理解**上，保留进度/回归/瓶颈可见；72 个专家单元固化为 **44 个可复用组（0.34× 全拼接）**；LIBERO-PRO held-out *​*​89.​00→​98.​75%​*​*​、RoboDojo 25.50→58.25%（159 个失败开发试验中 89% 找回保留进度）；八个未见任务共享 harness 51.3% vs 直接蒸馏 41.3%（持续学习后 75.0%） |
| 171 | **TS-RSI** | 浙江大学 | arXiv 2611.36174 (2026.11) | **[高价值]**〔域:A〕 **验收线·对照纪律制度化**：LLM 写程序+验证反馈修订的 RSI 环配预登记测试床与手工编码同结构平凡对手；**平凡对手完全解释程序增益**（预注册判定中位 +0.1%；单周循环比整个 TS-RSI-Code 还强 3.​3/​27.​4/​14.​2%​）；**迭代白费**（五臂中位 ≤0.4%）；验证高估增益（5/7 数据集 test 增益<验证，44 候选 30 个虚高）；结构空间环追平平凡对手（−12.4 vs −12.5）但先验错两处即被锁死；held-out 8/8 within 1% |
| 172 | *​*​Self-​Regression-​Test*​*​ | 机构待核 | arXiv 2611.36802 (2026.11) | **[高价值]** **验收线·技能级契约**：自演化 agent 改技能会**静默破坏其他任务依赖的行为**，聚合护栏（正则/回放）指不出风险行为——每技能配**版本化回归套件当部分行为契约**（合成器随编辑更新、持久化）；**验收粒度从环级降到技能级**；技能库线（Voyager 族）缺的 regression 基建（连 #​157/​#​158/​#​91） |
| 173 | **Do Self-​Improving Vision-​Language Agents Really Learn to See?** | UBC+Vector Institute+​MBZUAI | arXiv 2611.39061 (2026.11) | **[高价值]**〔域:A〕 自改 harness 的视觉 agent「学会看了还是只会答了」：*​*​answer-​only 优化让答案涨、证据定位掉**（evidence drift：GEPA 答案 17.1→29.0 而 gIoU 10.5→10.9 几乎不动）；**打码探针**：GEPA 答案增益在全图重度模糊下仍存活（Qwen3.5-2B 7.2→7.1 点跨全强度显著、3 VLM 平均 3.8/7.3 点存活）；修复 *​*​VisionSI*​*​=​可靠性加权视觉信用（w=​tanh(​r/​τ​)​·​m）+视觉一致批采样器；GEPA +8.3/+10.8 IoU、Hyperagents +12.3/+8.3（38/40 配对 gIoU 改善）；去视觉信用 gIoU 37.3→16.6；边界：不测真实依赖/未量化漂移频率 |
| 174 | *​*​Recursively Self-​Improving LLM Agents with Causality-​Driven Exploration*​*​ | UIC+Broad Institute+​USC+​上海X-Lab港大 | arXiv 2611.39123 (2026.11) | **[高价值]**〔域:A〕 **RSI 隐含假设「验证信号可无限次免费查询」被形式化击破**：随机化实验里验证提案的 outcome 同时就是要报告的证据——同批数据既当反馈又当证据，**假阳性 5%→11.1% 翻倍**（11 LLM×240 实验/同数据搜索 9.6-12.5%）；修复 **Lock Before Reveal 时序规则**——Prop 1：估计量在任何搜索策略下无偏；保护来自时序而非更好程序（拿回全量重分析→假阳性回升 8.8-12.1%）；自陈理论内核=选择性推断场景迁移 |
| 175 | *​*​RSI-​Atlas*​*​ | 机构待核 | arXiv 2611.38294 (2026.11) | **[高价值]** **准则6 直题·领域级审计框架**：定义 **verified research step**=冻结协议下对特定先前方法的改进+由「跑提交代码的 evaluator」确认——再审计 RSI 文献：引用链上的声明是否构成可验证研究步；把「自改进声明须可审计」从本库库规升成领域测量框架；**触发器：审计结果分布/哪类声明最不可信** |
| 176 | **From Software Factory to Solution Factory** | Nanyang Polytechnic | arXiv 2611.38501 (2026.11) | **[高价值]**〔域:A〕 **工业实战线·有界人门生产 RSI**：LLM 软件工厂（orchestrator+​三 memory 文件；agent 自报完成不算成功、只有 exit code 算；可提案但不许改 orchestrator）跨 6 仓 20 天 709 commits/127 tasks/104 规则；四预登记问题一正两负一弱：**C3 10 个门缺陷自家 harness 发现 0、独立第二 agent 发现 8**（DEF-8 是修 DEF-2 引入的）；C4 人工成本不降反升（0.40→1.50 proposals/​task，88 提案 0 rejected——人门在批准延期不在过滤） |
| 177 | **Why Stop at Software?** | 机构待核 | arXiv 2611.39816 (2026.11) | **[高价值]** **分类轴新层候选**：据称首个 **robot hardware RSI** 框架——闭环操作 agent 连自己的硬件都改（不再只是权重/harness/数据）；improver 基材扩到物质层=本库 L1-L5 轴的第六层候选；**触发器：深读（硬件改动空间定义/安全边界/增益读数/是否真闭环）** |
| 178 | OmniHarness-​RSI | 机构待核 | arXiv 2611.32951 (2026.11) | **L3 harness 演化线**：harness-RSI（可执行工作流进化、不动基础模型参数）从视频扩到 *​*​omnimodal*​*​—​—​异质模态间依赖是新约束，模态感知进化算子作解；**触发器：深读（跨模态进化算子/与 #160 环境三路解耦对比/增益归因）** |
| 179 | How Far Can a Robot Agent Recursively Improve Its Own Harness? | 机构待核 | arXiv 2611.39595 (2026.11) | **L3+安全边界·题目即本库轴题**：机器人 agent 只许改自己的 harness（行动装备+改进装备），能走多远、不牺牲安全——具身 harness 自改进的**边界量化**；**触发器：边界读数/安全约束实现/与 #176 有界形态合读** |
| 180 | Human-​Steered Recursive Improvement in a Month-Long Virtual Cell Research Campaign | 机构待核 | arXiv 2611.37759 (2026.11) | **L4·真实成本结构**：月级虚拟细胞研究 campaign 的人导递归改进——**真评估贵而稀少+人参与**的域（快打分便宜跑几天的 autoresearch 反面）；自改进在「验证不可频繁获得」下的形态；**触发器：人门协议/改进是否复利/验证成本账** |
| 181 | WB-RSI | 机构待核 | arXiv 2611.41697 (2026.11) | **具身 RSI·验证经验复用**：人形全身操作「从自己经验改进而非等离线重训」——跨部署积累并复用**验证过的经验**+世界模型规划+主动感知；verified experience 概念把验收纪律带进具身；**触发器：验证经验结构/与 #156 同种子配对纪律对比** |
| 207 | *​*​Self-​Improvement Memory** | Google Cloud AI Research+​Google DeepMind+PSU | arXiv 2611.18856 (2026.11) | **[高价值]**〔域:A〕 CRSI（连续 RSI）设定：结构化 SIM 记忆给优化器不给执行者，按根因分组存修改+**预测先记录后核验**+出处，失败回退亦保留；harness 优化**跨数据集/跨模型**继续（跨数据集六设置全最高）；十对配对 9/10 胜、+2.36（95% CI[​1.​05,​3.​68]​）。 |
| 208 | **No Second Run（801-30B-A3B）** | 上海创智学院+Xinxu AI | GitHub GAIR-​NLP/​801-​30B 技术报告 (2026.11) | **[高价值]**〔域:A〕 **预训练级 RSI 首份完整公开记录**：拆成三类六个能闭合的小循环（调试×2/潜力×1/经验量化×3）、**保留负面结果**；22 基准 *​*​47.​78→​51.​96→​56.​83*​*​；headroom 三测量显示 **base 排名不保 SFT 排名**（ρ=0.438）。 |
| 209 | *​*​Nex-​N3-​266B-​Base*​*​ | SII 上海创智学院 Nex 团队 | arXiv 2612.19608 (2026.12) | **[高价值]**〔域:A〕 预训练 RSI 第二份公开记录：**数据墙受控双臂**仅变量=是否过管线改写，原文臂 −​0.​82/​+​0.​42/​−​0.​35 停滞 vs 改写臂 +​2.​30/​+​2.​08/​+​1.​28；**SimpleQA 学生>老师 48.4pp**（老师 35.6% → 学生 84.0%）——改进信号在验证-迭代环。 |
| 212 | *​*​Hyperagents*​*​ | Meta FAIR+Meta Superintelligence Labs+Vector Institute | arXiv 2603.19461 (2026.03) | **[高价值]**〔域:A〕 形态③：任务 agent 与 meta agent 合为单一可编辑程序；**⚠️「自改 meta agent 变强」被 #235 削弱**——仅补一句评估日志路径提示，中位差距即大幅收窄；#291 独立审计同起点命中正补丁 42.9% vs 0.0%——**定向是真的，净收益为负**。 |
| 213 | **Recursive Self-Models for Efficient and Long-Horizon JEPA Planning** | 机构待核 | arXiv 2611.39342 (2026.11) | **[高价值]**〔域:B〕 形态①/③：上层自模型只用**自身下层规划器的真实执行结果**与事后重标注训练，层级随使用改进；定理：真实执行训练 K 轮达唯一不动点，用想象结果训练则留下乐观自模型；LIBERO-Long 50.7%、评估 ÷44。 |
| 214 | Alpha-Kitten | 机构待核 | arXiv 2611.40291 (2026.11) | 〔域:E〕 形态①：联赛自博弈（自身对局→训自身），研究对象是配方部件与排名口径；**按胜局第一、按击败对手数第八**；前 20 中 15% 三元组互克；固定外部对手外战最强却内战 17.7/20。 |
| 215 | **TAME** | Tulane University | arXiv 2611.40416 (2026.11) | **[高价值]**〔域:A〕 形态③/④：把自改环的接受规则统一为 T-η/A-锚/M-余量/E-评测四件，界对任意提议者与每个部署状态成立；**无锚时 30 次 LLM 运行中 13 次在某部署状态丢掉一个类别而均分上升**（终态看不出），起始/记录锚 0/30。 |
| 216 | **Can Self-Play Keep Improving Itself?** | 机构待核 | arXiv 2611.40652 (2026.11) | **[高价值]**〔域:A〕 形态④+①：自博弈课程闭环的定理与反例，研究对象是环本身（记忆/停止边界）；**无记忆局部课程（含 R-Zero 抽象）可被卡在 O(k⁵/L²)**；存父节点反向提议把误差容忍提到 1−2^(−1/L)。 |
| 217 | **Acceptance Rules in Local-First Prompt-​Evolution Loops** | 机构待核 | arXiv 2611.40944 (2026.11) | **[高价值]**〔域:A〕 形态③+④：8B 提议者改 4B 执行者跑的压缩 prompt，去留由**冻结确定性验证器+配对符号翻转检验**决定；证明排列 p-地板与锚界；**32B 本地 judge 收下 13/26 个诱饵、0/6 真改进，确定性门 0/26**。 |
| 218 | **Pay Once, Certify Every Round** | 机构待核 | arXiv 2611.41181 (2026.11) | **[高价值]**〔域:D〕 形态③的验收门：自改程序每轮候选与父本比较，给出**随时有效判决**；无放回抽样置信序列使任意停时误差有界；Qwen3.5-9B 自改系统提示词的 6 个环平均只读 **19.4%** 表、零错判。 |
| 219 | EnvOpt | 机构待核 | arXiv 2611.41901 (2026.11) | 〔域:A〕 形态①/④：目标模型自身行为→可执行环境→训同一模型，研究「行为→意图→实现→学习结果」链条是否保真；原生代理基线无一致改善趋势，三个基准均提升；三种失联：误解行为/实现不忠/反馈无效。 |
| 220 | Policy-​Drift-​Aware Cognitive Scheduling of Self-​Improving Agents for Shared Wi-Fi Networks | 机构待核 | arXiv 2612.00500 (2026.11) | 〔域:E〕 基建层自改：调度器在线学习**策略漂移的延迟价格**，决定发什么/何时推策略，价格反哺自身决策；第 6 个 agent 后单人学习量不足一半（学习膝点）；学到的价格预测膝点，恢复 80% 链路损失的学习。 |
| 221 | MESH | 机构待核 | arXiv 2612.00733 (2026.12) | 〔域:C〕 形态④式：显式信念与候选解共演化，**预算按已实现改进竞争**，结果作为假设的证据联合修正信念；19 个 MLGym/​MLE-​bench 任务 **17 个最佳**（同预算，对照线性/树/图搜索），以实际进展而非自评为据。 |
| 224 | ReBranch | 机构待核 | arXiv 2612.01870 (2026.12) | 〔域:A〕 形态①：策略对自身失败历史提出修订位置与替换动作，独立执行拿原奖励，失败→新经验在线自进化；Qwen3-4B 直接 **78.1%/修订 88.3%**，超 GRPO 1.7/8.7；固定失败池上替换动作优于原位重跑。 |
| 225 | KnowinAgent-​for-​RoboDojo | 机构待核 | arXiv 2612.01893 (2026.12) | 〔域:B〕 形态③：练习期代理自改指令与 Python helper，跨轮复查剔除场景专属坐标后冻结，测试用改后技能；GPT-6 Astra **87.60/100、82.8%**；标准技能在 12 个随机变体中 11 个复用；无 RSI 消融。 |
| 226 | *​*​Self-​Evolve Safely** | 机构待核 | arXiv 2612.02376 (2026.12) | **[高价值]**〔域:A〕 研究自进化闭环本身的失效（misevolution）并加护栏，改进对象是 agent 自身四通路（模型/工具/工作流/记忆）；ADAPT 最多降 misevolution **65pp**，部分设置超过未进化基线。 |
| 227 | CogArch | 机构待核 | arXiv 2612.02741 (2026.12) | 〔域:A〕 形态①：团队按自身答案对错每 100 题重训，协调器从自身结果学选择；21 次预注册运行：**协调器选择优于多数投票**；情节记忆在召回相似题上降低准确率；人设几乎不扩大答案范围。 |
| 228 | EmbodiEvo | 机构待核 | arXiv 2612.03276 (2026.12) | 〔域:B〕 形态③/④：执行反馈驱动**自身经验图**（经验与关系）持续演化，下一轮检索改后的图；经验与关系联合演化，held-out 成功率 +​9.​0/​+​5.​7/​+​10.​0%​（三个具身基准）。 |
| 229 | SpikeRSI | 机构待核 | arXiv 2612.05516 (2026.12) | 〔域:A〕 形态③：agent 同时改进脉冲模型与产出它的流程（筛选/设计规则/计划），后续迭代继承并精修流程；同预算超 EoH、FunSearch 等；硬约束精度 +6.5~19.7，软约束 SynOps 仅 6-13%。 |
| 230 | Seg-RSI | 机构待核 | arXiv 2612.05647 (2026.12) | 〔域:A〕 形态③：冻结 VLM 下**联合演化自己的可执行 harness 与可训练分割工具**，更新后系统再产经验供下轮；四基准 cIoU +4.77/gIoU +2.19 且全部正向；医疗 OOD 可迁移；缺联合 vs 分别演化的对照。 |
| 231 | **RSInfer** | 机构待核 | arXiv 2612.05815 (2026.12) | **[高价值]**〔域:D〕 形态③：coding agent 改写自己运行的推理引擎，**引擎就地热重载**，闭环在基建上；1GPU 提交 1.0-2.2s（快 32-99x）；拦截 12 个静默损坏 kernel、零残留回滚；吞吐 +19-31.8%。 |
| 232 | HyperInfraRSI | 机构待核 | arXiv 2612.05885 (2026.12) | 〔域:D〕 形态③：规划代理改训练框架代码/配置，且 RSI 修订指导后续试验的流程与可执行检查；9B MFU *​*​6.​41→​36.​44%​*​*​，763B 自 3.50% 起；检查集 2/8→8/8；越过 25% 的是独立配置。 |
| 233 | *​*​StageGate-​RSI*​*​ | 机构待核 | arXiv 2612.06134 (2026.12) | **[高价值]**〔域:A〕 形态③：agent 自演化 rubric 的 RSI 外环，研究对象即环的验收与统计门；零泄漏配对基准+预注册多门；门控后搜索 +2.26pp、held-out +1.83pp；**解耦使特异度 39%→75%**。 |
| 235 | **Waiting for Gödel** | Inherent Laboratories+​EPFL | arXiv 2612.06167 (2026.12) | **[高价值]**〔域:A〕 第一次把**编辑者与被改对象拆开**：5 模型×3 基准任务性能全涨，但演化出的编辑者并不稳定优于初始编辑者；**核心量只有图 4 无数值表**；并削弱 #212 Hyperagents—​—​把初始编辑者指向环境本就有的评估历史即可追回大部分「自改流程」收益；作者自陈不排除更宽权限下成立。 |
| 236 | HARNESS-​SHIFT | 机构待核 | arXiv 2612.06385 (2026.12) | 〔域:A〕 形态③：改代理自己的决策规则（脚手架），并给出可识别性刻画与准确率变化界；**主动挑诊断样本的收益≈在分歧样本上随机抽样**（288 个新增正确中 207 个）；较早时期选择器追平主动选择。 |
| 237 | *​*​CoEvo-​RSI*​*​ | University of Oxford+TU Munich | arXiv 2612.06756 (2026.12) | **[高价值]**〔域:A〕 形态③：模型与 harness 互为接收方，按对方最近更新的**实测效果+加权失败归因**分配训练任务；40 轮四基准持续改进，多个已发表分配策略平台或下滑；自报 SOTA，未提开源；⚠️与 #54 同名不同号，疑同组续作。 |
| 238 | Asynchronous Agentic Poisoning | 机构待核 | arXiv 2612.06851 (2026.12) | 〔域:D〕 安全类，但改进对象是系统自身（记忆进化）——研究记忆闭环作为**延迟攻击通道**；新鲜上下文评测下 <5% 有害→记忆进化后约 **90%**；自进化性能基本不掉；无需部署后攻击者交互。 |
| 239 | NovaHarness | 机构待核 | arXiv 2612.07186 (2026.12) | 〔域:E〕 形态③：agent 进化自己跑的金融 harness；把**运行间方差变诊断信号**，随机 on/off 池联合验收；同任务重复运行标准差 10 分、token 差 9.24x；on/off 池判 8 项改动省 62.2% 时间。 |
| 240 | Rethinking Agent Skill Orchestration | 机构待核 | arXiv 2612.07398 (2026.12) | 〔域:A〕 形态③：把自身技能轨迹编译成每任务类型一个 **prefab+已验证规则**，重编译构成技能层自改进闭环；四个基准全设置超基线且步数更少；强模型编译的 prefab 可直接给弱模型用。 |
| 241 | **Verified Experience and Shared Skills for Safe, Speedy, Self-​Evolving Coding Agents** | 机构待核 | arXiv 2612.07455 (2026.12) | **[高价值]**〔域:A〕 形态③：自身已验证修复蒸馏成 Experience，审批后进入后续会话；同源摘要记忆作对照，**Experience 全面胜出**；成功率 +​10.​6/​+​12.​0pp（Holm 校正），调用 −22~23%。 |
| 242 | Minimalist Recursive Self-​Improvement | 机构待核 | arXiv 2612.07676 (2026.12) | 〔域:A〕 形态①：二元答案验证的自训练闭环跑 15–22 代，研究对象是闭环的稳定性极限；**MinRSI 以 1/10 算力追平 ScafRSI、15 代后反超**；工具使用倒 U，R17 调用升准确降。 |
| 243 | **Learned Behavior as Ambient Authority** | 机构待核 | arXiv 2612.07857 (2026.12) | **[高价值]**〔域:D〕 研究自进化 agent 记忆环的越权副作用：学到的流程/笔记**跨授权上下文泄漏**，给出作用域标签封禁；六代学习使越权披露 ×1.7-3.2，**59-79% 增量在首次合并入记忆时已现**；强制过滤后 3672 次比较回到学习前。 |
| 244 | Gate Presence Is Not a Safety Invariant | 机构待核 | arXiv 2612.08369 (2026.12) | 〔域:A〕 形态③：GRPO 训练的 harness 编辑器改自己跑的门，研究自改装备时什么安全不变量还成立；仅查门存在时 **20/20 次运行语义被削弱、15.00±0.00 缺陷逃逸**；参考门探针差分测试把逃逸压到 0。 |
| 245 | What Carries Forward After Failure? | 机构待核 | arXiv 2612.08379 (2026.12) | 〔域:B〕 形态③+④：修复当前计划/改行动/改「如何提出修复」三层，用成对基准测迁移与技能保持；**PGR 在 5400 个匹配 held-out 计划上 +15.02pp 且零额外调用**；紧预算下付费诊断有代价。 |
| 246 | A Self-​Evolving Swarm of AI Researchers for Open-Ended Optimization | 机构待核 | arXiv 2612.08441 (2026.12) | 〔域:C〕 形态③：角色进化把成功/失败轨迹蒸馏成 agent 策略，预算中介选择+共享实验态构成群体自进化；腾讯广告赛 **630 队预赛第 1、20 队决赛第 4**；朋友圈两轮 A/B GMV +2.2%/+1.3%。 |
| 247 | GameRecon | 机构待核 | arXiv 2612.08539 (2026.12) | 〔域:A〕 形态③：双环同时演化探索/构造策略与生成它们的机制，不改权重；8 个 held-out 游戏内生逻辑 +17.62、外显渲染 +31.45，胜过等时对照；函数级反馈驱动。 |
| 248 | Do AI Agent Teams Earn Their Keep? | 机构待核 | arXiv 2612.09314 (2026.12) | 〔域:A〕 形态③/④：检验 agent 自写笔记→后续会话是否被抬升，以等预算阶梯为标尺；**45,471 回合/463 开发者**：委派回合故障报告少约 1/5；给后续会话的笔记不提升后续会话；「再问一次」优于委派。 |
| 249 | **Making Self-Play Generalize for LLM Recursive Self-​Improvement*​*​ | 机构待核 | arXiv 2612.09570 (2026.12) | **[高价值]**〔域:A〕 形态①：自博弈 proposer 奖励改为对未见难题的泛化信号（求解器尾概率增益），跑 5–23 轮闭环；通过率匹配在 GRPO 归一化下只剩方差前因子；**数学 OOD 45.​83→​62.​80*​*​，23 轮无崩塌。 |
| 250 | AscendLLM | 机构待核 | arXiv 2612.09625 (2026.12) | 〔域:D〕 形态③：内核开发轨迹反哺 kernel skill，**meta-skill 再指导 skill 更新**，全部经受控评估验证；16 任务 pass *​*​55.​31%​→​100%​*​*​、加速 0.55x→1.30x；未单列 RSI 机制消融。 |
| 251 | *​*​ZGCM-​1.​5-​27B*​*​ | 机构待核 | arXiv 2612.09708 (2026.12) | **[高价值]**〔域:A〕 形态①+③：Environment-​Task RSI 把模型失败转成**可执行任务与环境**，回收已验证成功轨迹训同一模型；28 人**全开源**；同分布超 Ornith-​1.​5-​122B 与 Nex-​N2.​5-​397B，held-out 仍与 GLM-5.2 相当。 |
| 252 | HER-Bench | 机构待核 | arXiv 2612.09903 (2026.12) | 〔域:D〕 专门测「构建并进化研究 agent 的 harness」本身，held-out 论文集，按 D 域基建收；**7 个 builder 自选版本在 held-out 全胜过初始 harness**（0.54→2.08/4）。 |
| 253 | ResearchWorld | 机构待核 | arXiv 2612.09905 (2026.12) | 〔域:C〕 形态③：worker 从已完成运行蒸馏技能自我改进；替换 checkpoint 测个体局部/最终贡献；10 任务 **6.77=源论文 1.08x**，超 EvoScientist 6.45；技能蒸馏对单体也有效。 |
| 255 | Anydev-Auto | 机构待核 | arXiv 2612.10445 (2026.12) | 〔域:D〕 形态③两级：worker 改推理引擎；认知 agent 跨轮改 Verifier 规则（**评估器自改**），离线配对回放+人审；3.​37x→​4.​86x→​10.​1x；演化后 Verifier 比早期快 1.97x、比无指导快 2.27x。 |
| 256 | BioMedEureka | 机构待核 | arXiv 2612.10515 (2026.12) | 〔域:C〕 形态①：以真实世界临床结局作可验证奖励，LLM 自产假设并自改进强化学习；3.6 万患者 51 队列；关联数为前沿模型 **2 倍以上**、**82% 无既往报道**；⚠️统计支持≠因果，多重比较未提。 |
| 257 | *​*​RSI4S-​Bench*​*​ | 机构待核 | arXiv 2612.10785 (2026.12) | **[高价值]**〔域:D〕 专测闭环本身：L3 改研究程序、L4 让 Meta Agent 改自己、L5 迁移，48 个科研项目五域；**自我修改（L4）对强弱模型均无净增益**；L5 仅 42 项比较中 22 项改善；做好科研≠改进做科研的方式。 |
| 258 | DejaVuBench | 机构待核 | arXiv 2612.10884 (2026.12) | 〔域:D〕 专门测经验迁移/自改进闭环本身（超长程 6–35M token），按 D 域基建收；**保留经验不优于独立采样**；留存教训差异致跨种子持续差距；收益取决于 verifier 反馈的细致度与频率。 |
| 260 | Recursive Self-​Improvement in Sequential Recommendation | 机构待核 | arXiv 2612.11029 (2026.12) | 〔域:E〕 形态①+④：推荐器自产序列重训自己，研究对象是**保真检验这一验证锚的失效模式**；逐条保真通过仍出现热门项集中；分布感知惩罚后 18/18 胜 RSIR，NDCG@20 +4.3%，生成提速 7.8x。 |
| 262 | Decompile to Learn | 机构待核 | arXiv 2612.11310 (2026.12) | 〔域:A〕 形态③：反编译轨迹+试验反馈蒸馏成技能，每轮用新 agent 试候选修订并据盲评迭代。轨迹+试验反馈一起蒸馏比只用试验反馈高 4.74 分；30 任务 GPT-6 Astra 61.63→69.99，**不改权重**。 |
| 263 | **Armil** | 机构待核 | arXiv 2612.11567 (2026.12) | **[高价值]**〔域:D〕 基建层自改：优化器改自身执行栈，须经**独立算子验证+自动晋升**才继承，含受控反例。回放筛出会晋升错误核函数、拒掉 0.96x 的正确修复（损失 +9.1~9.5%）；独立验证一代即拒；11 版 10.17x。 |
| 264 | *​*​Constitutional Multi-Order Recursive Self-​Improvement*​*​ | 机构待核 | arXiv 2612.11856 (2026.12) | **[高价值]**〔域:A〕 形态③+②：Order1 策略/Order2 归档与多文件补丁/Order3 元优化器自改，**Ring0 验证核不可变**。Lean4 五代零锚回归；Order3 元优化 +0.0054、复杂度 5→4；幻觉 +14.06 掩盖 −24.62。 |
| 265 | Forth-​and-​Back | 机构待核 | arXiv 2612.12383 (2026.12) | 〔域:A〕 形态③：从自身成功轨迹归纳技能，把失败**回溯到根因**并修复自身技能与失败经验。WebArena-​verified +10.3pp；AppWorld +12.0/+7.9；逐步回溯提高下游成功率。 |
| 266 | Kinex | 机构待核 | arXiv 2612.12448 (2026.12) | 〔域:B〕 形态③：把自身执行蒸馏成 *​*​Code-​as-​Policy/​Skill 工具库**，后续运行直接调用。RoboCasa 技能蒸馏 41%→82% 且跨未见模型；真机省 32% 墙钟/49% 成本；策略程序零 LLM 调用。 |
| 270 | **ASGM** | CUHK+LMU Munich+​Personal World Labs | arXiv 2612.12732 (2026.12) | **[高价值]**〔域:A〕 形态③：把**整个多智能体系统**作为自改进单元，自改角色构成/协作策略/个体能力。最高 +65.4%；消融显示**组织进化**占增益最大；进化出的角色与协作可跨模型/跨基准部分迁移。 |
| 271 | AssertLLM-​Agent | 机构待核 | arXiv 2612.12814 (2026.12) | 〔域:B〕 形态③：成功轨迹蒸馏成可复用 *​*​testplan/​SVA 技能**，形式工具反馈驱动迭代。FPV/覆盖率/变异测试作外部验证器；20 规范后 RTL **100% FPV 通过**、92% 变异杀死率。 |
| 272 | **RSI-Exam 1.0** | 机构待核 | arXiv 2612.12838 (2026.12) | **[高价值]**〔域:D〕 专测闭环本身：改进一个已能用的方法，自查只看可见输入，**独立验证器在隐藏输入上只跑一次**。19 个系统全部可见>隐藏；最强仅 48.7/100；130+ 专家/50 机构四审。 |
| 273 | **When Solver Progress Outruns Selection in Self-​Evolving Agents** | 机构待核 | arXiv 2612.12902 (2026.12) | **[高价值]**〔域:A〕 形态③+评估器进化：solver 自改技能/提示/记忆；**固定 verifier 成瓶颈**，RVD 用执行后证据蒸馏。AppWorld 十轮 oracle 覆盖与实际准确率差距 8.7→23.8；RVD +4.7/+4.1。 |
| 274 | Structured Experience Distillation for VLA Self-​Improvement | 机构待核 | arXiv 2612.12927 (2026.12) | 〔域:B〕 形态①：MCTS 搜索经验按**动作价值**结构化蒸馏回策略自身，Q 评估器随搜索结果共训。三轮后 4B 超 27B 6.7 分（EB-Habitat）；真机 38.3%→57.8%。 |
| 276 | Robota-RSI | 机构待核 | arXiv 2612.13193 (2026.12) | 〔域:B〕 形态③：编码代理用执行反馈改自己的 harness 指令与可执行工具，**权重冻结**；预训练→巩固→后训练。Opus 5.5 RoboDojo 9.1→49.4%；harness 原样迁到 PEAR/GPT-6.2；真机麻将装配。 |
| 277 | **When Does Evaluation-​Policy Self-​Rewriting Pay Off** | 机构待核 | arXiv 2612.13251 (2026.12) | **[高价值]**〔域:D〕 形态③（评估器自改）：agent 改写分配测试预算的评估策略，环闭在改进者自身的验收机制上。**自由代码改写零成本仍输基线 12.​5–​27.​1pp*​*​（结构先验侵蚀）；宿主掩码救回 14.6–31.3pp。 |
| 278 | CoEvoDAgger | 机构待核 | arXiv 2612.13474 (2026.12) | 〔域:B〕 形态③+①：teacher 自试错把成败分支蒸馏成技能与代码，学生用其轨迹微调。可逆探索树+可逆交接；**持续进化的 teacher** 比静态 teacher 纠错率更高且 API 成本更低。 |
| 280 | A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems | 机构待核 | arXiv 2612.14007 (2026.12) | 〔域:C〕 形态④/记忆环：**反事实探查失败原因后**再写记忆，避免有效假设被混杂负结果永久降级。把混杂负结果与真失败分开并给重查机会，提升累积 R&D 表现；附假阴性识别的新指标。 |
| 281 | **Preserving Task Principles in Recursive Self-Play** | 机构待核 | arXiv 2612.14114 (2026.12) | **[高价值]**〔域:A〕 形态①：任务生成式自博弈自训；新增**参考库+梯度投影**防原则遗忘。新失效模式『**原则遗忘**』：能力升而协议/依据/表征遵从降；API-Bank +4.61pp，BFCL 协议遵从改善。 |
| 282 | Rethinking Search Agents Beyond Weights | 机构待核 | arXiv 2612.15230 (2026.12) | 〔域:A〕 形态③：只演化自己的四个执行层，**三层评估层锁定**；判独立信号自下而上归因+三态接受门。DRACO 比最强外部 harness +10.1、工具调用 ÷6.9；演化 harness 零样本迁新任务 +15.9。 |
| 283 | *​*​HarnessWorld*​*​ | 南科大+江汉大学+上财+北航 | arXiv 2612.15249 (2026.12) | **[高价值]**〔域:A〕 形态③：harness 编辑=状态转移，**世界模型多步前瞻**选路、只真跑首步，用接受/拒绝样本在线更新。一步分数会低估后续增益；比穷举评估少 60%+ 计分执行、GPU 时 44.2%/42.9%，终分反而更高。 |
| 284 | EvoHint | 机构待核 | arXiv 2612.15347 (2026.12) | 〔域:A〕 形态①/③：agent 与**可学习 hint 生成器共训**，hint 来自自身尝试并回灌同一 agent。按后续尝试的结果奖励训练+有效 hint 记忆；agentic +5.6pp、数学 +3.1pp（vs RLSD）。 |
| 285 | **Learning to Share, Not to Reason** | Stevens Institute+​UMass Boston | arXiv 2612.15369 (2026.12) | **[高价值]**〔域:A〕 形态①：智能体组用自己验证过的讨论训自己；把组准确率拆成**分享与推理**。分享 0→0.86、推理不动（0.84-0.89）；上限 0.87 低于全知 0.92；换未训输出 −0.10。 |
| 286 | *​*​ExperienceReaderBench*​*​ | Microsoft+上海交大 | arXiv 2612.16090 (2026.12) | **[高价值]**〔域:D〕 专测闭环组件：给定相关经验时模型是否照做（经验复用环节的验收）。384 对情境/128 个虚构团队；**无记忆时任何运行不超过 4.2%**；「会照规则做 ≠ 会从案例推出规则」。 |
| 287 | Emelia | 机构待核 | arXiv 2612.16207 (2026.12) | 〔域:B〕 形态①：探索策略自身经结果+过程检查的执行入库为**参考库**，DAgger 把熟练策略蒸馏回探索者。三轮回覆盖率 32→100%、OOD 52.9→77.9%；过程检查（对照仅结果）防步态退化；G1 实机 122/128。 |
| 288 | FleetRSI | 机构待核 | arXiv 2612.16214 (2026.12) | 〔域:D〕 形态③：agent 优化自己运行所依赖的**推理引擎**，下一轮在优化后的引擎上跑。128 agent/64 GPU 占用 86%，验证吞吐 55x；一小时超 SGLang 35.9%。 |
| 289 | Open-Ended Autonomous Model Research for Recommendation Systems | 机构待核 | arXiv 2612.16576 (2026.12) | 〔域:E〕 形态④：研究对象即搜索环本身（假设→候选→试验→证据更新），闭在目标模型能力上。**分数≠真相**：假设作证据、谱系图记忆、批量并行；250 试验/基准胜 LLM agent，并用于生产推荐模型。 |
| 291 | **Better at Tasks, Better at Self-​Improvement*​*​ | 哈工大+腾讯点慧 | arXiv 2612.16674 (2026.12) | **[高价值]**〔域:A〕 同起点审计 DGM-H：**定向 93.3% vs 29.2%、命中正补丁 42.9% vs 0.0% 是真的，但附带回退未受控、held-out 净变化为负**——「变强了，但只长了一半」；解法=双账本 Error Book+一次外科修复+噪声校准门。**回退可预测、增益不可预测**（r=0.86 vs 0.55）。 |
| 292 | *​*​Mini-​Frontier-​Lab*​*​ | Meta FAIR（余机构待核） | arXiv 2612.17333 (2026.12) | **[高价值]**〔域:D〕 专测闭环本身：chain-​of-​environments 让交付物带入下一任务，full-loop 覆盖预训练→RLHF。8 个前沿模型最好仅 **3.4%** 达到人类专家设定的 frontier bar；29 任务/8-GPU 节点。 |
| 293 | Practice to Recover, Learn to Practice | 机构待核 | arXiv 2612.18043 (2026.12) | 〔域:B〕 形态③+④：恢复程序由 agent 改、**held-out 仿真态选优**；恢复增益反过来改练习生成器。Isaac→MuJoCo 71.7% vs 52.3%；真机一轮 8/10、10/10；练习优先给当前程序解不出的状态。 |
| 294 | EgoReal2Sim | 机构待核 | arXiv 2612.18100 (2026.12) | 〔域:B〕 形态③：物理/视觉检查引导生成，成功经验留存、复发失败触发**共享仿真工具修订**。自改进环把生成成功率 *​*​21.​1%​→​60.​2%​*​*​；力标签 98.4% 满足 Newton–Euler 并经压力垫校准。 |
| 296 | RedRSI-RL | 机构待核 | arXiv 2612.18215 (2026.12) | 〔域:D〕 形态③：coding agent 改自己跑的训练栈，**跨轮记忆+守护验证**。冷重启浪费 34–86% 试验时间→**引擎内热调**；生产 DAPO 1.34x；MoE 课程 6.09x。 |
| 298 | *​*​RSI-​Compass*​*​ | 机构待核 | arXiv 2612.18769 (2026.12) | **[高价值]**〔域:D〕 专门测自改进闭环本身（迁移/复利/泄漏控制）。外环自改进使中档 agent 追平更强静态系统；**naive 进化在目标模型放大时负迁移**，harness 增益跨环境衰减。 |
| 300 | Mitigating Overfitting in Recursive Self-​Improvement via Information-​Theoretic and Calibrated Semantic Verification | 机构待核 | arXiv 2612.19209 (2026.12) | 〔域:A〕 形态③：改自己的 SKILL.md 与 wrapper；研究对象是环的接受纪律（harness 过拟合两模态）。**MDL 门把紧凑捷径拒绝率 0→91.7%**（AUROC .972）；跨仓 OOD 50→62.5%，回归减半。 |
| 301 | SENS | 机构待核 | arXiv 2612.20551 (2026.12) | 〔域:A〕 形态①：冷启动后零外部题库，自产题目+自选（**KL 散度暴露能力缺口**）→OPD/GRPO 训自己，九轮。Qwen3-4B 数学六基准 +24.28pp、AIME 28.96→60.42；45.33% 增益外推几何；无散度对照。 |
| 302 | **Onus** | 机构待核 | arXiv 2612.21080 (2026.12) | **[高价值]**〔域:A〕 形态③：改的是代理自己的 package（prompt/技能/工具授权/代码），去留由**预注册配对检验**决定。取最高分候选在 30%（八选一 58%）的纯噪声比较中误收，Onus **0.07%**；12 项已报增益仅 1 项可复核。 |
| 303 | RSI-ICD | 机构待核 | arXiv 2612.21618 (2026.12) | 〔域:E〕 形态③：teacher 改自己的多智能体程序（prompt+逻辑），verifier 与父版本同记录对比后决定是否复用。**关键对照为负**：改程序逻辑仅比只改 prompt 高 1.55 点（95%CI −0.55~3.76）；三次独立运行均改善。 |
| 304 | **CLOVER** | 机构待核 | arXiv 2612.21750 (2026.12) | **[高价值]**〔域:A〕 形态②+①：agent 提权重编辑/后训练/推理控制，**仅优于父代者合入权重**并作下一轮种子。单次编辑 held-out +3.79 且零服务开销；递归合成 dev 31.57→38.54；增益来自具体可验证准则。 |
| 305 | *​*​RSI-​Drift*​*​ | 机构待核 | arXiv 2612.21771 (2026.12) | **[高价值]**〔域:D〕 环境静默变化下，自改进闭环是否走对方向（agent 自持技能/笔记/改进流程）。静默变化后准确率 *​*​91-​100%​→​41-​60%​*​*​；>83% 错解自报 done；自改改进流程只救回部分模型，无人恢复原精度。 |
| 307 | RSI-Audit | 机构待核 | arXiv 2612.22670 (2026.12) | 〔域:D〕 专门测闭环的验证锚环节（审计 RL 环境/评分器）。26 个前沿模型最高 **57.5% Pass@1**（$111/次），15 个仅 10.8–22.5%，**空集基线 15.0%**。 |
| 308 | Evaluating Recursive Self-​Improvement for Agent Token Efficiency | 机构待核 | arXiv 2612.22689 (2026.12) | 〔域:D〕 形态③：固定模型、RSI 方法改写 agent 自身 harness；专测闭环本身。15 组方法×基准仅 **3 组等质降 token**；AFlow 在 HotpotQA −79.7%；首轮修订两次都未过质量线。 |
| 309 | **Zevo** | 机构待核 | arXiv 2612.22933 (2026.12) | **[高价值]**〔域:A〕 形态④：多 agent 按验证反馈自迭代训练策略，环闭在目标模型能力上。14 次运行 139 轮：held-out 超起点 **+11.79pp**、超人工参考 +4.57pp，首轮后再 +5.12pp。 |
| 310 | *​*​FalseLead*​*​ | Scalable Worlds+​UPenn+​港中深+UCL | arXiv 2612.23467 (2026.12) | **[高价值]**〔域:D〕 测闭环组件：审计驱动下一轮决策的实验记录，即改进记忆的验收。单次审计仅检出 **38.9%**，漏掉团队后来纠正的近 2/3 错误；**18 次运行合并召回 84.6%**。 |
| 311 | Playing the Long Game | 机构待核 | arXiv 2612.23707 (2026.12) | 〔域:A〕 形态①：攻击者=防御者当前权重上的 **LoRA**，自产攻击回灌同一模型；改进对象是系统自身。多轮 ASR 降 31–47pp（Qwen3-​8B/​9B/​27B）；攻击者梯度不改防御者权重；通用能力保持。 |
| 312 | RuleZero | 机构待核 | arXiv 2612.23921 (2026.12) | 〔域:A〕 形态①：Proposer/​Synthesizer/​Solver 自产任务并自训，**零外部图像**。规则程序化渲染+代码验证金标签替代多数投票；模态镜像视图的视觉桥接奖励打击**模态捷径**。 |
| 313 | FoamRSI | 机构待核 | arXiv 2612.23954 (2026.12) | 〔域:C〕 形态③：从自身执行经验同时精炼技能与工具，下一轮用改后版。领域知识与软件知识互补；轨迹中反复出现的易错操作序列被**固化为可复用工具**。 |
| 314 | KernelRank | 机构待核 | arXiv 2612.24105 (2026.12) | 〔域:D〕 专测内核自改闭环的尺子（每轨迹 80 次候选评估+独立复测）。Ascend 上 A 在 1M/7M token 领先、N 在 80 次评估后领先；**收益集中在早期**。 |
| 315 | ARISE | 机构待核 | arXiv 2612.24235 (2026.12) | 〔域:B〕 形态③：技能树由自身 rollout 离线演化（失败归因到因果阶段+选择性验证后保留），下一轮用改后树。冻结 π0.5 RoboTwin Hard **+17.4pp**；演化树零样本迁到未见动作源，实机 3/10→10/10。 |
| 316 | BoRSI | 机构待核 | arXiv 2612.24958 (2026.12) | 〔域:A〕 形态③：代理自建并巩固自己的记忆（经验锚+反向接地），下一轮用改后记忆；独立验证更新复用证据。held-out DeepSWE **83.93%**、AppWorld 94.64%；经验锚带显式适用边界，但无验证组件消融。 |
| 317 | AnchorOpt | 机构待核 | arXiv 2612.25069 (2026.12) | 〔域:A〕 形态③：按残差失败回溯定位决策点，顺序安装运行时控制器并以下游价值对 incumbent 验收，**下一轮跑改后版**。BFCL/​AppWorld 多宿主均改进；与 GEPA 叠加仍有增益；另报成本、跨宿主迁移与重复执行可靠性。 |
| 318 | RoboRSIBench | 机构待核 | arXiv 2612.25122 (2026.12) | 〔域:D〕 测具身自改进闭环本身（练习→快照→隔离考试），非纯任务评测。**三层技能 DAG+练习/考试两段协议**：零样本/直接练习/DAG 迁移对照，辨可复用技能与脆弱特化。 |
| 319 | *​*​Frontis-​MA1*​*​ | Horizon+​Frontis.​AI+​清华+浙大+上交+Georgia Tech | arXiv 2607.28568 (​2026.​07)​+​GitHub+​HF | **[高价值]**〔域:A〕 把「改进其他 AI 的能力」当训练目标：OpenMLE 全栈（Gym 5,758 任务/ERL/Evo），四算子训练与推理共用，**模型既是产品又是 harness 变异引擎**。MLE-Bench Lite 单张 4090：39.​39%​→​60.​61%​→​*​*​71.​21%​*​*​（超 GPT-​5.​5+​Codex 3.03pp），token −41.7%；**自陈进化系统本身基本固定**。 |

### T3 方向参考（理论源头 / 预测情景 / 综述 / 待验证）

| # | 论文 | 机构 | Venue | 一句话核心 |
|---|------|------|-------|-----------|
| 25 | Gödel Machine | J. Schmidhuber | TR 2003（理论） | 形式证明保证效用提升前提下自改写任意部分的理论最优自改进机——RSI 理论原点，无实践实例（证明成本不可行） |
| 26 | Superintelligence | N. Bostrom | 专著 2014 | 智能爆炸论证系统性源头（takeoff 三分法）——预测类历史锚点 |
| 27 | The Singularity: A Philosophical Analysis | D. Chalmers | JCS 2010 | 哲学侧最早严肃论证递归改善达到"逃逸速度"的可能性 |
| 28 | Intelligence Explosion Microeconomics | E. Yudkowsky | MIRI 2013 | 认知投资回报率递增 vs 递减的经济学分析——takeoff 辩论核心框架 |
| 29 | AI 2027 | Kokotajlo 等 | 情景报告 2025.04 | 具名时间线推演（superhuman coder→RSI 加速）——预测精度争议大、影响力无争议；情景参考不当证据 |
| 30 | Self-​Evolving Agents 综述（版本待核） | 多机构 | arXiv 2025 | "什么进化/何时进化/怎么进化"分类法——领域分类参照 |
| 31 | Scalable Agent Alignment via Reward Modeling（递归 RM） | DeepMind | 博客 2018 | 用 RL 训 reward model 级联放大人类监督—​—​weak-​to-​strong 直系前身（历史锚点） |
| 32 | Gödel Agent | UIUC 等（待核） | arXiv 2024.11 | 运行时自改写自身逻辑（带监控护栏）——自指涉 agent 工程化尝试，无强 venue 需验证 |
| 46 | **RSIAgent** | AetherLabsAI | arXiv 2609.15364（2026.09，HF Daily #6）+610⭐ | **[有意思]** 免训练多智能体 RSI（新环境先广后深自主探索）——RSIGame 同组姊妹作；机器之心头条佐证传播度 |
| 47 | *​*​ScienceBuddy*​*​ | Gen-Verse | arXiv 2609.17523（2026.09）+425⭐ | **[有意思]** "​Recursive-​in-​Recursive"​交互科学 agent（内环改程序/外环改模型，待深读）+ScienceIDE（PhAI-IDE 4B/9B/72B）——L4 层科学 agent 线 |
| 48 | **hermit** | Infini-​AI-​Lab | 开源框架 2026.09（527⭐，v0.2.0） | **[有意思]** harness adapter 框架：可训练外挂 harness（不动原模型原 harness），多进化算法（Meta-​Harness/​ReHarness/​Harness²​）——L3 层"插件化自改进"工程化 |
| 49 | **RSI-Exam** | aiming-lab | 开源基准 2026.08（198⭐，MIT） | **[有意思]** 可执行研究式 RSI 基准：88 任务（35 公开+**53 held-out 防作弊**）——held-out 纪律的正面样本 |
| 56 | **On-Policy Self-​Training*​*​ | Google+Ulm University | arXiv 2610.32770（2026.10） | **[有意思]** 免数据自蒸馏极简配方：粗主题描述→自生成 QA+特权推理演示当蒸馏信号（E2B MMLU +10.2）——开放域无执行器时的软验证变通（连 #16） |
| 58 | *​*​Trustworthy RSI 综述** | 人大高瓴人工智能学院 | arXiv 2610.35193（2026.10） | **[有意思]** 可信 RSI 风险分类：评估缺陷/能力退化/合规弱化/工件污染持续/**机制变更使验证失效**——与本库准则6 同频的治理线梳理（连 #30 互补） |
| 69 | **HSI（Hierarchical Self-​Improvement）** | 单作者（Tailin Zhou，无机构标注） | arXiv 2608.08466（2026.08） | **[有意思]** 任务族专属可热插拔 harness（Trinity 的 per-​task-​family 引文）——与 #50 构成正反读：任务族分 harness vs 能力分 harness（#50 表3 受控显示后者更优）；单作者无机构降档 T3 |
| 70 | **Video Gen×Agent Harness** | NUS Show Lab 系 21 人（推断待核） | arXiv 2610.40191（2026.10，report） | **「harness」概念扩散到视频生成域**的立场报告：RSI 五层分解（输出/harness/生成器/评测器/流程）与我库分层跨域同构=概念成熟扩散信号；游戏引擎维护世界状态+视频模型渲染的混合世界模型——[有意思] |
| 73 | **PhysLoop** | HKU MMLab 系 14 人（推断待核） | arXiv 2611.16748（2026.11） | 统一 harness 把 **LLM 物理知识蒸馏成视频模型训练燃料**（生成/选择/纠正三环节引导约束）=燃料假说的跨模态版本（连 #52 混合闭环）；100K 视频+两评测集开源+Physics-IQ Verified 外部验证——[有意思] |
| 75 | **VibeGame** | NTU S-Lab 系 16 人（Ziwei Liu 牵头；推断待核） | arXiv 2610.33106（2026.10） | 游戏域 L3：AI-native 引擎（schema 校验状态+帧同步控制）+8 agent 实现/评审分离+​*​*​training-​free 自进化**（验收项目蒸馏为骨架/模块/协作契约=经验抽象最弱形态变体）；同底座 P2G 超一众 harness（含 GPT-6.1-Sol 配置）——[有意思] |
| 77 | **Physical AI RSI（立场文）** | HKUST-GZ 系 12 人（推断待核） | arXiv 2610.29677（2026.10，position） | **增益前传四条件**（反馈对准剩余学习需求/接收件能用/跨任务硬件存活/安全可负担）+**诚实负结果「物理研究尚未隔离出可归因递归的增益」**（Q1 域覆盖负读数；与复利四机制物理域对偶）——[有意思] |
| 81 | **Physical RSI Scaling（PhysRSI-eval）** | PKU/BIGAI 系 11 人（He Wang/Li Yi 线；推断待核） | arXiv 2610.26848（2026.10） | **五轴改进度量**（首试/效率/成功/预算/失败中改进=Q1"怎么改进"测量）+**木桶假说命名**+早期物理反馈预测后期进展（廉价早期信号家族第三成员）；工作区干预：场景适应与可复用经验可共存——[有意思] |
| 84 | **ECHO** | 百度 ERNIE 系 8 人（推断待核） | arXiv 2610.24766（2026.10） | **单步自指目标函数**：backbone 末层预测所有视界+动态深度采样（半 MTP 开销）；训练后**模型当自己的起草者**，高熵开放式生成上草稿对齐保持——「递归」=自指非迭代环（轴内边缘注记），L1 自起草谱系（连 #56）——[有意思] |
| 85 | **SERA（Self-​Evaluating Recursive Agents）** | 10 人（机构不透明——准则2 降档注记） | arXiv 2610.04902（2026.10） | **无真值中间节点的信用分配**：父节点委派前写加权 rubric，**用验证过的最终结局排序训练 rubric 生成**——「学评分反哺解题」；自评 rubric 声称超外部 judge（待核）；rubric 兼作推理期树搜索选择器；合成域 +5.38/+13.14（连 #66 两级信用分配/#62 轨迹记账）——[有意思] |
| 87 | *​*​PyRUA-​REAL*​*​ | HKU MMLab 系 10 人（Daquan Zhou 组，与 #79 同组生态；推断待核） | arXiv 2611.06768（2026.11） | 真机具身 RSI 实证：经验→**持久记忆+可复用可执行技能**→代码精炼→**产物程序无在线 agent 脱机运行**（能力编译进工件，连 #68）；8 真机任务 91.​1%​+​RoboDojo 84.4%；HKU 线覆盖具身三面：#73 燃料/#79 评测/#87 部署——[有意思] |
| 89 | **Auxiliary Rewards（Verified Traces）** | Georgia Tech 系 2 人（Alan Ritter；推断待核） | arXiv 2610.41296（2026.11） | **同答案不同轨迹的学习价值分离**：辅助轨迹偏好（置信度 vs 熵式 UID-Conj.）改进小模型自改进；「辅助偏好只看下游增益评估」；离线加权 SFT +1.93（**bootstrap 95% CI [​0.​44,​3.​44]​*​*​—​—​统计纪律）；任务依赖诚实（=轨迹级记账的 L1 对偶，连 #62）——[有意思] |
| 90 | Advantage Collapse in Group Relative Policy Optimization | 机构待核 | arXiv 2605.21125 (2026.05) | **[有意思]** **GRPO/RLVR 的 advantage collapse**：组内同质奖励（全对/全错）→​advantage≈​0→​梯度消失；提出 **Advantage Collapse Rate（ACR）**，首个量化「无效梯度训练批次占比」的诊断指标（0.5B-14B 数学推理）。 |
| 91 | PACE | 机构待核 | arXiv 2606.08106 (2026.06) | **[有意思]** **验收侧统计纪律**：「几乎所有努力都在 proposer，弱点在 acceptor」——反复用同一噪声 dev 估计提交=不受控自适应多重检验，agent 在 p-hack 自己；PACE 用序贯假设检验（同实例配对+​testing-​by-​betting e-process）攒够证据才过门（免训练）。 |
| 95 | TSFLab | UIUC+UConn 系 | arXiv 2610.40901 (2026.11) | 领域自维护工作台：调研期仅 **~20% arXiv 时序论文带代码链接**；复现/基准任务完成率 +20~163%、fresh token −11~66%；方法开发精度提升且 token −32.8~73.6%、时间 −9.2~68.8%（自改进=研究资源自维护）。 |
| 96 | SIMIT | 哥本哈根+Maryland 系 | arXiv 2611.00053 (2026.11) | **[有意思]** 测试时自造训练数据：**先指定答案再实现图像**（受控解，区别于会固化错误的同意/自评估）+多阶段验证与难度过滤；17 基准超既有自改进法，最佳 **+7.20%（FT）**、训练免费 ICL +6.98%（小底座 BAGEL-7B）。 |
| 97 | A Cross-​Scenario Survey and Analysis of Self-​Evolving Multimodal Agents | 机构待核 | arXiv 2611.14256 (2026.11) | 四场景（多模态推理/生成/GUI-Web 导航/具身操作）×三段环；机制重铸为**「预置任务结构资源换稀缺因子」的权衡**，给出 *​*​portable/​conditional/​blocked/​redundant 四级移植判定** 与 matched-​budget 可证伪测量法。 |
| 98 | More Memory, Worse Agents | UCSD 系 | arXiv 2610.27406 (2026.10) | **[有意思]** 存储推断抽象（规则/摘要/技能）会经「抽象→执行→再抽象」循环**再生错误（error reproduction）**；*​*​Anti-​Persistence*​*​：只存轨迹与结局、按先验结局自适应现构指导、用后即弃；跨层第二例「持久化伤害」。 |
| 120 | HookEvo | 机构待核 | arXiv 2611.27294 (2026.11) | 运行时 hook 上协同插件进化（DeepSeek Harness 实例）：单候选可**联合改可执行插件处理器与其共享状态**；每轮诊断→matched 配对评测→保留进下轮；冻结 Qwen3-4B 上 *​*​95.​41/​70.​56/​48.​17/​41.​67%​*​*​（ALFWorld/​DBBench/​WebShop/​OSBench）——**edit 范围越宽增益越大**。 |
| 121 | RemoteEvolver | 机构待核 | arXiv 2611.27110 (2026.11) | 遥感 harness 持续进化：工具按需获取+验证成功经验蒸馏成跨任务可复用技能；Earth-​Bench/​OpenEarthAgent-​Bench 较初态 *​*​+​8.​18/​+​23.​86pp*​*​、超 SOTA +​6.​77/​+​17.​10pp（部分缺工具场景增益更大）。 |
| 122 | Search-RSI | 机构待核 | arXiv 2611.27780 (2026.11) | 沿能力前沿扩搜索世界：策略诊断半掌握区→**新任务连同其证据一起长出来**→probes 分歧进 RL、够不着的当自己的 hint 示范；*​*​unreachable negatives 积累**问题命名+改进者冻结损失 3.2 点；九基准 **+9.8/+9.5（9B/27B）**，7.0 点仅世界一致性给不了。 |
| 123 | EvoTER | 机构待核 | arXiv 2611.27797 (2026.11) | 具身工具技能自进化三角色（Explorer 记轨迹/Diagnoser 蒸技能/**Validator 仅当完整任务成功率升才保留修订**）；仿真 *​*​53.​60→​80.​40%​*​*​、真机长程 *​*​20→​80-​100%​*​*​+​技能库吸收部署后才加入的新工具功能。 |
| 124 | ZhuLong-SE | 机构待核 | arXiv 2611.26912 (2026.11) | EDA 脚本治理式自进化：三层记忆+**真值锚定+证伪过滤+held-out 回滚+防泄漏检索**四件套；EDA-​Eval-​PyAether 158 任务 **92.4% pass@1**、实例不相交测试集自进化超人工经验基线 **2.5pp（80.0 vs 77.5）**；关掉自进化仍强。 |
| 125 | Meta-RTL | 机构待核 | arXiv 2611.25891 (2026.11) | RTL 优化 harness 进化（模型/EDA 流/预算固定、只进化搜索程序）：WNS/TNS 违例 *​*​−​7.​8%​/​−​11.​0%​*​*​（20 设计）+**未见设计迁移 −​20.​5%​/​−​14.​0%​、面积 −12.6%**；三搜索机制消融。 |
| 126 | EvoMem | 机构待核 | arXiv 2611.25889 (2026.11) | 长视频检索技能自进化（技能=外部 policy patch、按验证集答案正确性状态转移给奖励、免训参数）：四基准平均 **60.1%（+8.6pp）**；时觉记忆索引+过程级指导。 |
| 127 | AHE-Beta | 机构待核 | arXiv 2611.24924 (2026.11) | **需求中心 harness 进化**：模拟用户提 issue→团队式通用化修改→需求驱动选择（解决已验证需求+过审）；held-out pass@1 **21.9→33.3% 且 token −40.8%**；盲测人类 A/B **31/48** 偏好；跨底座 GLM-5.3 +​15.​8%​/​DeepSeek-​V4.​1-​Flash +5.3%。 |
| 128 | OpenKAGE | 机构待核 | arXiv 2611.24302 (2026.11) | 开放世界 agent 群终身学习：两层知识（情境记忆/带适用条件的可迁移经验）+共享知识图谱语义整合+可执行技能 verbatim 共享；Minecraft 达高级科技里程碑，累积知识迁移到新初始化的不同底座 agent 群。 |
| 129 | JevRSI | 机构待核 | arXiv 2611.22432 (2026.11) | System-​1/​System-​2 协作：异步 System-2 开发模块化 harness（程序/状态记忆/世界模型+效用驱动检索）、System-1 低延迟执行；**System-2 干预随 harness 进化递减**=成本摊销；三数据集匹配或超 LLM agent。 |
| 130 | Tripwire | 机构待核 | arXiv 2611.27182 (2026.11) | **[有意思]** 事件驱动 harness：agent **自编程中断（TRIP）**，解决 turn-based 调用预训练机器人策略时的人扰盲区（决策不能等调用返回）；**训练免费**，多数控制步无需新推理。 |
| 131 | RoHa-SGG | 机构待核 | arXiv 2611.27529 (2026.11) | root-cause 诊断→定点修 harness（RCA agent 定位失败组件→诊断→改推理代码，SGG 模型冻结免重训）；「修在失败处」=弱项引导的 harness 版，域窄（SGG）。 |
| 132 | Benchmarks' Last Exam | 机构待核 | arXiv 2611.27622 (2026.11) | 749 任务×8 前沿基准×767 评测的**任务级质量审查**：prompt/环境/grader 是否对「什么算成功」一致、确认缺陷朝哪个方向动分数；**基准题目本身也会坏**（评测器之外的题面卫生线）。 |
| 133 | The Illusion of Evaluation | 机构待核 | arXiv 2611.26923 (2026.11) | 模型级/固定 harness 评测的证据**不必然迁移到部署产品**：工具/权限/数据访问/产品配置与交互产生的风险（部署前失效路径/暴露/结局分布未知）。 |
| 134 | Exercised, Rarely Recovered | 机构待核 | arXiv 2611.27090 (2026.11) | 50 个 agent harness/运行时的**恢复机制**证据分级（12 持续运行时+26 coding harness+12 研究运行时；数据收集前冻结协议+双盲编码+仲裁+复核）：练习罕见、恢复更罕见。 |
| 135 | STEMBench | 机构待核 | arXiv 2611.24321 (2026.11) | postdoc 级科学问题按**领域自有 figure of merit** 评分（12 题×高能天体物理/神经科学）+两个人类测量锚（submissible/​unpublished 团队）——无标准答案域的测量解。 |
| 136 | Done, But Still Working | 机构待核 | arXiv 2611.22901 (2026.11) | anytime evaluation：6,000 runs 回放+隐藏测试对中间补丁计分——自测通过后继续干的边际价值 vs 早停节省（八开源模型×两 scaffold）；停止时机=被忽视的测量维。 |
| 137 | Evaluating Governed LLM-Driven ML Experimentation | 机构待核 | arXiv 2611.23678 (2026.11) | 治理 harness 评「实验过程」而非「最优分」：控制面（非 LLM）管试次生命周期/编辑范围/保留-丢弃+每试次一条可溯记录；按怎么到的评，不是按到多高评。 |
| 138 | Separating Automation Gains from Agent Contributions in AI-Assisted Model Validation | 机构待核 | arXiv 2611.27094 (2026.11) | 归因协议：**LLM-free 控制臂（P1）**既当回退又当对照，agent 只记 P1 报不出的 fault；decoy 误报计费+无效输出计 miss（银行模型验证域），把确定性收益从 agent 贡献里剥掉。 |
| 139 | Do Alice and Bob Dream of the Oracle | 机构待核 | arXiv 2611.27729 (2026.11) | 自主密码分析：非引导模型卡在**权威幻觉**（文献说 route 坏就投降）与 **wishful thinking**（一厢情愿当解）两陷阱间；密码学可执行真值=天然验证器。 |
| 140 | From Seed to BLOOM | 机构待核 | arXiv 2611.26517 (2026.11) | 自主长出更好的乱序 CPU 核：小团队用 LLM agent 链覆盖性能建模/RTL/ASIC 约束（工业大团队的工程量）；CPU 微结构域自主生长。 |
| 141 | Cyber-​Physical RSI for AI-RAN | 机构待核 | arXiv 2611.25619 (2026.11) | 电信 RSI 案例：任务导向 student 模型+实验规划 coach+**可校准虚拟环境**+物理宿主 agent，物理测量组织为模型适应与后续实验规划的双重证据（乒乓切换实现）。 |
| 142 | System-One RSI | 机构待核 | arXiv 2611.26007 (2026.11) | guided practice 内化为 **System-1 快通道**（肌肉记忆类比——练习内化线）；内化的免训练形态候选，细节待深读（凭摘要）。 |
| 143 | Think Offline, Act in Real Time | 机构待核 | arXiv 2611.24590 (2026.11) | 实时视觉游戏自改进双通道：model-​as-​policy（实时分块——已提交动作继续执行同时推理）vs code-​as-​policy（轮间写测改程序）；训 2B 控制器；两通道何时谁赢=部署经济学。 |
| 144 | Space-X | 机构待核 | arXiv 2611.24004 (2026.11) | 空间推理自进化证据链：执行 agent（获取/关联/判证据+角色记忆）+控制 agent（诊断证据链断点）——**更多工具≠更好推理**；证据链完整性=过程级验收。 |
| 145 | Safe Personal RSI | 机构待核 | arXiv 2611.23651 (2026.11) | **[有意思]** RSI 限于 **prompt 更新的安全评估+修复**（健康助手 Kicker）：提议/现役指令双测→重复失败案例→暂时撤销引导修复→**安全+任务双门**，不过不采用（保守失败）；指令更新会改变披露/服从/报告。 |
| 146 | Self-​verifiable LLM-driven science and why it needs human researchers | 机构待核 | arXiv 2611.26754 (2026.11) | LLM 科学为何仍需人类研究者：**复算成本（而非生成能力）是当前瓶颈**；数学的 Lean/Coq 式解法能否泛化到科学；L4 验证成本侧立场文（验证是稀缺资源）。 |
| 147 | In Situ Training of Optical Neural Networks by Coding Agents | 机构待核 | arXiv 2611.23875 (2026.11) | **[有意思]** coding agent 从纯测量训练光学网络（optics as code：harness 返回探头图像、每请求须一个假设）——免专家校准模型、免梯度试错；**物理 in-loop 权重训练**「agent 训练物理硬件」first case 级声明；**边界：轻评估批次⑦** |
| 148 | Do LLM Agents Still Need to Be Told How to Self-​Improve?​ | 机构待核 | arXiv 2611.23219 (2026.11) | 给定原语/资源/通用目标，agent 自构自学习算法（gameplay 测试床）；元层第三种「元」=**算法本身的设计权下放**（连 #111 Improver/#62 预算结构化）；**轻评估批次⑦** |
| 149 | Values Shape What Self-​Improving Coding Agents Build | 机构待核 | arXiv 2611.23067 (2026.11) | **[有意思]** 持久指令文件里的价值观声明（**Schwartz 四型**）改变自改进 coding agent **造什么**（不止造得多好）；自改进的目标塑形=对齐侧，人类仍握「想要什么」的输入位（连 #145）；**轻评估批次⑦** |
| 165 | HyperHarness | 机构待核 | arXiv 2611.29062 (2026.11) | **[有意思]** 学一个共享的 history→​harness 生成器：单一共享记忆工作流省但僵硬 vs per-user harness 优化定制但部署评估贵+监督稀疏；从训练用户的**下游任务分数**监督下迭代精炼共享生成器（无参考 harness/不动回答模型），部署时冻结生成器从历史单趟合成用户专属检索/引导代码；三基准×三回答模型 9 设置 7 最佳、最高 +5.95 点、**回答时 token 削减 90.32%**；**元层摊销** |
| 166 | MORSE | 机构待核 | arXiv 2611.30011 (2026.11) | **[有意思]** 流式记忆 harness 的开放式自动研究：递归失败按因分组→**搜论文/模型卡/代码找可适配方法或预训练感知模型**（编辑器不再只靠自己先验+预定义工具）；引入新感知能力时连记忆存取一起改；OVO-Bench：Qwen3-VL-8B harness 0.30s 平均、**75.1%**（同冻结底座第二好 +3.1 点）；**触发器：检索质量审计（引错文献风险）** |
| 167 | Improving the Improver | 机构待核 | arXiv 2611.28680 (2026.11) | **[有意思]** 「改进改进者」的医疗控制论：现有 RSI 在高噪声域的**反馈模糊+开发集过拟合**——PID 三诊断角色评候选修改批（P 隔离当前失败模式/I 综合过往试验纵向证据/D 估响应动态与回归风险）；选中计划编为行为契约分阶段探针+独立采纳裁决；3B 激活开源权重上演进化临床 agent，最高 **+6.27 C-index**、胜易过拟合 RSI 基线、接近带 CliAgent 的前沿专有模型 |
| 168 | MMMem | 机构待核 | arXiv 2611.30287 (2026.11) | 任务感知多模态记忆：完成任务的**经验固化**四策略（源链接多视图记忆/源生成任务双层对齐——warm-up 固化外部记忆+​self-​training 适应参数/同一 VLM 蒸馏完成任务为经验/任务感知检索+源支撑复用）；Qwen3.5-9B 上 LoCoMo *​*​+​36.​9%​*​*​/​Mem-​Gallery +​17.​6%​/​LooGLE v2 +15.2% 相对最优基线；**固化什么决定复利还是复错**（触发器：错误固化率审计） |
| 169 | DriveDreamer-​RSI | 机构待核 | arXiv 2611.30671 (2026.11) | 驾驶感知+生成数据双 RSI：外环 **Gap-Guided Target Adaptation**（从当前感知缺口生成标注视频、训练后更新目标）+内环 VLM agent 迭代编辑场景；跨轮从执行经验与下游学习结果提炼可复用构造建议；nuScenes：超数据集回放基线 **+4.09 mAP/+4.13 NDS、只用约一半合成帧**；=​Curation-​Bench 环的感知版 |
| 170 | Real2Worlds2Real | 机构待核 | arXiv 2611.31098 (2026.11) | 机器人 Real2Sim2Real 自改进规模化：工具编排 harness 从有限视觉观测+任务描述构造忠实数字孪生、扩成物理可执行的「**数字表亲**」；agent 自适应选工具、用视觉/执行反馈改几何与物理行为，在其上协调数据生成/策略学习/精炼；**验证过的程序蒸馏为可复用技能**；世界保真度与真实迁移均改进、增益随世界多样性与交互数据量增；技能复用再提速 |
| 182 | Mayfly | 机构待核 | arXiv 2611.32264 (2026.11) | **[有意思]** **RSI 专用系统层首作**：RSI 代际的 session KV 生命周期（同代共长/齐批释放→突发后衰减的带宽管理）——**RSI 工作负载第一次有专用存储系统**；**触发器：被 RSI 系统采用/venue** |
| 183 | RecurSciBench | 机构待核 | arXiv 2611.32508 (2026.11) | **评测线**：数据驱动科研 RSI 基准（可执行+科学可验证任务+跨任务迁移测量）——Q6 侧尺子家族；**触发器：深读（任务覆盖/防泄漏设计/迁移度量）** |
| 184 | EvoLink-​Bench | 机构待核 | arXiv 2611.34400 (2026.11) | **评测线**：长程相互依赖任务流上的 self-​evolving agent 基准——「从过去交互学、改未来行为」的流式评测；**触发器：深读（流设计/漂移测量/防泄漏）** |
| 185 | EvoSkill3D | 机构待核 | arXiv 2611.38648 (2026.11) | **评测线·技能中心**：3D coding agent 的技能 RSI 基准：反馈习得/跨任务迁移/多技能组合三度量——技能库线的尺子；**触发器：深读（技能单元定义/组合度量）** |
| 186 | VenusOCR2.0 | 机构待核 | arXiv 2611.32617 (2026.11) | **L1 数据路·防塌缩有界化**：1B OCR 模型配**有界 RSI 数据引擎**（bounded RSI data engine，「防自训塌缩」显式设计目标）——#04 模型塌缩意识第一次做成**引擎内的界**；**触发器：深读（有界机制/塌缩对照/数据引擎环结构）** |
| 187 | OVOK | 机构待核 | arXiv 2611.32185 (2026.11) | **域应用 RSI**：视频关节机器人状态估计（病态逆问题）的 RSI agentic 框架；**触发器：环结构核/增益读数/机构核** |
| 188 | PhyEvo-​Mic-​RSI | 机构待核 | arXiv 2611.32325 (2026.11) | **域应用 RSI·L4 科研**：电镜原子结构分析的物理引导+专家知情 RSI——把一次性人工修正转成持续改进环（缺陷/界面判定标准化）；**触发器：环结构核/专家角色** |
| 189 | Can Its Own Misses Teach an MLLM to Find Small Brain Metastases? | 机构待核 | arXiv 2611.33836 (2026.11) | **自误学习·L1 数据路**：MLLM 从自身漏诊学小病灶检测（前沿模型 30% 检出率困境）——「**自己的错误当教师**」的自产信号（STaR 筛对纪律的医学版）；**触发器：深读（miss→样本管线/退化控制）** |
| 190 | Agent Learning from Single-​Feedback Deployment Experience | 机构待核 | arXiv 2611.35765 (2026.11) | **部署期自改进·稀疏反馈**：部署后用户不愿反复评——单次反馈下的 assistant 改进（不能建评估集的场景）；稀疏信号端点；**触发器：深读（单反馈学习机制/退化风险）** |
| 191 | Gated Recursive Self-​Improvement for Robot Policies | 机构待核 | arXiv 2611.36868 (2026.11) | **具身 RSI·门控**：模拟器成功反馈下的多轮自练——**留存的策略生成下一代练习**（每代留存塑造下一代）+程序适应；门=验收纪律；**触发器：深读（门设计/复利 vs 单步/漂移控制）** |
| 192 | Reinforcement Building | 机构待核 | arXiv 2611.36559 (2026.11) | **L3·安全侧**：防御性安全 agent 的自改 harness——**攻守不对称**（攻找一洞/守找全部）下的 harness 自改进；**触发器：深读（harness 改动空间/防御增益度量）** |
| 193 | TeachRSI² | 机构待核 | arXiv 2611.38690 (2026.11) | **多模态 RSI 方法**：现有 RSI 只改外部指令/程序/触发规则（参数冻结）——把视觉交互经验学成**结构化关系**变可复用能力（记忆→能力升级路径）；**触发器：深读（关系→能力管线/与技能库线对比）** |
| 194 | RECAST | 机构待核 | arXiv 2611.40290 (2026.11) | **L1 训练式 RSI·蒸馏路**：VideoLLM 的训练式递归自改进（奖励学习+教师引导优化交替）——回流轴蒸馏路的视频域形态（连 #163 TT-RSI）；**触发器：深读（教师角色/防退化机制）** |
| 195 | Pushing the Error Frontier | 机构待核 | arXiv 2611.40408 (2026.11) | **L1 蒸馏路**：长程 agent 早期好后期卡——GRPO 结果反馈不指位瓶颈；**前沿对齐自蒸馏**定位并推「错误前沿」；**触发器：深读（frontier 定义/增益/与 #194 合读蒸馏路）** |
| 196 | PlayCompass | 机构待核 | arXiv 2611.36378 (2026.11) | **验证器演化**：免训练游戏生成 RSI+**视觉接地的演化 rubric**（固定 rubric 漏新兴改进机会→评分标准随对象一起进化）——验证器不再是固定外锚=验收线新形态；**触发器：深读（rubric 演化规则/防退化/固定 rubric 对照）** |
| 197 | RecurNav | 机构待核 | arXiv 2611.39306 (2026.11) | **记忆演化**：免训练导航 harness+时空路线记忆+**递归演化经验记忆**（冻结 VLM、从失败改进后续决策）——L2/记忆线的失败驱动自演化；**触发器：深读（记忆更新规则/增益归因）** |
| 198 | LabApprentice | 机构待核 | arXiv 2611.40568 (2026.11) | **具身 RSI·稀疏反馈双约束**：湿实验室测量只告诉你成没成、不告诉你哪错+物理实验贵——harness 级 RSI 在「**低试错预算+弱诊断信号**」下的形态；**触发器：深读（诊断工具/经验预算）** |
| 199 | Code2RSI | 机构待核 | arXiv 2611.40749 (2026.11) | **世界模型 RSI**：real-to-sim 代码世界模型——**视觉合理≠物理忠实**，RSI 环拉齐任务满足度；**触发器：深读（环结构/忠实度量）** |
| 200 | AgentAssemble | 机构待核 | arXiv 2611.40798 (2026.11) | **域应用 RSI**：关节 3D 资产装配（位姿/轴/枢轴正确性）的自改进 agent；**触发器：增益读数/venue** |
| 201 | CytoCoScientist | 机构待核 | arXiv 2611.37495 (2026.11) | *​*​L4·​within-​task RSI**：固定模型参数下生物信息学自主研究的多阶段 within-task 自改进（检索/算法开发/开放式探究）——「**同任务内自改**」的边界定义值得读；**触发器：深读（within-task 边界/防泄漏/增益归因）** |
| 202 | BioMed Harness | 机构待核 | arXiv 2611.41288 (2026.11) | **域应用·有界工作流 RSI**：乳腺癌液体活检平台「**可测量自身工作流的自改进**」+全程可溯源——医疗域的有界形态；**触发器：自改进测量设计核** |
| 203 | Weaving 3D Physics and Property Models on a Self-​Improving Molecular Loom | 机构待核 | arXiv 2611.38107 (2026.11) | **工业管线自改进**：3D 分子生成/性质预测/势能模型在工业发现管线里的自改进编织（**OOD 代理误差追踪**）；**触发器：环结构核/增益读数** |
| 204 | Palimpsest | 机构待核 | arXiv 2611.40627 (2026.11) | **L2 信念层自改进**：问题前先建可执行空间世界、证据到来自演化修正（空间信念的 agent 级修正协议）；**触发器：深读（信念更新协议/防误差累积）** |
| 205 | Proactive Monitoring and Mitigation of Reward Hacking in Recursively Improving AI via Representational Effective Theory | 机构待核 | arXiv 2611.37159 (2026.11) | L5 治理线：用表征有效理论（RET——隐状态宏状态+动力学）**主动监控递归改进 AI 的奖励破解**，建立部署后新行为的事前探测框架；触发器=深读（宏状态有效性/实验规模/与在线检测对比）。 |
| 206 | AgentDoG2 | 机构待核 | arXiv 2611.41434 (2026.11) | L5 对齐线：长程 agent 涌发风险的高效对齐框架，是 #158 深读所用对照基线 **AgentDoG 1.5 的直接后作**（41 人团队=家族班底延续）；长程风险的分类/评测/缓解三合一。 |
| 210 | Foundation Model Self-Play | 机构待核 | arXiv 2507.06466 (2025.07) | 〔域:A〕 形态①：基础模型生成策略代码、对手即自身，self-play 数据回灌同一策略；FMSP 用代码生成**跨越策略空间局部最优**，含 NSSP 纯多样性分支。 |
| 211 | Learning to Continually Learn via Meta-​learning Agentic Memory Designs | 机构待核 | arXiv 2602.07755 (2026.02) | 〔域:A〕 形态③：Meta Agent 在**可执行代码空间**开放式搜索记忆设计，替代人工设计的记忆模块；记忆设计从人工固定改为可搜索的代码工件。 |
| 222 | Mixture of Policies | 机构待核 | arXiv 2612.00939 (2026.12) | 〔域:B〕 形态③：编码代理读回放缓冲与人观察，在冻结策略外**自写 TAMP 包装**并在仿真中迭代，无训练；阶梯 17.​9→​22.​8→​26.​7（+LoRA）→30.4（+RSI）；RSI 单独把 15 任务 11→81/150。 |
| 223 | RISE-DMD | 机构待核 | arXiv 2612.01483 (2026.12) | 〔域:A〕 形态①：Reward Score 场只用当前学生自产样本及其奖励训练，再更新学生、学生再产下轮数据；SD3.5 Medium 六项指标中 **五项最高**（含三项未用于训练）；理论给出各时刻总体最优场，无共演化对照。 |
| 234 | LoopEngine | 机构待核 | arXiv 2612.06147 (2026.12) | 〔域:B〕 形态①：部署 rollout（成功+失败）回灌同一策略，组内比较并**跨轮比较**以在结果全同时仍有反馈；跨轮比较是为避免组内结果全同的无梯度退化；摘要只给定性「一致提升」、无数字。 |
| 254 | SkillContour | 机构待核 | arXiv 2612.10097 (2026.12) | 〔域:A〕 形态③的环元素：研究自进化 agent 把补丁合并成技能这一步的失真，人在环审阅+重放；**自动合并会误述来源补丁并降低下游表现**；14 人对照研究；经审阅的技能下游更好。 |
| 259 | Mathes | 机构待核 | arXiv 2612.10899 (2026.12) | 〔域:A〕 形态③（弱）：evolving advisor 把自身修复结果抽象成可复用策略并指导后续修复；摘要无具体数字；称超 GPT-6 Astra 且跨基座、跨 coding harness 一致；未见消融。 |
| 261 | AgentCR | 机构待核 | arXiv 2612.11277 (2026.12) | 〔域:E〕 形态①：推荐行为结果转成**保先验的决策监督**回灌排序策略，反思留存经验更新偏好认知；摘要无具体数字；称能力获取把激进改排转为选择性干预、减少有害决策；公共+工业数据集。 |
| 267 | SELAS | 机构待核 | arXiv 2612.12551 (2026.12) | 〔域:E〕 形态③（弱）：meta agent 依失败诊断蒸馏启发式、改主 agent 技能，下一轮用改后技能。LEXam 召回 0.262→0.452、F1 0.161→0.349；**单基准、无对照、无跨任务迁移证据**。 |
| 268 | Guarding Memory Validity | 机构待核 | arXiv 2612.12580 (2026.12) | 〔域:A〕 形态③/④：代理自维护持久记忆（schema+版本化内容**互验互修**），研究对象是记忆编辑的有效性。SCOPO 对中间记忆状态打分以罚错误持续；但有效性与 schema 健康由**同一策略自评**（准则 6）。 |
| 269 | Listen, Look Up, Learn | 机构待核 | arXiv 2612.12673 (2026.12) | 〔域:A〕 形态①：模型自纠错生成伪标签→训自己→下一轮再纠错，**无外部模型过滤**。四个 ASR 模型两域一致提升；推理不用词典 WER 降 3.61–10.24pp；未解词在损失中屏蔽；准则 6 自验风险降档。 |
| 275 | CAMEL | 机构待核 | arXiv 2612.12962 (2026.12) | 〔域:A〕 形态①：自产任务+自训的五轮递归环（Video LLM），但增益极小。motif 诊断引导补弱项+**零帧盲测滤语言先验**；峰值仅 +0.57pp（全基准）/+1.30pp（Video-Oasis）。 |
| 279 | Reference-​Free Skill-Based Self-​Evolution for Professional Work | 机构待核 | arXiv 2612.13587 (2026.12) | 〔域:A〕 形态③：技能由 LLM 批判轨迹后生成并自验证保留，**无外部验证器/评分表**，环闭在代理自身。GDPval +5.0、迁移 JobBench +4.3；自验证是瓶颈：批判质量决定候选有用性，验证决定是否留对。 |
| 290 | LoopROS | 机构待核 | arXiv 2612.16642 (2026.12) | 〔域:B〕 形态③：**约束即策略**，逻辑约束（ICL）自评结果并复用经验、物理约束分段调轨迹，实机闭环。自称最早的实机 RSI 演示之一；RoboDojo 80.33% 第一；结果评估由自家 ICL 承担（准则 6）。 |
| 295 | RedRSI-Serve | 机构待核 | arXiv 2612.18163 (2026.12) | 〔域:D〕 形态③：代理流的选择与各自内部工作流跨轮元演化，并改自己跑的服务引擎层。**无损保真门+免重启热更新**使单次验证延迟降 90%；摘要无 MFU/成功率等基准读数。 |
| 297 | Thinker-RSI | 机构待核 | arXiv 2612.18668 (2026.12) | 〔域:B〕 形态③+①：Harness RSI 改策略/编排/恢复，Policy RSI 用执行反馈改模型。双环在 UBTECH 人形真机与三个仿真基准上验证，但**摘要无任何数值或对照**。 |
| 299 | PolyCoSci | 机构待核 | arXiv 2612.19022 (2026.12) | 〔域:C〕 形态④式：agent 从自身 MD 结果改写下一轮家族选择，家族切换带对照臂。两战役各 80 次预算，**27/30 次清完四目标**；换族后一轮清靶，对照沿 GNN 排序再试 26 个无一过 0.55。 |
| 306 | DriveRSI | 机构待核 | arXiv 2612.22613 (2026.12) | 〔域:B〕 形态①：自探失败集→GRPO 训自己；评估器与策略在同批候选上联合后训练，每轮重选失败集并精修评估器。NAVSIM 92.1 PDMS 等四项 SOTA；但**评估器=自家想象**（准则 6），无评估器协同的对照。 |

### T4 轴外谱系参照

| # | 论文 | 机构 | Venue | 一句话核心 |
|---|------|------|-------|-----------|
| 33 | Constitutional AI / RLAIF | Anthropic | arXiv 2022.12 | 自我批评-修订闭环+AI 反馈训练——"以自身反馈当训练信号"工业先驱（轴外：对齐方法本体） |
| 34 | AlphaTensor | DeepMind | Nature 2022.10 | RL 发现矩阵乘新算法——工具层自动算法发现先驱（AlphaEvolve 谱系前传） |
| 35 | NAS/AutoML 谱系 | 多机构 | 2017-2019 | "自动设计模型"的上一代自动化浪潮及其平台期——RSI 预测的历史对照组 |
| 36 | Altman 系列文章（Reflections / The Gentle Singularity） | OpenAI | 博客 2025 | 头部厂商"AI 已在改进 AI"叙事——立场样本非证据，待时间检验 |

## Takeaway

> 领域现状与方法论快照（2026-12）。单篇 [高价值] 的一句话结论见 [`docs/关键Takeaway.md`](docs/关键Takeaway.md)；全部横向结论见 [`docs/RSI全景图与核心未解决问题.md`](docs/RSI全景图与核心未解决问题.md)。


**一句话：环已经能转，改进确实在发生，但"改进改进能力"这件事第一次被直接测量，答案是还没有点火。**

- **L1 权重**：可验证域已工业可用（#09 数学上自生成数据超人类数据 / #37 十个 agent 自主后训练关掉 76% base→Instruct 差距）；自评会漂移，权重自改线小模型自伤（#102/#154/#155/#156）
- **L2 上下文**：**有外部反馈才有效**（#11 单元测试下 HumanEval 91%）；纯内在自纠错有受控反例（#03）
- **L3 代码/工具**：**最活跃、落地最快**——#05 AlphaEvolve 已生产部署（回收约 0.7% 全球算力），2026H2 六个厂商同季度入场
- **L4 流程**：复现型工程在被吃掉、原创研究未触及（#21 复现 21% vs 博士 41-77%；Scale RSI Bench 最好仅补上 29.7% 差距、**预训练类无一模型超 6.2%**）
- **L5 治理/测量**：监督瓶颈是研究问题不是硬墙（#08）；盲评人竞场成 L1 外部验证器范式（#37）；经验复利读数≈0（#57 最好系统 23.3% 全通关）

**核心判断**：L3 先于 L1 工业化，因为工具层的验证器是**现成的**（编译/执行/benchmark），权重层的开放域验证器还不存在。**验证器瓶颈 > 算力瓶颈 > 算法瓶颈。**

**闭环四道关的可靠度**
- **信号**（reward 从哪来）：可执行验证是唯一可靠闭环，自评默认降半档（准则 6）。反例：#208 base 排名不保 SFT 排名 ρ=0.438；#99 KL 单调降而净正确 +78→−13；#235 换提示协议（few-shot↔zero-shot）让 15 个基准里 **14 个榜首换人**，而四个前沿基座均分只差 0.58 分。
- **选择**（怎么挑更好的）：选择器认不出"更好"——#103 选择不比随机好、方法排名<运行间方差；#171 平凡对手从处方变裁判；#235 抬到元层：演化出的编辑者不稳定优于初始编辑者。
- **验收**（怎么决定收不收）：12 月最大变化，见下。
- **记忆**（经验怎么带走）：从"多存点经验"变成有定理的学科——无记忆的自博弈课程卡在 O(k⁵/L²)，**存下父节点反向提议就把容忍度提到 (ln2)/L，差一个 L 的量级**（2611.40652）；反面：#98 error reproduction、Ambient Authority（学到的记忆跨授权上下文泄漏 ×1.7~3.2，须打作用域标签）。

**2026-12 的三个转折**
1. **验收门成主线**（六篇独立收敛）：TAME（无锚时 30 次运行中 13 次"丢掉一整类而均分上升"，终态看不出）、BranchCert（平均只读 19.4% 评分表即判决、零错判）、Onus（预注册配对门把纯噪声误收 30%→0.07%，**并查出 12 项已报增益仅 1 项可复核**）、LDV-RSI（32B 本地 judge 收下 13/26 诱饵、0/6 真改进）、PESCO-RSI、StageGate-RSI。
2. **"改进者有没有变强"首次被直接测，三篇独立结论一致为否**：#235（拆开编辑者/被改对象；**只加一句"评估日志在哪"就收窄了 Hyperagents 报告的优势**）、#291（同起点审计 DGM-H：定向 93.3% vs 29.2% 是真的，但附带回退未受控、held-out 净负——"**变强了，但只长了一半**"）、RSI4S-Bench（L4 自我修改对强弱模型均无净增益）。
3. **基建层 RSI 工业化**：DeepSeek 自建 RSI-Infra-Bench（28.8→41.5→48.1%）与 Ascend-Kernel-Bench（6.7→50.0→65.3%），同期 arXiv 六篇——**#39/#104 从两篇变赛道**。

**三个还没解决的**
1. **跨迭代的"自改进 scaling law"不存在**（本库头号问题）。12 月给两个新角度：改进能力没涨（#235）；**回退可预测 r=0.86、增益不可预测 r=0.55**（#291）——**当前可工程化的只有损失侧**。
2. **开放域没有验证器**。#291 的 Limitation 说死了：双账本需要可验证真值，开放生成/交互式设定是公开难题。**这是领域边界，不是单篇缺陷。**
3. **权重层还没被"改进能力"这把尺子量过**。#235 只测 harness 层、权重全程冻结，明说不排除更宽权限下成立——**权重自改线的读数不能用这两篇外推**。

**业界在赌什么**：同一个词两种态度——OpenAI 12-14 明说"不追求完全 RSI"并把 RSI 团队改名"研究智能"；DeepSeek 同日宣布"迈向国产 RSI"；Anthropic 45 页 219 情景模型给 2028 年底 >50% 概率超越人类顶尖；Scale 实测说"RSI 还没到"（29.7% / 6.2%）。**外推与实测两个数不能混着引。**

**本库沉淀的方法论工具箱**（可直接搬到任何自改进工作上）
`L_ex = L − ν_P`（回退减去父代自噪声，**L_ex≤0 = 破坏不超过把父代原样重跑一遍**）｜**编辑者优势**（两个编辑者改同一目标、同预算、同评估历史）｜`Δ²r = 编辑者项 + 目标项`（轨迹上的"加速"只有前者是 RSI）｜**「优势相对于起点」**（任何"自改获得 X"先问 X 能不能一句提示词给到初始版本）｜**类别统计 > 具体样本**（EB-Stats 反超 EB-Full 2.3pp）｜**平凡对手当裁判**｜**「把帮助拿走」对照**（撤技能/撤特权/撤提示，看增益还在不在）。

> 详细版与全部横向结论见 [`RSI全景图与核心未解决问题.md`](docs/RSI全景图与核心未解决问题.md)（2026-12 快照，已并入 12 月增补）。

## License

MIT — 见 [`LICENSE`](LICENSE)。
