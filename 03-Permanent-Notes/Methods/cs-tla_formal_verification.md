---
type: permanent
subtype: method
source: web
status: 🟢成熟
created: "2026-12-04"
tags: [TLA+, 形式化验证, 模型检查, 并行CFD, 代理模型优化, hpc]
domain: [软件工程, 并行计算, CFD, 工程优化]
aliases: [TLA+ 形式化验证, TLC 模型检查]
---

# 用 TLA+ 检查并行 CFD 与代理模型优化程序的设计

把串行 CFD 求解器改成通信与计算重叠的并行版本时，离散公式可以一行都没改，残差却可能读到上一步的邻区数据。在代理模型优化（Surrogate-Based Optimization，SBO）中，一次 CFD 作业超时重试，两个回报各自都合法，却可能让训练集多出一条观测。**这两类问题都取决于事件发生的顺序。** TLA+ 可以把允许的顺序写成规格，再检查其中是否存在违反设计要求的执行过程。

## 1. 从程序流程到可检查的规格

先问「错误发生的那一刻，观察什么就能认出它？」检查边界残差是否过早计算，只需要知道本轮需要哪些邻区、哪些接收已经完成、残差是否已经计算。网格坐标、通量值和湍流模型都可以暂时省去。若要检查跨时间步误用旧消息，则必须把时间步或子步编号加回来。**保留哪些状态量，取决于要检查哪条性质。** [Lamport，《Specifying Systems》，第 2、3、7 章](https://lamport.azurewebsites.net/tla/book.html)

| 规格中的概念 | 写规格时要回答的问题 | 在工程中对应什么 |
|---|---|---|
| 状态与初始条件 `Init` | 系统记录哪些量？开始时允许哪些取值？ | 本轮刚发起接收，已完成的邻区集合为空 |
| 动作与下一步关系 `Next` | 此刻谁可以做什么？哪些变量会改变？ | 任一仍在等待的接收都可能先完成。`x'` 表示动作后的值，`UNCHANGED x` 表示该步保留原值 |
| 行为与原子性 | 在两个可观察状态之间，其他参与者能否插入一步？ | 若「查重」和「写样本」是两次独立操作，就要允许另一份回报插在中间 |
| 不变式（invariant） | 每个可达状态都必须满足什么？ | 凡是已经计算的边界残差，其依赖的数据在计算时必须已就绪 |
| 活性（liveness） | 沿每条允许的行为，什么事情最终要发生？ | 已接纳的评估最终成功或被明确标为失败。持续重试却永远不结束也会违反它 |

常见写法 `Spec == Init /\ [][Next]_vars` 表示从 `Init` 开始，每一步满足 `Next`，或所观察的变量 `vars` 保持原值。后者称为停顿步（stuttering），可代表系统在做模型看不见的工作。检查活性时需单独说明进展条件。例如，弱公平性 `WF_vars(A)` 排除动作 `A` 从某刻起一直可执行却永远不执行的行为。如果作业可能永久挂起，就应建模超时和失败出口，或明确限定外部服务会恢复。仅加入调度公平性无法让挂起的服务返回结果。[Learn TLA+ · Temporal Properties](https://learntla.com/core/temporal-logic.html)

**TLA+** 是 Leslie Lamport 基于动作时序逻辑（Temporal Logic of Actions）设计的规格语言。偏好伪代码时，可用 **PlusCal** 描述进程，再翻译成 TLA+。标签划分可发生交错的原子步骤。**TLC** 是显式状态模型检查器。给定有限模型，它从初始状态探索可达状态，检查指定性质，发现违反时给出反例轨迹。有限配置检查通过，结论限于该配置、规格和性质。若目标是覆盖任意数量的进程，则需要额外的数学论证，例如要证明一条安全性（safety）要求，可以找出蕴含该要求的不变式，证明初始状态满足它，且每个动作都保持它。[PlusCal 作者文档](https://lamport.azurewebsites.net/tla/pluscal.html) · [Learn TLA+ · Concurrency](https://learntla.com/core/concurrency.html) · [TLC 文档](https://docs.tlapl.us/using:tlc:start)

## 2. 并行 CFD 中，一个接收完成后可以算哪些残差？

设某个 MPI 进程有一个很窄的网格分区，本次要计算的残差依赖左、右两个邻区的 halo（本地保存的邻区网格数据）。一次时间子步内，两侧接收都已发起，完成次序任意。MPI 规定，接收请求完成后，接收方才可访问该请求的缓冲区。发送请求完成意味着发送缓冲区可以再用，对端接收何时完成另有自己的请求。PETSc 的 `DMGlobalToLocalBegin/End` 也把更新拆成开始和完成，允许在中间计算不依赖传入数据的部分。[MPI 4.1 §4.7.3](https://www.mpi-forum.org/docs/mpi-4.1/mpi41-report/node74.htm) · [PETSc 接口文档](https://petsc.org/release/manualpages/DM/DMGlobalToLocalBegin/)

下面的规格故意保留一个常见错误。`ready` 记录本轮已确认完成的接收，`assembled` 记录这项残差是否已经计算。`Next` 中每个分支都是一个允许的动作。`Finished` 允许在正常结束状态原地停留。

```tla
---- MODULE HaloGate ----
VARIABLES ready, assembled
vars == <<ready, assembled>>
Faces == {"left", "right"}

Init == /\ ready = {}
        /\ assembled = FALSE

Complete(f) == /\ f \notin ready
               /\ ready' = ready \cup {f}
               /\ UNCHANGED assembled

Assemble == /\ ~assembled
            /\ ready # {}
            /\ assembled' = TRUE
            /\ UNCHANGED ready

Finished == /\ assembled /\ ready = Faces
            /\ UNCHANGED vars

Next == (\E f \in Faces : Complete(f)) \/ Assemble \/ Finished
Spec == Init /\ [][Next]_vars
HaloSafe == assembled => ready = Faces
====
```

将模块保存为 `HaloGate.tla`，同目录的 `HaloGate.cfg` 写入以下两行。在装有 Java 和 TLC 的环境中执行 `java -jar tla2tools.jar HaloGate.tla`。这里把不变式作为独立要求写入配置，保留 TLC 的死锁检查。[TLC 命令行说明](https://docs.tlapl.us/using:tlc:start)

```text
SPECIFICATION Spec
INVARIANT HaloSafe
```

**一条两步反例**是「左侧接收完成 → 计算残差」。第二步满足 `ready # {}`（至少一侧已完成），此时 `assembled = TRUE`，但 `ready = {"left"}`。即使右侧随后到达，也挽回不了已经读取的数据。把 `Assemble` 的条件改为 `ready = Faces` 就能排除这条轨迹。用 Python 按上述动作独立枚举，错误版有 7 个可达状态，其中 2 个违反不变式。修正版有 5 个，均满足它。这些数字来自状态枚举，本例未运行 TLC。

**落实到求解器。** 若内核一次处理整批边界单元，就等这批单元的全部依赖接收完成再启动。若按单元或面分批，可以维护每批的依赖集合 `needed`，就绪条件写成 `needed \subseteq ready`。只需左侧数据的单元可以在右侧到达前计算，内部单元可以更早计算。多级 Runge–Kutta 则应把所需数据标成「邻区、时间步、子步」，以便检查下一子步误用旧 halo 的情况。将反例转成回归测试时，可固定为先完成左侧请求，断言双侧依赖任务仍在等待，再放行右侧。

这个规格只覆盖一次交换中的就绪条件。离散通量的守恒性、空间收敛阶以及湍流模型对实验的符合程度各有证据要求，例如守恒检查、解析解或制造解、网格收敛研究和实验数据对比。[[cfd-verification_vs_validation|CFD 的验证与确认]] 可用来定位这些工作。[NASA/NPARC 的 CFD 验证教程](https://www.grc.nasa.gov/www/wind/valid/tutorial/verassess.html)

## 3. 异步 SBO 中，一项评估执行两次，训练集应有几条观测？

以多个工作进程并行评估叶型、计算效率和压比为例。某个工作进程空闲后，优化器可以基于当前已返回的观测提出新设计，不必等待整批算例结束。并行贝叶斯优化是这种 SBO 工作流的一个实例。下面的重试与入库规则是面向该场景的设计示例。[Kandasamy 等，Parallelised Bayesian Optimisation via Thompson Sampling，2018](https://proceedings.mlr.press/v84/kandasamy18a.html)

| 要区分的对象 | 例子 | 相应的设计约定 |
|---|---|---|
| 设计点 `x` | 一组叶型几何参数 | 同一点可能有意做多次独立重复试验，不能仅凭坐标去重 |
| 逻辑评估 `evalId` | 叶型、工况、求解器版本和随机种子已确定的一次评估 | 独立重复试验各有自己的 `evalId`。本文约定同一评估最多接纳一条成功观测 |
| 执行尝试 `attemptId` | 首次提交 `a1`，超时后再次提交 `a2` | 两次尝试都可能成功并回报。超时只表示调度器没按时收到结果 |
| 训练快照 `dataVersion` | 拟合模型时读到的已接纳观测集合及其版本 | 记录训练数据版本，使每个新候选点都能追溯到实际用于提议的模型 |

**先写反例，再决定提交规则。** `a1` 超时 → 调度器派发 `a2` → 两个成功回报都查到 `evalId` 尚未入库 → 两者各追加一行。若代理模型把每行当作一次独立观测，同一次评估就会被计入两次。在规格里应保留两个回报各自「已查、待写」的状态，允许上述交错。观测表可抽象为记录序列，以便实际数出重复项。若直接把结果定义成以 `evalId` 为键的映射，重复追加的错误在模型里就无法表达。

**修正后的设计约定**可以是「首个通过结果校验的成功回报获接纳」。把按 `evalId` 的唯一约束、写入观测和标记评估完成放在同一个可持久提交的事务中。随后抵达的回报仍记录尝试历史。需要检查的不变式是「任意 `evalId` 对应的已接纳观测行数 ≤ 1」，再加一条「标记成功的评估恰有一条可训练的有效观测」。把崩溃动作插在提交前后，并在恢复后重放同一回报，可以检查规格中的恢复行为。还应在真实存储层注入同样的故障，核对事务边界。请求标识与副作用需要一起提交的依据可见 Amazon 对幂等重试的工程说明。[Malcolm Featonby，Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

**把预算和进展分别写清。** 如果预算 `B` 指允许发起的 CFD 作业次数，每次尝试（含重试）都要先原子占用一个名额，检查「累计获准派发的尝试数 ≤ B」。如果预算指独立设计评估数，按 `evalId` 计数，并另行记录重试的机时。对于活性，可要求每个已接纳评估最终成功或明确失败，同时给出前提，如调度器最终恢复、超时处理最终执行、重试次数有上限。这些性质管的是样本和作业的生命周期。代理模型的预测误差要用留出数据等评估，采样策略的寻优表现还需比较同一预算下取得的最优可行目标值。[[cfd-Bayesian_optimization|贝叶斯优化]] · [[stat-loo|留一交叉验证]]

## 4. 迁移到多物理场与异构计算

下表是从同一建模方法推导的设计评审题，可按项目实际的同步和失败语义调整。

| 开发场景 | 保留在模型中的状态 | 值得检查的问题 |
|---|---|---|
| 流–热–固隐式耦合 | 物理时间窗、耦合迭代号、各求解器的接受或回滚状态 | 若协议要求共同接受时间窗，一方要求回滚时，另一方能否已经永久提交这一窗？ |
| GPU 与 MPI 共用通信缓冲区 | 缓冲区所有者、GPU 打包完成事件、发送请求完成状态 | MPI 读取前打包是否完成？下一子步覆写前，上一次发送是否已释放这个缓冲区？ |
| LES/DNS 检查点重启 | 各分区文件所属的时间步、写入完成标志、已发布清单 | 若只写完部分分区就中断，重启程序能否选中一组混杂不同时间步的文件？ |

第一次给已有程序建模，可以从一个代码评审问题起步，例如「这里的 `ready` 究竟表示一个请求完成，还是该内核的全部依赖完成？」先选能暴露差异的最小规模，再故意放松条件，确认性质能抓到预期错误。把反例中的事件顺序变成回归测试，把修正后的条件写回接口契约或断言。这样即使暂时只画状态图，也能让开发者就等待条件、提交时机和失败出口达成可检验的约定。

## 5. 入门阅读

- **从并发例子动手。** Hillel Wayne 的 Learn TLA+ 从小规格入手。先改动并发章节的一个动作，看反例如何变化，再学时序性质。需要精确定义时回看 Lamport 原著第 8 章（活性与公平性）和第 14 章（TLC）。[Learn TLA+](https://learntla.com/index.html) · [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html)
- **用状态图理解规格。** 祥光以单比特时钟串起 PlusCal、TLA+、配置文件和状态图，适合对照阅读 `Init` 与 `Next`。阅读时注意区分有限模型的可达状态与生产程序的执行范围。[《形式化验证工具TLA+：程序员视角的入门之道》，阿里云云栖号，2021-10-26](https://zhuanlan.zhihu.com/p/425892281)
- **从遗留工作流提取状态。** 南慕伦记录了后台任务卡住、资源生命周期竞态两个亲历案例，展示了仅梳理状态机和进一步检查规格分别能解决什么问题。[《形式化验证语言TLA+ 凡人修炼指南》，2024-07-05](https://zhuanlan.zhihu.com/p/707196325)
- **检查自己划的原子边界。** 高明飞用拆成两步的转账说明 PlusCal 标签的影响。可以用同一个问题审视 SBO 的查重和落库。两步之间，谁还能观察或修改数据？[《TLA+ 形式化验证入门指南》，2021-08-01](https://gaomf.cn/2021/08/01/TLA_Tutorial/)
