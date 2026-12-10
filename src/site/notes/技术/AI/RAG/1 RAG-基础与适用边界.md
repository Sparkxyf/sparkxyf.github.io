---
{"dg-publish":true,"permalink":"/技术/AI/RAG/1 RAG-基础与适用边界/","tags":["RAG"],"dgShowToc":true,"dg-note-properties":{"tags":["RAG"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 544" width="900" height="544" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d1d5db"/></marker><marker id="s-dim" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d1d5db"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="543" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">RAG 与检索系统</text>
<line x1="450" y1="56" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="72" width="860" height="112" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="93.7" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">基础与适用边界</text>
<text x="866" y="93.1" font-size="11.5" fill="#1e3a8a" text-anchor="end" font-weight="bold">本篇</text>
<rect x="32" y="106" width="200" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="132.0" y="130.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 两条链路</text>
<text x="132.0" y="154.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">离线建库 · 在线问答</text>
<rect x="244" y="106" width="200" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="344.0" y="130.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 RAG、微调、长上下文</text>
<text x="344.0" y="154.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">知道什么 · 怎么表达 · 省掉检索</text>
<rect x="456" y="106" width="200" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="556.0" y="130.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 RAG 与搜索、数据库、grep</text>
<text x="556.0" y="154.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">按交付物和数据形态分工</text>
<rect x="668" y="106" width="200" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="768.0" y="130.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 局限与代价</text>
<text x="768.0" y="154.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">降低幻觉，不能消除</text>
<rect x="20" y="200" width="304" height="152" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="221.7" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">离线建库：文档分块与向量索引</text>
<rect x="32" y="234" width="130" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="97.0" y="258.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">文档处理与分块</text>
<text x="97.0" y="282.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">解析 · 结构切分</text>
<text x="97.0" y="301.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">块大小 · 父子索引</text>
<text x="97.0" y="320.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">元数据</text>
<rect x="182" y="234" width="130" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="247.0" y="258.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">向量化与向量索引</text>
<text x="247.0" y="282.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">Embedding 选型</text>
<text x="247.0" y="301.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">HNSW · IVF</text>
<text x="247.0" y="320.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">带过滤的检索</text>
<line x1="162" y1="287" x2="180" y2="287" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<rect x="360" y="200" width="520" height="152" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="374" y="221.7" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">在线问答：召回、重排与生成</text>
<rect x="372" y="234" width="152" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="448.0" y="258.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">查询理解与多路召回</text>
<text x="448.0" y="282.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">改写 · 分解 · 路由</text>
<text x="448.0" y="301.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">向量 + BM25</text>
<text x="448.0" y="320.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">RRF 融合</text>
<rect x="544" y="234" width="152" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="620.0" y="258.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">重排与截断</text>
<text x="620.0" y="282.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">交叉编码器重排</text>
<text x="620.0" y="301.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">三层 K 值</text>
<text x="620.0" y="320.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">MMR 去重复</text>
<rect x="716" y="234" width="152" height="106" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="792.0" y="258.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">上下文组装与生成</text>
<text x="792.0" y="282.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">证据治理 · 压缩排序</text>
<text x="792.0" y="301.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">注入防护</text>
<text x="792.0" y="320.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">引用与拒答</text>
<line x1="524" y1="287" x2="542" y2="287" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<line x1="696" y1="287" x2="714" y2="287" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<line x1="324" y1="287" x2="358" y2="287" stroke="#d1d5db" stroke-width="1.5" marker-end="url(#e-dim)"/>
<text x="341" y="277.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">索引</text>
<rect x="20" y="368" width="860" height="50" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="387.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">进阶架构</text>
<text x="450.0" y="408.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">Agent 迭代检索 · 图结构检索 · 多模态与结构化数据</text>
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
|**1 两条链路：离线建库与在线问答**|离线链路把文档变成索引，在线链路把问题变成证据再生成；两条链路出错的表现不同。|
|**2 RAG、微调、长上下文**|RAG 管“知道什么”，微调管“怎么表达”，长上下文能省掉检索，但受成本、注意力、权限和时效约束。|
|**3 RAG 与搜索、数据库、grep**|要原文走搜索，要精确计算和实时状态查数据库，代码库先用 grep；要综合几段内容并给出引用时才交给 RAG。|
|**4 局限与代价**|RAG 能降低幻觉但不能消除，还带来延迟、多存储一致性和持续的运维成本。|

## 1 两条链路：离线建库与在线问答

**离线链路把文档变成索引，在线链路把问题变成证据再生成；离线出错表现为“证据不在索引里”，在线出错表现为“证据在索引里却没被用上”。** **检索增强生成（Retrieval-Augmented Generation，RAG）** 先从外部知识库找出证据，再让模型依据证据作答，解决的是“模型不知道什么”；它是一条完整的管线，向量搜索只是其中一个组件。三个词对应在线链路：Retrieval 是改写、召回、重排，Augmented 是组装，Generation 是生成。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 404" width="900" height="404" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="403" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="20" width="860" height="112" rx="8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="59.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">离线建库</text>
<text x="36" y="80.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">文档变更时执行</text>
<rect x="150" y="40" width="80" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="190.0" y="66.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">文档</text>
<rect x="251" y="40" width="80" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="291.0" y="66.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">解析</text>
<line x1="232" y1="62.0" x2="249" y2="62.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<rect x="352" y="40" width="80" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="392.0" y="66.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">分块</text>
<line x1="333" y1="62.0" x2="350" y2="62.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<rect x="453" y="40" width="80" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="493.0" y="66.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">向量化</text>
<line x1="434" y1="62.0" x2="451" y2="62.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<rect x="554" y="40" width="80" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="594.0" y="66.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">写入索引</text>
<line x1="535" y1="62.0" x2="552" y2="62.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="150" y="112.3" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">出错表现：证据没进索引，或入库时已经残缺</text>
<rect x="20" y="272" width="860" height="112" rx="8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="311.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">在线问答</text>
<text x="36" y="332.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">每次提问时执行</text>
<rect x="150" y="292" width="80" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="190.0" y="318.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">问题</text>
<rect x="251" y="292" width="80" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="291.0" y="318.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">改写</text>
<line x1="232" y1="314.0" x2="249" y2="314.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="352" y="292" width="80" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="392.0" y="318.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">召回</text>
<line x1="333" y1="314.0" x2="350" y2="314.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="453" y="292" width="80" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="493.0" y="318.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">重排</text>
<line x1="434" y1="314.0" x2="451" y2="314.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="554" y="292" width="80" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="594.0" y="318.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">组装</text>
<line x1="535" y1="314.0" x2="552" y2="314.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="655" y="292" width="80" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="695.0" y="318.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">生成</text>
<line x1="636" y1="314.0" x2="653" y2="314.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="756" y="292" width="106" height="44" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="809.0" y="318.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">带引用的回答</text>
<line x1="737" y1="314.0" x2="754" y2="314.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="150" y="364.3" font-size="12" fill="#78350f" text-anchor="start" font-weight="normal">出错表现：证据在索引里，但没召回、没排进前列，或没被模型用上</text>
<rect x="262" y="170" width="400" height="64" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="296" y="207.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">索引</text>
<rect x="330" y="182" width="90" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="375.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">向量索引</text>
<rect x="430" y="182" width="90" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="475.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">倒排索引</text>
<rect x="530" y="182" width="116" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="588.0" y="206.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">块原文与元数据</text>
<line x1="594.0" y1="86" x2="594.0" y2="168" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="604.0" y="155.3" font-size="12" fill="#059669" text-anchor="start" font-weight="normal">写入</text>
<line x1="392.0" y1="236" x2="392.0" y2="290" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="402.0" y="257.3" font-size="12" fill="#2563eb" text-anchor="start" font-weight="normal">取回候选块</text>
</svg>


文中的例子都来自同一个场景：一家公司的内部知识库助手。语料有三类：《差旅报销制度》（PDF，分 2023 版和 2025 版，有各级别、各城市住宿标准的大表格，2025 版的附录只对正式员工可见）、产品技术文档（Markdown，有代码块和错误码表）、客服 FAQ（每天更新）。用到的问题：

|编号|问题|考验什么|
|---|---|---|
|**Q1**|“一线城市出差住宿每晚能报多少？”|表格检索、精确数字、新旧版本|
|**Q2**|“E1042 报错怎么处理？”|字面精确匹配、代码块|
|**Q3**|上一句在聊差旅，接着问“那高铁呢？”|多轮指代、查询改写|
|**Q4**|“2025 版差旅制度比 2023 版改了什么？”|查询分解、多跳、版本对比|
|**Q5**|“今年各项制度整体上收紧了哪些方面？”|面向整个语料的全局性问题|

两条链路各步骤做什么、出问题时表现成什么：

|链路|步骤|做什么|出问题会表现成什么|例子|
|---|---|---|---|---|
|离线|**解析**|把 PDF、Word、Markdown 变成带结构的文本，去掉页眉页脚等噪声|表格的行列关系丢失、标题层级消失，后面的步骤补不回来|《差旅报销制度》的住宿标准表被抽成一串没有表头的数字|
|离线|**分块**|按文档结构切成块，每块带上来源、章节、版本、权限等元数据|块太大召回不准，块太小上下文断裂；缺元数据就无法过滤和引用|住宿标准的数字和它的表头落在两个块里|
|离线|**向量化**|用 Embedding 模型把每个块编码成向量|建库和查询用的模型或版本不一致，相似度失去意义|升级模型后只重算了新增文档|
|离线|**写入索引**|向量索引、倒排索引和元数据一起落库|各存储不同步，已过时的块仍被召回|2023 版制度没有下线，和 2025 版一起出现在结果里|
|在线|**改写**|补全指代、换说法、拆子问题，缺关键条件时先问用户|带着歧义或口语去检索，和文档用词对不上|Q3“那高铁呢？”先改成“出差乘坐高铁的报销标准”|
|在线|**召回**|向量检索、关键词检索等多路并行取候选，融合后去重|正确的块没进候选池，后面无从补救|Q2 的 `E1042` 只靠向量检索容易漏，要有关键词检索一路|
|在线|**重排**|用重排器（Reranker）给候选逐条打分，只保留最相关的几条|正确的块在候选池里，但排名靠后被截掉|Q1 召回了各级别、各城市的段落，重排把“一线城市”那块提到前面|
|在线|**组装**|把指令、证据、问题按预算拼成提示词，证据标明来源和版本|证据被无关内容淹没，或新旧版本混放|只放 2025 版的块，并注明版本|
|在线|**生成**|模型依据证据作答并附引用，证据不足就拒答|证据正确却答错、引用对不上，或该拒答时硬答|回答 Q1 时给出金额，并标明出自哪一版的哪一节|

有三处常被说得过于简单：改写不是把问题扩写变长；召回不是只搜一路；意图识别（先判断问题类型）要并行做，串行会叠加延迟，前一级判错后面全错。各步骤在不同资料里的叫法也不统一：

|本文用词|英文|其他常见叫法|
|---|---|---|
|**分块**|chunking|切片、文档切分|
|**召回**|retrieval、recall|检索、粗召回|
|**重排**|rerank|精排|
|**组装**|augmentation、context assembly|上下文构建、拼接上下文|
|**向量检索**|dense retrieval|稠密检索、语义检索|
|**关键词检索**|sparse retrieval|稀疏检索、BM25|

## 2 RAG、微调、长上下文

**RAG 管“知道什么”，微调（Fine-tuning）管“怎么表达”，长上下文能省掉检索，但受成本、注意力、权限和时效约束；三者解决的问题不同，可以组合。** 判断顺序是先把提示词写好，缺知识再上 RAG，行为和风格不稳定才考虑微调。

|对比项|RAG|微调|长上下文|
|---|---|---|---|
|**知识放在哪**|外部索引，回答时检索|模型参数，训练时写入|提示词，每次请求全量带上|
|**解决什么**|补知识缺口：训练截止后的新内容、私有资料|固定风格、格式和领域术语，提升某类任务的能力|资料不多时让模型直接通读，省掉检索链路|
|**知识更新**|改文档、更新索引后即生效|重新训练并部署|每次请求重新拼装全量文档|
|**能否给出引用**|能，回答可以回溯到具体的块|不能追溯到具体来源|可以要求标出处，但全文越长越难核对|
|**成本**|检索设施和运维，没有训练成本|训练、数据标注、GPU|每次请求都为全部资料付 Token，延迟随之上升|
|**适合什么**|知识常更新、需要引用、按人区分可见范围的知识库|输出风格和格式要稳定的垂直任务|FAQ、单文档问答这类小知识库|

也有做法是用 LoRA 微调把产品知识、技术文档写进模型，代价是知识一变就要重新训练，回答也给不出引用。

窗口变大改变的是检索的目的：以前放不下才检索，现在为了质量和成本才检索。即使资料全放得下，长上下文也有四个约束：

|约束|为什么是问题|例子|
|---|---|---|
|**成本**|每次请求都按全量资料计费，请求量大时不划算|客服每答一个问题都带上全部 FAQ 和制度全文|
|**注意力**|无关内容越多越容易抓错依据；相关信息落在中间位置时，效果明显下降|住宿标准夹在几百页材料的中段|
|**权限**|全文进了提示词，就无法按用户过滤|2025 版附录只对正式员工可见，全量放入后其他人也能问出来|
|**时效**|知识库在变，每次请求都要拿到最新的全量文档再拼装|客服 FAQ 每天更新|

三者按情况选择：

|情况|选什么|例子|
|---|---|---|
|知识库很小（Anthropic 介绍 Contextual Retrieval 时给的门槛：约 20 万 token 以内，约 500 页材料），且所有用户看到的内容相同|直接放进提示词，不做 RAG|知识库里只有一份全员可见的《差旅报销制度》|
|知识常更新、要给出处、不同人可见范围不同|RAG|内部知识库助手：制度分新旧版本，FAQ 每天更新，附录有权限|
|知识没问题，但语气、格式、术语用法不稳定|先改提示词，不行再微调|所有回答要统一成客服话术和固定模板|
|既缺知识，又要固定的表达方式|微调加 RAG|微调学会客服话术，RAG 提供最新的制度条文|
|资料很多，但一个问题要通读其中几篇|RAG 加长上下文：先检索出整篇文档，再放进长窗口细读|Q4 先定位两版制度，再把两篇全文放进去对比|

## 3 RAG 与搜索、数据库、grep

**要原文列表走搜索，要精确计算、实时状态和事务查数据库，代码库先用 grep；需要理解语义、综合几段内容并给出带引用的答案时，才交给 RAG。** 判断依据是用户要的交付物和数据的形态。

|交给谁|问题的特征|例子|交错了会怎样|
|---|---|---|---|
|**RAG**|答案散在文档里，要理解问法、综合几段内容并给出引用|Q1～Q4：答案在制度或技术文档的某几个块里|交给搜索：只返回文档列表，用户得自己读完再拼出答案|
|**全文搜索**|用户要的是原文或文档列表，自己会去读|“把 2025 版《差旅报销制度》原文发我”|交给 RAG：多付一次生成的延迟和成本，用户最后还是要看原文|
|**数据库或 Text2SQL**|有明确的主键、范围、聚合或排序，或者要求实时、强一致、可审计|“上个月研发部一共报销了多少差旅费？”“我这张报销单批到哪一步了？”|交给 RAG：模型把召回的文字当成事实，数字算不准，状态也可能是旧的|
|**grep 或文件工具**|查精确字符串，内容随时在变|“`E1042` 是在代码哪里抛出的？”|交给向量检索：返回语义相近但不是目标的代码，索引还可能已过时|
|**面向全局问题的方案（如 GraphRAG）**|问的是整个语料的整体情况，答案不在任何一个块里|Q5“今年各项制度整体上收紧了哪些方面？”|交给普通 RAG：取回的几个块只覆盖局部，拼不出全貌|

这几种方式可以并存：搜索入口和问答入口各管一类需求；数据库负责事实查询、权限校验和写入，RAG 负责解释制度和背景。

代码库是“先别上向量检索”最典型的场景。Anthropic 把预先建索引、推理前取回的做法叫作**推理前检索（pre-inference retrieval）**，把运行时用工具按需加载叫作**即时检索（just-in-time）**：

|对比项|预先建向量索引（推理前检索）|grep 与文件工具（即时检索）|
|---|---|---|
|**怎么做**|事先把内容分块、向量化，推理前按语义取回|Agent 只保留文件路径、查询这类轻量标识，运行时用工具去读|
|**匹配**|语义相近，可能偏离或漏掉目标|字符串和正则精确匹配，结果确定|
|**时效**|内容一改索引就可能过时，要跟着重建|直接读当前文件，总是最新|
|**擅长**|“认证逻辑在哪里”这类用自然语言描述的查询；适合 FAQ、固定知识库问答|函数名、变量引用、报错信息；适合代码库分析、故障排查|
|**代价**|计算 Embedding、维护索引|不理解同义词和概念；运行时探索比读取预先算好的数据慢|

Claude Code 用的是混合策略：`CLAUDE.md` 预先放进上下文，再用 `glob` 和 `grep` 即时查找文件，绕开索引过时的问题。可以推广的做法是先用便宜、精确的工具，查不到再升级到语义检索。

## 4 局限与代价

**RAG 能降低幻觉（hallucination），但不能消除：检索漏了、证据里有噪声、模型不照证据答，都会让回答出错；它还带来延迟、多存储一致性和持续的运维成本。**

|局限|表现|缓解方向|
|---|---|---|
|**检索质量决定上限**|正确的块没被召回，模型只能凭记忆作答|做好解析、分块和多路召回，用评测集定位漏在哪一步|
|**上下文噪声**|无关或过时的块混进来，模型据此给出看似合理的错误结论|重排、去重、压缩，按版本和时间过滤|
|**模型不照证据答**|证据正确仍然答错，引用对不上，该拒答时硬答|限定只依据证据作答，校验引用，证据不足就拒答|
|**延迟增加**|比直接生成多出改写、检索、重排几步|并行、缓存，按步骤选用大小不同的模型|
|**多存储一致性**|向量索引、倒排索引、元数据各存一份，删除或权限变更没同步到位，本该消失的内容仍被召回（幽灵数据）|带版本写入、原子切换、定期对账|
|**持续的成本**|除了 Token，解析、索引更新、评测回归都要长期投入|先确认知识库的规模和更新频率值得做 RAG|

所以检索不该是每次请求的默认动作：不需要资料的问题直接回答，需要时才检索。

## 参考资料

1. JavaGuide，[《AI 应用开发知识体系》](https://javaguide.cn/ai/)：《RAG 基础概念：检索、生成与工程取舍》、《RAG 文档处理与切分策略》、《RAG 优化：从召回、重排到上下文工程》、《RAG 知识库文档如何更新：增量更新、版本控制、去重与全量重建》、《AI 核心概念总览：LLM、Agent、RAG、MCP 与系统设计》、《上下文工程（Context Engineering）是什么？和 Prompt Engineering 有什么区别？》
2. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《RAG：给模型“外挂知识库”》、《微调（Fine-Tuning）：让模型适应你的任务与风格》
3. Liu 等，[《Lost in the Middle: How Language Models Use Long Contexts》](https://arxiv.org/abs/2307.03172)
4. Edge 等，[《From Local to Global: A Graph RAG Approach to Query-Focused Summarization》](https://arxiv.org/abs/2404.16130)
5. Anthropic，[官网](https://www.anthropic.com/)：News 栏目的《Introducing Contextual Retrieval》；Engineering 栏目的《Effective context engineering for AI agents》
6. Onefly，《Agent 面试 800 问》
