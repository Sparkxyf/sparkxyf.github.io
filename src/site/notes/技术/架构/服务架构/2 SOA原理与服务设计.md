---
{"dg-publish":true,"permalink":"/技术/架构/服务架构/2 SOA原理与服务设计/","tags":["服务架构"],"dgShowToc":true,"dg-note-properties":{"tags":["服务架构"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1104 332" width="1104" height="332" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>SOA原理与服务设计：用八条原则把逻辑做成可组合的服务，按服务层建模，靠服务目录和治理落地</title>
<rect x="0.5" y="0.5" width="1103" height="331" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="203.1" y="18" width="698" height="46" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="552.0" y="46.4" font-size="15" fill="#1e3a8a" text-anchor="middle" font-weight="bold">SOA原理与服务设计：用八条原则把逻辑做成可组合的服务，按服务层建模，靠服务目录和治理落地</text>
<path d="M552.0,64 L552.0,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M102.0,86 L1002.0,86" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M102.0,86 L102.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="18.0" y="106" width="168" height="52" rx="6" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="102.0" y="128.1" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">1 基本概念</text>
<text x="102.0" y="145.9" font-size="11.5" fill="#1f2937" text-anchor="middle">范式、架构与核心术语</text>
<rect x="18.0" y="166" width="168" height="148" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="28.0" y="188.1" font-size="11.5" fill="#1f2937">· 三种 SOA 定义口径</text>
<text x="28.0" y="210.1" font-size="11.5" fill="#1f2937">· 设计范式与架构模型</text>
<text x="28.0" y="232.1" font-size="11.5" fill="#1f2937">· 服务、能力、契约</text>
<text x="28.0" y="254.1" font-size="11.5" fill="#1f2937">· 服务组合与服务目录</text>
<text x="28.0" y="276.1" font-size="11.5" fill="#1f2937">· Web 服务与统一契约</text>
<path d="M282.0,86 L282.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="198.0" y="106" width="168" height="52" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.2"/>
<text x="282.0" y="128.1" font-size="13.5" fill="#78350f" text-anchor="middle" font-weight="bold">2 目标与收益</text>
<text x="282.0" y="145.9" font-size="11.5" fill="#78350f" text-anchor="middle">走出竖井式应用</text>
<rect x="198.0" y="166" width="168" height="148" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="208.0" y="188.1" font-size="11.5" fill="#1f2937">· 竖井式应用的五个问题</text>
<text x="208.0" y="210.1" font-size="11.5" fill="#1f2937">· 4 个战略目标</text>
<text x="208.0" y="232.1" font-size="11.5" fill="#1f2937">· 3 个结果收益</text>
<text x="208.0" y="254.1" font-size="11.5" fill="#1f2937">· 四个支柱</text>
<text x="208.0" y="276.1" font-size="11.5" fill="#1f2937">· 挑战与代价</text>
<path d="M462.0,86 L462.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="378.0" y="106" width="168" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="462.0" y="128.1" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 设计原则与宣言</text>
<text x="462.0" y="145.9" font-size="11.5" fill="#1e3a8a" text-anchor="middle">设计原则与指导原则</text>
<rect x="378.0" y="166" width="168" height="148" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="388.0" y="188.1" font-size="11.5" fill="#1f2937">· 八条设计原则</text>
<text x="388.0" y="210.1" font-size="11.5" fill="#1f2937">· 共同指向互操作性</text>
<text x="388.0" y="232.1" font-size="11.5" fill="#1f2937">· Don Box 四条信条</text>
<text x="388.0" y="254.1" font-size="11.5" fill="#1f2937">· 宣言 6 条价值</text>
<text x="388.0" y="276.1" font-size="11.5" fill="#1f2937">· 14 条指导原则</text>
<path d="M642.0,86 L642.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="558.0" y="106" width="168" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="642.0" y="128.1" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 特性、类型与技术</text>
<text x="642.0" y="145.9" font-size="11.5" fill="#1e3a8a" text-anchor="middle">架构范围与技术载体</text>
<rect x="558.0" y="166" width="168" height="148" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="568.0" y="188.1" font-size="11.5" fill="#1f2937">· 四个特性</text>
<text x="568.0" y="210.1" font-size="11.5" fill="#1f2937">· 四种架构类型</text>
<text x="568.0" y="232.1" font-size="11.5" fill="#1f2937">· SOAP、WSDL、UDDI</text>
<text x="568.0" y="254.1" font-size="11.5" fill="#1f2937">· ESB：七个模式</text>
<text x="568.0" y="276.1" font-size="11.5" fill="#1f2937">· REST 六个约束</text>
<path d="M822.0,86 L822.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="738.0" y="106" width="168" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="822.0" y="128.1" font-size="13.5" fill="#064e3b" text-anchor="middle" font-weight="bold">5 服务模型与建模</text>
<text x="822.0" y="145.9" font-size="11.5" fill="#064e3b" text-anchor="middle">分层建模候选服务</text>
<rect x="738.0" y="166" width="168" height="148" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="748.0" y="188.1" font-size="11.5" fill="#1f2937">· 四种服务模型</text>
<text x="748.0" y="210.1" font-size="11.5" fill="#1f2937">· 服务层至少两层</text>
<text x="748.0" y="232.1" font-size="11.5" fill="#1f2937">· 分解业务问题</text>
<text x="748.0" y="254.1" font-size="11.5" fill="#1f2937">· 分析三步</text>
<text x="748.0" y="276.1" font-size="11.5" fill="#1f2937">· 建模 12 步与 14 步</text>
<text x="748.0" y="298.1" font-size="11.5" fill="#1f2937">· 实体与资源</text>
<path d="M1002.0,86 L1002.0,106" fill="none" stroke="#6b7280" stroke-width="1.5" stroke-linejoin="round"/>
<rect x="918.0" y="106" width="168" height="52" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="1002.0" y="128.1" font-size="13.5" fill="#064e3b" text-anchor="middle" font-weight="bold">6 生命周期与治理</text>
<text x="1002.0" y="145.9" font-size="11.5" fill="#064e3b" text-anchor="middle">从采用计划到退役</text>
<rect x="918.0" y="166" width="168" height="148" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="928.0" y="188.1" font-size="11.5" fill="#1f2937">· 自上而下与自下而上</text>
<text x="928.0" y="210.1" font-size="11.5" fill="#1f2937">· 11 个阶段</text>
<text x="928.0" y="232.1" font-size="11.5" fill="#1f2937">· 采用计划与目录分析</text>
<text x="928.0" y="254.1" font-size="11.5" fill="#1f2937">· 治理四类要素</text>
</svg>


|章节|说明|
|---|---|
|1 基本概念|SOA 有“架构”“范式”“架构风格”三种定义口径；在 Erl 的体系里，面向服务是由一组设计原则构成的设计范式，SOA 是为服务、服务组合和服务目录优化的技术架构|
|2 目标与收益|面向服务要解决竖井式应用带来的重复建设、膨胀和集成难题，追求 4 个战略目标并由此得到 3 个收益；落地靠四个支柱，代价是前期投入、设计复杂度和治理|
|3 设计原则与 SOA 宣言|八条原则是约束单个服务的设计原则，共同支撑内在互操作性；SOA 宣言的 6 条价值和 14 条指导原则讲的是取舍和做法，不是设计原则|
|4 SOA 的特性、类型与技术|SOA 有四个特性，按范围分四种类型、逐层包含；技术上先以 Web 服务和 ESB 为载体，ESB 是一组中介能力的集合；REST 有 6 条约束，统一接口在 Erl 体系里叫统一契约|
|5 服务模型与分析建模|服务按逻辑性质分任务、实体、公共、微服务四种模型，服务目录至少分两层；分析阶段逐个业务流程建模，Web 服务 12 步、REST 服务 14 步|
|6 项目生命周期与治理|自上而下先做服务目录蓝图，自下而上先满足眼前需求；SOA 项目分 11 个阶段，治理由准则、流程、人、度量四类要素构成|

## 1 基本概念

**SOA 有三种定义口径：Erl 和 SOA 宣言把它看成一种架构，OASIS 把它看成组织分布式能力的范式，Open Group 把它看成架构风格；在 Erl 的体系里，面向服务是一种设计范式，SOA 是承载服务的技术架构，二者合起来属于面向服务计算。**

SOA 一词的来历、它随 Web 服务兴起又式微的经过，见[《服务架构的演进》](1%20服务架构的演进)。

### 1.1 三种定义

**三种定义说的是同一件事的不同侧面：Erl 强调技术架构要为服务、组合和服务目录优化，OASIS 强调跨所有权边界组织和使用能力，Open Group 强调服务对应可重复的业务活动。**

|来源|定义|口径|侧重|
|---|---|---|---|
|**Thomas Erl**（第 2 版，2016）|一种为支持服务、服务组合和服务目录而优化的技术架构|架构|SOA 是技术架构；服务按面向服务的原则设计，架构为它们服务|
|**SOA 宣言**（2009）|“服务导向是指导信息技术运作的一个模式。面向服务架构（SOA）是一种应用服务导向的架构形式。”（官方中译）|架构|先有范式，应用范式得到架构|
|**OASIS SOA-RM 1.0**（2006）|一种组织和使用分布式能力的范式（paradigm），这些能力可能归不同的所有权域控制；它为提供、发现、交互和使用能力提供统一的手段|范式|能力如何跨组织边界被发现和使用，刻意不谈技术|
|**The Open Group**|一种支持服务导向的架构风格（architectural style）；服务是一项可重复业务活动的逻辑表示，有明确的结果，自包含，可以由其他服务组成，对消费者是黑盒|架构风格|服务和业务活动对应|

- **OASIS 刻意不用的词**：参考模型不用“松耦合”“粗粒度”，理由是这两个词是主观的取舍，没有可用的度量；Web 服务也没有写进去，因为它太偏具体方案，不适合放进通用的参考模型。
- **SOA 不等于 Web 服务**：W3C 的《Web Services Architecture》专门指出，用 Web 服务技术实现一个分布式系统，并不会自动把分布式对象架构变成 SOA。
- **OASIS 的几个基础概念**：服务能被使用，要先满足**可见性（visibility）**：消费者知道它（awareness）、双方愿意交互（willingness）、彼此可达（reachability）；使用服务的实际结果叫**真实世界效果（real world effect）**，表现为共享状态的变化，提供方内部做了什么消费者不可知；使用服务所需的信息都在**服务描述（service description）**里。

### 1.2 范式与架构

**Erl 把“面向服务”和“SOA”分开：面向服务是一套设计原则构成的设计范式，规定服务该怎么设计；SOA 是让服务成为表达解决方案逻辑的主要手段的架构模型；面向服务计算是包括二者在内的总称。**

|概念|英文|在 Erl 体系里指什么|例子|
|---|---|---|---|
|**面向服务**|service-orientation|由一组特定设计原则构成的设计范式；建立在关注点分离之上，特点是把解决方案逻辑做成企业资源：解决眼前问题，同时对更大的问题保持不可知|用八条原则设计用户服务，让它不只服务于某一个系统|
|**面向服务架构**|service-oriented architecture，SOA|一种架构模型：以服务作为表达解决方案逻辑的主要手段，以实现面向服务计算的战略目标|企业的服务目录、组合平台、契约标准|
|**面向服务计算**|service-oriented computing|总称，包括 SOA、服务与面向服务、服务组合、服务目录四类要素|—|

- **SOA 一词被用得太宽**：媒体和厂商常把 SOA 当成面向服务计算的同义词。按 Erl 的区分，“这个服务设计得好不好”是面向服务的问题，“服务跑在什么样的架构上”才是 SOA 的问题。
- **原则与特征**：Erl 区分了设计特征、设计原则、设计范式、设计模式、设计标准、最佳实践几个设计术语。原则和特征的关系是：一致地应用八条原则（见 3.1），服务就会表现出一组共同的设计特征（见 2.1）。

### 1.3 核心术语

**服务是一组相关能力的容器，通过契约对外提供能力；服务组合是为一个父业务流程协作的一组服务，服务目录是在一个边界内独立标准化、独立治理的一组互补服务。**

|术语|英文|含义|例子|
|---|---|---|---|
|**服务**|service|通过已发布的 API 提供功能的软件程序，API 属于服务契约的一部分；只要所提供的任务定义清楚、能和其他相关任务相对隔离，就可以算一个服务；服务在物理上彼此独立|用户服务|
|**能力**|service capability|服务对外提供的一项功能；服务本质上是一组相关能力的容器，每个服务有自己的功能上下文|用户服务的“注册用户”“查询用户”|
|**服务契约**|service contract|对外表达服务能力的技术接口，还可以附带 SLA 这类给人看的文档；消费者只经过契约访问服务|一份 WSDL 加 XML Schema；或一组 HTTP 资源和媒体类型|
|**服务消费者**|service consumer|程序访问并调用服务时在运行时承担的角色；服务本身也可以是另一个服务的消费者|计费服务调用用户服务时，是用户服务的消费者|
|**不可知逻辑**|agnostic logic|不专属于某一个父任务、可以多处使用的逻辑；agnostic 源自希腊语“不知道”，指这段逻辑不知道、也不关心自己会被哪个流程使用|“发送通知”，注册、告警、账单提醒都能用|
|**非不可知逻辑**|non-agnostic logic|专属于一个单一用途任务的逻辑；它也能复用，但只在它的父业务流程范围内|“新用户开通”流程的步骤顺序和规则|
|**服务组合**|service composition|协同工作的一组服务，功能范围通常对应一个父业务流程，可以类比成传统的一个应用|开通流程依次调用用户服务、计费服务、通知服务|
|**服务目录**|service inventory|在代表整个企业或企业中一个有意义部分的边界内，独立标准化、独立治理的一组互补服务；一个企业有多个时，每个叫**域服务目录（domain service inventory）**|用户域、计费域各有一个服务目录|
|**候选服务**|service candidate|分析阶段建模出来的概念上的服务；到设计阶段有了物理契约，才成为服务|建模时定下的“候选用户服务”|

### 1.4 两种服务契约

**服务有两种实现介质：基于 SOAP 的 Web 服务每个服务定义自己的契约，REST 服务共享同一个统一契约；两者的技术细节分别见 4.3 和 4.5。**

|实现|契约由什么组成|契约归谁|例子|
|---|---|---|---|
|**Web 服务（SOAP-based Web service）**|WSDL 定义操作和消息，XML Schema（XSD）定义数据类型，WS-Policy 声明安全、可靠性等策略|每个服务一份|用户服务的 WSDL 里有“查询用户”操作，参数类型引用共享的用户 schema|
|**REST 服务（RESTful service）**|**统一契约（uniform contract）**：HTTP 方法、媒体类型等，服务目录内所有服务共用；各服务暴露的是自己的资源|服务目录内共享|`GET /users/42`，响应 `application/json`|

两种契约都可以再附带 SLA 等文档。Web 服务的契约是“每个服务各说各的方法名”，标准化要靠统一 schema 和命名规范；REST 服务的方法本身就是统一的，标准化的重点转到资源和媒体类型上。

## 2 目标与收益

**面向服务针对的是竖井式应用：每有一组新需求就建一个应用，逻辑重复、企业膨胀、集成越来越难；它追求 4 个战略目标，由此得到投资回报、组织敏捷和 IT 负担三方面的收益；这些收益要在服务目录建成之后才显现，前期投入和治理都比竖井式开发重。**

### 2.1 竖井式应用的问题

**竖井式应用（silo-based application）按“一组自动化需求对应一个应用”交付，单个项目简单、可预测，问题出在整个企业层面：重复、低效、膨胀、基础设施复杂，以及集成成为永恒的挑战。**

Erl 先承认这种做法的好处：每个方案只管一小组需求，业务分析一次只看一个流程，设计目标明确，交付周期相对可预测，每次新建还能用上最新的技术。问题在于这些应用的能力绑定在特定的需求和流程上，新需求来了，要么大改已有的应用，要么再建一个。

|问题|英文|表现|例子|
|---|---|---|---|
|**浪费**|It Can Be Highly Wasteful|各应用独立开发，大量功能在别处已经有了，构建它们的投入也是重复的|三个系统各自实现一遍“发送通知”|
|**没有看上去那么高效**|It's Not as Efficient as It Appears|项目范围看似收得紧，但一直在重建别处已有的逻辑，交付范围比实际需要的大|新系统又写一遍用户资料校验|
|**企业膨胀**|It Bloats an Enterprise|每个新应用都增加托管、维护、管理的负担，IT 在预算、资源和规模上不断膨胀|十几个系统各有一套部署和值班|
|**基础设施复杂、企业架构混乱**|It Can Result in Complex Infrastructures and Convoluted Enterprise Architectures|不同年代、不同平台的应用各有架构要求，都要托管|同一企业里几种语言、几代中间件并存|
|**集成成为永恒的挑战**|Integration Becomes a Constant Challenge|应用不是为彼此协作而设计的，每次要共享数据都得单独做一次集成|计费系统要用户数据，就专门写一个同步程序|

面向服务的对策是：一致地应用八条原则，服务就会表现出一组共同的设计特征（表示一致、依赖减少、对实现细节的感知减少、多用途和组合的机会增加、行为可预测、可用性和可伸缩性提高、对可用逻辑的感知提高），进而得到四项品质：

|品质|英文|含义|例子|
|---|---|---|---|
|**可复用逻辑增加**|Increased Amounts of Reusable Solution Logic|不属于任何一个应用或流程的逻辑封装成服务，多处共用|通知服务被五个流程共用|
|**应用专属逻辑减少**|Reduced Amounts of Application-Specific Logic|每个新流程只需写它专属的那部分|新流程只写编排逻辑和少量规则|
|**逻辑总量减少**|Reduced Volume of Logic Overall|重复逻辑消失，企业里需要维护的逻辑总量下降|三套通知模块合成一个服务|
|**内在互操作性**|Inherent Interoperability|服务按同一套标准设计，天然能交换数据|不写适配代码就能组合|

### 2.2 七个目标

**七个目标分两组：内在互操作性、联合、供应商多样化选择、业务与技术对齐是战略目标，投资回报、组织敏捷、IT 负担是由前四个带来的结果收益。**

|组|目标|英文|含义|例子|
|---|---|---|---|---|
|战略目标|**提高内在互操作性**|Increased Intrinsic Interoperability|互操作指数据共享；服务天然可以互相交换数据，减少集成的需要；它是其他目标的基础|新流程直接组合用户服务和通知服务|
|战略目标|**提高联合程度**|Increased Federation|资源和应用联合起来，同时各自保持自治和自我治理；靠大范围部署标准化、可组合的服务实现|各域内部各管各的，对外呈现一致的服务端点|
|战略目标|**增加供应商多样化选择**|Increased Vendor Diversification Options|能挑选“同类最佳”的产品和技术并在一个企业里混用；不是一定要多供应商，而是随时保留这个选项，前提是架构不绑定某一家平台|通知服务换一家短信供应商，契约不变|
|战略目标|**提升业务与技术的对齐**|Increased Business and Technology (Domain) Alignment|用服务层准确封装和表示业务模型，业务变化时服务能跟着调整|业务新增“企业用户”类型，主要改用户服务|
|结果收益|**提高投资回报**|Increased ROI|首次交付投入更多，换取之后反复复用的回报|通知服务第一次多花些时间做通用，之后的流程直接用|
|结果收益|**提高组织敏捷性**|Increased Organizational Agility|服务目录建成后，新需求的大部分逻辑已经存在，交付更快；Erl 的示意图里只需新建 35% 的逻辑时，交付周期约缩短一半|新增流程时，大部分能力直接调用已有服务|
|结果收益|**降低 IT 负担**|Reduced IT Burden|浪费和冗余减少，IT 规模和运营成本下降，治理和演进的开销降低|下线三套重复的通知模块|

- **敏捷不是一开始就有的**：Erl 明说，单看交付过程，面向服务并不倾向于提高敏捷；敏捷是服务目录建成以后才逐步达到的目标状态。
- **中译本的译名**：《SOA架构》把 Increased Business and Technology Domain Alignment 译作“同步提升业务与技术领域”，把 Reduced IT Burden 译作“减少IT成本”；后者比原意窄，原意还包括规模、治理和演进的负担。
- **预期与现实**：这些目标里的复用和回报，实际落地时普遍低于预期，见[《服务架构的演进》](1%20服务架构的演进)。

### 2.3 四个支柱

**面向服务能否落地取决于四个支柱：团队协作、教育、纪律、平衡范围；任何一个严重缺失都是重大风险，及早发现时应暂缓项目或缩小范围。**

|支柱|英文|要求|缺了会怎样|
|---|---|---|---|
|**团队协作**|Teamwork|跨项目的团队协作：服务是企业资源，不属于某一个项目|各团队各建一个“用户服务”，服务目录里出现重复|
|**教育**|Education|团队成员掌握共同的知识，并以此沟通和协作|有人按私有接口的习惯设计契约，和目录标准对不上|
|**纪律**|Discipline|一致地运用共同的知识，包括设计标准|赶工期时跳过契约评审，标准逐渐失效|
|**平衡范围**|Balanced Scope|以有意义且可控的范围实现前三项|一次覆盖全企业的“大爆炸”项目，迟迟交付不了|

- **平衡范围要考虑的因素**：文化障碍、权力结构、地理分布、业务领域的划分、利益相关方的支持和资金、可用的 IT 资源。
- **范围的形态**：范围要跨竖井，在预先定好的边界内成组交付相互配合的服务，建成“服务大陆”（continents of services），而不是“服务孤岛”（islands of services）。范围不必是全企业，按域建多个服务目录也可以（见 4.2）。

### 2.4 挑战与代价

**面向服务的收益在长期，代价在前期：设计更复杂、要先定设计标准、要做自上而下的分析、和敏捷交付有冲突、治理要求高；服务组合本身还有运行时的开销。**

|挑战|为什么|例子|
|---|---|---|
|**设计复杂度**|共享服务被许多组合使用，一旦出问题影响面大，单点故障和性能瓶颈要提前设计|通知服务宕机，所有要发通知的流程都受影响|
|**需要设计标准**|标准化契约、统一数据模型都要先定标准、再执行|服务目录内所有服务用同一份用户数据结构|
|**需要自上而下的需求分析**|要识别不可知逻辑，就得同时看多个业务流程，而不是只看眼前一个|先梳理注册、告警、账单提醒三个流程，再定通知服务的能力|
|**和敏捷交付冲突**|前期分析和标准化拉长首次交付，Arcitura 称之为 counter-agile|第一个项目比竖井式开发慢|
|**治理要求高**|共享服务的所有权、变更和版本都要有人管（见 6.4）|通知服务改契约，要评估所有消费者|
|**组合的运行开销**|一项能力要用到服务边界外的逻辑时，就要调用别的服务，带来调用开销，服务的自治程度也随之下降|一次请求串起五次服务调用|

## 3 设计原则与 SOA 宣言

**Erl 的八条原则是设计原则，约束单个服务怎样设计，八条共同支撑内在互操作性；Don Box 的四条信条是同一时期的另一种表述；SOA 宣言的 6 条价值和 14 条指导原则讲的是取舍和做法，属于指导原则，不是设计原则。**

### 3.1 八条设计原则

**八条原则出自 Erl 2007 年的《SOA Principles of Service Design》，第 6～13 章各讲一条，第 2 版附录 A 的一句话定义与之一致；每条原则都能转成设计评审时可以直接问的问题。**

|原则|英文|要求|判断问题|例子|
|---|---|---|---|---|
|**标准化服务契约**|Standardized Service Contract|同一服务目录里的服务遵守同一套契约设计标准|两个服务表示同一个业务对象时，数据结构和命名一致吗？|目录内所有服务引用同一份用户 schema，错误格式也统一|
|**服务松耦合**|Service Loose Coupling|契约对消费者的耦合要求低，契约本身也与周围环境（实现、技术、厂商）解耦|换掉服务的数据库或实现语言，消费者要跟着改吗？|通知服务换了短信网关，契约不变|
|**服务抽象**|Service Abstraction|契约只包含必要的信息，关于服务的信息只限于契约里公开的那些|消费者是否知道、甚至依赖服务内部用了哪张表、哪个产品？|契约里没有内部表名和第三方产品名|
|**服务可复用**|Service Reusability|服务包含并表达不可知逻辑，可以作为可复用的企业资源|这项能力除了眼前这个流程，还有哪些流程会用？|通知服务被注册、告警、账单提醒共用|
|**服务自治**|Service Autonomy|服务对其底层运行环境有高度的控制|别的系统负载高时，会不会拖慢它？它和别人共用数据库吗？|用户服务有自己的实例和数据存储|
|**服务无状态**|Service Statelessness|必要时把状态信息的管理推迟到服务之外，以减少资源占用|两次调用之间，服务要在内存里替调用方记住什么吗？|长流程的进度存进状态库，服务实例不持有|
|**服务可发现**|Service Discoverability|服务附带可沟通的元数据，能被有效地发现和理解|新团队不问人，能否从服务注册库或服务目录册找到它、看懂它？|注册库里有用途说明、能力清单、负责人|
|**服务可组合**|Service Composability|不论组合多大、多复杂，服务都能有效地参与组合|放进一个五步的组合里，它会不会成为瓶颈或单点？|用户服务既被开通流程调用，也被注销流程调用|

### 3.2 原则之间的关系

**八条原则里没有单独的“互操作性”原则，因为每一条都在为互操作出力；可组合性是其他原则的综合结果，能否满足它，往往直接取决于服务的标准化程度和跨服务数据交换做得好不好。**

|原则|对内在互操作性的作用|
|---|---|
|**标准化服务契约**|统一数据模型，给互操作定下基线|
|**服务松耦合**|对其他服务的依赖少，就能被更多不同的消费者调用|
|**服务抽象**|互操作只经过契约，底层逻辑可以独立演进，互操作长期稳定|
|**服务可复用**|为复用而设计，本身就要求能和许多潜在消费者互操作|
|**服务自治**|行为更可预测，复用潜力更大，能达到的互操作程度也更高|
|**服务无状态**|可用性和可伸缩性提高，能更频繁、更可靠地参与交互|
|**服务可发现**|想与之交互的一方更容易找到它|
|**服务可组合**|要能组合，先得能互操作|

- **复用和自治互相牵制**：一个服务复用得越多，负载和影响面越大；Erl 的说法是，自治程度越高，服务的行为越可预测，复用的潜力也越大，所以共享服务更需要独立的运行环境。

### 3.3 Don Box 的四条信条

**Don Box 2004 年为微软 Indigo（后来的 WCF）提出四条面向服务的信条，强调边界显式、服务自治、共享契约而不共享类、按策略判断兼容；他把面向服务定位为面向对象的补充。**

下表最后一列是按两边的定义归纳的对应关系，属于推断。

|信条|英文|含义|相近的原则|
|---|---|---|---|
|**边界是显式的**|Boundaries are explicit|跨服务边界的调用有成本、会失败，必须显式进行，不能伪装成本地调用|服务抽象、服务松耦合|
|**服务是自治的**|Services are autonomous|服务独立部署、独立演进，不受调用方控制|服务自治|
|**共享模式和契约，不共享类**|Services share schema and contract, not class|双方只共享消息结构和契约，不共享实现类型|标准化服务契约、服务松耦合|
|**兼容性由策略决定**|Service compatibility is determined based on policy|安全、可靠性这类能力之外的要求用机器可读的策略声明，交互前按策略判断能否兼容|服务可发现（策略是元数据的一部分）|

### 3.4 SOA 宣言

**SOA 宣言是 2009 年第二届国际 SOA 研讨会期间 17 位业界人士合写的共识文本，仿照《敏捷宣言》用“甲高于乙”的句式写了 6 条价值和 14 条指导原则，以 CC BY-SA 3.0 许可发布，有官方中译。**

- **经过**：2009 年初在德国 Dagstuhl 的服务工程研讨会上有人提议仿照《敏捷宣言》写一份 SOA 宣言；同年 10 月的研讨会上，工作组成员先各交一份草案，汇总出 50 多条价值陈述和 80 条原则，再用 48 小时压缩成 6 条价值和 14 条原则，在闭幕演讲中发布。
- **作者**：17 人，不到一半来自产品厂商，其余多是实践者，Thomas Erl、Grady Booch、Anne Thomas Manes、Stefan Tilkov 等都在其中。
- **注释版**：Erl 后来为宣言逐条写了注释（The Annotated SOA Manifesto），收进第 2 版附录 D；那是他个人的解读，不是工作组的立场。

6 条价值（中文为官方中译）。收尾一句是：“也就是说，虽然我们清楚地认识到右边条项的价值，我们更重视左边的条项。”

|更重视|其次|英文|含义|
|---|---|---|---|
|**商业价值**|技术策略|Business value over technical strategy|业务愿景决定技术怎么用，而不是技术决定业务方向；Erl 把“业务驱动”看成 SOA 的基础特性（见 4.1）|
|**战略目标**|具体项目的效益|Strategic goals over project-specific benefits|项目为企业级目标多付出一些，例如把能力做成通用的|
|**内在互操作性**|定制的集成|Intrinsic interoperability over custom integration|服务从设计上就能互相交换数据，而不是事后一对一地写集成|
|**共享服务**|为特殊目的具体实施|Shared services over specific-purpose implementations|优先把逻辑做成多方共享的服务，而不是只为一个用途实现|
|**灵活性**|优化|Flexibility over optimization|“优化”指为眼前需要调优某个应用的设计或加快交付，本身没错，但放在灵活性前面就会回到竖井；灵活性还包括服务能被组合进不同的方案|
|**进化改良**|初始阶段的追求完美|Evolutionary refinement over pursuit of initial perfection|不求一次设计到位，服务按实际使用逐步改进|

14 条指导原则按主题归成四组（要点转述）：

|主题|编号|要点|
|---|---|---|
|**组织与变革**|1～4|尊重组织内部的社交和权力结构；SOA 最终要求许多层面的变化；采纳范围可大可小，但要保持在可控、有意义的边界内；光靠产品和标准既得不到 SOA，也不会替你应用服务导向|
|**技术与标准**|5～7|SOA 可以用多种技术和标准实现；依据行业标准、事实标准和社区标准建立统一的企业标准和政策；追求外部的统一，同时允许内部的多样|
|**服务的识别与演进**|8～11|业务和技术人员合作识别服务；考虑当前和未来的使用范围，扩大服务的使用；验证服务满足业务要求和目标；按实际使用来演进服务及其组织|
|**服务的划分**|12～14|把系统里变化速度不同的部分分开；减少隐式依赖，公开所有外部依赖；在每一个抽象层次上，都围绕内聚、可管理的功能单元组织服务|

- **Erl 对两条原则的解读**：“外部统一、内部多样”对应联合端点层：各服务内部各自治理，对外以统一的方式发布端点；“分开变化速度不同的部分”就是关注点分离，落到服务设计上，是把不可知逻辑和非不可知逻辑分开（见 5.3）。

宣言的 14 条和 Erl 的八条容易混在一起。Erl 在回顾起草经过时专门说明，14 条是实现服务导向核心价值的“指导”原则，不是“设计”原则，也要和“行业最佳实践”区分开：

|对比项|八条设计原则|SOA 宣言|
|---|---|---|
|**出处**|Erl《SOA Principles of Service Design》，2007|17 人工作组，2009|
|**性质**|设计原则|价值取舍和指导原则|
|**约束对象**|单个服务及其契约|组织、项目范围、企业标准、服务的识别和演进|
|**怎么用**|设计评审时逐条检查服务|项目规划和决策时对照取舍|

## 4 SOA 的特性、类型与技术

**SOA 有业务驱动、供应商中立、企业中心、组合中心四个特性；按范围分服务、服务组合、服务目录、企业四种架构类型，逐层包含；技术上先以 Web 服务和 ESB 为载体，后来 REST 服务用统一契约取代了每个服务各自的接口描述。**

### 4.1 四个特性

**SOA 的四个特性是业务驱动、供应商中立、企业中心、组合中心，分别对应业务与技术对齐、供应商多样化选择、服务目录和可组合性这几个目标与原则。**

四个特性的名称出自 Erl 第 2 版 4.1 节。业务驱动、供应商中立的含义有 Erl 的原文可依；企业中心、组合中心的含义是按名称和相关原则推断的。

|特性|英文|含义|相关的目标或原则|
|---|---|---|---|
|**业务驱动**|Business-Driven|业务愿景决定技术怎么用，技术架构跟着业务走，而不是由技术决定业务方向|业务与技术对齐；宣言第 1 条价值|
|**供应商中立**|Vendor-Neutral|架构与主流厂商平台保持一致，但不依赖其中任何一家；契约作为标准化端点，把专有的实现细节挡在后面，老旧的基础设施可以换掉|增加供应商多样化选择；服务松耦合|
|**企业中心**|Enterprise-Centric|服务是企业资源，在单个项目的边界之外也可用；范围是整个企业或企业里有意义的一段（推断）|服务目录；服务可复用|
|**组合中心**|Composition-Centric|架构要支撑各种规模、各种复杂度的服务组合（推断）|服务可组合|

### 4.2 四种架构类型

**SOA 按范围分四种类型：单个服务的服务架构、一组服务的服务组合架构、一个服务目录的服务目录架构、整个企业的面向服务的企业架构；组合由服务构成，服务目录由互补的服务构成，企业由一个或多个服务目录构成，所以后一种类型包含前一种。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 496" width="900" height="496" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>四种 SOA 类型：范围逐层包含</title>
<desc>服务架构是单个服务内部的架构，由契约、核心逻辑、消息处理逻辑和服务代理组成；若干服务在组合控制器的调用下构成服务组合架构；服务组合和其他服务一起放在服务目录架构里；企业里的多个域服务目录构成面向服务的企业架构，外部消费者经目录端点访问。</desc>
<defs><marker id="at-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#374151"/></marker>
<marker id="at-arrow-s" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#374151"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="495" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="30" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">四种 SOA 类型：范围逐层包含</text>

<rect x="16" y="46" width="756" height="434" rx="10" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.5"/>
<text x="32" y="70" font-size="13.5" fill="#1f2937" font-weight="bold">面向服务的企业架构（Service-Oriented Enterprise Architecture）</text>
<text x="32" y="90" font-size="11.5" fill="#4b5563">企业内全部服务、组合与服务目录；可以分成多个域服务目录，外部消费者经目录端点访问</text>

<rect x="32" y="106" width="528" height="358" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.5"/>
<text x="48" y="128" font-size="13.5" fill="#1e3a8a" font-weight="bold">服务目录架构（域服务目录 A）</text>
<text x="48" y="147" font-size="11.5" fill="#1e3a8a">统一契约标准、逻辑集中、服务规范化</text>

<rect x="48" y="162" width="376" height="286" rx="8" fill="#fffbeb" stroke="#f59e0b" stroke-width="1.5"/>
<text x="64" y="184" font-size="13.5" fill="#78350f" font-weight="bold">服务组合架构</text>
<text x="64" y="203" font-size="11.5" fill="#78350f">为一个父业务流程组合起来的服务</text>

<rect x="64" y="234" width="132" height="50" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.5"/>
<text x="130" y="255" font-size="12.5" fill="#1f2937" text-anchor="middle">组合控制器</text>
<text x="130" y="273" font-size="11" fill="#6b7280" text-anchor="middle">（常由任务服务担任）</text>
<rect x="64" y="330" width="60" height="40" rx="6" fill="#ffffff" stroke="#f59e0b"/>
<text x="94" y="355" font-size="12" fill="#1f2937" text-anchor="middle">成员 B</text>
<rect x="136" y="330" width="60" height="40" rx="6" fill="#ffffff" stroke="#f59e0b"/>
<text x="166" y="355" font-size="12" fill="#1f2937" text-anchor="middle">成员 C</text>
<line x1="112" y1="284" x2="98" y2="326" stroke="#374151" stroke-width="1.4" marker-end="url(#at-arrow)"/>
<line x1="148" y1="284" x2="162" y2="326" stroke="#374151" stroke-width="1.4" marker-end="url(#at-arrow)"/>
<line x1="196" y1="259" x2="232" y2="259" stroke="#374151" stroke-width="1.4" marker-end="url(#at-arrow)"/>
<text x="130" y="398" font-size="11" fill="#78350f" text-anchor="middle">箭头：控制器调用</text>
<text x="130" y="415" font-size="11" fill="#78350f" text-anchor="middle">组合成员</text>

<rect x="236" y="222" width="176" height="212" rx="8" fill="#ecfdf5" stroke="#10b981" stroke-width="1.5"/>
<text x="250" y="244" font-size="13.5" fill="#064e3b" font-weight="bold">服务架构</text>
<text x="250" y="262" font-size="11" fill="#064e3b">成员 A 的内部</text>
<rect x="250" y="274" width="148" height="30" rx="5" fill="#ffffff" stroke="#10b981"/>
<text x="324" y="294" font-size="12" fill="#1f2937" text-anchor="middle">服务契约</text>
<rect x="250" y="312" width="148" height="30" rx="5" fill="#ffffff" stroke="#10b981"/>
<text x="324" y="332" font-size="12" fill="#1f2937" text-anchor="middle">核心服务逻辑</text>
<rect x="250" y="350" width="148" height="30" rx="5" fill="#ffffff" stroke="#10b981"/>
<text x="324" y="370" font-size="12" fill="#1f2937" text-anchor="middle">消息处理逻辑</text>
<rect x="250" y="388" width="148" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-dasharray="4 3"/>
<text x="324" y="408" font-size="12" fill="#1f2937" text-anchor="middle">服务代理（事件驱动）</text>

<rect x="440" y="234" width="108" height="40" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="494" y="259" font-size="12" fill="#1f2937" text-anchor="middle">服务 D</text>
<rect x="440" y="288" width="108" height="40" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="494" y="313" font-size="12" fill="#1f2937" text-anchor="middle">服务 E</text>
<text x="494" y="356" font-size="11" fill="#1e3a8a" text-anchor="middle">目录内其他服务</text>
<text x="494" y="373" font-size="11" fill="#1e3a8a" text-anchor="middle">可被别的组合复用</text>

<rect x="588" y="106" width="168" height="358" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.5"/>
<text x="604" y="128" font-size="13.5" fill="#1e3a8a" font-weight="bold">域服务目录 B</text>
<text x="604" y="147" font-size="11.5" fill="#1e3a8a">独立标准、独立治理</text>
<rect x="612" y="168" width="120" height="38" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="672" y="192" font-size="12" fill="#1f2937" text-anchor="middle">服务 F</text>
<rect x="612" y="218" width="120" height="38" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="672" y="242" font-size="12" fill="#1f2937" text-anchor="middle">服务 G</text>
<line x1="563" y1="300" x2="585" y2="300" stroke="#374151" stroke-width="1.4" marker-start="url(#at-arrow-s)" marker-end="url(#at-arrow)"/>
<text x="600" y="296" font-size="11" fill="#1e3a8a">跨域调用要做</text>
<text x="600" y="313" font-size="11" fill="#1e3a8a">数据模型转换</text>
<rect x="612" y="384" width="120" height="44" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="5 3"/>
<text x="672" y="411" font-size="12.5" fill="#1f2937" text-anchor="middle">目录端点</text>

<rect x="790" y="384" width="96" height="44" rx="6" fill="#f3f4f6" stroke="#9ca3af"/>
<text x="838" y="411" font-size="12.5" fill="#1f2937" text-anchor="middle">外部消费者</text>
<line x1="790" y1="406" x2="736" y2="406" stroke="#374151" stroke-width="1.4" marker-end="url(#at-arrow)"/>
</svg>


|类型|英文|范围|关键部件|例子|
|---|---|---|---|---|
|**服务架构**|Service Architecture|单个服务内部|服务契约、核心服务逻辑、消息处理逻辑；服务代理属于消息处理逻辑|用户服务的契约、业务逻辑和日志代理|
|**服务组合架构**|Service Composition Architecture|为一个父业务流程组合起来的一组服务|组合控制器、组合成员；长流程用编排|开通流程的任务服务调用用户服务、计费服务、通知服务|
|**服务目录架构**|Service Inventory Architecture|一个服务目录|统一契约标准和规范模式、逻辑集中、服务规范化|用户域服务目录的标准和基础设施|
|**面向服务的企业架构**|Service-Oriented Enterprise Architecture|整个企业|企业目录或多个域目录、目录端点、联合端点层|企业有用户域、计费域两个服务目录，对合作方开放一个端点|

**服务架构里的服务代理（service agent）**：

- **是什么**：不经契约显式调用、自动响应预定义条件的事件驱动程序；Web 服务里它属于消息处理逻辑。
- **解决什么**：把事件驱动的逻辑从服务里分出去，单独管理，例如每次收到消息都记审计日志、校验安全令牌。
- **代价**：组合逻辑分散到更多地方，排查更难；代理常依赖厂商的运行时，可能把服务目录架构绑到专有技术上。

**服务组合架构里的角色**：

- **组合控制器（composition controller）**：负责组合其他服务的服务，通常由任务服务担任，编排型任务服务（orchestrated task service）更是专门做这件事。
- **组合成员（composition member）**：被组合调用的服务。一项能力要用到服务边界外的逻辑时，就去组合其他服务的能力（Capability Composition）；同一项不可知能力被反复用于多个组合，叫能力再组合（Capability Recomposition），前提是持续的标准化和治理。
- **编排（Orchestration）**：父业务流程的逻辑集中到编排平台执行，支持长时间运行的组合；它由流程抽象、状态库（State Repository）、流程集中、补偿式服务事务（Compensating Service Transaction）等模式组成。

**服务目录架构的关键做法**：

|做法|英文|要求|代价|
|---|---|---|---|
|**规范模式**|Canonical Schema|服务目录内统一常用的数据模型，避免服务之间做数据模型转换|治理工作量大，推行时有文化阻力|
|**逻辑集中**|Logic Centralization|可复用的功能只能经由官方的不可知服务访问，避免冗余实现|—|
|**服务规范化**|Service Normalization|服务目录内服务的边界对齐、互不重叠|—|
|**企业目录**|Enterprise Inventory|全企业一个标准化的服务目录|需要大量的前期分析|
|**域目录**|Domain Inventory|做不到全企业统一时，按域建多个独立标准化、独立治理的服务目录|域之间调用要做数据模型和协议的转换|

**面向服务的企业架构的入口**：

- **目录端点（Inventory Endpoint）**：服务目录不直接对外暴露，而是把外部需要的能力抽到一个端点服务里，作为面向特定外部消费者的官方入口；可以在这里加上适配外部的策略，代价是多出冗余的逻辑和契约。
- **联合端点层（Federated Endpoint Layer）**：官方端点、服务规范化、规范协议、规范模式等联合应用，对外呈现一致的服务端点；联合是服务目录对外视角的理想状态，也就是宣言说的“外部统一、内部多样”。

### 4.3 Web 服务技术栈

**Web 服务是 SOA 最早的技术载体：SOAP 传消息，WSDL 描述接口，XML Schema 定义数据，UDDI 做注册和发现，WS-* 扩展补上安全、可靠消息和事务；这套标准在 2007 年前后定型，之后基本停止演进。**

W3C 的定义是：Web 服务是支持网络上机器之间可互操作交互的软件系统，接口用机器可处理的格式（WSDL）描述，其他系统按描述用 SOAP 消息与它交互，消息通常经 HTTP 传输、用 XML 序列化。Erl 把这套技术分成两代：第一代是 WSDL、XML Schema、SOAP、UDDI 和 WS-I Basic Profile，第二代是 WS-* 扩展。

|标准|管什么|要点|版本与现状|
|---|---|---|---|
|**SOAP**|消息格式和处理|在去中心化的分布式环境中交换结构化信息的轻量协议；消息是一个 Envelope，里面是可选的 Header 和必需的 Body；本身不规定可靠性、安全、路由和消息交换模式，这些交给扩展和协议绑定|1.2 版 2003 年成为 W3C 推荐标准，2007 年出第 2 版；从 1.2 起 SOAP 不再是缩写，早期写作 Simple Object Access Protocol|
|**WSDL**|服务接口描述|2.0 版分抽象部分（类型和消息、带消息交换模式的操作、接口）和具体部分（绑定、端点、服务）；1.1 版有 Types、Message、Operation、Port Type、Binding、Port、Service 七个元素|2.0 版 2007 年成为 W3C 推荐标准；1.1 版只是 2001 年的 W3C Note，却流传最广|
|**XML Schema**|数据类型|定义消息里的数据结构，契约里各服务共享的 schema 是标准化契约的落脚点|—|
|**UDDI**|服务注册与发现|服务的注册库规范，提供发布和查询服务的接口|3.0.2 版 2005 年成为 OASIS 标准；技术委员会状态为“已完成”，2007—2008 年间结束工作（转述）；微软、IBM、SAP 运营的公共注册中心 2006 年 1 月关闭|
|**WS-***|服务质量扩展|WS-Security（安全）、WS-ReliableMessaging（可靠消息）、WS-Coordination／AtomicTransaction／BusinessActivity（协调与事务）、WS-Policy（策略）、WS-Addressing（寻址）|—|
|**WS-I Basic Profile**|互操作约定|对上述标准的用法做约束，让不同厂商的实现能互通|—|

### 4.4 ESB

**企业服务总线（Enterprise Service Bus，ESB）是服务之间的一层中间处理，负责路由、转换、协议桥接、可靠消息等通用的中介工作；它没有全球统一的标准，在 Erl 的体系里是七个模式共存形成的环境；代价是更慢、成为单点、配置复杂，而且它本身并不推动标准化。**

Erl 等人把 ESB 定义为一个促进服务之间复杂互联的环境：它在服务之间建立一层中间处理，帮助解决可靠性、可伸缩性和通信差异方面的常见问题。按 Erl 的模式体系，ESB 不是一个产品，而是下面七个模式“共存应用”的结果。最后一行是这七个模式之外 ESB 常见的职责。

|模式|英文|做什么|例子|
|---|---|---|---|
|**中间路由**|Intermediate Routing|运行时动态决定消息的去向|按用户所属区域把请求路由到不同实例|
|**异步排队**|Asynchronous Queuing|用中间缓冲区让发送方和接收方在时间上解耦；代价是可能没有送达确认，也做不了原子事务|下游维护期间，消息先在队列里排着|
|**可靠消息**|Reliable Messaging|保证消息送达，Web 服务里常用 WS-ReliableMessaging 加持久化存储实现|网络抖动后自动重发未确认的消息|
|**事件驱动消息**|Event-Driven Messaging|发布订阅：消费者订阅事件，提供方发生事件时通知它们|用户注销后通知所有订阅方|
|**策略集中**|Policy Centralization|多个服务共用的策略集中定义和管理|统一的安全策略只定义一处|
|**规则集中**|Rules Centralization|业务规则集中存放和维护|计费折扣规则统一管理|
|**服务中介**|Service Broker|数据模型转换、数据格式转换、协议桥接三者的组合|把旧系统的定长报文转成服务目录的 XML 格式|
|**其他常见职责**|—|监控和控制消息路由、解决通信组件之间的争用、控制服务的部署和版本、调度冗余的服务实例、提供事件处理、安全、异常处理等通用服务|新旧两个版本的服务并存时按版本路由|

- **ESB 不等于标准化**：ESB 本身并不强制、也不倡导标准化。Erl 把 ESB 加上契约解耦、契约集中、规范模式三个模式称为规范模式总线（Canonical Schema Bus），标准化要靠这几个模式另外加上。
- **术语来历说法不一**：一种说法归于 Gartner 分析师 Roy Schulte 2002 年的报告和 David Chappell 的《Enterprise Service Bus》一书；另一种说法是 Schulte 认为 Candle 公司 1998 年的 Roma 产品是 ESB 最直接的祖先，而这个词由 Sonic Software 创造。
- **缺点**：消息多经一跳，比直接调用慢；集中部署成为单点故障；配置和维护复杂。后来微服务提倡“智能端点、哑管道”，把逻辑从总线移回服务本身，见[《微服务拆分与通信》](4%20微服务拆分与通信)。

### 4.5 REST 与统一契约

**REST 是 Fielding 2000 年在博士论文里从“空风格”出发、逐条加约束推导出来的架构风格，共 6 条约束，其中按需代码可选；统一接口是 REST 区别于其他风格的核心，有 4 条子约束，Erl 体系把它叫作统一契约。**

|约束|英文|要求|换来什么|代价|
|---|---|---|---|---|
|**客户端－服务器**|Client-Server|用户界面和数据存储分开|界面可以跨平台，服务端更简单、更易伸缩，两边各自演进|—|
|**无状态**|Stateless|每个请求都要带齐理解它所需的全部信息，不能依赖服务端保存的上下文|可见性、可靠性、可伸缩性|请求里重复的数据增加网络开销|
|**缓存**|Cache|响应要显式或隐式地标明能否缓存|减少交互，提高效率和可伸缩性|缓存里的数据可能过时|
|**统一接口**|Uniform Interface|组件之间用统一的接口交互（4 条子约束见下表）|架构简化，交互可见，实现和服务解耦，可以独立演进|信息按标准形式传输，而不是按应用的需要定制，效率下降|
|**分层系统**|Layered System|每个组件只能“看到”与它直接交互的那一层|可以插入代理、网关、共享缓存，封装遗留系统|增加处理开销和延迟|
|**按需代码（可选）**|Code-On-Demand|客户端可以下载并执行服务端提供的脚本或小程序|客户端更简单、可扩展|降低可见性，所以只是可选约束|

|统一接口的子约束|英文|含义|HTTP 里的例子|
|---|---|---|---|
|**资源标识**|identification of resources|每个资源有标识|`/users/42`|
|**通过表示操作资源**|manipulation of resources through representations|客户端拿到和发出的都是资源的表示，而不是资源本身|`PUT /users/42` 发送一份完整的 JSON 表示|
|**自描述消息**|self-descriptive messages|消息自带处理它所需的元数据|`Content-Type`、`Cache-Control` 头，方法本身的语义|
|**超媒体作为应用状态引擎**|hypermedia as the engine of application state，HATEOAS|客户端根据响应里的链接决定下一步能做什么|用户资源的响应里带着“停用”操作的链接|

- **资源**：在 Fielding 的定义里，任何能命名的信息都可以是资源，资源是到一组实体（值）的概念映射。
- **统一契约**：在 Erl 的体系里，REST 服务目录内所有服务共用一个统一契约（Uniform Contract），它由实体链接（Entity Linking）、轻量端点（Lightweight Endpoint）、可复用契约（Reusable Contract）三个模式组成。服务不再各自定义方法，而是把能力映射到资源和统一的方法上，所以 REST 服务建模要多出识别资源、把能力关联到资源和方法这两步（见 5.5）。第 2 版第 9 章还讲了 Fetch、Store、Delta、Async、Trans、PubSub 等 REST 复杂方法。
- **REST 风格的接口设计**：成熟度模型、和 RPC 的取舍，见[《微服务拆分与通信》](4%20微服务拆分与通信)。

## 5 服务模型与分析建模

**服务按逻辑的性质分任务、实体、公共、微服务四种模型，同一模型的服务归成一层，服务目录至少要有两层；面向服务分析逐个业务流程进行，核心是服务建模：先分解流程、按是否不可知把逻辑分进各层，再反复应用面向服务原则修订候选服务。**

### 5.1 四种服务模型

**服务模型按逻辑本身的性质给服务分类：任务服务封装单个流程的逻辑，实体服务封装业务实体相关的通用逻辑，公共服务封装与业务无关的通用功能，微服务封装有特殊处理和部署要求的单一用途逻辑；前两种不可知，后两种非不可知。**

一个服务只应包含同一种服务模型的逻辑，同一模型的服务归在一个服务层里，便于治理。Erl 2007 年的书只有任务、实体、公共三种模型，微服务模型是 2016 年第 2 版加进来的。

|模型|英文与别名|不可知？|封装什么|例子|
|---|---|---|---|---|
|**任务服务**|task service；又叫 task-centric business service、business process service|非不可知|某一个父业务流程专属的流程逻辑；通常担任组合控制器。编排型任务服务（orchestrated task service，又叫 process service、orchestration service）把流程逻辑放到编排平台上执行|“新用户开通”服务，依次调用用户服务、计费服务、通知服务|
|**实体服务**|entity service；又叫 entity-centric business service、business entity service|不可知|以业务实体为中心的业务逻辑，能力多类似增删改查|用户服务、账户服务|
|**公共服务**|utility service；又叫 application service、infrastructure service、technology service|不可知|与业务无关的通用功能|通知服务、日志服务、异常处理服务|
|**微服务**|microservice|非不可知|有特殊处理要求和部署要求的单一用途逻辑，单独抽到微服务层；常配合独立部署包、容器部署|开通流程里需要单独扩缩容的“批量导入”|

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 480" width="900" height="480" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>四种服务模型与服务层</title>
<desc>服务目录按逻辑性质分成任务服务层、微服务层、实体服务层、公共服务层；前两层是非不可知逻辑，后两层是不可知逻辑。任务服务“用户开通”作为组合控制器，调用批量导入微服务、用户服务、账户服务和通知服务这些组合成员。</desc>
<defs><marker id="sl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#78350f"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="479" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">四种服务模型与服务层</text>

<rect x="24" y="52" width="700" height="78" rx="8" fill="#fef3c7" stroke="#f59e0b"/>
<text x="40" y="84" font-size="13.5" fill="#78350f" font-weight="bold">任务服务层</text>
<text x="40" y="104" font-size="11" fill="#78350f">流程专属逻辑，常任组合控制器</text>
<rect x="430" y="70" width="180" height="44" rx="6" fill="#ffffff" stroke="#f59e0b" stroke-width="1.5"/>
<text x="520" y="97" font-size="13" fill="#1f2937" text-anchor="middle">用户开通（任务服务）</text>
<text x="622" y="97" font-size="11.5" fill="#78350f" font-weight="bold">组合控制器</text>

<rect x="24" y="144" width="700" height="78" rx="8" fill="#fef3c7" stroke="#f59e0b"/>
<text x="40" y="176" font-size="13.5" fill="#78350f" font-weight="bold">微服务层</text>
<text x="40" y="196" font-size="11" fill="#78350f">单一用途、独立部署的逻辑</text>
<rect x="250" y="162" width="150" height="44" rx="6" fill="#ffffff" stroke="#f59e0b"/>
<text x="325" y="189" font-size="13" fill="#1f2937" text-anchor="middle">批量导入</text>

<rect x="24" y="236" width="700" height="78" rx="8" fill="#dbeafe" stroke="#3b82f6"/>
<text x="40" y="268" font-size="13.5" fill="#1e3a8a" font-weight="bold">实体服务层</text>
<text x="40" y="288" font-size="11" fill="#1e3a8a">以业务实体为中心的业务逻辑</text>
<rect x="440" y="254" width="120" height="44" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="500" y="281" font-size="13" fill="#1f2937" text-anchor="middle">用户服务</text>
<rect x="580" y="254" width="120" height="44" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="640" y="281" font-size="13" fill="#1f2937" text-anchor="middle">账户服务</text>

<rect x="24" y="328" width="700" height="78" rx="8" fill="#dbeafe" stroke="#3b82f6"/>
<text x="40" y="360" font-size="13.5" fill="#1e3a8a" font-weight="bold">公共服务层</text>
<text x="40" y="380" font-size="11" fill="#1e3a8a">与业务无关的通用功能</text>
<rect x="270" y="346" width="120" height="44" rx="6" fill="#ffffff" stroke="#3b82f6"/>
<text x="330" y="373" font-size="13" fill="#1f2937" text-anchor="middle">通知服务</text>
<rect x="560" y="346" width="120" height="44" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-dasharray="4 3"/>
<text x="620" y="373" font-size="13" fill="#6b7280" text-anchor="middle">日志服务</text>

<line x1="470" y1="114" x2="329" y2="159" stroke="#78350f" stroke-width="1.5" marker-end="url(#sl-arrow)"/>
<line x1="520" y1="114" x2="502" y2="251" stroke="#78350f" stroke-width="1.5" marker-end="url(#sl-arrow)"/>
<line x1="565" y1="114" x2="636" y2="251" stroke="#78350f" stroke-width="1.5" marker-end="url(#sl-arrow)"/>
<line x1="490" y1="114" x2="334" y2="343" stroke="#78350f" stroke-width="1.5" marker-end="url(#sl-arrow)"/>

<path d="M742,56 L750,56 L750,218 L742,218" fill="none" stroke="#f59e0b" stroke-width="1.5"/>
<text x="762" y="122" font-size="13.5" fill="#78350f" font-weight="bold">非不可知</text>
<text x="762" y="141" font-size="11" fill="#78350f">non-agnostic</text>
<text x="762" y="160" font-size="11" fill="#78350f">只属于一个父流程</text>
<path d="M742,240 L750,240 L750,402 L742,402" fill="none" stroke="#3b82f6" stroke-width="1.5"/>
<text x="762" y="306" font-size="13.5" fill="#1e3a8a" font-weight="bold">不可知</text>
<text x="762" y="325" font-size="11" fill="#1e3a8a">agnostic</text>
<text x="762" y="344" font-size="11" fill="#1e3a8a">可被多个流程复用</text>

<line x1="40" y1="436" x2="78" y2="436" stroke="#78350f" stroke-width="1.5" marker-end="url(#sl-arrow)"/>
<text x="88" y="440" font-size="12" fill="#1f2937">组合控制器调用组合成员；虚线框是这次没用到、但同样可复用的服务</text>
<text x="40" y="462" font-size="12" fill="#6b7280">服务目录至少要有两层；只有任务层，或只有任务层加微服务层，等于一组各自为政的竖井应用</text>
</svg>


- **utility 的译名**：中译本《SOA架构》把 utility service 译作“公共服务”，却把 Utility Abstraction 译作“功能抽象”；两处是同一个英文词，对应的模式应叫公共抽象。
- **Erl 体系里的微服务**：Arcitura 明确区分两种“微服务”：一种是符合微服务模型、应用了服务导向、属于 SOA 环境的服务，另一种是不属于任何 SOA 环境的服务，后者就是业界通常说的微服务。微服务架构本身见[《微服务架构基础》](3%20微服务架构基础)，SOA 和微服务的对比见[《服务架构的演进》](1%20服务架构的演进)。

### 5.2 服务层怎么组合

**四层都有的服务目录最常见，但不要求同时用全；经验规则是至少两层，只有非不可知服务的组合（只有任务层，或任务层加微服务层）等于一组各自独立的竖井应用。**

|组合|什么时候可行|评价|
|---|---|---|
|**任务、微服务、实体、公共四层**|常见的完整形态|常见|
|**任务 + 公共**|还没有成熟的业务实体文档，暂时建不出实体服务|可行|
|**任务 + 实体**|基础设施撑不起大规模的服务组合|可行|
|**公共 + 实体**|非不可知的流程逻辑只能留在传统应用里|不推荐|
|**只有任务层，或任务 + 微服务**|全是非不可知服务，没有可复用的部分|不推荐，相当于一组竖井应用|

### 5.3 分解业务问题

**分解业务问题分三步：先把大问题拆成小问题、把对应的逻辑封装成服务；再按是否不可知把逻辑分进不同的上下文；最后按逻辑性质把它们抽象成实体、公共、任务、微服务各层。**

|阶段|模式|英文|做什么|例子|
|---|---|---|---|---|
|拆分|**功能分解**|Functional Decomposition|把大的业务问题分解成一组较小的相关问题，解决方案逻辑随之分成较小的单元|“开通新用户”拆成建用户、开计费账户、发欢迎通知|
|拆分|**服务封装**|Service Encapsulation|把解决方案逻辑封装成服务，让它能在最初的交付边界之外发挥作用|“发通知”不再写死在开通程序里|
|分上下文|**不可知上下文**|Agnostic Context|多用途的逻辑分到不可知的功能上下文里|“发通知”放进通知服务|
|分上下文|**不可知能力**|Agnostic Capability|在不可知服务里定义多用途的能力|通知服务的“按模板发送”|
|分上下文|**非不可知上下文**|Non-Agnostic Context|单一用途的逻辑分到非不可知的上下文里|开通的步骤顺序|
|抽象成层|**实体抽象**|Entity Abstraction|不可知的业务逻辑分离成实体服务层|用户服务|
|抽象成层|**公共抽象**|Utility Abstraction|不可知的非业务逻辑分离成公共服务层|通知服务、日志服务|
|抽象成层|**流程抽象**|Process Abstraction|非不可知的流程逻辑分离成任务服务层|开通任务服务|
|抽象成层|**微任务抽象**|Micro Task Abstraction|有特殊处理和部署要求的非不可知逻辑单元，用微服务模型分离成微服务层|批量导入微服务|

实体抽象、公共抽象、流程抽象三者合用，就是复合模式“三层服务目录”（Three-Layer Inventory）。

### 5.4 面向服务分析

**面向服务分析由业务分析师和技术架构师一起，按业务流程逐个进行，每个流程一轮：定义业务自动化需求、识别现有的自动化系统、对候选服务建模；多轮之后，候选服务汇成服务目录蓝图。**

|步|英文|做什么|例子|
|---|---|---|---|
|**1 定义业务自动化需求**|Define Business Automation Requirements|收集要自动化的业务流程和需求，确定本轮分析的范围|本轮只分析“新用户开通”流程|
|**2 识别现有的自动化系统**|Identify Existing Automation Systems|找出已经实现了相关逻辑的系统|旧的账户系统已经能开户|
|**3 对候选服务建模**|Model Candidate Services|服务建模子过程（见 5.5），产出候选服务和候选能力|得出候选用户服务、候选通知服务|

- **候选服务和服务**：分析阶段的产出是概念上的候选服务；进入面向服务设计后有了物理契约，才是服务（见 6.2）。
- **建模时侧重的原则**：服务可复用、服务自治、服务可发现三条。
- Arcitura 上 2007 年版本的前两步写作 Define Analysis Scope、Identify Affected Systems，意思相同。

### 5.5 建模步骤

**Web 服务建模 12 步，REST 服务建模 14 步；两者的骨架相同：分解流程、定义候选实体服务、识别流程逻辑、定义候选公共服务和候选微服务、两次应用面向服务、修订组合和能力分组；REST 多出识别资源和把能力关联到资源与方法这两步。**

下表用“新用户开通”流程走一遍 Web 服务的 12 步。

|步|名称|英文|例子|
|---|---|---|---|
|1|分解业务流程（成细粒度操作）|Decompose the Business Process (into Granular Actions)|拆成校验资料、人工审核特殊账号、创建用户、开通计费账户、发送欢迎通知|
|2|过滤不适合的操作|Filter Out Unsuitable Actions|人工审核不能自动化，剔除|
|3|定义候选实体服务|Define Entity Service Candidates|候选用户服务、候选账户服务|
|4|识别特定于流程的逻辑|Identify Process-Specific Logic|开通的步骤顺序和规则，归入候选任务服务|
|5|应用面向服务|Apply Service-Orientation|按原则调整候选能力，例如把“创建用户”做成不绑定开通流程的通用能力|
|6|识别候选服务组合|Identify Service Composition Candidates|开通任务服务调用用户服务、账户服务|
|7|分析处理需求|Analyze Processing Requirements|发现每一步都要发通知、记日志，批量开通的吞吐要求高|
|8|定义候选公共服务|Define Utility Service Candidates|候选通知服务、候选日志服务|
|9|定义候选微服务|Define Microservice Candidates|候选批量导入微服务|
|10|应用面向服务（针对第 8、9 步）|Apply Service-Orientation|检查通知服务是否足够通用、批量导入是否足够独立|
|11|修订候选服务组合|Revise Service Composition Candidates|开通组合加入通知服务和批量导入|
|12|修订候选能力分组|Revise Capability Candidate Grouping|把“发欢迎通知”从开通服务移到通知服务|

REST 服务的 14 步在第 4 步之后插入两步，其余顺延：

|REST 的步|名称|和 Web 服务的关系|例子|
|---|---|---|---|
|1～4|同 Web 服务|相同|—|
|5|识别资源|新增|`/users`、`/accounts`、`/notifications`|
|6|将服务能力与资源和方法相关联|新增|“创建用户”对应 `POST /users`|
|7～9|应用面向服务、识别候选服务组合、分析处理需求|即 Web 的第 5～7 步|—|
|10、11|定义候选公共服务、定义候选微服务，并关联资源和方法|即 Web 的第 8、9 步，多了关联资源和方法|通知服务对应 `POST /notifications`|
|12|应用面向服务|即 Web 的第 10 步；按步骤顺序推断，针对的是第 10、11 步|—|
|13、14|修订候选服务组合；修订资源定义和候选能力分组|即 Web 的第 11、12 步，多了修订资源定义|合并重复的资源|

- **版本差异**：Arcitura 上的建模图出自 2007 年的书，没有“定义候选微服务”这一步，第 3 步写作识别不可知的候选服务；以第 2 版为准。
- **REST 建模的附加考虑**：统一契约要在服务目录层面建模，REST 的约束会影响统一契约怎么建，REST 服务能力的粒度要单独考虑，还要分清实体和资源（见 5.6）。

### 5.6 实体与资源

**实体是业务概念，对应实体服务；资源是任何能命名的信息，可以是业务的，也可以不是；两者不能一一等同，建模时先在第 3 步定实体，再在第 5 步识别资源。**

|对比项|实体（entity）|资源（resource）|
|---|---|---|
|**出自**|Erl 的服务模型：实体抽象、实体服务|Fielding 的 REST：任何能命名的信息|
|**是否业务的**|以业务为中心|可以以业务为中心，也可以不是|
|**在建模中**|第 3 步定义候选实体服务|第 5 步识别资源，第 6 步把能力关联到资源和方法|
|**例子**|用户、账户|`/users/42`、`/users/42/avatar`、`/reports/monthly`|

- **术语撞车**：Fielding 说资源是到“一组实体”的概念映射，这里的“实体”指资源在不同时刻对应的值，和 Erl 的业务实体不是一回事。
- **对应关系**：一个业务实体通常对应一个或多个资源，但资源还包括报表、头像、任务状态这类不属于任何业务实体的信息；按 Fielding 的定义推断，不能把“一个实体服务就是一个资源”当成规则。

## 6 项目生命周期与治理

**SOA 的交付策略有自上而下和自下而上两种：前者先做服务目录分析、前期投入大，后者先满足眼前需求、后期治理负担重；SOA 项目从采用计划到版本退役分 11 个阶段；治理是决定“谁来决定、怎么决定”的元决策体系，由准则、流程、人、度量四类要素构成。**

### 6.1 交付策略

**自上而下先做服务目录蓝图、再做物理设计，服务规范、标准、对齐，但前期投入大；自下而上只看眼前需求，省掉前期成本，但服务寿命短、版本多、治理负担重。**

|策略|做法|好处|代价|
|---|---|---|---|
|**自上而下（top-down）**|物理设计之前先完成服务目录分析，做出服务目录蓝图|服务规范化、标准化，和业务对齐；后续复用多|前期分析投入大，第一个服务交付晚|
|**自下而上（bottom-up）**|按眼前的项目需求直接建服务，是战术性的做法|省掉前期成本，立刻满足需求|服务寿命短，维护和版本化频繁，治理负担更重；容易又回到竖井|

此外还有一种折中的“中间相遇”（meet-in-the-middle）策略，对应敏捷交付。

### 6.2 生命周期各阶段

**SOA 项目分 11 个阶段：前两个阶段是企业层面的规划和服务目录分析，接着对每个业务流程做分析和设计，然后是开发、测试、部署这些常规阶段，最后是服务上线后的使用、发现和版本退役。**

|阶段|英文|做什么|
|---|---|---|
|**1 SOA 采用计划**|SOA Adoption Planning|定范围、里程碑、时间表、资金、治理、方法、风险（8 项见 6.3）|
|**2 服务目录分析**|Service Inventory Analysis|循环四步，产出服务目录蓝图（见 6.3）|
|**3 面向服务分析（服务建模）**|Service-Oriented Analysis (Service Modeling)|每个业务流程一轮，产出候选服务（见 5.4、5.5）|
|**4 面向服务设计（服务契约）**|Service-Oriented Design (Service Contract)|契约优先：先按标准设计契约，再开发，而不是从已有组件生成契约；建议按实体、公共、任务的顺序设计；Web 服务先定 XSD 类型再定抽象 WSDL，REST 服务使用共享的统一契约|
|**5 服务逻辑设计**|Service Logic Design|设计契约背后的服务逻辑|
|**6 服务开发**|Service Development|按契约实现服务|
|**7 服务测试**|Service Testing|测试服务|
|**8 服务部署和维护**|Service Deployment and Maintenance|部署分布式组件、契约文件、中间件（ESB、编排平台）、服务代理等|
|**9 服务使用和监控**|Service Usage and Monitoring|上线后跟踪服务被谁用、用得怎样|
|**10 服务发现**|Service Discovery|让后来的项目找到并复用已有服务；每个服务的档案（service profile）汇成服务目录册（service catalog）|
|**11 服务版本控制和退役**|Service Versioning and Retirement|契约变更按版本策略处理，第 2 版讲了严格（Strict）、灵活（Flexible）、宽松（Loose）三种；不再使用的服务下线|

- **契约优先的三步**：先定制设计服务契约，再把契约导入开发环境，最后构建支持这份契约的底层逻辑。
- **组织角色**：Arcitura 列了 16 个角色，如服务分析师、服务架构师、服务开发者、服务托管人（Service Custodian）、模式托管人、服务注册库托管人、企业架构师、SOA 治理专家、SOA 安全专家等。

### 6.3 采用计划与服务目录分析

**采用计划要先定 8 项事项，它们的前提条件通常来自四个支柱；服务目录分析是一个四步的循环，每转一圈，服务目录蓝图就更完整一些。**

采用计划要评估的 8 项：

|事项|英文|例子|
|---|---|---|
|**服务目录的范围和最终目标状态**|scope of planned service inventory and the ultimate target state|先做用户域，最终覆盖用户、计费两个域|
|**代表中间目标状态的里程碑**|milestones representing intermediate target states|第一阶段完成实体服务层|
|**时间表**|timeline|每个里程碑的时间|
|**可用资金和合适的资金模型**|available funding and suitable funding model|服务目录平台由中心出资，各服务由项目出资|
|**治理体系**|governance system|谁批准契约变更|
|**管理体系**|management system|服务的运维和运营归谁|
|**方法论**|methodology|采用自上而下还是中间相遇|
|**风险评估**|risk assessment|四个支柱哪一个最弱|

服务目录分析的循环：

|步|英文|做什么|
|---|---|---|
|**1 定义企业业务模型**|Define Enterprise Business Models|整理业务实体、业务流程等业务模型|
|**2 定义技术架构**|Define Technology Architecture|确定服务目录用的技术架构和标准|
|**3 定义服务目录蓝图**|Define Service Inventory Blueprint|规划目录里有哪些服务、各在哪一层|
|**4 执行面向服务分析**|Perform Service-Oriented Analysis|对具体业务流程建模（见 5.4），结果回填到蓝图，进入下一圈|

服务目录的范围应当跨竖井，资金模型可以是按项目出资、中心出资、按使用量计费，或者几种混合。

### 6.4 治理

**SOA 治理是一个元决策体系：它不做具体决定，而是规定谁来做决定、怎样做决定；构成要素是准则、流程、人、度量四类。**

|要素|英文|包括|例子|
|---|---|---|---|
|**准则**|Precepts|目标、政策、标准、指南|契约必须引用统一的用户 schema|
|**流程**|Processes|落实准则的步骤|契约变更先评审、再发布新版本|
|**人**|People|承担治理职责的角色|服务托管人、SOA 治理专家|
|**度量**|Metrics|检查准则是否被遵守、效果如何的指标|服务目录的复用率、违反标准的契约数|

- **治理不是方法论，也不是管理**：方法论讲怎么做分析和设计，管理讲日常的运营和资源，治理讲这两者里的决定由谁、按什么规则做。
- **治理机构**：Erl 体系里由 SOA 治理项目办公室（SOA Governance Program Office，SGPO）负责，管辖方式有四种：集中的企业级、集中的域级、联合的域级、独立的域级。
- 微服务时代的去中心化治理见[《微服务治理与运维》](6%20微服务治理与运维)；SOA 后来为什么式微，见[《服务架构的演进》](1%20服务架构的演进)。

## 参考资料

1. Arcitura Education（Thomas Erl），[Arcitura Patterns](https://patterns.arcitura.com/)：What is SOA 栏目（Fundamental Design Terminology and Concepts、Service-Oriented Architecture (SOA)、Services and Service-Orientation、Service Compositions、Service Inventory、Service-Oriented Analysis、Service-Oriented Design、Service Models and Service Layers、About Web Services、Goals and Benefits of Service-Oriented Computing 及七个目标各页）、Service-Orientation 栏目（八条原则各页、Challenges Introduced by Service-Orientation、Additional Considerations）、SOA Manifesto (Annotated)、Four Pillars of Service-Orientation、Balanced Scope、Project and Lifecycle Stages 栏目各页、Organizational Roles、Service Layers、Entity Services、Task Services、Utility Services、Top Down vs. Bottom Up、SOA Governance 栏目；设计模式 Functional Decomposition、Service Encapsulation、Agnostic Context、Non-Agnostic Context、Agnostic Capability、Entity Abstraction、Utility Abstraction、Process Abstraction、Micro Task Abstraction、Three-Layer Inventory、Capability Composition、Capability Recomposition、Logic Centralization、Service Normalization、Enterprise Inventory、Domain Inventory、Inventory Endpoint、Federated Endpoint Layer、Canonical Schema、Service Agent、Uniform Contract、Orchestration、Enterprise Service Bus、Service Broker、Canonical Schema Bus、Intermediate Routing、Asynchronous Queuing、Reliable Messaging、Event-Driven Messaging、Policy Centralization、Rules Centralization；Microservice Patterns 目录、Microservice Deployment
2. SOA Manifesto 工作组，[SOA Manifesto](https://www.soa-manifesto.org/)：《SOA Manifesto》、单超（Tony Shan）编译《SOA 宣言》（官方简体中文版）、Thomas Erl《About the SOA Manifesto》
3. C. Matthew MacKenzie、Ken Laskey、Francis McCabe、Peter F. Brown、Rebekah Metz（编），[《Reference Model for Service Oriented Architecture 1.0》](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)，OASIS，2006
4. The Open Group SOA Working Group，[《SOA Source Book: What Is SOA?》](http://web.archive.org/web/20251228191126/http://www.opengroup.org/soa/source-book/soa/p1.htm)（现网已撤下，链接为 Wayback 快照）
5. [W3C 技术报告](https://www.w3.org/TR/)：Web Services Architecture、SOAP Version 1.2 (Second Edition)、Web Services Description Language (WSDL) Version 2.0、Web Services Description Language (WSDL) 1.1
6. OASIS UDDI Specification TC，[《UDDI Version 3.0.2》](http://uddi.org/pubs/uddi_v3.htm)
7. SAP News Desk，[《Microsoft, IBM, SAP To Discontinue UDDI Web Services Registry Effort》](https://web.archive.org/web/20140221021114/http://soa.sys-con.com/node/164624)（Wayback 快照）
8. Don Box，[《A Guide to Developing and Running Connected Systems with Indigo》](https://learn.microsoft.com/en-us/archive/msdn-magazine/2004/january/a-guide-to-developing-and-running-connected-systems-with-indigo)
9. Roy Thomas Fielding，[《Architectural Styles and the Design of Network-based Software Architectures》第 5 章《Representational State Transfer (REST)》](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
10. [Wikipedia](https://en.wikipedia.org/)：Enterprise service bus、Web Services Discovery
11. Joe McKendrick，[《The great ESB squabble of 2005》](https://www.zdnet.com/article/the-great-esb-squabble-of-2005/)
12. Thomas Erl，[《Service-Oriented Architecture: Analysis and Design for Services and Microservices》第 2 版](https://www.informit.com/store/service-oriented-architecture-analysis-and-design-for-9780133858587)（Pearson，2016；中译《SOA架构》，机械工业出版社，2017）：样章第 3 章《Understanding Service-Orientation》
13. Thomas Erl，[《SOA Principles of Service Design》](https://www.informit.com/store/soa-principles-of-service-design-9780132344821)（Prentice Hall，2007；中译《SOA服务设计原则》）
14. Thomas Erl，[《Service-Oriented Architecture: Concepts, Technology, and Design》](https://www.informit.com/store/service-oriented-architecture-concepts-technology-and-9780131858589)（Prentice Hall，2005；中译《SOA概念、技术与设计》）
15. Thomas Erl 等，《SOA Design Patterns》（Prentice Hall，2009）
