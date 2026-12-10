---
{"dg-publish":true,"permalink":"/技术/AI/Agent/4 多Agent协作与工程化/","tags":["Agent"],"dgShowToc":true,"dg-note-properties":{"tags":["Agent"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 286" width="900" height="286" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="285" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="18" width="400" height="46" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="46.4" font-size="15" fill="#1e3a8a" text-anchor="middle" font-weight="bold">多智能体协作：六个设计问题</text>
<line x1="450" y1="64" x2="450" y2="86" stroke="#6b7280" stroke-width="1.5"/>
<line x1="85.0" y1="86" x2="815.0" y2="86" stroke="#6b7280" stroke-width="1.5"/>
<line x1="85.0" y1="86" x2="85.0" y2="106" stroke="#6b7280" stroke-width="1.5"/>
<rect x="18" y="106" width="134" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="85.0" y="126.9" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">1 架构基础</text>
<text x="85.0" y="147.1" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">层次与平级</text>
<rect x="18" y="166" width="134" height="102" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="28" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 是否需要多 Agent</text>
<text x="28" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 层次架构与平级架构</text>
<text x="28" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 五种编排模式</text>
<text x="28" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 六种协作范式对比</text>
<line x1="231.0" y1="86" x2="231.0" y2="106" stroke="#6b7280" stroke-width="1.5"/>
<rect x="164" y="106" width="134" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="231.0" y="126.9" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">2 角色分工</text>
<text x="231.0" y="147.1" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">一个任务一个负责者</text>
<rect x="164" y="166" width="134" height="102" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="174" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 角色定义三要素</text>
<text x="174" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 按职能或按阶段拆分</text>
<text x="174" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 路由：任务分配</text>
<line x1="377.0" y1="86" x2="377.0" y2="106" stroke="#6b7280" stroke-width="1.5"/>
<rect x="310" y="106" width="134" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="377.0" y="126.9" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">3 主从模式</text>
<text x="377.0" y="147.1" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">主规划，子执行</text>
<rect x="310" y="166" width="134" height="102" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="320" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 上下文隔离</text>
<text x="320" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 何时启用子 Agent</text>
<text x="320" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 下发、回传与进度</text>
<text x="320" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 多层主从</text>
<line x1="523.0" y1="86" x2="523.0" y2="106" stroke="#6b7280" stroke-width="1.5"/>
<rect x="456" y="106" width="134" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="523.0" y="126.9" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">4 通信协议</text>
<text x="523.0" y="147.1" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">A2A 水平，MCP 垂直</text>
<rect x="456" y="166" width="134" height="102" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="466" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 两个协议的分工</text>
<text x="466" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 消息内容</text>
<text x="466" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 交接（Handoff）</text>
<text x="466" y="254.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 可信通信</text>
<line x1="669.0" y1="86" x2="669.0" y2="106" stroke="#6b7280" stroke-width="1.5"/>
<rect x="602" y="106" width="134" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="669.0" y="126.9" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">5 状态与记忆</text>
<text x="669.0" y="147.1" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">集中存放，隔离写入</text>
<rect x="602" y="166" width="134" height="102" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="612" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 黑板模式</text>
<text x="612" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 记忆分层</text>
<text x="612" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 并发冲突</text>
<line x1="815.0" y1="86" x2="815.0" y2="106" stroke="#6b7280" stroke-width="1.5"/>
<rect x="748" y="106" width="134" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="815.0" y="126.9" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">6 可靠性</text>
<text x="815.0" y="147.1" font-size="11.5" fill="#1f2937" text-anchor="middle" font-weight="normal">上限、仲裁、恢复</text>
<rect x="748" y="166" width="134" height="102" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="758" y="188.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 防止失控</text>
<text x="758" y="210.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 冲突仲裁</text>
<text x="758" y="232.1" font-size="11.5" fill="#1f2937" text-anchor="start" font-weight="normal">· 规模化运行</text>
</svg>


| 章节                   |                                                      |
| -------------------- | ---------------------------------------------------- |
| **1 多 Agent 架构基础**   | 层次架构和平级架构是两种基本模式，生产系统以层次架构为主。                        |
| **2 角色分工与协作**        | 明确的角色定义让每个任务只有一个负责者，从而提高系统效率。                        |
| **3 主从 Agent 模式**    | 适合有明确层次结构的复杂任务，核心价值是上下文隔离。                           |
| **4 通信协议：A2A 和 MCP** | A2A 和 MCP 分别是 Agent 通信和工具接入的标准协议；协议之上，传递的内容应是结构化的结论。 |
| **5 共享状态与记忆**        | 状态集中存放、按字段授权，记忆只共享结论，冲突优先靠隔离规避。                      |
| **6 可靠性保障**          | 多 Agent 系统就是分布式系统：循环有上限，冲突有仲裁，故障能恢复。                 |

## 1 多 Agent 架构基础

**层次架构和平级架构是两种基本模式，生产系统以层次架构为主。选架构之前，先确认任务确实需要多个 Agent；选定之后，各种编排模式和协作范式的差别主要在信息怎么流转、缺陷怎么返工。**

### 1.1 是否需要多 Agent

**默认用单 Agent，下面四个条件多数成立时才拆。** 多 Agent 换来职责分离、上下文隔离和并行执行，代价是通信、调度和一致性的成本。

|判断维度|要问的问题|例子|
|---|---|---|
|**能力边界**|子任务是否需要明显不同的专业能力、工具或权限？|写代码与合规审查|
|**上下文污染**|子任务的中间状态混在一起，会不会互相干扰？|做重构规划时，中途去查某个 API 的文档|
|**天然并行**|子任务之间是否没有依赖，可以同时进行？|同时在三个模块里查找某个接口的调用方|
|**失败模式**|各环节的失败方式和重试逻辑是否不同？|“生成测试”失败与“执行测试”失败|

如果任务只是步骤多，上下文却高度统一，一个 Agent 加状态机通常就够了。

### 1.2 两种基本架构：层次与平级

**两种架构的区别在于控制权放在哪里：层次架构集中在编排者，平级架构分散在各个 Agent。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 300" width="900" height="300" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="299" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="16" width="420" height="268" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="230" y="47.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">层次架构（中心化编排）</text>
<text x="230" y="266.5" font-size="12.5" fill="#6b7280" text-anchor="middle" font-weight="normal">任务由编排者统一分配，通信都经过它</text>
<rect x="460" y="16" width="420" height="268" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="670" y="47.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">平级架构（点对点）</text>
<text x="670" y="266.5" font-size="12.5" fill="#6b7280" text-anchor="middle" font-weight="normal">Agent 之间直接协商，没有节点掌握全局</text>
<rect x="175" y="72" width="110" height="40" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="230.0" y="96.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">编排者</text>
<line x1="200" y1="115" x2="85" y2="181" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)" marker-start="url(#s-gray)"/>
<rect x="45" y="184" width="80" height="36" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="85.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">Agent A</text>
<line x1="220" y1="115" x2="185" y2="181" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)" marker-start="url(#s-gray)"/>
<rect x="145" y="184" width="80" height="36" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="185.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">Agent B</text>
<line x1="240" y1="115" x2="285" y2="181" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)" marker-start="url(#s-gray)"/>
<rect x="245" y="184" width="80" height="36" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="285.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">Agent C</text>
<line x1="260" y1="115" x2="385" y2="181" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)" marker-start="url(#s-gray)"/>
<rect x="345" y="184" width="80" height="36" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="385.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">Agent D</text>
<line x1="687.8" y1="90.9" x2="722.6" y2="116.2" stroke="#6b7280" stroke-width="1.2"/>
<line x1="676.8" y1="98.9" x2="706.7" y2="190.9" stroke="#6b7280" stroke-width="1.2"/>
<line x1="663.2" y1="98.9" x2="633.3" y2="190.9" stroke="#6b7280" stroke-width="1.2"/>
<line x1="652.2" y1="90.9" x2="617.4" y2="116.2" stroke="#6b7280" stroke-width="1.2"/>
<line x1="733.6" y1="150.1" x2="720.3" y2="190.9" stroke="#6b7280" stroke-width="1.2"/>
<line x1="722.6" y1="142.1" x2="644.3" y2="198.9" stroke="#6b7280" stroke-width="1.2"/>
<line x1="718.4" y1="129.1" x2="621.6" y2="129.1" stroke="#6b7280" stroke-width="1.2"/>
<line x1="691.5" y1="211.9" x2="648.5" y2="211.9" stroke="#6b7280" stroke-width="1.2"/>
<line x1="695.7" y1="198.9" x2="617.4" y2="142.1" stroke="#6b7280" stroke-width="1.2"/>
<line x1="619.7" y1="190.9" x2="606.4" y2="150.1" stroke="#6b7280" stroke-width="1.2"/>
<circle cx="670.0" cy="78.0" r="20" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="670.0" y="82.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">A</text>
<circle cx="740.4" cy="129.1" r="20" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="740.4" y="133.8" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">B</text>
<circle cx="713.5" cy="211.9" r="20" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="713.5" y="216.6" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">C</text>
<circle cx="626.5" cy="211.9" r="20" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="626.5" y="216.6" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">D</text>
<circle cx="599.6" cy="129.1" r="20" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="599.6" y="133.8" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">E</text>
</svg>


|对比项|层次架构（中心化编排）|平级架构（点对点）|
|---|---|---|
|**控制权**|集中在编排者（Orchestrator）|分散在各个 Agent|
|**通信形态**|星型，都经过编排者|网状，Agent 直接互连|
|**全局状态**|编排者掌握，不易出现“都以为对方在做”|没有节点掌握全局|
|**追踪调试**|链路完整，容易排查|通信分散，难以排查|
|**故障影响**|编排者故障影响全局|只影响局部|
|**适合**|绝大多数生产系统|Agent 数量多、高度并行、不需要严格协调的任务，如多来源信息收集|

生产系统多选层次架构，因为“出了问题能查”比去中心化的理论优势更重要。

### 1.3 五种编排模式

**编排模式是任务在 Agent 之间的具体流转方式；生产系统通常混合使用，并且主干流程由代码控制。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 250" width="900" height="250" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="249" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="16" width="164" height="218" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="102" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">顺序链</text>
<text x="102" y="220.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">一步接一步</text>
<rect x="194" y="16" width="164" height="218" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="276" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">并行扇出</text>
<text x="276" y="220.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">同时执行，再汇总</text>
<rect x="368" y="16" width="164" height="218" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="450" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">层级委托</text>
<text x="450" y="220.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">逐层拆解下发</text>
<rect x="542" y="16" width="164" height="218" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="624" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">动态路由</text>
<text x="624" y="220.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">按意图只选一个</text>
<rect x="716" y="16" width="164" height="218" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="798" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">反馈循环</text>
<text x="798" y="220.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">评审不过就重做</text>
<line x1="66.0" y1="126.0" x2="88.0" y2="126.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="116.0" y1="126.0" x2="138.0" y2="126.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<circle cx="52" cy="126" r="11" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="102" cy="126" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="152" cy="126" r="11" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<line x1="232.9" y1="117.2" x2="265.1" y2="90.8" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="286.9" y1="90.8" x2="319.1" y2="117.2" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="236.0" y1="126.0" x2="262.0" y2="126.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="290.0" y1="126.0" x2="316.0" y2="126.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="232.9" y1="134.8" x2="265.1" y2="161.2" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="286.9" y1="161.2" x2="319.1" y2="134.8" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<circle cx="222" cy="126" r="11" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="276" cy="82" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="276" cy="126" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="276" cy="170" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="330" cy="126" r="11" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<line x1="441.8" y1="87.4" x2="422.2" y2="114.6" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="458.2" y1="87.4" x2="477.8" y2="114.6" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="408.4" y1="138.8" x2="397.6" y2="163.2" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="418.7" y1="139.2" x2="427.3" y2="162.8" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="481.3" y1="139.2" x2="472.7" y2="162.8" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="491.6" y1="138.8" x2="502.4" y2="163.2" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<circle cx="450" cy="76" r="11" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="414" cy="126" r="11" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="486" cy="126" r="11" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="392" cy="176" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="432" cy="176" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="468" cy="176" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="508" cy="176" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<line x1="592.4" y1="119.1" x2="655.6" y2="88.9" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="594.0" y1="126.0" x2="654.0" y2="126.0" stroke="#6b7280" stroke-width="1.5" stroke-dasharray="4 4" marker-end="url(#e-gray)"/>
<line x1="592.4" y1="132.9" x2="655.6" y2="163.1" stroke="#6b7280" stroke-width="1.5" stroke-dasharray="4 4" marker-end="url(#e-gray)"/>
<path d="M578,112 L592,126 L578,140 L564,126 z" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="670" cy="82" r="11" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<circle cx="670" cy="126" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="670" cy="170" r="11" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<path d="M756,112 Q788,74 820,111" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<path d="M820,140 Q788,178 756,141" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<line x1="842" y1="126" x2="872" y2="126" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<rect x="736" y="113" width="40" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="756.0" y="130.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">生成</text>
<rect x="800" y="113" width="40" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="820.0" y="130.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">评审</text>
<text x="788" y="180.0" font-size="11" fill="#d97706" text-anchor="middle" font-weight="normal">不通过</text>
<text x="857" y="119.0" font-size="11" fill="#059669" text-anchor="middle" font-weight="normal">通过</text>
</svg>


|模式|适合的任务|代价|
|---|---|---|
|**顺序链**|步骤固定，有先后依赖|延迟逐步累加，一步出错整条链中断|
|**并行扇出**|子任务互相独立|需要汇总逻辑，结果可能冲突|
|**层级委托**|复杂度未知，需要动态拆解|嵌套深度和成本要设上限|
|**动态路由**|入口意图多样，一对多分发|路由准确率决定上限|
|**反馈循环**|质量要求高、可以迭代改进的生成任务|必须有退出条件|

- **混合使用**：典型组合是主流程用顺序链，子任务内部并行扇出，生成环节加反馈循环。
- **代码管主干**：主干流程用状态机或 DAG 写死，模型只在需要判断的节点参与。
- **两种补充模式**：辩论（多个 Agent 从不同角度论证，再由仲裁者裁决）和投票（多个 Agent 独立判断后取多数），用成倍的成本换取更少的单点偏差。
### 1.4 六种协作范式：同一任务的对比

**六种范式的差别在于缺陷怎么流回去修复：顺序流水线没有回路，停在 4/6；其余五种各有一条返工路径，最终都到 6/6。**

对比用的是同一个任务：实现质数判定 `is_prime(n)`，用 6 组单测 `[1, 2, 3, 9, 11, 12]` 验收。各范式的第一版代码都只通过 4 组，出错的是边界值 1 和 9。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 466" width="900" height="466" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="465" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="19" y="14" width="280" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="35" y="43.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">顺序流水线</text>
<rect x="239" y="26" width="46" height="24" rx="12" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="262" y="42.5" font-size="12.5" fill="#991b1b" text-anchor="middle" font-weight="bold">4/6</text>
<text x="159.0" y="200.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">没有回路，缺陷传不回编码</text>
<rect x="37" y="91" width="46" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="60.0" y="108.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">策划</text>
<line x1="85" y1="104" x2="101" y2="104" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="103" y="91" width="46" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="126.0" y="108.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">编码</text>
<line x1="151" y1="104" x2="167" y2="104" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="169" y="91" width="46" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="192.0" y="108.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">测试</text>
<line x1="217" y1="104" x2="233" y2="104" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="235" y="91" width="46" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="258.0" y="108.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">发布</text>
<path d="M192,120 Q159,164 126,121" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-linejoin="round" stroke-dasharray="4 3" marker-end="url(#e-red)"/>
<text x="159" y="164.1" font-size="11.5" fill="#dc2626" text-anchor="middle" font-weight="normal">× 禁止回环</text>
<rect x="310" y="14" width="280" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="326" y="43.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">中心调度</text>
<rect x="530" y="26" width="46" height="24" rx="12" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="553" y="42.5" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">6/6</text>
<text x="450.0" y="200.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">主控发现没全过，派编码返工</text>
<line x1="436" y1="91" x2="370" y2="133" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="450" y1="91" x2="450" y2="133" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="530" y1="133" x2="468" y2="91" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="426" y="62" width="48" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="79.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">主控</text>
<rect x="340" y="136" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="364.0" y="153.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">策划</text>
<rect x="426" y="136" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450.0" y="153.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">编码</text>
<rect x="512" y="136" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="536.0" y="153.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">测试</text>
<text x="457" y="119.0" font-size="11" fill="#d97706" text-anchor="start" font-weight="normal">返工</text>
<text x="511" y="111.0" font-size="11" fill="#d97706" text-anchor="start" font-weight="normal">未全过</text>
<rect x="601" y="14" width="280" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="617" y="43.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">对抗辩论</text>
<rect x="821" y="26" width="46" height="24" rx="12" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="844" y="42.5" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">6/6</text>
<text x="741.0" y="200.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">反方举反例，裁判两轮后定稿</text>
<line x1="679" y1="83" x2="803" y2="83" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="803" y1="95" x2="679" y2="95" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="653" y1="104" x2="714" y2="150" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="829" y1="104" x2="768" y2="150" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="629" y="76" width="48" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="653.0" y="93.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">正方</text>
<rect x="805" y="76" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="829.0" y="93.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">反方</text>
<rect x="717" y="142" width="48" height="26" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="741.0" y="159.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">裁判</text>
<text x="741" y="76.0" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">实现</text>
<text x="741" y="113.0" font-size="11" fill="#d97706" text-anchor="middle" font-weight="normal">反例 1、9</text>
<rect x="19" y="226" width="280" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="35" y="255.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">动态交接</text>
<rect x="239" y="238" width="46" height="24" rx="12" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="262" y="254.5" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">6/6</text>
<text x="159.0" y="412.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">控制权随事件转移，共交接 3 次</text>
<line x1="97" y1="297" x2="221" y2="297" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="237" y1="313" x2="186" y2="359" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="186" y1="373" x2="257" y2="313" stroke="#059669" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#e-green)"/>
<rect x="47" y="284" width="48" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="71.0" y="301.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">算法</text>
<rect x="223" y="284" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="247.0" y="301.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">测试</text>
<rect x="135" y="354" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="159.0" y="371.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">边界</text>
<rect x="41" y="354" width="64" height="26" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 3"/>
<text x="73" y="371.0" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">接口·待命</text>
<text x="159" y="290.0" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">① 交付</text>
<text x="203" y="336.0" font-size="11" fill="#d97706" text-anchor="end" font-weight="normal">② 边界错</text>
<text x="215" y="382.0" font-size="11" fill="#059669" text-anchor="start" font-weight="normal">③ 交回（推断）</text>
<rect x="310" y="226" width="280" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="326" y="255.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">层级组织</text>
<rect x="530" y="238" width="46" height="24" rx="12" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="553" y="254.5" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">6/6</text>
<text x="450.0" y="412.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">质检组退回研发组，组内返工后汇总</text>
<line x1="442" y1="295" x2="390" y2="311" stroke="#6b7280" stroke-width="1.2"/>
<line x1="458" y1="295" x2="510" y2="311" stroke="#6b7280" stroke-width="1.2"/>
<line x1="378" y1="339" x2="356" y2="357" stroke="#6b7280" stroke-width="1.2"/>
<line x1="394" y1="339" x2="416" y2="357" stroke="#6b7280" stroke-width="1.2"/>
<line x1="514" y1="339" x2="514" y2="357" stroke="#6b7280" stroke-width="1.2"/>
<line x1="488" y1="325" x2="412" y2="325" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="426" y="268" width="48" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="285.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">总控</text>
<rect x="362" y="312" width="48" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="386.0" y="329.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">研发组</text>
<rect x="490" y="312" width="48" height="26" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="514.0" y="329.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">质检组</text>
<rect x="330" y="358" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="354.0" y="375.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">核心</text>
<rect x="394" y="358" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="418.0" y="375.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">边界</text>
<rect x="490" y="358" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="514.0" y="375.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">单测</text>
<text x="450" y="320.0" font-size="11" fill="#d97706" text-anchor="middle" font-weight="normal">局部返工</text>
<rect x="601" y="226" width="280" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1"/>
<text x="617" y="255.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">共享黑板</text>
<rect x="821" y="238" width="46" height="24" rx="12" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="844" y="254.5" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">6/6</text>
<text x="741.0" y="412.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">Agent 不直连，缺陷经黑板传给修复者</text>
<line x1="667" y1="296" x2="689" y2="310" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="667" y1="352" x2="689" y2="338" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="815" y1="296" x2="793" y2="310" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="793" y1="338" x2="815" y2="352" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="691" y="296" width="100" height="56" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="741.0" y="318.5" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">黑板</text>
<text x="741.0" y="338.8" font-size="10.5" fill="#1f2937" text-anchor="middle" font-weight="normal">规格·代码·缺陷</text>
<rect x="617" y="278" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="641.0" y="295.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">策划</text>
<rect x="617" y="344" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="641.0" y="361.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">编码</text>
<rect x="817" y="278" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="841.0" y="295.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">测试</text>
<rect x="817" y="344" width="48" height="26" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="841.0" y="361.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">修复</text>
<line x1="19" y1="447" x2="51" y2="447" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="60" y="451.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">正常流转</text>
<line x1="150" y1="447" x2="182" y2="447" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="191" y="451.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">缺陷的返工路径</text>
<line x1="318" y1="447" x2="350" y2="447" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#e-red)"/>
<text x="359" y="451.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">被禁止的回路</text>
<text x="881" y="451.3" font-size="12" fill="#6b7280" text-anchor="end" font-weight="normal">右上角：最终通过的单测数（共 6 组）</text>
</svg>


|范式|结构|缺陷怎么被修复|最终结果|
|---|---|---|---|
|**顺序流水线**|策划 → 编码 → 测试 → 发布，单向传递，禁止回环|测试发现了缺陷，但没有路径传回编码|4/6|
|**中心调度**|主控根据全局状态决定下一步派给谁|主控看到首轮没全过，派编码返工|6/6|
|**对抗辩论**|正方给出实现，反方举反例，裁判裁决|反方举出反例 1 和 9，两轮后由裁判定稿|6/6|
|**动态交接**|控制权随运行时事件在 Agent 之间转移|测试报出边界错误，控制权交给边界 Agent；全程交接 3 次|6/6|
|**层级组织**|总控 → 研发组、质检组 → 核心、边界、单测|质检组把缺陷退回研发组，在组内返工，再向上汇总|6/6|
|**共享黑板**|Agent 之间不直接通信，都读写同一块黑板|测试把缺陷标记在黑板上，修复 Agent 看到后处理|6/6|

- **有回路才有修复**：顺序流水线最简单可控，但测出的问题传不回去，只适合不需要返工的流程。
- **回路放在哪里，决定返工成本**：中心调度每次返工都经过主控；层级组织把返工留在组内，不惊动上层；共享黑板把缺陷写成共享状态，谁能修谁领走。

## 2 角色分工与协作

**明确的角色定义让每个任务只有一个负责者，从而提高系统效率：先定义角色，再选拆分方式，最后用路由把任务分给对的角色。**

### 2.1 角色定义三要素

**一个角色由职责、输入输出、工具与权限三样东西定义，三者都要固定下来，角色之间不交叉。**

|要素|要求|例子（代码审查员）|
|---|---|---|
|**职责**|只做一件事，不与其他角色交叉|只指出问题、给修改建议，不动手改代码|
|**输入输出**|格式固定，程序可以校验|每条意见包含位置、严重级别、证据、修复建议|
|**工具与权限**|只给完成职责所需的最小集合|能读代码、能运行检查工具，没有写权限|

职责一旦交叉（比如审查员顺手改了代码），边界就模糊了，出了问题也分不清是谁的责任。

### 2.2 两种拆分方式：按职能与按阶段

**任务类型多样就按职能拆，流程固定就按阶段拆，两者可以嵌套。**

|对比项|按职能拆分|按阶段拆分|
|---|---|---|
|**结构**|路由器 → 搜索 / 计算 / 写作 Agent|理解 → 规划 → 执行 → 总结|
|**适合**|任务类型多样，彼此独立|流程固定，阶段之间依赖强|
|**优点**|每个 Agent 的提示词和工具集精简，可以单独优化和测试|流程清晰，状态线性传递|
|**风险**|路由一错全错；跨 Agent 共享状态困难|前一阶段出错会级联到后面；增加阶段要改整条链路|
|**例子**|客服系统：查询、投诉、咨询各一个 Agent|代码审查：理解 → 分析 → 修复建议 → 总结|

嵌套的做法是：整体按阶段拆，某个阶段内部再按职能拆。

### 2.3 任务分配：路由

**路由器（Router）决定任务交给哪个角色；三种方法按成本从低到高级联使用。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 940 250" width="940" height="250" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="939" height="249" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="48" width="80" height="56" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="60.0" y="81.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="normal">请求</text>
<rect x="150" y="48" width="150" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="225.0" y="71.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">规则路由</text>
<text x="225.0" y="91.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">关键词、正则 · 微秒级</text>
<rect x="380" y="48" width="150" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="455.0" y="71.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">分类器路由</text>
<text x="455.0" y="91.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">轻量分类模型 · 毫秒级</text>
<rect x="610" y="48" width="150" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="685.0" y="71.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">LLM 路由</text>
<text x="685.0" y="91.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">按能力描述选 · 百毫秒起</text>
<rect x="830" y="48" width="90" height="56" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="875.0" y="70.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">兜底 Agent</text>
<text x="875.0" y="91.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">或人工</text>
<line x1="100" y1="76.0" x2="148" y2="76.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="300" y1="76.0" x2="378" y2="76.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="339" y="68.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">未命中</text>
<line x1="530" y1="76.0" x2="608" y2="76.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="569" y="68.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">置信度低</text>
<line x1="760" y1="76.0" x2="828" y2="76.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="794" y="68.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">仍不确定</text>
<line x1="225" y1="104" x2="225" y2="174" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="234" y="145.3" font-size="12" fill="#059669" text-anchor="start" font-weight="normal">命中</text>
<line x1="455" y1="104" x2="455" y2="174" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="464" y="145.3" font-size="12" fill="#059669" text-anchor="start" font-weight="normal">置信度高</text>
<line x1="685" y1="104" x2="685" y2="174" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="694" y="145.3" font-size="12" fill="#059669" text-anchor="start" font-weight="normal">选出目标</text>
<rect x="150" y="176" width="610" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="455.0" y="197.0" font-size="14" fill="#065f46" text-anchor="middle" font-weight="bold">分发给目标 Agent</text>
<text x="455.0" y="217.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">附带：置信度、任务摘要、上下文切片、降级目标</text>
</svg>


| 层次         | 方法                     | 优势              | 局限                |
| ---------- | ---------------------- | --------------- | ----------------- |
| **规则路由**   | 关键词、正则、意图标签            | 几乎零延迟、零成本，规则可审计 | 新意图要手工加规则，覆盖不到就漏掉 |
| **分类器路由**  | 轻量分类模型，输出类别和置信度        | 毫秒级，意图类型多也能处理   | 需要标注数据            |
| **LLM 路由** | 把各子 Agent 的能力描述交给大模型选择 | 能理解语义，能处理没见过的意图 | 慢、有成本，可能过度推理而分错   |

路由出错有四种常见情况：

|失败模式|表现|对策|
|---|---|---|
|**意图重叠**|两个子 Agent 都能处理，分发结果不稳定|定优先级，写清各自的能力边界|
|**意图漂移**|用户中途换了话题，仍沿用首轮的路由结果|每一轮都重新路由|
|**置信度盲区**|分类器给出不高不低的分数|设阈值，低于阈值交给 LLM 路由或人工|
|**路由循环**|A 转给 B，B 又转回 A|记录转交次数，超限强制升级|

## 3 主从 Agent 模式

**主从模式由主 Agent 负责规划和汇总、子 Agent 负责执行，适合有明确层次结构的复杂任务；它的核心价值是上下文隔离。**
### 3.1 核心价值：上下文隔离

**主 Agent 和子 Agent 各自维护独立的上下文，只有任务说明和结论摘要越过边界。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 312" width="900" height="312" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="311" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="87.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">主 Agent 上下文</text>
<text x="24" y="249.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">子 Agent 上下文</text>
<rect x="160" y="60" width="90" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="205.0" y="86.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">系统指令</text>
<rect x="258" y="60" width="90" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="303.0" y="86.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">用户任务</text>
<rect x="356" y="60" width="90" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="401.0" y="86.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">规划结果</text>
<rect x="454" y="60" width="150" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="529.0" y="86.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">子 Agent 1 的结论</text>
<rect x="612" y="60" width="150" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="687.0" y="86.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">子 Agent 2 的结论</text>
<rect x="160" y="222" width="90" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="205.0" y="248.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">系统指令</text>
<rect x="258" y="222" width="100" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="308.0" y="248.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">子任务描述</text>
<rect x="366" y="222" width="84" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="408.0" y="248.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">工具调用 1</text>
<rect x="458" y="222" width="84" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="500.0" y="248.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">工具返回 1</text>
<rect x="550" y="222" width="84" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="592.0" y="248.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">工具调用 2</text>
<rect x="642" y="222" width="84" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="684.0" y="248.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">工具返回 2</text>
<rect x="734" y="222" width="36" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="752.0" y="248.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">…</text>
<rect x="778" y="222" width="96" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="826.0" y="248.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">结论摘要</text>
<line x1="24" y1="160" x2="876" y2="160" stroke="#6b7280" stroke-width="1.2" stroke-dasharray="5 5"/>
<text x="876" y="152.3" font-size="12" fill="#6b7280" text-anchor="end" font-weight="normal">上下文边界</text>
<path d="M401,104 L401,142 L308,142 L308,220" fill="none" stroke="#2563eb" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-blue)"/>
<text x="296" y="200.5" font-size="12.5" fill="#2563eb" text-anchor="end" font-weight="normal">下发：子任务 + 必要上下文</text>
<path d="M826,222 L826,180 L529,180 L529,106" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="541" y="140.5" font-size="12.5" fill="#059669" text-anchor="start" font-weight="normal">回传：只有结论摘要</text>
<path d="M366,274 L366,280 L770,280 L770,274" fill="none" stroke="#d97706" stroke-width="1.2" stroke-linejoin="round"/>
<text x="568" y="300.5" font-size="12.5" fill="#78350f" text-anchor="middle" font-weight="normal">工具调用与返回留在这里，主 Agent 看不到</text>
</svg>


主 Agent 直接调 10 次工具，10 组调用和返回全部留在它的上下文里；交给子 Agent，主 Agent 的上下文只增加一段结论摘要。这和操作系统里“子进程干脏活，父进程只看结果”是同一个思路。

### 3.2 何时启用子 Agent

**判断标准不是工具调用多不多，而是中间结果对主任务有没有用。** 子 Agent 有启动开销（系统提示词和任务说明），所以按任务特征分三档：

| 任务特征            | 做法                  | 原因                  |
| --------------- | ------------------- | ------------------- |
| 工具调用少，结果主任务直接要用 | 主 Agent 直接调用        | 不值得付启动开销            |
| 调用多，但流程固定       | 预先编排成一条工具链          | 不需要模型推理             |
| 调用多，且每一步需要判断    | 启动子 Agent，只给必要的任务说明 | 中间结果留在子 Agent 的上下文里 |

### 3.3 主从之间的通信

**主 Agent 下发任务说明，子 Agent 回传结论摘要；长任务的进度同步以推为主、以拉为辅。**

|方向|传递内容|要求|
|---|---|---|
|**主 → 子**|子任务描述、必要的上下文、约束、验收标准|只给完成子任务需要的信息，不传完整对话历史|
|**子 → 主**|执行结论、关键数据、失败原因|格式统一，主 Agent 可以直接解析|

|同步方式|时机|
|---|---|
|**推**（子 Agent 主动上报）|任务开始、阶段完成、被阻塞、完成、失败|
|**拉**（主 Agent 主动查询）|超过预期时间没收到上报、用户询问进度、需求中途变化|

- **去重与排序**：上报可能重复或乱序，每条消息带任务 ID 和递增序号。
- **拆分粒度**：任务拆得太粗，难以并行，也难定位失败；拆得太细，通信和上下文噪声增加。

### 3.4 多层主从

**任务更复杂时，主从关系可以叠成三层，每层只决定一个粒度的问题。**

|层级|职责|决定什么|
|---|---|---|
|**顶层（Root）**|识别意图、分发任务、处理全局异常|谁来做|
|**中间层（Main，另配一个兜底 Agent）**|拆解子任务、汇总结果|怎么做|
|**底层（Sub-Agent）**|执行单一能力，如检索、调用接口|做的细节|

- **降级**：中间层执行失败（超时、报错、置信度低）时，顶层改派兜底 Agent。
- **跨层直调**：简单任务可以由顶层直接调用底层，传过去的是一份结构化的上下文包（意图、约束、会话摘要、追踪 ID），不是共享的全局变量。
- **层数不求多**：流程短、Agent 少时先合并，复杂度上来再拆。

## 4 通信协议：A2A 和 MCP

**MCP 和 A2A 分别是工具接入和 Agent 通信的标准协议；协议只规定怎么传，传什么还要靠结构化的消息契约。**

### 4.1 两个协议的分工

**MCP 管 Agent 到工具的垂直连接，A2A 管 Agent 到 Agent 的水平协作，两者可以同时使用。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 326" width="900" height="326" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="325" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="110" y="52" width="160" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="190.0" y="83.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Agent A</text>
<line x1="148" y1="104" x2="148" y2="204" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="110" y="206" width="76" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="148.0" y="230.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">数据库</text>
<line x1="232" y1="104" x2="232" y2="204" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="194" y="206" width="76" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="232.0" y="230.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">搜索引擎</text>
<text x="190" y="162.7" font-size="13" fill="#d97706" text-anchor="middle" font-weight="bold">MCP</text>
<rect x="370" y="52" width="160" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450.0" y="83.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Agent B</text>
<line x1="408" y1="104" x2="408" y2="204" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="370" y="206" width="76" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="408.0" y="230.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">文件系统</text>
<line x1="492" y1="104" x2="492" y2="204" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="454" y="206" width="76" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="492.0" y="230.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">代码执行</text>
<text x="450" y="162.7" font-size="13" fill="#d97706" text-anchor="middle" font-weight="bold">MCP</text>
<rect x="630" y="52" width="160" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="710.0" y="83.0" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Agent C</text>
<line x1="668" y1="104" x2="668" y2="204" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="630" y="206" width="76" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="668.0" y="230.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">业务 API</text>
<line x1="752" y1="104" x2="752" y2="204" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="714" y="206" width="76" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="752.0" y="230.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">知识库</text>
<text x="710" y="162.7" font-size="13" fill="#d97706" text-anchor="middle" font-weight="bold">MCP</text>
<line x1="273" y1="78.0" x2="367" y2="78.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)" marker-start="url(#s-blue)"/>
<text x="320.0" y="69.7" font-size="13" fill="#2563eb" text-anchor="middle" font-weight="bold">A2A</text>
<line x1="533" y1="78.0" x2="627" y2="78.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)" marker-start="url(#s-blue)"/>
<text x="580.0" y="69.7" font-size="13" fill="#2563eb" text-anchor="middle" font-weight="bold">A2A</text>
<line x1="110" y1="278" x2="142" y2="278" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)" marker-start="url(#s-blue)"/>
<text x="154" y="282.5" font-size="12.5" fill="#1f2937" text-anchor="start" font-weight="normal">A2A（水平）：Agent 之间委托任务、回传结果、同步状态</text>
<line x1="110" y1="302" x2="142" y2="302" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="154" y="306.5" font-size="12.5" fill="#1f2937" text-anchor="start" font-weight="normal">MCP（垂直）：Agent 发现并调用自己需要的工具和资源</text>
</svg>


|协议|连接的双方|解决的问题|类比|
|---|---|---|---|
|**MCP（Model Context Protocol）**|Agent 与工具、资源|Agent 怎么发现和调用外部能力|USB 接口：让电脑能接各种外设|
|**A2A（Agent-to-Agent）**|Agent 与 Agent|Agent 之间怎么互相发现、委托任务、同步状态|HTTP：让不同服务能互相调用|

A2A 靠两样东西实现跨产品互通：**Agent Card**（一份公开的能力声明，说明能做什么、如何鉴权）和 **Task 生命周期**（已提交 → 处理中 → 需要补充输入 → 完成，支持长时间运行的异步任务）。

### 4.2 消息内容

**Agent 之间传结论和约束，不传过程和原始数据。** 传多了，下游的上下文被污染；传少了，下游丢失关键约束。

|类别|传|不传|
|---|---|---|
|**结论**|得到的关键结果|得到结果的中间过程|
|**约束**|用户的硬性要求|上游如何验证这些约束|
|**状态**|当前进度和待办事项|已完成步骤的详细日志|
|**错误**|“方案 A 不可行”这样的结论|完整的错误堆栈|

- **结构化**：消息采用带版本的固定格式，由编排层校验必填字段；自由文本不能直接成为共享事实。
- **逐跳压缩**：链路超过三跳时，每一跳做一次摘要，防止上下文越传越长。

### 4.3 交接（Handoff）

**交接是把任务连同状态移交给另一个 Agent，难点在状态传递，做法是用固定结构的交接摘要。**

|难点|要回答的问题|特点|
|---|---|---|
|**路由**|交给谁|最显眼，也最好解决|
|**权限边界**|对方有没有权限处理|重要，但设计时就能确定|
|**状态传递**|对方需要知道什么|最隐蔽：全量传历史会污染对方，只传最后一条消息又会丢约束|

|摘要字段|含义|示例（客服 Agent 转给售后 Agent）|
|---|---|---|
|**任务目标**|要完成什么|为用户办理订单退款|
|**约束**|必须遵守的条件|只退未发货的商品，款项原路退回|
|**已完成步骤**|不需要重做的部分|已核实订单号和发货状态|
|**未完成步骤**|接手后要做的事|发起退款，通知用户|
|**交接原因**|为什么转交|进入退款环节，需要售后权限|

摘要与实际状态（代码提交、工具结果）不一致时，以可验证的实际状态为准。
### 4.4 可信通信

**跨组织的 Agent 不在同一个可信域内，通信要按零信任设计。**

|要求|做法|
|---|---|
|**身份认证**|通信前互相验证对方身份|
|**消息完整性**|消息带签名，接收方可验证来源且未被篡改|
|**授权**|按能力范围授权，调用前检查对方是否有权请求|
|**防注入**|把对方发来的内容当作不可信输入处理|
|**审计**|记录谁在什么时候向谁发了什么|
|**信任不传递**|A 信任 B、B 信任 C，不代表 A 信任 C|

## 5 共享状态与记忆

**共享状态集中存放并按字段授权，记忆分层且只共享结论，并发冲突优先靠隔离规避。**

### 5.1 黑板模式

**黑板模式（Blackboard Pattern）把共享状态放在一处，并限定谁能写哪一部分。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 350" width="900" height="350" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="349" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="300" y="36" width="300" height="222" rx="8" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.4"/>
<text x="450" y="65.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">黑板：本次任务的共享状态</text>
<rect x="318" y="80" width="264" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="332" y="106.7" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="normal" font-family="'SF Mono', Menlo, Consolas, 'Courier New', monospace">code_output</text>
<text x="568" y="106.3" font-size="12" fill="#1e3a8a" text-anchor="end" font-weight="normal" font-family="'SF Mono', Menlo, Consolas, 'Courier New', monospace">v7</text>
<rect x="318" y="134" width="264" height="44" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="332" y="160.7" font-size="13" fill="#78350f" text-anchor="start" font-weight="normal" font-family="'SF Mono', Menlo, Consolas, 'Courier New', monospace">review_comments</text>
<text x="568" y="160.3" font-size="12" fill="#78350f" text-anchor="end" font-weight="normal" font-family="'SF Mono', Menlo, Consolas, 'Courier New', monospace">v4</text>
<rect x="318" y="188" width="264" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="332" y="214.7" font-size="13" fill="#065f46" text-anchor="start" font-weight="normal" font-family="'SF Mono', Menlo, Consolas, 'Courier New', monospace">final_output</text>
<text x="568" y="214.3" font-size="12" fill="#065f46" text-anchor="end" font-weight="normal" font-family="'SF Mono', Menlo, Consolas, 'Courier New', monospace">v1</text>
<rect x="50" y="76" width="140" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="120.0" y="106.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">程序员 Agent</text>
<line x1="190" y1="102" x2="316" y2="102" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="253" y="94.3" font-size="12" fill="#2563eb" text-anchor="middle" font-weight="normal">写入</text>
<rect x="710" y="103" width="140" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="780.0" y="133.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">审查员 Agent</text>
<line x1="582" y1="102" x2="708" y2="119" stroke="#6b7280" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-gray)"/>
<text x="646" y="98.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">变更事件</text>
<line x1="710" y1="141" x2="584" y2="156" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="650" y="172.3" font-size="12" fill="#d97706" text-anchor="middle" font-weight="normal">写入</text>
<rect x="380" y="292" width="140" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="450.0" y="318.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">编排者</text>
<line x1="450" y1="292" x2="450" y2="260" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="462" y="281.3" font-size="12" fill="#059669" text-anchor="start" font-weight="normal">读取各字段，写入最终结果</text>
<text x="50" y="194.5" font-size="12.5" fill="#6b7280" text-anchor="start" font-weight="normal">① 每个 Agent 只写自己负责的字段</text>
<text x="50" y="218.5" font-size="12.5" fill="#6b7280" text-anchor="start" font-weight="normal">② 字段更新后通知订阅者，不轮询</text>
<text x="50" y="242.5" font-size="12.5" fill="#6b7280" text-anchor="start" font-weight="normal">③ 写入前比对版本号，防止覆盖</text>
</svg>


|设计点|做法|防止的问题|
|---|---|---|
|**集中存储**|任务的进度、中间结果、关键决策放在同一处；每次运行用独立的命名空间|状态散落，不同任务之间串扰|
|**字段级写权限**|每个 Agent 只能写自己负责的字段|互相覆盖|
|**事件驱动**|字段更新后通知订阅它的 Agent|空轮询|
|**版本号**|关键字段带版本号，写入时做乐观锁检查|并发写入丢失更新|

### 5.2 记忆分层

**记忆分全局、任务组、私有三层；共享区只放结论和事实并标注来源，推理过程和工具原始返回留在私有区。**

|层次|谁能访问|存放的内容|
|---|---|---|
|**全局共享**|所有 Agent 可读，只有特定角色可写|用户画像、系统规则|
|**任务组共享**|同一任务的 Agent 可读写|中间结论、协作状态|
|**私有**|单个 Agent 独占|推理过程、工具的原始返回|

分层是两个极端之间的平衡：全部共享会造成上下文污染，A 的中间推理被 B 当成事实；完全独立会造成信息孤岛，Agent 之间重复劳动。

### 5.3 并发冲突

**处理并发冲突的优先顺序是：先隔离，其次检测，最后才加锁。** Agent 的操作是语义级的（比如“修改第 3 段”），执行时间也长，冲突不能靠“后写覆盖”解决。

|策略|做法|适用场景|
|---|---|---|
|**状态分片**|每个 Agent 只写自己的命名空间，最后由编排者合并|首选，从设计上消除竞争|
|**隔离后合并**|每个 Agent 在独立副本（如 Git worktree）上工作，完成后合并，冲突由编排者裁决|多个 Agent 修改同一批文件|
|**乐观锁**|写入时带版本号；版本变了就重新读取、重新决策后再写|同一条数据库记录，冲突较少|
|**悲观锁**|对共享字段加锁|多个 Agent 必须写同一字段；并行会退化成串行|

如果两个 Agent 经常要写同一个字段，通常说明任务拆分有问题。

## 6 可靠性保障

**多 Agent 系统本质上是分布式系统：循环要有上限，冲突要有仲裁，故障要能恢复。**

### 6.1 防止失控

**失控现象都能在分布式系统里找到对应；预防靠设计，兜底靠写在编排层、Agent 自己改不了的硬上限。**

|现象|相当于|预防|兜底|
|---|---|---|---|
|**踢皮球**：任务在 Agent 之间转来转去|活锁|路由前置，写清能力边界，设兜底 Agent|转交次数上限|
|**递归对话**：A 请求 B，B 又反过来问 A|死锁|禁止向请求方反向提问，调用链查环|调用深度上限|
|**评审震荡**：生成方和评审方互相否定|无法达成共识|每一轮必须提出新证据或新论点|两三轮后强制仲裁|
|**流程跑不完**|任务挂起|用状态机限定合法的流转|全局超时，输出当前最优结果|

### 6.2 冲突仲裁

**结论冲突不能简单地“以谁为准”，要先分类再裁决。**

|冲突类型|特征|处理|
|---|---|---|
|**事实性冲突**|校验方有外部证据|以证据为准，推理方重做|
|**逻辑性冲突**|推理链有漏洞|推理方补全步骤，校验方再验|
|**不确定性冲突**|双方都说得通|交给仲裁者（更强的模型或规则引擎）或人工|

多个评审结果汇总时，按下面的顺序处理：

|步骤|做法|
|---|---|
|**1 去重**|按问题位置和根因合并重复意见|
|**2 规则排序**|按固定优先级排：合规与高危安全问题先于正确性，正确性先于风格|
|**3 模型仲裁**|规则判不了的语义冲突才交给模型|
|**4 人工复核**|低置信度的冲突转人工，并保留少数意见|

### 6.3 规模化运行

**Agent 数量和并发上去之后，靠并发预算和背压防止系统被拖垮，靠持久化状态保证崩溃后可恢复。**

|问题|机制|要点|
|---|---|---|
|**某类资源被耗尽**|分层并发预算|租户、任务、节点三级限额；上限取模型配额、计算资源、工具连接数里最紧的那个|
|**下游过载**|背压|监控队列深度、等待时间、延迟和配额；依次推迟低优先级任务、减少并行扇出、换轻量模型、拒绝新任务|
|**任务派错**|能力拒绝加有限重路由|子 Agent 尽早以结构化方式拒绝；最多重派一次，再失败走兜底或人工|
|**调度器崩溃**|持久化任务账本和检查点|任务状态不放在进程内存里，重启后从最近的检查点继续|
|**执行者失联**|租约与心跳|租约过期后，任务才可以被重新领取|
|**重放造成重复副作用**|幂等键|“至少一次”调度加幂等操作，得到业务上的一次效果|
|**旧执行者迟到回写**|递增令牌（fencing token）|拒绝持有过期令牌的写入|
|**无限重试**|重试预算和死信队列|区分瞬时错误与永久错误，超限转入死信队列|

Agent 的数量本身也要治理：

|环节|做法|
|---|---|
|**登记**|维护能力注册表，记录负责人、版本、输入输出格式、工具权限|
|**新增**|先复用已有能力；确需新增时，经过离线评测和小流量验证再上线|
|**下线**|先停止接收新任务，排空在途任务，再删除路由，并保留可回滚的版本|

## 参考资料

1. Jimmy Song，[《多智能体协同深度指南（LangGraph、AutoGen、CrewAI 等）》](https://jimmysong.io/zh/book/ai-handbook/agent/multi-agent/)
2. [Model Context Protocol 官方文档](https://modelcontextprotocol.io/)
3. [Agent2Agent (A2A) Protocol 规范](https://a2a-protocol.org/latest/specification/)
4. [OpenAI Agents SDK 文档：Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
5. [LangGraph 文档：Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
6. [Git 文档：git-worktree](https://git-scm.com/docs/git-worktree)
7. Onefly，《Agent 面试 800 问》
