# GUARD 深读分析（#113）

**arXiv 2611.23476v1（cs.AI，2026-11-17）· GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance**

## 1 出处与身份

- **7 人全 Google Cloud**：Minghe Zhang✉（共同一作）/Xuetao Kang✉（共同一作）/Yifei Ming/Yanfei Chen/Han Yu/Yufan Zhuang/Chen-Yu Lee——机构坐实（销轻评估⑦「机构待核」）；通讯 @google.com。
- **与 #207 SIM 同班底**：Yanfei Chen 重合；GUARD 晚 SIM 四天（11-17 vs 11-13）——谷歌 Cloud 系 CRSI 两连发的第二篇（SIM 管经验携带、GUARD 管经验守门）。
- 轻评估⑦ 已 abs 级入库 T2（洪峰批次 #113）；本批深读升格。
- 评测面：PAST-Bench（12 记忆家族）/EvoHarnessBench（hosted SDK+本地 gym 五域）/Drift Gauntlet（四条隐藏漂移流 12 blocks）/PRBench+Fin-Rate（法律金融专业套件）。

## 2 机制（§2-4——regret 引导的四段闭环）

- **问题的病理命名（全篇出发点）**：无外部 grader 的连续 harness 自改，**「反思和标量分把『编辑新弄坏的』和『本来就不会的』混成一个信号」**→三失败模式：局部过拟合（宽规则为近期失败写、破坏本来能做的任务）/灾难性遗忘（新编辑覆盖旧技能）/记忆污染（未验证条目累积膨胀）。多轮后 agent 可低于起点（Fig.1 左：先前 harness 在 drift 块间振荡、掉到基线之下）。
- **Analyze（配对方向性 regret）**：任务进執行前（Turn 0）自审器从 prompt+工具 schema 编**原子二元检查表 C(q)**（执行可验谓词：沙箱干净/实体 ID 有效/幂等；语义谓词：逐条约束/收件人/格式）；执行后逐谓词打分 r(τ,c)∈{0,1}。比较连续两代 incumbent：Δ_hurt=max(0, obey(c;W_{t-2})−obey(c;W_{t-1}))（**新伤**）、Δ_gap=1−obey(c;W_{t-1})（**旧缺**）、Priority=Δ_hurt+Δ_gap∈{0,1,2}——**回归的准则（1→0）排序恒高于同等未解缺口（0→0），掌握的（1→1）钉住防覆盖**（Prop 1）。三分诊断表（Regressed/Unsolved Gap/Mastered）只做注解不做手写算子。
- **Propose（免 critic 组相对适应度）**：并行 M≥2 候选 harness 在**同一 (W, B, Q)** 上评分——组内任务难度消掉、credit 隔离；组标准化 fitness Â_m 排序选 winner（β>|Q⁻|+γ|Q⁺| 罚伤大于奖功）；**最优-最差对比重写提案 prompt**（ContrastEvolve，任务 ID 清洗）。GRPO 的免梯度平移：无梯度步无 KL——Soft-HURT 门当 trust region。
- **Gate（Soft-HURT）**：晋升 iff 均分增益 > Hurt（被伤任务的组均分损失，超噪声地板 δ_noise）+hurt 任务数预算 h_max；局部误伤触发 **[iff <condition>] 前置收窄**（不删特化修复，收窄作用域）；被拒编辑进**拒绝账本**（去重记录防重蹈覆辙）。**部署时全关**：候选池/自审/门丢弃，单冻结 harness 单次 rollout（pass@1）。
- **三定理**：Thm 1（门保 gated buffer 上自评分非递减）；Thm 2（**稠密检查表评分去掉 1/ε 罕见不变量被动发现罚**）；Prop 1（配对优先级排序+精确钉住）；§4.5 样本复杂度 scaling law——作者诚实标注「**是渐近缩放律而非基准任务数下 non-vacuous 的有限样本证书**」。
- reference-free 的精确定义（§2）：solver/self-reviewer/distiller **永不接触** held-out 参考答案/测试用例/隐藏验证器 V*/oracle 技能/官方 rubric；但不算零监督——四类可观测结构（任务 prompt 分布/公开工具声明/自身轨迹与沙箱状态/自审器的逐准则判定）。

## 3 主结果核验（§6 逐条）

- **PAST-Bench（可塑性-污染权衡的正面解）**：不清理累积器（Hermes+/GEPA）procedural 80.8-81.5%/污染 0.167/更新留陈旧；激进重写器（RRSI/Meta-Harness）update 0.901-0.903 但污染三倍（0.500）、写精度 0.438-0.479；**GUARD：procedural 83.0%、mechanism 90.0%（vs ≤78.0%）、update 0.924（+13.3pp）、procedural 污染 0.000**、0.167 floor（10/12 家族 0 污染、0/48 家族损失）；单模型全 Opus：task 0.870+0.523 over W_0、污染最低 0.167 vs 0.208-0.250；全 Gemini-3.8-Flash：0.371→0.852。
- **EvoHarnessBench（hosted SDK）**：**80.80% ACC（+8.89pp over W_0、paired p=0.008；+6.28pp over Meta-Harness）**、solve 58.14%（25/43）、182/221 官方验证器检查（82.4% vs 基线 70.6-76.9%）、最少零分任务（3/43）；**唯一无负 transfer 臂**（BWT +0.85/+2.56、FWT 0.00——RRSI −4.50pp、GEPA −3.97 BWT、Meta-Harness −13.21 FWT、MemToolAgent −4.02/−4.98）；**tokens/task 降 54.5%（59,651 vs 131,032）**、MCP 调用 −22.5%、9.75 tasks/1M tokens（1.50× 最好基线）；playbook 紧凑 2,315 chars vs 4,538-10,013；0/43 预算耗尽（W_0 7/43）。
- **「FWT=0 是门弃权挣的」（全篇最诚实的读数）**：Soft-HURT 在 Stage v1 晋升（2,315 字 playbook、源自评 83.33→100、0 hurt）后**在 v2-v3 主动弃权**——「全部提升来自 Stage-v1 playbook」。「不再改」是门的一个合法输出。
- **Drift Gauntlet（单模型 Gemini 4 全角色、零强教师——严格自指）**：四流宏均 Final 73.22%、Δ_K **+3.30pp**、**Block Drops 0/12、唯一单调改进**（0→+2.12→+2.40→+3.30）、top 可塑性 +4.55pp+**0.00pp post-block forgetting**；对照 Hermes+/MemToolAgent 5/12 drops、RRSI 8/12 drops（净 −2.00pp）、GEPA 3/12、Meta-Harness 4/12。
- **门保真度审计（§6.4，验收线核心）**：**19/19 执行门控晋升 Δ_test≥0（15/19 严格>0）**——Drift Gauntlet 9/9、EvoHarnessBench 5/5、专业套件 5/5（PRBench Finance +28.57/Legal +5.77pp、Fin-Rate +6.25/+12.50/+12.50pp）；**绕过 Soft-HURT 跑被拒的 Calendar v3 候选→held-out ACC 和 solve 都降**（门拒对了——第四臂式对照）；**两层化消融**：一层 reviewer 给执行破损 trace 放行 22.2%（12/54）vs 两层 0.0%（0/23）、两层 +4.82pp ACC（75.98→80.80）。
- 组件消融：去 Analyze −7.33pp（4 阶段晋升回归多阶段技能域）、去 Soft-HURT **−10.35pp**（3/5 域回归）——**门是最大组件**；并行 M=2 pooling 胜等预算顺序单候选（81.08 vs 78.85、p=0.0267）+拒轮降 64%。

## 4 深读金子（摘要外）

- **「新伤 vs 旧缺」的分解是可搬的独立部件**：Δ_hurt/Δ_gap 只需连续两代在同一任务批上的逐准则 obey——**任何 harness/规则/技能演化环都能加这一对账**，不需要全套 GUARD。它把 #103「selection 分不出有益有害」和 #154「标量分混淆归因」从「指出」推到「修好」。
- **门弃权也是结果**：FWT=0 不是「没试」而是「试了三次两次被门挡下」——**连续 RSI 的正确终局常是不改**；与 #176 C4（人门在批准延期不在过滤）对照：GUARD 的算法门真的在过滤（有 rejection ledger），#176 的人门没有（0 rejected）。
- **[iff] 前置收窄不删除**：特化修复不因误伤被扔——收窄作用域保知识；连 #157「广覆盖反噬（误报 99.8%）必须配正常范围基线」：GUARD 的条件前置就是正常范围的显式化。
- **检查表=生成-验证不对称的工程化**：「长程生成耦合 N 约束会 seen-but-not-carried 漏项、执行后查单条原子谓词只要局部 O(1) 注意力」——IFEact 约束分解到多轮工具工作流的推广（Thm 2 的 1/ε 罚项是它的正式表述：罕见不变量靠端到端轨迹分被动发现的代价）。
- **单模型全角色设定**（solver/reviewer/distiller/evolver 同一 Gemini 4、零强教师）是**严格自指**的评测位——教师-学生配置单独测（双 regime 的目的性设计，作者明说：单模型隔离严格自指、跨模型显示可用蒸馏管道）。
- PAST-Bench 的**机制分**（写精度/召回/更新正确/留存/1−污染 的均值）——「记忆系统不能只看任务分」的指标化（连 #157 评测学处方的同类动作）。

## 5 库内连线

- **#207 SIM（同班底前作，本批配对）**：SIM=CRSI 的携带半（记忆结构给优化器），GUARD=CRSI 的稳定半（regret 分解+门）——**谷歌 CRSI 双联**：先回答「经验怎么带」（11-13），再回答「带着经验改怎么不弄坏现状」（11-17）。
- **#103 分辨率账→解法**：GUARD 的病理命名（标量分混淆新伤旧缺）=#103 selection 瓶颈的 harness 版+**给出了修法**（配对方向 regret 分解）；#154 处方家族（同接口同预算对照）在这里变成组相对评分（M 候选同任务批）——**处方家族又添一成员且从「审计」升「机制」**。
- **#174 第四臂同构**：绕过 Soft-HURT 跑被拒候选→变差=「保护来自门而非提案质量」——与 #174「LBR 程序回全量重分析假阳性回升=保护来自时序规则」**同句式**；验收线四实验臂（#103/#171/#174/#176 C3）外再添 GUARD 门保真度审计（19/19+绕过对照）。
- **#98 Anti-Persistence/组织记忆**：PAST-Bench 污染账（不清理累积器 0.167 污染 vs 激进重写 0.500）=记忆线可塑性-污染权衡的正面解；#98「error reproduction」的 GUARD 侧呼应（轻评估⑦ 已连，深读坐实）。
- **#68 遗忘/乱进化破坏**（轻评估⑦ 连线）：非回归门+作用域限定=工程解深读坐实；**0/12 block drops+0.00pp forgetting** 给「乱进化破坏」第一份系统反读数。
- **#176 C3 独立第二 agent**：GUARD 的两层自审（Layer 1 沙箱确定性检查拦执行破损 22.2%→0%）——**确定性层+语义层的分工**与 #176「独立测试者抓到 8/10」同构：验证要异质分层，自家 harness 单层不够。
- **#172 Self-Regression-Test**（下一批候选）：GUARD 的检查表 C(q)+mastered 钉住=**技能级行为契约的自生成版**——两篇合读可直接对「契约怎么来」（#172 合成器 vs GUARD 检查表蒸馏）。
- **#176 C4 人门 vs 算法门**：GUARD rejection ledger 真过滤 vs #176 人门 0 rejected——「门要能说不」的两种实现，工业人门可借 Soft-HURT 结构（净增益>伤害+拒绝账本）。

## 6 诚实边界

- **自评分当门信号**：Thm 1/2 的保证在**自审分数**上（gated buffer 非递减）——不是隐藏 V* 上的保证；作者用 19/19 Δ_test 对照外部 verifier 做保真度审计（这是对的），但定理与外部分数间靠校准桥（PAST-Bench Layer 2：mean bias −0.012、MAE 0.131、r=0.369——**相关中等**）。
- hosted EvoHarnessBench 43 任务规模小（+6.28pp over Meta-Harness p=0.11 不显著，作者照报）；Drift Gauntlet 四流宏均、Per-stream 有输有平。
- 世代链/长程：GUARD 的 T≤T_max 轮内账，跨模型换代链没有 SIM 式读数（那是 SIM 的场）。
- **T1 检验**：三定理+19/19 门保真+绕过对照+消融干净（门是最大组件）——**验收线读数密度是批次内最高**；但定理保证对象是自评分（非外部真值）、43 任务主基准、单机构无复制。按「定理级+实验级铁证+跨机构复现」标准：**差跨机构复制与外部真值定理两块**。T1 触发器：①Soft-HURT 式非回归门被第二机构独立采用；②自审-外部校准桥（r=0.369）在更大基准上复核；③「新伤 vs 旧缺」分解被其他 harness 线引用为标准组件。

## 7 遗留（深读新设）

- **自审器漂移**：C(q) 与 Layer 2 语义判定都是 LLM——自审器自身在长程/漂移下的校准衰减未测（连 #173 evidence drift 的「验证器也会漂」：GUARD 的门信号本身是可漂移件）。
- 拒绝账本的复用：ledger 防重复被拒，但**账本条目是否可蒸馏成「负知识」**（这条路不通）给后续 proposer——与 SIM 记忆的字段设计可合流审。
- β>γ（罚伤重于奖功）与 h_max 的敏感性未报——门超参的鲁棒窗是部署必读数。

## 8 裁定

- **T2 [高价值] 升格（轻评估⑦ T2→深读坐实 [高价值]）**。理由：①「新伤 vs 旧缺」分解+三定理+19/19 门保真度审计+绕过对照——**验收线读数密度批次最高**；②Pathology 命名（局部过拟合/遗忘/污染三模式）成块；③0/12 block drops+54.5% token 减的部署级读数；④Google Cloud 署名+与 SIM 连发的班底证据。
- 域标〔域:A〕（harness 进化方法·A 域；验收线工具性质跨域可用——D 区验收线双挂同 #171/#174）。
- 机构坐实 Google Cloud（销待核）；与 #207 组「谷歌 CRSI 双联」入库。
- 深读新设三个追踪器（自审器漂移/负知识蒸馏/门超参鲁棒窗）；与 #172 合读候选（契约怎么来：合成器 vs 检查表蒸馏）。
