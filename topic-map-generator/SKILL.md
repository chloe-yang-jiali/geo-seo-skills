---
name: topic-map-generator
description: |
  PMF-led SEO/GEO Topical Map generator. Consumes pre-built Brand Knowledge Base and Competitor Research documents as upstream inputs (rather than generating them inside this skill). Supports two distinct execution modes: (1) Full-Site Planning Mode (全站规划模式) for 0-to-1 site architecture, ICP prioritization, phased roadmap, and Batch-1 execution queue; and (2) Scenario Mode (指定场景模式) for strictly scoped, deep full-funnel topic expansion under locked Who / Where / Do What variables without scope drift.
---

# Topic Map Generator v2.0 (PMF-led SEO / GEO)

## 一、体系定位与上下游边界（核心原则）

在整个 SEO/GEO 工作流体系中，**品牌认知、竞品拆解、话题地图规划是三个职责独立、更新频率不同的模块**：

```
[上游输入 1] 品牌知识库文档 (Brand KB)       ──┐
                                              ├──▶ [本 Skill] Topic Map Generator v2.0 ──▶ Topical Map + 执行队列 + 待查词表 CSV
[上游输入 2] 竞品分析与流量结构报告 (可选推荐) ──┘
```

1. **职责边界（不越俎代庖）**：
   - **品牌知识库创建**与**竞品全站调研**不属于本 Skill 的内部生成流程，而是作为**前置输入文档**传入。
   - 本 Skill 的 Phase 0 **只做「输入文档加载、缺口校验与边界对齐」**，绝不在本 Skill 内重头去爬官网写长篇品牌知识库，也绝不在本 Skill 内重头跑大段竞品调研。
2. **核心方法论（PMF-led SEO）**：
   本 Skill 基于「AI 搜索时代 SEO/GEO Topic Map 规划」框架（公众号：半颗糖自习室），核心原则：
   - 话题规划的起点不是「关键词列表」，而是「目标用户在具体场景里要完成的任务」与「产品的差异化解法」。
   - `Topical Map = Who + Where + Do What + How + Why = PMF-led SEO`

| PMF 归属 | 维度 | 核心角色 | 关键问题 | 示例 |
|---------|------|---------|---------|------|
| **Market（知彼）** | **Who** | 场景定量 1：目标用户 | 谁会有这个需求？ | Marketer、Developer、独立站卖家、小企业主 |
| **Market（知彼）** | **Where** | 场景定量 2：渠道/工具载体 | 他们在哪个具体平台或工具里遇到/解决该问题？ | YouTube、LinkedIn、TikTok、Google Sheets、vidIQ |
| **Market（知彼）** | **Do What** | 场景定量 3：核心任务 (JTBD) | 用户为了完成什么任务而遇到了痛点？ | 竞品调研、热点追踪、需求洞察、线索抓取 |
| **Product（知己）** | **How** | **拓展变量**：决策路径与页面形态 | 我们用什么页面类型承接该阶段的搜索需求？ | 工具页、用例页、教程、操作指南、模板、榜单、VS、替代品、文档等（20 类候选库） |
| **Product（知己）** | **Why** | **判断与植入条件**：差异化优势 | 面对该场景痛点，用户凭什么选你不选竞品？ | 直接操作浏览器执行、沉淀可复用 Skill/Service、零配置、ROTI 复利 |

---

## 二、输入变量与双模式路由

### 2.1 输入参数表

| 变量 | 必填要求 | 说明 | 示例 |
|------|---------|------|------|
| `{BRAND}` | ✅ 必填 | 品牌 / 产品名称 | `AllyHub` / `Codexy` |
| `{BRAND_KB}` | ✅ **必填文档** | **上游产出的《品牌知识库》文档**（MD 文件路径或粘贴文档内容） | `@AllyHub Brand Knowledge Base V2.md` |
| `{MODE}` | ✅ 必填（可自动判定） | **`full_site`（全站规划模式）** 或 **`scenario`（指定场景模式）** | 未显式说明时：若用户指定了具体 `Who/Where/Do What` 则自动进 `scenario`；若只给文档要求规划新站/全站，则进 `full_site` |
| `{COMPETITOR_REPORT}` | ⬜ 选填文档<br>*(`full_site` 强烈推荐)* | **上游产出的《竞品分析 / 页面目录流量占比报告》**（MD / CSV 文件） | 包含竞品 URL 目录族、页面类型、流量占比、竞品优劣势的分析文档 |
| `{WHO}` | `scenario` 按需锁定 | 指定锁定的目标用户群 | `Marketer` |
| `{WHERE}` | `scenario` 按需锁定 | 指定锁定的平台或工具载体 | `YouTube` |
| `{DO_WHAT}` | `scenario` 按需锁定 | 指定锁定的 1–3 个核心任务 | `竞品调研`（或 `竞品分析、热点追踪`） |
| `{SITE_STAGE}` | ⬜ 选填 | 网站当前所处阶段，决定页面类型配比 | `Cold Start 新站冷启动`（默认）/ `Growth 增长期` / `Scale 规模化` / `Authority 权威期` |
| `{CONTENT_GOAL}` | ⬜ 选填 | 本轮评分侧重目标，决定优先级动态权重 | `均衡冷启动`（默认）/ `SEO流量` / `高意向转化` / `GEO引用` |
| `{KEYWORD_DATA}` | ⬜ 选填文档 | Semrush / Ahrefs / DataForSEO 导出的关键词搜索量与 KD 数据 | 提供则做真实搜索量收拢；未提供则输出定性预判 + **《待查词表 CSV》** |
| `{EXISTING_CONTENT}` | ⬜ 选填文档 | 网站已有页面 URL + 标题列表 | 用于存量去重，判断 `Create / Update / Merge` |
| `{TOPIC_COUNT}` | ⬜ 选填 | 优先执行队列输出条数上限 | 默认 `15`（宁缺毋滥：若独立有效搜索意图不足 15 条，绝不拆页注水硬凑） |

### 2.2 两种生成模式的核心差异（严禁混用！）

| 维度 | 模式 A：全站规划模式 (`full_site`) | 模式 B：指定场景模式 (`scenario`) |
|------|----------------------------------|----------------------------------|
| **适用场景** | 新站从 0 到 1 冷启动建站、整站信息架构设计、季度全局内容战略规划 | 日常针对某个人群、某个平台或某项功能进行单点打穿与深度话题裂变 |
| **上游文档依赖** | `{BRAND_KB}`（必填）+ `{COMPETITOR_REPORT}`（强烈建议提供；未提供时提示缺失并仅按品类通用常识给出架构建议） | `{BRAND_KB}`（必填）；`{COMPETITOR_REPORT}` 可选（仅参考该细分场景下的搜索竞品） |
| **变量处理逻辑** | **全局盘点 → 分批排期 → 首期聚焦**：盘点全站所有潜在 `Who`、`Do What`、`Where` 并打分排序，输出**全站分阶段推进路线图（Batch 1 / 2 / 3）**，随后仅对 **Batch 1 主攻切片**展开示范执行队列 | **严格锁死 → 严禁漂移 → 单点打穿**：用户指定的 `{WHO}` / `{WHERE}` / `{DO_WHAT}` 视为硬性边界（如锁了 `Marketer × YouTube`，**绝对禁止**发散出 LinkedIn、Sales 等无关话题）；未指定的那个变量在 `{BRAND_KB}` 范围内按需补全，然后把该场景下的 `How` 彻底打透 |
| **核心交付侧重** | 整站页面类型族分级（Must/Should）、全站 URL 目录树架构、ICP 梯队与分批路线图、首期冷启动 Top N 队列 | 该锁定场景下的全决策路径深度话题矩阵（去重合并后）、场景专属 Why 植入方案、该切片 Top N 执行队列与局部 Hub 内链挂载方案 |

---

## 三、执行工作流（Phase 0 → Phase 6）

---

### Phase 0：加载上游输入文档 & 边界门禁校验（两种模式必经）

**只消费和校验文档，不重造上游报告！**

#### 0.1 解析 `{BRAND_KB}` 与 `{COMPETITOR_REPORT}`
从传入的文档中提取以下规划必需参数：
1. **产品定位、核心功能与付费驱动点**（用户真正买单的能力）；
2. **能力边界 / Strategic Boundaries**（产品明确不能做什么、拿不到什么数据、不适用什么环境）；
3. **核心用户群与真实痛点 (VOC)**；
4. **核心差异化优势（Why）与品牌话术红线**（明确禁止使用的表述，如禁用“cheaper AI”、“ChatGPT alternative”等）；
5. **（若提供了 `{COMPETITOR_REPORT}`）竞品页面类型族洞察**：竞品核心非品牌流量来自哪几类目录（如 `/tools`、`/use-cases`、`/templates`、`/skills`），哪些页面簇还是空白蓝海。

#### 0.2 输入缺口检查与【暂定能力边界】拦截（必做）
检查输入文档是否有关键章节空白或缺失（如 Markdown 导出丢失表格、未传竞品报告等），输出精炼的 **《输入文档校验与缺口提示表》**：

```markdown
| 检查项 | 状态 (✅完整 / ⚠️缺失) | 对本次 Topic Map 的影响 | 本次处理策略 |
```

- **铁律 1（能力边界兜底）**：若 `{BRAND_KB}` 中「能力边界」缺失或为空，**严禁直接跳过**！必须基于产品形态（如浏览器插件、SaaS API、本地客户端等）推导一版 **【暂定能力边界（待用户确认）】**，并在交付开头显著请用户确认。**凡是超出能力边界（Unsupported）的虚假承诺型话题，一律禁止进入后续矩阵！**
- **铁律 2（缺失上游文档降级）**：若用户未传 `{BRAND_KB}` 而只给了一句话或一个 URL，提示用户：“建议先运行 `brand-knowledge-base-builder` 生成标准品牌知识库以保证质量；本次将仅基于简要信息做快速草案”，只提取最小必要字段继续，不在本 Skill 内展开长篇知识库构建。

---

### Phase 1：范围界定与场景定量锚定（按 `{MODE}` 分支执行！）

根据 `{MODE}` 选择 **分支 A** 或 **分支 B**（只执行其中一个分支）：

#### ▶ 分支 A：全站规划模式 (`full_site`)
1. **整站页面类型族 × 网站阶段（`{SITE_STAGE}`）策略定调**：
   - 结合 `{COMPETITOR_REPORT}`（若有）与当前 `{SITE_STAGE}`，输出 **《整站页面类型族分级表（Must / Should / Nice to have）》**。
   - **阶段适配原则**（严禁让冷启动新站盲抄成熟大厂的“三年完全体”泛流量页！）：
     - `Cold Start 新站冷启动`：重仓 **工具页 (`/tools`)、核心用例页 (`/use-cases`)、产品特色资产页 (`/skills` 或 `/templates`)、高契合实操教程与竞品替代页**；暂缓宽泛行业大词科普。
     - `Growth 增长期`：扩充完整 `How-to` 教程集群、`Best List` 榜单、`VS / Alternatives` 对比截流矩阵与多平台 `Integrations`。
     - `Scale / Authority 规模化与权威期`：拓展行业垂直页、规模化模板库、原创数据报告（Statistics / Benchmark）与术语库。
2. **全站 ICP（`Who`）识别与 4 维评分排序**：
   - 按 **市场规模、痛点强度、产品契合度、搜索与内容延展性**（各 1–3 分）输出《全站 ICP 优先级梯队表（P1 / P2 / P3）》。
3. **全站 `Do What` × `Where` 机会地图与分批路线图**：
   - 将产品功能转化为用户视角任务（JTBD），匹配平台型与工具型 `Where`，输出 **《全站分批次拓展路线图（Batch 1 冷启动首战 → Batch 2 横向扩平台/任务 → Batch 3 次级人群）》**。
   - **选定 Batch 1 首战切片**：明确锁定 `Batch 1` 最核心的 **1 组 `(Who + Where + 1~3 个 Do What)`** 进入 Phase 2 做深度示范展开。

#### ▶ 分支 B：指定场景模式 (`scenario`)
1. **锁定定量与防漂移校验**：
   - 严格读取用户指定的 `{WHO}`、`{WHERE}`、`{DO_WHAT}`：
     - **已指定的变量 = 绝对锁死边界**（不跑全局多 ICP 评分表，严禁混入未指定的人群或平台）。
     - **部分变量锁定支持**：若用户只指定了其中 1–2 个变量（例如只给了 `Who = Marketer, Where = YouTube`，未给 `Do What`），则在 `{BRAND_KB}` 核心能力范围内，自动推导最契合该组合的 **1–3 个高价值 `Do What` 任务**作为本轮定量。
2. **将锁定的 `Do What` 细化为具体子任务动作**：
   - 例如把“YouTube 竞品调研”拆细为：频道层表现对比、爆款标题与缩略图拆解、更新频率与互动率追踪、评论区受众痛点提取、持续监控与月报复盘——每个子任务对应 `{BRAND}` 的具体能力模块（并剔除超出能力边界的子任务）。

---

### Phase 2：拓展 `How` 与绑定场景级 `Why`（5 大决策阶段 × 20 类候选库）

针对锁定的场景切片（`full_site` 的 Batch 1 切片，或 `scenario` 的锁定切片），沿着**完整的 5 大用户决策旅程阶段**匹配最合适的页面形态。

#### 2.1 全生命周期 20 类标准页面候选库

> **重要原则：20 类页面是「候选武器库」，绝不是每个场景都要机械凑齐 20 篇！** 必须根据该场景真实的搜索方式与产品契合度挑选值得独立建页的类型。

| 用户决策旅程阶段 | 候选页面类型 | 典型关键词句式 | 搜索意图分类 | 核心作用与 SEO/GEO 特征 |
|----------------|------------|--------------|------------|-----------------------|
| **01 认知阶段**<br>`Awareness` | **① 定义页** (`What Is`)<br>**② 概念解释页** (`Explained`)<br>**③ 问题痛点页** (`Why / Problem`) | `what is X`, `X meaning`<br>`how X works`, `X metrics explained`<br>`why X takes so long`, `X challenges` | Informational | 建立基础概念认知与痛点共鸣；结构清晰的定义与指标拆解易获 AI 概念解释引用 |
| **02 考虑阶段**<br>`Consideration` | **④ 教程页** (`How-to`)<br>**⑤ 操作指南** (`Step-by-Step`)<br>**⑥ 资源页** (`Template / Checklist`)<br>**⑦ 榜单页** (`Best List`) | `how to X`, `how to solve X`<br>`how to analyze [object]`<br>`X template`, `X checklist`, `X sample`<br>`best X tools`, `top X software` | Informational /<br>Commercial | 流量与早期线索主力；**Template 资源页与 Best List 榜单页是 GEO 大模型回答推荐与方案时的极高频引用源** |
| **跨阶段桥梁**<br>`Consideration → Decision` | **⑧ 用例页** (`Use Case`)<br>**⑨ 行业页** (`Industry`)<br>**⑩ 替代品页** (`Alternatives`) | `X for marketers / agencies`<br>`X for ecommerce / saas`<br>`[Competitor] alternatives`, `free alt to X` | Commercial | 帮用户判断产品是否适配自身角色/行业，或直接截流对头部工具不满的高意向换工具人群 |
| **03 决策阶段**<br>`Decision` | **⑪ 对比页** (`VS`)<br>**⑫ 评测页** (`Review`)<br>**⑬ 集成页** (`Integration`)<br>**⑭ 案例页** (`Case Study`) | `A vs B`, `A vs B vs C for [task]`<br>`[Tool] review`, `is X worth it`<br>`send [Where] data to [Tool]`, `X integration`<br>`X case study` | Commercial | 打消买单顾虑、验证工作流接入能力与真实 ROI |
| **跨阶段跃迁 ★**<br>`Consideration/Decision → Conversion` | **⑮ 工具页 ★** (`Free Tool`)<br>**⑯ 价格意图页** (`Pricing`) | `free X analyzer / tracker / extractor`<br>`[Competitor/Brand] pricing`, `X cost` | Transactional /<br>Commercial | **★ 工具页是 AI SaaS 新站冷启动王牌**：让用户无需读完长文，从考虑阶段直接跳级体验核心功能并转化 |
| **04 转化阶段**<br>`Conversion` | **⑰ 产品落地页** (`Product Page`)<br>**⑱ 注册/下载页** (`Sign up / Extension`) | `{BRAND} AI agent`, `X platform`<br>`try {BRAND} free`, `X chrome extension` | Transactional /<br>Navigational | 核心商业承接页（通常属全站级页面，单场景切片中作为内链转化终点引用，无需重复新建） |
| **05 激活/留存**<br>`Activation & Retention` | **⑲ 文档页** (`Docs / Setup`)<br>**⑳ 故障修复页** (`Troubleshooting`) | `how to setup X service`, `X docs`<br>`fix [Platform/API] error`, `X not working` | Informational /<br>Navigational | 降低上手摩擦提升留存；结构化 Docs 与报错排查极易被大模型抓取为权威技术信源 |

#### 2.2 场景级 `Why` 提炼与品牌植入三级颗粒度（保留 Type A / B / C）

1. **写出本切片专属的「痛点 → 差异化解法（Why）」**：
   - 必须紧扣当前 `Who × Where × Do What` 的具体手工痛点或传统工具局限，映射 `{BRAND_KB}` 中的核心壁垒，并**严格遵守品牌话术红线（禁用词一律不准出现）**。
2. **标注每篇话题的品牌植入颗粒度（`Type A / Type B / Type C`）**：
   - **`Type A（直接核心相关）`**：产品核心能力可直接交付该页面承诺的结果（如工具页、用例页、操作指南、榜单页、替代品页、集成页）→ 正面展示产品实操流、一键复用模板/Skill/Service 卡片与直接行动 CTA。
   - **`Type B（间接场景相关）`**：通用方法论教程、可下载模板表格、第三方竞品横评或痛点探讨，产品能显著提效其中关键环节 → 先扎实交付 100% 有用的客观方法/模板，再在「进阶自动化 / 告别手动重复劳动」模块自然引出产品差异化价值。
   - **`Type C（弱相关 / 纯粹认知与技术排障）`**：纯概念定义、底层指标原理解释、第三方平台原生报错修复或纯行业客观统计 → **克制不硬广推销产品**（仅保留品牌专业署名与相关内链跳转），靠纯粹高信噪比内容建立领域公信力（E-E-A-T）、获取自然外链与 AI 概念级引用。

---

### Phase 3：意图去重、防内耗合并（Anti-Cannibalization）与存量检查

**拒绝为了凑篇数把同一个搜索意图拆成多篇薄内容互相抢权重！** 在输出矩阵前必须执行三层收敛检查：

1. **同义与 SERP 意图合并检查**：
   - 若两个候选话题在 Google 搜索结果中的主流页面高度重合（例如窄场景下的「定义页 What is X」与「概念解释页 X Explained」，或两个仅仅换了语序的 `How-to`），**必须合并为 1 篇高密度综合页**（将另一个词作为该页的 Secondary Keyword / H2 小节），不得拆成两篇独立 URL。
2. **存量页面去重（若提供了 `{EXISTING_CONTENT}`）**：
   - 对照已有页面，为每个话题明确标注执行动作 **`Action`**：
     - `Create`：新建独立页面
     - `Update`：已有页面意图高度重合，建议在原 URL 上升级扩充（不新建重复页）
     - `Merge`：并入同批次另一篇主话题作为章节
3. **宁缺毋滥原则**：若合并去重后，该细分场景下真正立得住的独立页面只有 12 篇（少于 `{TOPIC_COUNT}`），如实输出 12 篇精兵话题，并说明合并掉了哪些冗余项，**严禁注水凑数**。

输出去重后的 **《Topical Map 场景全漏斗大框架表》**：

```markdown
| # | Do What 子任务 | 话题 (Topic Title) | 页面类型 | 典型主关键词 | 搜索意图 | 决策阶段 | 植入 (Type A/B/C) | 动作 (Create/Update) | 初筛优先级 | 搜索潜力预判 |
```

---

### Phase 4：关键词验证收拢与动态优先级排期

从「场景扩散」走向「数据与商业价值收拢」。

#### 4.1 关键词数据校验与《待查词表 CSV》机制
- **已提供 `{KEYWORD_DATA}`（或已调用可用查词工具）**：填入真实月搜索量（Search Volume）与难度（KD），状态标为 `Verified`。
- **未提供外部关键词数据**：
  1. **严禁伪造具体搜索量数字**！在表内统一标注 `待验证（预判：高/中/低/可能为0）`，并在报告头部声明“搜索潜力为 AI 定性预判，需导入工具核实”。
  2. **必须额外生成一份《待查词表 CSV》文件**（`{brand-slug}-keywords-to-verify.csv`），包含 `topic_id, topic_title, primary_keyword, secondary_keywords, page_type, journey_stage, brand_fit_type, ai_estimated_potential`，方便用户一键导入 Semrush / Ahrefs 批量验证。

#### 4.2 零/低搜索量（`0` / `—` / `<50`）话题去留铁律
- **果断保留并可排入 `P1 / P2`**：属于 **`Type A` 工具页 / 用例页 / 自动化操作指南 / 集成页**（直击付费转化痛点），或属于 **`Template` 资源页 / `Alternatives` 替代页**（用户在 ChatGPT / Perplexity 中常以完整场景长句提问，GEO 引用价值与转化率极高，只是传统关键词工具词库滞后显示为 0）。
- **降为 `P3` 或放入储备池**：既无搜索量、商业关联又弱（`Type C`）的边缘话题，冷启动阶段暂不生产。

#### 4.3 基于 `{CONTENT_GOAL}` 的动态权重排序
按当前目标侧重综合评估（**产品与转化契合度、搜索需求确定性、竞争可突破性、差异化 Why 展现度、GEO 结构化可引用潜力**）：
- `均衡冷启动（默认）`：优先 `Type A` 工具页/用例页 + 高需求核心 `How-to` 教程 + `Best List / Alternatives / Template` 组合拳。
- `SEO流量优先`：提高真实搜索量与低 KD 可突破词权重。
- `高意向转化优先`：提高 `Tool Page / Use Case / Alternatives / VS / Pricing` 等 BOFU 与跳级转化页权重。
- `GEO引用优先`：提高直接回答具体场景长句问题、`Template / Checklist / Best List / VS / 结构化 Docs` 等高可引用资产页权重。

输出 **《Top `{TOPIC_COUNT}` 优先执行队列表》**：

```markdown
| 排序 | 话题 (Topic Title) | Do What 子任务 | 页面类型 | 主关键词 | 月搜索量 (Verified/待验证) | 优先级 | 植入 | 动作 | 优先排期理由（流量/转化/GEO逻辑） |
```

---

### Phase 5：四维内容聚合与 URL 目录架构规划（1+1>2 权重杠杆）

搜索引擎与 AI 判断领域权威的核心标准是：**「该网站在某个话题下是否有系统性、完整性的内容覆盖？」**

- **`full_site` 模式**：规划整站完整的四维 Hub 目录树与建站分期建议。
- **`scenario` 模式**：规划当前场景切片产出的单篇页面，应该挂载到哪些聚合中心页（Hub Pages）之下，以及切片内部如何形成“教程/科普 → 模板资源 → 免费工具/产品页”的转化内链闭环。

#### 5.1 四维聚合中心页与建议 URL 架构表

| 聚合维度 | 聚合中心页名称 | 建议 URL 路由 | 本轮收录话题编号 / 内容范围 | 建立时机与 SEO/GEO 作用 |
|---------|--------------|--------------|--------------------------|-----------------------|
| **按 Who 聚合**<br>（用户中心页） | `{BRAND} for {ICP}` | `/use-cases/{icp-slug}` | 面向该角色的核心用例、工具、榜单、教程 | 传递“深度服务该特定人群”信号，承接角色级导航与着陆 |
| **按 Where 聚合**<br>（平台/集成中心） | `{Where} Automation / Research Hub` | `/solutions/{where-slug}` 或 `/integrations/{where-slug}` | 围绕同一平台/工具的全部教程、提取工具、集成页 | 最易形成紧密关键词集群（Zapier 核心打法） |
| **按 Do What 聚合**<br>（任务解决方案页） | `{Do What} Hub` | `/use-cases/{task-slug}` | 同一任务下的定义、教程、模板、对比、工具全漏斗互链 | 打通单一任务全决策路径，把泛流量一步步导向转化页 |
| **按 How 聚合**<br>（形态与产品资产库） | 免费工具库 / 模板库 / **特色资产库** / 对比库 | `/tools`、`/templates`、**`/skills`（或 `/services`）**、`/compare` | 同形态高价值资产集合（尤其是产品独有的可一键运行 Skill/Service 卡片库） | **高收藏、高自然外链，是 GEO 时代最易被大模型整体采信与推荐的结构化资产层** |

#### 5.2 单篇上线必检「内链聚合 4 问」Checklist
1. [ ] **向上归属 Who**：面包屑或正文是否链接到了对应的 `/use-cases/{icp}` 用户中心页？
2. [ ] **横向同源 Where**：同平台（如 YouTube）下的相邻任务与工具页是否已完成双向互链？
3. [ ] **向下转化闭环 Do What**：信息型页面（教程/定义/对比）是否在核心位置内链指向了同场景的 **资源模板页** 与 **`Type A` 免费工具页 / Service 页**（Conversion Target）？
4. [ ] **入库沉淀 How**：上线后是否已同步收录进 `/tools`、`/templates`、`/skills` 或 `/compare` 聚合索引页？

---

### Phase 6：交付文件输出规范

根据 `{MODE}` 保存交付文件：
1. **主报告 Markdown 文件**：
   - `full_site` 模式命名：`{brand-slug}-full-site-topic-map.md`
   - `scenario` 模式命名：`{brand-slug}-{where-or-task-slug}-topic-map.md`
   - **报告标准结构**：
     - `〇、上游输入文档校验与待确认事项（含暂定能力边界确认）`
     - `一、PMF-led SEO 底牌消费摘要（提取自 Brand KB & 竞品报告）`
     - `二、[full_site] 整站页面类型族分级、全站 ICP 梯队与分批次路线图` **或** `[scenario] 锁定场景定量边界与 Do What 子任务拆解`
     - `三、本切片场景级 Why 与品牌话术红线`
     - `四、Topical Map 全漏斗大框架表（意图去重合并后，含 5 大决策阶段与 Type A/B/C）`
     - `五、Top N 优先执行队列表（含零搜索量保留判断与转化路径说明）`
     - `六、四维内容聚合 URL 挂载架构与内链闭环 Checklist`
2. **配套《待查词表 CSV》文件**（当未提供 `{KEYWORD_DATA}` 时必出）：
   - 文件名：`{brand-slug}-keywords-to-verify.csv`，确保字段干净、可直接导入关键词工具查验真实词量。
3. **对话窗口交付摘要**：
   - 先向用户高亮展示 **【需确认的输入缺口 / 暂定能力边界】**；
   - 简要呈现本次使用的模式（`全站规划` 或 `指定场景`）、去重合并后的核心话题分布（Type A/B/C 占比）、前 5–10 条优先执行队列预览及聚合 URL 概览。
