# SIM / CRSI 深读分析（#207）

**arXiv 2611.18856v1（cs.LG，2026-11-13）· Self-Improvement Memory Enables Continual Recursive Self-Improvement**

## 1 出处与身份

- **11 人：Xin Yu（PSU，实习期工作）+ Fei Xia/Jiaqi Pan/Youbao Tang/Chengzhi Liu/Yanfei Chen/Ting Yu（Google Cloud AI Research）+ Adams Yu/Sicong Jiang（Google DeepMind）+ Lingzhou Xue（PSU）**——谷歌双部门（Cloud AI Research+DeepMind）署名坐实；一作实习生（footnote：work done while intern at Google）。
- **与 #113 GUARD 同班底连发**：Yanfei Chen 出现在两篇作者名单（GUARD 7 人全 Google Cloud，11-17；SIM 11-17 人，11-13）——微信文章「谷歌又连发 2 篇 RSI」的内部结构坐实：Google Cloud 系连发，SIM 早四天。
- **收录路径**：微信 PaperAgent 文章点名（2026-12-01 用户转链）→ 全文下载坐实。**sweep 盲区说明**：SIM 11-13 提交，落在洪峰窗（11-16~11-20）与轻评估⑨ 窗（11-24~11-30）**之间的盲区**——两轮 sweep 均未命中；GUARD 11-17 被洪峰批次⑦ 收编（#113）。日期窗口不是安全网：窗口间缝隙需要引用链/watch 补（本条即用户点名补网）。
- 四域：Coding（Terminal-Bench 2.1→4）、文本分类（3 数据集→8 数据集 suite）、Agentic Workspace（Harvey LAB→JobBench/GDPval/APEX-Agents 均值）、Engineering Design（EngDesign→Frontier-Eng）。

## 2 机制（§3——CRSI 设定+记忆结构）

- **CRSI（Continual RSI）设定命名**：harness 优化在 benchmark 换（跨数据集，模型钉死）或 policy 模型换（跨模型，benchmark+split 钉死）之后**继续**而非从头——要求保留可执行 harness 接口。此前 harness RSI 全部固定 (M, X) 设定内做。
- **SIM 记忆给优化器不给执行者**：m_i=(c_i,[(a_ij,o_ij,p_ij)]_j)——按**反复出现的根因**（如 premature completion）分组；每条 attempt 存：a=修改+理由、o=**预测+实际**任务结果（预测在评估前记录、评估后核验）、p=出处（域/基准/模型/轮次）。失败和回退也保留；同根因文本合并不丢历史。
- **proposer 与 selector 都读完整 SIM**（无检索无截断，进 system prompt）——记忆同时参与候选生成与选择；每条提案必须引用已有根因或命名新根因；只有被选中的编辑进记忆（含回归失败的实测结果）。
- **四条件对照（实验设计核心）**：Cold Start（种子 harness 空记忆）/ Harness Transfer（H_S 空记忆）/ Problem-Only Memory（H_S 只带根因）/ **Full SIM（H_S+完整记录）**——后三共享同一 H_S、同任务同预算。「留出集在环外」：只有 evolve-set 分数/轨迹进 proposer/selector/SIM；held-out 只做 before/after。

## 3 主结果核验（§4 逐条）

- **跨数据集六个设置 Full SIM 全最高**：超 Harness Transfer **2.43–4.35 分**、超 Problem-Only **0.20–6.06 分**。Problem-Only 混合效果（−1.82~+2.40）——**只带诊断不带编辑史和证据，经常不如不带**。
- **跨模型（Opus 5.5→Gemini 3.8 Flash）四个域 Full SIM 全最高**：超 harness-only **3.60–11.33 分**。**起点全部负迁移**：Opus 进化出的 harness 在 Gemini 上全部低于 Gemini 自己的种子 harness（缺口 0.60–5.48 分；workspace 68.41 vs seed 73.89）；Harness Transfer 三个域**终局仍低于 Cold Start**；Full SIM 在 workspace 68.41→**84.75** vs harness-only 68.41→73.42（微信转述数字坐实）。
- **十对配对研究（Table 3 逐行可查）**：十个独立 Terminus-2 源 run、每对同 H_S 同预算双臂——**9/10 胜、平均 +2.36（95% CI [1.05,3.68]、t(9)=4.06、p=0.003、signed-rank p=0.006、d_z=1.28）**；独立源 run 为分析单元（不是 rollout）。
- **模型世代链（Table 1）**：TB2.1 上 harness+SIM 沿 Gemini 2.5 Flash→3.5→3.8→4 Argon 传四代：CRSI 胜 Fresh RSI 3/4 代（3.5：76.8 vs 73.3、3.8：90.5 vs 88.9；4 Argon 反输 0.8：94.8 vs 95.6）。
- **一 harness 服三模型（Table 2）**：统一合成（三模型反馈合流）held-out 75.24 ≈ 逐模型进化 75.20 > 共享种子 73.28 > 顺序 CRSI 74.20。
- **源进化≠目标好起点**：源 RSI 六设置全部 +2.75~+6.41（源 held-out），但 FewShotAll 在目标 suite 72.92 起步低于 seed 75.72；harness-only 续到 74.12 仍低于 Cold Start 75.92，Full SIM 77.92。
- **AHE 源保留 trace**：225 rollouts 只丢 3（Full SIM）vs 4（Problem-Only）vs 6（Harness Transfer），同时 TB4 增益 6.67 vs 0.61 分。

## 4 深读金子（摘要外）

- **「错把继承物记成自己的」**（§4.4 案例解剖，全篇最生动）：无 SIM 的 run 拿到 Terminus-2 的 completion gate，**把继承来的 gate 错误归因为自己第一轮的编辑**、两次修 completion 死锁（不知道源头为什么这么设计，只好瞎修）；有 SIM 的 proposer 用 gate 的 rationale 与源结局**保留完成验证+按新需求加可行性 vs 最优性检查**——「需求传下来了，实现需要修订」。
- **Problem-Only 的反直觉**：只带根因（不带尝试史和实测）在六个设置里**可以比不带记忆更差**（−1.82）——诊断不配证据是负担：新优化器看到「这里有病」却不知道「什么药试过、有效没效」，重开旧方。
- **负迁移起点是常态**（跨模型 4/4 域、跨数据集 2/6 域）——「源上有效的 harness 在新模型上平均更差」给 harness 迁移线（RRSI/HarnessBank 的乐观读数）补了反向账：**不携带经验直接搬 harness 常常是负资产**。
- 预测-核验结构（预测哪些任务会被修好→评估后对照）=**把 #91 PACE 的预登记纪律做成记忆的字段**——每条编辑自带小预注册。
- P3 案例：目标轮 5/6 在同一诊断下追加修订检查+实测，**源尝试与未解决的预测对后续轮次保持可见**——记忆不是快照是分类账。
- Ethics 自认「self-modifying harness could satisfy an evaluator without solving the intended task」——held-out 反馈远离优化 agent、逐基准点名 verifier/judge、附录收了一条被接受但没修好目标任务的编辑（App F.2）——**验收线警觉在工业论文里的自觉形态**。

## 5 库内连线

- **#176 Solution Factory（昨天刚深读）——同构正面对照**：#176 的 C1=规则库跨 6 仓移植（工地版 CRSI：人门 port+0 复发弱证据）；SIM=同一问题的学术受控版（四条件同起点对照+十对配对 p=0.003）——**「改进携带物在新环境灵不灵」双证**（#155↔#176 是 L1↔L3，#176↔SIM 是工地↔实验室）。#176 的 pitfalls 条目（症状/根因/规则）≈SIM 的 (c_i, a, o)；#176 人门≈SIM 的 selector 读记忆。
- **#98 组织记忆/Anti-Persistence**：SIM=「改进过程的结构化组织记忆」——记忆内容是**改进决策及其证据**而非任务知识；GUARD 引用的 PAST-Bench 污染账正是 #98 线的测量化。
- **#154 处方家族**：四条件对照（同起点同预算）=「同接口同预算对照」在**连续优化**场景的推广——Cold Start/Harness Transfer 就是 CRSI 的「平凡对照臂」。
- **#103 分辨率账/验证虚高**：SIM 的预测-核验字段直接给「验证分数虚高」一个便宜的事后审计位（预测了哪些任务会修好 vs 实际修好哪些）。
- **#113 GUARD（同班底同批配对篇）**：SIM 管「经验怎么带」（记忆结构），GUARD 管「带回来的经验怎么不弄坏现状」（regret 分解+门）——**同一班底对 CRSI 两半问题的两篇连发**，合读才是完整答案。
- **#150-#153 数据配方簇**：CRSI 的「换任务分布继续优化」与配方线「换目标继续搜」同构——记忆条目的「评估上下文 p」就是配比线的环境指纹。
- **#180 Human-Steered Month-Long**：月级人导 vs SIM 的跨模型继续——「RSI 的时间轴从单 run 拉长到模型换代」的两种形态。

## 6 诚实边界

- **独立重复只在 coding**（十对）；其他三域每条件**单 run**（作者自认 compute 预算内）——六跨数据集/四跨模型的「全最高」是单 run 描述性读数。
- 兼容 harness 接口设定（不兼容的迁移不在范围）；优化器的规划/搜索程序固定（只测记忆变量）。
- SIM 作为完整程序评估（继承记忆+目标更新捆绑，未拆）。
- 世代链 4 Argon 反输 0.8 分——长链传递不是单调的（Table 1 自带反例）。
- **T1 检验**：十对配对 p=0.003+d_z=1.28 是强统计证据，但机制（LLM proposer/selector 读结构化文本记忆）无定理；跨域单 run。「连续 RSI」设定命名+受控证据形态接近实验级铁证但单机构无复制。**T1 触发器**：①CRSI 设定被第二机构独立采用（设定级被复现）；②记忆结构消融到字段级（rationale/outcome/provenance 各自贡献）；③跨模型负迁移起点（4/4 域低于 seed）被 harness 迁移线其他工作交叉验证。

## 7 遗留（深读新设）

- **记忆膨胀未测**：SIM 无检索无截断全量进 prompt——四域十轮尚可，长序列（月级/换代链）下记忆条目数的增长曲线没有读数（GUARD 的 ledger window L_max 是同班底对这题的另一半答案——两条线值得合并审）。
- 「错把继承物记成自己的」这种归因错误值得单独度量（misattribution rate）——连 #154 幸运编辑解剖（解释与操作矛盾）：**记忆缺失时优化器会编造归因**。
- 预测-核验字段可提炼为独立便宜审计项（不需全套 SIM）：任何 RSI 环的编辑日志加「预测将修好哪些任务」一列，事后即得校准读数（连 #171 验证虚高度量化）。

## 8 裁定

- **T2 [高价值] 直接入库（#207；引用链/用户点名→全文深读坐实，同 #150/#151 路径）**。理由：①CRSI 设定命名（连续 RSI：跨数据集/跨模型继续优化——此前全线固定设定）；②记忆给优化器不给执行者的机制位；③四条件受控对照+十对配对 p=0.003 的统计纪律；④谷歌双部门署名（准则 2）；⑤与 #176/#98/#113 三线的连线密度。
- 域标〔域:A〕（harness 进化·A 域主场）；线属：工业实战线（Google Cloud 连发）+组织记忆线（双挂）。
- **sweep 盲区教训入库**：日期窗口 sweep 有窗口间缝隙——11-13 提交落两窗之间被漏 18 天直到用户点名；触发器=下轮 sweep 前先跑引用链补网（新收论文的参考文献里查同窗未被收的邻居）。
- 与 #113 GUARD 组成「谷歌 CRSI 双联」：SIM=经验的携带，GUARD=经验的守门——批次㉗配对深读完成。
