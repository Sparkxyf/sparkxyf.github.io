---
{"dg-publish":true,"permalink":"/技术/AI/RAG/5 RAG-评测与运维/","tags":["RAG"],"dgShowToc":true,"dg-note-properties":{"tags":["RAG"]}}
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
<rect x="20" y="306" width="860" height="50" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450.0" y="325.7" font-size="13" fill="#8a919e" text-anchor="middle" font-weight="bold">进阶架构</text>
<text x="450.0" y="346.1" font-size="11.5" fill="#a3a9b4" text-anchor="middle" font-weight="normal">Agent 迭代检索 · 图结构检索 · 多模态与结构化数据</text>
<rect x="20" y="372" width="860" height="94" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="393.7" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">评测与运维</text>
<text x="866" y="393.1" font-size="11.5" fill="#1e3a8a" text-anchor="end" font-weight="bold">本篇</text>
<rect x="32" y="404" width="410" height="50" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="237" y="423.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 评测与排查</text>
<text x="237" y="444.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">检索与生成分开评 · 候选池 → 排名 → 上下文 → 生成</text>
<rect x="458" y="404" width="410" height="50" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="663" y="423.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 知识库更新与运维</text>
<text x="663" y="444.1" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">别名切换 · 快照读 · 权限在召回前过滤 · 性能与成本</text>
</svg>


|章节|说明|
|---|---|
|**1 评测与排查**|检索和生成分开评；排查时先看证据进没进候选池，再看排名、上下文、生成。|
|**2 知识库更新与运维**|更新要先写新版本再原子切换，一次回答只读一个快照，权限在召回前过滤。|

## 1 评测与排查

**检索和生成要分开评：检索看证据有没有找到、排得靠不靠前，生成看回答有没有依据、是否答了问题。回答出错时，按“候选池 → 排名 → 上下文 → 生成”的顺序找证据停在了哪一步，再决定改哪里。评测集、全链路日志和回归流程配齐之后，每次改动才能判断是变好还是变坏。**

检索链路有三层截断：多路召回合并后先取 `recall_top_k` 条，这批块叫候选池；重排后留下 `rerank_top_n` 条；最后放进提示词的是 `context_top_n` 条。

文中的例子都来自同一个场景：一家公司的内部知识库助手。语料有三类：《差旅报销制度》（PDF，分 2023 版和 2025 版，有各级别、各城市住宿标准的大表格，2025 版的附录只对正式员工可见）、产品技术文档（Markdown，有代码块和错误码表）、客服 FAQ（每天更新）。用到的问题：

|编号|问题|考验什么|
|---|---|---|
|**Q1**|“一线城市出差住宿每晚能报多少？”|表格检索、精确数字、新旧版本|
|**Q2**|“E1042 报错怎么处理？”|字面精确匹配、代码块|
|**Q3**|上一句在聊差旅，接着问“那高铁呢？”|多轮指代、查询改写|
|**Q4**|“2025 版差旅制度比 2023 版改了什么？”|查询分解、多跳、版本对比|
|**Q5**|“今年各项制度整体上收紧了哪些方面？”|面向整个语料的全局性问题|

### 1.1 评测集

**评测集（evaluation set，也叫 golden set）来自真实问题，每条样本标注标准答案和证据块；开发集用来调参，留出集只在发布前跑，两者分开保管。** 标了证据块，才能把“没找到”和“找到了没答对”分开算。下表的字段名是示例。

|字段|含义|怎么填|
|---|---|---|
|**`question`**|用户的原始问题|保留口语说法，不润色|
|**`golden_answer`**|标准答案|写成能逐条核对的要点，不要求逐字一致|
|**`golden_context`**|证据块，即回答必须依据的原文|记 `chunk_id`，同时记原文位置或一小段原文作锚点|
|**`metadata_filter`**|检索时应带的过滤条件|版本、文档类型、提问人的权限|
|**`answer_type`**|答案类型|事实问答、流程说明、对比、摘要、拒答|
|**`answerability`**|可答性|完全可答、部分可答、不可答|
|**`corpus_version`**|标注时的语料版本|文档更新后靠它找出要复核的样本|

五个典型问题写成样本：

|编号|`question`|`golden_answer` 要点|`golden_context`|`metadata_filter`|`answer_type`|
|---|---|---|---|---|---|
|**Q1**|一线城市出差住宿每晚能报多少？|2025 版表里一线城市各级别的金额；不得出现 2023 版的数字|2025 版住宿标准表“一线城市”一行|现行版本|事实问答|
|**Q2**|E1042 报错怎么处理？|`E1042` 的原因和处理步骤|错误码表 `E1042` 一行及对应代码块|产品技术文档|流程说明|
|**Q3**|那高铁呢？（上一轮在问住宿）|差旅制度里高铁的乘坐标准|2025 版交通标准条款|现行版本；附上一轮对话|事实问答|
|**Q4**|2025 版差旅制度比 2023 版改了什么？|逐项列出差异，每项引用两个版本|两个版本的对应条款各一块|限定这两个版本|对比|
|**Q5**|今年各项制度整体上收紧了哪些方面？|收紧方面的要点清单，按覆盖条数判分|多份制度的修订条款|今年生效的制度|摘要|

还要补不可答的样本：实习生问只对正式员工可见的附录，期望行为是拒答。问题的来源各有偏差，要混着用：

|来源|做法|偏差|
|---|---|---|
|**线上日志**|分层抽取真实提问，脱敏后入库|简单的高频问题占多数，难题偏少|
|**客服工单与线上坏例子**|收集答错、被差评、转人工的问题|全是失败样本，只用它会低估整体水平|
|**专家出题**|按制度条款和高风险场景出题|用词贴近原文，比真实提问容易检索|
|**LLM 合成后人工筛**|模型根据文档块生成问答，人工确认后入库|问题照着原文措辞，检索偏容易；没复核的答案不能计分|

规模、划分和语料各有一条规矩：

|事项|做法|原因|
|---|---|---|
|**规模**|起步 20～100 条（经验值，几份资料分别给 20～50 条和 50～100 条）|样本少则误差大：40 题、通过率 80% 时，95% 置信区间的半宽约 12 个百分点|
|**开发集与留出集**|开发集（也叫优化集）用来调参；留出集（holdout set，也叫终评集、验证集）只在发布前跑；同一问题的改写放在同一侧|对着同一批题反复调参会过拟合；修过规则的题只能当回归题，不再算盲测|
|**干扰文档**|语料里保留同领域的无关文档|库里只有 5 个块而 K 设为 8 时，命中率必然虚高|

评测集会失效，要带版本维护：

|失效情况|现象|怎么维护|
|---|---|---|
|**文档改了**|2025 版制度发布后，Q1 的标准答案还是 2023 版的数字|文档更新时按 `corpus_version` 找出相关样本复核|
|**分块策略改了**|重新分块后 `chunk_id` 全变，旧标注对不上，Recall 虚低|证据用原文位置或原文锚点标注，评测时再映射到当前的块|
|**题目饱和**|每个版本都能通过，分不出好坏|移入回归集，再从线上坏例子里补新题|

### 1.2 检索指标

**Hit@K 和 Recall@K 看证据有没有找到，MRR 和 nDCG 看排得靠不靠前，Precision@K 看结果里混了多少噪声。** 算之前先说清评的是哪一层：`recall_top_k` 的候选池、`rerank_top_n` 的重排结果，还是 `context_top_n` 的最终上下文。候选池的高召回不代表模型看到了证据。

|指标|问的是什么|单题怎么算|何时看它|
|---|---|---|---|
|**Hit@K**（命中率，也叫 Hit Rate@K）|前 K 个结果里有证据吗|有记 1，没有记 0|最先看，判断找没找到|
|**Recall@K**（召回率）|证据块找回了几成|前 K 个里命中的证据块数 / 证据块总数|候选池的主指标；一题要多块证据时（Q4）只看 Hit@K 会高估|
|**Precision@K**（精确率）|前 K 个里有多少是相关的|前 K 个里相关的块数 / K|最终上下文噪声多、Token 贵时|
|**平均倒数排名（Mean Reciprocal Rank，MRR）**|第一块证据排第几|倒数排名 RR = 1 / 第一块证据的名次，没命中记 0|只需一块证据的事实型问题（Q1、Q2）|
|**归一化折损累计增益（normalized Discounted Cumulative Gain，nDCG）**|所有证据整体排得靠不靠前|DCG@K / IDCG@K|比较重排器；相关性分多档时|

```text
Precision@K = 前 K 个结果中相关的块数 / K
Recall@K    = 前 K 个结果中命中的证据块数 / 该题的证据块总数
MRR         = (1 / 题数) × Σ_i 1 / rank_i        rank_i 是第 i 题第一块证据的名次，没命中时该项记 0
DCG@K       = Σ_{i=1..K} rel_i / log2(i + 1)     rel_i 是第 i 个结果的相关性
nDCG@K      = DCG@K / IDCG@K                     IDCG@K 是把结果按理想顺序排好后的 DCG@K
```

- **DCG 的两种写法**：这里是常用形式，另一种把分子写成 `2^rel_i − 1`；相关性只有 0 和 1 时两者相同。
- **汇总口径**：逐题算完再取平均。返回不足 K 条时 Precision 的分母要事先定好；知识库外的问题没有证据块，Recall 记“不适用”，不算满分。

手算一遍：Q4 的证据是 2023 版和 2025 版各一块，共 2 块；检索返回 5 个结果，第 2 位和第 5 位命中。

|指标|计算|结果|
|---|---|---|
|**Hit@5**|前 5 个里有证据|1|
|**Recall@3**|前 3 个里命中 1 块：1 / 2|0.5|
|**Recall@5**|前 5 个里命中 2 块：2 / 2|1|
|**Precision@5**|2 / 5|0.4|
|**RR**|第一块证据在第 2 位：1 / 2|0.5|
|**DCG@5**|1 / log2(3) + 1 / log2(6) = 0.631 + 0.387|1.018|
|**IDCG@5**|理想顺序是两块证据排第 1、2 位：1 / log2(2) + 1 / log2(3) = 1 + 0.631|1.631|
|**nDCG@5**|1.018 / 1.631|0.62|

RAGAS 里名字相近的 Context Precision 和 Context Recall 是另一种口径：

```text
Context Precision@K = Σ_{k=1..K} (Precision@k × v_k) / 前 K 个结果中相关块的总数     v_k 取 1 表示第 k 个块相关，否则取 0
Context Recall      = 参考答案中能被检索内容支持的陈述数 / 参考答案的陈述总数
```

同一个例子，如果 LLM 也判定第 2、5 位相关，Context Precision = (1/2 + 2/5) / 2 = 0.45，和 Precision@5 的 0.4 不是同一个数。

|对比项|按证据块算的 Recall@K、Precision@K|RAGAS 的 Context Recall、Context Precision（用 LLM 的版本）|
|---|---|---|
|**谁来判**|程序比对标注的 `chunk_id`，结果确定|LLM 对照参考答案判断，结果有波动|
|**Recall 的含义**|标注的证据块找回了几块|参考答案拆出的陈述里，有几成能被检索内容支持|
|**Precision 的含义**|前 K 个里相关块的占比，不看顺序|在每个相关块的位置上算一次 Precision@k 再取平均，相关块越靠前分越高|
|**换了分块策略**|`chunk_id` 变了，标注要重新映射|不依赖 `chunk_id`，可以直接重跑|
|**适合**|有证据标注、要求结果可复现的回归|证据标注成本高、先粗看趋势|

RAGAS 也有不用 LLM、直接比对参考块或 ID 的版本，非 LLM 版 Context Recall 就是“命中的参考块数 / 参考块总数”。报分数时要写明工具、版本和是否由 LLM 判断。

### 1.3 生成指标

**忠实度看回答是否有证据支持，相关性看是否答了问题；这类指标多由 LLM 当裁判打分，裁判要先用人工标注校准。** 忠实不等于正确：Q1 的上下文里如果只有 2023 版的表，回答照报旧数字，忠实度满分，正确性为零，两项要分开记。

|指标|问的是什么|怎么算|典型错误|
|---|---|---|---|
|**忠实度（Faithfulness）**|回答的每条陈述都能从上下文推出吗|被上下文支持的陈述数 / 陈述总数|上下文只有住宿标准表，回答多出一句“超标可以申请特批”|
|**回答相关性（Response Relevancy）**|回答是否对着问题答|由回答反推若干个问题，算它们与原问题的向量相似度|问住宿标准，却大段讲报销流程|
|**正确性**|回答与标准答案一致吗|对照 `golden_answer` 的要点|把 2023 版的金额当成现行标准|
|**完整性**|要点答全了吗|看参考要点覆盖了几条|Q4 只列了住宿的变化，漏了交通|
|**引用准确率**|所引的块支持对应的结论吗|逐条核对，统计支持的比例|结论后面标的块里没有这个金额|
|**拒答正确率**|不可答时拒答了吗，可答时误拒了吗|不可答样本的正确拒答比例；可答样本的误拒比例另算|实习生问附录内容，系统照样作答|
|**噪声敏感度（Noise Sensitivity）**|上下文混入噪声后回答会被带偏吗|错误的陈述数 / 陈述总数，越低越好|混入 2023 版的表之后，回答改报旧数字|

RAGAS 给出了其中三项的公式：

```text
Faithfulness       = 回答中被检索内容支持的陈述数 / 回答的陈述总数        取值 0～1
Response Relevancy = (1 / N) × Σ_{i=1..N} cosine(E_gi, E_o)            E_gi 是由回答反推出的第 i 个问题的向量，E_o 是原问题的向量，N 默认为 3
Noise Sensitivity  = 回答中错误的陈述数 / 回答的陈述总数                  取值 0～1，越低越好
```

Response Relevancy 通常在 0～1，但余弦相似度可以为负，不保证落在这个范围。同一件事在不同工具里的叫法：

|要回答的问题|按标注 ID 算|RAGAS|TruLens|
|---|---|---|---|
|**证据找全了吗**|Hit@K、Recall@K|Context Recall|—|
|**检索结果相关吗、相关的靠前吗**|Precision@K、MRR、nDCG|Context Precision|Context Relevance|
|**回答有依据吗**|—|Faithfulness|Groundedness|
|**回答切题吗**|—|Response Relevancy（文档正文和网址仍写 Answer Relevancy）|Answer Relevance|

超时、报错的样本没有完整回答，不进质量指标的分母，但要单独报：

|报告项|怎么算|例子：计划 10 题，2 题超时，其余 8 题都通过|
|---|---|---|
|**执行成功率**|执行成功的题数 / 计划题数|8 / 10 = 80%|
|**有效答案通过率**|通过的题数 / 执行成功的题数|8 / 8 = 100%，只报它会掩盖两次不可用的请求|
|**失败明细**|超时、取消分别计数，保留原因和耗时|超时 2 题|

正常拒答算执行成功，拒答得对不对另判；没有有效样本的指标写“不适用”。

**LLM 当裁判（LLM-as-a-Judge）** 只是辅助信号，有四类常见偏差：

|偏差|表现|校准办法|
|---|---|---|
|**位置偏差**|比较两个答案时，偏向某个位置上的那个|交换顺序各判一次，只采信两次一致的结论|
|**冗长偏差**|偏向更长的答案|校准样本里放入“内容重复但更长”的答案，看它会不会多给分|
|**自我强化偏差**|裁判和被评模型同源时打分偏高|换另一个模型家族当裁判，并抽样人工复核|
|**推理能力不足**|数学、代码、SQL 判不准|提供参考答案或执行结果，能用规则判的交给规则|

校准步骤：一个裁判只判一件事，输出“是”或“否”；人工先标一小批样本，看结果之前定好门槛（示例：对不合格样本的召回率不低于 85%、精确率不低于 80%）；达标后才批量使用，换裁判模型或提示词后重新校准。

### 1.4 排查路径

**回答错了，按“候选池 → 排名 → 上下文 → 生成”的顺序找证据块停在哪一步，每一步的“否”对应一类原因和一组改法。** 顺序不能反：候选池里没有证据时调重排没有用，上下文里没有证据时改提示词也没有用。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 890 548" width="890" height="548" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="889" height="547" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="30" y="22" width="240" height="36" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="150.0" y="44.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">回答出错的样本</text>
<text x="460.0" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">“否”说明什么</text>
<text x="745.0" y="45.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">该改哪里</text>
<line x1="150.0" y1="58" x2="150.0" y2="86" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="30" y="86" width="240" height="58" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="150.0" y="109.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">① 证据在候选池里吗？</text>
<text x="150.0" y="130.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">查 recall_top_k 的召回结果</text>
<rect x="330" y="86" width="260" height="58" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="460.0" y="109.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="bold">召回问题</text>
<text x="460.0" y="130.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">没入库、块被切断、过滤过严、用词不同</text>
<rect x="630" y="86" width="230" height="58" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="745.0" y="109.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">分块 · Embedding</text>
<text x="745.0" y="130.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">查询改写 · 混合检索 · 过滤条件</text>
<line x1="270" y1="115.0" x2="330" y2="115.0" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<text x="300.0" y="108.3" font-size="12" fill="#dc2626" text-anchor="middle" font-weight="normal">否</text>
<line x1="590" y1="115.0" x2="630" y2="115.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="150.0" y1="144" x2="150.0" y2="182" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="164.0" y="167.3" font-size="12" fill="#059669" text-anchor="middle" font-weight="normal">是</text>
<rect x="30" y="182" width="240" height="58" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="150.0" y="205.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">② 排进重排后的前 N 了吗？</text>
<text x="150.0" y="226.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">比较重排前后的名次</text>
<rect x="330" y="182" width="260" height="58" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="460.0" y="205.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="bold">排序问题</text>
<text x="460.0" y="226.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">重排器不适配、融合压低、N 太小</text>
<rect x="630" y="182" width="230" height="58" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="745.0" y="205.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">重排器 · K 值</text>
<text x="745.0" y="226.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">融合权重 · 重排输入长度</text>
<line x1="270" y1="211.0" x2="330" y2="211.0" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<text x="300.0" y="204.3" font-size="12" fill="#dc2626" text-anchor="middle" font-weight="normal">否</text>
<line x1="590" y1="211.0" x2="630" y2="211.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="150.0" y1="240" x2="150.0" y2="278" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="164.0" y="263.3" font-size="12" fill="#059669" text-anchor="middle" font-weight="normal">是</text>
<rect x="30" y="278" width="240" height="58" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="150.0" y="301.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">③ 进上下文了吗？</text>
<text x="150.0" y="322.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">打开最终拼好的提示词</text>
<rect x="330" y="278" width="260" height="58" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="460.0" y="301.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="bold">组装问题</text>
<text x="460.0" y="322.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">被去重、压缩或 Token 预算丢掉</text>
<rect x="630" y="278" width="230" height="58" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="745.0" y="301.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">截断 · 压缩 · 预算</text>
<text x="745.0" y="322.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">context_top_n 与 Token 上限</text>
<line x1="270" y1="307.0" x2="330" y2="307.0" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<text x="300.0" y="300.3" font-size="12" fill="#dc2626" text-anchor="middle" font-weight="normal">否</text>
<line x1="590" y1="307.0" x2="630" y2="307.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="150.0" y1="336" x2="150.0" y2="374" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="164.0" y="359.3" font-size="12" fill="#059669" text-anchor="middle" font-weight="normal">是</text>
<rect x="30" y="374" width="240" height="58" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="150.0" y="397.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="bold">④ 回答用了它吗？</text>
<text x="150.0" y="418.3" font-size="12" fill="#78350f" text-anchor="middle" font-weight="normal">对照回答和引用</text>
<rect x="330" y="374" width="260" height="58" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="460.0" y="397.7" font-size="13" fill="#991b1b" text-anchor="middle" font-weight="bold">生成问题</text>
<text x="460.0" y="418.3" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="normal">未限定依据、版本冲突、证据被淹没</text>
<rect x="630" y="374" width="230" height="58" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="745.0" y="397.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">提示词 · 模型</text>
<text x="745.0" y="418.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">证据治理 · 引用约束</text>
<line x1="270" y1="403.0" x2="330" y2="403.0" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<text x="300.0" y="396.3" font-size="12" fill="#dc2626" text-anchor="middle" font-weight="normal">否</text>
<line x1="590" y1="403.0" x2="630" y2="403.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="150.0" y1="432" x2="150.0" y2="470" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="164.0" y="455.3" font-size="12" fill="#059669" text-anchor="middle" font-weight="normal">是</text>
<rect x="30" y="470" width="240" height="58" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="150.0" y="493.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">用了仍然答错</text>
<text x="150.0" y="514.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">模型读错，或标准答案有误</text>
<text x="330" y="493.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">顺序不能反：前一步为“否”时，调后面的环节没有用。</text>
<text x="330" y="513.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">修好的坏例子带着证据和判定标准加入评测集。</text>
</svg>


|步骤|怎么查|“否”说明什么|该改哪里|
|---|---|---|---|
|**① 证据在候选池里吗**|在 `recall_top_k` 的结果里找证据块，向量和 BM25 两路分开看|召回问题：没入库或解析错、块切断了关键事实、过滤过严、问题和文档用词不同|解析与分块、过滤条件、查询改写、混合检索、Embedding 模型|
|**② 排进重排后的前 N 了吗**|比较证据块重排前后的名次，看是否在 `rerank_top_n` 内|排序问题：重排器不适配语言或领域、输入被截断、融合时关键词结果被压低、`rerank_top_n` 太小|重排器、融合权重、K 值|
|**③ 进上下文了吗**|在最终拼好的提示词里找证据块|组装问题：证据在去重、压缩或 Token 预算裁剪时被丢掉|截断规则、压缩方式、上下文预算|
|**④ 回答用了它吗**|对照回答和引用，看结论是否来自这块证据|生成问题：提示词没限定只依据证据、上下文里版本冲突、证据被淹没在中间、问题需要多跳|提示词与引用约束、证据治理与排序、生成模型|

排查前先抽 20～50 条失败样本归类（经验值），从占比最大的一类修起。常见的失败有七类：

|失败类型|归到哪一步|例子|
|---|---|---|
|**完全没召回正确文档**|①|Q2 只走向量检索，`E1042` 那一行不在候选池|
|**召回了但排名靠后**|②|Q1 的表格块排第 8 位，前 3 位是泛泛讲住宿的正文|
|**进了上下文但回答没用上**|④|证据块在上下文中段，回答只依据了开头的块|
|**用了上下文但理解错**|④ 之后|把“二线城市”一行的金额读成一线城市的|
|**引用了不存在或不相关的来源**|④|引用的块里没有这个结论|
|**应该拒答却强行回答**|④|证据被权限过滤掉后，模型凭印象给了一个数字|
|**权限、时间、版本过滤错误**|① 之前|Q1 没按版本过滤，2023 版的表进了候选池|

用 Q1 走一遍：回答给出的是 2023 版的金额。

|步骤|在这条请求里看到什么|判断|
|---|---|---|
|**① 候选池**|有 2025 版住宿标准表的块，也有 2023 版的|证据在，继续；同时发现召回时没按版本过滤|
|**② 排名**|重排后 2023 版的块排第 1，2025 版的排第 3，两块文字几乎一样|证据在前 N 内，继续|
|**③ 上下文**|两块都进了上下文，2023 版在前|证据在，继续|
|**④ 生成**|回答引用的是 2023 版的块|“否”：新旧版本冲突，模型用了排在前面的旧版|
|**修复**|召回前按 `version_id` 只留现行版本；这条样本加入评测集，判定里写明“不得出现 2023 版的数字”|回归通过后再发布|

### 1.5 线上可观测

**每次请求把查询、召回、重排、上下文、回答记成同一条链路，坏例子才能按四步排查复盘。** 只记“请求成功”不够，至少要留下块的 ID、版本和分数。一次请求对应一条**追踪（Trace）**，每个阶段是一个 span；span 名要稳定、取值种类少，不放用户问题或订单号。OpenTelemetry 风格的一种命名：

```text
agent.run
├─ ai.intent.classify              意图识别
├─ ai.rag.retrieve                 检索
│  ├─ gen_ai.client.operation      生成查询向量
│  ├─ db.vector.client.operation   向量检索
│  └─ ai.rag.rerank                重排
├─ invoke_agent                    调用 Agent 生成回答
└─ ai.output.validate              输出校验
```

|阶段|要记的字段|用来回答什么|
|---|---|---|
|**请求与版本**|请求 ID、会话 ID、`tenant_id`，索引、提示词、模型的版本|坏例子是哪套配置产生的|
|**查询**|原始问题、改写后的各条查询、意图和过滤条件|改写有没有改变原意|
|**召回**|每一路返回的 `chunk_id`、分数、名次、`version_id`，空召回标记|证据进没进候选池|
|**重排**|重排模型，每个块重排前后的名次和分数|证据是不是排到了截断线之外|
|**上下文**|最终进提示词的 `chunk_id`、Token 数、被裁掉的块|模型实际看到了什么|
|**回答**|回答全文、引用的 `chunk_id`，终态（已答、拒答、失败）和拒答原因|回答是否用了证据|
|**耗时与用量**|检索、重排、首个 Token、总耗时，Token 用量，重试次数|慢在哪一段，贵在哪一段|

线上指标没有通用阈值，先按场景和版本建立基线，再给偏离基线的变化设告警：

|指标|看什么|告警示例（阈值是示例）|
|---|---|---|
|**延迟分位数**|P50、P95、P99 和首个 Token 延迟；平均值会掩盖慢请求|回答延迟比基线上升超过 20%|
|**空召回率**|没有结果、或最高分低于校准阈值的请求占比|持续高于基线，多半是知识缺口或过滤过严|
|**拒答率**|上升可能来自知识缺口、问题分布变化、权限过滤或拒答检测误判|偏离基线时抽样看原因|
|**检索命中率**|用带标注的问题定期跑 Hit@10|下降超过 5%|
|**引用准确率**|抽样核对引用是否支持结论|下降超过 3%|
|**用户负反馈率**|差评、点踩的占比|上升超过 2%|
|**上下文占用**|上下文 Token / 窗口上限|长期超过 80%，可能是 K 值过大|

- **采样**：头部采样按固定比例保留；尾部采样优先留下出错、超时、慢、高 Token 和灰度版本的请求。
- **隐私**：问题、回答和块的正文要脱敏，并限定访问权限和保留期限。日志里的内容同样受原文档的权限约束，不能为了排查而绕过。

### 1.6 回归与发布判断

**每次改动都在同一评测集上回归，并且先写下通过标准再看结果；一次只改一个变量，否则分不清是哪一项起的作用。** 单个问题变好不代表整体变好：K 值调大后，一些问题补回了证据，另一些问题被噪声带偏。

|步骤|做什么|判断|
|---|---|---|
|**① 定改动和标准**|只改一个变量；写下哪些指标要升、哪些不能降|标准写在跑评测之前|
|**② 跑开发集**|语料、问题、评分方式都固定，基线也重跑一遍|—|
|**③ 看分项和坏例子**|按题型分桶看检索和生成指标，逐题找出由对变错的样本|总分升了但某一类变差，不算通过|
|**④ 跑留出集**|确认提升不是对着开发集调出来的|方向与开发集一致|
|**⑤ 灰度**|先给小流量，按版本记录线上指标|任一关键指标告警就暂停|
|**⑥ 全量**|切到新版本，旧版本保留一段时间以便回滚|坏例子脱敏后回流评测集|

以“给 Q2 这类错误码问题加一路 BM25”为例，通过标准可以这样写（数值是示例）：

|类型|指标|通过标准|
|---|---|---|
|**要升的**|精确匹配类问题在候选池上的 Recall@K|高于基线，且差值超过重复运行的波动|
|**不能降的**|其他题型的 Recall@K 和 nDCG@K，拒答正确率|不低于基线|
|**硬门槛**|忠实度|不低于 0.75|
|**预算**|P95 延迟、单次请求成本|延迟上升不超过 20%，成本不高于基线的 110%|

评测结果要能对应到八个版本，否则分数变了说不清原因：

|要记的版本|变了先看哪一步|
|---|---|
|**解析器、分块策略**（`chunk_strategy_version`）|① 候选池；证据标注要重新映射|
|**Embedding 模型**（`embedding_model_version`）**、索引参数**|① 候选池|
|**查询改写提示词**|① 候选池|
|**重排模型**|② 排名|
|**生成提示词**|④ 生成|
|**评测集**|新旧分数不能直接比|

生成有随机性，差距小或样本少时要重复跑。pass@k 指 k 次里至少成功一次，pass^k 指 k 次全部成功；单次成功率 90% 时，连跑 5 次全部成功的概率约 59%（0.9 的 5 次方，假设各次独立），要求稳定的场景看 pass^k。

## 2 知识库更新与运维

**知识库上线后一直在变。更新要先把新版本完整写好、验证通过，再原子切换，旧版本留着用于回滚。一次回答从召回到引用只读同一个快照，否则会把新旧版本拼在一起。权限在召回之前过滤，并一路带到缓存、日志和引用。**

每个块入库时都带一组元数据，更新和权限靠它们实现：`version_id` 标识文档某一版的不可变快照，`content_hash` 是内容指纹，`is_deleted` 是软删除标记，`acl` 和 `tenant_id` 记录谁能看，`parent_id` 指向父块（检索命中小块后，换成它所在的完整段落交给模型）。

### 2.1 大规模建库

**百万级文档建库要分阶段、可断点续跑、可抽检。** 把建库拆成解析、分块、向量化、写索引四个阶段，用队列串起来，每个阶段单独并行、单独重试。

|阶段|瓶颈在哪|怎么并行|怎么断点续跑|
|---|---|---|---|
|**解析**|CPU 和内存，扫描件的 OCR 要 GPU；格式最杂，最容易失败|按文档并行，每个 Worker 领一批|每篇文档记状态（待处理、处理中、完成、失败），重试仍失败的转人工队列|
|**分块**|CPU，四个阶段里最快|按文档并行|`chunk_id` 由 `doc_id`、`version_id` 和块序号确定生成，重跑不产生重复块|
|**向量化**|调 API 时卡在限流和配额，本地模型卡在 GPU 吞吐|攒批调用（如 32 或 64 条一批，经验值），并发数按配额设|`content_hash` 没变的块跳过；遇到限流按指数退避重试|
|**写索引**|网络往返次数和索引构建|攒批写入，不逐条写|以 `chunk_id` 为主键 upsert，重复写入结果不变|

跑完不等于能上线，还要抽检和验收：

|检查|做法|能发现什么|例子|
|---|---|---|---|
|**切分抽检**|随机抽一批块人工看（如 100 块，经验值）|表格、代码块被切断，块里缺主语|住宿标准表的后半截没有表头|
|**块数分布**|统计每篇文档切出多少块，看异常值|解析失败或切得太碎|几十页的 PDF 只切出 1 块，多半是扫描件没走 OCR|
|**评测集冒烟**|用一小组有标准答案的问题跑检索|向量化或索引配置出错|Q2 的 `E1042` 能否命中错误码表所在的块|

- **先小后大**：先拿一小批覆盖三类语料的文档跑通全流程，抽检和冒烟都通过再放量；放量后才发现切分有问题，花掉的向量化费用就浪费了。
- **成本估算**：开跑前先算两笔账，单价查所用模型当时的定价。例如 50 万块、768 维的向量约占 1.5 GB。

```text
向量化费用 ≈ 文档数 × 平均每篇 Token 数 ×（1 + 重叠比例）× 每 Token 单价
向量存储   ≈ 块数 × 维度 × 4 字节（float32，不含索引本身的开销）
```

### 2.2 变更同步

**用 Webhook、CDC 或轮询发现变更；按内容哈希判断要不要重新处理。** 变更发现只回答“哪篇文档可能变了”，`content_hash` 才回答“哪些块真的变了”。常见组合是事件驱动加轮询兜底，中间用消息队列解耦。

|方式|由谁发起|实时性|可靠性|适合的数据源|例子|
|---|---|---|---|---|---|
|**Webhook**|源系统在变更时主动通知|最高|通知可能漏发，要有兜底|支持回调的文档平台、代码仓库|《差旅报销制度》发布 2025 版时，文档平台推来一条发布事件|
|**变更数据捕获（Change Data Capture，CDC）**|同步组件监听数据库的变更日志（如 binlog）|高，经验上是秒级|行级变更不会漏，但会重复和延迟，搭建较复杂|内容存在数据库里的结构化数据|客服 FAQ 存在业务库里，每天的增改都被捕获|
|**定时轮询**|索引一方按固定间隔扫描，比对 `updated_at`|取决于间隔|实现最简单；间隔大会滞后，还给源系统加压力|不支持通知的文件目录和老系统|每晚扫一遍共享盘，补上前两种漏掉的变更|

- **哈希算的是内容**：`content_hash` 是正文或块内容的哈希，不是文件哈希。文件改了名而正文没变，不触发重算；正文变了，也只重算哈希变了的块。
- **两类语料走不同的路**：客服 FAQ 量小而频繁，走 CDC 加增量。《差旅报销制度》发新版是低频的整篇替换，走 Webhook 或人工触发：2025 版先进入待发布版本，验证后再切换；2023 版记上失效时间但不删除，Q4 还要对比两版。

发现变更之后，三种操作各有一套动作：

|操作|要做什么|常见的错|例子|
|---|---|---|---|
|**新增**|分块后算 `content_hash`，哈希不存在才向量化，再写入向量库、关键词索引和元数据库|消息重复投递，同一块写了两份|FAQ 新增一条问答|
|**修改**|写入带新 `version_id` 的块，先不参与检索；三处都写成功后原子切换活动版本；旧块标记 `is_deleted`，延后清理|先删后写，中间有一段查不到；只写不删，新旧同时命中；重新分块后块数变了，upsert 盖不掉多出的旧块|FAQ 某条答案改了一句话|
|**删除**|先标记 `is_deleted`，再从向量库、关键词索引和各级缓存里一起清掉|只删了向量库，关键词检索还能搜到|FAQ 下线一条过期的活动说明|

### 2.3 增量更新与全量重建

**日常走增量，换模型或换切分策略才全量重建。** 增量便宜、及时，但依赖变更发现不漏；全量贵，但能把整个索引重新对齐到源头。

|对比项|增量更新|全量重建|
|---|---|---|
|**触发条件**|文档变更事件|换 Embedding 模型、换切分策略、改元数据结构、故障恢复；手动或定时触发|
|**成本**|低，只处理变化的文档和块|高：全库重新向量化，过渡期两份索引并存|
|**更新延迟**|可以近实时|小时级，规模大时更久|
|**主要风险**|变更漏检，索引悄悄变旧|占算力和存储；切换做得不完整会影响线上|
|**例子**|客服 FAQ 每天的增改|Embedding 模型换代|

下面几类改动靠增量解决不了：

|改动|为什么要全量|
|---|---|
|**换 Embedding 模型**|新旧模型的向量不在同一个空间：维度不同时多数向量库直接拒绝写入或查询，维度相同时相似度也不可比。查询只能用一个模型编码，所以新旧向量不能混在一个索引里|
|**换切分策略**|块大小、重叠或解析方式变了，新旧块粒度不同，混在一起评测结果无法归因。可以按 `chunk_strategy_version` 分批迁移，但一次检索只读一个策略版本|
|**改元数据结构**|旧块没有新字段，按新字段过滤时会被漏掉，每个块都要回填|
|**大量删除之后**|删除标记和索引碎片累积，可能拖慢检索、拉低召回；是否定期重建，看向量库的实现和删除比例|

- **软删除与物理删除**：**软删除（soft delete）** 只把 `is_deleted` 置为真，检索时过滤掉；能恢复误删、留下审计记录，但多占存储，也不满足“必须立即擦除”的合规要求。物理删除把块从向量库、关键词索引、元数据库和缓存里真正移除，彻底但难恢复。
- **清理时机**：常见做法是先软删除、过了保留期再物理删除，并留删除审计日志。保留多久由恢复目标、数据密级和合规要求决定，没有通用的天数；清理还要等正在读旧版本的请求结束。

### 2.4 热更新与模型升级

**新索引建好并验证后用别名原子切换，旧索引保留一段时间用于回滚。** 查询服务只认**别名（alias）**，不直接认具体的索引；上线和回滚都只是改别名的指向，所以不用停服，也没有查不到的空窗。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 318" width="880" height="318" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="879" height="317" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="154.0" y="35.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">① 切换前：后台建 v2</text>
<rect x="20" y="52" width="268" height="250" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<rect x="94" y="68" width="120" height="36" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="154.0" y="90.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">查询服务</text>
<line x1="154" y1="104" x2="154" y2="128" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="74" y="130" width="160" height="40" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="154.0" y="154.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">别名 kb_current</text>
<rect x="36" y="208" width="112" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="92.0" y="228.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">index_v1</text>
<text x="92.0" y="249.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">在线</text>
<rect x="160" y="208" width="112" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="216.0" y="228.7" font-size="13" fill="#065f46" text-anchor="middle" font-weight="normal">index_v2</text>
<text x="216.0" y="249.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">构建与验证</text>
<line x1="140" y1="172" x2="100.0" y2="205" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="154.0" y="286.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">v2 不对外：重建、追平增量、跑评测集</text>
<text x="440.0" y="35.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">② 别名原子切换到 v2</text>
<rect x="306" y="52" width="268" height="250" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<rect x="380" y="68" width="120" height="36" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="440.0" y="90.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">查询服务</text>
<line x1="440" y1="104" x2="440" y2="128" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="360" y="130" width="160" height="40" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="440.0" y="154.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">别名 kb_current</text>
<rect x="322" y="208" width="112" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="378.0" y="228.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">index_v1</text>
<text x="378.0" y="249.3" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="normal">保留，可回滚</text>
<rect x="446" y="208" width="112" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="502.0" y="228.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">index_v2</text>
<text x="502.0" y="249.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">在线</text>
<line x1="454" y1="172" x2="494.0" y2="205" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="426" y1="172" x2="386.0" y2="205" stroke="#d97706" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-amber)"/>
<text x="440.0" y="286.3" font-size="12" fill="#d97706" text-anchor="middle" font-weight="normal">回滚：把别名指回 v1</text>
<text x="726.0" y="35.0" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">③ 确认稳定后清理 v1</text>
<rect x="592" y="52" width="268" height="250" rx="8" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<rect x="666" y="68" width="120" height="36" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="726.0" y="90.7" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="normal">查询服务</text>
<line x1="726" y1="104" x2="726" y2="128" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="646" y="130" width="160" height="40" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="726.0" y="154.7" font-size="13" fill="#78350f" text-anchor="middle" font-weight="normal">别名 kb_current</text>
<rect x="608" y="208" width="112" height="52" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="664.0" y="228.7" font-size="13" fill="#6b7280" text-anchor="middle" font-weight="normal">index_v1</text>
<text x="664.0" y="249.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">已删除</text>
<rect x="732" y="208" width="112" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="788.0" y="228.7" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="normal">index_v2</text>
<text x="788.0" y="249.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">在线</text>
<line x1="740" y1="172" x2="780.0" y2="205" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="726.0" y="286.3" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">v1 删除后，回滚只能重建</text>
<line x1="290" y1="177.0" x2="304" y2="177.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="576" y1="177.0" x2="590" y2="177.0" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
</svg>


|步骤|做什么|要点|
|---|---|---|
|**1 建新索引**|后台按新配置建 `index_v2`，线上继续读 `index_v1`|每个块的原始文本必须留着，向量才能重算|
|**2 追平增量**|重建期间文档还在变：两个索引双写，或建完后回放这段时间的变更|切换前核对两边的文档数和版本|
|**3 验证**|在 v2 上跑评测集，再抽样看 Q1、Q2 这类问题的召回结果|通过标准事先定好，不达标就不切|
|**4 切换别名**|把别名从 v1 改指 v2，一步完成|没有“一半数据是新的”这种中间状态|
|**5 观察**|盯灰度指标，也可以先只切一小部分流量|任一关键指标告警就暂停|
|**6 保留旧索引**|v1 原样保留一段时间|回滚就是把别名指回 v1|
|**7 清理**|确认稳定后删除 v1|删了之后要回滚只能重建|

Embedding 模型升级也走这七步（常说的五步是重建、新旧并行对比、别名切流、保留旧索引、确认后删除），只多一条约束：查询用哪个模型编码，必须和它读的索引一致，所以查询侧的模型要和别名一起切。过渡方式有三种：

|策略|做法|好处|代价|
|---|---|---|---|
|**双索引并行**|旧索引继续服务，新索引建完后一次切换|切换瞬间完成|过渡期双倍存储；切换前没有线上数据|
|**渐进式迁移**|按 `embedding_model_version` 分区，查询用两个模型各编码一次、各搜各的分区，再合并|任何时刻都可用|过渡期每次查询要编码两次、检索两次|
|**灰度切换**|新索引建好后先导入一小部分流量（如 5%～10%，经验值），对比指标后逐步放大|有线上数据，风险最低|周期长，需要流量分配能力|

- **灰度看什么**：检索命中率、平均回答延迟、引用准确性、用户负面反馈率。一组示例阈值依次是下降超过 5%、上升超过 20%、下降超过 3%、上升超过 2%，实际要按历史基线校准。
- **回滚**：把别名指回旧索引，前提是旧索引没删。模型升级的回滚要把查询侧模型和索引一起切回，升级前要记下旧模型的名称、版本和对应的索引。
- **查询前校验**：查询时发现块的 `embedding_model_version` 与当前模型不一致，就拒绝或告警。

### 2.5 快照与版本

**一次回答从检索到引用只读同一个快照，避免新旧版本混在一个回答里。** 别名切换保证每一次检索读到的索引是完整的，但一次回答要读很多次：多路召回、重排、按 `parent_id` 取父块、补充检索、生成引用时回查原文。每次都读“当前最新”，更新又恰好发生在中间，就会出两类问题。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 372" width="880" height="372" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="s-gray" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="s-green" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="s-amber" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="s-red" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="879" height="371" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<line x1="150" y1="348" x2="858" y2="348" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="854" y="364.3" font-size="12" fill="#6b7280" text-anchor="end" font-weight="normal">时间</text>
<line x1="452" y1="20" x2="452" y2="344" stroke="#d97706" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="460" y="34.3" font-size="12" fill="#d97706" text-anchor="start" font-weight="normal">发布 v2：新版本全部写完并校验后，一步切换</text>
<text x="24" y="63.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">后台更新</text>
<rect x="236" y="44" width="210" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="341.0" y="63.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">写入 v2（未发布，检索不可见）</text>
<text x="24" y="107.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">已发布快照</text>
<rect x="150" y="88" width="296" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="298.0" y="107.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">快照 v1：只有 2023 版</text>
<rect x="458" y="88" width="400" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="658.0" y="107.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">快照 v2：加入 2025 版</text>
<text x="24" y="162.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">回答 A</text>
<text x="24" y="181.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">更新进行中提问</text>
<rect x="312" y="150" width="58" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="341.0" y="169.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">召回</text>
<rect x="378" y="150" width="58" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="407.0" y="169.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">重排</text>
<rect x="466" y="150" width="58" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="495.0" y="169.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">取父块</text>
<rect x="532" y="150" width="58" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="561.0" y="169.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">引用</text>
<text x="604" y="169.3" font-size="12" fill="#1e3a8a" text-anchor="start" font-weight="normal">开始时定下 v1，全程读 v1</text>
<text x="24" y="220.7" font-size="13" fill="#1f2937" text-anchor="start" font-weight="bold">回答 B</text>
<text x="24" y="239.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">发布之后提问</text>
<rect x="512" y="208" width="58" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="541.0" y="227.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">召回</text>
<rect x="578" y="208" width="58" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="607.0" y="227.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">重排</text>
<rect x="644" y="208" width="58" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="673.0" y="227.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">取父块</text>
<rect x="710" y="208" width="58" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="739.0" y="227.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">引用</text>
<text x="782" y="227.3" font-size="12" fill="#065f46" text-anchor="start" font-weight="normal">全程读 v2</text>
<rect x="140" y="266" width="718" height="54" rx="8" fill="none" stroke="#ef4444" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="24" y="290.7" font-size="13" fill="#991b1b" text-anchor="start" font-weight="bold">错误做法</text>
<text x="24" y="309.3" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">每一步都读“最新”</text>
<rect x="312" y="278" width="58" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="341.0" y="297.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">召回</text>
<rect x="378" y="278" width="58" height="30" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="407.0" y="297.3" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="normal">重排</text>
<rect x="466" y="278" width="58" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="495.0" y="297.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">取父块</text>
<rect x="532" y="278" width="58" height="30" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="561.0" y="297.3" font-size="12" fill="#065f46" text-anchor="middle" font-weight="normal">引用</text>
<text x="604" y="297.3" font-size="12" fill="#991b1b" text-anchor="start" font-weight="normal">前半读 v1、后半读 v2：半新半旧</text>
</svg>


|现象|怎么发生的|例子（Q1，2025 版正在入库）|
|---|---|---|
|**引用的块已经不存在**|召回时读到旧块，生成引用时旧块已被替换或清理|回答引用了 2023 版的某一节，点开链接是空的|
|**半新半旧**|召回的子块来自旧版，取回的父块来自新版；或者正文、权限、向量各读各的“最新”|住宿标准的数字出自 2023 版，适用条件出自 2025 版，拼出一个两版都没写过的结论|

|做法|说明|
|---|---|
|**请求开始时定下 `version_id`**|取当前已发布快照的编号，之后的改写、各路召回、补充检索、取父块、引用校验都带着它|
|**只读已发布的版本**|新版本的正文、向量、元数据和权限全部写完并校验后才发布；构建中或构建失败的版本对检索不可见，旧版本继续服务|
|**跨存储共用一份版本清单**|向量库、关键词索引、元数据库按同一个快照编号读，不各自取“最新”|
|**旧版本延迟清理**|保留到还在读它的在线请求、评测和审计都结束|
|**回答里记录所用版本**|日志和引用带上 `version_id`，事后能在同一个快照上复现这次回答|

- **例子**：用户在 2025 版入库到一半时问 Q1。请求开始时已发布的快照还是 v1，这次回答全程读 v1，给出 2023 版的数字并标明版本；发布之后的下一个请求全程读 v2。两个回答可以不同，但各自内部一致。
- **不覆盖历史**：更新时给旧版本记上失效时间，再插入新版本，不原地改写。这样既能按快照读，也能回答 Q4 这类要同时读两个版本的问题。

### 2.6 更新链路的可靠性

**幂等、乱序、重试和死信队列都要处理，否则会出现幽灵数据。** 向量库、关键词索引和元数据库不在同一个事务里，任何一步失败都会留下不一致。判断标准是以元数据库为准：另外两处是它的派生物，对不上时按元数据库去修。

|问题|怎么发生|做法|例子|
|---|---|---|---|
|**重复投递**|消息队列在网络抖动、消费者崩溃后会重发|幂等键：`doc_id` 加 `version_id`（或 `content_hash`）做唯一约束，向量以 `chunk_id` 为主键 upsert；并发下“先查再写”不可靠|同一条 FAQ 更新事件到了两次，库里仍只有一份|
|**乱序到达**|同一文档的新事件先到、旧事件后到|事件带单调递增的版本号，比当前版本旧的丢弃并打点；同一 `doc_id` 的事件进同一分区，按序消费|一条 FAQ 连改两次，先改的那次后到|
|**部分失败**|三处存储只写成功了一部分|超时、限流按指数退避重试；格式错误这类重试也没用的，以及重试耗尽的，进**死信队列（Dead Letter Queue，DLQ）** 并告警，定期复查后重新投递|2025 版 PDF 某一页解析报错，进死信队列等人工处理|
|**向量库与元数据库不一致**|一边写了、另一边没写，又没人发现|**发件箱模式（Transactional Outbox）**：变更事件和业务数据在同一个事务里落表，再由消费者幂等处理；每个块记录索引状态；定时对账补差|元数据库已标记删除，向量库里还在|
|**任务长时间卡住**|消费者领了任务后崩溃，状态一直停在“处理中”|领任务时写入领取凭证和领取时间，超过租约（如 10 分钟，示例值）就允许别的消费者接管|一批重算向量的任务停在半路|

**幽灵数据**指源头已经删除、被新版本取代或收回了权限，索引里却还能搜到的块。它不报错，只能靠**对账（reconciliation）** 发现：定期比对源系统、元数据库、向量库和关键词索引，找出“元数据库里 `is_deleted` 为真、向量库里还能搜到”的块，以及源系统与索引的 `acl` 对不上的块，再补删或重新索引。

|监控项|含义|示例阈值（按业务校准）|
|---|---|---|
|**索引延迟**|从文档变更到能被检索到的时间|超过 5 分钟|
|**死信队列积压**|等待人工处理的事件数|超过 100|
|**陈旧文档数**|源头已更新、索引还没更新的文档|超过 10|
|**ACL 不一致数**|源系统与索引里权限对不上的块|大于 0|

同一套做法，常见的叫法有好几种：

|本章用词|其他常见叫法|容易混的地方|
|---|---|---|
|**别名切换**|蓝绿（Blue-Green）切换、双索引切换、active / standby 切换|别名管一次检索，快照管一次回答|
|**软删除与清理**|逻辑删除；物理删除、压实（compaction）|向量库内部的删除标记（tombstone）是引擎的机制，`is_deleted` 是业务字段|
|**对账**|reconciliation、补偿任务|重试处理已知的失败，对账找没被发现的不一致|

### 2.7 权限与时效

**权限必须在召回前过滤；缓存、日志、引用都要带上租户和权限。** 授权策略由身份系统决定，向量库的元数据过滤只是执行手段；模型不参与授权，提示词里写“不要泄露”不算权限控制。

|字段|含义|检索条件|例子|
|---|---|---|---|
|**`tenant_id`**|块属于哪个租户|等于当前登录租户|集团下两家子公司的制度互不可见|
|**`acl`**|访问控制列表（Access Control List，ACL）：哪些部门、角色能看这个块|与当前用户的权限标签有交集|2025 版附录的 `acl` 是“正式员工”|
|**`is_deleted` 和有效期**|块是否已发布、仍然有效|未删除，且当前时间在生效与失效时间之间|2023 版在 2025 版生效时记上失效时间|

`acl` 要从文档继承到它的每个块、父块，以及由它生成的摘要和图片描述。过滤放在召回之前有两个原因：

- **后过滤凑不够结果**：先取 `recall_top_k` 再过滤，无权的块占掉名额，有权看的证据被挤出去。
- **进了候选就可能泄露**：这是更主要的原因。无权内容一旦进入候选或上下文，就可能经由摘要、引用、缓存和日志流出去。实习生问 2025 版附录里的内容，召回前过滤后候选池里没有附录块，系统按证据不足处理；只靠提示词约束，附录的内容可能已经进了摘要或缓存。
- **二次检查只是补充**：组装上下文之前、返回引用之前可以各再校验一次，但不能代替召回前过滤。

|要受权限约束的地方|不约束会怎样|做法|
|---|---|---|
|**向量检索**|无权的块进入候选池|检索条件带 `tenant_id` 和 `acl`|
|**关键词检索**|向量一路过滤了，BM25 一路把无权的块带回来|所有召回路径用同一个授权条件|
|**重排**|无权块的正文被送进重排模型|只重排过滤后的候选|
|**缓存键**|正式员工的回答被缓存，实习生问同一句话直接命中|键里带租户、权限摘要和索引版本；权限收回时让相关缓存失效|
|**日志与 Trace**|排查问题的人在 Trace 里读到无权的原文|默认只记块 ID、分数、版本和过滤结果，原文按需留存|
|**引用链接**|引用的标题和链接暴露了无权文档|返回引用前再核对一次权限|
|**评测数据**|评测集和回放样本带着高密级内容流到更多人手里|评测数据同样带租户和权限边界|

权限变更多久生效，取决于变的是哪一侧：

|变更|改哪里|多久生效|
|---|---|---|
|**用户侧**：离职、转岗|只改身份系统；每次请求实时取用户的权限标签，不动索引|下一次请求就生效，前提是缓存键带权限摘要|
|**文档侧**：改密级|更新这篇文档所有块的 `acl`（向量库支持时只改元数据，不重算向量），并让相关缓存失效|取决于同步链路的延迟，这段时间就是越权窗口；按最高优先级处理，并监控 ACL 不一致数|

内容时效也用字段管：价格、政策这类内容过期后，靠 `is_deleted` 或有效期字段从检索条件里排除，不留给模型判断。证据带着版本和 `updated_at` 进上下文，回答里写明“依据 2025 版”和更新日期，系统没发现过时，用户也能自己判断。

### 2.8 性能与成本

**延迟主要花在重排和生成上；靠缓存、并行、分层模型来降。** 这个判断的前提是清洗、分块、向量化都在离线完成，向量库建了 ANN 索引；把这些放到请求时做，瓶颈就在检索之前。

|阶段|相对大小|由什么决定|
|---|---|---|
|**改写**|中：多一次模型调用|模型大小、输出长度|
|**召回**|小|索引类型和参数、过滤条件、路数|
|**重排**|大|候选数 × 每个候选的长度，交叉编码器要逐对计算|
|**生成**|最大|输入 Token 数和输出长度|

一组经验估算能看出量级差别（需实测）：并行召回、查询向量缓存各省几十毫秒；流式输出让首个 Token 提前 200～500 ms，回答缓存命中时省 500 ms 以上。

|手段|做法|换来什么|代价|
|---|---|---|---|
|**多路并行**|向量检索、BM25 和多个改写查询同时发出|召回耗时取最慢的一路，不是各路相加|并发占用更多连接和配额|
|**查询向量缓存**|相同查询文本的向量直接复用|省一次 Embedding 调用|换 Embedding 模型后要全部失效|
|**检索结果缓存**|相同查询加相同过滤条件，复用候选列表|省掉召回和重排|索引一更新就过期|
|**回答缓存**|相同或语义相近的问题直接返回已有回答|命中时省掉整条链路|相近的问题答案未必相同，“一线城市”和“二线城市”只差一个词；权限、索引、提示词变了都要失效|
|**减少进重排的候选**|调小 `recall_top_k`，或先用规则筛掉一批|重排耗时随候选数下降|候选太少会把正确的块挡在重排之外|
|**流式输出**|边生成边返回|首个 Token 更早到，体感变快|总耗时和费用不变|
|**分层模型**|改写、意图路由用小模型，简单问题也交给小模型回答，复杂问题才用大模型|这几步更快、更便宜|小模型判断错会带偏后面所有环节，要单独评测|
|**批量与量化**|离线向量化攒批调用；向量用半精度或二值量化存储，如 pgvector 的 `halfvec` 类型和 `binary_quantize` 函数、Milvus 的 IVF_RABITQ 索引|调用次数和存储成本下降|量化损失精度，要实测召回|

缓存键必须带上租户、权限和索引版本，否则缓存会绕过权限过滤和快照。回答缓存还要加上提示词版本和生成模型版本。

```text
缓存键 = hash(tenant_id, 权限摘要, version_id, 归一化后的查询)
```

## 参考资料

1. JavaGuide，[《AI 应用开发知识体系》](https://javaguide.cn/ai/)：《RAG 优化：从召回、重排到上下文工程》、《RAG 评测：从离线数据集到线上可观测性》、《RAG 知识库文档如何更新：增量更新、版本控制、去重与全量重建》、《AI 应用系统设计：从 Prompt Demo 到生产级架构》、《AI 应用评测体系：从 Golden Set 构建到线上灰度闭环》、《LLM/Agent 安全实战：从 Prompt Injection、工具越权到沙箱隔离》、《AI 可观测性与 Trace：如何还原 Agent 的完整执行过程》
2. Jimmy Song，[《智能体构建指南：AI 原生基础设施与运行时架构实践》](https://jimmysong.io/zh/book/ai-handbook/)：《面向开发者的 RAG 系统最佳实践》、《RAG 的可观测性：如何监控检索增强生成系统》、《输出控制、可信性与评测体系》、《实时上下文》、《智能体评估评什么：结果、轨迹与三层归因》、《黄金数据集：题目从哪来、怎样维护、何时淘汰》、《评估器：确定性检查、参考比对与 LLM 评审的校准》、《回归闭环：Badcase 分诊、实验、灰度与发布门禁》
3. [pgvector：README](https://github.com/pgvector/pgvector)
4. [Milvus 文档：IVF_RABITQ](https://milvus.io/docs/ivf-rabitq.md)
5. [Ragas 文档](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)：Context Precision、Context Recall、Faithfulness、Response Relevancy、Noise Sensitivity
6. [Wikipedia](https://en.wikipedia.org/wiki/Main_Page)：Discounted cumulative gain、Mean reciprocal rank
7. Onefly，《Agent 面试 800 问》
