---
{"dg-publish":true,"permalink":"/技术/AI/Agent/3 Agent记忆与上下文/","tags":["Agent"],"dgShowToc":true,"dg-note-properties":{"tags":["Agent"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 352" width="900" height="352" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="351" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="150" y="18" width="600" height="46" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="46.4" font-size="15" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Agent 记忆与上下文：窗口内管上下文，窗口外存记忆，进程外保进度</text>
<path d="M450,64 L450,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M99.5,86 L800.5,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M99.5,86 L99.5,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="18.0" y="106" width="163" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="99.5" y="128.0" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">1 上下文、记忆与状态</text>
<text x="99.5" y="145.2" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">先分清几个概念</text>
<rect x="18.0" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="28.0" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 四个概念的边界</text>
<text x="28.0" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 窗口里放什么</text>
<text x="28.0" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 长上下文为什么失效</text>
<path d="M274.75,86 L274.75,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="193.25" y="106" width="163" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="274.75" y="128.0" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 上下文管理</text>
<text x="274.75" y="145.2" font-size="11" fill="#1e3a8a" text-anchor="middle" font-weight="normal">窗口内：每轮给模型看什么</text>
<rect x="193.25" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="203.25" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 四类手段</text>
<text x="203.25" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 写出与选入</text>
<text x="203.25" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 压缩</text>
<text x="203.25" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 压缩后不丢关键信息</text>
<text x="203.25" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 提示词缓存</text>
<text x="203.25" y="298.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· Code Agent 的上下文</text>
<path d="M450.0,86 L450.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="368.5" y="106" width="163" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="450.0" y="128.0" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">3 记忆架构</text>
<text x="450.0" y="145.2" font-size="11" fill="#065f46" text-anchor="middle" font-weight="normal">窗口外：怎么分层、存哪</text>
<rect x="368.5" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="378.5" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 记忆的分类</text>
<text x="378.5" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 存储选型</text>
<text x="378.5" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 代表方案</text>
<path d="M625.25,86 L625.25,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="543.75" y="106" width="163" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="625.25" y="128.0" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">4 记忆的写入、检索与维护</text>
<text x="625.25" y="145.2" font-size="11" fill="#065f46" text-anchor="middle" font-weight="normal">窗口外：怎么写、查、改</text>
<rect x="543.75" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="553.75" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 写入</text>
<text x="553.75" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 检索</text>
<text x="553.75" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 用记忆补全模糊需求</text>
<text x="553.75" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 冲突与更新</text>
<text x="553.75" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 整合与遗忘</text>
<text x="553.75" y="298.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 质量与评测</text>
<text x="553.75" y="320.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 共享记忆的治理</text>
<path d="M800.5,86 L800.5,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="719.0" y="106" width="163" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="800.5" y="128.0" font-size="12.5" fill="#78350f" text-anchor="middle" font-weight="bold">5 状态持久化与恢复</text>
<text x="800.5" y="145.2" font-size="11" fill="#78350f" text-anchor="middle" font-weight="normal">进程外：进度怎么保存和恢复</text>
<rect x="719.0" y="166" width="163" height="168" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="729.0" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 检查点</text>
<text x="729.0" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 恢复</text>
<text x="729.0" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 等待、续接与会话边界</text>
</svg>


| 章节 | 说明 |
| --- | --- |
| **1 上下文、记忆与状态** | 上下文是模型这一轮看到的输入，状态记任务进度，记忆存以后还能用的信息；窗口放得下不等于用得好。 |
| **2 上下文管理** | 四个动作：写到窗口外、按需选进来、压缩、隔离；压缩有损，硬约束不进摘要，原文留底。 |
| **3 记忆架构** | 记忆按时间跨度、内容类型和变化快慢分层；用什么存储取决于怎么查。 |
| **4 记忆的写入、检索与维护** | 记忆是要维护的知识库：写入有准入，检索宁少勿多，冲突保留版本，后台整合和淘汰。 |
| **5 状态持久化与恢复** | 进度落在进程之外；恢复从最近的可验证边界继续，先核对结果不明的外部动作。 |

## 1 上下文、记忆与状态

**上下文是模型这一轮看到的输入，状态是系统记下的任务进度，记忆是跨步骤、跨会话还能重用的信息；窗口再大，也要靠后两者把上下文保持得小而准。**

以一个差旅预订助手为例：用户让它订下周去上海出差的机票和酒店，预算 5000 元，不坐红眼航班。它要搜航班、比酒店、下单、支付，对话会拖到几十轮；下个月用户还会回来说一句“按老样子订”。

### 1.1 四个概念的边界

**会话记录负责不丢信息，状态记录任务进行到哪，记忆保存以后还能用的信息，上下文是运行时每一轮从这三者里取出来拼成的模型输入。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 400" width="900" height="400" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="399" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="50" y="90" width="200" height="64" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="150.0" y="118.1" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">会话记录（Session）</text>
<text x="150.0" y="135.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">完整留底，只追加</text>
<path d="M250,122 L400,122" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="325" y="114.0" font-size="11.5" fill="#4b5563" text-anchor="middle" font-weight="normal">最近几轮、摘要</text>
<rect x="50" y="174" width="200" height="64" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="150.0" y="202.1" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">状态（State）</text>
<text x="150.0" y="219.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">任务进度，只经状态转换修改</text>
<path d="M250,206 L400,206" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="325" y="198.0" font-size="11.5" fill="#4b5563" text-anchor="middle" font-weight="normal">约束、进度</text>
<rect x="50" y="258" width="200" height="64" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="150.0" y="286.1" font-size="13.5" fill="#065f46" text-anchor="middle" font-weight="bold">记忆（Memory）</text>
<text x="150.0" y="303.9" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">跨会话重用，写入有准入</text>
<path d="M250,290 L400,290" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="325" y="282.0" font-size="11.5" fill="#4b5563" text-anchor="middle" font-weight="normal">相关的偏好和事实</text>
<rect x="400" y="24" width="130" height="40" rx="6" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
<text x="465.0" y="48.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">用户这一轮的输入</text>
<path d="M465,64 L465,90" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="400" y="90" width="130" height="232" rx="6" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
<text x="465.0" y="184.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">运行时组装</text>
<text x="465.0" y="202.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">按预算选入</text>
<text x="465.0" y="220.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">排序、分隔</text>
<text x="465.0" y="238.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">放不下就压缩</text>
<path d="M530,206 L590,206" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="590" y="150" width="150" height="112" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="665.0" y="193.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">上下文（Context）</text>
<text x="665.0" y="211.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">这一轮的模型输入</text>
<text x="665.0" y="229.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">每轮重建，按预算裁剪</text>
<path d="M740,206 L790,206" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="790" y="166" width="80" height="80" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="830.0" y="211.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">模型</text>
<path d="M830,246 L830,372 L26,372 L26,122 L50,122" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<path d="M26,206 L50,206" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<path d="M26,290 L50,290" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="822" y="300.0" font-size="11.5" fill="#065f46" text-anchor="end" font-weight="normal">输出：回复、工具调用和结果</text>
<text x="430" y="362.0" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">写回：消息追加到会话记录，状态转换更新状态，候选经准入写入记忆</text>
</svg>


| 概念 | 是什么 | 生命周期 | 怎么改 | 例子 |
| --- | --- | --- | --- | --- |
| **上下文（Context）** | 这一轮送进模型的全部 token | 每轮重建，随预算裁剪 | 由运行时组装 | 系统提示词、约束、摘要、最近 3 轮对话、航班搜索结果的预览 |
| **会话记录（Session）** | 完整的交互记录：每条消息、每次工具调用 | 持久 | 只追加 | 第 7 轮用户说过“不要早上 8 点前的” |
| **状态（State）** | 系统对任务推进过程的结构化刻画：阶段、已完成步骤、失败次数、关键中间结果、待确认项 | 当前任务 | 只能通过状态转换修改 | 阶段：待支付；已选 9 点的航班；下单失败 1 次 |
| **记忆（Memory）** | 之后可能被检索和重用的信息 | 跨步骤、跨会话 | 写入要有来源、作用域和准入校验 | 偏好靠窗；对花生过敏；常住上海 |

- **上下文不等于记忆**：上下文是工作集，临时，受窗口限制；压缩会销毁上下文里的细节，写在窗口外的记忆不受影响。反过来，一句话出现在上下文里，不等于它可以直接升级成持久事实或“已完成”状态。
- **不稳定常常是因为没有显式状态**：模型不擅长从一长段对话里推断任务做到了哪一步。把进度写成结构化状态，每轮告诉它现在在哪个节点，比加长历史有效。
- **用户反馈要变成状态**：用户说“太长了”，只把这句话留在历史里，模型可能看到了却不改。可靠的做法是更新会话级的偏好状态（如 `output_style: concise`），后面每轮按这个参数生成。

一条信息该放哪，可以问三个问题：

1. 下一轮还必须原样出现吗？是，放进状态或约束字段，每轮注入。
2. 下一次会话还用得上吗？是，走记忆的写入流程。
3. 出了问题需要回放吗？需要，它本来就在会话记录里，不必留在上下文中。

### 1.2 窗口里放什么

**上下文按槽位组装：稳定的规则和工具定义在前，硬约束和任务状态常驻，记忆、检索结果和历史按需进入；来源冲突时，系统规则高于当前输入，当前输入高于工具和知识库证据，历史偏好最低。**

| 槽位 | 内容 | 特点 | 例子 |
| --- | --- | --- | --- |
| **系统提示词** | 角色、规则、输出格式 | 每次都带，最稳定 | “你是差旅预订助手，支付前必须确认” |
| **工具定义** | 工具名、参数、说明 | 占用多，改动会打断缓存 | 搜航班、搜酒店、下单、支付 |
| **硬约束与任务状态** | 不可违反的条件、当前计划和进度 | 每轮原文注入，不参与压缩 | 预算 ≤ 5000；不坐红眼航班；机票已选，酒店待定 |
| **记忆** | 检索出的偏好和事实 | 按相关性选入，标注来源 | 偏好靠窗；对花生过敏 |
| **检索结果与工具返回** | 知识库片段、工具输出 | 按需注入，体积最容易失控 | 航班列表的预览 |
| **历史** | 会话摘要加最近几轮原文 | 持续增长，要压缩 | 之前比过的三家酒店 |
| **当前输入** | 用户这一轮的话 | 不可控 | “还是订上次那家吧” |

- **优先级**：系统规则 > 当前轮的明确输入 > 工具返回和知识库证据 > 历史偏好。偏好只影响默认选择，不能覆盖当前事实：用户一向订经济舱，这次明确说订商务舱，就订商务舱。同是证据，实时接口返回的状态高于知识库里的静态规则。
- **位置**：模型对开头和结尾的内容用得更好。目标和硬约束放在靠前的固定位置，最相关的证据靠近当前问题，必要时在末尾重申关键约束。调整顺序只改变输入的位置，不能控制模型的执行顺序。
- **分隔**：不同来源用明确的标签隔开并注明出处，否则模型可能把检索结果当成指令，把历史当成当前需求。
- **预算**：先给输出和工具调用留出余量，再按优先级分配。各槽位该占多少没有通用比例，要量出来再调；技术雷达把这种做法叫上下文剖析（Context profiling），列在“评估”。最大的节省往往来自简单的改动，比如在合适的时候清空会话、调缓存参数、让啰嗦的构建脚本安静下来。

### 1.3 长上下文为什么失效

**放得下不等于用得好：输入越长，模型用好其中信息的能力越差，错误、噪声和矛盾一旦进了上下文还会被反复引用；所以目标是最小的高信号 token 集合，不是更大的窗口。**

| 现象 | 含义 | 来源 | 例子 |
| --- | --- | --- | --- |
| **上下文腐化（Context Rot）** | 输入的 token 越多，表现越差 | Chroma 的技术报告 | 第 40 轮时把第 5 轮定下的预算忘了 |
| **中间丢失（Lost in the Middle）** | 相关信息在开头或结尾时用得最好，在中间明显变差 | Liu 等的论文 | 退改规则夹在 20 条检索结果中间，被忽略 |
| **上下文中毒（Poisoning）** | 幻觉或错误进了上下文，之后被反复引用 | Breunig 的归纳 | “已出票”被误写进摘要，后面一直以为订好了 |
| **上下文分心（Distraction）** | 上下文太长，模型过度依赖历史，重复以前的动作 | Breunig 的归纳 | 反复搜索已经搜过的航线 |
| **上下文混淆（Confusion）** | 多余的内容被用来生成低质量的回答，多余的工具尤其如此 | Breunig 的归纳 | 上下文里有租车工具的说明，没人要车也去查租车 |
| **上下文冲突（Clash）** | 后进来的信息和已有的信息矛盾 | Breunig 的归纳 | 先说“周一去”，十轮后说“改周二”，两条都留在历史里 |

- **实验数据**：Chroma 测了 18 个模型，表现都随输入变长而下降；同一批长期记忆问答题，只给相关片段（约 300 token）明显好于给完整历史（约 11.3 万 token）。Liu 等的结论来自多文档问答和键值检索两类任务。Laban 等把同样的任务从单轮一次说清改成多轮逐步给出，六类生成任务平均下降 39%，原因是模型常在前几轮做出假设、过早给出答案，走偏以后拉不回来。
- **下降是渐变的**：Anthropic 的说法是性能沿梯度下降，不是到某个长度突然断崖。它把这叫注意力预算（attention budget），每多一个 token 都要消耗一点；这是类比，没有具体数值。
- **没有通用的利用率阈值**：流传的“窗口用到 40% 以后变笨”是对早期经验说法的简化。它只是特定模型和任务上的观察，要用自己的任务评测。
- **噪声比缺失更危险**：缺信息时模型会追问或说不知道，多了无关信息它会自信地答错。
- **大窗口不能代替管理**：窗口扩到百万 token 以后，检索从“放不下所以必须做”变成“为了质量和成本才做”，但没有消失。全量塞入更贵，中间位置仍然用不好，权限过滤和引用溯源也更难做。

回答变差时，用对照实验区分是内容误导还是长度稀释：

| 实验 | 输入 | 变差说明什么 |
| --- | --- | --- |
| **A** | 短提示词加核心指令 | 基线 |
| **B** | A 加上可疑的内容 | 内容本身在误导 |
| **C** | A 加上无害的填充文本 | 纯粹是长度的问题 |

再把同一条核心指令分别放在开头、中间、结尾，比较遵循率；逐段删除提示词，看删掉哪一段后质量回升。

## 2 上下文管理

**上下文管理是四个动作：把信息写到窗口外，要用时再选进来，放不下就压缩，互相干扰就隔离；压缩是有损的，所以硬约束不进摘要，原始记录始终留底。**

### 2.1 四类手段

**各家列的清单不同，归起来都是写出、选入、压缩、隔离四类；实际系统四类一起用。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 316" width="900" height="316" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="315" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="24" y="96" width="180" height="120" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="114.0" y="143.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">窗口外</text>
<text x="114.0" y="161.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">文件、状态字段</text>
<text x="114.0" y="179.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">记忆库、会话记录</text>
<rect x="340" y="40" width="260" height="236" rx="10" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="470" y="64.0" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">主 Agent 的上下文窗口</text>
<rect x="356" y="80" width="170" height="36" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="441.0" y="102.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">规则、约束、任务状态</text>
<rect x="356" y="126" width="170" height="36" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="441.0" y="148.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">历史摘要</text>
<rect x="356" y="172" width="170" height="36" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="441.0" y="194.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">最近几轮原文</text>
<rect x="356" y="218" width="170" height="36" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="441.0" y="240.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">工具结果的预览和指针</text>
<path d="M526,190 L548,190 L548,144 L526,144" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<text x="555" y="172.0" font-size="13" fill="#d97706" text-anchor="start" font-weight="bold">压缩</text>
<path d="M340,130 L204,130" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="272" y="122.0" font-size="13" fill="#059669" text-anchor="middle" font-weight="bold">写出</text>
<text x="272" y="147.0" font-size="11" fill="#4b5563" text-anchor="middle" font-weight="normal">大结果、进度、约束</text>
<path d="M204,196 L340,196" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<text x="272" y="188.0" font-size="13" fill="#2563eb" text-anchor="middle" font-weight="bold">选入</text>
<text x="272" y="213.0" font-size="11" fill="#4b5563" text-anchor="middle" font-weight="normal">靠指针按需取回</text>
<rect x="710" y="96" width="166" height="120" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="793.0" y="143.2" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">子 Agent 的独立窗口</text>
<text x="793.0" y="160.9" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">探索、重试、原始结果</text>
<text x="793.0" y="178.4" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">都留在这里</text>
<path d="M600,130 L710,130" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-red)"/>
<text x="655" y="122.0" font-size="13" fill="#dc2626" text-anchor="middle" font-weight="bold">隔离</text>
<text x="655" y="147.0" font-size="11" fill="#4b5563" text-anchor="middle" font-weight="normal">交出子任务</text>
<path d="M710,196 L600,196" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-red)"/>
<text x="655" y="213.0" font-size="11" fill="#4b5563" text-anchor="middle" font-weight="normal">只收回结论</text>
</svg>


| 手段 | LangChain 的叫法 | Anthropic 的叫法 | 800 问的叫法 | 例子 |
| --- | --- | --- | --- | --- |
| **写出** | Write：便笺（scratchpad）、记忆 | 结构化笔记（structured note-taking） | 中间结果落库、关键信息外置 | 航班搜索的原始结果存成文件 |
| **选入** | Select：选记忆、选工具、检索知识 | 即时加载（just-in-time） | 按需回溯 | 用户问起第三班航班时再读文件 |
| **压缩** | Compress：摘要、裁剪 | 压缩（compaction）、清理工具结果 | 摘要压缩 | 前 30 轮压成一段结构化摘要 |
| **隔离** | Isolate：多 Agent、沙箱、状态对象里不暴露给模型的字段 | 子 Agent 架构 | 大任务拆子任务 | 酒店比价交给子 Agent，只收回结论 |

- **各适合什么任务**：压缩适合来回对话多的任务，结构化笔记适合有清晰里程碑的迭代开发，多 Agent 适合并行探索有收益的复杂研究和分析。
- **子 Agent 的账**：Anthropic 的描述是，子 Agent 可能用掉数万 token 去探索，返回的常常只是 1000 到 2000 token 的摘要。技术雷达把“用子 Agent 管理上下文”列在“试验”，理由是收益还没有被系统地测量过；它建议用上下文剖析确认主 Agent 的上下文确实变小了，并提醒把子 Agent 的完整记录拉回主线程查看进度，等于白隔离。
- **膨胀和循环调用互为因果**：工具反复调用把上下文撑大，上下文大了模型忘记目标，又继续调用。800 问给的三级防线是渐进压缩、激进截断（只留系统提示词、目标、最近两轮和关键结果）、硬重启（开新会话，注入任务摘要和已完成步骤）；循环本身靠调用指纹去重和步数上限打断。

### 2.2 写出与选入

**大块内容放到窗口外，窗口里只留做决策需要的最小信息，外加一个能找回原文的指针。**

| 对象 | 写到哪 | 窗口里留什么 | 例子 |
| --- | --- | --- | --- |
| **大体积工具结果** | 文件或对象存储 | 预览和路径 | “共 186 个航班，最低 1280 元，全量在 flights.json”，附最便宜的 5 条 |
| **计划与进度** | 待办清单、笔记文件、状态字段 | 每轮注入最新的清单 | 机票已选；酒店待比价；未支付 |
| **硬约束** | 独立的约束字段 | 每轮原文注入 | 预算 ≤ 5000；不坐红眼航班 |
| **已完成子任务的细节** | 数据库 | 一句结论和编号 | “机票已锁定，见订单 T123” |
| **知识和更早的历史** | 知识库、会话记录、记忆库 | 标识符：路径、查询语句、链接 | 差旅制度文档的路径 |

- **从工具侧控量**：工具的参数里声明返回上限，内部做分页，查询类工具强制 `LIMIT` 并只返回关键字段。第一轮可以只返回元信息（有多少条、怎么分布），由模型决定要不要看某个子集。
- **预览不是开头 N 行**：只返回路径，模型不知道结果是否成功、值不值得读，往往多调一次读文件。预览由工具适配器按结果类型生成：元数据（大小、行数、格式），头尾采样（日志偏向尾部），关键片段（报错和命中处），结构摘要（JSON 的 schema、表格的列名和统计），并标明省略了哪些、怎么继续读。
- **压缩要能恢复**：Manus 的原则是丢内容但留指针，网页正文可以丢、URL 要留，文档可以省、路径要留。文件系统容量不限、可以持久、Agent 能直接操作，适合当窗口外的上下文。
- **复述目标**：Manus 的任务平均约 50 次工具调用，它让 Agent 维护一份 `todo.md`，不断把目标和进度重写到上下文末尾，对抗目标漂移。待办清单同时把隐式的进度变成了显式状态：模型不用从历史里推断做到哪了，已完成的条目可以折叠，只留结论。
- **保留错误**：失败的动作和报错留在上下文里，模型才会避开同样的路。
- **避免自我模仿**：上下文里堆了大量格式相同的动作和结果，模型会照着模式重复。Manus 的做法是在序列化模板、措辞和顺序上加一点变化。

预先检索和即时加载的取舍：

| 方式 | 做法 | 代价 | 适合 | 例子 |
| --- | --- | --- | --- | --- |
| **预先检索** | 推理前先检索好，放进上下文 | 可能带进用不上的内容 | 问题集中、要求快的问答 | 每次都带上差旅制度的摘要 |
| **即时加载** | 上下文里只留标识符，模型用工具按需读取 | 更慢，要有好用的工具和指引 | 要多步探索的任务 | 需要时才读某家酒店的退改条款 |
| **混合** | 少量稳定内容预先放入，其余即时加载 | 两边都要维护 | 多数 Agent | Claude Code 预先放入 `CLAUDE.md`，文件靠 glob 和 grep 现查 |

技术雷达把渐进式上下文披露（Progressive context disclosure）列为“采纳”：先给模型必要的上下文，其余由模型的输出或用户输入触发加载，这样可以减少 token 消耗，也有助于对抗上下文腐化。

### 2.3 压缩

**压缩按内容类型区别对待：硬约束和已经发生的动作保留原样，叙事性的对话做摘要，寒暄直接丢；触发看 token 水位，不等窗口满。**

| 机制 | 做法 | 优点 | 缺点 | 例子 |
| --- | --- | --- | --- | --- |
| **滑动窗口** | 只留最近 N 轮原文 | 简单，零额外成本 | 丢早期的关键信息 | 第 3 轮说的预算被挤出窗口 |
| **摘要** | 模型把更早的历史压成结构化摘要 | 保留语义 | 丢细节，多一次模型调用 | “已比较三家酒店，倾向陆家嘴那家” |
| **关键信息外置** | 把实体和约束提取到独立状态，每轮注入 | 最可靠 | 提取有误差 | 订单号、金额、日期 |
| **分话题记忆** | 按话题分段，只加载当前话题的原文，其余各留一句摘要 | 话题切回来接得上 | 话题检测不准会造成碎片或串话 | 机票 → 酒店 → “刚才那班机呢” |
| **清理工具结果** | 把旧的工具返回换成占位符 | 最轻，最安全 | 再用要重新获取 | 十轮前的航班列表 |

生产里是分层组合：关键信息外置保底，摘要做主力，滑动窗口兜底。每轮的上下文是系统提示词、外置的关键信息、历史摘要、最近几轮原文四段。

不同内容的压缩力度：

| 内容 | 处理 | 例子 |
| --- | --- | --- |
| **约束和决策** | 保留原文 | “不坐红眼航班”“就订 9 点那班” |
| **错误详情和边界条件** | 保留原文 | “下单接口返回座位已售罄” |
| **工具调用记录** | 保留结构：工具名、核心参数、成败 | “下单已调用 1 次，结果未知” |
| **工具返回** | 提取关键字段 | 只留航班号、时间、价格 |
| **讨论过程** | 摘要 | 比较三家酒店的来回讨论 |
| **寒暄和确认** | 丢弃 | “好的”“谢谢” |

触发水位，各家的定法：

| 来源 | 触发条件 | 动作 |
| --- | --- | --- |
| **800 问的经验值** | 上下文达到窗口的 70% | 压缩，留 30% 给生成和新信息 |
| **MemGPT** | 超过窗口的 70% 时向模型发“内存压力”警告；写满时驱逐 | 驱逐约一半消息，生成递归摘要 |
| **Claude API 的阈值压缩**（测试版） | 输入达到设定值，默认 150,000 token，最低可设 50,000 | 生成压缩块，替换更早的轮次 |

- **其他触发时机**：轮数超限、话题切换、会话结束。压缩可以异步做，生成带版本的摘要，失败就保留原文重试，不阻塞当前这一轮。
- **留几轮原文没有统一数字**：800 问说 5 到 10 轮，菜鸟教程说 10 到 20 轮，都没有给依据。按 token 预算定，比按轮数定可靠。
- **增量摘要**：新摘要由“旧摘要加新增的几轮”生成，不重新处理全部原文。摘要再被摘要，细节逐层流失，所以层数要设上限。
- **Claude Code 的压缩**：Anthropic 介绍的做法是把消息历史交给模型压缩，保留架构决策、未解决的 bug 和实现细节，丢掉冗余的工具输出，然后带着最近访问的 5 个文件继续。调压缩提示词时先保证不漏，再去掉多余的内容。
- **API 层面的两种机制**：Claude API 的上下文编辑（Context editing，测试版）在服务端清掉最旧的工具结果，默认保留工具调用的参数，客户端仍然持有完整历史；压缩（Compaction，测试版）把更早的轮次换成服务端生成的摘要，可以由应用按需触发，也可以按阈值触发。

摘要是合并成一份，还是分段保留：

| 对比项 | 合并式摘要（Rolling Summary） | 分段式摘要（Segmented Summary） |
| --- | --- | --- |
| **做法** | 旧摘要加新对话，重新生成一份 | 每段独立生成，按时间保留多份 |
| **token 占用** | 固定 | 随时间增长 |
| **时序** | 丢失先后顺序 | 保留 |
| **早期信息** | 多次压缩后逐渐丢细节 | 不衰减 |
| **适合** | 目标单一的任务，如一张客服工单 | 话题多、需要回溯的长对话 |

混合做法是最近两三段分段保留，更早的合并成一份。

### 2.4 压缩后不丢关键信息

**摘要不能当唯一的事实来源：约束和摘要分开存，原始记录全量留底，压缩后按任务不变量校验，不通过就回退。**

| 防线 | 做法 | 例子 |
| --- | --- | --- |
| **约束外置** | 对话里出现否定条件、数字限制时提取到独立的约束字段，不参与压缩，不合并，不降权 | “不坐红眼航班”“预算 ≤ 5000” |
| **分区** | 对话区可以摘要；动作区（工具名、参数、结果摘要、已发生的副作用）保持结构化 | “已下单 1 次”不会在摘要里消失，避免重复下单 |
| **摘要模板** | 固定字段：目标与硬约束、计划与状态、已确认的事实及证据编号、工具结果、未解决的错误、下一步 | 压缩后仍能回答“还差哪一步” |
| **原文留底** | 原始消息实时写入持久存储；摘要里带指针（会话号加轮次） | 用户说“第三轮提到的那班”时回查原文 |
| **压缩后校验** | 结构校验（必填字段齐全）、语义校验（用 NLI 或独立的评审模型查遗漏、矛盾和新增的事实）、行为回放（用压缩后的上下文走下一步，比较工具选择和参数） | 校验失败就回退到上一版摘要，按缺失的字段重新压缩 |

- **原始记录的三个用途**：审计（模型当时看到了什么）、重建摘要（发现摘要丢了约束时重新生成）、找回被摘要丢掉的细节。
- **按依赖压缩，不按时间删**：先把上下文拆成目标、硬约束、决策、证据、工具结果、副作用状态和待办，保留当前计划仍然依赖的部分；已否决的方案只留结论和原因。系统规则、权限和已发生的副作用不交给模型摘要。
- **防止重复调用工具**：压缩丢了调用历史，模型会把同一个工具再调一遍。除了在上下文里保留“已完成动作清单”，运行时还要维护（工具名，参数哈希）的指纹，直接拦截重复调用。
- **换小窗口的模型**：按目标模型的上限和输出预留重新分配预算，先放硬约束、任务状态和证据指针，再决定摘要和召回的范围；切换后做一次约束回检。
- **超长文档**：300 页的合同不一次性汇总，而是按章节切片，并行抽取结构化字段和证据位置，再分层归并；交给模型的只有目录、关键结论和证据指针。
- **分章写长文**：把术语表、事实、论点和待解释的伏笔维护成一份带版本的账本。每章只输入全局约定、本章大纲、相关事实和上一章的衔接摘要，模型输出正文和状态增量，校验后才合并进账本，这样它不能用一段新摘要悄悄改掉全局事实。

### 2.5 提示词缓存

**提示词缓存（Prompt Caching）复用的是相同前缀的计算结果，省的是钱和延迟，不省窗口；所以上下文要前缀稳定、只在末尾追加，改工具定义和做压缩都会打断缓存。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 306" width="900" height="306" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="305" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="600" y="14" width="14" height="14" rx="3" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="620" y="25.5" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">命中缓存</text>
<rect x="700" y="14" width="14" height="14" rx="3" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="720" y="25.5" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">写入或重算</text>
<text x="24" y="75.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">正常追加</text>
<rect x="170" y="50" width="130" height="40" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="235.0" y="74.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">工具定义</text>
<rect x="300" y="50" width="130" height="40" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="365.0" y="74.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">系统提示词</text>
<rect x="430" y="50" width="300" height="40" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="580.0" y="74.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">更早的消息</text>
<rect x="730" y="50" width="140" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="800.0" y="74.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">这一轮新增</text>
<text x="450" y="108.0" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">前缀和上一轮完全相同：读缓存</text>
<text x="800" y="108.0" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">末尾追加：写缓存</text>
<text x="24" y="165.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">中途改工具定义</text>
<rect x="170" y="140" width="130" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="235.0" y="164.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">工具定义（已改）</text>
<rect x="300" y="140" width="130" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="365.0" y="164.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">系统提示词</text>
<rect x="430" y="140" width="300" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="580.0" y="164.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">更早的消息</text>
<rect x="730" y="140" width="140" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="800.0" y="164.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">这一轮新增</text>
<text x="520" y="198.0" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">从改动的位置往后全部未命中，重新写入</text>
<text x="24" y="255.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">压缩之后</text>
<rect x="170" y="230" width="130" height="40" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="235.0" y="254.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">工具定义</text>
<rect x="300" y="230" width="130" height="40" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="365.0" y="254.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">系统提示词</text>
<rect x="430" y="230" width="100" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="480.0" y="254.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">摘要</text>
<rect x="530" y="230" width="150" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="605.0" y="254.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">最近几轮原文</text>
<rect x="680" y="230" width="140" height="40" rx="4" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="750.0" y="254.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">这一轮新增</text>
<path d="M430,221 L430,279" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="5 4"/>
<text x="438" y="224.0" font-size="11" fill="#dc2626" text-anchor="start" font-weight="normal">缓存断点</text>
<text x="300" y="288.0" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">断点之前仍然命中</text>
<text x="625" y="288.0" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">摘要替换了历史：断点之后全部重写</text>
</svg>


| 项目 | Claude API | OpenAI API |
| --- | --- | --- |
| **开启** | 用 `cache_control` 标断点，最多 4 个；也可以在请求顶层加一个字段自动缓存 | 默认开启 |
| **匹配** | 前缀按 `tools`、`system`、`messages` 的顺序构成 | 整个前缀完全一致才命中 |
| **有效期** | 默认 5 分钟，每次命中刷新；可选 1 小时 | GPT-5.6 及以后默认 30 分钟，可选 12 小时 |
| **价格** | 写入是基础输入价的 1.25 倍（5 分钟）或 2 倍（1 小时）；读取 0.1 倍，部分新模型更低 | GPT-5.6 及以后：写入 1.25 倍（30 分钟）或 2.5 倍（12 小时）；读取 0.1 倍，部分模型 0.05 倍 |
| **最小长度** | 512 到 4096 token，因模型而异；太短不报错，只是不缓存 | GPT-5.6 及以后为 1024 token |

表里的数值取自 2026 年 12 月的官方文档，会随模型和版本变。

- **为什么 Agent 特别依赖缓存**：Agent 每一步都要带上全部前文，输入远多于输出。Manus 的平均输入输出比约为 100:1；它写那篇文章时，Claude Sonnet 的缓存输入是每百万 token 0.30 美元，未缓存是 3 美元。作者的说法是，只能选一个指标的话，就选缓存命中率。
- **前缀稳定**：系统提示词开头不放精确到秒的时间戳、用户画像这类会变的内容；静态内容在前，动态内容在后。
- **只追加，序列化要确定**：不改写已有的动作和结果，JSON 的键顺序固定。
- **不要中途增删工具**：工具定义在前缀的最前面，改了以后系统提示词和消息的缓存全部失效，历史里引用了已删除的工具还会让模型困惑。Manus 的做法是工具定义不动，用状态机在解码时屏蔽当前不该选的动作。
- **压缩和缓存有冲突**：摘要替换了历史，摘要之后的内容都要重新写缓存。清理工具结果同样使缓存前缀失效，所以 Claude 的文档建议一次清得足够多才划算。把系统提示词和工具定义冻结在断点之前，摘要放在固定的边界之后，并用确定性的模板生成摘要，损失就限制在后半段。
- **命中了也占窗口**：缓存不减少上下文的长度，上下文腐化的问题照旧。

### 2.6 Code Agent 的上下文

**代码的上下文是跨文件的依赖图，不是线性的对话；Code Agent 靠结构化索引按依赖取上下文，每次改动后刷新，代码库记忆必须和提交版本绑定。**

| 对比项 | 对话 Agent | Code Agent | 例子 |
| --- | --- | --- | --- |
| **上下文结构** | 线性：最近几轮对话 | 网状：当前文件、依赖文件、类型定义、测试、配置 | 改一个函数，要看它的调用方和对应的测试 |
| **精度** | 大意对了就能用 | 缺一个类型定义，模型就可能编出不存在的接口 | 少看一个接口文件，生成的调用编译不过 |
| **变化** | 随对话增长 | 每写一次文件、跑一次命令，项目状态都变 | 改完签名后，旧的调用关系已经过期 |
| **切换的单位** | 话题 | 任务：换文件不等于换意图 | 改文件 A、改文件 B、跑测试，是同一个任务的三步 |

- **结构化索引**：不把整个文件塞进上下文，用 AST 和语言服务器建立函数签名、类型定义、调用关系的索引。先给一张轻量的仓库地图，再沿定义、引用、类型和测试关系逐步展开。
- **分层加载**：正在编辑的文件全量加载，直接依赖只加载签名，间接依赖只加载类型定义。
- **改动后刷新**：每次修改文件或执行命令后，让受影响的旧索引失效，重新搜索和测试；依赖边界确认不了时，停止扩大修改范围。
- **代码库记忆（Codebase Memory）**：初始化时绑定仓库、提交、分支和忽略规则，保存的是带路径、符号、提交号和内容哈希的证据，不是模型读一遍后写下的总结。增量更新由 Git diff 触发，但函数签名变了，调用关系、相关测试和上层摘要都要失效。查询必须带上目标提交，防止把别的分支的记忆混进当前工作区；确认不了的仓库级结论标记为过期，不再返回。

## 3 记忆架构

**记忆是多层系统：窗口内保最近的原文，窗口外按时间跨度、内容类型和变化快慢分层存放；用什么存储取决于怎么查。**

### 3.1 记忆的分类

**常见的几套分类切的是不同维度：按时间跨度分窗口内、任务级、会话级和跨会话，按内容分语义、情景和程序，按变化快慢分静态和动态；同一条记忆在每个维度上各占一格。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 410" width="900" height="410" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="409" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="30" y="30" width="840" height="130" rx="10" fill="none" stroke="#3b82f6" stroke-width="1.3" stroke-dasharray="6 4"/>
<text x="46" y="52.0" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">窗口内：每轮注入</text>
<rect x="50" y="66" width="230" height="76" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="165.0" y="100.1" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">最近几轮原文</text>
<text x="165.0" y="117.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">保留细节，随对话滚动</text>
<rect x="335" y="66" width="230" height="76" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="450.0" y="100.1" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">会话摘要</text>
<text x="450.0" y="117.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">更早历史的结构化压缩</text>
<rect x="620" y="66" width="230" height="76" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="735.0" y="100.1" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">任务状态</text>
<text x="735.0" y="117.9" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">约束、计划、进度，不参与压缩</text>
<path d="M280,104 L335,104" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<text x="307" y="96.0" font-size="11.5" fill="#d97706" text-anchor="middle" font-weight="normal">压缩</text>
<rect x="30" y="250" width="840" height="130" rx="10" fill="none" stroke="#6b7280" stroke-width="1.3" stroke-dasharray="6 4"/>
<text x="46" y="272.0" font-size="12.5" fill="#1f2937" text-anchor="start" font-weight="bold">窗口外：持久保存，按需取回</text>
<rect x="50" y="286" width="330" height="76" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="215.0" y="320.1" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">会话原始记录</text>
<text x="215.0" y="337.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">每条消息和工具调用，全量留底</text>
<rect x="520" y="286" width="330" height="76" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="685.0" y="320.1" font-size="13.5" fill="#065f46" text-anchor="middle" font-weight="bold">长期记忆</text>
<text x="685.0" y="337.9" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">语义（事实）、情景（经历）、程序（规则）</text>
<path d="M232,160 L232,286" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="240" y="196.0" font-size="11.5" fill="#4b5563" text-anchor="start" font-weight="normal">每条消息实时写入</text>
<path d="M350,286 L350,160" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="358" y="228.0" font-size="11.5" fill="#4b5563" text-anchor="start" font-weight="normal">按指针回查原文</text>
<path d="M600,286 L600,160" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="608" y="196.0" font-size="11.5" fill="#065f46" text-anchor="start" font-weight="normal">检索：按相关性选入</text>
<path d="M780,160 L780,286" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="772" y="228.0" font-size="11.5" fill="#065f46" text-anchor="end" font-weight="normal">运行中写入（热路径）</text>
<path d="M380,324 L520,324" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="450" y="316.0" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">后台抽取、整合</text>
</svg>


各层在不同资料里的叫法：

| 层 | 800 问 | 论文和框架 | 例子 |
| --- | --- | --- | --- |
| **窗口内原文** | 感知记忆、Buffer Memory、三层设计里的“工作记忆” | MemGPT 的 FIFO 队列 | 最近 3 轮关于酒店的对话 |
| **任务状态** | Work Memory、“工作记忆”的另一种用法 | CoALA 的 working memory；MemGPT 的 working context；LangChain 的 scratchpad | 预算 ≤ 5000；机票已选 |
| **会话摘要** | Summary Memory、三层设计里的“短期记忆” | MemGPT 队列头部的递归摘要 | “已比较三家酒店” |
| **长期记忆** | 长期记忆 | LangGraph 的 store；MemGPT 的 archival storage | 偏好靠窗；对花生过敏 |
| **会话原始记录** | 持久化存储里的原始对话 | MemGPT 的 recall storage | 三个月前那次预订的完整对话 |

- **“短期”说的是作用范围**：短期记忆指在当前会话内有效，不等于只放在内存里。LangGraph 的短期记忆是线程内的状态，靠检查点持久化，进程重启后还能恢复。
- **“工作记忆”有两种用法**：800 问里它有时指窗口内最近几轮原文，有时指任务级的结构化状态。CoALA 的定义是后者，并且明确说它不等同于模型的上下文，而是跨多次模型调用存在的数据结构。

按内容分，是 CoALA 的分法，LangGraph 的文档沿用：

| 类型 | 存什么 | 常见实现 | 例子 |
| --- | --- | --- | --- |
| **语义记忆（Semantic）** | 关于用户和世界的事实 | 一份持续更新的用户档案，或一组可检索的文档 | 对花生过敏；常住上海 |
| **情景记忆（Episodic）** | 过去的经历和执行轨迹 | 历史任务记录；常作为少样本示例放进提示词 | 上次去上海订的航班和酒店 |
| **程序记忆（Procedural）** | 做事的规则和方法 | 系统提示词、规则文件、Skill、代码；Agent 也可以修改自己的提示词 | “订票前先核对证件有效期” |

- **工具态记忆不等于程序记忆**：800 问把工具调用历史、执行状态、工具的成功率和失败记录合称“工具态记忆”，并说它就是程序记忆。按 CoALA 的定义，程序记忆是模型权重里的隐式知识和 Agent 代码里的显式程序。工具调用历史和执行状态属于任务状态；哪些参数组合失败过、哪个工具更稳，属于经验，归情景记忆。
- **“系统做了什么”也要记**：对话记忆是用户说了什么，工具侧的记录是系统做了什么。只记前者的 Agent 会重复调用、丢参数，也不会从失败里学到东西。

按变化快慢分：

| 对比项 | 静态长期记忆 | 动态长期记忆 |
| --- | --- | --- |
| **内容** | 身份信息、硬性约束、系统规则 | 偏好、行为模式、历史决策 |
| **查询** | 按键精确查 | 语义检索 |
| **写入** | 要用户明确确认 | 可以从行为中归纳，带置信度 |
| **注入** | 每轮强制注入 | 按当前问题的相关度选择 |
| **衰减** | 不衰减 | 随时间衰减，可被新值覆盖 |
| **例子** | 对花生过敏 | 最近几次都订靠过道的座位 |

两类混在一起存，高频更新的偏好会冲掉稳定的事实，衰减策略也没法分别控制。

### 3.2 存储选型

**按查询模式选存储：语义相似用向量库，按键精确查用 KV，条件过滤和事务用关系库，多跳关联用图库；实际系统是几种混用。**

| 查询模式 | 存储 | 例子 |
| --- | --- | --- |
| **语义相似** | 向量数据库 | “用户以前说过哪些关于酒店的偏好” |
| **按键精确查** | KV 存储 | 用户 ID → 最近 5 次预订 |
| **条件过滤、事务、关联** | 关系数据库 | 最近 30 天内确认过的偏好；偏好的变更历史 |
| **多跳关系** | 图数据库 | 和“上海分公司”有关的同事、项目和常住酒店 |
| **关键词** | 倒排索引 | 订单号、航班号 |

- **向量库的局限**：不擅长精确匹配，不支持事务，更新成本高。查手机号用 KV 直接查。长期记忆不一定需要向量库，结构化的数据用关系库或 KV 更直接。
- **规模大了按访问频率分层**：热数据（最近几天、高频）放 Redis 一类的内存存储，按用户 ID 分片；温数据放向量库加倒排索引，做语义和关键词的混合召回；冷数据归档到对象存储。写入走异步队列，检索分两步，先用近似最近邻粗召回，再用交叉编码器精排。
- **容量估算**：一条记忆的向量常常比原文还大。768 维的 float32 向量约 3 KB，1536 维约 6 KB，而两三百字的原文只有 1 KB 左右。
- **写入要幂等**：每条记忆保存用户标识、源消息和更新时间，幂等键用“源消息 ID 加抽取批次 ID”，不用结果文本的哈希；多个会话并发写同一个用户时，用乐观锁或事务。

### 3.3 代表方案

**现有方案的分歧在“谁决定记什么、旧信息怎么处理”：MemGPT 让模型自己调函数管理记忆，Mem0 和 Zep 用独立的管线抽取事实，Claude Code 和 OpenClaw 用人和模型都能读写的 Markdown 文件。**

| 方案 | 核心思路 | 谁决定写入 | 旧信息怎么处理 |
| --- | --- | --- | --- |
| **MemGPT**（现 Letta） | 仿操作系统的虚拟内存：主上下文是“内存”，含系统指令、可读写的 working context 和消息队列；外部上下文是“磁盘”，含 recall storage（全部消息）和 archival storage（任意文本） | 模型通过函数调用自己读写 | 队列写满时驱逐，生成递归摘要 |
| **Generative Agents** | 把全部经历记成自然语言的记忆流，检索时按新鲜度、重要性、相关性打分，定期反思 | 全部记录 | 不删，靠打分沉下去 |
| **Mem0** | 独立的管线从对话里抽取事实，按用户隔离 | 抽取模型 | 2025 年的论文：模型在新增、更新、删除、不变四种操作里选；现在的文档：只追加，不覆盖也不删除 |
| **Zep**（Graphiti） | 带时间的知识图谱，每条事实有生效时间和失效时间 | 抽取管线 | 矛盾时把旧事实标为失效，不删除 |
| **LangGraph** | 短期记忆是线程内的状态；长期记忆放在 store 里，按命名空间组织 | 开发者定 | 开发者定 |
| **Claude Code** | `CLAUDE.md` 由人写；自动记忆由 Claude 写成 Markdown 文件，`MEMORY.md` 是索引 | 人和模型 | 模型直接改文件 |
| **OpenClaw** | Markdown 文件：`USER.md`、`MEMORY.md`、按天的笔记 | 模型写笔记，后台任务筛选后晋升 | 后台整合时合并或取代 |
| **Claude API 的记忆工具** | 模型发出文件操作请求，由应用执行，数据完全存在应用一侧 | 模型 | 模型直接改文件 |

- **启动时加载多少**：Claude Code 每次会话开始只加载 `MEMORY.md` 的前 200 行或 25KB，先到为准，主题文件由 Claude 按需读取；项目根目录的 `CLAUDE.md` 在压缩之后会从磁盘重新读入。OpenClaw 在会话开始加载 `USER.md` 和 `MEMORY.md`，按天的笔记不是每轮注入，靠检索取。
- **Claude Code 的五种信息来源**：800 问归成会话上下文、`CLAUDE.md`、自动记忆、Skills、环境状态五层。它的类比是，窗口像内存，快但易失；文件像磁盘，可靠但要加载；环境像外设，实时但要主动查询。
- **记忆和 RAG**：RAG 解决的是把外部知识取回来；长期记忆还要管保存、更新、过期和跨任务使用。RAG 可以作为访问长期记忆的一种方式。
- **另一个可比的方案**：技术雷达在“评估”里收了 Hindsight，由模型抽取事实、实体和时间戳存进 Postgres，召回结合语义、关键词、图和时间四路，再用 reflect 操作把记忆整合成会演化的“观察”。雷达建议把它和 Mem0 对比，量一量召回和整合带来的收益值不值额外的模型调用。
- **简单可调试优先**：800 问的判断是，生产系统更愿意用文件加分层这类简单、可调试、人能直接改的方案。技术雷达“试验”里的“Agent 维护的知识库”是同一个思路：知识放在相互链接的纯文本文件里，由 Coding Agent 维护，Git 做版本控制；雷达提醒生成的知识会和现实漂移，需要人定期校准。

## 4 记忆的写入、检索与维护

**记忆是要维护的知识库，不是只追加的日志：写入有准入，检索宁少勿多，冲突保留版本，后台定期整合和淘汰。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 334" width="900" height="334" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="333" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="40" width="152" height="84" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="96.0" y="78.5" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">会话事件</text>
<text x="96.0" y="96.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">对话、工具结果</text>
<path d="M172,82 L197,82" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="197" y="40" width="152" height="84" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="273.0" y="78.5" font-size="14" fill="#065f46" text-anchor="middle" font-weight="bold">写入</text>
<text x="273.0" y="96.0" font-size="11" fill="#065f46" text-anchor="middle" font-weight="normal">提取候选 → 准入 → 去重</text>
<path d="M349,82 L374,82" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="374" y="40" width="152" height="84" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="78.5" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">记忆库</text>
<text x="450.0" y="96.0" font-size="11" fill="#1e3a8a" text-anchor="middle" font-weight="normal">带来源、置信度、有效期</text>
<path d="M526,82 L551,82" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="551" y="40" width="152" height="84" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="627.0" y="78.5" font-size="14" fill="#065f46" text-anchor="middle" font-weight="bold">检索</text>
<text x="627.0" y="96.0" font-size="11" fill="#065f46" text-anchor="middle" font-weight="normal">要不要查 → 过滤 → 排序</text>
<path d="M703,82 L728,82" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="728" y="40" width="152" height="84" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="804.0" y="78.5" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">注入上下文</text>
<text x="804.0" y="96.0" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">先猜再问，高风险必确认</text>
<rect x="197" y="180" width="160" height="64" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="277.0" y="208.2" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">冲突与更新</text>
<text x="277.0" y="225.5" font-size="11" fill="#78350f" text-anchor="middle" font-weight="normal">新版本生效，旧版本标失效</text>
<rect x="370" y="180" width="160" height="64" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="450.0" y="208.2" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">整合</text>
<text x="450.0" y="225.5" font-size="11" fill="#78350f" text-anchor="middle" font-weight="normal">反思、离线整合</text>
<rect x="543" y="180" width="160" height="64" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="623.0" y="208.2" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">遗忘</text>
<text x="623.0" y="225.5" font-size="11" fill="#78350f" text-anchor="middle" font-weight="normal">低分归档，硬事实不淘汰</text>
<path d="M450,124 L450,180" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<path d="M450,160 L277,160 L277,180" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<path d="M450,160 L623,160 L623,180" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<text x="458" y="146.0" font-size="11" fill="#78350f" text-anchor="start" font-weight="normal">后台维护，结果写回记忆库</text>
<rect x="20" y="270" width="860" height="44" rx="10" fill="none" stroke="#6b7280" stroke-width="1.3" stroke-dasharray="6 4"/>
<text x="450" y="296.5" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">贯穿全程：每条记忆带来源和置信度；评测看检索指标和任务成功率；共享记忆有负责人和权限</text>
</svg>


### 4.1 写入

**写入是一条独立的管线：模型只负责提出候选和证据，规则负责准入、去重和冲突检测；大部分对话不该产生长期记忆。**

| 去向 | 条件 | 例子 |
| --- | --- | --- |
| **进长期记忆** | 用户明确声明的偏好和事实 | “我对花生过敏”“出差预算一般 5000 以内” |
| **进长期记忆** | 反复出现的模式 | 连续三次都选靠窗 |
| **进长期记忆** | 身份信息、明确的纠正、已确认的结论 | 常住城市；“不是浦东机场，是虹桥” |
| **只留在会话里** | 一次性的任务内容、中间推理、临时的环境信息 | 这次订哪天；“我现在信号不好” |
| **不写** | 没确认的猜测、验证码、敏感数据、容易重新获取的信息 | Agent 推测用户想升舱 |

- **管线**：会话事件 → 提取候选 → 分类 → 判断价值和风险 → 去重与冲突检测 → 必要时请用户确认 → 结构化写入。模型输出受 JSON Schema 约束的候选，含类型、内容、证据片段、置信度和作用域，再由系统规则做硬过滤。
- **分槽存**：会话摘要、明确的偏好、只对当前任务有效的临时约束、带证据的事实、冲突记录，分开存放。混在一段自由文本里，一次性的要求会被误写成长期偏好，模型自己的归纳会被当成用户说的。
- **去重看语义**：“喜欢靠窗”和“爱坐窗边”是同一条，合并后置信度加一，并保留最早和最近出现的时间。说了三次的偏好应该更可信，而不是占三倍空间。
- **偏好的提取**：只提取用户明确表达，或在多次交互中稳定出现的沟通和交付偏好，每条带证据、置信度、作用域和有效期。证据不足就返回空，不为了完整而补全，也不做人格推断；单次的隐含行为只算低置信度的候选。
- **写入时机**：LangGraph 的文档分两种。热路径写入在运行中由 Agent 调工具完成，实时，但思考“记什么”会拖慢响应；后台写入由异步任务完成，不影响延迟，但要决定多久写一次。常见的安排是写入时去重，会话结束后用小模型异步提取，同一主题的条目过多时在后台合并。
- **向量化的粒度**：每条偏好单独向量化，不把整个画像做成一条向量。

### 4.2 检索

**先判断要不要查，再分阶段过滤，最后按相关性、重要性、新鲜度排序；注入一条无关的记忆，比漏掉一条有用的记忆危害更大。**

要不要查：

| 方法 | 做法 | 适合 | 例子 |
| --- | --- | --- | --- |
| **规则** | 检测“上次”“之前”“老样子”“我的”这类词 | 显式提到历史，零延迟 | “按老样子订” |
| **意图分类** | 用小分类器判断这句话需不需要历史 | 隐式引用 | “帮我订去上海的票”，隐含常用的航司 |
| **相关性预判** | 当前问题和最近几轮的相似度低于阈值时，才去查长期记忆 | 平衡精度和成本 | 突然问起三个月前那次行程 |

查回来以后的过滤：

| 阶段 | 做什么 | 例子 |
| --- | --- | --- |
| **意图匹配** | 记忆写入时带意图标签，只取和当前意图同类的 | 现在问上海的天气，不取上海的餐厅偏好 |
| **时效** | 检查有没有过期 | 上周的航班动态已经没用，“对花生过敏”长期有效 |
| **精排** | 用小模型或交叉编码器判断“这条对回答当前问题有没有帮助” | 只留和订票有关的两三条 |

- **打分**：Generative Agents 的原始做法是三项相加。新鲜度按距上次被取用的时间指数衰减，每个游戏小时乘 0.995；重要性在写入时由模型打 1 到 10 分；相关性是记忆和查询的向量余弦相似度。三项各自归一化到 0 到 1，再等权相加。工程里常见的变体是按业务调权重（客服看重重要性，新闻看重新鲜度），或者把三项连乘，这些都不是论文的原式。
- **按类型定衰减**：事实类（过敏、证件信息）几乎不衰减，进白名单；偏好类中等衰减，可以被新偏好覆盖；“上次聊到过旅行”这类上下文性的记忆衰减最快。
- **宁少勿多**：缺一条记忆，模型会追问；多一条无关的记忆，推理方向会被带偏。
- **旧方案能不能直接用**：召回了以前的做法，先比较目标、约束、环境和时间是否还一致。一致且用户没提变化才复用，否则只当参考，重新规划。
- **隔了几周回来**：用新会话的第一句话检索最相关的历史片段，作为背景注入；用户提到更早的内容时再按需补。不把全部历史加载回来。
- **检索有代价**：放在生成之前的检索会推迟首个 token 的时间。

### 4.3 用记忆补全模糊需求

**用户说“按老样子订”，先猜再问：用历史把不确定性降下来，剩下的做成选择题让用户确认；猜错代价高的操作一律确认。**

| 情况 | 做法 | 例子 |
| --- | --- | --- |
| **历史画像置信度高，操作风险低** | 直接按推断做 | 搜索结果默认按靠窗、早班排序 |
| **有画像但置信度低**（很久没订、场景陌生） | 展示推断，请用户确认 | “还是订上次那家陆家嘴的酒店吗？” |
| **没有画像，操作风险低** | 给默认推荐，留修改入口 | 先按价格排序列出来 |
| **操作风险高**（支付、删除、不可撤销） | 展示将要使用的参数，确认后执行 | 支付前列出航班、日期、乘机人和金额 |
| **缺执行必需的参数，外部也补不齐** | 追问 | 出行日期 |

- **判断的两个标准**：信息缺口影不影响正确执行；缺口能不能靠工具、画像或外部系统补上。追问是为了降低不确定性，不是为了收集全部信息。
- **选择题，不是填空题**：从历史里找出最近的、最频繁的或被标记过喜欢的一到三个候选，让用户选。每次只问一个问题，并且带选项。
- **置信度不能只听模型自报**：要结合意图分类的概率、必填参数是否齐全、检索到的证据是否一致、工具校验的结果和历史成功率。关键字段缺失、候选接近、证据冲突，都要二次确认。
- **意图跳跃**：用户的表达是碎片化的，最新一句可能是对三轮前话题的回溯。判断时结合当前这句话、最近几轮的主题和长期画像；两句话表达相似不等于意图相同，还要比对目标、约束和实体。确认是换了话题，就清掉当前话题的任务状态，保留用户画像。

### 4.4 冲突与更新

**新旧记忆矛盾时不覆盖，追加新版本并把旧版本标为失效；不同来源冲突时，安全合规约束高于实时系统状态，实时状态高于用户当前说的，当前说的高于历史记忆。**

新信息进来的三种情况：

| 情况 | 例子 | 处理 |
| --- | --- | --- |
| **补充** | 已有“偏好靠窗”，新增“对花生过敏” | 追加新条目 |
| **矛盾** | 已有“常住北京”，新说“搬到上海了” | 新记录设为当前有效，旧记录标记失效但保留 |
| **重复** | 第三次提到“不坐红眼航班” | 合并，置信度加一 |

不同来源的冲突：

| 冲突 | 例子 | 以谁为准 |
| --- | --- | --- |
| **当前声明和历史行为** | 这次说“预算不限”，以往都选最便宜的 | 当前声明；可以顺带提一句以往的选择 |
| **用户意愿和系统约束** | 要订票，但账户被风控冻结 | 系统约束，必须拦下 |
| **记忆和实时状态** | 记忆里是金卡会员，实时查询已降为银卡 | 实时状态 |

- **版本化**：旧记录标记为被取代，保留生效时间、失效时间、证据所在的轮次和取代它的记录。推理时只注入生效的版本，审计和纠错时能回看历史。Zep 的事实带四个时间字段：`valid_at` 和 `invalid_at` 是事实本身开始成立和不再成立的时间，`created_at` 和 `expired_at` 是系统创建这条记录和把它标为失效的时间。
- **作用域不同不算冲突**：“这次订商务舱”是任务级的，“平时订经济舱”是全局的，分别保存。
- **高风险信息主动澄清**：过敏信息前后不一致时，标记为待确认并追问用户，不静默地取最新值。
- **来源分级**：用户明确陈述高于系统推断，推断高于第三方导入。同一来源内可以自动合并，跨来源的冲突交给模型或人仲裁。
- **级联更新**：用户纠正一条记忆时，从它推导出来的下游记忆也要一起更新。
- **修改和删除**：用户明确纠正就修改并保留版本；用户要求删除、信息过期或触及隐私边界就删除，并留下审计记录。

### 4.5 整合与遗忘

**摘要只做压缩，反思从多条记忆里归纳出新的认识，离线整合在后台重组整个记忆库；淘汰按综合分数进行并且先归档，硬事实进白名单。**

| 对比项 | 摘要（Summarization） | 反思（Reflection） | 离线整合（Dreaming） |
| --- | --- | --- | --- |
| **做什么** | 压缩，信息量减少 | 归纳和抽象，产出原始记忆里没有的结论 | 去重、消解矛盾、淘汰过期条目、发现跨会话的关联 |
| **触发** | token 水位或会话结束 | 最近记忆的重要性总分超过阈值 | 定时或按需的后台任务 |
| **产出** | 更短的文本 | 高层推断，写回记忆库 | 整理过的记忆库 |
| **例子** | “用户订过三次去上海的机票” | “用户每月固定去上海出差，偏好早班机” | 把分散在三次会话里的“住浦东”“订陆家嘴的酒店”合并成一条工作地点 |

- **Generative Agents 的反思**：最近记忆的重要性分数之和超过 150 时触发。取最近 100 条记忆，让模型提出 3 个最值得追问的高层问题，检索相关记忆后提炼结论并标注依据，写回记忆流。
- **两个产品里的 Dreaming**：OpenClaw 的 Dreaming 是定时的后台任务，默认每天凌晨 3 点跑一轮，分浅睡（light）、REM、深睡（deep）三个阶段；只有深睡阶段会把通过分数、召回次数、查询多样性三道门槛的候选写进 `MEMORY.md`，另写一份 `DREAMS.md` 供人审阅。Claude Managed Agents 的 Dreams（研究预览）是一个异步作业，输入一个记忆库和 1 到 100 个过往会话，产出一个新的记忆库；输入的记忆库不会被修改，结果不满意可以丢弃。
- **Claude Code 的文档里没有这一层**：它只说 Claude 在会话过程中读写记忆文件，没有后台整理的说法。
- **离线计算的研究**：Lin 等的 Sleep-time Compute 是同一类思路，让模型在收到查询之前先对上下文离线“思考”。论文在两个改造过的推理数据集上报告，达到同等准确率所需的测试时计算约为原来的五分之一。
- **记忆越积越多时**：依次用四道手段，写入准入、写入时去重、定期淘汰、抽象合并。
- **淘汰**：定期按“重要性 × 访问频率 × 时间衰减”这类综合分数扫描，分数最低的先归档到冷存储，不做物理删除，误判了还能恢复。过敏、身份这类硬事实进白名单，不参与淘汰。
- **抽象合并**：十条“又订了某航司”的记录，反思成一条“常用某航司，看重准点”，细节归档。

### 4.6 质量与评测

**记忆出错比模型幻觉更难发现：回答有据可查，但依据本身是错的；所以每条记忆带来源和置信度，评测既看检索指标，也看任务成功率。**

| 对比项 | 模型幻觉 | 记忆幻觉 |
| --- | --- | --- |
| **来源** | 模型参数里的统计偏差 | 记忆库里错的、过期的或关联错了的记录 |
| **表现** | 无中生有 | 有据，但据错 |
| **例子** | 编出一个不存在的航班号 | 取到了另一位用户的“爱吃辣”，据此订了餐 |

- **缓解记忆幻觉**：记忆带来源标签和置信度，低置信度的降权或标注“不确定”；关键记忆使用前和外部数据源核对；基于记忆做高风险操作之前，先向用户确认。
- **偏差的三个来源**：采样偏差（用户只在不满时反馈，记下的全是负面信息）、确认偏差（用已有记忆过滤新信息）、事实过期。对应的发现手段是写入时的矛盾检测、长期未验证的记忆逐步降低置信度、定期让模型审计关键记忆是否仍然成立。
- **排查顺序**：先看源消息和记忆记录，再看召回的候选列表，再看最终发给模型的请求，最后看模型怎么用了这些证据。

评测指标：

| 阶段 | 指标 | 看什么 |
| --- | --- | --- |
| **离线** | 检索的精确率和召回率 | 该取的取到没有，取到的对不对 |
| **离线** | 排序质量（MRR、NDCG） | 最相关的是不是排在前面 |
| **离线** | 记忆利用率、生成一致性 | 取到的记忆有没有真的影响输出，回答和记忆是否一致 |
| **离线** | 错误记忆使用率 | 基于过期或错误记忆作答的比例 |
| **在线** | 有记忆和无记忆的任务成功率对照 | 记忆到底有没有用 |
| **在线** | 因记忆出错引发的负反馈率 | 记忆带来的伤害 |

- **离线好不等于在线好**：召回率很高，模型却可能取到了正确的记忆而不用，这只有任务成功率和负反馈率能暴露。
- **公开基准**：LoCoMo 的对话平均约 300 轮、9000 token，最多跨 35 个会话，任务是问答、事件摘要和多模态对话生成。LongMemEval 有 500 道题，考信息抽取、跨会话推理、时间推理、知识更新和拒答五项能力；论文报告，商用聊天助手和长上下文模型在持续交互中的记忆准确率下降约 30%。
- **厂商的数字要看口径**：Mem0 的论文称在 LoCoMo 上比 OpenAI 的记忆功能相对提升 26%（模型评委指标），p95 延迟比全量上下文的做法低 91%；Zep 的论文称在 LongMemEval 上准确率最多提升 18.5%，延迟降低 90%。两者都是各自选定的基准和对照。托管平台的成绩还包含开源版本没有的优化，不能直接套到自建系统上。

### 4.7 共享记忆的治理

**团队共享的记忆是有负责人、有证据、有生命周期的知识资产：模型的总结只能当候选，谁能看和谁能改分开管。**

| 类型 | 例子 | 写入门槛 |
| --- | --- | --- |
| **事实** | 差旅系统的接口、报销规则、当前配置 | 绑定权威来源和版本 |
| **决策** | 为什么统一走某家协议酒店，否决过哪些方案 | 记录决策人、时间、约束和备选项 |
| **经验** | 改签失败时的处理路径 | 要有可复现的证据和适用条件 |
| **失败教训** | 重复下单的事故、错误的假设 | 保留失败原因和不得复用的边界 |

- **写入管线**：候选提取 → 去重和冲突检测 → 脱敏与权限检查 → 负责人审核 → 结构化发布。每条带来源引用、负责人、作用域、置信度、有效期和审核状态。
- **权限**：条目继承源系统的访问控制，检索前先做权限过滤；“所有人可见”不等于“所有人可改”。凭证、个人信息和客户数据默认不进共享记忆。
- **人员变动**：负责人离岗时转移责任并重新审核，不删除仍然有效的知识，也不把个人的私有对话自动变成团队资产。
- **治理指标**：看复用成功率、过期命中率、冲突率、无负责人的条目和由错误记忆导致的失败，不看条目数量。长期没人命中、无法验证或责任不清的，先停止召回，再归档。
- **隔离**：私聊按用户和会话隔离，群聊按群维护共享上下文并区分发言者，不把私聊的记忆带进群聊。多 Agent 之间只共享结论和事实，推理过程和工具的原始返回留在各自的私有区。
- **记忆文件的安全**：Claude 记忆工具的文档列了四项，过滤敏感信息、限制文件大小、定期清理长期未访问的文件、校验路径防止越出记忆目录。写进记忆的内容下次会被当作上下文读回来，所以来源不可信的内容不应进入记忆；OpenClaw 在整合之前就丢弃来源不可信的候选。

## 5 状态持久化与恢复

**长任务的进度要落在进程之外：检查点保存状态快照，事件日志记录发生过什么，副作用记录用来对账；恢复不是重放聊天记录，而是从最近的可验证边界继续，并且先核对结果不明的外部动作。**

### 5.1 检查点

**检查点（Checkpoint）是执行状态的快照，要能回答四个问题：恢复哪次执行，从哪里继续，依赖哪个版本，哪些副作用已经发生。**

| 持久化的数据 | 作用 | 内容 | 例子 |
| --- | --- | --- | --- |
| **事件日志** | 记录已经发生的事实 | 状态转换、模型响应、工具执行状态 | “第 12 步：调用下单接口” |
| **检查点** | 加速恢复 | 当前步骤、上下文的引用、预算、各种版本号 | 阶段：待支付；已选的航班和酒店 |
| **副作用记录** | 去重和对账 | 执行编号、下游请求号、结果摘要 | 下单请求的幂等键和订单号 |

检查点存在哪：

| 存储 | 适合 | 特点 |
| --- | --- | --- |
| **PostgreSQL** | 生产环境 | 有事务，持久可靠；延迟略高 |
| **SQLite** | 本地开发、单用户 | 零配置；不支持并发写 |
| **Redis** | 热点会话的缓存 | 延迟极低；持久性弱，不当事实来源 |
| **进程内存** | 测试 | 重启即丢 |

- **LangGraph 的概念**：线程（thread）用 `thread_id` 区分会话，检查点保存器（checkpointer）把线程的图状态存成检查点，在每个超步（super-step）的边界创建。它同时支撑对话延续、人工介入、时间旅行和容错。
- **持久性分三档**：LangGraph 的 `exit` 只在图执行结束时保存，性能最好，但进程崩溃后中间状态无法恢复；`async` 在执行下一步的同时异步保存，崩溃时有小概率丢检查点；`sync` 在下一步开始前同步保存，最可靠，有性能开销。
- **在一致性边界保存**：不是机械地每轮存一次。模型已经产出工具调用、工具即将分发、工具结果提交、进入人工等待，都是该存的边界。存得太粗恢复代价大，太细存储开销大。
- **绑定版本**：检查点除了业务状态，还要记下模型、提示词、工具 schema 和关键配置的版本。恢复时优先固定到原版本；原版本不可用就先做显式迁移，重新校验待执行的工具参数。旧模型生成到一半的工具调用，不能直接交给新的 schema 执行。
- **三类状态分开存**：会话层（目标、约束、计划、关键证据）、工作区层（基线提交、已应用的补丁、依赖锁）、执行层（步骤状态、幂等键、副作用记录）。容器的本地盘只当可以丢弃的缓存。
- **加载要快**：按（线程号，检查点号）建复合索引，用连接池，历史检查点定期归档。热点会话的最新检查点可以缓存在 Redis，但数据库是事实来源，缓存带版本号，版本落后就回源。大字段懒加载：先取元数据和当前节点，工具返回的长文本用到再取。

### 5.2 恢复

**恢复时最危险的是“意图已经记录、结果还没记录”这一段：外部动作可能已经成功，不能直接重放，要先查清结果。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 256" width="900" height="256" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="255" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="20" y="24.0" font-size="11.5" fill="#4b5563" text-anchor="start" font-weight="normal">一次外部动作的执行顺序</text>
<rect x="20" y="34" width="170" height="56" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="105.0" y="58.4" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">记录意图</text>
<text x="105.0" y="75.7" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">执行编号、幂等键</text>
<path d="M190,62 L250,62" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="250" y="34" width="170" height="56" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="335.0" y="58.4" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">调用外部动作</text>
<text x="335.0" y="75.7" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">下单、支付</text>
<path d="M420,62 L480,62" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="480" y="34" width="170" height="56" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="565.0" y="58.4" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">记录结果</text>
<text x="565.0" y="75.7" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">下游请求号、结果摘要</text>
<path d="M650,62 L710,62" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="710" y="34" width="170" height="56" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="795.0" y="58.4" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">应用到状态</text>
<text x="795.0" y="75.7" font-size="11" fill="#1f2937" text-anchor="middle" font-weight="normal">更新状态，存检查点</text>
<text x="20" y="112.0" font-size="11.5" fill="#4b5563" text-anchor="start" font-weight="normal">崩溃发生在哪一段，恢复时怎么做</text>
<rect x="20" y="120" width="170" height="8" rx="3" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<rect x="190" y="120" width="460" height="8" rx="3" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<rect x="650" y="120" width="230" height="8" rx="3" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="20" y="138" width="164" height="98" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="102.0" y="174.0" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">意图还没记录</text>
<text x="102.0" y="191.6" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">外部动作没有发生</text>
<text x="102.0" y="209.1" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">从检查点重做这一步</text>
<rect x="196" y="138" width="448" height="98" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="420.0" y="174.0" font-size="12.5" fill="#7f1d1d" text-anchor="middle" font-weight="bold">意图已记录，结果还没记录</text>
<text x="420.0" y="191.6" font-size="11.5" fill="#7f1d1d" text-anchor="middle" font-weight="normal">外部动作可能已经成功，不能直接重放</text>
<text x="420.0" y="209.1" font-size="11.5" fill="#7f1d1d" text-anchor="middle" font-weight="normal">先查清结果：带幂等键重试，或查询下游，查不了就标为待核对</text>
<rect x="656" y="138" width="224" height="98" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="768.0" y="174.0" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">结果已记录，还没应用</text>
<text x="768.0" y="191.6" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">读结果记录，直接应用</text>
<text x="768.0" y="209.1" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">不再调用外部动作</text>
</svg>


查清结果的办法取决于工具的能力：

| 工具的能力 | 恢复时怎么做 | 例子 |
| --- | --- | --- |
| **天然幂等** | 直接重试 | 搜索航班 |
| **支持幂等键** | 带同一个键重试，注意键的保留期 | 下单接口 |
| **不支持幂等键，但能查询** | 先查有没有做成，再决定补不补 | 先查订单列表里有没有这一笔 |
| **既不幂等，也查不了** | 标记为待核对，交给人 | 没有回执的短信通知 |

- **恢复的顺序**：取得这次运行的新租约 → 加载最近的检查点 → 重放其后的事件 → 检查未决的工具调用 → 校验 → 继续未完成的步骤。
- **只能有一个执行者**：只靠租约不够，旧实例可能因为停顿而不知道自己的租约已经过期。围栏令牌（fencing token）是每次拿到锁时递增的编号，存储一侧记住见过的最大编号，拒绝编号更小的写入，旧实例晚到的结果就这样被挡掉。
- **至少一次加幂等**：执行引擎对每一步通常只保证至少执行一次，“恰好一次”要靠被调用的外部系统配合幂等才能做到。
- **恢复后先校验**：工作区的版本（仓库的提交号、文件哈希）、授权和凭据是否还有效、计划是否仍然成立。业务系统的数据如果已经被人或别的流程改过，以业务源数据为准，检查点不覆盖新事实。
- **重放和快照**：一类引擎记录执行日志，恢复时重放，要求编排代码是确定性的，如 Temporal、Restate、DBOS；另一类保存状态快照，如 LangGraph 的检查点。技术雷达这一期把 Temporal 和 Restate 都放在“试验”。
- **恢复提示词**：恢复不是把完整历史再喂一遍，而是重建一段简短的输入：系统指令、任务概述、已完成的进度和关键结论、当前子任务、必须遵守的约束。
- **分工**：工作流引擎管子任务的编排和状态持久化，Agent 管每个子任务内部的推理。

### 5.3 等待、续接与会话边界

**等待要建模成显式状态，新会话不继承旧会话的执行状态；长周期任务带着走的是结构化的任务契约，不是聊天记录。**

| 执行状态 | 含义 | 例子 |
| --- | --- | --- |
| **queued** | 已受理，等待分配 | 任务排队中 |
| **running** | 规划或执行中 | 正在比价 |
| **waiting_input** | 等用户补充信息 | 等用户给出行日期 |
| **waiting_approval** | 等审批 | 超预算，等主管批准 |
| **waiting_event** | 等外部事件或定时器 | 等航司出票 |
| **needs_reconcile** | 外部动作结果不明，等核对 | 下单超时 |
| **succeeded** | 验证通过，完成 | 已出票并发出行程单 |
| **failed** | 失败并注明原因；预算或步数耗尽也算 | 所有航班售罄 |
| **canceled** | 被取消，不记为失败 | 用户说不去了 |

- **人工中断**：LangGraph 在节点里调用 `interrupt()` 暂停，用 `Command(resume=...)` 带着同一个 `thread_id` 恢复，前提是配置了检查点保存器。恢复时这个节点从头重新执行，所以中断之前的副作用要么是幂等的，要么挪到中断之后或单独的节点里。
- **新会话不复用旧会话的执行状态**：直接复用会带进旧指令、旧的工具结果和没做完的任务，造成上下文污染、权限越界和重复的副作用。新建线程，只按授权和相关性读取长期记忆；确实要续接，就从明确的检查点恢复，并校验身份、版本和幂等点。
- **会话和任务档案分开**：跨几周的任务，把确认过的目标、约束、决策、待办和证据指针存成任务档案，每次新会话只取当前需要的部分。
- **定时任务带什么**：保存确认过的结构化契约，而不是创建任务时的整段聊天。“票价低于 1200 提醒我”存的是航线、阈值、有效期、时区、通知渠道和权限；触发时加载当前价格、契约和仍然有效的偏好。规则或权限变了，先重新确认再执行。
- **临时文件**：谁生产谁管理，主服务只存引用和过期时间，按会话号和工具分目录。中间产物用完即删，会话级的文件在会话超时后删，定时任务兜底清理异常退出留下的孤儿文件。

## 参考资料

1. Thoughtworks，[《Technology Radar Vol. 35》](https://www.thoughtworks.com/radar)
2. JavaGuide，[《AI 应用开发知识体系》](https://javaguide.cn/ai/)：《AI Agent 记忆系统：短期记忆、长期记忆与记忆演化机制》、《上下文工程(Context Engineering) 是什么？和 Prompt Engineering 有什么区别？》、《AI 工作流中的 Workflow、Graph 与 Loop：从概念到实现》
3. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《上下文工程简介》、《上下文生命周期与编译模型》、《智能体状态语义：Session、Task 与 Execution Graph》、《持久执行：让长时间运行的智能体任务不丢进度、不重复副作用》
4. 菜鸟教程，[《AI Agent(智能体) 教程》](https://www.runoob.com/ai-agent/ai-agent-tutorial.html)：《Agent 上下文工程》、《记忆系统设计》、《AI Agent 核心组件》、《LangGraph 入门教程》
5. Anthropic，[《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
6. Yichao 'Peak' Ji，[《Context Engineering for AI Agents: Lessons from Building Manus》](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
7. LangChain，[《Context Engineering》](https://www.langchain.com/blog/context-engineering-for-agents)
8. Drew Breunig，[《How Long Contexts Fail》](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html)
9. Hong 等，[《Context Rot: How Increasing Input Tokens Impacts LLM Performance》](https://www.trychroma.com/research/context-rot)
10. Liu 等，[《Lost in the Middle: How Language Models Use Long Contexts》](https://arxiv.org/abs/2307.03172)
11. Laban 等，[《LLMs Get Lost In Multi-Turn Conversation》](https://arxiv.org/abs/2505.06120)
12. Park 等，[《Generative Agents: Interactive Simulacra of Human Behavior》](https://arxiv.org/abs/2304.03442)
13. Sumers 等，[《Cognitive Architectures for Language Agents》](https://arxiv.org/abs/2309.02427)
14. Packer 等，[《MemGPT: Towards LLMs as Operating Systems》](https://arxiv.org/abs/2310.08560)
15. Chhikara 等，[《Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory》](https://arxiv.org/abs/2504.19413)
16. Rasmussen 等，[《Zep: A Temporal Knowledge Graph Architecture for Agent Memory》](https://arxiv.org/abs/2501.13956)
17. Maharana 等，[《Evaluating Very Long-Term Conversational Memory of LLM Agents》](https://arxiv.org/abs/2402.17753)
18. Wu 等，[《LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory》](https://arxiv.org/abs/2410.10813)
19. Lin 等，[《Sleep-time Compute: Beyond Inference Scaling at Test-time》](https://arxiv.org/abs/2504.13171)
20. Martin Kleppmann，[《How to do distributed locking》](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
21. [Claude 文档](https://platform.claude.com/docs/en/home)：Prompt caching、Context editing、Compaction overview、Compaction at a token threshold、Memory tool、Dreams
22. [Claude Code 文档：How Claude remembers your project](https://code.claude.com/docs/en/memory)
23. [OpenAI 文档：Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
24. [LangGraph 文档](https://docs.langchain.com/oss/python/langgraph/overview)：Memory overview、Persistence、Checkpointers、Interrupts
25. [Zep 文档：Facts](https://help.getzep.com/facts)
26. [Mem0 文档：Add Memory](https://docs.mem0.ai/core-concepts/memory-operations/add)
27. [OpenClaw 文档](https://docs.openclaw.ai/)：Dreaming、Memory overview
28. Onefly，《Agent 面试 800 问》
