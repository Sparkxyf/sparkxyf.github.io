---
{"dg-publish":true,"permalink":"/技术/AI/Agent/5 Prompt、Skills与Harness/","tags":["Agent"],"dgShowToc":true,"dg-note-properties":{"tags":["Agent"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 330" width="900" height="330" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="329" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="220" y="18" width="460" height="46" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="46.4" font-size="15" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Prompt、Skills 与 Harness：Agent = 模型 + Harness</text>
<path d="M450,64 L450,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M99.5,86 L800.5,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M99.5,86 L99.5,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="18.0" y="106" width="163" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="99.5" y="128.1" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">1 三者的关系</text>
<text x="99.5" y="145.9" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">范围逐层扩大</text>
<rect x="18.0" y="166" width="163" height="146" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="28.0" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 三种工程的范围</text>
<text x="28.0" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· Harness 的定义与来历</text>
<text x="28.0" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 一条要求该放哪</text>
<path d="M274.75,86 L274.75,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="193.25" y="106" width="163" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="274.75" y="128.1" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 Prompt 工程</text>
<text x="274.75" y="145.9" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">分层组装，评测上线</text>
<rect x="193.25" y="166" width="163" height="146" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="203.25" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 结构与组装</text>
<text x="203.25" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 静态与动态</text>
<text x="203.25" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 好 Prompt 的标准</text>
<text x="203.25" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 调优手段</text>
<text x="203.25" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 评测与发布</text>
<text x="203.25" y="298.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 自动优化</text>
<path d="M450.0,86 L450.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="368.5" y="106" width="163" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="450.0" y="128.1" font-size="13.5" fill="#065f46" text-anchor="middle" font-weight="bold">3 Skills</text>
<text x="450.0" y="145.9" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="normal">按需注入的知识</text>
<rect x="368.5" y="166" width="163" height="146" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="378.5" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 构成</text>
<text x="378.5" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 渐进式披露</text>
<text x="378.5" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 发现与触发</text>
<text x="378.5" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· Skill 的边界</text>
<text x="378.5" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 写好一个 Skill</text>
<text x="378.5" y="298.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 规模化治理</text>
<path d="M625.25,86 L625.25,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="543.75" y="106" width="163" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="625.25" y="128.1" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">4 Harness 的构成</text>
<text x="625.25" y="145.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">引导在前，传感在后</text>
<rect x="543.75" y="166" width="163" height="146" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="553.75" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 组成部件</text>
<text x="553.75" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 引导与传感器</text>
<text x="553.75" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 规则文件</text>
<text x="553.75" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· Hooks</text>
<text x="553.75" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 长任务的 Harness</text>
<path d="M800.5,86 L800.5,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="719.0" y="106" width="163" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="800.5" y="128.1" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">5 Harness 的演进与维护</text>
<text x="800.5" y="145.9" font-size="11.5" fill="#78350f" text-anchor="middle" font-weight="normal">该删就删，留下要测</text>
<rect x="719.0" y="166" width="163" height="146" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="729.0" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 演进路线</text>
<text x="729.0" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 模型变强后删什么留什么</text>
<text x="729.0" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 反馈飞轮与自改进</text>
<text x="729.0" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 质量评估</text>
<text x="729.0" y="276.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 从团队到企业</text>
</svg>


| 章节                   | 说明                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------- |
| **1 三者的关系**          | Prompt、Context、Harness 三种工程是范围逐层扩大的三个视角；Agent = 模型 + Harness，Prompt 和 Skill 都是 Harness 的部件。 |
| **2 Prompt 工程**      | Prompt 是分层组装、带版本和评测的工程产物：结构决定模型看到什么，评测决定一次改动能不能上线。                                          |
| **3 Skills**         | Skill 是带元数据的目录，调用它是把知识注入上下文，不是执行函数；没用到的 Skill 只占一段描述的上下文。                                   |
| **4 Harness 的构成**    | Harness 用事前的引导和事后的传感器调节 Agent；能用确定性手段做的事，不交给模型概率遵守。                                         |
| **5 Harness 的演进与维护** | Harness 是要持续维护的资产：模型变强时该删的删，留下的靠评测证明有用。                                                     |

## 1 三者的关系

**Prompt、Context、Harness 三种工程是关注范围逐层扩大的三个视角，在同一个系统里同时存在；Agent = 模型 + Harness，Prompt 和 Skill 都是 Harness 里的部件。** 以给代码仓库配 Coding Agent 做代码审查为例：审查提示词是 Prompt，`code-review` 是 Skill，规则文件、Hook 和测试属于 Harness。

### 1.1 三种工程的范围

**三者的区别在操作对象：Prompt 工程改的是指令文本，上下文工程编排的是整个上下文窗口，Harness 工程搭的是模型之外的整套系统。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 364" width="900" height="364" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="363" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="20" width="860" height="300" rx="10" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="36" y="46.0" font-size="14" fill="#78350f" text-anchor="start" font-weight="bold">Harness 工程：模型之外的整套系统</text>
<rect x="36" y="64" width="600" height="240" rx="10" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="52" y="90.0" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">上下文工程：窗口里放什么、什么时候放</text>
<rect x="52" y="108" width="330" height="180" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="68" y="134.0" font-size="14" fill="#065f46" text-anchor="start" font-weight="bold">Prompt 工程：指令怎么写</text>
<rect x="68" y="160" width="110" height="110" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="123.0" y="220.4" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">模型</text>
<rect x="192" y="170" width="82" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="233.0" y="191.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">角色</text>
<rect x="282" y="170" width="82" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="323.0" y="191.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">约束</text>
<rect x="192" y="216" width="82" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="233.0" y="237.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">示例</text>
<rect x="282" y="216" width="82" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="323.0" y="237.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">输出格式</text>
<rect x="398" y="116" width="106" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="451.0" y="137.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">检索注入</text>
<rect x="514" y="116" width="106" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="567.0" y="137.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">历史摘要</text>
<rect x="398" y="162" width="106" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="451.0" y="183.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">工具返回</text>
<rect x="514" y="162" width="106" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="567.0" y="183.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">长期记忆</text>
<rect x="398" y="208" width="106" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="451.0" y="229.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">渐进式披露</text>
<rect x="514" y="208" width="106" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="567.0" y="229.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">压缩与裁剪</text>
<rect x="652" y="64" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="703.0" y="85.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">规则文件</text>
<rect x="762" y="64" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="813.0" y="85.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">Skills</text>
<rect x="652" y="110" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="703.0" y="131.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">工具与 MCP</text>
<rect x="762" y="110" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="813.0" y="131.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">Hooks</text>
<rect x="652" y="156" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="703.0" y="177.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">权限与沙箱</text>
<rect x="762" y="156" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="813.0" y="177.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">评测与验证</text>
<rect x="652" y="202" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="703.0" y="223.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">循环控制</text>
<rect x="762" y="202" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="813.0" y="223.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">状态与日志</text>
<rect x="652" y="248" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="703.0" y="269.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">子 Agent 编排</text>
<rect x="762" y="248" width="102" height="34" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="813.0" y="269.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">人工审批</text>
<text x="24" y="346.0" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">各项归在哪一层没有统一说法，这里按多数资料的归法画（推断）</text>
</svg>


| 对比项 | Prompt 工程（Prompt Engineering） | 上下文工程（Context Engineering） | Harness 工程（Harness Engineering） |
| --- | --- | --- | --- |
| **要解决的问题** | 模型不知道该做什么 | 模型缺少做事需要的信息 | 模型做事时缺少约束和验证 |
| **操作对象** | 指令文本 | 上下文窗口里放什么、什么时候放 | 模型之外的代码、配置和执行逻辑 |
| **例子** | 写清“只指出问题，按严重级别输出” | 只把 diff、相关接口定义和项目规范放进窗口 | 改完自动跑 lint 和测试，危险命令被拦下 |

- **是包含，不是替代**：Anthropic 把上下文工程称为 Prompt 工程的自然延伸；Harness 工程再把权限、验证、循环控制这些上下文之外的东西纳入。重心外移之后，里层的工作并没有消失。
- **循环工程（Loop Engineering）**：对执行循环的退出条件、纠错策略和资源预算做系统设计。它是 Harness 内部的循环控制部分，不是 Harness 之上的又一层。
- **边界没有统一说法**：压缩和子 Agent，Anthropic 归在上下文工程，LangChain 归在 Harness。Böckeler 的说法是，给 Coding Agent 搭 Harness 本身就是上下文工程的一种具体形式。

### 1.2 Harness 的定义与来历

**Harness 指 Agent 里除模型以外的一切；这个词在 2026 年初由实践者叫开，各家定义的宽窄不同。**

| 来源 | 时间 | 说法 | 侧重 |
| --- | --- | --- | --- |
| **Anthropic** | 2025-11 | 称 Claude Agent SDK 是通用的 agent harness | 产品描述：运行 Agent 的那层外壳 |
| **Mitchell Hashimoto** | 2026-02 | Agent 每犯一次错，就做一个工程化的修复让它不再犯；他说自己把这种做法叫 harness engineering | 一种实践：改 `AGENTS.md`，或给 Agent 写专用工具 |
| **OpenAI** | 2026-02 | 以 Harness engineering 为题，讲一个 3 人起步的团队不手写一行代码，用 Codex 做出约百万行代码的产品 | 人掌舵，Agent 执行 |
| **LangChain** | 2026-03 | Agent = Model + Harness；Harness 是模型之外的全部代码、配置和执行逻辑 | 最宽的定义 |
| **Birgitta Böckeler** | 2026-04 | 沿用“除模型以外的一切”，再分出内外两层 | Coding Agent 使用者的视角 |

- **两层 Harness**：Coding Agent 出厂自带一层，由厂商搭好（系统提示词、代码检索、编排逻辑）；使用者在外面再搭一层（规则文件、Skills、Hooks、测试），Böckeler 称为外层 Harness 或使用者 Harness（user harness）。团队自己能改的是使用者这一层。
- **模型是引擎，Harness 是方向盘、安全带和仪表盘**：模型提供能力上限，Harness 提供安全下限。

### 1.3 一条要求该放哪

**使用者能往 Harness 里放四种东西：规则、Skill、工具、Hook；选哪一种，看这条要求是不是每次都要生效，以及能不能容忍模型不遵守。**

| 载体 | 回答的问题 | 什么时候进上下文 | 谁决定加载 | 模型不照做的后果 | 例子 |
| --- | --- | --- | --- | --- | --- |
| **规则（Rule）**，如 `CLAUDE.md`、`AGENTS.md` | 什么能做、什么不能做 | 会话一开始就加载 | Agent 软件 | 没有强制力，只是上下文 | “审查意见用中文，不直接改代码” |
| **Skill** | 某一类任务怎么做 | 描述常驻，正文用到才加载 | 模型，或用户显式调用 | 效果变差 | `code-review`：审查步骤、检查维度、输出模板 |
| **工具（Tool）**，含 MCP | 能调用什么外部能力 | 工具描述常驻或按需加载 | 模型 | 调用失败 | 读取 PR 的 diff、查询 CI 结果 |
| **Hook** | 哪些事必须发生或必须拦下 | 不靠上下文，在固定事件点由程序执行 | Agent 软件 | 不依赖模型遵守 | 改完文件自动跑 lint；拦下强制推送 |

选载体时问三个问题：

- **所有任务都适用吗？** 是，写进规则；只在某类任务用，做成 Skill。
- **不遵守的后果能接受吗？** 不能，就用 Hook 或权限配置强制，不要只写在规则或 Skill 里。
- **需要实时数据或外部副作用吗？** 需要，做成工具；只是知识和流程，做成 Skill。

规则画红线，Skill 给方法，工具给手段，Hook 负责强制。

## 2 Prompt 工程

**Prompt 是分层组装、带版本和评测的工程产物：结构决定模型看到什么，评测决定一次改动能不能上线。**

### 2.1 结构与组装

**生产级 Prompt 按职责分层，由模板在运行时拼装，而不是一段写死的字符串。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 292" width="900" height="292" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="291" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="40.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">发给模型的一次请求，从前到后</text>
<rect x="24" y="120" width="96" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="72.0" y="148.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">身份与角色</text>
<rect x="126" y="120" width="84" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="168.0" y="148.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">规则约束</text>
<rect x="216" y="120" width="84" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="258.0" y="148.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">输出格式</text>
<rect x="306" y="120" width="92" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="352.0" y="148.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">Skill 索引</text>
<rect x="422" y="120" width="86" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="465.0" y="148.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">Skill 正文</text>
<rect x="514" y="120" width="80" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="554.0" y="148.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">检索结果</text>
<rect x="600" y="120" width="80" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="640.0" y="148.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">用户画像</text>
<rect x="686" y="120" width="80" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="726.0" y="148.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">历史摘要</text>
<rect x="776" y="120" width="100" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="826.0" y="148.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">当前请求</text>
<path d="M24,110 L24,104 L398,104 L398,110" fill="none" stroke="#2563eb" stroke-width="1.2" stroke-linejoin="round"/>
<text x="211" y="92.0" font-size="12.5" fill="#2563eb" text-anchor="middle" font-weight="normal">静态前缀：开发时写定，每次请求相同，可命中缓存</text>
<path d="M422,110 L422,104 L766,104 L766,110" fill="none" stroke="#d97706" stroke-width="1.2" stroke-linejoin="round"/>
<text x="594" y="92.0" font-size="12.5" fill="#78350f" text-anchor="middle" font-weight="normal">动态部分：运行时填入，受 token 预算约束</text>
<path d="M410,60 L410,206" fill="none" stroke="#6b7280" stroke-width="1.2" stroke-linejoin="round" stroke-dasharray="5 5"/>
<text x="410" y="52.0" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">缓存边界</text>
<path d="M422,186 L766,186" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<text x="594" y="206.0" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">优先级从高到低；超出预算时从后往前裁</text>
<path d="M776,110 L776,104 L876,104 L876,110" fill="none" stroke="#059669" stroke-width="1.2" stroke-linejoin="round"/>
<text x="826" y="92.0" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="normal">用户消息、任务参数</text>
<text x="211" y="196.0" font-size="12" fill="#2563eb" text-anchor="middle" font-weight="normal">只随版本发布而变</text>
<rect x="24" y="232" width="852" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450.0" y="256.5" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="normal">示例和工具描述按任务类型切换；组装前做脱敏、权限过滤和 token 预算，发送后记录模板版本</text>
</svg>


| 层 | 内容 | 变化频率 | 例子 |
| --- | --- | --- | --- |
| **身份与角色** | 模型是谁、基本行为准则 | 固定 | “你是资深后端代码审查员” |
| **规则约束** | 不能违反的硬性限制 | 固定 | “只指出问题，不修改代码” |
| **输出格式** | 结构、字段、模板 | 固定 | “每条意见含位置、严重级别、问题、修复建议” |
| **示例（Few-shot）** | 输入与理想输出成对给出 | 按任务类型切换 | 一条写得好的审查意见 |
| **工具描述** | 可用工具和用法 | 按任务变 | 读文件、查提交记录 |
| **上下文** | 用户信息、历史摘要、检索结果 | 每次请求都不同 | 本次 diff、相关接口定义、项目规范 |

- **分层的用意**：把“是谁、做什么、依据什么、照什么样、输出成什么”分开写、分开管。
- **冲突时规则优先**：示例和规则矛盾时以规则为准，可以在 Prompt 里明说。
- **不可信的内容不进高优先级的层**：检索结果、工具返回和用户输入放在上下文层，和指令明确分隔。
- **组装前后各做一件事**：组装前做脱敏、权限过滤和 token 预算；发送后记下模板版本和上下文摘要，方便复现。

### 2.2 静态与动态

**静态部分在开发时写定、放在最前面以命中缓存；动态部分在运行时按优先级填入，受 token 预算约束。**

| 对比项 | 静态 Prompt | 动态 Prompt |
| --- | --- | --- |
| **确定时机** | 开发时 | 运行时 |
| **变化频率** | 随版本发布 | 每次请求 |
| **内容** | 角色、红线、输出格式、通用规则 | 用户画像、检索结果、可用工具、历史摘要、命中的 Skill 正文 |
| **作用** | 守住行为底线；前缀可以缓存，降低延迟和成本 | 提供和当前任务相关的信息 |
| **全用这一种的问题** | 臃肿，无法个性化，也带不进实时信息 | 缓存失效，检索噪声和过期信息直接影响行为 |

- **排列顺序**：固定前缀在前，动态内容在后，按“Skill 正文、检索结果、用户画像、历史摘要”的优先级分配预算，超出时从后往前裁。
- **Skill 的索引属于静态层**：Skill 的名称和描述由宿主程序放在系统层，用户伪造不了、也覆盖不了；正文命中后再加载，任务参数放在用户消息或运行时上下文里。

### 2.3 好 Prompt 的标准

**好 Prompt 的共同点是约束充分且没有歧义，让模型面对的选择变少。**

| 维度 | 差的写法 | 好的写法 |
| --- | --- | --- |
| **任务边界** | “帮我看看这段代码” | “审查这次 diff 的正确性和安全性，不评价代码风格” |
| **输出格式** | 不指定 | 给出字段和模板，下游程序能解析 |
| **约束与兜底** | 只说做什么 | 写清不能做什么，以及做不到时怎么办：“无法判断时输出 UNKNOWN，不要猜” |
| **上下文** | 不提供 | 附上类型定义、接口文档、项目规范 |
| **示例** | 只有抽象描述 | 给几组输入和理想输出；Anthropic 的文档建议 3–5 个 |

- **减少决策空间**：约束越具体，合理的输出越少，结果越稳定。
- **合适的高度（right altitude）**：Anthropic 的说法。系统提示词要避开两个极端，一头是把复杂逻辑硬编码成脆弱的条件分支，一头是只给空泛的高层指导；做法是从最小可用的版本开始，按失败案例往上补。
- **约束不只是否定句**：目标、优先级、完成判据都要写。给 Coding Agent 派任务，还要给复现步骤、改动范围、不能碰的接口和验收测试。
- **Prompt 管不了的事**：从文档里“抽什么字段”由 Prompt 决定，文档解析、检索和结果校验要靠 Prompt 之外的环节。

### 2.4 调优手段

**“更快”靠减少 token，“更稳”靠收紧约束，两类手段分开用。**

| 目标 | 手段 | 说明 |
| --- | --- | --- |
| **更快** | 限定输出的格式和长度 | 明确“只输出结果，不解释过程” |
| **更快** | 精简系统提示词 | 合并重复的规则，删掉模型本来就会的内容 |
| **更快** | 拆成几次短调用 | 每次的上下文更小 |
| **更稳** | 结构化输出（Structured Output） | 用接口级的 Schema 约束，不只在提示词里要求 JSON |
| **更稳** | 调低温度 | 结构化任务不需要随机性 |
| **更稳** | 示例锚定 | 示例要覆盖边界情况 |
| **更稳** | 调整信息位置 | Anthropic 的文档称，把问题放在长文档之后，回答质量最多可提升约 30% |

几种经典技巧各有适用范围：

| 技巧 | 做法 | 适用 |
| --- | --- | --- |
| **少样本（Few-shot）** | 给几组输入和理想输出 | 对齐格式、粒度和语气 |
| **思维链（Chain-of-Thought）** | 让模型先写出推理步骤再给结论 | 多步推理；模型自带思考功能时优先用内置的，手写的思维链提示是退路 |
| **自洽性（Self-Consistency）** | 同一个问题采样多次，取多数 | 值得多花几倍成本换可靠性的判断 |
| **提示链（Prompt Chaining）** | 拆成几次调用，前一次的输出是后一次的输入 | 步骤清楚、每步能单独检查的任务 |

- **预填充（Prefill）要看模型**：预先写好回复的开头（如 `{"action":`）曾是常用的控格式手段。Anthropic 的文档说明，从 Claude 4.6 系列起不再支持最后一轮的预填充，这类请求会返回 400 错误，替代做法是结构化输出。
- **从混乱文档里稳定抽取 JSON**：先定字段契约（名称、类型、是否必填、枚举、缺失值怎么填），用接口级的 Schema 约束输出，再交给解析器校验，失败就重试或转人工；金额、日期、编号这类关键字段用规则复核，并保留原文证据。缺必填字段时判失败，不要静默填值。

### 2.5 评测与发布

**改 Prompt 和改代码一样：先有评测集，再做单变量改动、对比指标，发布走版本、灰度和回滚。**

| 评测维度 | 指标 | 做法 |
| --- | --- | --- |
| **格式稳定性** | 输出能被下游解析的比例 | 跑一批请求，统计解析成功率 |
| **任务准确率** | 答对的比例 | 标注标准答案，自动比对 |
| **边界鲁棒性** | 异常输入下的表现 | 注入空输入、超长输入、对抗输入 |
| **一致性** | 同一输入多次输出的稳定程度 | 同一请求重复跑，比较输出 |
| **token 效率** | 同等效果下的长度 | 精简版和完整版对比 |

调优流程分四步：

1. **建评测集**：先准备几十条带标注的用例，覆盖正常、边界和已知的失败案例。
2. **单变量改动**：每次只改一个要素（角色、约束、示例、格式），否则说不清是哪处改动起了作用。
3. **定量对比**：跑评测集，记录指标变化；先让模型评审（LLM-as-Judge）初筛，再人工抽检失败案例。
4. **存档**：每个版本的 Prompt 和评测结果一起保存。

| 发布环节 | 做法 |
| --- | --- |
| **版本制品** | 模板内容、变量 Schema、模型与采样参数、依赖的工具和知识版本、评测报告、变更人，绑定成一个不可变的版本 |
| **灰度** | 小流量放量；同一会话或长任务固定一个版本，不中途切换 |
| **回滚** | 只移动版本指针，不在线覆盖旧文本 |
| **止损** | 先关掉自动路由或切回稳定版，再收紧高风险工具的权限，然后用 trace 复现，判断问题出在描述、指令、Schema 还是模型版本 |
| **紧急手改** | 只作临时措施，留下审计记录和到期时间 |

把 Prompt 当接口：有输入契约、输出约定、错误处理和版本控制；落到工具链上，就是放进 Git、走合并请求评审、在 CI 里跑回归并设门禁。

### 2.6 自动优化

**AI 可以加速 Prompt 的迭代，但方向和最终取舍仍由人和评测集决定。**

| 方法 | 做法 | 适用 |
| --- | --- | --- |
| **分析失败案例** | 把失败的输入输出交给模型，问它为什么失败 | 定位单个案例的原因 |
| **生成变体** | 给出当前 Prompt 和目标，让模型产出几个改进版 | 探索优化方向 |
| **模型评审** | 让模型对两个版本的输出做偏好排序 | 评测集大、人工评判成本高 |
| **元提示（Meta-Prompting）** | 让模型按任务描述写出初版 Prompt | 冷启动 |

完全交给 AI 自动优化，容易过拟合评测集。**DSPy** 把这件事做成了框架，思路是用写程序代替写提示词：

| 概念 | 作用 |
| --- | --- |
| **签名（Signature）** | 声明任务的输入和输出，不手写提示词文本 |
| **模块（Module）** | 决定签名怎么执行，如思维链、ReAct |
| **优化器（Optimizer）** | 给定样例和评分函数，自动搜索更好的指令和示例 |

- **MIPROv2**：DSPy 的一个优化器。官方文档的说明是，它同时优化指令和少样本示例，用贝叶斯优化在候选组合里搜索。
- **数据要隔离**：生成候选用的数据、调参用的数据、从未参与搜索的冻结验收集，三者分开。
- **局限**：简单任务不值得引入这层抽象；搜索耗时，需要足够的评测数据；“为什么优化出这个 Prompt”不容易解释。

## 3 Skills

**Skill 是带元数据的目录，调用它是把知识注入上下文，不是执行函数；靠渐进式披露，没用到的 Skill 只占一段描述的上下文。**

### 3.1 构成

**一个 Skill 就是一个目录，核心是 `SKILL.md`：开头的元数据说明什么时候用，正文写怎么做，脚本和资料作为附件按需取用。**

```
code-review/
├── SKILL.md       # 元数据 + 审查流程、检查维度、输出模板
├── scripts/       # 确定性的操作，如统计 diff 的脚本
├── references/    # 按需阅读的资料，如安全检查清单
└── assets/        # 模板等静态资源
```

```yaml
---
name: code-review
description: 审查代码变更的正确性、安全性和可维护性。用户要求 review、审查 PR 或检查 diff 时使用。
---
```

| 组成 | Agent Skills 规范的要求 | 说明 |
| --- | --- | --- |
| **`name`** | 必填；1–64 个字符，小写字母、数字和连字符，与目录名一致 | 唯一标识 |
| **`description`** | 必填；不超过 1024 个字符 | 写清做什么、什么时候用，模型靠它决定要不要加载 |
| **正文** | Markdown；建议不超过 500 行 | 步骤、约束、示例 |
| **`scripts/`** | 可选 | Agent 用已有的命令行工具执行，只有输出进入上下文，脚本代码不进 |
| **`references/`、`assets/`** | 可选 | 用到才读取 |

- **来历**：Agent Skills 由 Anthropic 提出，2025 年 10 月发布，规范作为开放标准公开在 agentskills.io。技术雷达提到的 Codex、Pi、Deep Agents 等 Harness 都支持 Skill。
- **调用是上下文注入**：传统插件是代码做事、模型指挥；Skill 是模型做事、知识指导。Skill 可以写“第三步用某个工具读取文件”，但它本身不是工具，脚本也不会因为放进目录就能运行，要靠 Agent 已有的命令行或代码执行工具来跑。
- **分工**：模型负责判断用哪个 Skill 和怎么规划，脚本负责要求结果确定的那部分工作。
- **各产品的字段不完全一样**：Claude Code 里所有字段都可省略，并扩展了 `disable-model-invocation`、`user-invocable`、`context` 等字段；跨产品使用时以规范的字段为准。

### 3.2 渐进式披露

**渐进式披露（Progressive Disclosure）把 Skill 分三级加载：启动时只放元数据，命中后才读正文，附件用到才取。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 304" width="900" height="304" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="303" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="38.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">同一个上下文窗口，在三个时刻放了什么（宽度为示意）</text>
<text x="24" y="81.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">启动时</text>
<text x="24" y="100.0" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">一级：只放元数据</text>
<rect x="176" y="62" width="150" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="251.0" y="88.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">系统提示词</text>
<rect x="332" y="62" width="140" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="402.0" y="88.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">所有 Skill 的元数据</text>
<rect x="478" y="62" width="398" height="44" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2" stroke-dasharray="5 5"/>
<text x="677.0" y="88.5" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">空闲</text>
<text x="24" y="151.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">Skill 被触发</text>
<text x="24" y="170.0" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">二级：加载正文</text>
<rect x="176" y="132" width="150" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="251.0" y="158.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">系统提示词</text>
<rect x="332" y="132" width="140" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="402.0" y="158.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">所有 Skill 的元数据</text>
<rect x="478" y="132" width="200" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="578.0" y="158.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">code-review 正文</text>
<rect x="684" y="132" width="192" height="44" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2" stroke-dasharray="5 5"/>
<text x="780.0" y="158.5" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">空闲</text>
<text x="24" y="221.0" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">正文指到附件</text>
<text x="24" y="240.0" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">三级：按需取资源</text>
<rect x="176" y="202" width="150" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="251.0" y="228.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">系统提示词</text>
<rect x="332" y="202" width="140" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="402.0" y="228.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">所有 Skill 的元数据</text>
<rect x="478" y="202" width="200" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="578.0" y="228.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">code-review 正文</text>
<rect x="684" y="202" width="100" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="734.0" y="228.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">安全检查清单</text>
<rect x="790" y="202" width="86" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="833.0" y="228.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">脚本的输出</text>
<text x="24" y="280.0" font-size="12.5" fill="#6b7280" text-anchor="start" font-weight="normal">没被触发的 Skill 一直只占元数据那一段；脚本的代码不进上下文，只有运行输出进</text>
</svg>


| 级别 | 加载什么 | 什么时候 | 上下文成本 | 例子 |
| --- | --- | --- | --- | --- |
| **一级：元数据** | `name` 和 `description` | 启动时，所有 Skill | 每个约 100 tokens | “code-review：审查代码变更……” |
| **二级：正文** | `SKILL.md` 的正文 | Skill 被触发时 | 建议 5000 tokens 以内 | 审查步骤和输出模板 |
| **三级：资源** | 脚本、参考资料 | 正文指到时 | 用到才计 | 安全检查清单、diff 统计脚本 |

- **为什么这样设计**：全量加载会撑满窗口，和当前任务无关的内容还会干扰模型判断。
- **正文加载后会留在上下文里**：Claude Code 的做法是跨轮次保留；自动压缩时每个 Skill 只留前 5000 tokens，所有 Skill 合计 25000 tokens。所以正文也要写短。
- **不只用于 Skill**：技术雷达把渐进式上下文披露（Progressive context disclosure）列为“采纳”，例子包括让 `AGENTS.md` 保持精简、只放文档链接，推迟加载 MCP 工具的描述，以及业务应用里的 RAG。

### 3.3 发现与触发

**触发有两种实现：Claude 等产品让模型根据描述自己判断，自研的 Skill 系统常在模型之前加一层路由；两种做法里，描述的质量都决定触发准不准。**

| 对比项 | 模型自行判断（Agent Skills 的做法） | 前置路由（自研系统常见） |
| --- | --- | --- |
| **机制** | 所有 Skill 的名称和描述进系统提示词，模型认为相关就加载正文 | 规则或关键词先筛，向量召回候选，再由模型精选 |
| **显式入口** | 用户输入 `/skill-name` 直接调用 | 同样可以保留显式命令 |
| **优点** | 实现简单，能理解语义 | Skill 很多时仍然可控，延迟和成本低 |
| **代价** | Skill 多了以后，描述之间容易混淆 | 要维护路由规则和评测集 |
| **开关** | Claude Code 可设只能人调用（`disable-model-invocation`）或只能模型调用（`user-invocable: false`） | 由路由规则控制 |

Skill 上百个之后，路由是一个检索加分类的问题，从四个层面优化：

| 层面 | 做法 |
| --- | --- |
| **描述** | 每个 Skill 写上触发场景的示例和“不处理什么”，补充同义说法 |
| **架构** | 先定领域再选 Skill；向量召回候选后由模型精选；相近的 Skill 设互斥组 |
| **评测** | 用真实请求标注“应该触发哪个”，算每个 Skill 的精确率和召回率，找出容易混淆的一对对 Skill，改写它们的描述 |
| **运行时** | 结合对话历史调整候选；记录用户的纠正 |

- **误触发的其他原因**：候选召回漏项、权限或工具可用性变了、上下文被稀释、模型的随机性。
- **跨多个 Skill 的请求**：按置信度披露多个 Skill，或先给核心工具，执行中发现不够再追加。
- **换模型后重跑评测**：路由、参数生成和拒答边界都可能变。

### 3.4 Skill 的边界

**一段内容该不该做成 Skill，看它是不是“可复用的方法”：通用规则进系统提示词，事实进知识库，个人偏好进记忆，固定流程用 Workflow，需要独立推理的交给子 Agent。**

| 备选 | 它承载什么 | 和 Skill 的分界 | 例子 |
| --- | --- | --- | --- |
| **系统提示词、规则文件** | 所有任务都适用的身份、红线和通用行为 | 每次都要生效的放规则；只在某类任务用、还会持续演进的做成 Skill | “回答用中文”是规则，“怎么做代码审查”是 Skill |
| **知识库（RAG）** | 大量、常更新的事实 | 事实变了更新知识库；流程或工具用法变了更新 Skill | 接口文档、字段定义放知识库 |
| **长期记忆** | 某个用户的偏好和历史 | 和用户绑定的进记忆；所有用户通用的做成 Skill | “这个用户喜欢详细的注释”是记忆 |
| **Workflow** | 步骤固定、带审批和状态流转的端到端流程 | 顺序和事务状态必须确定的留在 Workflow；能被多条流程复用的能力做成 Skill | “构建、测试、审批、上线”是 Workflow，其中“怎么审查变更”是 Skill |
| **子 Agent** | 独立上下文里的自主推理循环 | 中间过程不需要留在主上下文、又值得多付一次调用成本时用子 Agent；只是给主 Agent 补方法就用 Skill | 大范围排查调用方交给子 Agent，审查清单是 Skill |
| **脚本、工具** | 确定性的操作 | 每次结果必须一致的写成代码，由 Skill 引用 | 统计 diff 行数用脚本 |

- **可以组合**：Claude Code 里，Skill 可以指定在子 Agent 中运行（`context: fork`），这时子 Agent 看不到对话历史，Skill 的指令必须自成一体；子 Agent 也可以预先装入指定的 Skill。
- **不要因为步骤多就拆 Agent**：800 问给的默认决策是，固定步骤、需要凭证或有副作用的流程放在宿主程序里；可复用的方法写进 Skill；子任务能独立验收、确实受益于隔离或并行时才启动子 Agent。
- **为什么不全塞进系统提示词**：会带来注意力竞争、规则冲突和缓存失效，改一处就要全局回归，也说不清是哪次变更让哪项能力退化。

### 3.5 写好一个 Skill

**好 Skill 的标准是触发准、边界清、写得短；动笔之前先建评测，写完用消融确认效果来自哪里。**

| 维度 | 好的 Skill | 差的 Skill |
| --- | --- | --- |
| **触发精度** | 描述具体，该触发时触发，不该触发时不动 | 描述含糊，误触发或漏触发 |
| **边界** | 写明能做什么、不能做什么 | 什么都想覆盖 |
| **输出稳定性** | 同类输入产出一致，格式可预期 | 时对时错 |
| **可维护性** | 指令简洁，改一处不影响整体 | 冗长纠缠，牵一发动全身 |
| **粒度** | 单一职责，能单独触发、单独评测 | 过大难复用，过小增加编排成本 |

Anthropic 的写作建议：

| 建议 | 做法 |
| --- | --- |
| **只写模型不知道的** | 默认模型已经很聪明，只补充它没有的上下文 |
| **描述写具体** | 用第三人称，写清触发场景，避免“帮助处理文档”这类空话 |
| **按风险定自由度** | 允许多种做法的任务用文字说明；有首选模式的用伪代码或带参数的脚本；操作脆弱、出错代价高的用固定脚本 |
| **先写评测再写文档** | 至少三个评测场景；让一个模型实例写 Skill，另一个实例在真实任务上试用 |
| **引用只嵌套一层** | 参考文件从 `SKILL.md` 直接链接，超过 100 行的加目录 |
| **在每个要用的模型上测试** | 不同模型需要的详略不同 |

代码审查 Skill 的设计：

| 环节 | 设计 |
| --- | --- |
| **触发** | 描述写明“审查 PR、检查 diff、review 代码时使用”；保留 `/code-review` 显式入口 |
| **收集上下文** | 读变更文件的全文而不只是 diff，读项目规则文件和相关接口定义，看提交记录了解意图 |
| **分层审查** | 按优先级从高到低：正确性、安全性、一致性、可维护性、性能 |
| **输出** | 每条意见含位置、严重级别、问题和修复建议；拿不准的标“建议确认”，不标“必须修复” |
| **和 lint 的分工** | 语法和风格交给 lint；Skill 负责 lint 抓不到的业务逻辑和上下文问题 |
| **反馈** | 记录意见被采纳和被忽略的比例，用来调整审查标准 |

- **短 Skill 也可能有效**：它贡献的可能只是触发语义、关键顺序、禁止项，或者对外部资料的索引。验证办法是消融实验（Ablation）：固定模型和任务集，分别去掉描述、步骤、示例、脚本，比较触发、成功率、token 和副作用。
- **模型不遵守 Skill 时**：先查是不是被截断、没触发，或者和更高优先级的指令冲突；不可违背的规则不要只写在 Skill 里。

### 3.6 规模化治理

**Skill 多了以后要当作能力资产来管：有准入、有版本、有退役，外来的 Skill 先审再用。**

| 问题 | 做法 |
| --- | --- |
| **重复与冲突** | 建注册表，记录负责人、版本、输入输出、权限和状态；新增前先检索已有能力，相近的合并公共部分 |
| **上下文占用** | 分三层：基础层常驻（输出格式、安全红线），能力层按任务类型加载（文件操作、搜索策略），领域层命中才加载（代码审查、重构）；指令冲突时更具体的一层覆盖更通用的 |
| **升级不破坏在途任务** | 发布流程和 Prompt 相同，再加一条：进行中的会话钉住启动时的版本 |
| **自动沉淀** | 候选只从可验证的成功轨迹产生；先查重，再在隔离环境里测试，涉及写操作、外网或凭据的必须人工审批。模型可以起草，不能自行扩大权限或覆盖稳定版 |
| **退役** | 使用少、重叠或过期的先标记弃用、停止新路由、排空在途任务，再删除 |
| **分发** | 技术雷达的 Agent 插件市场（Agent plugin marketplace，试验）：用带说明文档的 Git 仓库发布 Skill、指令、MCP 服务器和子 Agent 定义；在仓库之间复制文件，没法发布、发现和更新 |
| **供应链安全** | 只装可信来源的 Skill，像装软件一样审查全部文件，重点看网络访问、文件访问和它给自己开的工具权限 |

技术雷达把 **Skill 认知投降（Agent skill cognitive surrender）** 列为“暂缓”：不理解内容就整包引入社区的 Skill 库。后果有三个，团队失去对系统的理解，没审过的指令进入执行链路，不同来源的 Skill 互相冲突。引入前要先审查，再改写成贴合项目的领域 Skill；模型变强以后，通用的社区 Skill 会变得多余。

## 4 Harness 的构成

**Harness 用事前的引导和事后的传感器调节 Agent；凡是能用确定性手段做的事，不交给模型概率遵守。**

### 4.1 组成部件

**Harness 的部件按职责分三类：约束它能做什么，供给它信息和能力，验证它做得对不对。**

| 职责 | 部件 | 例子 |
| --- | --- | --- |
| **约束** | 规则、护栏、权限白名单，以及拦截动作的 Hooks 和中间件 | 审查 Agent 没有写权限 |
| **供给** | 系统提示词和上下文模板；Skills、工具和 MCP；文件系统和沙箱；编排逻辑；记忆 | 审查 Skill、读 diff 的工具、项目规范 |
| **验证** | lint 和测试这类反馈检查、任务完成条件的校验；评测环境、日志、回归测试 | 改完跑测试；回归评测集 |

- **验证最容易被忽视**：没有可重复的评测，就不知道一次改动是变好还是变差。
- **模型和代码的分工**：需要理解和生成的交给模型（识别意图、抽取参数、选方案）；需要确定性的交给代码（流程控制、参数校验、权限、状态持久化、成本熔断）。判断标准是：这个环节出错的后果严重到不可接受，就由代码负责。

### 4.2 引导与传感器

**Böckeler 把使用者的 Harness 分成两类控制：引导（Guides）在 Agent 动手之前给方向，传感器（Sensors）在动手之后给反馈；每类又分计算型和推理型。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 290" width="900" height="290" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="289" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="24" y="40" width="220" height="84" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="134.0" y="69.4" font-size="15" fill="#1e3a8a" text-anchor="middle" font-weight="bold">引导</text>
<text x="134.0" y="87.8" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">动手之前给方向</text>
<text x="134.0" y="105.8" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">目标：第一次就做对</text>
<rect x="330" y="40" width="240" height="84" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450.0" y="78.4" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">Coding Agent</text>
<text x="450.0" y="96.8" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">模型 + 自带的 Harness</text>
<rect x="656" y="40" width="220" height="84" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="766.0" y="69.4" font-size="15" fill="#065f46" text-anchor="middle" font-weight="bold">传感器</text>
<text x="766.0" y="87.8" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">动手之后给反馈</text>
<text x="766.0" y="105.8" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">目标：发现问题，自我修正</text>
<path d="M244,82 L328,82" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<text x="286" y="72.0" font-size="12" fill="#2563eb" text-anchor="middle" font-weight="normal">前馈</text>
<path d="M570,82 L654,82" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="612" y="72.0" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">代码变更</text>
<path d="M736,124 L736,166 L450,166 L450,126" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="593" y="186.0" font-size="12" fill="#059669" text-anchor="middle" font-weight="normal">反馈：报错里带上修复指引</text>
<rect x="280" y="222" width="340" height="46" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="450.0" y="249.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">人：同一个问题出现第二次，就改进引导或传感器</text>
<path d="M280,245 L134,245 L134,126" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<path d="M620,245 L826,245 L826,126" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<text x="146" y="212.0" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">调节回路</text>
<text x="814" y="212.0" font-size="12" fill="#78350f" text-anchor="end" font-weight="normal">调节回路</text>
</svg>


| 控制 | 计算型（Computational）：程序确定性地执行，毫秒到秒级 | 推理型（Inferential）：靠模型做语义判断，更慢、更贵、结果不确定 |
| --- | --- | --- |
| **引导**，事前（前馈） | 语言服务器、命令行脚本、代码迁移工具 | `AGENTS.md`、Skills、编码规范、架构说明、操作指南 |
| **传感器**，事后（反馈） | 类型检查、lint、测试和覆盖率、依赖规则检查、变异测试 | 评审 Agent、代码审查 Skill、让模型当评委 |

- **只有一类不够**：只有传感器，Agent 会反复犯同一个错；只有引导，没人检查规则起没起作用。
- **传感器的输出要写给模型看**：报错信息里直接带上修复指引，Böckeler 称之为“好的提示注入”。她给 ESLint 写了定制的格式化器，把默认报错换成自我修正的指引；OpenAI 的团队同样让自定义 linter 的报错带上修复说明。
- **质量左移（Keep quality left）**：按成本和速度把检查排在时间线上。快的（lint、快速测试、基础的评审 Agent）在会话中或提交前跑；贵的（变异测试、更全面的评审）放到集成后的流水线，并把快的再跑一遍；另有不随某次变更触发的检查，如死代码、覆盖率质量、依赖更新，以及运行时的指标劣化和日志异常。
- **调节回路（Steering loop）**：同一个问题出现第二次，就改进引导或传感器，让它更不容易发生。人的工作从逐行修产物，变成迭代 Harness。

Harness 要调节的对象有三类，成熟度差别很大：

| 调节对象 | 管什么 | 现状 | 例子 |
| --- | --- | --- | --- |
| **可维护性** | 内部代码质量 | 最容易，现成工具多；重复代码、圈复杂度、覆盖率、风格都能确定性地抓住 | lint、依赖规则、覆盖率检查 |
| **架构适应度** | 性能、可观测性等架构特性 | 用 Skill 说明要求，用对应的测试给反馈 | 说明性能要求的 Skill 配性能测试 |
| **行为** | 功能是不是按需求工作 | 最薄弱：常见做法是功能说明加 AI 生成的测试，等于把信任押在 AI 写的测试上 | 规格说明、验收测试、人工测试 |

- **可驾驭性（Harnessability）**：不是每个代码库都同样容易套上 Harness。强类型语言、清晰的模块边界、成熟的框架，让类型检查和架构规则有处落脚；遗留代码库最需要 Harness，却最难搭。
- **Harness 模板**：把某类常见服务（如 JVM 上的增删改查业务服务）配套的引导和传感器打成一包。Böckeler 认为它可能从现有的服务模板演化出来，也会遇到同样的版本同步问题。

### 4.3 规则文件

**规则文件是每次会话都加载的项目说明；它只是上下文，没有强制力，所以要写短，必须遵守的条目交给 Hook。**

| 对比项 | `CLAUDE.md`（Claude Code） | `AGENTS.md`（开放约定） |
| --- | --- | --- |
| **定位** | Claude Code 的项目记忆文件 | 给 Coding Agent 看的 README，纯 Markdown，没有必填字段；由 Linux 基金会旗下的 Agentic AI Foundation 维护 |
| **位置与加载** | 组织策略、用户级、项目级、本地级，从宽到窄依次加载；子目录里的文件在读写该目录时才加载 | 放在仓库根目录和子目录，Agent 读取离被改文件最近的一份 |
| **多份并存** | 全部拼接进上下文，不互相覆盖 | 最近的一份优先；用户在对话里的明确指示高于文件 |
| **拆分** | 用 `@路径` 导入其他文件；`.claude/rules/` 下的规则可以按路径模式限定生效范围 | 按目录嵌套 |
| **篇幅** | 官方建议每个文件 200 行以内 | OpenAI 团队的 `AGENTS.md` 约 100 行，只当目录用 |

- **没有强制力**：Claude Code 的文档明确说 `CLAUDE.md` 是上下文，不是强制配置；要无条件拦下某个动作，用工具调用前的 Hook。
- **给地图，不给手册**：OpenAI 的团队把 `AGENTS.md` 当目录，细节放进 `docs/` 目录作为记录系统，由 linter 和 CI 检查文档有没有过期，再由定期运行的 Agent 提交修文档的 PR。Agent 在上下文里拿不到的知识，对它来说等于不存在，所以都要写进仓库。
- **写什么**：可以归成六项，命令、测试、项目结构、代码风格、Git 流程、边界；边界分三档：必须做、先询问、禁止做。密钥、个人偏好和无法验证的承诺不要写进去。
- **多种 Agent 共用一份**：维护一份和工具无关的规范源，各 Agent 的配置文件只做薄适配。Claude Code 默认只在找不到 `CLAUDE.md` 时才读 `AGENTS.md`，文档给的共享办法是在 `CLAUDE.md` 里写一行 `@AGENTS.md`。

### 4.4 Hooks

**Hook 是 Agent 生命周期的固定事件点上由程序执行的动作；Prompt 里的约束靠模型自觉，Hook 不靠。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 292" width="900" height="292" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="291" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<path d="M100,54 L116,54" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M220,54 L234,54" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M312,54 L328,54" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M460,54 L474,54" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M676,54 L692,54" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M748,54 L762,54" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<rect x="24" y="32" width="76" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="62.0" y="58.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">会话开始</text>
<rect x="236" y="32" width="76" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="274.0" y="58.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">用户输入</text>
<rect x="476" y="32" width="200" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="576.0" y="58.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">模型推理</text>
<rect x="764" y="32" width="76" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="802.0" y="58.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">结束</text>
<rect x="116" y="32" width="104" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="168.0" y="58.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">SessionStart</text>
<rect x="328" y="32" width="132" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="394.0" y="58.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">UserPromptSubmit</text>
<rect x="692" y="32" width="56" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="720.0" y="58.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">Stop</text>
<text x="720" y="98.0" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">能要求继续</text>
<rect x="480" y="118" width="92" height="36" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="526.0" y="140.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">PreToolUse</text>
<rect x="578" y="118" width="100" height="36" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="628.0" y="140.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">PostToolUse</text>
<rect x="476" y="196" width="200" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="576.0" y="222.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">工具执行</text>
<path d="M526,76 L526,118" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M526,154 L526,194" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M628,196 L628,154" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M628,118 L628,78" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="468" y="140.0" font-size="12" fill="#78350f" text-anchor="end" font-weight="normal">能拒绝这次调用</text>
<text x="690" y="140.0" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">拦不住，只能把结果反馈给模型</text>
<rect x="24" y="254" width="18" height="14" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="50" y="265.5" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">Agent 的步骤</text>
<rect x="160" y="254" width="18" height="14" rx="3" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="186" y="265.5" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">Hook 事件点：由程序确定性地执行，不靠模型自觉</text>
</svg>


| 事件点（Claude Code 的命名） | 时机 | 典型用途 | 例子 |
| --- | --- | --- | --- |
| **`SessionStart`** | 会话开始 | 注入环境信息 | 载入当前分支和待审的 PR 编号 |
| **`UserPromptSubmit`** | 用户提交输入之后 | 补充上下文、过滤输入 | 附上本次变更涉及的模块说明 |
| **`PreToolUse`** | 工具调用之前 | 校验参数、权限和路径，可以拒绝 | 拦下强制推送和对受保护目录的写入 |
| **`PostToolUse`** | 工具调用之后 | 格式化、lint、测试，把结果反馈给模型 | 每次改完文件跑格式化和 lint |
| **`Stop`** | Agent 准备结束时 | 检查是否真的完成，可以要求继续 | 测试没过就不许收尾 |
| **`PreCompact`、`SessionEnd`** | 压缩之前、会话结束 | 保存状态、记录日志 | 把审查结论写入记录 |

Claude Code 目前定义了三十多个事件，上表是最常用的几个。Hook 的实现方式有五类：

| 类型 | 做什么 |
| --- | --- |
| **命令（command）** | 执行一条 shell 命令 |
| **HTTP** | 把事件内容发到一个地址 |
| **MCP 工具（mcp_tool）** | 调用已配置的 MCP 工具 |
| **提示词（prompt）** | 把事件交给模型做一次单轮判断，返回 JSON 决策 |
| **Agent** | 启动一个能读文件、能搜索的子 Agent 去核实条件，再返回决策；目前是实验性功能 |

- **怎么阻断**：命令以退出码 2 结束，并把原因写到标准错误，原因会反馈给模型；或者输出一段 JSON 决策（允许、拒绝、询问）。工具调用之后的 Hook 拦不住已经执行的工具，只能把问题反馈回去。
- **Hook 也要工程化**：每个 Hook 要有明确的输入、超时、失败策略和副作用；版本写进 trace；不让任意插件拿到全部密钥。
- **关键规则下沉**：权限、路径、参数和发布门禁由确定性的 Hook 和工具权限强制；格式化、静态检查、测试和 CI 是最终门禁；Skill 和规则文件里的文字只起辅助作用。

### 4.5 长任务的 Harness

**跨多个上下文窗口的长任务，靠把进度写到窗口之外、把“做”和“评”分给不同的 Agent 来维持质量；任务算不算完成由证据决定，不由模型自述。**

| 设计 | 结构 | 针对的失败模式 |
| --- | --- | --- |
| **初始化 Agent 加编码 Agent**（Anthropic，2025-11） | 第一个会话搭环境，写出功能清单（JSON，全部标为未通过）和进度文件；之后每个会话只做一小步，更新进度并提交 | 想一口气做完，中途耗尽上下文；后面的会话过早宣布完成；没做端到端测试就标记完成 |
| **规划、生成、评估三个 Agent**（Anthropic，2026-03） | 规划者把几句话的需求扩成完整的产品规格；生成者实现；评估者用浏览器工具实测，按硬性阈值打分 | 上下文变长后前后不连贯；接近上限时草草收尾；自己评自己过于宽松 |

- **重置和压缩**：重置是清空窗口，由新的 Agent 凭交接文件继续；压缩是原地做摘要。前者更干净，后者省事。
- **成本**：Anthropic 对比过同一个需求，单个 Agent 跑 20 分钟、花 9 美元，核心功能是坏的；完整的 Harness 跑 6 小时、花 200 美元，核心功能可用。贵了 20 多倍。
- **完成由证据决定**：模型只能申请完成，由 Harness 根据证据提交完成状态。验证可以分成四层：结构检查、环境与确定性检查（测试、构建）、独立模型评审、人工签字；优先用低层，高层不能替代低层，越难撤销的动作用越高的层。
- **终止不等于成功**：预算、步数或时间耗尽，记为失败并附原因，不记为完成。

## 5 Harness 的演进与维护

**Harness 是要持续维护的资产：模型变强时该删的删，留下的靠评测证明有用。**

### 5.1 演进路线

**Agent 工程的重心从“写死流程”走到“放开自主”，再走到“在约束内自主”；每一步都是为了解决上一步暴露的问题。**

| 阶段 | 代表 | 思路 | 暴露的问题 |
| --- | --- | --- | --- |
| **提示链** | LangChain 的顺序链 | 预定义流程，每个节点做一件事 | 遇到预期之外的情况无法应对 |
| **自主 Agent** | AutoGPT、早期的 ReAct Agent | 模型自己规划和执行 | 死循环、幻觉、乱调工具，演示惊艳、上线就崩 |
| **Workflow 加 Agent 节点** | LangGraph 状态机、Dify 工作流 | 确定的环节用流程，不确定的环节嵌入 Agent | 约束写在 Prompt 里容易被忽略，评测靠手动 |
| **Harness 工程** | Claude Code 的规则、Skills、Hooks 体系 | 约束、能力、验证都放到模型之外 | 前期投入大，简单项目容易过度设计 |

框架和 Harness 对照如下：

| 对比项 | 框架 | Harness | 例子 |
| --- | --- | --- | --- |
| **核心抽象** | 链、图、流水线 | 会话、任务 | 一次审查是一个可恢复的任务，不是一条调用链 |
| **状态** | 无状态 | 持久化，带检查点 | 审到一半中断，下次从检查点接着审 |
| **执行位置** | 进程内 | 沙箱、网关、定时任务 | 在沙箱里跑被审代码的测试 |
| **出错处理** | 重试 | 检查点、回滚、恢复 | 改坏了回到上一个检查点 |
| **安全** | 提示词里的护栏 | 权限审批、能力隔离、审计 | 写操作要审批 |
| **可观测** | 日志 | 结构化日志和证据包 | 每条结论附上测试输出 |

氛围编程和 Harness 则是同一个项目在不同阶段的做法：

| 对比项 | 氛围编程（Vibe Coding） | Harness |
| --- | --- | --- |
| **协作方式** | 用自然语言描述意图，凭感觉判断对错 | 先定规则、Skill 和评测，Agent 在约束内执行 |
| **适合** | 原型验证、探索、小工具 | 生产系统、团队协作、长期维护 |
| **风险** | 不可审计、不可复现 | 前期投入大 |

两者不是二选一：从 0 到 1 的阶段靠氛围编程快速试错，从 1 到 N 的阶段把验证过的方案工程化。

### 5.2 模型变强后删什么留什么

**Harness 的每个部件都对应一条“模型自己做不到”的假设；模型升级后假设可能过期，所以要定期验证，过期的删掉，确定性的保障留下。**

| 类别 | 模型变强之后 | 例子 |
| --- | --- | --- |
| **教模型怎么思考的补丁** | 会被模型能力覆盖，应该删 | 过细的步骤提示、针对某个模型缺陷的格式修补、长任务里强制的上下文重置 |
| **不能交给概率的保障** | 不会消失 | 身份与权限校验、参数验证、预算、幂等、审计、人工审批、独立验收、回滚 |

- **Anthropic 的做法**：新模型发布后重新审视 Harness，拿掉不再承重的部分。他们在模型升级后去掉了分轮冲刺的结构，评估者改成只在最后跑一次。结论是，值得做的 Harness 组合不会随模型变强而减少，只是换了位置。
- **用消融实验判断**：固定任务集和模型版本，分别去掉 Prompt 约束、检索、Skill、Hook 和验证器，比较成功率、违规率、成本和人工接管率。某一层在新模型上不再有稳定的增益，去掉后风险也没上升，才有依据简化它。
- **指令膨胀（Agent instruction bloat）**：技术雷达列为“暂缓”。规则和流程类 Skill 只增不减，会变得冗长、矛盾、过时。治理办法是先把能转成确定性 Hook 或检查的指令转过去，再对着每个新模型重新评估、删掉不再需要的。雷达引用的一手来源是 Thariq Shihipar 的文章：他们为 Claude Opus 5 和 Claude Fable 5 删掉了 Claude Code 系统提示词的 80% 以上，在自己的编码评测上没有可测的损失。

Harness 的收益和模型强弱有关。Naresh Jain 用 Codex 写同一个后端服务，以 178 条外部验收测试全部通过为合格，每种条件各跑 10 次：

| 模型 | 不带 Harness | 带 Harness | 带 Harness 的代价 |
| --- | --- | --- | --- |
| **GPT-6 Sol**（前沿模型） | 10 次全部通过 | 10 次全部通过 | token 约 10.5 倍，耗时近 3 倍，成本约 7 倍 |
| **GPT-6 Luna**（低成本模型） | 10 次通过 3 次 | 10 次全部通过 | token 约 3.9 倍；单次成本仍比不带 Harness 的 Sol 低约三分之一 |

他的结论是：随模型能力变化的是传感器该在什么时候跑，而不是要不要独立检查。低成本模型全程带着 Harness 跑，前沿模型可以把同一批测试当作最后一道门。这个实验只覆盖一个新建的 Java 服务，两个模型都用低推理强度，成本按 API 价格估算，没有算搭建和维护 Harness 的人力。

### 5.3 反馈飞轮与自改进

**Harness 的改进来自会话里暴露的问题：反馈飞轮让团队养成每次会话后检查一处的习惯，自改进 Harness 让 Agent 自己提出修改，人来定目标和边界。**

| 做法 | 谁发现问题 | 谁决定改 | 雷达评级 |
| --- | --- | --- | --- |
| **个人随手改** | 开发者 | 开发者 | — |
| **反馈飞轮（Feedback flywheel）** | 团队：会话结束时问一句“共享的产物要不要改”，回顾会上定夺 | 人 | 试验 |
| **Agent 意见箱（Agent suggestion box）** | Agent 上报自己遇到的问题 | 人 | 评估 |
| **自改进 Harness（Self-improving harness）** | Agent 分析执行轨迹和评测结果，提出甚至实施修改 | 人定目标和可修改的范围，回归测试把关 | 试验 |

- **四类信号**：Rahul Garg 把会话里值得收集的信号分成四类，AI 需要知道却不知道的（补项目背景文档）、效果特别好或特别差的提示写法（改共享命令）、走得通的交互顺序（进团队手册）、AI 错在哪和根因（加护栏和反模式清单）。
- **人的位置**：Kief Morris 的区分是，对产出不满意时直接改产物，是在环内（in the loop）；去改产生它的 Harness，是在环上（on the loop）。
- **飞轮要会删**：只增不减就成了指令膨胀；只产生噪声的传感器也该拿掉。雷达建议用上下文剖析（Context profiling）看每次会话加载的内容是不是越来越多。
- **自改进的前提**：可观测，能从执行轨迹里诊断失败；可编程，部件能被检查、修改和测试。Lilian Weng 梳理的演进方向是，被优化的对象从指令提示词到结构化上下文、工作流、Harness 代码，再到优化器自己的代码。

### 5.4 质量评估

**Harness 自己也要被测试：确定性部件用测试套件，非确定性部件用评测，按计划定期运行。**

| 部件 | 怎么评 | 例子 |
| --- | --- | --- |
| **确定性部件**：Hook、linter、权限规则 | 像写代码一样先写测试，证明每条护栏真的会拦 | 构造一次强制推送，断言被拒绝 |
| **非确定性部件**：Skill、规则文件、插件 | 评测集：触发对不对、任务完没完成、token 用了多少 | 审查 Skill 的正例和反例触发集 |
| **整套 Harness** | 固定模型和任务集做对照 | 比较两套配置的成功率、回滚率、耗时和费用 |

- **验证层做三件事**：回归固定用例，对比 Prompt 或模型的版本，失败时归因到约束不够、工具出错还是模型幻觉。
- **定期跑**：技术雷达把 Harness 质量评估列为“评估”，建议每晚或随 CI 执行。
- **选型用同一个方法**：两个产品即使用同一个模型，也会因为 Harness 不同而有不同的成功率和副作用风险；比较时固定模型和任务集，不看品牌。

### 5.5 从团队到企业

**多个团队都用 Coding Agent 之后，Harness 要能共享和分发，做法是保持薄而联邦，用开放标准共享资产。**

| 层级 | 内容 | 做法 |
| --- | --- | --- |
| **项目** | 规则文件、项目 Skill、Hook | 随仓库提交 |
| **团队** | 共享的指令和 Skill | 靠反馈飞轮沉淀 |
| **企业级 Harness（Enterprise harness，评估）** | 通用 Skill、工具、内部上下文的连接器、认可的技术栈、架构决策记录、上线路径指引、Hook 和安全策略 | 通过插件市场分发；留出试验空间，把有效的做法收上来 |

自己搭之前，先看现成的 Harness：

| Harness | 特点 | 雷达评级 |
| --- | --- | --- |
| **Claude Code、Claude Agent SDK** | 规则、Skills、Hooks、子 Agent 齐全；SDK 自带沙箱和审批策略 | — |
| **OpenAI Codex** | 系统级沙箱、分级审批、集中配置和合规管理；Agent 循环开源，容易导入其他 Agent 的配置、Skill 和会话 | 采纳 |
| **OpenCode** | 开源，可定制，有无头和服务器模式，常和自部署的开放权重模型搭配 | 采纳 |
| **Pi** | 极简的开源 Harness，有意不带 MCP、子 Agent、计划模式和权限提示，靠扩展、Skill 和提示词模板按需添加 | 试验 |
| **Deep Agents** | LangChain 的开源 Harness，面向长任务，带规划工具、Skills、记忆、人工检查点和文件系统 | 试验 |
| **DeepSeek Harness（DSH）** | 开源运行时，一切皆插件；所有模型可见的交互都记入只追加的会话日志 | 评估 |

非编码类的 Agent 也可以复用这些运行时。技术雷达把“通用 Agent 复用 Coding Harness”列为“试验”：做文档处理、运维支持这类 Agent 时，不再用框架自己拼循环，而是直接用成熟 Coding Agent 的运行时，上下文压缩、会话持久化和无头运行都是现成的。代价是控制力下降，内置的提示词和工具偏向写代码，token 成本也要盯住。

## 参考资料

1. Thoughtworks，[《Technology Radar Vol. 35》](https://www.thoughtworks.com/radar)
2. [martinfowler.com](https://martinfowler.com/)：Birgitta Böckeler《Harness engineering for coding agent users》、《Context Engineering for Coding Agents》、《Maintainability sensors for coding agents》；Naresh Jain《Are Harnesses Worth the Cost?》；Kief Morris《Humans and Agents in Software Engineering Loops》；Rahul Garg《Feedback Flywheel》
3. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《开发者实践：面向工程环境的提示词设计》、《工具链协作：PromptOps 工作流实践》、《Agent Skill：智能体能力的标准化尝试》、《AGENTS.md 规范》、《Harness：智能体的运行时基座》、《Agent Control Loop：智能体自治闭环》
4. Mitchell Hashimoto，[《My AI Adoption Journey》](https://mitchellh.com/writing/my-ai-adoption-journey)
5. Ryan Lopopolo，[《Harness engineering: leveraging Codex in an agent-first world》](https://openai.com/index/harness-engineering/)
6. Vivek Trivedy，[《The Anatomy of an Agent Harness》](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness)
7. Lilian Weng，[《Harness Engineering for Self-Improvement》](https://lilianweng.github.io/posts/2026-07-04-harness/)
8. Anthropic，[Engineering 博客](https://www.anthropic.com/engineering)：《Effective context engineering for AI agents》、《Equipping agents for the real world with Agent Skills》；Justin Young《Effective harnesses for long-running agents》；Prithvi Rajasekaran《Harness design for long-running application development》
9. Thariq Shihipar，[《The new rules of context engineering for Claude 5 generation models》](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)
10. [Agent Skills 规范](https://agentskills.io/specification)
11. [Claude 文档](https://platform.claude.com/docs/en/home)：Agent Skills、Skill authoring best practices、Prompting best practices
12. [Claude Code 文档](https://code.claude.com/docs/en/overview)：Extend Claude with skills、How Claude remembers your project、Hooks reference、Create custom subagents
13. [AGENTS.md](https://agents.md/)
14. [DSPy 文档：MIPROv2](https://dspy.ai/current/api/optimizers/MIPROv2/)
15. Onefly，《Agent 面试 800 问》
