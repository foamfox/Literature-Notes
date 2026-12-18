---
type: permanent
subtype: tool
source: web
status: 🟢成熟
created: "2026-12-07"
updated: "2026-12-14"
tags: [CrewAI, agent, workflow, Python]
domain: [人工智能, 软件工程]
related-concepts: ["[[ai-agent_vs_script|Agent 执行与脚本自动化]]"]
---

# CrewAI 如何让多个 Agent 一起完成任务

**CrewAI 是一个用 Python 编写的智能体编排框架。** 这里的“编排”，就是安排谁先做、把结果交给谁，以及满足什么条件才能继续。你可以把这些安排写进 Python 程序，调用 `crew.kickoff()` 启动一次任务。[^crew]

## 谁在干活，谁在安排下一步？

假设你要写一篇数据清洗教程。看到下面这张表，初学者可能会问，**两行的订单号相同，能删掉其中一行吗？**

| 订单号 | 明细编号 | 商品 |
| --- | --- | --- |
| A01 | 001 | 键盘 |
| A01 | 002 | 鼠标 |

沿用菜鸟教程的分工，让研究员查依据，作者写解释。两位成员组成一个团队（`Crew`），各自负责一项任务（`Task`）。先把表格的说明交给研究员。[^tutorial]

> 资料 S1　每行记录一条商品明细。同一订单可以有多条明细，每条明细有独立编号。

1. **研究员读资料。** “根据 S1，一行代表一条商品明细。仅凭订单号相同，无法判定两行重复。”
2. **CrewAI 传递结果。** 程序取得研究员的回答，放进写作任务的上下文。作者接到任务时能读到这条依据。
3. **作者写教程。** “顾客一次买了键盘和鼠标，所以同一个订单号出现了两次。如果按订单号去重，就会把其中一件商品从订单里删掉。”

研究员和作者是两个 **Agent**，可以共用同一个大语言模型。CrewAI 调用模型时，分别传入各自的角色说明、任务和材料。这里的先后顺序已经写在程序里，无需额外调用一个主 Agent 来决定轮到谁。[^agents] [^process]

## 已经有主 Agent，为什么还要 CrewAI？

只写一次教程，直接让主 Agent 分派研究和写作任务就能完成。假如每天都要把一批资料写成教程，而且要求**每篇文章引用的资料编号都能在当天的清单中查到**，就有理由把这条规则写成程序，每次交稿前都执行。

例如，今天只提供了 S1，作者却引用了 S2。可以在写作任务上配置一个 Python 校验函数（`guardrail`），发现 S2 缺失就把错误反馈给作者，并限制重试次数。即使编号全部有效，仍要核对原文是否支持文章的结论。[^tasks]

| 想控制什么 | 在 CrewAI 里怎么做 |
| --- | --- |
| 每次都先研究，再写作 | 用顺序模式 `Process.sequential`，按任务列表执行。 |
| 读完材料再决定由谁补充证据 | 用层级模式 `Process.hierarchical`，指定管理者（`manager_agent`）或供框架创建管理者的模型（`manager_llm`），由管理者分派和审核任务。 |
| 检查通过就保存，缺少资料就转人工处理 | 用 `Flow` 把团队接入整个应用，由 Python 根据检查结果选择下一步。 |
| 写作时程序中断，希望复用研究结果 | 预先启用检查点，例如 `checkpoint=True`。从研究任务完成后的检查点恢复，就能接着写作。 |

**主 Agent 分派任务和程序控制流程可以同时使用。** 比如，管理者判断还缺哪方面的资料，程序检查引用编号并决定能否交稿。已有系统若能执行这些规则，引入 CrewAI 的收益主要取决于它能省去多少调度、校验和恢复代码。[^process] [^flow] [^checkpoint]

## 在 Python 里，两个 Agent 怎么交接？

下面把前面的例子写成一个顺序执行的团队（`Crew`）。运行前需要安装 CrewAI 和所选模型的依赖，配置相应凭据。示例从环境变量 `CREW_MODEL` 读取模型标识，这个变量名由示例自行约定。[^llms]

```python
import os
from crewai import Agent, Crew, Process, Task

model = os.environ["CREW_MODEL"]
researcher = Agent(
    role="研究员",
    goal="从资料中找出判断重复记录的依据",
    backstory="你熟悉订单明细表，重视每一行代表什么。",
    llm=model,
)
writer = Agent(
    role="教程作者",
    goal="用具体例子解释数据清洗规则",
    backstory="你的读者刚开始学习用 Python 处理表格。",
    llm=model,
)

research_task = Task(
    agent=researcher,
    description="阅读资料，判断能否仅凭订单号去重。资料为 {material}",
    expected_output="一句判断、理由和资料编号。",
)
write_task = Task(
    agent=writer,
    description="同一订单有键盘和鼠标两条明细。根据研究结论，解释按订单号去重的后果。",
    expected_output="一段给初学者看的说明，保留资料编号。",
    context=[research_task],
)

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential,
)
material = "S1 每行记录一条商品明细。同一订单可以有多条明细，每条明细有独立编号。"
result = crew.kickoff(inputs={"material": material})

print(result.tasks_output[0].raw)  # 研究员的判断和依据
print(result.raw)                 # 作者交付的正文
```

在顺序模式下，`tasks=[research_task, write_task]` 决定**谁先做**，`context=[research_task]` 指定**作者能读到哪份结果**。即使关闭成员间的主动委派（`allow_delegation=False`），框架仍会照常传递研究结果。[^tasks] [^crew]

**怎么判断哪一步出了错？** 假如成稿说“订单号相同就删掉一行”，先读第一条打印结果。研究员已经写错，就回查输入资料和研究任务。研究员写对了，作者却漏掉“明细编号不同”这个条件，就查写作任务拿到的上下文和改写要求。

这段代码只演示任务交接。`expected_output` 告诉模型应该交付什么。上文的编号校验和断点恢复都需要另行配置。

## 对照菜鸟教程时容易遇到的差异

- **资料从哪里来？** 示例通过 `inputs` 传入 S1。菜鸟教程的第一个例子给研究员设定了查找最新资料的目标，但没有配置搜索工具。需要联网检索时，要给它接入可用的检索工具。[^tutorial] [^agents]
- **配置一定要写进 Python 吗？** 可以直接写 Python，也可以使用配置文件。按官方 v1.15.52 文档，`crewai create crew <name>` 默认生成 `crew.jsonc` 和独立的 Agent 配置。添加 `--classic` 可以生成教程里的 `crew.py` 和 YAML 配置。CrewAI 核心框架独立于 LangChain。[^crew] [^package]
- **不同任务能同时做吗？** 互相独立的任务可以设置 `async_execution=True`。例如，两名研究员可以各读一份资料，作者再汇总。顺序和层级是 `Process` 的两种模式，异步执行是单项任务的设置。[^process] [^tasks]

## 相关笔记与来源

[[ai-agent_vs_script|Agent 执行与脚本自动化]] 进一步讨论工程流程中的分工，例如由脚本检查数值是否超出阈值，由 Agent 结合日志分析可能原因。

接口说明于 2026-12-14 对照 CrewAI v1.15.52 文档核查。订单明细和 S1 是为解释任务交接构造的示例，文中的预期回答未调用模型实测。

[^tutorial]: 菜鸟教程，[《CrewAI 制作智能体》](https://www.runoob.com/ai-agent/crewai-agent.html)。原例用研究员和作者协作撰写 Python 数据清洗教程。
[^crew]: CrewAI，[Crews](https://docs.crewai.com/en/concepts/crews) · [团队执行源码 crew.py](https://github.com/crewAIInc/crewAI/blob/main/lib/crewai/src/crewai/crew.py)。
[^agents]: CrewAI，[Agents](https://docs.crewai.com/en/concepts/agents)。
[^process]: CrewAI，[Processes](https://docs.crewai.com/en/concepts/processes) · [Process 枚举源码](https://raw.githubusercontent.com/crewAIInc/crewAI/main/lib/crewai/src/crewai/process.py)。
[^tasks]: CrewAI，[Tasks](https://docs.crewai.com/en/concepts/tasks)，含任务上下文、输出校验和异步执行。
[^flow]: CrewAI，[Flows](https://docs.crewai.com/en/concepts/flows)，含状态管理与条件分支。
[^checkpoint]: CrewAI，[Checkpointing](https://docs.crewai.com/en/concepts/checkpointing)，含中断后恢复研究和写作任务的示例。
[^llms]: CrewAI，[LLMs](https://docs.crewai.com/en/concepts/llms)，含各模型提供方的依赖与凭据配置。
[^package]: CrewAI，[PyPI 项目说明](https://pypi.org/project/crewai/)。
