---
{"dg-publish":true,"permalink":"/技术/AI/RAG/4 RAG-进阶架构/","tags":["RAG"],"dgShowToc":true,"dg-note-properties":{"tags":["RAG"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 544" width="900" height="544" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d1d5db"/></marker><marker id="s-dim" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d1d5db"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="543" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">RAG 与检索系统</text>
<line x1="450" y1="56" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="72" width="860" height="50" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="91.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">基础与适用边界</text>
<text x="450.0" y="112.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">先检索证据再作答 · 与微调、长上下文、搜索、数据库各有分工</text>
<rect x="20" y="138" width="304" height="152" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="159.7" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">离线建库：文档分块与向量索引</text>
<rect x="32" y="172" width="130" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="97.0" y="196.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">文档处理与分块</text>
<text x="97.0" y="220.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">解析 · 结构切分</text>
<text x="97.0" y="239.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">块大小 · 父子索引</text>
<text x="97.0" y="258.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">元数据</text>
<rect x="182" y="172" width="130" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="247.0" y="196.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">向量化与向量索引</text>
<text x="247.0" y="220.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">Embedding 选型</text>
<text x="247.0" y="239.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">HNSW · IVF</text>
<text x="247.0" y="258.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">带过滤的检索</text>
<line x1="162" y1="225" x2="180" y2="225" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<rect x="360" y="138" width="520" height="152" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="374" y="159.7" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">在线问答：召回、重排与生成</text>
<rect x="372" y="172" width="152" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="448.0" y="196.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">查询理解与多路召回</text>
<text x="448.0" y="220.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">改写 · 分解 · 路由</text>
<text x="448.0" y="239.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">向量 + BM25</text>
<text x="448.0" y="258.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">RRF 融合</text>
<rect x="544" y="172" width="152" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="620.0" y="196.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">重排与截断</text>
<text x="620.0" y="220.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">交叉编码器重排</text>
<text x="620.0" y="239.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">三层 K 值</text>
<text x="620.0" y="258.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">MMR 去重复</text>
<rect x="716" y="172" width="152" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="792.0" y="196.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">上下文组装与生成</text>
<text x="792.0" y="220.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">证据治理 · 压缩排序</text>
<text x="792.0" y="239.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">注入防护</text>
<text x="792.0" y="258.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">引用与拒答</text>
<line x1="524" y1="225" x2="542" y2="225" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<line x1="696" y1="225" x2="714" y2="225" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<line x1="324" y1="225" x2="358" y2="225" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<text x="341" y="215.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">索引</text>
<rect x="20" y="306" width="860" height="112" rx="8" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="34" y="327.7" font-size="13" fill="#78350f" text-anchor="start" font-weight="bold">进阶架构</text>
<text x="866" y="327.1" font-size="11.5" fill="#78350f" text-anchor="end" font-weight="bold">本篇</text>
<rect x="32" y="340" width="200" height="66" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
<text x="132.0" y="364.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">1 演进路线与适用条件</text>
<text x="132.0" y="388.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">从 Naive 到 Agentic</text>
<rect x="244" y="340" width="200" height="66" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
<text x="344.0" y="364.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">2 Agent 迭代检索</text>
<text x="344.0" y="388.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">Agentic RAG · Deep Research</text>
<rect x="456" y="340" width="200" height="66" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
<text x="556.0" y="364.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">3 图结构检索</text>
<text x="556.0" y="388.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">GraphRAG · 图谱的构建与维护</text>
<rect x="668" y="340" width="200" height="66" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
<text x="768.0" y="364.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">4 多模态与结构化数据</text>
<text x="768.0" y="388.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">多模态检索 · Text2SQL</text>
<rect x="20" y="434" width="860" height="94" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="455.7" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">评测与运维</text>
<rect x="32" y="466" width="410" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="237" y="485.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">评测与排查</text>
<text x="237" y="506.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">检索与生成分开评 · 候选池 → 排名 → 上下文 → 生成</text>
<rect x="458" y="466" width="410" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="663" y="485.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">知识库更新与运维</text>
<text x="663" y="506.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">别名切换 · 快照读 · 权限在召回前过滤 · 性能与成本</text>
</svg>


|章节|说明|
|---|---|
|**1 演进路线与适用条件**|单次检索的前提不成立时往三个方向扩展；三者都更贵、更慢、更难排查，只对固定管线答不好的问题启用。|
|**2 Agent 迭代检索**|让模型决定要不要查、查什么、够不够：检索循环要有质量门控和上限，多跳问题再加规划、汇总和引用核对。|
|**3 图结构检索**|把实体和关系建成图，用来回答跨文档关联和全局性问题；代价是建图的 LLM 调用和长期的图谱维护。|
|**4 多模态与结构化数据**|图片和文档页转成文字或直接做多模态向量后进入检索；统计、排序和聚合翻译成 SQL 交给数据库。|

## 1 演进路线与适用条件

**固定管线默认一个问题检索一次、答案就在某几个块里；这个前提不成立时，往三个方向扩展：让 Agent 迭代检索，把实体和关系建成图，把图片和表格纳入检索。三个方向都比固定管线贵、慢、难排查，所以只对评测集上确认单次检索答不好的那类问题启用，其余问题仍走固定管线。**

文中的例子都来自同一个场景：一家公司的内部知识库助手。语料有三类：《差旅报销制度》（PDF，分 2023 版和 2025 版，有各级别、各城市住宿标准的大表格，2025 版的附录只对正式员工可见）、产品技术文档（Markdown，有代码块和错误码表）、客服 FAQ（每天更新）。用到的问题：

|编号|问题|考验什么|
|---|---|---|
|**Q1**|“一线城市出差住宿每晚能报多少？”|表格检索、精确数字、新旧版本|
|**Q2**|“E1042 报错怎么处理？”|字面精确匹配、代码块|
|**Q3**|上一句在聊差旅，接着问“那高铁呢？”|多轮指代、查询改写|
|**Q4**|“2025 版差旅制度比 2023 版改了什么？”|查询分解、多跳、版本对比|
|**Q5**|“今年各项制度整体上收紧了哪些方面？”|面向整个语料的全局性问题|

从 Naive、Advanced 到 Modular，再到 Agentic，检索技术是一层层叠加的，真正变的是“谁决定检索什么、检索几次”：从没有决策，到开发者写死的管线，到在预设分支里选路的路由器，最后是运行时的模型。RAG 出自 Lewis 等人 2020 年的论文；Naive、Advanced、Modular 三个名字是 Gao 等人 2023 年的综述归纳的；Agentic RAG 是之后流行起来的叫法。

|阶段|流程|谁决定检索|典型做法|适合什么|
|---|---|---|---|---|
|**Naive RAG**|问题 → 向量检索 top-k → 拼进提示词 → 生成|没有决策，每个问题都查一次|固定长度切分，单路向量检索|原型验证；答案集中在一两个块里的问题|
|**Advanced RAG**|检索前后各加几步：改写 → 混合检索（向量加关键词）→ 重排 → 压缩 → 生成|开发者，步骤和顺序事先写死|查询改写、混合检索、重排、父子索引|多数生产问答，如 Q1、Q2、Q3|
|**Modular RAG**|路由、检索、重排、生成拆成可替换的模块，不同问题走不同分支|路由器，在预设的分支里选|意图路由；向量、BM25、图、SQL 多种检索器|一个入口要接多种类型的问题|
|**Agentic RAG**|检索变成循环：判断 → 检索 → 评估 → 再查或作答|模型，运行时决定查不查、查什么、够不够|检索做成工具，质量门控，多轮迭代|多跳、要整合多个来源的问题，如 Q4|

后一个阶段把前一个当组件用：Agentic RAG 每一轮调用的，仍是带混合检索和重排的那条管线。

## 2 Agent 迭代检索

**单次检索答不了的问题，交给模型自己决定要不要查、查什么、查到的够不够。Agentic RAG 是带质量门控和上限的检索循环，RAG 在其中是一个按需调用的工具；多跳问题和 Deep Research 在循环之上再加规划、汇总和引用核对。**

### 2.1 Agentic RAG

**Agentic RAG 把“要不要检索”和“检索到的够不够”交给模型判断。补充检索之前先过质量门控，不够就换一种查法，而不是原样再查一次；整个循环必须有上限和兜底。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 264" width="900" height="264" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="263" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="24" y="64" width="96" height="50" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="72.0" y="93.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">用户问题</text>
<rect x="160" y="64" width="136" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="228.0" y="83.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">要不要检索？</text>
<text x="228.0" y="104.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">模型判断</text>
<rect x="340" y="64" width="120" height="50" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="400.0" y="83.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">检索</text>
<text x="400.0" y="104.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">调用检索工具</text>
<rect x="504" y="64" width="156" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="582.0" y="83.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">质量门控</text>
<text x="582.0" y="104.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">相关 · 覆盖 · 不矛盾</text>
<rect x="724" y="64" width="152" height="50" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="800.0" y="83.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">生成回答</text>
<text x="800.0" y="104.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">每个结论带引用</text>
<line x1="120" y1="89.0" x2="160" y2="89.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="296" y1="89.0" x2="340" y2="89.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="318" y="81.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">要</text>
<line x1="460" y1="89.0" x2="504" y2="89.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="660" y1="89.0" x2="724" y2="89.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="692" y="81.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">够</text>
<path d="M228,64 V36 H800 V64" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-gray)"/>
<text x="514" y="27.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">不用检索，直接作答</text>
<line x1="582" y1="114" x2="582" y2="164" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="590" y="143.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">不够</text>
<rect x="504" y="164" width="156" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="582.0" y="183.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">到循环上限了吗？</text>
<text x="582.0" y="204.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">次数 · Token · 时间</text>
<line x1="660" y1="189" x2="724" y2="189" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<text x="692" y="181.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">到了</text>
<rect x="724" y="156" width="152" height="66" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="800" y="177.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="bold">兜底</text>
<text x="800" y="197.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">用已有证据作答并标缺口</text>
<text x="800" y="214.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">或拒答</text>
<line x1="504" y1="189" x2="460" y2="189" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="482" y="181.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">没到</text>
<rect x="24" y="156" width="436" height="92" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="40" y="180.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">换策略</text>
<text x="90" y="179.8" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">不是原样重试</text>
<rect x="38" y="196" width="96" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="86.0" y="219.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">改写查询</text>
<rect x="142" y="196" width="96" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="190.0" y="219.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">换检索器</text>
<rect x="246" y="196" width="96" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="294.0" y="219.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">拆成子问题</text>
<rect x="350" y="196" width="96" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="398.0" y="219.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">扩大范围</text>
<line x1="400" y1="156" x2="400" y2="114" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="392" y="140.3" font-size="12" fill="#6b7280" text-anchor="end" font-weight="normal">再检索</text>
</svg>


|对比项|固定管线|Agentic RAG|例子|
|---|---|---|---|
|**是否检索**|每个问题都查|模型先判断，闲聊直接答|“谢谢”不触发检索|
|**检索次数**|一次|多轮，看结果质量决定是否继续|Q4 要查三轮|
|**查询怎么来**|用户原话，或按规则改写|根据已拿到的证据现写|第二轮的查询带上第一轮查到的章节名|
|**结果评估**|没有，查到什么用什么|过质量门控，不合格就换策略|只召回 2023 版时补查 2025 版|
|**检索工具**|一条固定链路|在向量、BM25、图、SQL、外部搜索之间选|Q2 改用 BM25 查 `E1042`|
|**延迟和成本**|低，可预期|每多一轮就多一次检索和模型调用|—|

**质量门控（quality gate）** 检查相关性、覆盖度、是否自相矛盾，再加一道模型自判。重排分数做硬指标，模型自判补语义上的不足；分数阈值用标注过的问题在自己的数据上定。

|检查项|怎么查|不合格的信号|例子|
|---|---|---|---|
|**相关性**|看重排后的最高分和候选数量|最高分低于阈值，或候选太少|Q2 的结果里没有一块含 `E1042`|
|**覆盖度**|问题里的关键实体、时间、数值，证据里是否都有|核心实体一个都没命中|Q4 的证据只有 2025 版，没有 2023 版|
|**是否自相矛盾**|证据对同一事实的说法是否一致|同一项出现两个不同的值|Q1 召回了新旧两版住宿标准，数字不同|
|**模型自判**|让模型回答“只凭这些证据能不能答”，并说出缺什么|输出“信息不足”和缺口|Q3 缺高铁座位等级的规定|

不合格就换策略：同样的查询和检索器再跑一次，结果不会变。

|策略|做法|为什么能查到新内容|例子|
|---|---|---|---|
|**改写查询**|换表述、补上下文，生成两三个不同的查询|绕开用户用词和文档用词的差异|“能报多少” → “住宿费 报销标准 上限”|
|**换检索器**|向量检索换成 BM25，或反过来|两种检索漏掉的东西不同|Q2 改用 BM25 精确匹配 `E1042`|
|**拆成子问题**|把复合问题拆开，分别检索|每个子查询更聚焦|Q4 拆成按章节逐条对比|
|**扩大范围**|放宽时间、来源等过滤条件，多取一些，或去查知识库以外的来源|候选池变大|去掉“只查制度类文档”的限制，把 FAQ 也纳入|

- **循环上限**：次数、Token、时间三种预算，任何一种用尽就停；补充检索一般限 2～3 轮（经验值，需实测）。
- **兜底**：能答的部分带着已有证据回答，并说明哪部分没查到；证据完全不支持就拒答，不让模型用自己记住的知识补事实。
- **用在哪**：简单问题走固定管线，复杂问题才进循环。先把召回和重排做好，Agent 层的判断只是最后一道防线。

几种有代表性的实现，差别在“谁来做质量判断”：

|方案|谁来判断|判断结果|判断之后|
|---|---|---|---|
|**Self-RAG**|生成模型自己；模型经过训练，会输出**反思标记（reflection tokens）**|要不要检索；检索到的段落和自己的输出是否合格|按需检索，边生成边自评|
|**CRAG**|微调过的 T5-large 检索评估器，给每个“问题—文档”对打分，再按上下两个阈值汇总|Correct、Incorrect、Ambiguous 三类|Correct：把检索内容拆开、过滤、重组；Incorrect：丢弃并转网络搜索；Ambiguous：两者都用|
|**LangGraph 官方 Agentic RAG 教程**|挂在检索节点之后的条件边函数 `grade_documents`（不是独立节点），由 LLM 用结构化输出给 yes 或 no|相关、不相关|yes 进 `generate_answer` 后结束；no 进 `rewrite_question`，改写后回到起点。教程代码没有设循环上限|
|**工程里常见的组合**|重排分数加 LLM 自判|够、不够，以及缺什么|换策略；到上限就兜底|

Self-RAG 和 CRAG 都靠训练出来的模型，只改提示词复现不了。Singh 等人 2025 年的综述把 Agentic RAG 概括为在 RAG 流水线里嵌入自主 Agent，用到反思、规划、工具使用和多 Agent 协作。

### 2.2 RAG 在 Agent 里的角色

**对 Agent 来说，RAG 是一个按需调用的检索工具：什么时候调，由模型根据工具描述判断；返回的是带来源和分数的结构化结果；这些结果和记忆、其他工具的输出共用同一个上下文预算。**

接入方式有三种，生产里常混用：

|接法|怎么触发|适合|例子|
|---|---|---|---|
|**按需调用的工具**|模型判断需要时才调用|开放式任务，不是每个问题都要查资料|闲聊直接答，问到 Q1 才检索|
|**每轮自动注入**|每个问题都先检索，不经模型判断|垂直问答，几乎每问都要查|只回答客服 FAQ 的机器人|
|**强制的前置步骤**|没有证据就不允许作答|结论必须有据可查|涉及报销金额的回答，如 Q1|

当工具用时，工具描述决定模型什么时候调用、怎么填参数，要先写清边界：

```text
名称：search_kb
用途：检索公司内部制度、产品技术文档、客服 FAQ 的原文
何时用：问题涉及内部规定、产品行为、错误码；闲聊和通用常识不用
不能做：统计和排序（用 SQL 工具）；查实时业务数据（用业务接口）
参数：query（完整、不含指代的问题）、source（可选）、version_id（可选）
返回：[{chunk_id, source, section_path, version_id, score, text}]
```

- **返回结构化结果**：不返回拼好的一大段文本。`score` 给质量门控用，`chunk_id` 和 `source` 给引用用，`version_id` 让模型能发现新旧版本混在了一起。
- **权限不进参数**：`tenant_id` 和 `acl` 由服务端按登录身份注入，不让模型填写。

|来源|提供什么|生命周期|主要风险|例子|
|---|---|---|---|---|
|**RAG**|所有人共享的知识|随文档版本更新|查不到、越权召回、文档过期、引用对错了块|《差旅报销制度》2025 版|
|**记忆**|关于这个用户的事实和偏好|随对话变化，要能更正和过期|错误的记忆被固化|“我常驻上海，是经理级”|
|**其他工具**|实时数据和动作的执行结果|只在当次任务里有效|超时、越权执行|查某张报销单的审批进度|

三者连同系统指令、对话历史、工具描述挤在同一个窗口里。证据和记忆分区放置；超出预算时先删相关性低的证据，再压缩早期对话，然后才减少工具描述。

检索时机有预先和即时两种，判断标准是任务开始时能不能知道需要哪些信息：

|策略|做法|优点|代价|适合|
|---|---|---|---|---|
|**预先检索**|推理前按问题检索一次，结果放进上下文|快，成本低|拿不到执行中才出现的条件；索引可能过期|开始时就知道要查什么，如 Q1、Q2|
|**即时检索（just-in-time）**|上下文里只留文件路径、查询、链接这类轻量标识，需要时用工具加载|只加载用得上的内容|运行时探索比取预先算好的数据慢|下一步查什么取决于上一步的结果，如故障排查|
|**混合**|先取一部分求快，其余由 Agent 按需探索|兼顾速度和覆盖|两套机制都要维护|复杂业务任务，如 Q4|

这组取舍出自 Anthropic 的《Effective context engineering for AI agents》，文章认为混合策略可能是最有效的。

### 2.3 Deep Research 与多跳

**多跳问题（multi-hop question）的后一次查询要用前一次的结果才写得出来，所以把 top-k 调大没有用，要靠“规划 → 多轮检索 → 汇总 → 核对引用”。Deep Research 是这套流程的完整形态：产出带引用的长报告，代价是成倍的 Token 和时间。**

用 Q4 看每一跳的查询从哪里来：

|跳|查询|查询里来自上一跳的部分|拿到什么|
|---|---|---|---|
|**第 1 跳**|“差旅报销制度 版本 目录”|无，来自用户问题|两个版本的 `version_id`；2025 版的章节：住宿、交通、补贴、附录|
|**第 2 跳**|每一章带版本过滤各查两次，如“住宿标准”分别查 2023 版和 2025 版|章节名和 `version_id`|每一章新旧两版的条款原文|
|**第 3 跳**|“附录 B 超标审批流程”|2025 版住宿条款里新出现的“超标按附录 B 审批”|附录 B 的内容；它只对正式员工可见，要过权限过滤|
|**汇总**|不再检索|—|按章节列出差异，每条差异同时引用新旧两版的块|

“改了什么”这句话和任何一条具体条款都不相似。调大 top-k 只会多拿到一些字面接近“差旅制度”的块：新旧条款不会成对出现，附录 B 更不会出现，因为查它的理由在第 2 跳的结果里。

Deep Research 在多跳之上加了规划、并行和引用核对：

|步骤|做什么|要控制什么|
|---|---|---|
|**规划**|把问题拆成能各自检索的子问题，排出优先级|子问题数量；先查最关键的|
|**并行检索**|各子问题同时查多个来源，合并去重|每个子问题有自己的检索预算|
|**评估覆盖**|抽取要点，判断每个子问题的证据够不够；有缺口就生成新查询再查|最大轮数，一般 3～5 轮（经验值，需实测）；每轮只把结构化摘要带进下一轮|
|**汇总**|跨来源对比，找出共识和冲突，再写报告|按来源的权威性取舍|
|**引用核对**|每个结论对应到具体证据的编号，生成后逐条核对|对不上的结论删掉或标注|

Anthropic 的多 Agent 研究系统是一个公开的实现：主管 Agent 做规划，同时派出多个子 Agent；子 Agent 各自迭代搜索，把结果交回主管；最后由专门的引用 Agent 把每个论断对应到来源。它公布的数字都来自内部评测和内部数据：

|数字|条件|
|---|---|
|**多 Agent 比单 Agent 高 90.2%**|内部的研究类评测；Opus 4 做主管、Sonnet 4 做子 Agent，对比单个 Opus 4|
|**Token 约为普通对话的 15 倍**|内部数据；单 Agent 约为 4 倍|
|**Token 用量一项解释 80% 的成绩差异**|BrowseComp 评测上的方差；连同另外两个因素合计 95%|
|**研究时间最多减少 90%**|复杂查询，并行调用工具；主管一次并行派出 3～5 个子 Agent|

所以它只适合撑得起这些成本的任务：

|判断|值得用|不值得用|
|---|---|---|
|**问题形态**|能拆成几个互相独立的方向，需要整合多个来源|一次检索就能答的单跳问题，如 Q1、Q2|
|**任务价值**|答案的价值撑得起成倍的 Token|高频、低价值的日常问答|
|**时延**|可以等几分钟|要求秒级回复的在线对话|

## 3 图结构检索

**答案要靠跨文档的关系、或对整个语料的归纳才能得到时，把实体和关系建成图。收益集中在关联类和全局性问题上，代价是建图的大量 LLM 调用和长期的图谱维护。**

### 3.1 GraphRAG

**GraphRAG 在建库时用 LLM 把实体和关系抽出来建成图，再把图划分成社区、给每个社区写一份报告，用来回答跨文档关联和面向整个语料的全局性问题。建图要消耗大量 LLM 调用，以单跳事实为主的普通问答不需要它。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 334" width="900" height="334" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="333" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="16" width="860" height="118" rx="8" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="36" y="41.0" font-size="14" fill="#065f46" text-anchor="start" font-weight="bold">建库（离线）</text>
<rect x="36" y="54" width="140" height="52" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="106.0" y="74.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">文本块</text>
<text x="106.0" y="95.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">TextUnit</text>
<rect x="208" y="54" width="140" height="52" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="278.0" y="74.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">抽取实体和关系</text>
<text x="278.0" y="95.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">LLM 逐块抽取</text>
<rect x="380" y="54" width="140" height="52" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="450.0" y="74.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">建图</text>
<text x="450.0" y="95.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">合并同一实体</text>
<rect x="552" y="54" width="140" height="52" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="622.0" y="74.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">社区划分</text>
<text x="622.0" y="95.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">Leiden 分层聚类</text>
<rect x="724" y="54" width="140" height="52" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="794.0" y="74.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">社区报告</text>
<text x="794.0" y="95.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">LLM 逐社区生成</text>
<line x1="176" y1="80" x2="208" y2="80" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="348" y1="80" x2="380" y2="80" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="520" y1="80" x2="552" y2="80" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="692" y1="80" x2="724" y2="80" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="450" y1="106" x2="450" y2="186" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="460" y="164.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">实体关系图</text>
<line x1="794" y1="106" x2="794" y2="186" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="804" y="164.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">社区报告</text>
<rect x="20" y="186" width="516" height="132" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="36" y="213.0" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">局部问题：从实体出发（Local Search）</text>
<text x="36" y="234.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">例：住宿超标要找谁审批？</text>
<rect x="36" y="250" width="140" height="52" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="106.0" y="270.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">定位相关实体</text>
<text x="106.0" y="291.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">按语义匹配</text>
<rect x="198" y="250" width="200" height="52" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="298.0" y="270.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">取相连实体、关系、原文块</text>
<text x="298.0" y="291.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">排序过滤后装进上下文</text>
<rect x="420" y="250" width="100" height="52" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="470.0" y="280.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">生成回答</text>
<line x1="176" y1="276" x2="198" y2="276" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="398" y1="276" x2="420" y2="276" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="548" y="186" width="332" height="132" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="564" y="213.0" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">全局问题：读社区报告（Global Search）</text>
<text x="564" y="234.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">例：今年各项制度整体收紧了哪些方面？</text>
<rect x="564" y="250" width="138" height="52" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="633.0" y="270.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">逐份报告作答</text>
<text x="633.0" y="291.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">map：部分回答</text>
<rect x="726" y="250" width="138" height="52" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="795.0" y="270.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">汇总成回答</text>
<text x="795.0" y="291.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">reduce：合并</text>
<line x1="702" y1="276" x2="726" y2="276" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
</svg>


|向量 RAG 的盲区|为什么|GraphRAG 怎么补|例子|
|---|---|---|---|
|**块是信息孤岛**|分块把跨文档的事实拆开，块与块之间没有显式联系|实体是节点，它在各文档里的出现都连到这个节点上|“住宿标准”分别出现在制度正文、附录和 FAQ 里|
|**不会多跳**|相似度只衡量“像不像问题”，不会沿着关系找下一份证据|沿着边一跳一跳取邻居|Q4：版本 → 条款 → 附录|
|**答不了全局性问题**|答案不在任何几个块里；top-k 取少了看不到全貌，取多了成本和噪声一起涨|预先为每个社区生成报告，查询时汇总这些报告|Q5|

对应的论文是 Edge 等人 2024 年的《From Local to Global: A Graph RAG Approach to Query-Focused Summarization》：RAG 在面向整个语料的全局性问题上失效，因为这类问题要的是面向查询的摘要，不是找出某几段原文。微软开源实现的索引流程分六个阶段：

|阶段|官方名称|做什么|例子|
|---|---|---|---|
|**1**|Compose TextUnits|把文档切成文本单元，默认 1200 token|制度、技术文档、FAQ 切成块|
|**2**|Document Processing|把文本单元关联回所属文档|每块记下来自哪份制度、哪个版本|
|**3**|Graph Extraction|LLM 逐块抽取实体和关系，再把同一实体、同一关系的多处描述合并成摘要；声明抽取（Claim Extraction）可选，默认关闭|实体：住宿标准、一线城市、附录 B；关系：2025 版 修订 住宿标准|
|**4**|Graph Augmentation|用分层 Leiden 算法划分社区|与费用标准有关的实体聚成一个社区|
|**5**|Community Summarization|LLM 为每个社区生成报告|一份讲“差旅费用标准有哪些变化”的报告|
|**6**|Text Embedding|为实体描述、文本单元、社区报告生成向量|查询时按语义找到入口|

官方文档把块叫 TextUnit，把常说的“社区摘要”叫**社区报告（Community Report）**，把普通向量 RAG 叫 Baseline RAG。查询有四种方式：

|查询方式|怎么查|适合的问题|例子|
|---|---|---|---|
|**Basic Search**|普通的向量检索，取 top-k 个文本单元|答案集中在少数块里的事实问题|Q1|
|**Local Search**|从与问题语义相关的实体出发，取相连的实体、关系、社区报告和原文块，排序过滤后放进一个上下文窗口|围绕具体实体的问题|“住宿超标要找谁审批？”|
|**DRIFT Search**（Dynamic Reasoning and Inference with Flexible Traversal）|在局部检索里加入社区信息，把问题细化成一串后续问题|有明确实体、又需要更大背景的问题|Q4|
|**Global Search**|对所有社区报告做 map-reduce：每份报告先各自给出部分回答，再汇总；资源消耗大|针对整个语料的归纳问题|Q5|

- **成本**：官方 Get Started 页提醒 GraphRAG 会消耗大量 LLM 资源，建议先用教程数据集熟悉，大规模索引前先用更快、更便宜的模型试。
- **GraphRAG 是个宽泛的叫法**：社区报告和这四种查询方式来自微软的实现；以图数据库为中心的做法（如 Neo4j）直接用属性图和 Cypher 查邻居与路径，不要求先生成社区报告。

|判断|适合 GraphRAG|不适合，先把混合检索做稳|
|---|---|---|
|**失败样本**|证据已经召回，但连不成关系链，或问题要对全库做归纳|证据没进候选池，那是解析、分块、召回的问题|
|**问题类型**|多跳关系、跨文档归纳占比高，如 Q4、Q5|以单跳事实为主，如 Q1、Q2|
|**语料**|实体多、关系密，同一实体有多种写法|文档少、关系稀；或术语和版本混乱|
|**时效**|更新不频繁，能接受离线批处理|要求改完立刻可查，如每天更新的客服 FAQ|

### 3.2 图谱的构建与维护

**图谱的难点不在“让 LLM 抽三元组”这一步，而在三件长期的事：同一个实体只对应一个节点（实体对齐），文档更新后图跟着更新，每条关系都能回到原文抽检。** 每个实体和关系都要记下来源文档、版本、原文位置和抽取模型版本，否则后两件事做不了。

|环节|难点|做法|例子|
|---|---|---|---|
|**实体抽取**|漏抽、错抽、抽得太碎|预先限定实体类型，类型表之外的丢弃；提示词要求只抽原文明确写到的，示例覆盖正例、反例和边界情况|“一线城市”是实体，“每晚”不是|
|**实体对齐**|同一实体有多种写法；名字相同的又未必是同一个|规范名、别名表、业务标识加上下文一起判断；拿不准的进待确认区，不自动合并|“差旅报销制度”“差旅制度”“报销办法”是同一份；两个版本的“住宿标准”不能合并|
|**关系**|方向写反、类型过于笼统|只保留少量预先定义的关系类型；每条关系带置信度|“2025 版 取代 2023 版”写反，Q4 的答案整体颠倒|
|**增量更新**|改一篇文档，牵动实体、关系、社区和社区报告|按文档版本的差异处理：先撤销旧版本贡献的证据，再抽取变更的块；实体没有任何证据了才标记删除。社区不逐篇重算，受影响的标为失效，成批重算|FAQ 每天更新，只增量更新实体和关系；社区报告按周期重算|
|**质量抽检**|抽取错误会沿着关系传播|随机抽关系对照原文；出现次数多的实体优先审；检查只有一条边的孤立节点|换抽取模型或提示词后重新抽检|
|**权限**|社区报告由多份文档生成，可能混入无权内容|按稳定的权限分区分别生成报告，查询时只用当前用户完全有权的分区|2025 版附录只对正式员工可见，不能写进所有人都能读到的报告|

落地从小范围试点开始，每个阶段都有进入下一阶段的条件：

|阶段|做什么|进入下一阶段的条件|
|---|---|---|
|**1 向量 RAG 基线**|解析、分块、混合检索、重排、引用、权限过滤都稳定|有一套固定的评测集|
|**2 收集失败案例**|把答错的问题分成四类：没召回、分块不合理、需要跨实体关系、需要全局归纳|后两类持续出现；前两类先改检索和分块|
|**3 轻量图谱**|只抽几类核心实体和少量关系；图只用来扩展检索，不直接当结论|关系类问题在评测集上确有提升|
|**4 社区与全局检索**|语料变大、全局问题增多后，再加社区划分和社区报告|社区划分符合业务直觉，报告不丢关键约束，权限安全|
|**5 按问题类型路由**|同一入口按事实、关系、全局三类问题分流|分类可解释，有降级路径，路由日志可回溯|

## 4 多模态与结构化数据

**知识不全在文字里：图片和文档页要进入检索，统计、排序和聚合要交给数据库。前者把图转成文字或直接做多模态向量，后者把问题翻译成 SQL 执行，能看到哪些数据由系统决定。**

### 4.1 多模态检索

**图片和文档页进入检索有两条路：转成文字后走原有的文本检索，或者用多模态模型直接把图像变成向量。前者便宜、能复用整条文本链路，后者保留版面和视觉信息；两条路可以并用，回答时都要把原图交给多模态模型。**

|路线|做法|优点|短板|
|---|---|---|---|
|**转成文字再检索**|OCR 提取图中文字，版面解析还原表格和阅读顺序，多模态模型写一段描述；文字照常进向量和 BM25 索引，元数据里留原图地址|复用现有的混合检索和重排；编号、数字能精确命中|转写会丢信息、会出错；描述里没写到的内容查不到|
|**通用图文向量**|用 CLIP 这类图文配对预训练的通用图文模型给图片编码，查询时用文字去匹配图片|不用转写|学到的主要是外观相似，对密集小字、连线复杂的图区分度有限|
|**文档页多向量**|ColPali 用视觉语言模型直接对文档页图像生成多个向量，查询时做**后期交互（late interaction）** 匹配|跳过 OCR 和版面解析，版式和图表都保留|每页有多个向量，存储和计算都更重|

|内容|信息在哪里|更适合的路|例子|
|---|---|---|---|
|**扫描件里的表格**|行列关系|转文字：版面解析还原成带表头的表格|扫描版的住宿标准表（Q1）|
|**截图**|图里的文字，如报错信息、编号|转文字：OCR 后走 BM25|用户贴出 `E1042` 的报错截图（Q2）|
|**数据图表**|图形里的数值和趋势，含义由图题、坐标轴、单位决定|转文字：描述里写明统计对象、时间范围、单位和趋势|“近三年差旅费用趋势图”|
|**流程图、架构图**|节点和连线，OCR 只能得到零散的词|转文字为主，让多模态模型写出节点和流向；版式复杂的页面加文档页多向量|报销审批流程图：“总监审批之后是谁？”|
|**照片、外观图**|视觉特征，没有可转写的文字|通用图文向量|产品外观照片|

- **检索用的表示和生成用的素材分开**：索引里放文字描述或向量，命中后按元数据里的地址取回原图，连同相邻文字一起交给多模态模型。只给描述，模型就只能复述描述里写到的内容。
- **精确规格不靠向量**：编号、尺寸、型号这类字段走精确过滤，向量只负责“看起来像不像”。

### 4.2 Text2SQL

**统计、排序、聚合和精确过滤要的是“算”，不是“找相似的文字”。这类问题让模型把问题翻译成 SQL、交给数据库执行；能不能执行、能看到哪些数据，由系统决定而不是模型。**

|问题|特征|走哪条路|
|---|---|---|
|**Q1“一线城市住宿每晚能报多少”**|答案是文档里的一格|RAG|
|**“上季度各部门差旅报销总额排名”**|聚合加排序|SQL|
|**“E1042 上周出现了多少次”**|计数加时间过滤|SQL|
|**“上季度住宿超标的报销单有多少”**|先要知道“超标”的标准，再统计|RAG 查标准，SQL 做统计|

|步骤|做什么|这一步防什么错|
|---|---|---|
|**选表和字段**|用问题检索表结构说明，只把相关的表和字段放进提示词|表不存在、字段名写错、关联关系写反|
|**生成 SQL**|带上业务口径和相似问题的 SQL 示例|SQL 能跑但口径不对，如“报销总额”含不含已退回的单据|
|**校验**|解析语法，只放行查询语句，检查表和字段是否在白名单内，查看执行计划估算成本|写操作、越权、全表扫描|
|**执行**|用只读账号，限制返回行数和超时|拖垮数据库|
|**解释结果**|把结果连同所用口径和 SQL 一起交给用户|数字看起来对，其实算错了|

|风险|防护|例子|
|---|---|---|
|**改数据、删数据**|只读账号；解析后只放行 SELECT|模型生成了 UPDATE|
|**越权读数据**|白名单表和字段；行列级权限由系统注入，不由模型填写|薪资表不在白名单里|
|**拖垮数据库**|限制行数和超时；先看执行计划，成本超过门槛就不执行|没有时间条件的全表关联|
|**结果错了但看着对**|对结果做合理性检查：是否为空、数量级是否合理、能否与已知总量对上|部门总额加起来超过公司总额|
|**表结构和口径变了**|监听表结构变更并定时比对；口径文档带版本|字段改名后旧示例全部失效|

Text2SQL 自己也要用 RAG：表结构说明（表和字段的含义、枚举值、表之间的关联）、业务口径文档、历史的“问题—SQL”示例都放进知识库，按问题检索后再生成。同义的业务叫法先映射到同一个指标定义，不靠改写去猜。

## 参考资料

1. JavaGuide，[《AI 应用开发知识体系》](https://javaguide.cn/ai/)：《RAG 基础概念：检索、生成与工程取舍》、《RAG 文档处理与切分策略》、《GraphRAG：用图结构补充向量检索》、《上下文工程（Context Engineering）是什么？和 Prompt Engineering 有什么区别？》
2. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《Agentic RAG：基于 Milvus + LangChain + LangGraph 的智能检索增强生成系统》、《实时上下文》
3. Lewis 等，[《Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks》](https://arxiv.org/abs/2005.11401)
4. Gao 等，[《Retrieval-Augmented Generation for Large Language Models: A Survey》](https://arxiv.org/abs/2312.10997)
5. Khattab、Zaharia，[《ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT》](https://arxiv.org/abs/2004.12832)
6. Asai 等，[《Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection》](https://arxiv.org/abs/2310.11511)
7. Yan 等，[《Corrective Retrieval Augmented Generation》](https://arxiv.org/abs/2401.15884)
8. Singh 等，[《Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG》](https://arxiv.org/abs/2501.09136)
9. Edge 等，[《From Local to Global: A Graph RAG Approach to Query-Focused Summarization》](https://arxiv.org/abs/2404.16130)
10. Faysse 等，[《ColPali: Efficient Document Retrieval with Vision Language Models》](https://arxiv.org/abs/2407.01449)
11. Radford 等，[《Learning Transferable Visual Models From Natural Language Supervision》](https://arxiv.org/abs/2103.00020)
12. Anthropic，[Engineering 博客](https://www.anthropic.com/engineering)：《Effective context engineering for AI agents》、《How we built our multi-agent research system》
13. [LangGraph 文档：Agentic RAG](https://docs.langchain.com/oss/python/langgraph/agentic-rag)
14. [Microsoft GraphRAG 文档](https://microsoft.github.io/graphrag/)：Indexing Dataflow、Query Engine、Getting Started
15. Onefly，《Agent 面试 800 问》
