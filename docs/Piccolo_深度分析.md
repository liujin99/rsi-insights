# Piccolo 决策模型 RSI 深读分析（#99）

**《Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement》· Alibaba Piccolo Team · arXiv 2611.24651（v1 2026-11-18）· repo: agentscope-ai/Piccolo（Apache-2.0+HF/ModelScope 权重+完整评测代码）**

## 1 出处与身份

- **17 人阿里系**（Model 3：Zhenqing Ling/Qirui Jiao/Daoyuan Chen；Data 3：Cheng Chen/Xinji Mai/Haowen Gao；Infra 7：Zhuo Zhang 等；**Project Steering 4：Zhaoyang Liu/Yaliang Li/Bolin Ding/Jingren Zhou 周靖人**——2026-06 出任阿里巴巴史上首位首席科学家、牵头 AI 未来研究院；#55 Recursa 同线班底）。轻评估⑥ 时记 17 人核验无误。
- **收录路径**：2026-11-18 论文发布当日收录（用户点名，轻评估⑥ abs 级）→ 2026-12-03 用户转链智猩猩文章+「机构信誉应计入」裁定 → **全文深读坐实（本档）**。
- **机构信誉条款（用户 2026-12-03 点名）**：阿里系工业实验室+Data-Juicer/AgentScope 两代开源生态背书——准则 2（作者+机构）高档满足；**但机构强解决的是「会不会造假」，不解决「自家的尺子量自己」**——升档与否看证据本身（本档判定：受控证据链足够，见 §4/§8）。
- **规模读数**：**~600 次实验运行**、~6,300 PPU-ZW810E 加速器小时（**阿里自研 PPU 臻吾 810E，非 GPU**）、~2.8×10²¹ FLOPs（峰值 BF16 估算口径）；数据池 663K 样本（311K 文本+352K 图文），代表性课程 ~380K 或 ~700K。
- **repo 状态（2026-12-03 核）**：Apache-2.0、stars 80（2026-10-26 建）、权重在 **HuggingFace+ModelScope**（agentscope-ai/Piccolo-27B）、evaluation/inference/arena（含 decision playground）/scripts/examples/tests 全目录——**库内工业工作可复算性最高档之一**。

## 2 机制（§3——RSI 环+编排器）

- **evolving objective（式 3）**：预算约束（B=加速器小时）下最大化 held-out dev 集分数；每个提案 ψ_t 指定起始模型+数据策略+允许的训练/推理改动；模型在同一评分规则下比较，**独立确认集（disjoint confirmation set）评估迁移**。
- **原子环（式 4）**：R_{t-1} →Propose→ ψ_t →Experiment→ (m_t, f_t, c_t) →Diagnose&Update→ R_t——失败 run 不当沉没成本，**每个成功/退化实验都收编为结构化知识资本**（语义切片+训练动态+权重空间轨迹绑进持久研究记忆）。
- **结构化反馈**：硬目标 CE/软目标 KL+重复推理+数据统计**按语义切片聚合**（领域/监督类型/候选数）→数据四动作：降冗余采样/重平衡配比/修冲突标签/为弱能力合成补充。
- **Table 1（本篇第一金子）**：341 题固定 cohort，KL **2.19→0.66→0.64 单调下降**，净正确数却 **+78→−13 反转**——原话「Relying solely on training loss can blindside data allocation」→orchestrator 动态收紧该桶配比权重 5.36%→5.14%。**训练 loss 不是裁判质量的证据**。
- **持久资产与研究记忆**：DataJuicer-Panel 管提案/数据/模型/配置/结果谱系（lineage 跟模型祖先与复用发现）；DataJuicer-Sandbox 组合执行（Factories/Hooks/Pipelines：数据+训练+推理+评测步骤可组合）。
- **Table 2 比较纪律（本篇第二金子）**：数据/训练/评测/研究四轴，每轴分「**比较内固定 vs 比较间可变**」两列——把受控对照协议化（父权重/优化器/评分规则在比较内钉死；选择/配比/合成在比较间动）。
- **验证与比较**：disjoint confirmation set+广泛评测查迁移；审计三件（样本有效性/输入版本/评测完整性）。
- **人机分工**：人定优先级/审重大修改/引入新方法；agent 自动改 mixture/合成目标/训练选择。模型侧不限于数据：SFT/候选级 RL/参数合并/输入组织/推理层复用都可进提案。

## 3 主结果核验（逐条）

- **家族与榜单（表 3）**：0.8B-27B 五规模。27B：Vision **Full 75.59/Private 70.97/Public 80.22**（JDI-Decision V1 75.05/70.52/79.58——**领先 0.54 分**；WeMM-JEV 73.81/Valen 73.29/Sieve 72.07/StartLux 71.61）；9B Full 68.35（**低于 Valen 1.5 9B 的 69.67**，但 Private 65.04 vs 59.34 反超）；4B 67.46（Private 63.49 同档第一）。**Decision Index Vision=HF 社区 space（multimodalart/jev-decision-index）托管、86 参赛方、快照时间戳 2026-11-17**——社区榜非自家服务器（榜独立性待核→**部分坐实**）。
- **应用评测**：Harness 84.41（超最强外部基线 Sieve 31B 的 83.05 达 **1.36 分**）/**Data 82.60（低于 JDI 84.40）**/JevBench 92.21；9B Harness 71.53 超 Valen 64.58/D3 65.42；4B 66.10/70.20 同超。
- **Figure 5 案例（P1→P2 逐环）**：P1 replay+检索补充训出 M1 → 艺术掉 55.19→52.66，**关联到选择数据记录查出艺术只占训练问题 3.1%** → 诊断 K1 入记忆 → P2 **同父 M0、共享 replay 组/学习率/seed** 两臂（只补知识 vs 均衡补知识+艺术）→ 均衡臂总体 +0.30、艺术 +0.70（54.75——**部分修复、未复原到父模型 55.19**）；K2 保留对比+未复原缺口给后续提案。
- **D1 反馈制导修订**：换掉早期配方 10% **胜过 matched random replacement 2.11 dev 分（56.56 vs 54.45）**；preference 覆盖恢复 48.91→53.42；合成新任务上模型通过率 63.43%（state tracking）/15.38%（budget allocation）标出难点所在。
- **D2 训练动态制导分配**：重平衡 Public Text **67.93 vs 固定配方 67.36**；加过滤 Harness **84.58**/Data 82.20/Text 66.98——**不同数据动作产生不同能力侧写**（重平衡涨文本、过滤涨工作流）。
- **D3 联合配方**：一个 Qwen3.6-27B 后代 71.89→79.59 Vision/68.64→81.36 Harness/73.20→81.40 Data；**图 9b（基座×配方交互）：完全同配方同数据序，Qwen3.5/Qwen3.6/Qwen3.8 三代 27B 初始化 Vision 79.97>79.59>77.86（老基座更好）而 Harness 85.93 反排（新基座 3.8 最好）**——「newer backbones do not guarantee across-the-board superiority under a fixed recipe」。
- **M1 训练选择**：双向注意力**训练+推理匹配 69.01** vs 因果 68.20 vs **只推理时切换反而 68.14**（训练-推理必须配对改）；从同父同样本：固定权重 GRPO 77.13/候选 CE 77.31/置信-进度加权 GRPO 77.35。
- **M2 模型组合**：跨模态合并 Text 67.89→68.15 换 Vision 77.29→75.70（取舍）；候选分布匹配 Data +0.60/Harness 不变/Vision 几乎不变（温和再分布）。
- **M3 推理**：自适应重读 68.56；三视角聚合 68.71（2.04× 输入 token）；两段半步循环 +0.60 vs 四分之一步 **−1.74**；强视觉支路衰减失败。
- **§5.1 跨任务干涉（不动权重也有）**：**固定权重、只重组输入布局：Public Text +1.14 而 DataJevBench −3.00**——「isolated gains mask severe regressions, even without weight updates」。
- **§5.2 静态池百万暴露**：**固定池上 >100 万次样本暴露：Data +0.60，Text −1.29/Harness −1.69**——「more compute on fixed data degrades generalization；dynamic data curation is more compute-efficient than prolonged static training」。
- **§5.3 死胡同反用（本篇第三金子）**：一条续训分支 dev 上**退化到低于父模型**；但**抽取其参数更新分量、以负系数应用**→合并出一个获胜模型——「Even "failed" training runs contain actionable gradient signals；orchestrator converts apparent dead-ends into composable building blocks」。

## 4 深读金子（微信外）

- **受控对照做成了日常流程（对照 801/#171 的缺口）**：①D1 的 **matched-random replacement 对照**（换 10% vs 随机换 10%，56.56 vs 54.45）=「数据策略有效」的平凡对照工业版（#171 平凡对手思想的正面落地）；②Figure 5 **同父同 seed 双臂**；③**Table 2 把「比较内固定 vs 比较间可变」协议化成四轴表格**——801 的「归因捆包」缺的正是这套；Piccolo 600 实验里每个结论都长在这种骨架上。
- **Table 1 loss↔决策精度脱钩的定量化**：KL 单调降而净正确数 +78→−13——**验收线子域 loss 臂**（训练侧代理信号不可当裁判质量证据）。与 #208 ρ=0.438（base 分不保 SFT 排名）同族异源：一个说「分数不是目标的代理」、一个说「loss 不是质量的代理」——**「便宜信号都不是终点信号」家族两条腿**。
- **静态数据干涉的跨尺度三证**：Piccolo 663K judge 池百万暴露 −1.29/−1.69（本文）+801/Nex 15.8T 预训练数据墙双臂（#208/#209）——**「静态池必然产生跨能力干涉、动数据比堆算力划算」从 judge 后训练到预训练跨尺度跨域独立成立**；§5.1 更进一步：不动权重、只重排输入也有 ±3 分级干涉。
- **死胡同负系数合并=改进记忆线的最强形态**：801/SIM/GUARD/#176 四证是「把失败记下来」；Piccolo 是**把失败的方向本身当建材反用**（退化分支的参数更新取负系数→获胜合并）——负面知识的第三种用法（记录/归因/反用）。
- **基座×配方共适应（图 9b）**：同数据序下三代基座视觉与 Harness 反排——配方×模型交互项>模型代际；与 #209 Nex 发现一（同一改写三起点 −6.6/0/+6.6）独立同证——姊妹库配比线一手材料再+1。
- **judge-as-improvee 轴首例的工程实现**：「用 RSI 造验证器」从口号到 600 次实验、0.8B-27B 五规模、System-1 直读候选 logit（单 token 标签+softmax 出决策分布）——验证器瓶颈的对偶解第一次有了工业全量版。

## 5 库内连线

- **#55 Recursa（同线前作）/ #37 RSI Arena（外部裁判形态）**：Piccolo=**judge-as-improvee 入库首例全文坐实**——「验证器瓶颈>算力>算法」判断的对偶动作（造验证器而非修执行器）。
- **验收线子域（三定理+实验臂+#208/#209）**：Table 1 loss 臂（KL 单调↔精度反转入账）+§5.1 无权重干涉——「分数不携带真相」家族再扩一源（训练 loss）。
- **#208/#209（801/Nex 数据墙线）**：静态数据干涉+基座×配方共适应两处跨尺度独立工业同证（judge 663K vs 预训练 15.8T）——数据墙命题的第二个域。
- **#207 SIM/#113 GUARD/#176/#208（改进记忆四证）**：Piccolo=**第五证+新形态**（反用失败方向，不止记录）——11 月内第五处独立出现「失败保留+负面知识结构化」。
- **#171 TS-RSI**：matched-random replacement=平凡对照思想工业落地；Table 1=「靠 loss 会瞎」的验证虚高变体（#171：不毁排序毁幅度；Piccolo：loss 连方向都会说反）。
- **#101 BaseRSI（权重空间编辑线）**：死胡同负系数合并=权重空间编辑工业新增员（ReGap 方向内化 vs 负系数反用——「编辑方向」的两种来源：正向 gap/反向失败）。
- **#150-#153 数据配方 RSI 簇**：Piccolo=该线 judge 域+工业全量版（663K 池+600 实验+四动作闭环）；「#153 agent 只动数据侧」的判决再添一工业证。
- **#104 RSIBench-Infra**：训练跑在**阿里自研 PPU（臻吾 810E）**上——国产加速器上跑 RSI 级工作流的首个库内实例（#104 的 NVIDIA+昇腾之后第三家硬件）。
- **姊妹库配比线（挂账）**：D2 动态 vs 固定 67.93/67.36+图 9b 交互项+§5.2 百万暴露干涉——三条一手材料追注接口文档 §4（等用户指令）。

## 6 诚实边界

- **榜独立性部分坐实而非全坐实**：Decision Index 为 HF 社区 space 托管+86 参赛方+快照时间戳（社区榜）；但 Private 分由榜方运营、**Jev 生态三基准（JevBench/HarnessJevBench/DataJevBench）主办方以匿名「Contributors」引用——与阿里的关系未从论文坐实**。
- 27B 领先幅度 0.54 分（快照榜窄幅）；9B Full 低于 Valen 1.5 9B（靠 Private 反超）；Data 低于 JDI-Decision V1 1.80 分——**三个方向的窄幅/失手都如实记**。
- **RSI 元声明无对照臂**：「agent 环比人工研究高效」的主张是过程叙事（600 实验的规模与记录），**没有「同预算纯人工基线」**——归因到环的增益证据是间接的（对照 801 同款边界）。
- 无 venue（v1 技术报告）；repo stars 80（2026-10-26 建）——criterion 4 采用度未到千级；dev/confirmation set 全自建（**准则 6「生成者=评估者」条款仍适用**：裁判是同一团队训练、确认集是自家切分）。
- 硬件口径：FLOPs 为峰值 BF16 估算（6,300 小时×123 TFLOP/s 参考峰——实际利用率未报）；图 9b 三基座各一点估计**无方差**（连 #103 单 run 告诫）。

## 7 遗留（深读新设）

- **T1 触发器**：①Jev 生态基准主办方与阿里关系坐实（独立/自有两层口径分别记）；②venue 接收；③**第三方用 repo evaluation/ 在自家栈复现 agent-loop 增益（对照人工基线）——HF 权重+Apache-2.0+评测代码齐，这是库内可复算性最高的工业工作之一，第三方复现现实可行**。
- 百万暴露曲线只报三任务读数（Data/Text/Harness）；「remaining arts gap」最终是否复原未见后续闭环记录。
- 姊妹库挂账：三条配比线读数追注接口文档 §4（等用户指令）。

## 8 裁定

- **T2 [高价值] 升格坐实（深读㉚；轻评估⑥ T2 裸档→[高价值]）**。理由：①**judge-as-improvee 轴首例全文坐实**（「用 RSI 造验证器」的 600 实验工业实现，0.8B-27B 家族+PPU 自研硬件）；②**受控证据链密**（matched-random 对照+同父同 seed 双臂+Table 2 协议化比较纪律+disjoint confirmation set——把 #171/#801 式对照做进日常流程，这是工业侧首个「对照纪律制度化」样本）；③静态数据干涉+百万暴露退化定量（数据墙线 judge 域同证）；④Table 1 loss↔精度脱钩（验收线 loss 臂）；⑤**死胡同负系数合并**（改进记忆线第五证+「反用失败方向」新形态）；⑥机构信誉（用户点名条款：首席科学家牵头+生态级释放——HF/ModelScope 权重+Apache-2.0+完整评测代码+社区榜 86 参赛方）。
- **不升 T1**：RSI 元声明无 agent vs 人工对照臂+Jev 基准主办方匿名+dev/confirmation 全自建+无 venue+stars 80——按准则 6（生成者=评估者）维持 T2。**升 T1 最现实路径=第三方用 repo 复现**（可复算性库内工业工作最高档，比 801/Nex 的「Coming soon」已兑现一档）。
- **微信源纪律第四例（智猩猩）**：转述数字全部核验属实（75.59/54.75/+0.30/−1.29/−1.69/79.97 反排/600 实验全对）；但「登顶」转述略去**领先幅度只有 0.54 分**且 9B Full 低于 Valen——「登顶」类标题照例拆两层记。
- 深读批次㉚；与 #208/#209 组成「静态数据干涉+基座×配方」**跨尺度三证**（judge 663K/预训练 15.8T）；下一批候选回落队列：#172 Self-Regression-Test/#178 OmniHarness-RSI。
