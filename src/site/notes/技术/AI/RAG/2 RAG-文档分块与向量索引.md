---
{"dg-publish":true,"permalink":"/技术/AI/RAG/2 RAG-文档分块与向量索引/","tags":["RAG"],"dgShowToc":true,"dg-note-properties":{"tags":["RAG"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 482" width="900" height="482" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d1d5db"/></marker><marker id="s-dim" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d1d5db"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="481" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">RAG 与检索系统</text>
<line x1="450" y1="56" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="72" width="860" height="50" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="91.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">基础与适用边界</text>
<text x="450.0" y="112.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">先检索证据再作答 · 与微调、长上下文、搜索、数据库各有分工</text>
<rect x="20" y="138" width="304" height="152" rx="8" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="34" y="159.7" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">离线建库：文档分块与向量索引</text>
<text x="310" y="159.1" font-size="11.5" fill="#065f46" text-anchor="end" font-weight="bold">本篇</text>
<rect x="32" y="172" width="130" height="106" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="97.0" y="196.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">1 文档处理与分块</text>
<text x="97.0" y="220.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">解析 · 结构切分</text>
<text x="97.0" y="239.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">块大小 · 父子索引</text>
<text x="97.0" y="258.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">元数据</text>
<rect x="182" y="172" width="130" height="106" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="247.0" y="196.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">2 向量化与向量索引</text>
<text x="247.0" y="220.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">Embedding 选型</text>
<text x="247.0" y="239.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">HNSW · IVF</text>
<text x="247.0" y="258.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">带过滤的检索</text>
<line x1="162" y1="225" x2="180" y2="225" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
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
<line x1="324" y1="225" x2="358" y2="225" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="341" y="215.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">索引</text>
<rect x="20" y="306" width="860" height="50" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="325.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">进阶架构</text>
<text x="450.0" y="346.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">Agent 迭代检索 · 图结构检索 · 多模态与结构化数据</text>
<rect x="20" y="372" width="860" height="94" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="393.7" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">评测与运维</text>
<rect x="32" y="404" width="410" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="237" y="423.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">评测与排查</text>
<text x="237" y="444.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">检索与生成分开评 · 候选池 → 排名 → 上下文 → 生成</text>
<rect x="458" y="404" width="410" height="50" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="663" y="423.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">知识库更新与运维</text>
<text x="663" y="444.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">别名切换 · 快照读 · 权限在召回前过滤 · 性能与成本</text>
</svg>


|章节|说明|
|---|---|
|**1 文档处理与分块**|解析和分块决定效果上限：按结构切，不切断代码和表格，把块外的上下文写回块里。|
|**2 向量化与向量索引**|Embedding 把语义相近变成距离相近，ANN 索引用少量精度换速度；模型和库都要在自己的数据上实测后再选。|

## 1 文档处理与分块

**解析和分块决定 RAG 的效果上限：文档解析错位、内容被切碎之后，后面的检索、重排和生成都补不回来。做法归结为三条：按文档结构切，不切断代码和表格，把块外的标题、主语和条件写回块里。块大小没有通用数值，要用同一批问题实测；来源、版本、权限在入库时就落成字段。**

文中的例子都来自同一个场景：一家公司的内部知识库助手。语料有三类：《差旅报销制度》（PDF，分 2023 版和 2025 版，有各级别、各城市住宿标准的大表格，2025 版的附录只对正式员工可见）、产品技术文档（Markdown，有代码块和错误码表）、客服 FAQ（每天更新）。用到的问题：

|编号|问题|考验什么|
|---|---|---|
|**Q1**|“一线城市出差住宿每晚能报多少？”|表格检索、精确数字、新旧版本|
|**Q2**|“E1042 报错怎么处理？”|字面精确匹配、代码块|
|**Q4**|“2025 版差旅制度比 2023 版改了什么？”|查询分解、多跳、版本对比|

### 1.1 入库管线与三道校验

**文档从上传到可检索要经过六个阶段，其中上传、解析结果、切分质量三处设校验，每处不通过都有明确的降级去向，不让坏数据静默进入索引。** 阅读顺序错、表格列错位、OCR 错字这类解析错误一旦写进索引，靠向量还原不了，所以校验要放在入库之前。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 292" width="880" height="292" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="879" height="291" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="16" y="36" width="70" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="51.0" y="64.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">上传</text>
<rect x="105" y="36" width="92" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="151.0" y="54.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">校验 ①</text>
<text x="151.0" y="75.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">格式与大小</text>
<rect x="216" y="36" width="70" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="251.0" y="64.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">解析</text>
<rect x="305" y="36" width="92" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="351.0" y="54.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">校验 ②</text>
<text x="351.0" y="75.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">解析结果</text>
<rect x="416" y="36" width="70" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="451.0" y="64.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">清洗</text>
<rect x="505" y="36" width="70" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="540.0" y="64.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">分块</text>
<rect x="594" y="36" width="92" height="48" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="640.0" y="54.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">校验 ③</text>
<text x="640.0" y="75.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">切分质量</text>
<rect x="705" y="36" width="70" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="740.0" y="64.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">向量化</text>
<rect x="794" y="36" width="70" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="829.0" y="64.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">入库</text>
<line x1="88" y1="60.0" x2="103" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="199" y1="60.0" x2="214" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="288" y1="60.0" x2="303" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="399" y1="60.0" x2="414" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="488" y1="60.0" x2="503" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="577" y1="60.0" x2="592" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="688" y1="60.0" x2="703" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="777" y1="60.0" x2="792" y2="60.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="151" y1="86" x2="151" y2="131" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-red)"/>
<text x="159" y="113.3" font-size="12" fill="#dc2626" text-anchor="start" font-weight="normal">不通过</text>
<line x1="351" y1="86" x2="351" y2="131" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-red)"/>
<text x="359" y="113.3" font-size="12" fill="#dc2626" text-anchor="start" font-weight="normal">不通过</text>
<line x1="640" y1="86" x2="640" y2="131" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-red)"/>
<text x="648" y="113.3" font-size="12" fill="#dc2626" text-anchor="start" font-weight="normal">不通过</text>
<rect x="36" y="134" width="190" height="48" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="131.0" y="152.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="normal">拒绝入库</text>
<text x="131.0" y="173.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">记审计日志，返回错误码</text>
<rect x="246" y="134" width="210" height="48" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="351.0" y="152.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">转 OCR 与版面分析</text>
<text x="351.0" y="173.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">内容为空或过短</text>
<rect x="246" y="190" width="210" height="48" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="351.0" y="208.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">换备用解析器重试</text>
<text x="351.0" y="229.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">仍失败转人工复核</text>
<rect x="535" y="134" width="210" height="48" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="640.0" y="152.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">合并碎片块</text>
<text x="640.0" y="173.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">块过小、长短悬殊</text>
<rect x="535" y="190" width="210" height="48" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="640.0" y="208.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">回退到递归切分</text>
<text x="640.0" y="229.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">每块带章节前缀</text>
<text x="440.0" y="270.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">校验通过沿主线继续；部分页面解析失败时记录缺页页码，文档标为“部分可用”</text>
</svg>


|阶段|做什么|产物|常见问题|
|---|---|---|---|
|**上传**|接收文件，按真实类型分给对应的解析器|原始文件和文件类型|改过扩展名的文件、编码混乱，导致选错解析器|
|**解析**|还原阅读顺序、标题层级、表格和图片位置|带结构的文本，附页码和坐标|双栏内容串行，表格的列关系丢失|
|**清洗**|去掉页眉页脚、目录、版权声明和乱码，再去重|干净的正文|噪声进入索引，重复内容挤占召回名额|
|**分块**|按结构或递归方式切开，代码和表格单独处理|块和元数据|条件与结论分到两块，块过大或过小|
|**向量化**|用 Embedding 模型给每块生成向量|向量|块超过模型的输入上限，向量维度不一致|
|**入库**|写入向量索引、关键词索引和元数据库|可检索的索引|缺来源、版本、权限字段，无法过滤和引用|

清洗阶段的去重有三种办法，成本依次升高：

- **精确去重**：比较内容哈希，去掉完全相同的文档。
- **近似去重**：比较 SimHash、MinHash 这类指纹，去掉同一篇文章的不同格式。多篇文档里反复出现的免责声明、公司简介，在块一级用同样的办法去掉。
- **语义去重**：对 Embedding 做聚类，去掉说法不同、内容相同的文档。

内容相近不等于重复：《差旅报销制度》2023 版和 2025 版内容相似，但生效时间不同，是两个独立版本，不能合并。

三道校验的位置和降级办法如下。表中数字是示例阈值，按字符计，要按自己的语料调整：

|校验位置|检查什么|不通过怎么降级|
|---|---|---|
|**上传时**|扩展名、真实 MIME 类型（看文件头，不信扩展名）、大小、是否加密或为空|拒绝入库，记审计日志，返回明确的错误码|
|**解析后**|内容是否为空；乱码字符是否超过 5%；有效内容是否少于 50 字符；文本是否超过 1000 万字符|内容为空或过短的转 OCR 加版面分析；解析器报错的换备用解析器重试，仍失败转人工复核；超长的按章节拆开|
|**分块后**|块长的标准差是否超过平均值的一半；最小块是否少于 20 字符；最大块是否超过 5000 字符|合并碎片块，或回退到带章节前缀的递归切分；最大块超限按错误处理，重切后才能入库|

部分页面解析失败时，不能把文档标成“完整入库”。例如 2025 版《差旅报销制度》里住宿标准表所在的那一页解析失败，要记下缺失的页码，把文档标为“部分可用”；制度、合同这类要求证据完整的文档应暂缓发布，转人工处理。

### 1.2 解析：把文件变成带结构的文本

**不同格式丢结构的原因不同，要分别处理：PDF 靠版面感知解析，Word 靠样式，Excel 靠表头，扫描件靠 OCR 加规则校验；解析结果统一转成 Markdown 这类带结构的中间表示。** 只抽纯文本会丢掉阅读顺序、标题层级和表格的行列关系。

|文件类型|难点|做法|工具举例|
|---|---|---|---|
|**PDF**|文件里存的是版面绘制指令，文本的存储顺序不一定是阅读顺序；按文本流提取会把双栏拼成一行、把表格打散|**版面感知解析（Layout-aware Parsing）**：先识别标题、正文栏、表格、公式、页眉页脚各自的区域，还原阅读顺序后再分区提取，并保留页码和坐标|开源的 Docling、MinerU、Marker；商用的 LlamaParse、Azure Document Intelligence|
|**Word**|标题层级靠段落样式，但常有人把加粗放大的普通段落当标题用|读样式或大纲级别，用栈维护当前的标题路径，每段正文带上 `section_path`|python-docx|
|**Excel**|单元格的含义由行表头、列表头、合并单元格和 Sheet 名共同决定|先识别有效数据区和多级表头，再把每行拼成带完整表头的键值对，附上 Sheet 名和单位|求和、筛选类问题另存关系型数据库查询|
|**扫描件**|没有文本层；OCR 会混淆 `0` 和 `O`、`1` 和 `l`，表格框线断裂时会串列|识别前先纠偏去噪；金额、编号等关键字段用正则或“分项之和等于合计”校验，不通过转人工|PaddleOCR、Surya、Google Document AI、AWS Textract|
|**Markdown / HTML**|Markdown 的结构是显式的；HTML 混有导航、脚本和样式|Markdown 原样保留标题、列表和代码块；HTML 先抽正文、去噪，再转成 Markdown|Unstructured|

- **例子**：《差旅报销制度》是 PDF，住宿标准大表要靠版面感知解析才能保住行列关系；产品技术文档本身是 Markdown，标题、代码块和错误码表可以原样保留。
- **两个开源工具的能力**：Docling 的 PDF 解析覆盖版面、阅读顺序、表格结构、代码和公式，支持对扫描件做 OCR，可导出 Markdown、HTML 和无损 JSON。MinerU 把 PDF 和 Office 文档转成 Markdown 或 JSON，近期版本的改进集中在版面检测、表格解析和公式上。
- **怎么选**：没有通用最好的解析器，用同一批标注过的文档横向比较。普通文档先走便宜的解析，只对复杂版面和高价值文档用视觉模型。

统一转成 Markdown 的理由：

|好处|说明|
|---|---|
|**边界显式**|`#` 的个数就是标题层级，列表、代码块、表格自带起止位置，分块可以直接沿这些边界切|
|**噪声少**|没有 HTML 的标签属性、导航和脚本，同样的内容占用更少的 Token|
|**便于增量更新**|局部修改容易定位，没改的部分可以复用已有的块和向量|
|**下游只处理一种格式**|分块、向量化、建索引不用为每种文件各写一套|

Markdown 表达不了的页码和坐标另存为元数据，出错时靠它定位到原文件的哪一页、哪个区域。

### 1.3 分块策略

**结构清晰的文档按结构切，否则用递归切分作为默认方案；语义切分和 Agentic Chunking 成本高，只适合更新少、值得投入的文档。** 同一个知识库可以按文档类型用不同的策略。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 388" width="880" height="388" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="879" height="387" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="28" y="41.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">固定长度切分</text>
<text x="28" y="64.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">每隔固定长度切一刀</text>
<text x="308" y="41.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">递归切分</text>
<text x="308" y="64.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">先按空行切，放不下再按换行</text>
<text x="588" y="41.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">结构切分</text>
<text x="588" y="64.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">按标题和表格的边界切</text>
<rect x="28" y="92" width="150" height="88" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="28" y="182" width="150" height="88" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="28" y="272" width="150" height="70" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="36" y="104.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="bold">## 3.1 交通</text>
<rect x="36" y="115" width="134" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<rect x="36" y="133" width="96" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<text x="36" y="176.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="bold">## 3.2 住宿标准</text>
<rect x="36" y="187" width="120" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<rect x="36" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="81" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="126" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="36" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="81" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="126" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="36" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="81" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="126" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="36" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="81" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="126" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="36" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="81" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="126" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<text x="36" y="338.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">该标准自 2025 年起执行</text>
<line x1="22" y1="181" x2="184" y2="181" stroke="#dc2626" stroke-width="1.6" stroke-dasharray="4 3"/>
<text x="190" y="185.3" font-size="12" fill="#dc2626" text-anchor="start" font-weight="normal">标题与正文分开</text>
<line x1="22" y1="271" x2="184" y2="271" stroke="#dc2626" stroke-width="1.6" stroke-dasharray="4 3"/>
<text x="190" y="275.3" font-size="12" fill="#dc2626" text-anchor="start" font-weight="normal">表格被切断</text>
<rect x="308" y="92" width="150" height="52" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="308" y="164" width="150" height="34" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="308" y="218" width="150" height="70" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="308" y="290" width="150" height="52" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="316" y="104.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="bold">## 3.1 交通</text>
<rect x="316" y="115" width="134" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<rect x="316" y="133" width="96" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<text x="316" y="176.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="bold">## 3.2 住宿标准</text>
<rect x="316" y="187" width="120" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<rect x="316" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="361" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="406" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="316" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="361" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="406" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="316" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="361" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="406" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="316" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="361" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="406" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="316" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="361" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="406" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<text x="316" y="338.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">该标准自 2025 年起执行</text>
<text x="470" y="302.3" font-size="12" fill="#d97706" text-anchor="start" font-weight="normal">这一行没有表头</text>
<text x="470" y="338.3" font-size="12" fill="#d97706" text-anchor="start" font-weight="normal">不知属于哪一节</text>
<rect x="588" y="92" width="150" height="52" rx="5" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<rect x="588" y="164" width="150" height="34" rx="5" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<rect x="588" y="218" width="150" height="88" rx="5" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<rect x="588" y="326" width="150" height="16" rx="5" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="596" y="104.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="bold">## 3.1 交通</text>
<rect x="596" y="115" width="134" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<rect x="596" y="133" width="96" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<text x="596" y="176.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="bold">## 3.2 住宿标准</text>
<rect x="596" y="187" width="120" height="6" rx="3" fill="#9ca3af" stroke="none" stroke-width="0"/>
<rect x="596" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="641" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="686" y="219" width="44" height="14" rx="1" fill="#9ca3af" stroke="#6b7280" stroke-width="0.8"/>
<rect x="596" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="641" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="686" y="237" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="596" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="641" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="686" y="255" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="596" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="641" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="686" y="273" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="596" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="641" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<rect x="686" y="291" width="44" height="14" rx="1" fill="#ffffff" stroke="#6b7280" stroke-width="0.8"/>
<text x="596" y="338.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">该标准自 2025 年起执行</text>
<rect x="748" y="108" width="64.88" height="20" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1"/>
<text x="780.44" y="122.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">3.1 交通</text>
<rect x="748" y="171" width="88.88" height="20" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1"/>
<text x="792.44" y="185.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">3.2 住宿标准</text>
<rect x="748" y="234" width="88.88" height="20" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1"/>
<text x="792.44" y="248.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">3.2 住宿标准</text>
<text x="750" y="284.3" font-size="12" fill="#059669" text-anchor="start" font-weight="normal">整表一块</text>
<rect x="748" y="324" width="88.88" height="20" rx="10" fill="#d1fae5" stroke="#10b981" stroke-width="1"/>
<text x="792.44" y="338.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">3.2 住宿标准</text>
<text x="28" y="370.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">边界与内容无关</text>
<text x="308" y="370.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">边界落在段落和行之间</text>
<text x="588" y="370.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">边界与文档结构一致，每块带章节路径</text>
</svg>


|策略|怎么切|优点|问题|适合什么|
|---|---|---|---|---|
|**固定长度切分（Fixed-size）**|每隔固定的 Token 数或字符数切一刀|实现简单，块长可控，可作评测基线|不看段落、表格、代码块的边界，会把条件和结论切开|日志、结构不清的纯文本|
|**递归切分（Recursive）**|按分隔符的优先级逐级回退：先按段落，放不下再按换行、句子，最后才按字符硬切|尽量保住段落和句子，块长仍然可控|不认识标题层级，超长表格仍会被切开|结构不规范的通用文档，作为默认起点|
|**结构切分（Structure-aware）**|按标题、条款、列表、表格、代码块的边界切，超长的节在节内再递归切|边界与作者的组织方式一致，章节路径可以直接写进元数据|块长不均匀，依赖解析质量|Markdown 技术文档、制度、法规合同|
|**语义切分（Semantic）**|先拆成句子，计算相邻句子的 Embedding 距离，在距离突变处断开，并设最小、最大块长兜底|没有标题、主题混杂的文档也能找到主题边界|建库时要给大量句子算 Embedding，文档一改就要重算|更新少、主题混杂的文档|
|**滑动窗口（Sliding Window）**|窗口长度固定，相邻两块重叠一部分|边界处的句子在前后两块里都有|索引变大，召回结果里重复内容增多|与固定长度或递归切分搭配|
|**Agentic Chunking**|让 LLM 读过文档后判断边界|能按含义和业务规则划分|成本高、速度慢|数量少的高价值文档，如合同|

- **“语义分块”有两种叫法**：有的资料用它指按段落、章节、标题切，有的专指按相邻句子的 Embedding 距离找断点。这里把前者叫结构切分，后者叫语义切分。
- **中文要补分隔符**：LangChain 的 `RecursiveCharacterTextSplitter` 默认分隔符是 `["\n\n", "\n", " ", ""]`，依次是空行、换行、空格、单个字符。中文词与词之间没有空格，照默认设置会在句子中间硬切，要把“。”“，”“、”等标点加进分隔符列表。
- **结构切分的兜底**：过长的节按子标题、段落继续拆，过短的块并入相邻块。文档没有标题时不伪造层级，退回递归切分并记下段落序号。法规、合同按编、章、节、条、款切，一条之内不切断。
- **语义切分不适合的情况**：文档频繁更新，文档本身结构清晰，或者问题主要是查编号、字段、配置项。
- **人工干预**：自动切分处理不好的跨页表格、图文分离，靠三种手段修正：给某类文档配置切分规则，上传时人工标出断点，从线上答错的问题追到源头的块再改。改完只重算受影响的块。

这些做法在框架里的名字：

|做法|框架里的名字|它做什么|
|---|---|---|
|**递归切分**|LangChain `RecursiveCharacterTextSplitter`|按分隔符列表逐级回退|
|**语义切分**|LlamaIndex `SemanticSplitterNodeParser`|用 Embedding 相似度自适应地选句间断点|
|**句子窗口**|LlamaIndex `SentenceWindowNodeParser`|切成单句，把前后的句子存进元数据|
|**分层切分与自动合并**|LlamaIndex `HierarchicalNodeParser` + `AutoMergingRetriever`|切成多层节点并保留父节点引用；同一父节点下多数子节点被命中时，换成父节点|

### 1.4 块大小与重叠

**块大小没有通用数值：查单个事实的问题偏小块，需要跨段落分析的问题偏大块；先按文档类型选一个起点，再用同一批问题对比后定。** 块太小，一块里只剩半句话，缺主语和条件；块太大，多个主题挤在一个向量里，匹配变差，还把无关内容带进上下文。重叠让边界处的句子在前后两块里都出现，比例过大则索引变大、召回结果里重复内容变多。

几份资料给的起点并不一致，单位也不同。token 和字符不能直接换算，下表照各自的原单位列出：

|来源|块大小|重叠|条件|
|---|---|---|---|
|**《Agent 面试 800 问》**|256～1024 token；小于 200 token 语义不完整，大于 1500 token 噪声多|块大小的 10%～20%|512 token 只能当基线|
|**JavaGuide**|FAQ、短政策、接口说明 200～500 token；技术文档、教程 400～800 token|512 token 的块配 50～100 token；或 10%～15%|只用于第一轮实验；法规合同按条款切，代码按类和函数切|
|**按文档类型细分的经验值**|一处写 300～500 token；一处按类型写：技术文档 400～600 token，报告和论文 800～1000 token，法规和医疗 1000～2000 token；还有一处按字符写：技术文档 400～800 字符，学术文章 800～1200 字符|按类型 20～200 token；或 15%～20%|同一本书不同页面的数值和单位不一致|
|**LlamaIndex 默认值**|1024（文档只写了数字，没写单位）|20|框架的默认值，不是建议值|
|**NVIDIA 分块基准**|事实型问题 256～512 token；分析型问题 1024 token 或页面级；2048 token 反而更差|只试了 10%、15%、20%，15% 最好|5 个数据集，指标是回答准确率；重叠只在 FinanceBench、1024 token 的块上试过，不是完整的网格搜索|

- **NVIDIA 分块基准的细节**：按页切的平均准确率是 0.648，标准差 0.107，在各种切法里最低，也就是最稳。但在 FinanceBench 上，1024 token 的块（0.579）略高于按页切（0.566），2048 token 降到 0.506。
- **按页切有前提**：只对版面本身有意义的文档成立，例如财报。Word 导出的流式排版，分页处没有语义，按页切没有收益。

定块大小的步骤：

|步骤|做什么|例子|
|---|---|---|
|**固定评测问题**|选一批真实问题并标好证据，事实型和分析型都要有|Q1（查一个数字）和 Q4（跨版本对比）都放进去|
|**只改块大小**|解析器、Embedding 模型、检索参数都不动，为每个候选值各建一份索引|256、512、1024 token 三份索引|
|**比检索和回答**|在同一批问题上比较检索指标、回答正确率、平均上下文 Token 数和成本|可能出现：256 时 Q1 命中更准，Q4 的证据却散成很多块|
|**定下来并记版本**|保留当前语料上最合适的一组，写进 `chunk_strategy_version`；重叠比例用同样的办法再测一轮|制度类和 FAQ 类可以各用一组参数|

- **末尾的短块**：1000 token 的内容按 400 切，剩下的 200 不必为了凑满向前复制，可以留作短块，或在不破坏语义时并入前一块。
- **不靠重叠保完整**：代码、条款、独立表格优先保持单元完整，只有单元内部超长时才用重叠切分。

### 1.5 特殊内容：代码、表格、图片

**代码块和表格是不能切断的单元：解析时先把它们标出来单独成块，再切剩下的正文；长表按行拆时每块重复表头；图片转成文字描述入库，并保留原图的引用。**

|内容|不处理会怎样|入库时怎么处理|例子|
|---|---|---|---|
|**代码块**|从中间切开后，语法和含义都不完整|整块作为一个块，超长时按函数或类的边界切；把代码前的说明文字或一句自然语言摘要一起索引，命中后返回原始代码|处理 `E1042` 的示例代码与它前面的说明句放在同一块|
|**表格**|拉平成纯文本后，表头、行名和数值脱节；从中间切开后，下半截没有表头|还原成 Markdown 或 HTML 表格，整表一块；超长时按行拆，每块顶部重复完整表头；另为表格写一句摘要建索引，命中后带回整表|住宿标准大表按职级拆成几块，每块都带职级、城市级别、每晚上限的表头；错误码表每行拼成“错误码、含义、处理办法”的独立条目|
|**图片**|直接丢掉，流程图、架构图、报错截图里的信息就没有证据|先滤掉 Logo 和装饰图；用 OCR 提取图中文字，用多模态模型结合图题和前后段落生成描述，描述与所在段落放进同一块，元数据里保留原图地址|技术文档里的架构图存进对象存储，块里是对组件和调用方向的文字描述，外加原图地址|

- **先识别后切分**：解析时先标出代码块、表格、图片的起止位置，再对剩下的正文做常规切分。切完后检查有没有块边界落在表格内部，有就合并，或把表格单独提出来。
- **检索用摘要，返回用原文**：代码和表格的原文不适合直接做语义匹配，所以让摘要负责被检索到，原始内容负责给模型看。
- **经验阈值（需实测）**：代码块在 2000 token 以内整块保留，超过再按函数或类切；表格在 20 行以内整表一块。
- **跨页表格**：合并成一张表，保留每行的页码，引用时才能定位到原页。
- **评测要覆盖**：评测集里要有专门问表格和代码的问题，例如 Q1 和 Q2。

### 1.6 语义丢失与补救

**块切出来之后，它依赖的主语、条件和表头可能留在块外；Embedding 一次只编码一个块，块外的信息进不了向量，所以要在入库时把上下文写进块里。** 例如 2025 版《差旅报销制度》“3.2 住宿标准”一节的末尾有一句“该标准自 2025 年 1 月 1 日起执行”。这句话单独成块后，块里既没有“差旅”也没有“住宿”，问 Q1 时匹配不上；就算被召回，模型也不知道“该标准”是哪个标准、哪一版。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 428" width="880" height="428" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="879" height="427" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="20" width="280" height="388" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="49.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">原始块：主语留在块外</text>
<rect x="36" y="66" width="248" height="52" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="160" y="87.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">块外：《差旅报销制度》2025 版</text>
<text x="160" y="106.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">3.2 住宿标准</text>
<line x1="160" y1="120" x2="160" y2="140" stroke="#6b7280" stroke-width="1.5" stroke-dasharray="3 3"/>
<rect x="36" y="142" width="248" height="40" rx="6" fill="#ffffff" stroke="#ef4444" stroke-width="1.2"/>
<text x="160" y="166.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">该标准自 2025 年 1 月 1 日起执行</text>
<text x="160" y="204.3" font-size="12" fill="#dc2626" text-anchor="middle" font-weight="normal">“该标准”指哪个？块里没有</text>
<line x1="160" y1="216" x2="160" y2="244" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="80" y="246" width="160" height="40" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="160.0" y="270.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">单块 Embedding</text>
<line x1="160" y1="288" x2="160" y2="314" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="104" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="118" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="132" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="146" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="160" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="174" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="188" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<rect x="202" y="318" width="11" height="11" rx="2" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1"/>
<text x="160" y="354.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">向量里没有“差旅”“住宿”</text>
<text x="160" y="380.3" font-size="12" fill="#dc2626" text-anchor="middle" font-weight="normal">问“住宿每晚能报多少”匹配不上</text>
<rect x="320" y="20" width="540" height="188" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="336" y="49.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">Contextual Chunking</text>
<text x="488" y="48.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">先让 LLM 补一句上下文，再建索引</text>
<rect x="336" y="66" width="110" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="391.0" y="86.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">整篇文档</text>
<text x="391.0" y="107.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">+ 当前块</text>
<line x1="448" y1="92" x2="468" y2="92" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="470" y="66" width="120" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="530.0" y="86.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">LLM 写背景说明</text>
<text x="530.0" y="107.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">50～100 token</text>
<line x1="592" y1="92" x2="612" y2="92" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="614" y="66" width="230" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="729" y="86.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">出自 2025 版差旅制度“住宿标准”一节</text>
<text x="729" y="106.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">该标准自 2025 年 1 月 1 日起执行</text>
<line x1="729" y1="120" x2="729" y2="144" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="614" y="146" width="230" height="40" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="729.0" y="170.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">Embedding + BM25 索引</text>
<text x="336" y="170.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">背景说明拼在块前，一起进向量索引和关键词索引</text>
<rect x="320" y="220" width="540" height="188" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="336" y="249.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">Late Chunking</text>
<text x="444" y="248.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">先整篇过 Embedding 模型，再按块池化</text>
<rect x="336" y="274" width="84" height="48" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="378.0" y="302.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">整篇文档</text>
<line x1="422" y1="298" x2="442" y2="298" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="444" y="274" width="138" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="513.0" y="292.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">Embedding 模型</text>
<text x="513.0" y="313.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">长上下文，整篇输入</text>
<line x1="584" y1="298" x2="604" y2="298" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="728.0" y="274.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">每个 Token 的向量（都看过全文）</text>
<rect x="608" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="623" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="638" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="653" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="668" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="692" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="707" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="722" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="737" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="752" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="776" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="791" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="806" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="821" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<rect x="836" y="292" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1"/>
<path d="M608,310 V316 H680 V310" fill="none" stroke="#6b7280" stroke-width="1.2" stroke-linejoin="round"/>
<line x1="644.0" y1="318" x2="644.0" y2="355" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="608.0" y="358" width="72" height="32" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="644.0" y="378.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">块 1 向量</text>
<path d="M692,310 V316 H764 V310" fill="none" stroke="#6b7280" stroke-width="1.2" stroke-linejoin="round"/>
<line x1="728.0" y1="318" x2="728.0" y2="355" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="692.0" y="358" width="72" height="32" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="728.0" y="378.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">块 2 向量</text>
<path d="M776,310 V316 H848 V310" fill="none" stroke="#6b7280" stroke-width="1.2" stroke-linejoin="round"/>
<line x1="812.0" y1="318" x2="812.0" y2="355" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="776.0" y="358" width="72" height="32" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="812.0" y="378.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">块 3 向量</text>
<text x="594" y="378.3" font-size="12" fill="#6b7280" text-anchor="end" font-weight="normal">按块边界做平均池化 →</text>
</svg>


|丢了什么|例子|
|---|---|
|**指代和背景**|“该标准自 2025 年 1 月 1 日起执行”，块里没有所属章节，不知道指哪个标准|
|**条件与结论**|住宿上限在一块，“超出部分须事先审批”的例外条款被切到下一块|
|**表头与行列**|住宿标准表被拉平成一串数字，分不清哪个数对应哪个职级、哪类城市|
|**专有名词**|OCR 把 `E1042` 认成 `E1O42`，关键词检索和向量检索都命不中|

四种补救按改造成本从低到高排列，先做便宜的，不够再往后加：

|补救办法|做法|成本|何时用|
|---|---|---|---|
|**标题路径回填**|把文档标题和各级章节标题拼在块的开头，同时写进 `section_path`|几乎不增加计算|默认就做，文档有标题层级即可|
|**摘要或假设问题**|为块生成摘要，或 2～3 个用户可能会问的问题，它们的向量都指向原块|每块一次 LLM 调用，内容更新后要重新生成|用户的口语和文档的书面说法差距大；先在高频答错的问题上试|
|**Contextual Chunking（上下文增强切分）**|把整篇文档和当前块交给 LLM，写一段 50～100 token 的背景说明，拼在块前，再建向量索引和 BM25 索引|每块一次 LLM 调用，可以用提示缓存（Prompt Caching）降低反复读全文的费用|标题路径补不回指代和适用范围，文档又值得这笔离线成本|
|**Late Chunking（延迟切分）**|先把整篇文档送进长上下文 Embedding 模型，得到每个 Token 的向量，再按块边界分别做平均池化（Mean Pooling）|只用 Embedding 模型，不需要额外训练；文档长度受模型输入上限限制|自己部署了支持长输入的 Embedding 模型，不想增加 LLM 调用|

回填后的块是这样的：

```text
[差旅报销制度（2025 版） > 第三章 费用标准 > 3.2 住宿标准] 该标准自 2025 年 1 月 1 日起执行
```

Anthropic 把 Contextual Chunking 这套做法叫 Contextual Retrieval，向量一路叫 Contextual Embeddings，关键词一路叫 Contextual BM25。它的实验用 top-20 检索失败率衡量，即相关内容没有进入前 20 个块的比例（1 − recall@20）：

|配置|top-20 检索失败率|相对基线的降幅|
|---|---|---|
|**不加背景说明（基线）**|5.7%|—|
|**Contextual Embeddings**|3.7%|35%|
|**再加 Contextual BM25**|2.9%|49%|
|**再加重排**|1.9%|67%|

- **数字的条件**：多个知识领域的平均值，Embedding 用 Gemini Text 004，背景说明由 Claude 3 Haiku 生成。
- **降幅是相对值**：(5.7 − 3.7) / 5.7 ≈ 35%，不是下降 35 个百分点。
- **Late Chunking 的前提**：做法出自 Jina AI 2024 年的同名论文。块边界仍要事先定好；整篇文档要放得进 Embedding 模型，例如 jina-embeddings-v2 最多支持 8192 token。

### 1.7 父子索引

**检索想要小块（语义集中，匹配准），生成想要大块（前因后果完整）；父子索引（Parent-Child Index，也叫 small-to-big）把两者分开：用子块建索引和匹配，命中后按 `parent_id` 取回父块送进上下文。** 代价是多维护一份父块存储，检索后多一次按主键的批量回查。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 344" width="880" height="344" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="879" height="343" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="20" y="16" width="840" height="150" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="43.0" font-size="14" fill="#065f46" text-anchor="start" font-weight="bold">离线建库</text>
<rect x="40" y="56" width="270" height="96" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="52" y="78.3" font-size="12" fill="#1f2937" text-anchor="start" font-weight="normal">父块 P7：“3.2 住宿标准”整节</text>
<rect x="52" y="102" width="76" height="36" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="90.0" y="124.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">子块 c1</text>
<rect x="136" y="102" width="76" height="36" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="174.0" y="124.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">子块 c2</text>
<rect x="220" y="102" width="76" height="36" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="258.0" y="124.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">子块 c3</text>
<rect x="350" y="96" width="170" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="435.0" y="114.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">向量索引</text>
<text x="435.0" y="135.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">只存子块的向量</text>
<rect x="572" y="96" width="170" height="48" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="657.0" y="114.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">文档库</text>
<text x="657.0" y="135.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">存父块原文</text>
<line x1="312" y1="120.0" x2="347" y2="120.0" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<path d="M312,74 H657.0 V93" fill="none" stroke="#059669" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-green)"/>
<text x="483.5" y="68.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">父块按 parent_id 存放</text>
<rect x="20" y="196" width="840" height="132" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="223.0" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">在线检索</text>
<rect x="40" y="244" width="200" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="140.0" y="262.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">问题 Q1</text>
<text x="140.0" y="283.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">一线城市住宿每晚报多少</text>
<rect x="350" y="244" width="170" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="435.0" y="262.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">匹配子块</text>
<text x="435.0" y="283.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">命中 c2</text>
<rect x="572" y="244" width="170" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="657.0" y="262.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">按 parent_id 取父块</text>
<text x="657.0" y="283.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">c2 → P7，去重</text>
<rect x="772" y="244" width="80" height="48" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="812.0" y="262.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">送去重排</text>
<text x="812.0" y="283.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">再进上下文</text>
<line x1="242" y1="268.0" x2="347" y2="268.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="522" y1="268.0" x2="569" y2="268.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="744" y1="268.0" x2="769" y2="268.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="435.0" y1="241" x2="435.0" y2="147" stroke="#2563eb" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-blue)" marker-start="url(#s-blue)"/>
<text x="443.0" y="185.3" font-size="12" fill="#2563eb" text-anchor="start" font-weight="normal">查子块</text>
<line x1="657.0" y1="241" x2="657.0" y2="147" stroke="#2563eb" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-blue)" marker-start="url(#s-blue)"/>
<text x="665.0" y="185.3" font-size="12" fill="#2563eb" text-anchor="start" font-weight="normal">取回整节</text>
<text x="450" y="314.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">模型拿到的是整节：表头、适用职级和执行时间都在</text>
</svg>


|阶段|步骤|例子|
|---|---|---|
|**离线**|把文档切成父块，再把每个父块切成子块，子块记下 `parent_id`|父块是“3.2 住宿标准”整节，子块是其中的一段或表格的几行|
|**离线**|只给子块生成向量、建索引，父块原文存进文档库|向量索引里只有子块 c1、c2、c3|
|**在线**|用问题匹配子块|Q1 命中写着“一线城市”的子块 c2|
|**在线**|按 `parent_id` 去重后取回父块，再送去重排和上下文|模型拿到整节，表头、适用职级和执行时间都在|

父块和子块的大小都是经验值，需要实测：

|来源|子块|父块|
|---|---|---|
|**《Agent 面试 800 问》**|100～200 字|500～1000 字|
|**JavaGuide**|约 200～400 token，另一处的例子是 300 token|约 1000～1500 token 或所属章节，另一处的例子是 1200 token|

句子窗口和自动合并是同一思路的两种变体，区别在父块怎么来、什么时候换：

|做法|用什么匹配|返回什么|与父子索引的区别|
|---|---|---|---|
|**父子索引**|子块|子块所属的父块|父块预先切好，命中就换|
|**句子窗口**|单个句子|这句话加上前后若干句|没有预先切好的父块，返回的是命中句子周围的一个窗口|
|**自动合并**|多层节点里最小的一层|同一父节点下多数子节点被命中时返回父节点，否则仍返回子节点|换不换由命中情况决定|

- **何时引入**：答错的问题显示“小块命中了，但回答缺前置条件”时再引入，适合长篇技术手册、制度汇编、故障排查指南。客服 FAQ 一问一答本身完整，不需要。
- **层数可以更多**：文档摘要、段落、句子三层，先定位文档，再定位段落，最后到句子。LlamaIndex 文档里分层切分的例子用的是 2048、512、128 三层（示例值，不是默认值）。

### 1.8 元数据与数据模型

**来源、章节路径、版本、权限、Embedding 版本、切分策略版本都要在入库时落成字段；过滤、引用、更新、排查都靠这些字段，事后补不回来。** 元数据（Metadata）不全时，常见的后果是无法按版本过滤、答案给不出出处、换模型时不知道哪些向量是旧的。

|字段|含义|谁用它|例子|
|---|---|---|---|
|`doc_id`|业务文档的稳定身份，换版本不变|更新、引用|《差旅报销制度》|
|`version_id`|文档某一版的不可变快照|过滤、引用、更新|2023 版和 2025 版各一个|
|`chunk_id`|块的稳定主键，也是写入向量库时的幂等键|引用、更新、排查|回答里的引用指到具体的块|
|`parent_id`|所属的父块|父子索引回查|子块 c2 指向“3.2 住宿标准”整节|
|`source`、`title`|来源系统或文件地址，文档标题|引用、排查|制度库里的 PDF 文件|
|`section_path`|从文档标题到当前小节的章节路径|引用、过滤，也拼进块里参与检索|差旅报销制度 > 第三章 > 3.2 住宿标准|
|`page`|所在页码，跨页的块记起止页|引用|住宿标准表在第 5～6 页|
|`content_hash`|块正文的哈希|更新（内容没变就跳过向量化）、去重|FAQ 每天更新，只重算变了的条目|
|`is_deleted`|软删除标记|过滤（默认只查未删除的）、更新|下线的旧 FAQ|
|`tenant_id`、`acl`|所属租户，能访问的角色或用户|过滤（召回前生效）|2025 版附录只对正式员工可见|
|`created_at`、`updated_at`|创建和更新时间|过滤（时效）、排查|只查今年更新过的制度|
|`embedding_model_version`|生成向量用的模型和版本|更新、排查（防止新旧向量混用）|换模型后找出还没重算的块|
|`chunk_strategy_version`|切分方式、块大小、重叠比例的版本|更新、排查（评测结果能对应到某次切分）|块大小从 512 改成 256 后的那一批|

文档、解析结果、块和向量不要塞进一张宽表，至少拆成五类实体，用稳定的 ID 关联：

|实体|存什么|放在哪|
|---|---|---|
|**文档**|业务身份、数据源、负责人、当前有效版本|关系型数据库|
|**文档版本**|内容哈希、原始文件地址、解析状态|关系型数据库，原始文件进对象存储|
|**块**|正文、章节路径、页码、内容哈希|关系型数据库和关键词索引|
|**向量**|对应的 `chunk_id`、模型版本、维度|向量库|
|**权限绑定**|资源、角色或租户、有效期|关系型数据库|

- **向量库不是唯一的事实来源**：权威的元数据和状态放在关系型数据库，向量库只负责近邻检索，丢了可以重建。
- **块属于不可变的版本**：一个块只属于一个文档版本，回答绑定到具体的版本和块，不能只记“来自某文档”。
- **能沿血缘删除**：删除文档或撤销权限时，能顺着 ID 找到相关的索引、缓存和派生摘要。
- **重跑幂等**：同一份内容哈希加同一个管线版本重跑，结果不变。
- **换模型不覆盖**：升级 Embedding 模型时新增一批向量和索引版本，旧向量在切换完成后再回收。

## 2 向量化与向量索引

**Embedding 把“语义相近”变成“向量距离相近”，近似最近邻（ANN）索引再用少量召回损失换查询速度。模型、索引参数和向量库都没有通用答案：公开榜单、默认值和别人给的规模数字只用来筛候选，最后要在自己的语料和问题上实测再定。**

### 2.1 Embedding 与相似度

**向量维度不是越高越好；向量归一化后，余弦、内积、欧氏距离排出的顺序一致，度量要与模型训练时一致。** **嵌入（Embedding）** 把一段文本映射成固定长度的稠密向量，语义相近的文本向量也相近：“住宿每晚能报多少”和“酒店报销上限”没有共同的词，向量却靠得很近。单个维度没有可解释的含义，语义分布在许多维度的组合上。

```text
余弦相似度   cos(a, b) = (a · b) / (|a| × |b|)
内积         a · b = Σ a_i × b_i
欧氏距离     d(a, b) = sqrt( Σ (a_i − b_i)^2 )
归一化后     |a| = |b| = 1  时  cos(a, b) = a · b，d(a, b)^2 = 2 − 2 × (a · b)
```

|度量|取值范围|何时用|pgvector 运算符|pgvector 的 operator class|
|---|---|---|---|---|
|**余弦相似度**|−1 到 1，越大越相似|文本检索最常用：只看方向，不受向量长度影响|`<=>`，返回余弦距离（1 − 余弦相似度）|`vector_cosine_ops`|
|**内积**|没有固定范围，越大越相似|向量已归一化，想省掉求模的计算|`<#>`，返回负内积|`vector_ip_ops`|
|**欧氏距离（L2）**|0 到正无穷，越小越相似|模型或索引明确按 L2 优化|`<->`|`vector_l2_ops`|

- **排序一致是数学事实**：由公式最后一行，归一化后内积越大，余弦就越大、欧氏距离就越小。向量有没有归一化要看模型卡，不能默认。
- **两处要对齐**：度量按模型卡推荐的选；查询运算符要和建索引时的 operator class 对应，否则用不上索引。

|维度相关的事实|说明|例子|
|---|---|---|
|**常见取值**|768、1024、1536、3072|bge-large-zh-v1.5 是 1024 维，text-embedding-3-large 默认 3072 维|
|**成本与维度成正比**|存储、内存和每次距离计算都随维度线性增长|100 万个块、1024 维，逐个比较一遍约做 100 万 × 1024 次乘法|
|**向量可以截短**|**Matryoshka 表示学习（Matryoshka Representation Learning，MRL）** 是 Kusupati 等人 2022 年提出的训练方法，让一个向量按从粗到细的粒度编码信息|OpenAI 的指南说明，text-embedding-3 可以用 `dimensions` 参数去掉末尾的维度，用的是这类技术|
|**截短之后**|手动截短要重新归一化，并用评测集确认召回掉了多少|客服 FAQ 量大、问法简单，可以先试短一些的维度|

各资料给的维度起点不同，都是经验值，需实测：

|来源|建议|
|---|---|
|**《Agent 面试 800 问》**|768 维是常见的平衡点；256～384 维只适合简单场景|
|**按数据规模调维度的经验值**|通用场景用 1024 维；千万级数据降到 512～768 维|

### 2.2 Embedding 模型选型

**先按语言、输入长度、部署约束筛掉不能用的候选，再固定语料和切分，只换模型，逐题比较。** 筛选看模型卡和 API 文档，比较看自己的数据。

|筛选条件|要核对什么|例子|
|---|---|---|
|**语言与内容类型**|语料的语言；有没有缩写、错误码、表格文本|制度是中文，技术文档中英混排，只支持英文的模型先排除|
|**最大输入长度**|块会不会超长；超长时怎么截断|住宿标准表所在的块超过上限，表的后半截不会进向量|
|**维度**|存储和检索成本能否接受；能不能截短|3072 维的存储是 1024 维的 3 倍|
|**部署方式**|数据能否外发；调 API 还是自己部署；许可与限流|差旅制度有仅正式员工可见的附录，先确认能不能发给外部 API|
|**成本**|API 按量计费，自部署要算 GPU 和运维；全量重算一遍要多少钱|换模型时三类文档都要重新向量化|

常见模型在官方文档和模型卡里查得到的事实如下，“—”表示所查页面没有写：

|模型|默认维度|最大输入|其他特点|
|---|---|---|---|
|**OpenAI text-embedding-3-small**|1536|8192 token|可用 `dimensions` 参数截短|
|**OpenAI text-embedding-3-large**|3072|8192 token|同上|
|**Cohere embed-multilingual-v3.0**|1024|512 token|embed-english-v3.0 的维度和长度相同|
|**Cohere embed-v4.0**|1536|128k token|维度可选 256、512、1024、1536|
|**BAAI bge-large-zh-v1.5**|1024|—|取 [CLS] 向量并做 L2 归一化；检索指令只加在查询上|
|**BAAI BGE-M3**|1024|8192 token|支持 100 多种语言；同时支持稠密、稀疏、多向量三种检索；查询不用加指令|

**MTEB（Massive Text Embedding Benchmark）** 是 Muennighoff 等人 2022 年发布的公开基准，论文版本有 8 类任务、58 个数据集、112 种语言。榜单排名适合找候选，不能代替实测：

- **数据不同**：榜单里没有内部缩写、错误码和制度表格，通用分数说明不了模型能否分清“2023 版”和“2025 版”。
- **平均分掩盖分项**：总分是多类任务的平均，RAG 只关心检索这一类。
- **口径不同**：各处引用的数据集范围不一样，例如 BGE 模型卡的英文成绩表头是 Average (56)，与论文的 58 个数据集不是同一口径。

|步骤|做什么|为什么|
|---|---|---|
|**1 固定语料和切分**|所有候选模型读同一批块，不同时改切分和索引参数|同时改几样，就分不清差异来自哪里|
|**2 固定问题集**|覆盖自然语言问法、编号和专名、带条件的问题；证据标到具体的块|Q1 的证据是“2025 版住宿标准表”那一块，不是整份制度|
|**3 只换模型**|文档和查询都用候选模型重新编码；候选数量、过滤条件不变|多返回几条候选，证据自然更容易出现，这不算模型的提升|
|**4 先用精确检索**|在规模可控的语料上先用 Flat 比，再换成线上用的索引|把“模型没召回”和“近似索引漏掉”分开|
|**5 逐题记录**|每题记下证据块进没进候选、排第几，按问题类型分组看|整体变好，可能掩盖 Q2 这类错误码问题的退步|

|常见错误|表现与后果|怎么改|
|---|---|---|
|**没按模型卡区分查询和文档的编码方式**|该加的指令没加，或换了模型还留着：bge-large-zh-v1.5 的检索指令只加在查询上、文档不加，BGE-M3 则不需要指令|核对实际送进模型的文本，换模型时再核对一次|
|**查询和文档用了不同的模型或版本**|两套向量不在同一个空间，维度相同也不能混用|两侧用同一模型，版本写进 `embedding_model_version`|
|**度量或归一化与模型卡不一致**|距离不再反映相关性|按模型卡设置度量、前缀和归一化|
|**直接比较两个模型的相似度分数**|分数分布不同，A 的 0.9 不代表比 B 的 0.7 更准|比同一道题的证据块排第几|

### 2.3 检索模型微调

**通用模型在专业领域不够用时才微调，关键是难负例。** 微调出来的是一个新模型，文档要全部重新向量化，所以先确认问题不能靠切分、关键词检索或重排解决。

|判断项|值得微调|先不微调|
|---|---|---|
|**失败类型**|证据块长期进不了候选，原因是内部缩写、领域术语被当成日常用语|证据块在候选里但排得靠后，先加重排；查询里是编号、错误码，先加关键词检索|
|**数据**|有真实问题和标注好的证据块，还能留出一部分不参与训练|样例太少，连评测集都凑不齐|
|**模型**|用的是开源模型，可以自己训练和部署|用的是闭源 API，要先换成能训练的模型|

训练数据由问题、正例、负例组成，**难负例（hard negative）** 指看起来很像、其实不是证据的块：

|数据|从哪里来|例子|
|---|---|---|
|**问题**|线上日志里的真实提问、检索失败的记录|“2025 版一线城市住宿每晚能报多少？”|
|**正例**|人工标注的证据块；点击、采纳这类线上反馈|2025 版住宿标准表里一线城市所在的块|
|**难负例**|用 BM25 或当前模型检索这个问题，取排在前面但不是证据的块|2023 版的同一张住宿标准表；2025 版里讲交通标准的块|
|**随机负例**|同一批训练数据里其他问题的正例|E1042 的处理步骤，一眼就能区分，学不到细节|

损失函数常用 sentence-transformers 的 `MultipleNegativesRankingLoss`（又叫 InfoNCE 或批内负例损失）：输入只要“问题、正例”对，同一批里其他问题的正例自动当负例。批内负例基本是随机负例，所以要把挖出来的难负例加进训练数据，模型才学得到“2023 版”和“2025 版”的差别。重排器（Reranker，给召回的候选块逐条重新打分的模型）也可以微调，数据换成“问题、文档、标签”，难负例同样关键。

|验证项|做法|
|---|---|
|**留出集对比**|在没参与训练的问题上比较微调前后：证据块进没进候选、排第几|
|**按时间切分**|用较早的问题训练、较新的问题验证|
|**回归通用问题**|原来能答对的问题重测一遍；训练轮数不宜多（经验值 1～3 轮，需实测），否则通用能力退化|
|**灰度上线**|先切一部分流量，观察分数分布和误判，再全量切换|

### 2.4 ANN 索引：Flat、HNSW、IVF

**Flat 是精确基准；HNSW 走图，快但吃内存；IVF 分桶，省内存但要调参。** **近似最近邻（Approximate Nearest Neighbor，ANN）** 索引不保证找到真正最近的 K 个向量，只是大概率找到足够近的，换来不用和全部向量逐个比较。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 404" width="900" height="404" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="403" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="16" y="16" width="426" height="372" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="229" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">HNSW：多层图，逐层下降</text>
<rect x="96" y="60" width="330" height="66" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<rect x="96" y="138" width="330" height="66" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<rect x="96" y="216" width="330" height="100" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="32" y="90.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="normal">第 2 层</text>
<text x="32" y="108.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">节点最少</text>
<text x="32" y="175.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="normal">第 1 层</text>
<text x="32" y="261.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="normal">第 0 层</text>
<text x="32" y="279.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">全部节点</text>
<line x1="137.0" y1="246.0" x2="173.0" y2="246.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="191.0" y1="246.0" x2="227.0" y2="246.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="245.0" y1="246.0" x2="281.0" y2="246.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="299.0" y1="246.0" x2="335.0" y2="246.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="353.0" y1="246.0" x2="389.0" y2="246.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="164.0" y1="290.0" x2="200.0" y2="290.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="218.0" y1="290.0" x2="254.0" y2="290.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="272.0" y1="290.0" x2="308.0" y2="290.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="326.0" y1="290.0" x2="362.0" y2="290.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="132.7" y1="253.7" x2="150.3" y2="282.3" stroke="#6b7280" stroke-width="1.5"/>
<line x1="159.7" y1="282.3" x2="177.3" y2="253.7" stroke="#6b7280" stroke-width="1.5"/>
<line x1="186.7" y1="253.7" x2="204.3" y2="282.3" stroke="#6b7280" stroke-width="1.5"/>
<line x1="213.7" y1="282.3" x2="231.3" y2="253.7" stroke="#6b7280" stroke-width="1.5"/>
<line x1="240.7" y1="253.7" x2="258.3" y2="282.3" stroke="#6b7280" stroke-width="1.5"/>
<line x1="267.7" y1="282.3" x2="285.3" y2="253.7" stroke="#6b7280" stroke-width="1.5"/>
<line x1="294.7" y1="253.7" x2="312.3" y2="282.3" stroke="#6b7280" stroke-width="1.5"/>
<line x1="321.7" y1="282.3" x2="339.3" y2="253.7" stroke="#6b7280" stroke-width="1.5"/>
<line x1="348.7" y1="253.7" x2="366.3" y2="282.3" stroke="#6b7280" stroke-width="1.5"/>
<line x1="375.7" y1="282.3" x2="393.3" y2="253.7" stroke="#6b7280" stroke-width="1.5"/>
<line x1="136.8" y1="166.0" x2="200.2" y2="180.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="217.8" y1="180.0" x2="281.2" y2="166.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="298.8" y1="166.0" x2="362.2" y2="180.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="137.0" y1="93.0" x2="281.0" y2="93.0" stroke="#6b7280" stroke-width="1.5"/>
<line x1="139.0" y1="93.0" x2="279.0" y2="93.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="290" y1="105" x2="290" y2="151" stroke="#2563eb" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#e-blue)"/>
<line x1="300.7" y1="166.4" x2="360.3" y2="179.6" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="371" y1="194" x2="371" y2="277" stroke="#2563eb" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#e-blue)"/>
<line x1="365.2" y1="280.6" x2="349.8" y2="255.4" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="360.0" y1="290.0" x2="328.0" y2="290.0" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<circle cx="128" cy="246" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="182" cy="246" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="236" cy="246" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="290" cy="246" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="344" cy="246" r="9" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<circle cx="398" cy="246" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="155" cy="290" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="209" cy="290" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="263" cy="290" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="317" cy="290" r="9" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<circle cx="371" cy="290" r="9" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<circle cx="128" cy="164" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="209" cy="182" r="9" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.5"/>
<circle cx="290" cy="164" r="9" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="371" cy="182" r="9" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="128" cy="93" r="9" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<circle cx="290" cy="93" r="9" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="128" y="76.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">入口</text>
<circle cx="344" cy="93" r="5" fill="#f59e0b" stroke="#78350f" stroke-width="1"/>
<circle cx="344" cy="156" r="5" fill="#f59e0b" stroke="#78350f" stroke-width="1"/>
<circle cx="344" cy="277" r="5" fill="#f59e0b" stroke="#78350f" stroke-width="1"/>
<circle cx="68" cy="340" r="5.5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
<text x="79" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">搜索路径</text>
<circle cx="153.0" cy="340" r="5" fill="#f59e0b" stroke="#78350f" stroke-width="1"/>
<text x="164.0" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">查询向量 q</text>
<circle cx="251.44" cy="340" r="5.5" fill="#d1fae5" stroke="#10b981" stroke-width="1.5"/>
<text x="262.44" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">返回的 K 个近邻</text>
<text x="229" y="370.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">上层按 ef = 1 贪心靠近 q，第 0 层用 ef 个候选细搜</text>
<rect x="458" y="16" width="426" height="372" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="671" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">IVF：分桶，只搜最近的桶</text>
<polygon points="478.0,60.0 603.5,60.0 614.0,155.0 583.6,186.8 478.0,173.8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-linejoin="round"/>
<polygon points="748.4,60.0 864.0,60.0 864.0,197.5 742.0,192.9 723.7,165.6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-linejoin="round"/>
<polygon points="611.0,316.0 478.0,316.0 478.0,173.8 583.6,186.8" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-linejoin="round"/>
<polygon points="864.0,197.5 864.0,316.0 705.6,316.0 742.0,192.9" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-linejoin="round"/>
<polygon points="603.5,60.0 748.4,60.0 723.7,165.6 614.0,155.0" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5" stroke-linejoin="round"/>
<polygon points="705.6,316.0 611.0,316.0 583.6,186.8 614.0,155.0 723.7,165.6 742.0,192.9" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5" stroke-linejoin="round"/>
<line x1="700" y1="172" x2="672" y2="98" stroke="#2563eb" stroke-width="1.2" stroke-dasharray="4 3"/>
<line x1="700" y1="172" x2="660" y2="222" stroke="#2563eb" stroke-width="1.2" stroke-dasharray="4 3"/>
<circle cx="827.1" cy="179.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="555.0" cy="190.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="718.8" cy="257.7" r="3.5" fill="#3b82f6"/>
<circle cx="521.6" cy="141.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="742.2" cy="79.0" r="3.5" fill="#3b82f6"/>
<circle cx="848.4" cy="298.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="545.0" cy="72.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="681.4" cy="83.2" r="3.5" fill="#3b82f6"/>
<circle cx="557.0" cy="126.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="498.1" cy="179.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="649.1" cy="269.5" r="3.5" fill="#3b82f6"/>
<circle cx="796.2" cy="237.5" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="603.0" cy="123.7" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="593.4" cy="85.7" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="769.0" cy="164.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="798.5" cy="161.0" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="839.6" cy="270.7" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="487.2" cy="118.9" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="847.8" cy="163.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="513.9" cy="218.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="773.5" cy="133.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="841.8" cy="249.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="530.4" cy="127.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="524.2" cy="83.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="780.3" cy="111.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="557.2" cy="243.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="535.2" cy="222.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="529.9" cy="169.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="598.9" cy="279.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="564.5" cy="162.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="801.4" cy="221.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="523.9" cy="304.5" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="771.3" cy="147.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="520.2" cy="207.7" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="576.4" cy="212.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="623.8" cy="176.9" r="3.5" fill="#3b82f6"/>
<circle cx="840.0" cy="184.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="698.4" cy="275.2" r="3.5" fill="#3b82f6"/>
<circle cx="821.3" cy="263.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="578.8" cy="114.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="759.1" cy="292.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="559.3" cy="295.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="811.6" cy="212.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="642.1" cy="93.7" r="3.5" fill="#3b82f6"/>
<circle cx="501.2" cy="298.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="574.7" cy="236.7" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="581.6" cy="265.0" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="512.3" cy="123.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="824.6" cy="117.5" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="493.1" cy="133.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="651.0" cy="83.4" r="3.5" fill="#3b82f6"/>
<circle cx="551.9" cy="156.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="697.6" cy="100.3" r="3.5" fill="#3b82f6"/>
<circle cx="620.3" cy="281.0" r="3.5" fill="#3b82f6"/>
<circle cx="847.8" cy="225.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="493.6" cy="285.6" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="745.0" cy="298.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="494.8" cy="220.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="664.5" cy="242.9" r="3.5" fill="#3b82f6"/>
<circle cx="604.4" cy="306.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="758.2" cy="236.5" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="778.9" cy="286.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="616.5" cy="232.1" r="3.5" fill="#3b82f6"/>
<circle cx="818.5" cy="276.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="640.5" cy="257.1" r="3.5" fill="#3b82f6"/>
<circle cx="852.5" cy="278.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="757.5" cy="207.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="713.1" cy="288.1" r="3.5" fill="#3b82f6"/>
<circle cx="581.1" cy="71.7" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="597.8" cy="230.4" r="3.5" fill="#3b82f6"/>
<circle cx="561.5" cy="109.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="820.3" cy="226.1" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="810.9" cy="160.5" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="537.1" cy="187.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="652.8" cy="134.5" r="3.5" fill="#3b82f6"/>
<circle cx="808.2" cy="78.9" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="600.7" cy="257.4" r="3.5" fill="#3b82f6"/>
<circle cx="494.0" cy="101.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="738.9" cy="116.4" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="661.9" cy="111.5" r="3.5" fill="#3b82f6"/>
<circle cx="587.2" cy="151.3" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="820.5" cy="89.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="830.2" cy="240.9" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="625.7" cy="204.4" r="3.5" fill="#3b82f6"/>
<circle cx="726.7" cy="117.8" r="3.5" fill="#3b82f6"/>
<circle cx="752.7" cy="263.8" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="723.1" cy="239.8" r="3.5" fill="#3b82f6"/>
<circle cx="565.5" cy="283.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="684.6" cy="257.2" r="3.5" fill="#3b82f6"/>
<circle cx="517.5" cy="173.9" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="666.4" cy="75.8" r="3.5" fill="#3b82f6"/>
<circle cx="784.8" cy="84.2" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="677.1" cy="241.2" r="3.5" fill="#3b82f6"/>
<circle cx="836.3" cy="89.5" r="3.5" fill="#6b7280" fill-opacity="0.45"/>
<circle cx="664.0" cy="123.8" r="5" fill="#10b981" stroke="#065f46" stroke-width="1"/>
<circle cx="676" cy="160" r="5" fill="#10b981" stroke="#065f46" stroke-width="1"/>
<circle cx="716" cy="205" r="5" fill="#10b981" stroke="#065f46" stroke-width="1"/>
<circle cx="748" cy="158" r="5" fill="#ef4444" stroke="#991b1b" stroke-width="1"/>
<path d="M545,106 L551,112 L545,118 L539,112 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<path d="M672,92 L678,98 L672,104 L666,98 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<path d="M800,122 L806,128 L800,134 L794,128 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<path d="M528,244 L534,250 L528,256 L522,250 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<path d="M660,216 L666,222 L660,228 L654,222 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<path d="M795,256 L801,262 L795,268 L789,262 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<circle cx="700" cy="172" r="6" fill="#f59e0b" stroke="#78350f" stroke-width="1"/>
<text x="711" y="179.7" font-size="13" fill="#78350f" text-anchor="start" font-weight="bold">q</text>
<rect x="500" y="334" width="12" height="12" rx="2" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="517" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">扫描的桶</text>
<path d="M587.0,334.5 L592.5,340 L587.0,345.5 L581.5,340 z" fill="#1f2937" stroke="#ffffff" stroke-width="1.2"/>
<text x="598.0" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">聚类中心</text>
<circle cx="668.0" cy="340" r="5" fill="#10b981" stroke="#065f46" stroke-width="1"/>
<text x="679.0" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">返回的近邻</text>
<circle cx="761.0" cy="340" r="5" fill="#ef4444" stroke="#991b1b" stroke-width="1"/>
<text x="772.0" y="344.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">漏掉的近邻</text>
<text x="671" y="370.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">nlist = 6，nprobe = 2：先比 6 个中心，再扫最近的 2 个桶</text>
</svg>


|索引|原理|内存|查询速度|召回|何时用|
|---|---|---|---|---|---|
|**Flat**|和全部向量逐个算距离|只存原始向量|随数据量线性变慢|100%|小规模、离线评测、给其他索引当召回基准|
|**HNSW（Hierarchical Navigable Small World）**|多层近邻图：从顶层入口贪心下降，到底层再扩大搜索|高：原始向量加每个节点的邻居表|快且稳定|高，可用查询参数继续调高|内存够、要低延迟的在线问答；百万级常见，千万级要先算内存（经验范围）|
|**IVFFlat（IVF 即 Inverted File，倒排文件）**|K-means 聚成若干桶，查询只扫最近的几个桶，桶里存原始向量|低于 HNSW：原始向量加聚类中心|取决于扫几个桶|扫得少会漏掉落在桶边界的近邻，全扫等于 Flat|更在意内存和构建速度，愿意调参|
|**IVF-PQ**|分桶后再用**乘积量化（Product Quantization，PQ）** 压缩向量|很低|快|有量化误差，损失较大|千万级以上、内存紧张（经验范围）|
|**IVF_RABITQ**|分桶后把 32 位浮点向量量化成二进制表示|很低：Milvus 文档写的压缩比是 1 比 32|快|可以加一步 refine，用更高精度的数据重算距离|场景同 IVF-PQ；Milvus 2.6.x 的文档里有这种索引|

两类索引都能增量写入，代价不同：IVF 把新向量放进最近的桶，聚类中心不变，数据分布变了要重建；HNSW 逐点插入并改图，大量删改后要观察召回。

HNSW 里新节点的最高层是随机抽的，所以越往上节点越少：

```text
最高层  l = floor( −ln(U) × mL )      U 是 (0, 1) 上的均匀随机数，论文建议 mL = 1 / ln(M)
```

|参数（论文里的名字）|含义|调大的效果|pgvector|Milvus|
|---|---|---|---|---|
|**M**|新节点在每层建立的连接数，也就是每个节点每层连多少条边；论文建议第 0 层的上限取 2M|图更密，召回更高；内存与 M 成正比，构建更慢。论文给的合理范围是 5～48|`m`，默认 16；文档写“每层的最大连接数”|`M`，默认 30；文档写每个节点最多 30 条出边和 30 条入边|
|**efConstruction**|建图时动态候选列表的大小|图的质量更好，构建更慢|`ef_construction`，默认 64|`efConstruction`，默认 360|
|**ef**|查询时动态候选列表的大小，只用在第 0 层；上面各层按 ef = 1 贪心下降|召回更高，延迟增加|`hnsw.ef_search`，默认 40|`ef`，默认 max(limit, 16)，不能小于要返回的条数|

三处对 M 的表述并不逐字相同，对比默认值时要留意。调参时先固定 M 和 efConstruction 建好索引，再用评测集调 ef，召回达标就停。

|参数（常见叫法）|含义|调大的效果|pgvector（IVFFlat）|Milvus（IVF_FLAT）|
|---|---|---|---|---|
|**nlist**|建索引时 K-means 聚出的桶数|桶更多、每桶更小，扫同样数量的桶更快，也更容易漏|`lists`；起步值：不超过 100 万行取“行数 / 1000”，超过取“sqrt(行数)”|`nlist`，默认 128，范围 1～65536|
|**nprobe**|查询时扫描最近的几个桶|召回更高，查询更慢；等于 nlist 时就是全量扫描|`ivfflat.probes`；起步值 sqrt(lists)，1.0.0 起这也是默认值|`nprobe`，默认 8，范围 1～nlist|

IVFFlat 要先有数据再建索引，因为聚类中心是从现有数据里算出来的；各桶大小也不相等，取决于数据分布。

### 2.5 向量数据库选型

**先用已有技术栈里的方案，实测不达标再迁移到专用库。** 切分和 Embedding 决定召回的上限，向量库只负责在可接受的延迟内兑现它；过早引入分布式系统，多出来的只有运维成本。

|方案|代表|适合规模|优点|代价|
|---|---|---|---|---|
|**数据库扩展**|PostgreSQL + pgvector|中小规模|不加新组件；向量和业务数据同库、同事务；过滤直接写 SQL|向量负载和业务查询争资源；索引种类少|
|**专用向量库**|Milvus、Qdrant、Weaviate|大规模，或 QPS、延迟要求高|分片、多副本、资源隔离、多租户；索引种类多|多一套系统要运维、监控、备份|
|**搜索引擎**|Elasticsearch、OpenSearch|取决于集群规模|BM25 和向量在同一个引擎里做混合检索；分词、高亮、聚合成熟|也是独立的一套系统；没有关键词和聚合需求时用不上它的长处|
|**托管服务**|Pinecone、Zilliz Cloud、Weaviate Cloud|视套餐而定|不用运维集群，上线快|按量计费、数据驻留、供应商依赖；索引参数、评测、权限仍要自己负责|

“中小”和“大”的分界线，各资料差了一个数量级（都是经验范围，需实测）：

|来源|pgvector 这类扩展|专用向量库|
|---|---|---|
|**《Agent 面试 800 问》**|10 万条以内|10 万～1000 万条用 Qdrant、Weaviate 或 Milvus Lite；1000 万条以上用 Milvus 集群或托管服务|
|**按产品列规模上限的经验值**|数百万条以内|Qdrant 百万～数亿，Weaviate 百万～5 亿，Milvus 1 亿～10 亿|
|**JavaGuide**|不给条数：延迟、召回、容量实测达标就用|亿级以上，或 QPS、延迟要求苛刻|

条数只能估容量，定不了产品：同样 100 万条向量，维度、过滤比例、QPS、返回条数和硬件不同，结果差别很大。

|判断项|要问的问题|怎么影响选择|
|---|---|---|
|**已有技术栈**|已经在用 PostgreSQL，还是 Elasticsearch、OpenSearch？|有 PostgreSQL 先用 pgvector；有搜索引擎且依赖分词、高亮、聚合，就复用它的向量检索|
|**数据量与负载**|现在多少条，会涨到多少？QPS 和 P99 延迟的目标是多少？|单机实测不达标，需要分片和多副本时，再换专用库|
|**过滤复杂度**|查询是不是总带 `tenant_id`、`version_id`、时间范围这类条件？|排除不支持带条件检索的纯 ANN 库（如直接用 FAISS）；压测时带上真实的过滤条件|
|**混合检索**|有没有 Q2 这种靠字面命中的问题？|选同时支持向量和关键词检索的方案，否则要再接一个搜索引擎|
|**运维能力**|有没有人维护集群？数据能不能出域？|没有人维护就选托管服务，比较价格、数据驻留和 SLA|

例子里的知识库只有三类文档，公司如果已有 PostgreSQL，pgvector 加 HNSW 就是合理的起点。

### 2.6 带过滤的向量检索

**先 ANN 后过滤可能凑不够 K 条，先过滤可能让索引失效；按过滤后剩多少数据选策略。** 回答 Q1 时只该在 `version_id` 为 2025 版的块里找，而这些块只占知识库的很小一部分，这类查询最容易出问题。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 400" width="900" height="400" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="399" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="32.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">例：只要 2025 版的块，取 K = 5 条</text>
<circle cx="604" cy="28" r="5.5" fill="#10b981"/>
<text x="615" y="32.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">满足条件</text>
<circle cx="687.0" cy="28" r="5.5" fill="#d1d5db"/>
<text x="698.0" y="32.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">不满足</text>
<circle cx="758.0" cy="28" r="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="2.5 2"/>
<text x="769.0" y="32.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">被筛掉</text>
<rect x="16" y="46" width="868" height="92" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="87.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">后过滤</text>
<text x="36" y="107.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">先搜，再筛</text>
<rect x="150" y="64" width="200" height="56" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="250.0" y="86.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">ANN 取最近的 5 条</text>
<circle cx="214.0" cy="103" r="5.5" fill="#10b981"/>
<circle cx="232.0" cy="103" r="5.5" fill="#d1d5db"/>
<circle cx="250.0" cy="103" r="5.5" fill="#d1d5db"/>
<circle cx="268.0" cy="103" r="5.5" fill="#10b981"/>
<circle cx="286.0" cy="103" r="5.5" fill="#d1d5db"/>
<line x1="350" y1="92" x2="388" y2="92" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="390" y="64" width="180" height="56" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="480.0" y="86.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">按条件过滤</text>
<circle cx="444.0" cy="103" r="5.5" fill="#10b981"/>
<circle cx="462.0" cy="103" r="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="2.5 2"/>
<circle cx="480.0" cy="103" r="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="2.5 2"/>
<circle cx="498.0" cy="103" r="5.5" fill="#10b981"/>
<circle cx="516.0" cy="103" r="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="2.5 2"/>
<line x1="570" y1="92" x2="608" y2="92" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<rect x="610" y="64" width="254" height="56" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="737.0" y="86.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="normal">只剩 2 条，不足 K</text>
<text x="737.0" y="107.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">条件越严，缺得越多</text>
<rect x="16" y="150" width="868" height="92" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="191.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">先过滤</text>
<text x="36" y="211.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">先筛，再搜</text>
<rect x="150" y="168" width="200" height="56" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="250.0" y="190.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">按条件筛出子集</text>
<circle cx="196.0" cy="207" r="5.5" fill="#10b981"/>
<circle cx="214.0" cy="207" r="5.5" fill="#10b981"/>
<circle cx="232.0" cy="207" r="5.5" fill="#10b981"/>
<circle cx="250.0" cy="207" r="5.5" fill="#10b981"/>
<circle cx="268.0" cy="207" r="5.5" fill="#10b981"/>
<circle cx="286.0" cy="207" r="5.5" fill="#10b981"/>
<circle cx="304.0" cy="207" r="5.5" fill="#10b981"/>
<line x1="350" y1="196" x2="388" y2="196" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="390" y="168" width="180" height="56" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="480.0" y="190.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">在子集里搜 5 条</text>
<text x="480.0" y="211.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">可能用不上 ANN 索引</text>
<line x1="570" y1="196" x2="608" y2="196" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<rect x="610" y="168" width="254" height="56" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="737.0" y="190.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">5 条都满足条件</text>
<text x="737.0" y="211.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">子集很小时，逐个比较也快</text>
<rect x="16" y="254" width="868" height="130" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="36" y="295.0" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">迭代扫描</text>
<text x="36" y="315.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">不够就接着扫</text>
<rect x="150" y="270" width="200" height="56" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="250.0" y="292.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">ANN 取下一批</text>
<circle cx="214.0" cy="309" r="5.5" fill="#10b981"/>
<circle cx="232.0" cy="309" r="5.5" fill="#d1d5db"/>
<circle cx="250.0" cy="309" r="5.5" fill="#d1d5db"/>
<circle cx="268.0" cy="309" r="5.5" fill="#10b981"/>
<circle cx="286.0" cy="309" r="5.5" fill="#d1d5db"/>
<line x1="350" y1="298" x2="388" y2="298" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="390" y="270" width="140" height="56" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="460.0" y="292.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">按条件过滤</text>
<circle cx="451.0" cy="309" r="5.5" fill="#10b981"/>
<circle cx="469.0" cy="309" r="5.5" fill="#10b981"/>
<line x1="530" y1="298" x2="558" y2="298" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="560" y="270" width="130" height="56" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="625.0" y="302.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">够 5 条了吗</text>
<line x1="690" y1="298" x2="742" y2="298" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="716" y="290.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">够</text>
<rect x="744" y="270" width="120" height="56" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="804.0" y="302.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">返回 5 条</text>
<path d="M625,326 V348 H250 V328" fill="none" stroke="#d97706" stroke-width="1.5" stroke-linejoin="round" marker-end="url(#e-amber)"/>
<text x="437" y="368.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">不够：继续扫描，直到够数或碰到扫描上限</text>
</svg>


|执行方式|做法|优点|问题|适合|
|---|---|---|---|---|
|**后过滤（post-filter）**|先 ANN 取 K 条或放大若干倍，再按条件筛|实现简单，不动索引|条件严格时筛完不足 K 条；放大倍数靠猜，多取的白算|条件只筛掉少量数据|
|**先过滤（pre-filter）**|先用标量索引筛出满足条件的子集，再在子集里搜|结果都满足条件|子集上可能用不了原来的 ANN 索引，退化成逐个比较|满足条件的数据很少，逐个比较也很快|
|**边搜边滤或迭代扫描**|遍历图或扫桶时同时检查条件；或者筛完不够就接着往下扫|不用猜放大倍数|要引擎支持；必须设扫描上限，到上限仍可能不足 K 条|过滤比例居中，或事先不知道|

pgvector 的 **迭代索引扫描（iterative index scan）** 属于第三种：

|项目|内容|
|---|---|
|**引入版本**|0.8.0（2024 年 10 月）|
|**默认状态**|1.0.0 起 HNSW 默认开启，更早的版本要手动设置|
|**HNSW 的参数**|`hnsw.iterative_scan` 选择模式（如 `strict_order`）；`hnsw.max_scan_tuples` 限制最多扫描多少行，默认 20000|
|**IVFFlat 的参数**|`ivfflat.iterative_scan` 选择模式（如 `relaxed_order`）；`ivfflat.max_probes` 限制最多扫多少个桶|
|**仍然不足 K 条的原因**|先碰到了扫描行数上限，或内存上限（`work_mem` × `hnsw.scan_mem_multiplier`）|

选哪种方式取决于过滤比例，也就是被条件筛掉的数据占多少。各方给的规则都是经验值：

|来源|经验规则|
|---|---|
|**Milvus 文档**|过滤比例低于 85% 时图索引优于 IVF 各变体；85%～95% 用 IVF 变体；再高就用 Flat 暴力检索（正文写 98% 以上，同页的决策表写 95% 以上）。文档自己注明这些规则“并不总是正确”|
|**pgvector 文档**|条件只匹配很少的行时，用普通索引先筛再精确计算效果好，否则近似索引可能更合适；条件取值少就建部分索引，取值多就分区|
|**《Agent 面试 800 问》**|条件筛掉的数据不到 10% 才适合后过滤；后过滤丢掉一半以上的结果，就该换成先过滤|

落到例子上：`is_deleted = false` 这类固定条件建部分索引；`tenant_id` 取值多，按它分区；`version_id`、`updated_at` 这类条件事先不知道会筛掉多少，交给迭代扫描并设好上限。

## 参考资料

1. JavaGuide，[《AI 应用开发知识体系》](https://javaguide.cn/ai/)：《RAG 基础概念：检索、生成与工程取舍》、《RAG 文档处理与切分策略》、《RAG 向量索引算法和向量数据库》、《Embedding 与 Reranker 怎么选？从候选约束到逐题比较》、《RAG 优化：从召回、重排到上下文工程》、《RAG 知识库文档如何更新：增量更新、版本控制、去重与全量重建》
2. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《Embedding（向量）与文本表示》、《向量数据库选型实践》、《博客/企业文档如何变成 AI 知识库（文档分片、向量化、构建索引）》、《LangChain/LlamaIndex 开发实践与集成思路》、《面向开发者的 RAG 系统最佳实践》、《上下文建模与检索》、《表示层优化：为什么 Markdown 是 LLM 时代的语义中间表示》
3. Malkov、Yashunin，[《Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs》](https://arxiv.org/abs/1603.09320)
4. Kusupati 等，[《Matryoshka Representation Learning》](https://arxiv.org/abs/2205.13147)
5. Muennighoff 等，[《MTEB: Massive Text Embedding Benchmark》](https://arxiv.org/abs/2210.07316)
6. Günther 等，[《Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models》](https://arxiv.org/abs/2409.04701)
7. [Anthropic：Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
8. [NVIDIA Developer Blog：Finding the Best Chunking Strategy for Accurate AI Responses](https://developer.nvidia.com/blog/finding-the-best-chunking-strategy-for-accurate-ai-responses/)
9. [Jina AI：Late Chunking in Long-Context Embedding Models](https://jina.ai/news/late-chunking-in-long-context-embedding-models/)
10. [pgvector](https://github.com/pgvector/pgvector)：README、CHANGELOG
11. [Milvus 文档](https://milvus.io/docs)：Index Explained、IVF_FLAT、HNSW、IVF_RABITQ
12. [Cohere 文档：Embed Models](https://docs.cohere.com/docs/cohere-embed)
13. [OpenAI 文档：Embeddings](https://developers.openai.com/api/docs/guides/embeddings)
14. [Hugging Face：BAAI 模型卡](https://huggingface.co/BAAI)：bge-large-zh-v1.5、bge-m3
15. [Sentence Transformers 文档：Loss Overview](https://sbert.net/docs/sentence_transformer/loss_overview.html)
16. [LangChain 文档：Recursive text splitter](https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter)
17. [LlamaIndex 文档](https://developers.llamaindex.ai/python/framework/)：Node Parser Modules、Basic Strategies
18. [Docling：README](https://github.com/docling-project/docling)
19. [MinerU：README](https://github.com/opendatalab/MinerU)
20. Onefly，《Agent 面试 800 问》
