# 免费审计报告字段字典

[返回参数表](README.md)　·　`dual-audit-32`　·　61 个公开字段

路径从报告对象开始。`[]` 表示数组中的一个元素。字段按适用范围列出，缺失字段或空值表示本次未提供该项。

分数范围为 0 至 100。核验比例中，0% 表示有可统计声明且该项计数为零，`null` 表示比例不可用。

## 通用字段

| 字段路径 | 取值或单位 | 含义 |
|---|---|---|
| `track` | 枚举 | seo 或 geo，表示当前报告的审计类型 |
| `score` | 分 | 该项审计的最终得分，取值为 0 至 100 |
| `grade` | 等级 | 按当前报告的最终得分划分 A 至 D 级 |
| `dimensions[].key` | 标识 | 评分维度的稳定字段名，见权重表 |
| `dimensions[].label` | 文本 | 报告语言对应的维度名称 |
| `dimensions[].score` | 分 | 当前页面在该维度的分值 |
| `dimensions[].weight` | % | 该维度本次实际采用的权重 |
| `plan.version` | 标识 | 本次审计的评分版本 |
| `plan.sampled` | 布尔 | 是否采用了抽样内容 |
| `findings[].severity` | 枚举 | high 为高优先级，medium 为中优先级，info 为信息提示 |
| `findings[].title` | 文本 | 发现的问题或建议复核的项目 |
| `findings[].evidence` | 文本 | 报告列出的观察依据 |
| `findings[].advice` | 文本 | 建议的修改或复核方式 |
| `metrics.wordCount` | 文本单位 | 正文长度统计，受语言和分词方式影响 |
| `metrics.h2Count` | 个 | 识别出的二级标题数量 |
| `metrics.imageCount` | 个 | 识别出的图片数量 |
| `metrics.missingAltCount` | 个 | 缺少替代文本的图片数量 |
| `metrics.internalLinkCount` | 条 | 识别出的站内链接数 |
| `metrics.externalLinkCount` | 条 | 识别出的站外链接数，不能单独证明存在有效引用 |
| `metrics.hasSchema` | 布尔 | 检测到结构化数据线索，具体问题见结构化数据检查 |
| `metrics.hasFaq` | 布尔 | 检测到问答内容 |
| `metrics.hasDirectAnswer` | 布尔 | 检测到直接回答信号 |
| `metrics.quantFactCount` | 个 | 识别出的量化事实线索，与进入证据核对的声明数口径不同 |

## SEO 字段

| 字段路径 | 取值或单位 | 含义 |
|---|---|---|
| `metrics.seoIntent.primaryKeyword` | 文本 | 由页面推断的主要关键词 |
| `metrics.seoIntent.keywordSource` | 枚举 | 主要关键词的提取位置 |
| `metrics.seoIntent.intentType` | 枚举 | 页面主要搜索意图 |
| `metrics.seoIntent.titleIntent.score` | 分 | 标题与推断搜索意图的匹配程度 |
| `metrics.seoIntent.contentIntent.score` | 分 | 正文与推断搜索意图的匹配程度 |
| `metrics.seoIntent.alignmentScore` | 分 | 页面搜索意图的一致程度 |
| `metrics.seoIntent.zones[].coveragePct` | % | 相应页面区域的关键词覆盖程度 |
| `metrics.seoIntent.semanticAnalysis.coverageScore` | 分 | 相关语义主题的覆盖程度 |
| `metrics.seoIntent.extractedMeta.h1Count` | 个 | 识别出的一级标题数量 |

## GEO 字段

| 字段路径 | 取值或单位 | 含义 |
|---|---|---|
| `metrics.geoIntelligence.calibration.genre` | 枚举 | 体裁标识，混合体裁需同时查看 mix |
| `metrics.geoIntelligence.calibration.applied` | 布尔 | 是否采用体裁校准 |
| `metrics.geoIntelligence.calibration.weights` | 百分比数组 | 按提取、覆盖、依据、实体排列，落地页请按维度标识对应 |
| `metrics.geoIntelligence.readinessScore` | 分 | 引用准备度诊断，不能解释为被模型引用的概率 |
| `metrics.geoIntelligence.answerReadiness.score` | 分 | 答案可提取程度 |
| `metrics.geoIntelligence.evidenceCredibility.score` | 分 | 依据可信度的页面线索评分 |
| `metrics.geoIntelligence.openingAnswer.supported` | 布尔 | 开篇是否满足直接回答检查 |
| `metrics.geoIntelligence.schemaAudit.blockCount` | 个 | 检查到的结构化数据块数量 |
| `metrics.geoIntelligence.assertions.questions` | 个 | 该项诊断识别到的问题数量 |
| `metrics.geoIntelligence.assertions.answered` | 个 | 该项诊断识别到已有回答的问题数量 |
| `metrics.geoIntelligence.hygiene.brokenParagraphSplits` | 处 | 疑似不当断段的数量 |
| `metrics.geoIntelligence.measures.quality.score` | 分 | 独立内容质量，正文不足时质量对象可为空 |
| `metrics.geoIntelligence.measures.quality.readable` | 分 | 可读性 |
| `metrics.geoIntelligence.measures.quality.organization` | 分 | 内容组织 |
| `metrics.geoIntelligence.measures.quality.context` | 分 | 上下文完整性 |
| `metrics.geoIntelligence.measures.facts.total` | 条 | 纳入核对范围的声明数 |
| `metrics.geoIntelligence.measures.facts.read` | 条 | 已读到对应来源的声明数，同一来源可涉及多条声明 |
| `metrics.geoIntelligence.measures.facts.aligned` | 条 | 整条声明与来源完整对应 |
| `metrics.geoIntelligence.measures.facts.conflicts` | 条 | 存在明确冲突 |
| `metrics.geoIntelligence.measures.facts.partial` | 条 | 来源只支持声明的部分内容 |
| `metrics.geoIntelligence.measures.facts.mixed` | 条 | 证据存在分歧，结论尚未统一 |
| `metrics.geoIntelligence.measures.facts.unsupported` | 条 | 现有材料未能支持声明，不能据此断言它为假 |
| `metrics.geoIntelligence.measures.facts.pending` | 条 | 待核对，尚无明确判断 |
| `metrics.geoIntelligence.measures.facts.resolved` | 条 | 完整对应与明确冲突的合计 |
| `metrics.geoIntelligence.measures.facts.unbound` | 条 | 未关联来源的声明数 |
| `metrics.geoIntelligence.measures.facts.unread` | 条 | 已关联来源但尚未读到来源内容的声明数 |
| `metrics.geoIntelligence.measures.facts.truncated` | 布尔 | 核对范围是否被截断 |
| `metrics.geoIntelligence.measures.facts.readCoverage` | % 或 null | 已读到来源的声明占全部纳入声明的比例 |
| `metrics.geoIntelligence.measures.facts.completion` | % 或 null | 已完成判定的声明占全部纳入声明的比例，包含明确冲突 |
