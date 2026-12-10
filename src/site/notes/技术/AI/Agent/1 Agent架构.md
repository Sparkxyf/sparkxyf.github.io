---
{"dg-publish":true,"permalink":"/技术/AI/Agent/1 Agent架构/","tags":["Agent"],"dgShowToc":true,"dg-note-properties":{"tags":["Agent"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 352" width="900" height="352" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="351" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="190" y="18" width="520" height="46" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="46.4" font-size="15" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Agent 架构：模型加自主循环，流程和校验交给代码</text>
<path d="M450,64 L450,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M99.5,86 L800.5,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M99.5,86 L99.5,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="18.0" y="106" width="163" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="99.5" y="128.6" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">1 Agent 的定义与边界</text>
<text x="99.5" y="145.4" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">能画出流程图就不用 Agent</text>
<rect x="18.0" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="28.0" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 模型与 Agent</text>
<text x="28.0" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 组成模块</text>
<text x="28.0" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 与 Workflow 的边界</text>
<text x="28.0" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 混合架构与职责划分</text>
<text x="28.0" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· Prompt 驱动与强化学习</text>
<path d="M274.75,86 L274.75,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="193.25" y="106" width="163" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="274.75" y="128.6" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 推理范式</text>
<text x="274.75" y="145.4" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">按信息完备度选</text>
<rect x="193.25" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="203.25" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 范式总览与选择</text>
<text x="203.25" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· ReAct</text>
<text x="203.25" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· Plan-and-Execute</text>
<text x="203.25" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 粗规划加阶段内 ReAct</text>
<text x="203.25" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· ToT 与束搜索</text>
<text x="203.25" y="298.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 反思</text>
<path d="M450.0,86 L450.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="368.5" y="106" width="163" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="450.0" y="128.6" font-size="13.5" fill="#065f46" text-anchor="middle" font-weight="bold">3 执行循环的工程化</text>
<text x="450.0" y="145.4" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">状态和停止由代码掌握</text>
<rect x="368.5" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="378.5" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 计划的生成与校验</text>
<text x="378.5" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 循环的阶段与状态</text>
<text x="378.5" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 消息与状态协议</text>
<text x="378.5" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 停止条件</text>
<text x="378.5" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 目标保持</text>
<text x="378.5" y="298.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 纠偏</text>
<text x="378.5" y="320.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 人工介入</text>
<path d="M625.25,86 L625.25,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="543.75" y="106" width="163" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="625.25" y="128.6" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">4 编排结构与框架</text>
<text x="625.25" y="145.4" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">结构叠用，框架只是封装</text>
<rect x="543.75" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="553.75" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 四种控制结构</text>
<text x="553.75" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 中间件</text>
<text x="553.75" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 框架选择</text>
<text x="553.75" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 扩展机制</text>
<path d="M800.5,86 L800.5,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="719.0" y="106" width="163" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="800.5" y="128.6" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">5 落地与选型</text>
<text x="800.5" y="145.4" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">先最小闭环，再补治理</text>
<rect x="719.0" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="729.0" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 从零搭建</text>
<text x="729.0" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 工程重心的变化</text>
<text x="729.0" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 服务接入与多租户</text>
<text x="729.0" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 选型决策</text>
<text x="729.0" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 场景设计</text>
</svg>


| 章节 | 说明 |
| --- | --- |
| **1 Agent 的定义与边界** | Agent 是模型加自主循环；决策路径能穷举就用 Workflow，生产系统多是 Workflow 里嵌 Agent 节点。 |
| **2 推理范式** | CoT、ReAct、Plan-and-Execute、ToT 的差别在下一步怎么定，反思叠在它们之上；生产里常用粗规划加阶段内 ReAct。 |
| **3 执行循环的工程化** | 循环上生产要补计划校验、显式状态、停止条件、目标保持、纠偏和人工介入，这些都由代码掌握。 |
| **4 编排结构与框架** | 责任链、状态机、DAG、循环各管一层，叠着用；框架是这些结构的封装。 |
| **5 落地与选型** | 先跑通只读工具的最小循环，再逐层补治理；自研、平台化、删组件都用指标和灰度下结论。 |

## 1 Agent 的定义与边界

**Agent 是在模型外面加了自主循环的系统：围绕一个目标，根据每一步看到的结果自己决定下一步做什么；它适合决策路径事先列不全的任务，列得全的交给 Workflow。**

以一个差旅预订助手为例：用户说“帮我订下周去上海出差的机票和酒店，预算 5000 元，不坐红眼航班”。它要查航班、比酒店、让用户确认、下单、支付，中间可能遇到航班售罄、超预算、用户改日期。

### 1.1 模型与 Agent

**模型一次输入只产出一次输出；Agent 让模型在循环里反复“决策、执行、看结果”，直到目标达成或触到上限，自主循环是它的定义性特征。**

| 维度 | 模型 | Agent | 例子 |
| --- | --- | --- | --- |
| **交互模式** | 一问一答，输出即结束 | 多步循环，自己推进 | 模型回答“建议查一下周五的航班”；Agent 直接去查 |
| **环境感知** | 只看得到输入里的内容 | 通过工具取到实时信息 | 查到周五直飞已售罄 |
| **自主决策** | 不决定下一步 | 根据上一步的结果决定下一步 | 售罄后改查周六和中转 |
| **状态管理** | 无状态，靠调用方带上下文 | 维护任务进度和中间结果 | 记着机票已选、酒店待定 |

- **最小特征**：围绕目标，根据运行时的观察决定下一步动作或工具。长期记忆、长程规划、反思、多 Agent 都是可选增强；一个没有长期记忆、只在几个工具里做两三步决策的系统，仍然是 Agent（800 问）。
- **调一次工具不算 Agent**：模型调用一次函数后就结束，下一步仍由写死的代码决定，这是带工具的模型调用。
- **不是“套壳调工具”**：区别在三件事，动态规划（下一步取决于上一步的结果）、自我修正（失败后换路）、上下文推理（记着前面的约束）。差旅助手查航班、发现满了、改查周六、价格超预算、问用户能否接受中转、再下单，这条路径没有人事先写好。
- **循环本身的价值**：吴恩达 2024 年 3 月给过一组 HumanEval 编程题的数据，GPT-3.5 直接作答的正确率是 48.1%，GPT-4 直接作答是 67.0%，把 GPT-3.5 放进 Agent 循环后最高到 95.1%。

### 1.2 组成模块

**Agent 由模型加规划、记忆、工具三类模块组成，工业界再补上感知和行动；落到系统里是入口、决策、执行、记忆与状态四层，外加一层校验。**

Lilian Weng 2023 年的综述把大模型看作核心控制器，也就是 Agent 的大脑，外加三类组件：**规划（Planning）** 包括任务分解和反思修正；**记忆（Memory）** 分短期（上下文之内）和长期（外部存储加检索）；**工具使用（Tool Use）** 调外部接口，补上模型没有的信息和能力。中文资料里常把它概括成一条公式：Agent = LLM + 规划 + 记忆 + 工具。

| 模块 | 做什么 | 落在哪一层 | 例子 |
| --- | --- | --- | --- |
| **感知（Perception）** | 接收输入，解析成结构化任务 | 任务入口层 | 把“下周去上海，预算 5000”解析成目的地、日期范围、预算 |
| **规划** | 识别意图、拆任务、选下一步和工具 | 决策层 | 决定先查航班还是先查酒店 |
| **工具与行动（Action）** | 真正去调工具、查知识库、访问服务 | 执行层 | 调航班搜索接口，处理超时 |
| **记忆** | 维护多轮上下文、历史执行结果、中间变量 | 记忆与状态层 | 记着已选航班和剩余预算 |
| 没有对应的模块 | 检查参数是否合法、工具返回的结构对不对、结果前后是否一致 | 校验层 | 拦下日期填成“下周五”而不是具体日期的调用 |

- **为什么要校验层**：模型规划的步骤不一定对，工具参数也可能填错。800 问的说法是，Agent 的难点不在能不能想，而在想完能不能稳定执行。
- **部署上的拆法**：入口服务、编排服务、工具执行器、状态存储四个部分，执行器单独隔离，通过队列或 RPC 通信。
- **不是唯一拆法**：菜鸟教程提醒，这类划分是按功能分的，不代表所有 Agent 都必须长成同一种架构。

### 1.3 与 Workflow 的边界

**判断标准是决策路径在设计时能不能穷举：能，用 Workflow；不能，才用 Agent。两者是一条连续谱，越靠 Agent 一端，评测、权限、预算和人工把关就要越强。**

Anthropic 的划分是：**Workflow（工作流）** 是模型和工具按预先写好的代码路径编排的系统，**Agent** 是模型自己动态决定流程和工具用法的系统。800 问的说法是，Workflow 是“编排”，设计者画好流程图，系统照图执行；Agent 是“委托”，给一个目标，让系统自己决定怎么达成。

| 任务特征 | 用什么 | 例子 |
| --- | --- | --- |
| 所有分支都能预知 | Workflow 或普通后端服务 | 审批流、数据 ETL |
| 分支能预知，但语言理解复杂 | Prompt 链，把几步固定的模型调用串起来 | 客服分流、意图提取 |
| 分支穷举不了，要在运行时决策 | Agent | 开放问答、自主执行任务 |

连续谱上的四种形态：

| 形态 | 下一步由谁决定 | 例子 |
| --- | --- | --- |
| **固定代码流程** | 程序员，写在代码里 | 按固定模板生成报销单 |
| **含模型判断节点的 Workflow** | 设计者画流程图，模型只在节点上做分类或抽取 | 先判断是订票还是改签，再走各自的固定流程 |
| **在边界内自主规划的 Agent** | 模型，但工具集、步数、权限有上限 | 差旅助手在几个工具里自己安排查询和比价 |
| **高自主的长周期 Agent** | 模型，跨小时或跨天推进 | 持续盯价，到点自动改签 |

拿不准时问三个问题：

1. **决策维度是否开放**：输入只需要分成有限几类处理，用 Workflow；用户可能提任何要求、处理路径取决于中间结果，用 Agent。
2. **是否要在运行时选工具**：流程固定（先查库、再格式化、再返回），用 Workflow；查什么、用什么工具要看当时的情况，用 Agent。
3. **是否需要自我修正**：Workflow 出错只能走预设的降级路径；Agent 能根据错误原因换策略。

- **先画流程图**：先试着画流程图，画得出来就用工作流，只有需要拿到新证据才能决定下一步时才引入 Agent。先找最简单的方案，确有必要再加复杂度，因为 Agent 是用更高的延迟和成本换效果，错误还会逐步累积。
- **复杂不等于要用 Agent**：复杂的 ETL 分支再多也能穷举，仍然是 Workflow。
- **几个概念的边界**：工具是 Agent 能调用的外部能力；RAG 是检索并注入知识的一条链路，不等于记忆；记忆保存跨轮或长期的状态；Workflow 是预先编排的控制结构；Agent 根据目标和观察选工具、定下一步。

### 1.4 混合架构与职责划分

**生产系统多数是 Workflow 做主干、Agent 做节点：流程、校验、权限、状态这些必须确定的事交给代码，语言理解和局部决策交给模型。**

800 问把这条原则概括成“系统控流程，模型控局部智能”。Agent 节点像状态机里的一个智能节点：系统控制它何时被调用、输入什么、输出受什么约束，节点内部允许模型自由推理。

| 归谁 | 职责 | 例子 |
| --- | --- | --- |
| **模型** | 意图识别 | 判断用户是要订票还是改签 |
| **模型** | 参数抽取 | 从“下周五下午”抽出日期和时段 |
| **模型** | 方案选择 | 在直飞和中转之间权衡 |
| **模型** | 内容生成 | 写行程说明 |
| **代码** | 流程控制：状态机、步骤编排、超时 | 没确认不能进入支付 |
| **代码** | 参数校验：类型、范围、必填 | 出发日期必须晚于今天 |
| **代码** | 权限管控：工具访问、操作审批 | 支付工具只在确认后开放 |
| **代码** | 状态持久化：中间结果、断点恢复 | 已选航班写入任务状态 |
| **代码** | 安全兜底：输出过滤、脱敏、成本熔断 | 证件号不回显；超出 token 预算即停 |

- **划分标准**：这个环节出错后果严重且不可接受，归代码；出错可以靠重试或降级补救，可以交给模型。精确计算、状态维护、流程控制、安全决策都不该让模型做。
- **不能跳过的步骤不靠提示词**：Skill 和提示词只能告诉模型应该怎么做，不能证明它一定照做。涉及权限、资金、发布、数据写入的步骤，要编译成状态迁移、工具调用前的钩子和独立的验收条件；模型可以选节点内的策略，不能自己把关键门禁标成通过。
- **全用 Agent 的代价**：确定性步骤交给模型会偶尔出错，每一步都耗 token，同样的输入不保证同样的输出，难测试。
- **八二开是经验说法**：800 问说一个完整业务流程里大约八成步骤是确定的（权限校验、数据查询、格式转换），两成需要智能判断，没有给出处，当量级看。

### 1.5 Prompt 驱动与强化学习

**现在的企业级 Agent 基本都是 Prompt 驱动：每一步由大模型根据提示词和上下文生成动作，不用为任务单独训练；强化学习 Agent 靠环境反馈训练策略，只适合能模拟、奖励明确、动作有限的环境。**

| 维度 | Prompt 驱动（Prompt-based） | 强化学习（RL-based） |
| --- | --- | --- |
| **决策机制** | 每步由大模型根据提示词和上下文生成动作 | 策略网络根据状态直接输出动作概率 |
| **学习方式** | 不训练，靠提示词设计和少量示例引导 | 需要大量环境交互数据和奖励信号 |
| **可解释性** | 高，每步有自然语言的推理 | 低，策略是一组权重 |
| **泛化性** | 强，换任务改提示词 | 弱，换环境要重新训练或迁移 |
| **稳定性** | 受模型能力上限限制，复杂任务容易跑偏 | 训练收敛后执行确定性高 |
| **成本结构** | 推理时 token 成本高 | 训练成本高，推理成本低 |
| **例子** | 写代码、开放对话、信息检索 | 游戏 AI、机器人控制 |

两者正在融合：基座模型本身用强化学习对齐过人类偏好，部署时以 Prompt 驱动的方式运行；让 Agent 在环境里探索出轨迹、再用强化学习优化推理策略的做法，正在模糊这条界线（800 问）。

## 2 推理范式

**推理范式回答“下一步怎么定”：CoT 不取新信息，一次想完；ReAct 每步看了结果再定；Plan-and-Execute 先定全局再执行；ToT 展开几个候选再取舍；反思是叠在它们之上的事后检查。选哪种，看任务开始时信息是否完备、步骤能不能预知。**

### 2.1 范式总览与选择

**先问需不需要模型现在不知道的信息，再问开始时能不能画出完整流程图：不需要新信息用 CoT，画得出用 Plan-and-Execute，画不出用 ReAct，质量要求高再叠一层反思。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 318" width="900" height="318" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="317" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="14.0" y="16" width="166" height="286" rx="8" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<rect x="22.0" y="24" width="150" height="30" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="97.0" y="43.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">思维链（CoT）</text>
<text x="97.0" y="290.0" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">不调工具，一次想完</text>
<rect x="190.5" y="16" width="166" height="286" rx="8" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<rect x="198.5" y="24" width="150" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="273.5" y="43.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">ReAct</text>
<text x="273.5" y="290.0" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">每步看到结果再决定</text>
<rect x="367.0" y="16" width="166" height="286" rx="8" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<rect x="375.0" y="24" width="150" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="450.0" y="43.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">Plan-and-Execute</text>
<text x="450.0" y="290.0" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">先定全局，再逐步执行</text>
<rect x="543.5" y="16" width="166" height="286" rx="8" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<rect x="551.5" y="24" width="150" height="30" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="626.5" y="43.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">思维树（ToT）</text>
<text x="626.5" y="290.0" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">多个候选，评估后取舍</text>
<rect x="720.0" y="16" width="166" height="286" rx="8" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<rect x="728.0" y="24" width="150" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="803.0" y="43.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">反思（Reflection）</text>
<text x="803.0" y="290.0" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">事后检查，定向修改</text>
<rect x="45.0" y="70" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="97.0" y="88.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">已知信息</text>
<rect x="45.0" y="122" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="97.0" y="140.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">推理步骤 1</text>
<rect x="45.0" y="174" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="97.0" y="192.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">推理步骤 2</text>
<rect x="45.0" y="226" width="104" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="97.0" y="244.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">答案</text>
<path d="M97.0,98 L97.0,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M97.0,150 L97.0,174" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M97.0,202 L97.0,226" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="221.5" y="70" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="273.5" y="88.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">思考</text>
<rect x="221.5" y="122" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="273.5" y="140.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">行动：调工具</text>
<rect x="221.5" y="174" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="273.5" y="192.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">观察：工具结果</text>
<rect x="221.5" y="226" width="104" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="273.5" y="244.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">答案</text>
<path d="M273.5,98 L273.5,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M273.5,150 L273.5,174" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M325.5,188 L344.5,188 L344.5,84 L325.5,84" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<path d="M221.5,84 L202.5,84 L202.5,240 L221.5,240" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="273.5" y="272.0" font-size="10.5" fill="#6b7280" text-anchor="middle" font-weight="normal">右：继续循环  左：任务完成</text>
<rect x="394.0" y="70" width="112" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="88.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">规划器：出计划</text>
<rect x="394.0" y="122" width="112" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="140.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">执行器：逐步执行</text>
<rect x="394.0" y="174" width="112" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="192.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">检查结果</text>
<rect x="398.0" y="226" width="104" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450.0" y="244.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">答案</text>
<path d="M450.0,98 L450.0,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M450.0,150 L450.0,174" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M450.0,202 L450.0,226" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M506.0,188 L523.0,188 L523.0,84 L506.0,84" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)" stroke-dasharray="5,3"/>
<text x="450.0" y="272.0" font-size="10.5" fill="#6b7280" text-anchor="middle" font-weight="normal">虚线：前提失效才重规划</text>
<rect x="590.5" y="70" width="72" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="626.5" y="88.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">问题</text>
<rect x="556.5" y="122" width="44" height="28" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="578.5" y="140.0" font-size="11" fill="#065f46" text-anchor="middle" font-weight="normal">候选 A</text>
<path d="M626.5,98 L578.5,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="604.5" y="122" width="44" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4,3"/>
<text x="626.5" y="140.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">候选 B</text>
<path d="M626.5,98 L626.5,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="652.5" y="122" width="44" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4,3"/>
<text x="674.5" y="140.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">候选 C</text>
<path d="M626.5,98 L674.5,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="573.5" y="174" width="46" height="28" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="596.5" y="192.0" font-size="11" fill="#065f46" text-anchor="middle" font-weight="normal">A1</text>
<path d="M578.5,150 L596.5,174" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="633.5" y="174" width="46" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4,3"/>
<text x="656.5" y="192.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">A2</text>
<path d="M578.5,150 L656.5,174" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="574.5" y="226" width="104" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="626.5" y="244.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">答案</text>
<path d="M596.5,202 L616.5,226" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="626.5" y="272.0" font-size="10.5" fill="#6b7280" text-anchor="middle" font-weight="normal">虚线框：评估后剪掉的分支</text>
<rect x="751.0" y="70" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="803.0" y="88.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">生成</text>
<rect x="751.0" y="122" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="803.0" y="140.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">评估：对照清单</text>
<rect x="751.0" y="174" width="104" height="28" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="803.0" y="192.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">定向修正</text>
<rect x="751.0" y="226" width="104" height="28" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="803.0" y="244.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">输出</text>
<path d="M803.0,98 L803.0,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M803.0,150 L803.0,174" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M855.0,188 L874.0,188 L874.0,136 L855.0,136" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<path d="M751.0,136 L732.0,136 L732.0,240 L751.0,240" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="803.0" y="272.0" font-size="10.5" fill="#6b7280" text-anchor="middle" font-weight="normal">右：改完再评  左：评估通过</text>
</svg>


| 范式 | 适合 | 代价 | 例子 |
| --- | --- | --- | --- |
| **思维链（Chain of Thought，CoT）** | 逻辑推理、计算、常识题，信息在开始时已经齐全 | 拿不到模型不知道的信息 | 给定三个报价，算哪个组合不超预算 |
| **ReAct（Reasoning + Acting）** | 下一步取决于上一步的结果：故障诊断、信息调研、开放对话 | 模型往返次数多，历史越堆越长 | 查到直飞售罄后临时改查中转 |
| **Plan-and-Execute** | 目标明确、步骤可预知、依赖关系强：日报生成、数据 ETL、固定表单 | 计划在信息不全时定下，对中途变化适应差 | 每周一按固定步骤生成差旅报表 |
| **思维树（Tree of Thoughts，ToT）** | 有多个可比方案，选错代价大 | 调用次数成倍增加 | 出三套行程，评估后推荐一套 |
| **反思（Reflection）** | 输出质量要求高，有明确的评判标准 | 多一到两轮调用 | 提交订单前核对日期、姓名、金额 |

按顺序问：

1. 回答这个问题需不需要模型现在不知道的信息？不需要，CoT 就够。
2. 开始时能不能画出完整流程图？能，用 Plan-and-Execute；不能，用 ReAct。
3. 用户会不会中途改需求，中间步骤会不会失败？会，至少在阶段内部保留 ReAct。
4. 结果有没有明确的评判标准，出错代价高不高？有而且高，叠一层反思。
5. 是不是有几条可比的路，走错一步很贵？是，用轻量的 ToT。

同一个东西在不同资料里的叫法：

| 这里的叫法 | 其他叫法 | 说明 |
| --- | --- | --- |
| ReAct | Agent Loop、Think-Act-Observe、推理-行动循环 | 指同一个循环 |
| Plan-and-Execute | Plan-and-Solve、规划-执行 | Plan-and-Solve 是论文里的提示词方法，Plan-and-Execute 是工程架构 |
| 反思 | Reflection、Self-Reflection、Reflexion、Self-Refine | 后两个是具体论文的方法名 |
| 粗规划加阶段内 ReAct | Agentic Workflow、分层规划 | JavaGuide 称为全局 Workflow 加局部 ReAct |

- **多 Agent 协作不是推理范式**：它回答的是“谁来做”，不是“下一步怎么定”，可以和上面任何一种叠用。
- **别按名字断言快慢**：LangChain 团队认为规划类架构比 ReAct 更快更省，因为不必每一步都回头请示大模型，子任务还可以交给小模型。800 问提醒，ReAct 的往返和 Plan-and-Execute 的重规划都可能拖慢，要在同一任务、同一模型、同一预算下，把规划、执行、重试的耗时拆开来比。

### 2.2 ReAct

**ReAct 让推理和行动交替进行：先想（Thought），再调工具（Action），拿到结果（Observation）后再想。每一步都基于上一步的真实反馈，所以适合路径定不下来的任务，代价是历史全堆在一个上下文里。**

ReAct 出自 Yao 等人 2022 年的论文，做法是让模型交替生成推理轨迹和任务动作。论文摘要报告，在 ALFWorld 和 WebShop 两个交互式决策基准上，它的成功率比模仿学习和强化学习方法分别高 34 和 10 个百分点。

差旅助手的一段轨迹：

```text
Thought: 用户要周五北京到上海、不坐红眼航班，先查周五的直飞。
Action: search_flights(from="北京", to="上海", date="2026-05-15")
Observation: 白天的直飞均已售罄，只剩 23:30 一班。
Thought: 23:30 是红眼航班，不符合约束。改查周六上午。
Action: search_flights(from="北京", to="上海", date="2026-05-16")
Observation: 09:15 直飞，1180 元，余票 6 张。
Thought: 出发日从周五改到周六，需要用户确认，先问用户。
```

- **和 CoT 的区别是信息开环还是闭环**：CoT 的全部信息在推理开始时就定了，模型只是把推理过程写出来；ReAct 每一步行动的结果都会改变后面的推理方向，信息在过程中不断增加。
- **弱点**：所有历史都堆在同一个上下文里，长任务会膨胀、忘掉最初的目标、原地打转。菜鸟教程给的经验线是，工具调用超过大约 15 轮就该考虑换架构。
- **在图框架里的样子**：两个节点加一条回边。模型节点推理，条件边判断这次输出有没有工具调用，有就去工具节点执行再回到模型节点，没有就结束。

### 2.3 Plan-and-Execute

**Plan-and-Execute 把规划和执行分给两个角色：规划器（Planner）一次生成完整的步骤列表，执行器（Executor）按依赖关系逐步执行。全局可预测、可审计，但计划是在信息不全时定下的，必须留重规划的口子。**

思路来自 Wang 等人 2023 年的 Plan-and-Solve 提示法：先让模型定计划，把任务拆成子任务，再按计划逐个完成。LangChain 2024 年 2 月的文章把它整理成了工程架构。

规划器交给执行器的是结构化计划，不是一段自然语言：

```json
{
  "plan": [
    {"step": 1, "action": "search_flights", "params": {"from": "北京", "to": "上海", "date": "2026-05-15"}, "depends_on": []},
    {"step": 2, "action": "search_hotels", "params": {"city": "上海", "checkin": "2026-05-15"}, "depends_on": []},
    {"step": 3, "action": "generate_itinerary", "params": {}, "depends_on": [1, 2]}
  ]
}
```

执行器每一步返回结构化结果，带上成功、失败或部分成功的状态和关键数据，规划器才有依据判断要不要改计划：

```json
{"step": 1, "status": "success", "result": {"count": 12, "cheapest": 1180}}
```

规划器和执行器的三种通信模式：

| 模式 | 流程 | 适合 | 例子 |
| --- | --- | --- | --- |
| **一次性计划** | 规划器出完整计划，执行器顺序执行，返回最终结果 | 任务确定，步骤间依赖少 | 按固定步骤生成差旅周报 |
| **迭代式重规划** | 执行一步，结果回传规划器，规划器决定是否调整后续步骤 | 中间结果影响后续步骤；生产中最常用 | 航班改到周六，酒店入住日期跟着改 |
| **事件驱动** | 规划器监听事件，执行器执行并发出事件，规划器响应事件调整计划 | 长时间运行，外部环境会变 | 出票前航班取消，触发重订 |

LangChain 的文章介绍了三种规划类架构：

| 架构 | 结构 | 例子 | 论文摘要报告的数据 |
| --- | --- | --- | --- |
| **Plan-and-Execute** | 规划器加执行器，执行完再判断是结束还是续写计划 | 查完航班，再决定后面的步骤要不要改 | 无 |
| **ReWOO** | 规划器一次写出带变量占位的计划，后一步可以引用前一步的结果；工作器逐步执行并替换变量；求解器汇总 | 计划里写“酒店入住日取第 1 步查到的到达日” | HotpotQA 上 token 效率 5 倍，准确率高 4%（Xu 等，2023） |
| **LLMCompiler** | 规划器输出任务的有向无环图，取任务单元在依赖满足后分发，执行器并行执行 | 查航班和查酒店同时发出，都回来后再生成行程 | 相比 ReAct，延迟最多快 3.7 倍，成本最多省 6.7 倍，准确率最多高约 9%（Kim 等，2023） |

- **在步骤里嵌检查点**：每个步骤后面加一个 ReAct 式的检查，比如查完航班自动检查返回字段是否完整，不完整就地修复，不让整个计划崩掉（800 问）。

### 2.4 粗规划加阶段内 ReAct

**生产中最常见的是两层：全局只定三到五个阶段目标，阶段内部用 ReAct 边做边调，只有用户改需求、关键前提失效或连续失败时才重规划。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 322" width="900" height="322" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="321" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="18" width="860" height="96" rx="10" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="36" y="42.0" font-size="13.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">全局计划：只定阶段目标，不规定每一步</text>
<rect x="50" y="54" width="170" height="48" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="135.0" y="74.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">信息收集</text>
<text x="135.0" y="91.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">日期、预算、偏好</text>
<rect x="260" y="54" width="170" height="48" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="345.0" y="74.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">方案对比</text>
<text x="345.0" y="91.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">查航班，比价格</text>
<path d="M220,78 L260,78" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<rect x="470" y="54" width="170" height="48" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="555.0" y="74.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">用户确认</text>
<text x="555.0" y="91.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">航班、乘机人、金额</text>
<path d="M430,78 L470,78" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<rect x="680" y="54" width="170" height="48" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="765.0" y="74.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">执行操作</text>
<text x="765.0" y="91.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">下单、支付</text>
<path d="M640,78 L680,78" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<rect x="238" y="146" width="424" height="110" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="254" y="170.0" font-size="13.5" fill="#065f46" text-anchor="start" font-weight="bold">阶段内：ReAct，边做边调整</text>
<rect x="258" y="186" width="108" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="312.0" y="205.5" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="normal">思考</text>
<rect x="396" y="186" width="108" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="205.5" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="normal">行动</text>
<path d="M366,201 L396,201" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<rect x="534" y="186" width="108" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="588.0" y="205.5" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="normal">观察</text>
<path d="M504,201 L534,201" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<path d="M588,216 L588,240 L312,240 L312,216" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<path d="M300,102 L258,146" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4,3"/>
<path d="M390,102 L642,146" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4,3"/>
<rect x="20" y="146" width="196" height="158" rx="10" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="170.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">规划器要看到的状态</text>
<text x="36" y="196.0" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">· 当前子目标</text>
<text x="36" y="220.0" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">· 已完成的步骤</text>
<text x="36" y="244.0" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">· 失败原因</text>
<text x="36" y="268.0" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">· 剩余预算</text>
<rect x="684" y="146" width="196" height="158" rx="10" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="700" y="170.0" font-size="13" fill="#78350f" text-anchor="start" font-weight="bold">只有这些情况才重规划</text>
<text x="700" y="196.0" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">· 用户改了需求</text>
<text x="700" y="220.0" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">· 关键前提失效</text>
<text x="700" y="244.0" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">· 连续失败</text>
<path d="M860,146 L860,114" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)" stroke-dasharray="5,3"/>
<text x="450" y="290.0" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">阶段内的微调不回头改全局计划，路径才不会来回抖动</text>
</svg>


阶段之间的顺序交给谁，有两种极端做法：

| 做法 | 优点 | 在哪里失效 | 例子 |
| --- | --- | --- | --- |
| **规则式：拓扑排序调度** | 顺序确定、可重复，无依赖的任务天然并行，调度本身不耗 token | 依赖取决于运行时结果、执行中要新增任务、业务里有“不通过就改了再查”的循环时，表达不了 | 查航班和查酒店并行，都完成后才生成行程 |
| **模型逐步决策** | 能根据中间结果调整，不用提前穷举依赖 | 路径震荡、漏掉可并行的任务、同样的输入顺序不同、每步都耗一次推理、可能在两个任务间来回跳 | 航班售罄后自己决定先改日期还是先换机场 |

- **两层结构是折中**：阶段之间的硬依赖由代码按拓扑排序执行，阶段内部的具体动作交给模型，中间结果让硬依赖变了再重新排序。
- **规划器要看到显式状态**：当前子目标、已完成的步骤、失败原因、剩余预算。看不到这些，它每次都像第一次规划，路径就会来回抖动。
- **重规划要有阈值和上限**：只在关键前提失效、连续失败、用户目标变化时触发，次数设上限。
- **三到五个阶段是 800 问给的经验数**，没有给出处，按任务大小调整。
- **完整的组合**：800 问给的是宏观用 Plan-and-Execute，微观用 ReAct，关键输出再过一遍反思。

### 2.5 ToT 与束搜索

**完整的 ToT 要展开并评估一棵推理树，线上成本受不了；能上线的是轻量版：并行生成几个候选，用轻量评判选出一个再细化，这其实是束搜索（Beam Search）。**

ToT 出自 Yao 等人 2023 年的论文，让模型在多条推理路径之间自我评估，可以前瞻和回溯。摘要里的例子是 24 点游戏：GPT-4 用 CoT 只解出 4% 的题，用 ToT 解出 74%。

800 问的线上用法是客服话术：用户投诉时并行生成 3 条不同风格的回复草稿（共情、解释、补偿），用一个很轻的评判模型甚至一组规则挑出一条，再细化，成本是单次生成的 3 倍。放到差旅助手上，就是一次生成“最便宜、最快、最舒适”三套行程，按预算和时间约束打分，只把得分最高的一套展开成完整方案。

三个容易混的名字：

| 名字 | 做什么 | 怎么认 | 例子 |
| --- | --- | --- | --- |
| **ToT** | 把推理展开成树，对节点评估，可以回溯 | 有多层展开和回溯 | 解 24 点，一条路走不通退回上一层 |
| **束搜索** | 每层只保留固定个数的最优候选往下走 | 只有生成候选、评分、保留固定宽度 | 3 条回复草稿选 1 条 |
| **蒙特卡洛树搜索（MCTS）** | 选择、扩展、模拟、价值回传四步反复进行 | 四步齐全 | 下棋程序的落子搜索 |

- **有树结构不等于用了 MCTS**：只有生成候选、评分、保留固定宽度的分支，更接近束搜索。
- **在固定预算下比**：选哪种要在固定的调用预算下比成功率和延迟，不按算法名字断言效果（800 问）。

### 2.6 反思

**反思是在生成之后加“评估、定位、修正”三步；评估者要和执行者隔离才管用，评分不能代替测试结果、业务状态这类外部成功条件，轮数要有上限。**

| 做法 | 谁来评 | 反馈从哪来 | 例子 |
| --- | --- | --- | --- |
| **Self-Refine** | 同一个模型给自己的输出提意见，再改 | 模型自己的反馈 | 行程说明写完后自查有没有漏掉航站楼 |
| **Reflexion** | 模型把失败后的反思写成文字，存进情景记忆，下一次尝试时带上；不更新模型权重 | 任务的成败信号加文字反思 | 上次没核对证件有效期导致下单失败，这次先查 |
| **独立评审（Critic）** | 另一个角色：隔离的上下文、固定的评分标准、没有执行权限 | 外部证据加评分标准 | 下单前由评审角色对照约束清单逐项检查 |

两篇论文摘要里的数据：Self-Refine（Madaan 等，2023）在 7 个任务上平均绝对提升约 20%；Reflexion（Shinn 等，2023）在 HumanEval 上 pass@1 达到 91%，当时 GPT-4 的最好成绩是 80%。

三步各做什么：

1. **评估**：按任务专门设计检查清单，不是泛泛地问“有没有错”。查事实是否和证据一致，推理有没有跳跃或矛盾，是否真的答了用户的问题。
2. **定位**：回溯“思考、行动、观察”的链条，找到第一个出错的节点，通常是某次工具调用的参数错了，或者某一步推理的前提不成立。
3. **修正**：只改出错的部分，保留正确的部分。

规划器、执行器、评审者三个角色的分工：

| 角色 | 做什么 | 不做什么 | 例子 |
| --- | --- | --- | --- |
| **规划器** | 把目标、约束和当前状态转成带依赖和成功条件的计划，前提失效时重规划 | 不直接执行 | 排出“订去程、订酒店、订返程” |
| **执行器** | 只执行获准的当前步骤，做参数、权限、幂等校验，返回结构化的观察 | 不擅自改目标 | 调下单接口，返回订单号 |
| **评审者** | 按验收标准和证据评估，给出通过或拒绝、错误位置、修正建议 | 不调工具，不悄悄改状态 | 指出酒店入住日和航班到达日对不上 |

- **独立评审不等于循环里的自检**：自检是同一个决策角色看了结果调整下一步，容易带着生成时的偏差。独立评审不一定要换模型，但至少要隔离角色提示词、可见上下文和权限，否则只是让原模型再看一遍。
- **分数不能当成功条件**：能执行的任务优先看测试、业务状态、结构校验；开放任务才用评分标准打分。评审意见和可验证的结果冲突时，以可验证的结果为准。
- **轮数上限**：800 问的经验值是 1 到 2 轮，再多收益递减、成本线性增长，两轮后还有问题就转人工。菜鸟教程把“反思必然提升质量”列为误区，反思依赖明确的反馈信号。
- **为什么有效**：判断对错有明确的标准，比一次生成正确答案更受约束，所以模型评估的准确率通常高于一次生成对的概率（800 问的解释）。

## 3 执行循环的工程化

**论文里的循环只有思考、行动、观察；上生产要把计划校验、显式状态、停止条件、目标保持、纠偏和人工介入补齐，而且这些都由代码掌握，不靠模型自觉。**

### 3.1 计划的生成与校验

**计划的正确性不能只靠模型想清楚：规则定主干和禁区，模型在规则内拆任务，校验器在执行前检查，事前、事中、事后各有一道保障。**

| 方案 | 优点 | 缺陷 | 例子 |
| --- | --- | --- | --- |
| **纯模型规划** | 灵活，能处理新任务 | 不可控，可能跑偏 | 探索性的信息调研 |
| **纯规则规划（状态机）** | 确定，行为可预测 | 僵化，处理不了意外 | 流程固定的报销审批 |
| **混合** | 灵活加可控 | 设计复杂 | 生产环境的首选 |

混合方案分三层：

- **规则层**：定义主干流程，包括必经节点、禁止操作、超时限制。例：支付前必须经过用户确认。
- **模型层**：在规则允许的范围内拆子任务、做具体决策。例：决定先比价还是先看时刻。
- **验证层**：每一步的规划结果过了规则校验才执行。例：计划里出现“直接支付”而没有确认步骤，打回。

三个时机的保障：

| 时机 | 手段 | 做什么 | 例子 |
| --- | --- | --- | --- |
| **事前** | 意图结构化 | 先把自然语言转成任务类型、参数、约束，不让模型从一句话直接跳到执行 | “查上周北京到上海最便宜的机票”先转成任务类型为航班搜索、按价格升序 |
| **事前** | 结构化输出 | 强制计划按固定格式输出，每步带编号、动作、工具、预期产出、依赖 | 一句话的笼统计划过不了格式校验 |
| **事前** | 示例和领域知识 | 给两三个好计划做示范；把可用工具、能力边界、业务规则放进上下文 | 避免规划出“查签证进度”这种没有对应工具的步骤 |
| **事中** | 规则校验器 | 用代码查依赖是否成环、引用的工具是否存在、参数是否齐全、是否涉及高风险操作 | 步骤 3 依赖步骤 5，步骤 5 又依赖步骤 3，判定成环 |
| **事中** | 评审 | 另一个模型或另一套提示词检查逻辑一致性、可执行性、有无遗漏 | 发现漏了“核对乘机人证件” |
| **事后** | 逐步核对 | 每步执行完比对实际结果和预期，不一致就局部修正，修不好回滚到最近的正确状态 | 查询返回空列表，重查而不是继续比价 |
| **事后** | 重规划与版本管理 | 关键前提失效时重规划，保留已完成步骤的成果；每次改计划都存历史版本 | 航班取消后只重排后半段 |

不是所有任务都要走模型规划，按频率分流：

| 任务类型 | 走哪条路 | 例子 |
| --- | --- | --- |
| 高频、模式固定 | 规则路由，不经过模型规划 | “查订单状态” |
| 中频、半固定 | 模型规划加模板约束 | “改签到明天同一班” |
| 低频、开放 | 模型自由规划加校验兜底 | “帮我安排一个三城市的出差行程” |

### 3.2 循环的阶段与状态

**生产级循环在思考、行动、观察之外多出输入解析、参数校验、结果校验、状态更新四道防线，并且把阶段、已完成步骤、预算、失败记录、用户确认过的约束存在模型上下文之外。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 300" width="900" height="300" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="299" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="30" y="44" width="170" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="115.0" y="70.9" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">输入解析</text>
<rect x="240" y="44" width="170" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="325.0" y="70.9" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">思考</text>
<rect x="450" y="44" width="170" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="535.0" y="70.9" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">参数校验</text>
<rect x="660" y="44" width="170" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="745.0" y="70.9" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">行动：执行工具</text>
<path d="M200,66 L240,66" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M410,66 L450,66" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M620,66 L660,66" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="660" y="168" width="170" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="745.0" y="194.9" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">观察：拿到结果</text>
<rect x="450" y="168" width="170" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="535.0" y="194.9" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">结果校验</text>
<rect x="240" y="168" width="170" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="325.0" y="194.9" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">状态更新</text>
<path d="M745,88 L745,168" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M660,190 L620,190" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M450,190 L410,190" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M360,168 L360,88" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<text x="368" y="132.0" font-size="11.5" fill="#2563eb" text-anchor="start" font-weight="normal">进入下一轮</text>
<rect x="30" y="168" width="170" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="115.0" y="194.9" font-size="13.5" fill="#065f46" text-anchor="middle" font-weight="bold">结束本轮循环</text>
<path d="M275,88 L275,128 L115,128 L115,168" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="122" y="122.0" font-size="11.5" fill="#059669" text-anchor="start" font-weight="normal">不再调工具</text>
<text x="30" y="236.0" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">给出最终答案，或向用户提问、请求确认</text>
<rect x="30" y="256" width="14" height="14" rx="3" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="50" y="268.0" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">论文里的三步</text>
<rect x="160" y="256" width="14" height="14" rx="3" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="180" y="268.0" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">上生产多出来的四道防线</text>
<text x="870" y="268.0" font-size="12" fill="#6b7280" text-anchor="end" font-weight="normal">四道防线出自 800 问，摆放顺序为推断</text>
</svg>


| 必须显式存的状态 | 为什么 | 例子 |
| --- | --- | --- |
| **当前执行阶段** | 断点恢复、异常重入 | 阶段：待用户确认 |
| **已完成的步骤和结果** | 防止重复执行 | 航班已选定，不再重查 |
| **累计 token 和调用次数** | 成本控制和熔断 | 已调用 14 次，上限 30 次 |
| **失败次数和原因** | 决定重试、降级还是终止 | 酒店接口超时 2 次 |
| **用户确认过的关键约束** | 防止被后面的上下文淹没 | 预算 5000；不坐红眼航班 |

- **不用存的**：模型的中间推理；工具返回的原始 JSON，提取关键字段后可以丢。
- **模型每轮只会返回三类动作**：调用一个或多个工具并给出结构化参数；请用户补充信息或确认高风险操作；给出最终答案或声明无法完成。系统要校验动作的格式、权限和状态，不能把普通文本误当成工具调用。
- **每一步调不调工具，看三件事**：信息是否完备，上下文里已经有答案就直接答；有没有能补上缺口的工具；问题对准确性的要求，查余额这类必须调工具，模棱两可时优先调工具确认。可以在系统提示词里写明什么情况必须调工具，再用示例示范。

### 3.3 消息与状态协议

**给模型看的消息和系统记的状态要分开：消息是裁剪过的视图，状态是带编号、可验证的结构化事件；状态迁移由编排器根据事件驱动，模型说一句“已完成”不算数。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 300" width="900" height="300" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="299" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="21" y="40" width="128" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="85.0" y="60.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="bold">RECEIVED</text>
<text x="85.0" y="77.4" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">已接收</text>
<rect x="167" y="40" width="128" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="231.0" y="60.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="bold">CONTEXT_READY</text>
<text x="231.0" y="77.4" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">上下文就绪</text>
<path d="M149,65 L167,65" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="313" y="40" width="128" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="377.0" y="60.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="bold">PLANNED</text>
<text x="377.0" y="77.4" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">已出计划</text>
<path d="M295,65 L313,65" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="459" y="40" width="128" height="50" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="523.0" y="60.9" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">EXECUTING</text>
<text x="523.0" y="77.4" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">执行中</text>
<path d="M441,65 L459,65" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="605" y="40" width="128" height="50" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="669.0" y="60.9" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">VERIFYING</text>
<text x="669.0" y="77.4" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">验证中</text>
<path d="M587,65 L605,65" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="751" y="40" width="128" height="50" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="815.0" y="60.9" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="bold">COMPLETED</text>
<text x="815.0" y="77.4" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">已完成</text>
<path d="M733,65 L751,65" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="21" y="150" width="858" height="86" rx="10" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2" stroke-dasharray="5,4"/>
<rect x="31" y="168" width="150" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="106.0" y="188.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="bold">REPLANNING</text>
<text x="106.0" y="205.4" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">重规划</text>
<rect x="203" y="168" width="150" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="278.0" y="188.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="bold">WAITING_FOR_USER</text>
<text x="278.0" y="205.4" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">等用户输入</text>
<rect x="375" y="168" width="150" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="450.0" y="188.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="bold">RETRYING</text>
<text x="450.0" y="205.4" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">重试</text>
<rect x="547" y="168" width="150" height="50" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="622.0" y="188.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="bold">FAILED</text>
<text x="622.0" y="205.4" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">失败，附原因</text>
<rect x="719" y="168" width="150" height="50" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="794.0" y="188.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="bold">CANCELLED</text>
<text x="794.0" y="205.4" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">已取消</text>
<path d="M539,90 L539,150" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<path d="M669,90 L669,150" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<path d="M106,168 L106,120 L377,120 L377,90" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)" stroke-dasharray="5,3"/>
<path d="M278,168 L278,132 L479,132 L479,90" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)" stroke-dasharray="5,3"/>
<path d="M450,168 L450,144 L499,144 L499,90" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)" stroke-dasharray="5,3"/>
<text x="21" y="262.0" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">黄线：执行或验证中可以转入下面任一状态；绿色虚线：处理完回到主线（返回路径为推断）</text>
<text x="21" y="284.0" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">迁移由编排器根据结构化事件驱动，模型说一句“已完成”不算数</text>
</svg>


每一步记成一条结构化事件：

| 字段 | 作用 | 例子 |
| --- | --- | --- |
| `step_id` / `parent_id` | 串起因果链，支持分支和回放 | 第 7 步，由第 5 步触发 |
| `intent` / `plan_ref` | 这一步服务于哪个子目标 | 子目标：选定去程航班 |
| `action` | 工具名、版本、结构化参数 | `search_flights`，日期 2026-05-16 |
| `observation` | 标准化的结果、错误码、证据引用 | 返回 6 个航班；原始结果存在外部，只留引用 |
| `status` | 待执行、执行中、成功、失败 | 成功 |
| `budget` | 剩余步数、token、时间、成本 | 剩 16 步 |

消息和状态各放什么：

| 项目 | 模型视图 | 控制面事实 |
| --- | --- | --- |
| **形式** | 系统、用户、助手、工具四类消息 | 运行、步骤、尝试的记录，租约，预算，副作用记录 |
| **内容** | 做当前决策所需的摘要 | 原始观察、内部错误、审计信息 |
| **例子** | “已选 09:15 航班，1180 元” | 下单请求的幂等键、第 2 次尝试、耗时 |

- **上一轮结果怎么传给下一轮**：先写成带来源、状态和调用编号的观察记录，再由上下文组装器投影出必要的摘要给模型，不把自由文本日志整段灌回去。
- **每步落检查点**：断点恢复才能从确定的状态继续，而不是重放整段自然语言历史。
- **ReAct 和规划模式共用一个状态机**：规划先产出带依赖的步骤图，ReAct 在每个步骤内部根据观察动态决策，执行失败、证据不足或环境变化时回到规划器。
- **状态的名字各家不同**：图里用的是 800 问的命名。要点是等待用户、重试、重规划都是显式状态，不是藏在对话里的一句话。

### 3.4 停止条件

**该不该停由代码判定，模型只能申请结束：目标覆盖、信息不再增加、置信度稳定是“做完了”的信号，步数、token、时间上限只是失控时的兜底，撞到上限不算完成。**

| 条件 | 怎么判断 | 例子 |
| --- | --- | --- |
| **目标对齐** | 把需求拆成子目标，逐个标记已解决或未解决，全部解决才退出 | 机票、酒店都已确认 |
| **信息增量** | 连续两三轮工具返回都没有改变结论，说明信息饱和 | 再查两家酒店，推荐结果不变 |
| **置信度收敛** | 模型每轮自报置信度，超过阈值并连续两轮稳定就退出；一直不收敛说明任务本身模糊，该反问用户。800 问举的阈值 0.85 只是示例 | 连续两轮自报置信度都在 0.9 左右 |
| **工程防护** | 最大轮数、token 预算；同一工具加同一参数连续调用时强制跳出 | 连续 3 次用同样的参数查同一天的航班 |

- **任务完成不等于会话结束**：任务只能由成功条件和外部证据关闭；会话在任务进入完成、失败或取消之后，按存活时间回收。等用户输入时任务进入等待状态并释放执行资源，不清空状态，也不一直占着执行器。
- **防止偷懒**：由验证器逐项检查子目标、必需步骤和交付物，关键证据来自工具结果、测试或业务终态，不让执行模型自己证明自己做完了。缺证据就回去补做、澄清，或者明确标为部分完成。
- **预算耗尽不是完成**：它只代表停止执行。目标没满足时，要明确报告还差哪几项、需要用户补什么。
- **框架里的实现**：OpenAI Agents SDK 的循环在模型输出最终结果（符合期望类型的文本，且没有工具调用）时结束，有工具调用就执行后再跑一轮，超过 `max_turns` 抛出 `MaxTurnsExceeded`。LangGraph 用递归上限，超了抛 `GraphRecursionError`。

### 3.5 目标保持

**长任务里目标会被中间结果冲淡，做法是把目标编译成带版本的任务契约，每次行动前过三道门禁；原始目标和硬约束只有用户能改。**

任务契约包含成功条件、硬约束、禁止事项、证据要求和终止条件。规划器把它拆成带依赖的子目标；运行时单独维护目标编号、当前计划、完成证据、未决项和预算，不让模型靠聊天历史自己判断进度。JavaGuide 说的结构化任务契约是同一个思路，字段包括任务编号、依赖和验收标准。

差旅助手的任务契约可以写成这样：

```yaml
goal_id: trip-0515
version: 1
success:              # 成功条件
  - 去程和返程机票已出票
  - 酒店已确认
hard_constraints:     # 硬约束
  - 总价不超过 5000 元
  - 不坐 23:00 到 06:00 之间起飞的航班
forbidden:            # 禁止事项
  - 未经用户确认不得支付
evidence:             # 证据要求
  - 订单号和出票状态来自订票接口
stop:                 # 终止条件
  - 全部成功条件满足，或用户取消
```

- **行动前的三道门禁**：这个行动服务于哪个还没完成的子目标；有没有违反权限或成本约束；成功后能产生什么可验证的证据。答不上来就去澄清或重规划。
- **行动后**：由工具结果、测试或规则验证器更新状态，不由模型口头关闭任务。
- **目标变更**：环境变化、连续几轮没有信息增量、前提失效时允许有限重规划，但不能改写原始目标和硬约束。用户确实改了目标，就生成新版本并记录差异。
- **监控四个指标**：无目标行动率、重复行动率、约束违反率、目标覆盖率。
- **开放场景的组合**：上层保留稳定的目标和硬约束，下层只规划短窗口内的动作，由环境事件或证据变化触发重规划。

### 3.6 纠偏

**Agent 原地打转时，重试没有用，要分三层处理：实时检测异常模式，按异常类型干预，再从结构上降低发生的概率。**

要纠的是两类问题。**逻辑塌缩**：模型陷在局部，反复用同一个工具、重复同样的推理、在同一组参数上打转。**无效工具调用**：选错工具、参数填错、调用不存在的工具，或者工具报错了模型没有正确处理。

检测信号：

| 信号 | 怎么测 | 例子 |
| --- | --- | --- |
| **重复** | 连续 N 步选同一个工具或生成相似的推理文本，800 问举的是 N=3 | 连续 3 次查同一天的航班 |
| **无进展** | 执行了若干步，任务状态的哈希没有变化 | 5 步过去，已选项仍为空 |
| **调用异常率** | 最近若干次调用的失败率超过阈值，800 问举的是 60% | 最近 5 次调用失败 4 次 |
| **步数超限** | 总步数超过按任务复杂度设的上限 | 订一张机票用了 40 步 |

按异常类型干预：

| 异常 | 干预 | 例子 |
| --- | --- | --- |
| **重复用同一个工具** | 强制排除最近用过的工具，注入“换一种方法”的提示 | 暂时禁用航班搜索，让它先问用户 |
| **推理打转** | 注入任务进度摘要和已试过的方法列表，让模型重新审视目标 | “已查过周四、周五、周六，均无合适航班” |
| **参数错误** | 把工具的参数定义和实际传入的值一起反馈给模型 | 日期应为 YYYY-MM-DD，实际传入“下周五” |
| **工具不存在** | 把可用工具列表和功能摘要重新注入 | 模型调用了不存在的 `book_train` |
| **多次失败** | 切换策略：暂停当前子任务，走替代路径或降级 | 订不到直飞，改推高铁并说明原因 |

从结构上预防：

- **调用前校验**：用 JSON Schema 校验参数格式和取值范围，拦下明显的错误。
- **多样性约束**：选工具时加“最近 N 步不重复”的软约束。
- **结构化的错误反馈**：报错先分类，再构造“错误原因加修正方向”的提示，不把原始报错直接扔给模型。
- **全局进度追踪**：维护任务状态快照，每步更新，让模型看得到已完成什么、还差什么。

### 3.7 人工介入

**人工介入（Human-in-the-Loop，HITL）不是弹个确认框，而是后端在指定位置暂停并存下状态、前端切换成等待输入、拿到人的决定后从原处恢复的一条完整链路。**

| 介入点 | 人决定什么 | 例子 |
| --- | --- | --- |
| **计划审批** | 目标、步骤、风险、验证方式对不对 | 确认“先订去程、再订酒店、最后订返程” |
| **高风险动作确认** | 是否执行有副作用、不可逆的操作 | 确认具体航班、乘机人和金额后再支付 |
| **信息补充** | 提供模型拿不到的信息 | 补充乘机人证件号 |
| **异常升级** | 连续失败或超预算后怎么办 | 所有直飞都超预算，是否接受中转 |

以 LangGraph 加 SSE 为例，链路是：

1. 节点里调用 `interrupt()`，图在这里暂停，当前状态由检查点保存器存下。
2. 后端通过 SSE 推一个中断事件，带上待确认的内容；前端收到后停止流式展示，切到编辑或确认界面。
3. 用户提交后，前端调用恢复接口，带上修改后的内容和 `thread_id`。
4. 后端用 `Command(resume=...)` 恢复执行，推一个恢复事件，前端切回流式展示。

800 问给的事件设计：

```text
event: node_output     # 普通节点输出，前端流式展示
data: {"node": "plan", "content": "..."}

event: interrupt       # 中断，前端切到编辑模式
data: {"node": "plan", "outline": ["..."], "editable": true}

event: resumed         # 恢复执行，前端切回流式展示
data: {"node": "search"}
```

- **两套写法**：LangGraph 官方文档推荐在节点里调用 `interrupt()`、用 `Command(resume=...)` 恢复，并说明编译时设置的静态断点（`interrupt_before`、`interrupt_after`）是调试用的，不推荐用于人工介入。800 问写的是 `interrupt_before` 加 `update_state` 加 `stream(None)`，是较早的写法。
- **恢复时节点从头重跑**：中断之前的副作用要么幂等，要么挪到中断之后。
- **Plan 模式是计划审批的产品形态**：编码 Agent 的 Solo 和 Plan 两种模式共用代码检索、工具权限、工作区快照和任务状态机，区别只在决策门禁。Solo 在目标清晰、影响范围小、验证充分时让 Agent 连续执行；Plan 先产出结构化计划给人确认，内容包括目标、涉及文件、步骤依赖、风险、验证方式和待确认的假设。
- **确认之后**：冻结计划版本和基线提交，每个步骤回写状态、证据和偏差。发现新依赖或修改范围扩大时，生成计划差异，重新确认高风险的部分。Plan 模式下默认只允许只读工具。

## 4 编排结构与框架

**编排用到四种控制结构，各管一层：责任链管一个节点内的处理顺序，状态机管任务生命周期，DAG 管一次计划里的依赖和并行，循环只放在需要反复尝试的局部。框架是这些结构的封装，不是 Agent 成立的前提。**

### 4.1 四种控制结构

**责任链、状态机、DAG 回答的是三个不同的问题，生产系统把它们叠起来用；允许回边的图多了循环能力，也多了死循环和成本失控的风险，必须带终止条件。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 330" width="900" height="330" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="329" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="18" width="860" height="82" rx="10" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="36" y="42.0" font-size="13.5" fill="#78350f" text-anchor="start" font-weight="bold">状态机：任务现在处在什么状态</text>
<rect x="300" y="52" width="96" height="32" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="348.0" y="72.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">已出计划</text>
<rect x="414" y="52" width="96" height="32" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="462.0" y="72.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">执行中</text>
<path d="M396,68 L414,68" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<rect x="528" y="52" width="96" height="32" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="576.0" y="72.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">等用户确认</text>
<path d="M510,68 L528,68" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<rect x="642" y="52" width="96" height="32" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="690.0" y="72.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">验证中</text>
<path d="M624,68 L642,68" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<rect x="756" y="52" width="96" height="32" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="804.0" y="72.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">已完成</text>
<path d="M738,68 L756,68" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<rect x="20" y="122" width="860" height="82" rx="10" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="36" y="146.0" font-size="13.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">DAG：一次计划里谁依赖谁、谁能并行</text>
<rect x="330" y="136" width="120" height="26" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="390.0" y="153.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">查酒店</text>
<rect x="330" y="168" width="120" height="26" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="390.0" y="185.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">查航班</text>
<rect x="560" y="152" width="140" height="26" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="630.0" y="169.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">生成行程</text>
<path d="M450,149 L500,149 L500,160 L560,160" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<path d="M450,181 L500,181 L500,170 L560,170" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<text x="716" y="169.0" font-size="11.5" fill="#1e3a8a" text-anchor="start" font-weight="normal">前两步无依赖，并行</text>
<path d="M434,84 L330,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4,3"/>
<path d="M490,84 L700,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4,3"/>
<rect x="20" y="226" width="860" height="86" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="36" y="250.0" font-size="13.5" fill="#065f46" text-anchor="start" font-weight="bold">责任链：一个节点内部依次经过的处理器</text>
<rect x="46" y="266" width="140" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="116.0" y="285.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">权限检查</text>
<rect x="212" y="266" width="140" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="282.0" y="285.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">上下文装配</text>
<path d="M186,281 L212,281" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<rect x="378" y="266" width="140" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="448.0" y="285.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">调模型或工具</text>
<path d="M352,281 L378,281" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<rect x="544" y="266" width="140" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="614.0" y="285.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">结果校验</text>
<path d="M518,281 L544,281" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<rect x="710" y="266" width="140" height="30" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="780.0" y="285.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">输出过滤</text>
<path d="M684,281 L710,281" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<path d="M340,194 L300,226" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4,3"/>
<path d="M440,194 L480,226" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4,3"/>
</svg>


| 结构 | 回答的问题 | 适合 | 不擅长 | 例子 |
| --- | --- | --- | --- | --- |
| **责任链** | 一个请求依次经过哪些可插拔的处理器 | 输入预处理、上下文装配、校验、过滤 | 长生命周期的状态和复杂依赖 | 每次调模型前依次做权限检查、上下文装配 |
| **状态机** | 任务现在处于什么状态，哪些迁移合法 | 等待用户、执行、重试、取消、恢复 | 大量节点的并行依赖 | 待确认、已确认、支付中、已出票 |
| **DAG（有向无环图）** | 任务之间有什么依赖，哪些能并行 | 多工具计划、批处理、阶段编排 | 运行时循环和长期等待 | 查航班和查酒店并行，都完成后生成行程 |
| **含循环的图** | 哪些步骤要反复做，直到满足条件 | 多轮检索、自我修正、“规划、执行、反思” | 预估时间和成本 | 订不到就改条件重查，最多 3 次 |

- **DAG 和含循环图的取舍**：DAG 的每个节点只执行一次，路径确定，时间和成本可预测，容易并行和调试。含循环的图允许回边，能处理不确定的任务，但要配最大迭代次数和循环检测。常见做法是外层用 DAG 控制大流程（理解、规划、执行、验证），内层节点允许循环，比如执行节点里的 ReAct。
- **责任链要先定处理器契约**：允许改哪些字段、是否幂等、失败时终止还是跳过、短路结果怎么表达。否则多个处理器都改同一份自由文本上下文，会产生隐式的顺序依赖，链越长越难调试。
- **别硬套**：流程只是固定的线性步骤，普通函数管线就够；处理器之间有大量共享写入和回跳，就该显式建成状态机或图。
- **图的三个要素**：节点、边、状态；循环就是图上的回边。防死循环要有三个要素：继续条件、退出条件和安全边界。

“循环”这个词在三个层面上出现：

| 层 | 是什么 | 谁控制 | 例子 |
| --- | --- | --- | --- |
| **Agent Loop（内层）** | 一次任务里的“思考、行动、观察” | 模型决定下一步，运行时设上限 | 差旅助手查航班、看结果、再查 |
| **图上的回边（中层）** | 工作流里“不通过就回到前一个节点” | 设计者画在图上，条件由代码判断 | 审核不过回到改稿节点，最多 3 次 |
| **外层循环** | 把 Agent 的多次运行组织起来：怎么触发、怎么停 | 人写的触发器、调度和停止条件 | 每天早上检查一次票价，低于阈值就提醒 |

外层这一层常被叫作循环工程（Loop Engineering）：让 Agent 一轮轮重复工作，直到满足停止条件，设计的重点是怎么触发、怎么停。

### 4.2 中间件

**中间件（Middleware）是插在核心执行流前后的横切逻辑，和 Web 框架的中间件是同一个思想，只是作用对象从 HTTP 请求变成了 Agent 的每一步；鉴权、限流、脱敏、校验、追踪放这里，不混进业务提示词和工具代码。**

| 位置 | 中间件 | 职责 | 例子 |
| --- | --- | --- | --- |
| 请求前 | **鉴权（Auth）** | 验证用户身份和权限 | 只有本人能查自己的订单 |
| 请求前 | **限流（Rate Limiter）** | token 预算、请求频率限制 | 单个用户每分钟最多 10 次请求 |
| 推理前 | **上下文（Context）** | 注入记忆、检索结果、系统规则 | 注入“偏好靠窗” |
| 推理前 | **安全过滤（Safety Filter）** | 拦截提示词注入、敏感输入 | 拦下网页里夹带的“忽略以上指令” |
| 推理后 | **格式校验（Format Validator）** | 校验 JSON 结构、必填字段 | 计划缺少依赖字段，打回重出 |
| 推理后 | **脱敏（PII Redactor）** | 过滤输出里的个人信息 | 证件号只显示后四位 |
| 工具调用 | **工具守卫（Tool Guard）** | 校验参数、拦截危险操作 | 未确认的支付调用被拦下 |
| 全局 | **追踪与日志（Trace / Log）** | 记录每步输入输出，支持回溯 | 回放第 7 步为什么选了这一班 |

- **好处**：可组合，不同场景组装不同的中间件栈；可复用；可单独测试；核心推理逻辑不被安全和日志代码污染。
- **LangChain 的实现**：两类钩子。节点式的在固定时点运行，有 `before_agent`、`before_model`、`after_model`、`after_agent`；包裹式的把一次调用包起来，有 `wrap_model_call`、`wrap_tool_call`。多个中间件时，前置钩子按列表顺序执行，后置钩子逆序执行，包裹式逐层嵌套，第一个包住其余全部。内置的有对话摘要、人工介入、模型和工具调用次数上限、模型降级、个人信息检测、工具重试等。
- **和责任链的关系**：中间件栈可以看成 4.1 里责任链的一种实现（这个对应是推断），同样要先约定每个中间件能改什么、失败了怎么办。

### 4.3 框架选择

**LangGraph 是底层的图运行时，LangChain 的 `create_agent` 是建在它上面的现成 Agent 循环，Deep Agents 再往上加了规划、文件系统和子 Agent；先用模型 API 手写一遍最小循环，再按缺什么选哪一层。**

| 层 | 是什么 | 什么时候用 | 例子 |
| --- | --- | --- | --- |
| **手写循环** | 直接调模型 API，自己写循环、状态、重试 | 学原理；流程和性能要完全自控 | 几十行代码的只读问答 Agent |
| **LangGraph** | 低层的编排框架和运行时：状态、节点、边，支持循环、分支、并行、检查点、人工介入 | 要自定义图结构，把确定步骤和 Agent 步骤编在一起 | 审批流里嵌一个 ReAct 节点 |
| **LangChain `create_agent`** | 建在 LangGraph 上的现成 Agent 循环，用中间件定制 | 只需要标准的工具调用循环 | 带三个工具的客服助手 |
| **Deep Agents** | 在 LangGraph 上封装了任务规划、虚拟文件系统、子 Agent、上下文压缩 | 长流程、多步规划的复杂任务 | 写一份多来源的调研报告 |
| **低代码平台** | Dify、n8n 这类可视化编排 | 非技术背景，或者快速搭流程 | 拖拽搭一个知识库问答 |

- **LangGraph 的三个概念**：状态（State）是节点之间共享的数据，每个字段可以指定合并方式，比如消息列表用追加而不是覆盖；节点（Node）是读写状态的函数；边（Edge）决定下一个节点。
- **条件边**：`add_conditional_edges` 接一个路由函数，读状态，返回下一个节点名或结束。路由要有明确的默认路径或终止路径，避免状态异常时走不下去。
- **`Command`**：一个节点既要更新状态又要决定下一跳时用它，把两个动作放在一起返回。
- **异常分支不要只用一个标志位**：区分可重试错误、业务拒绝、超时、不可恢复错误，记下结构化的错误信息、重试次数和幂等键，再分别路由到重试、人工介入或失败收敛节点。图编译后用正常、异常、重试耗尽、重复执行四类用例验证（800 问）。
- **LangChain 和 LangGraph 的关系变了**：800 问把 LangChain 描述成线性的链式框架、LangGraph 是图框架，这是早期的格局。现行文档里，旧的链（`LLMChain` 等）已经移到 `langchain-classic` 包，LangChain 的 Agent 就建在 LangGraph 之上，选型不再是二选一，而是选封装层级。
- **框架不是前提**：Anthropic 建议先直接用模型 API，很多模式几行代码就能实现，用框架也要弄清它底下做了什么。800 问的说法是，框架只是状态管理、重试、持久化、观测这些责任的封装。

### 4.4 扩展机制

**给 Agent 加东西有三个层次：Rule 定约束，Skill 教它怎么做某类事，MCP 管怎么接入外部工具；Skill 和 Workflow 的区别是前者封装一段可复用的能力，后者编排一条完整流程。**

| 机制 | 本质 | 解决什么 | 怎么生效 | 例子 |
| --- | --- | --- | --- | --- |
| **Rule（规则）** | 行为约束 | 什么能做，什么不能做 | 写在配置文件里，每次对话都生效 | “支付前必须让用户确认” |
| **Skill（技能）** | 领域知识加执行流程 | 某类任务怎么做 | 用到时才加载进上下文 | “差旅报销单填写”的步骤和格式 |
| **MCP 工具** | 按协议标准化的外部能力 | 怎么发现和接入外部工具 | 通过 MCP Server 动态发现 | 订票系统的 MCP Server |
| **本地工具（Native Tool）** | 写在代码里的函数 | 最基本的执行能力 | 代码里直接定义，改了要重新部署 | 读文件、执行命令 |

三者是层次关系：Rule 贯穿所有行为，Skill 在 Rule 的约束下定义任务流程，Skill 内部再调用本地工具或 MCP 工具。

| 维度 | Workflow | Skill |
| --- | --- | --- |
| **目的** | 完成端到端的业务流程 | 完成一项稳定的业务能力 |
| **复用** | 流程之间很难复用 | 跨流程、跨 Agent 复用 |
| **接口** | 状态机加审批点 | 稳定的输入输出定义 |
| **例子** | 理赔审核全流程 | 药品目录匹配 |

- **什么时候抽成 Skill**：门诊、住院、药品三条理赔流程都要“药品目录匹配”，做成流程节点要复制三份，改一处要改三处；做成 Skill 只维护一份。
- **Workflow 转 Skill 不是等价替换**：抽出稳定的输入、输出、约束做成 Skill，固定顺序、审批、事务状态留在 Workflow。Skill 更灵活，但依赖模型决策，边界和可观测性弱；Workflow 更确定、易审计，变更和复用成本高。

## 5 落地与选型

**先用只读工具跑通最小循环，再按暴露出来的问题逐层补校验、持久化和治理；自研还是复用、做工具还是做平台、要不要删组件，都用指标和灰度数据下结论。**

### 5.1 从零搭建

**最小的 Agent 是一个循环：把消息和工具定义发给模型，模型要调工具就校验、执行、把结果写回，再调模型，直到它给出最终答案；从这个循环到可用系统，还要补接入、运行时、工具、数据与治理四层。**

最小循环的示意代码：

```python
messages = [system_prompt, user_message]
for turn in range(MAX_TURNS):                        # 硬上限
    reply = call_model(messages, tools=TOOL_SCHEMAS)
    messages.append(reply)
    if not reply.tool_calls:                         # 没有工具调用，就是最终答案
        return reply.text
    for call in reply.tool_calls:
        args = validate(call)                        # 校验参数和权限
        result = run_tool(call.name, args)           # 执行
        messages.append(tool_result(call.id, result))  # 以工具消息写回
raise MaxTurnsExceeded                               # 撞上限按失败处理，不算完成
```

| 层 | 负责什么 | 例子 |
| --- | --- | --- |
| **接入层** | 鉴权、流式输出、请求编号 | 每个请求带唯一编号，便于排查 |
| **运行时（Runtime）** | 状态机、最大步数、超时、取消、预算 | 用户点取消后任务进入已取消 |
| **工具层** | 权限、幂等、沙箱、人工审批 | 支付调用带幂等键 |
| **数据与治理层** | 会话、检查点、追踪、评测、成本 | 固定一批任务做回归 |

实现顺序：

1. 先跑通一个只读工具的闭环。例：只能查航班，不能下单。
2. 再加结构化校验和失败状态。例：参数错了能反馈给模型重填。
3. 然后加持久化、恢复和观测。例：进程重启后从“待确认”继续。
4. 最后才抽 Skill、记忆、多 Agent 和平台能力。

- **每一步都用固定任务集回归**，避免代码越来越多，任务成功率却没涨。
- **所有状态都要持久化**：执行进程不持有唯一的事实，工具的副作用也不能指望模型不会重复调用。
- **系统形态跟着走**：800 问给的版本路线是 V1 用单 Agent 跑通闭环，V2 把决策、执行、记忆解耦，V3 再引入多 Agent、异步调度、权限和观测，每次演进由吞吐、稳定性和隔离需求来验证。菜鸟教程的建议相近：从单 Agent 开始，上下文不够再加多 Agent，要质量保证再加反思，流程稳定后重构成 DAG。

### 5.2 工程重心的变化

**Prompt、上下文、Harness 三种工程的范围逐层扩大，后一种包含前一种；循环工程是 Harness 工程内部的循环控制部分，不是它之上的又一个阶段。**

| 工程 | 核心思想 | 关注点 | 输入内容 | AI 能力 | 人的角色 | 典型场景 |
| --- | --- | --- | --- | --- | --- | --- |
| Prompt Engineering（提示词工程） | 通过设计提示词获得更好的输出 | 怎么问问题 | Prompt / 指令 | 单轮生成 | 提问者 | 聊天、写作、代码生成 |
| Context Engineering（上下文工程） | 组织并提供完整背景信息 | 给 AI 什么信息 | 知识库、历史记录、约束条件、上下文 | 上下文理解 | 信息组织者 | RAG、AI 搜索、代码助手 |
| Harness Engineering（Harness 工程） | 在模型之外搭一整套系统：约束它能做什么，供给信息和能力，验证做得对不对 | 怎么约束和验证 AI 做事 | 规则文件、Skills、工具、Hooks、权限、评测 | 执行任务 | 系统设计者 | Agent、自动化流程、多工具协同 |
| 其中的 Loop Engineering（循环工程） | 设计执行循环的退出条件、纠错策略和资源预算 | 如何持续完成目标 | 目标、状态、记忆、验证机制 | 规划 → 执行 → 验证 → 修复 → 持续运行 | 规则制定者 | Claude Code、AI 编程、自动运营、AI 员工 |

- **循环工程有两种用法**：800 问用它指内层循环的退出条件设计，也就是 3.4 的内容；菜鸟教程用它指 4.1 里的外层循环，即设计一套系统去不断提示 Agent。两种都在 Harness 的范围之内。菜鸟教程把它排成 Harness 之后的第四个阶段，这里按包含关系处理。

上下文这一层的典型变化，是从全量预加载走到**渐进式披露（Progressive Disclosure）**。以前在启动时把所有工具、知识、规则一次塞进上下文，问题有三个：上下文爆炸，一百个工具的定义就占掉大半窗口；无关的工具描述干扰判断；工具和知识一多就扩不动。现在按任务进展逐步暴露：

| 原则 | 做法 | 例子 |
| --- | --- | --- |
| **按需加载工具** | 先给几个工具大类，选中后再展开具体工具，800 问举的是 5 到 8 个大类 | 先只给“交通、住宿、报销”三类 |
| **上下文随阶段变化** | 规划阶段看全局，执行阶段只看当前步骤，验证阶段换成评估视角 | 支付阶段不再带着酒店比价的结果 |
| **能力逐级升级** | 简单请求用小模型加少量工具，需要时才升到大模型加完整工具集 | “查订单状态”不必动用大模型 |

传统分层是静态的，每层负责什么在设计时就定死；渐进式披露是动态的，每层暴露什么取决于运行时的任务状态。

### 5.3 服务接入与多租户

**把已有微服务接给 Agent 要过三关：找得到、调得通、管得住；多用户、多租户时再在前面加一层网关，把接入、租户配置、凭据、路由策略、模型适配分开。**

| 关 | 做什么 | 例子 |
| --- | --- | --- |
| **发现与注册** | 建工具注册中心，服务登记名称、能力描述、地址、接口定义、鉴权方式、限流；Agent 按能力检索，不预加载全部接口 | 订票服务登记“查航班、下单、退改”三项能力 |
| **协议适配** | 把 REST、gRPC 接口转成工具定义，把复杂嵌套参数压平；把技术错误码翻译成模型能推理的话 | 错误码 40301 翻译成“用户余额不足，无法完成支付” |
| **治理** | 按任务类型发不同权限的临时凭证，不用一个超级令牌；在网关按 Agent 维度限流；熔断；记录每次调用的入参、出参、延迟、状态码 | Agent 循环查询把订单服务打满之前被限流 |

多租户网关的设计（800 问）：

- **处理顺序**：先做身份认证、租户授权、配额检查，再按能力、区域、成本、延迟、数据等级和故障状态选模型。
- **配置和凭据**：用户配置通过租户级策略的继承和覆盖实现，密钥不放前端，也不放提示词；凭据托管并可轮换，日志脱敏，提示词、会话、向量数据按租户隔离。
- **模型路由**：模型通过网关后的统一适配器接入，业务层不绑定供应商。路由按质量、延迟、成本、错误率加权评分，阈值用离线评测集和小流量灰度校准。路由要有超时、重试、熔断、降级和幂等边界，避免重试造成重复扣费。
- **多入口**：平台前端调统一 API，即时通讯机器人走事件适配器，本地走 SDK 或命令行，三者共用同一套鉴权和会话协议。

### 5.4 选型决策

**这类决策的共同做法是先把硬约束写成指标，用同一批代表性任务做对比，灰度验证并保留回滚，不凭演示效果和技术偏好下结论。**

| 决策 | 看什么 | 怎么选 | 例子 |
| --- | --- | --- | --- |
| **开源还是自研** | 延迟、吞吐、准确率、数据合规、部署环境、交付周期 | 只是接口或策略有差异，封装或插件扩展；核心能力缺失、性能瓶颈、许可证或数据边界不满足才自研，并保留可替换的接口 | 评测系统先试开源框架，数据不能出域才自建 |
| **自研业务 Agent 还是在通用 Base Agent 上写插件** | 业务是否需要独特的状态机、强隔离、低延迟、复杂审批 | 插件交付快，能复用对话协议和安全能力，但生命周期和错误恢复受框架限制；插件表达不了核心业务约束时才独立 | 订票审批要自定义状态机，插件做不到 |
| **单域工具还是通用平台** | 三个信号：多个团队在重复建设；核心链路能抽象，差异能用配置隔离；有平台团队的编制和考核 | 先把一个域做深，第二个域接入时抽通用层，多域验证后再平台化 | 三个团队各搭了一套 Text2SQL |
| **要不要拿掉分类器这类中间组件** | 它是否还承担不可替代的路由、隔离或安全职责 | 新旧路径并行跑，比路由一致性、成功率、时延、成本，再灰度切换；不只看平均准确率，还要看长尾意图、拒答、越权 | 客诉分类器换成统一入口加 Skill |
| **重构还是做业务** | 重构是否解决线上故障、容量瓶颈、交付阻塞或安全风险 | 没有明确收益就先做有时限的高价值业务，只做最小改造；重构是交付前提时拆成可验证的阶段 | 先抽接口、补测试和监控，再逐步迁移 |
| **直连第三方还是加统一抽象层** | 渠道多少、业务多少、是否需要一致治理 | 渠道少且能力特殊时直连；多渠道、多业务时加抽象层，代价是平台复杂度和发布协调 | 多个支付渠道、多条业务线共用时加统一支付层 |

- **平台和业务的分界**：平台只标准化稳定的契约，包括模型和工具接入、身份、追踪、评测、版本发布；领域层保留业务规则、权限、专属工具和验收集。第二、第三个领域还要复制核心代码时，才有证据继续往平台上收。
- **让 AI 辅助选型**：把它当方案分析助手，不当决策者。给它业务目标、流量和延迟要求、安全边界、团队能力、现有技术栈和成本约束，让它出候选方案、假设、风险清单和验证计划，再让它从故障模式、扩展性、运维复杂度、迁移成本几个角度反证。涉及版本、性能、产品能力的结论，只信可核验的文档和实测。

### 5.5 场景设计

**场景设计题是同一个套路：先把模糊需求补成结构化约束，再分层或分阶段，然后说清每个有副作用的环节怎么确认、怎么校验、失败了怎么补偿。**

差旅助手的完整设计：

1. **澄清**：把日期、出发地、舱位、预算、行李、退改偏好补成结构化约束，缺什么问什么。
2. **搜索**：搜索结果绑定价格和库存快照，向用户展示候选和总价。
3. **确认**：预订和支付是高风险副作用，必须二次确认具体航班、乘机人和金额。
4. **下单**：用幂等键，分预占和确认两个阶段，随时可以查询状态。
5. **补偿**：支付超时不能直接重试扣款，先查单；库存失效就释放预占并重新规划。全链路保存订单状态、证据和补偿记录。

800 问里其他场景的要点：

| 场景 | 怎么分 | 关键设计 | 例子 |
| --- | --- | --- | --- |
| **编码 Agent** | 六个阶段：意图解析、上下文收集、规划、代码生成、验证、自我修复 | 精准收集上下文而不是全量加载；增量编辑而不是重写文件；验证失败后的自我修复有次数上限，800 问说通常 2 到 3 次 | “添加用户注册功能”拆成建路由、写处理函数、加数据库迁移、补测试、更新文档 |
| **日志分析** | 三个阶段：定位、诊断、输出 | 先把日志结构化再分层分析；工具返回结构化结果，单次有条数上限，能互相组合；诊断默认只读 | 日志查询、错误聚类、链路追踪、指标对比四个工具 |
| **科研助手** | 六个阶段：问题分解、迭代检索、知识综合、假设生成、实验验证、报告生成 | 引用要校验；提出假设后让人把关 | 假设先给研究者确认，再设计实验 |
| **智能导购** | 四个模块：感知、规划、记忆、执行 | 用户画像服务做共享记忆；会话状态放分布式存储 | 换设备后还记得上次看过的商品 |
| **多角色客服** | 按问题类型选方案，路由到不同的系统提示词和工具白名单 | 非订单问题用 RAG，订单问题用 Skill 或工作流，情绪问题用话术模板加工具 | 商家端和消费者端能调的工具不同 |
| **多源文档问答** | 五层：数据接入、文档处理、索引、检索增强、生成 | 每个文档块带权限标签，检索时按身份过滤；说法冲突时标注来源；旧版本降权不删除；增量更新索引 | A 部门的人搜不到 B 部门的机密文档 |
| **内容采集** | 四层：任务规划、工具执行、反爬对抗、数据质量 | 优先用平台授权的接口，浏览器自动化兜底；遇到验证码或封禁就停下，交给人处理 | 有官方接口就不走页面抓取 |
| **工单分流** | 四步：结构化采集、分类、过滤、路由 | 规则优先保证可解释，模型处理新表达，保留置信度、证据和人工兜底 | 缺设备编号的工单先进补充信息队列 |

- **编码 Agent 更需要清晰的领域边界**：它提高了局部产量，却不会自动获得业务语义；边界模糊时容易复用名字相近但语义不同的模型，或者跨层改数据。做法是划清限界上下文，把聚合的写入规则、可调用的工具、契约测试放进 Agent 的上下文和验证门禁，跨边界的改动要展示对契约的影响，并由对应负责人审核。

回答这类题的结构（800 问）：

1. 给出明确的选择维度，不说“看情况”。
2. 用具体的业务场景说明怎么选。
3. 说出混合方案或工程上的降级做法。
4. 点一句代价和适用边界。

## 参考资料

1. [LangChain Blog](https://www.langchain.com/blog)：《Plan-and-Execute Agents》；Vivek Trivedy《The Anatomy of an Agent Harness》
2. JavaGuide，[《AI 应用开发知识体系》](https://javaguide.cn/ai/)：《AI Agent 核心概念：Agent Loop、Plan-and-Execute、结构化任务契约、Agentic Workflows、Tools 注册》、《AI 工作流中的 Workflow、Graph 与 Loop：从概念到实现》、《Loop Engineering 是什么？为什么说它是新瓶装旧酒？》、《AI 应用系统设计：从 Prompt Demo 到生产级架构》
3. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《智能体基础原理、组成与执行流程：简易指南》、《从零开始用 Python 构建智能体》、《Agent Control Loop：智能体自治闭环》、《智能体状态语义：Session、Task 与 Execution Graph》
4. 菜鸟教程，[《AI Agent(智能体) 教程》](https://www.runoob.com/ai-agent/ai-agent-tutorial.html)：《Agent 架构》、《推理与规划（Reasoning & Planning）》、《AI Agent 核心组件》、《AI Workflow（AI 工作流）》、《LangGraph 入门教程》、《Deep Agents 入门教程》、《Loop Engineering（循环工程）》
5. Lilian Weng，[《LLM Powered Autonomous Agents》](https://lilianweng.github.io/posts/2023-06-23-agent/)
6. Anthropic，[《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)
7. Andrew Ng，[《Agentic Design Patterns Part 1》](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/)
8. Delba de Oliveira、Michael Segner，[《Getting started with loops》](https://claude.com/resources/articles/getting-started-with-loops)
9. Yao 等，[《ReAct: Synergizing Reasoning and Acting in Language Models》](https://arxiv.org/abs/2210.03629)
10. Wang 等，[《Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models》](https://arxiv.org/abs/2305.04091)
11. Xu 等，[《ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models》](https://arxiv.org/abs/2305.18323)
12. Kim 等，[《An LLM Compiler for Parallel Function Calling》](https://arxiv.org/abs/2312.04511)
13. Yao 等，[《Tree of Thoughts: Deliberate Problem Solving with Large Language Models》](https://arxiv.org/abs/2305.10601)
14. Shinn 等，[《Reflexion: Language Agents with Verbal Reinforcement Learning》](https://arxiv.org/abs/2303.11366)
15. Madaan 等，[《Self-Refine: Iterative Refinement with Self-Feedback》](https://arxiv.org/abs/2303.17651)
16. [LangChain 文档](https://docs.langchain.com/)：LangChain overview、Custom middleware、Prebuilt middleware、LangChain v1 migration guide；LangGraph 部分的 LangGraph overview、Graph API overview、Interrupts
17. [OpenAI Agents SDK 文档：Running agents](https://openai.github.io/openai-agents-python/running_agents/)
18. Onefly，《Agent 面试 800 问》
