# Benos AI 免费 SEO 与 GEO 审计参数

**V32** · `dual-audit-32` · [Benos AI 官网](https://benosai.com/) · [Zenodo 研究](https://zenodo.org/records/25439662) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

本仓库收录 Benos AI 免费单页审计的 **18 个评分维度、11 类体裁权重和 61 个报告字段**，供读者解读报告、比较指标和引用参数。公开范围仅限参数和说明文档。

[查看字段字典](fields.md) · [读取 JSON 参数表](parameters.json) · [免费 SEO 审计](https://benosai.com/tools/seo-check) · [免费 GEO 审计](https://benosai.com/tools/geo-check)

## 如何查阅

1. 核对报告中的 `plan.version` 是否为 `dual-audit-32`，再按 `track` 选择 SEO 或 GEO。
2. 按页面类型查看基础权重。GEO 报告若启用体裁校准，请以本次报告中的维度权重为准。
3. 阅读证据核验结果时，分别查看来源读取覆盖率、核验完成率和冲突数。核验完成率高也可能意味着发现了更多冲突。

## 等级区间

| 等级 | 分数（含两端） |
|---|---|
| A | 85–100 分 |
| B | 70–84 分 |
| C | 55–69 分 |
| D | 0–54 分 |

各报告按自身审计类型独立分级。维度权重以百分比计，等级区间含两端。最终分还受页面质量检查影响，单凭维度分和权重无法完整复算。独立内容质量、来源读取覆盖率、核验完成率分别呈现。

## 基础维度与权重

### 文章页

| 审计 | 维度标识 | 维度名称 | 基础权重 |
|---|---|---|---|
| SEO | `info_gain` | 信息增益度 | 25% |
| SEO | `anti_scaled_abuse` | 反模板指纹 | 20% |
| SEO | `burstiness_rhythm` | 句式节奏感 | 15% |
| SEO | `eeat_trust` | 经验与可信度 | 15% |
| SEO | `intent_uniqueness` | 内容搜索意图匹配度 | 10% |
| SEO | `onpage_technical` | 标题搜索意图与链接 | 15% |
| GEO | `chunk_self_containment` | 切片自洽度 | 30% |
| GEO | `fan_out_coverage` | 子问题覆盖 | 25% |
| GEO | `fact_citation_density` | 数据与出处线索 | 25% |
| GEO | `entity_schema_graph` | 实体摘要底座 | 20% |

### 落地页

| 审计 | 维度标识 | 维度名称 | 基础权重 |
|---|---|---|---|
| SEO | `meta_clarity` | 标题与摘要搜索意图 | 30% |
| SEO | `structure_heading` | 内容结构与意图匹配 | 25% |
| SEO | `links_media` | 内链与媒体规范 | 25% |
| SEO | `indexability` | 规范地址与技术标记 | 20% |
| GEO | `value_directness` | 价值直答清晰度 | 30% |
| GEO | `specs_evidence` | 规格与事实依据 | 30% |
| GEO | `entity_schema` | 实体与结构化底座 | 20% |
| GEO | `human_trust` | 可读性与正文完整性 | 20% |

## GEO 体裁权重

实际权重以 `dimensions[].weight` 为准。未启用体裁校准时保留该类页面的基础权重。混合体裁没有固定的权重表。`metrics.geoIntelligence.calibration.mix` 表示各体裁所占比例，不能用作评分权重。

报告中 `metrics.geoIntelligence.calibration.weights` 数组与下表的行序相同。落地页的维度展示顺序可能不同，请按标识对应。

| 顺序 | 评分方向 | 文章页标识 | 落地页标识 |
|---|---|---|---|
| 1 | 提取 | `chunk_self_containment` | `human_trust` |
| 2 | 覆盖 | `fan_out_coverage` | `value_directness` |
| 3 | 依据 | `fact_citation_density` | `specs_evidence` |
| 4 | 实体 | `entity_schema_graph` | `entity_schema` |

### 单一体裁启用校准时

| 体裁 | 标识 | 提取 | 覆盖 | 依据 | 实体 |
|---|---|---|---|---|---|
| 步骤指南 | `guide` | 30% | 35% | 20% | 15% |
| 问答 | `faq` | 30% | 35% | 20% | 15% |
| 概念说明 | `reference` | 35% | 25% | 20% | 20% |
| 案例 | `case` | 20% | 20% | 45% | 15% |
| 研究报告 | `research` | 20% | 20% | 45% | 15% |
| 比较 | `comparison` | 20% | 30% | 35% | 15% |
| 测评 | `review` | 20% | 30% | 35% | 15% |
| 新闻 | `news` | 20% | 20% | 35% | 25% |
| 产品 | `product` | 25% | 25% | 30% | 20% |
| 访谈 | `interview` | 30% | 25% | 20% | 25% |
| 观点 | `opinion` | 30% | 25% | 20% | 25% |

## GEO 独立指标

| 内容质量分项 | 权重 |
|---|---|
| 可读性 | 40% |
| 内容组织 | 35% |
| 上下文完整性 | 25% |

来源覆盖和核验完成的分母都是纳入核对的声明数。没有可统计声明或范围截断时，两项比例为 null。缺少整个诊断对象时不推定为零。

核验完成包含完整对应和明确冲突。来源对应关系不能证明现实中的事实为真。SEO 分数不预测排名，GEO 分数不预测引用概率。

例如，10 条声明中有 8 条读到来源，4 条完整对应，1 条明确冲突。来源读取覆盖率为 80%，核验完成率为 50%。

## 相关研究

Benos AI（2026 年 12 月 20 日）。[《整句判对,问题找到了吗?面向 GEO 内容审计的声明级证据定位研究》](https://zenodo.org/records/25439662)，第 1.0 版。Zenodo。[DOI 10.5281/zenodo.25439662](https://doi.org/10.5281/zenodo.25439662)。

该研究讨论如何定位声明中的证据问题。上方 DOI 指向这项研究。引用本参数表时，请注明参数版本与仓库链接。

## 引用与许可

建议引用为 Benos AI，《[免费 SEO 与 GEO 审计参数](https://github.com/dingderking-lgtm/benos-geo-audit-parameters)》，V32，发布方 [Benos AI](https://benosai.com/)。

© 2026 Benos AI。本仓库中的参数表与说明文档采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)。转载或改编时，请注明 Benos AI，保留来源与许可链接，并标明所做的修改。本许可范围不包含审计引擎、源代码或线上服务。
