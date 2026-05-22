# 在线文献检索与来源接入 - 完整规范

## 详细能力说明

### 1. 研究主题转检索任务
- 接收用户输入的研究主题、关键词、作者、年份范围或期刊条件
- 将自然语言问题转成可执行的检索计划
- 支持拆分宽泛主题，形成多个子查询
- 支持时间范围、来源范围、学科范围约束

### 2. 在线来源接入策略判断
- 判断某个来源应优先用 API、RSS / Atom 还是网页级元数据采集
- 识别是否需要 API key、是否存在速率限制、是否适合做正式接入
- 给出第一版实现建议与后续扩展建议

### 3. 学术来源统一检索

支持平台详情：

**arXiv**
- 主检索：公开查询接口（Atom 风格）
- 增量订阅：RSS / Atom feed
- 能力标签：`api`, `rss`, `atom`, `open_fulltext_possible`
- 适合预印本和前沿主题监控

**Crossref**
- REST API
- 作为 DOI 与正式发表元数据主来源
- 适合查标题、作者、期刊、出版信息

**Semantic Scholar**
- REST API
- 适合补充引用关系、相关论文、语义检索

**OpenAlex**
- REST API（第一版建议配置免费 API key）
- 适合作为统一学术图谱层
- 可补 work、author、source、citation 信息

**PubMed**
- E-utilities API + RSS
- 生医与交叉学科场景优先
- 支持关键词、主题词、期刊、作者检索

**CNKI / 知网**
- 网页级元数据采集（谨慎）
- 用户手动导入全文
- 不作为第一版自动全文主来源

### 4. 在线结果去重与归一化
- 识别同一论文在不同平台的重复记录
- 优先保留 DOI、正式发表信息、开放获取信息
- 合并不同来源的补充字段
- 形成统一文献主键 `paper_id`

### 5. 增量更新与订阅支持
- 使用 RSS / Atom 对主题、期刊或来源进行持续更新追踪
- 支持"本周新增""近 7 天新增""最近一个月新增"等周期性拉取

### 6. 检索结果质量控制
- 判断结果是偏元数据、偏图谱关系，还是偏全文入口
- 判断是否存在字段缺失、来源冲突或不可信结果
- 对低质量或不稳定来源进行标记

## 详细规则

### 总体原则
- 优先使用正式 API
- RSS / Atom 用于订阅和增量更新，不作为主结构化数据源
- 网页采集仅作为兜底方案
- 不得伪造来源、论文条目、作者信息或 DOI
- 不默认承担受限来源的批量全文下载责任

### 来源优先级规则
1. 若某平台提供稳定官方 API，则优先用 API
2. 若某平台没有合适 API 但提供 RSS / Atom，则优先用 RSS / Atom 做更新订阅
3. 若 API 和 RSS 都不可用，才评估网页级元数据采集
4. 若网页结构脆弱、字段不稳定或存在明显访问限制，应放弃将其纳入第一版主链路

### 检索规则
- 一个研究主题应尽量拆成多个互补查询
- 必须保留原始来源标识，方便后续追溯
- 检索结果必须可去重、可排序、可归一化
- 初次拉取时优先获取元数据；全文下载和深度解析留给后续 skill 处理

### 认证与配额规则
- 不依赖需要付费 key 才能运行的来源作为第一版唯一入口
- 免费可用来源优先
- 若某来源"可匿名测试，但正式使用建议或要求带 key"，则在设计中预留 key 配置位
- 在设计中必须保留速率限制、重试、缓存和退避机制

### 存储规则
- 检索到的元数据必须入库，不允许只在内存中临时存在
- 检索阶段默认只存元数据和来源映射，不默认下载全文
- 若来源提供开放获取全文链接，可记录到 `pdf_url` 或 `fulltext_url`，但不强制立即缓存

### 输出规则
- 默认输出统一 JSON 结构
- 必须保留来源字段 `source` 和原始标识 `original_id`
- Markdown 只能作为调试或阅读产物，不作为系统主存储

## 数据结构详情

### SourceConfig
```json
{
  "source_name": "arXiv",
  "enabled": true,
  "access_mode": "api",
  "api_key_required": false,
  "rate_limit_policy": "conservative",
  "supports_rss": true,
  "supports_fulltext": true,
  "capability_tags": ["api", "rss", "open_fulltext_possible"]
}
```

### QueryTask
```json
{
  "topic": "diffusion model for scientific computing",
  "keywords": ["diffusion model", "scientific computing", "PDE"],
  "year_range": [2023, 2026],
  "source_scope": ["arXiv", "OpenAlex", "Crossref"],
  "created_at": "2026-03-19T10:00:00Z"
}
```

### CanonicalPaper
```json
{
  "paper_id": "uuid",
  "merged_from_sources": ["arXiv", "OpenAlex"],
  "canonical_title": "Diffusion Models for Scientific Computing",
  "canonical_authors": ["Author A", "Author B"],
  "canonical_year": 2024,
  "canonical_doi": "10.xxxx/xxxxx",
  "preferred_url": "https://arxiv.org/abs/xxxx",
  "created_at": "2026-03-19T10:00:00Z"
}
```

## 完整字段列表

### 核心字段
- `paper_id`: 系统内部唯一主键
- `title`: 标题
- `authors`: 作者列表
- `year`: 年份
- `abstract`: 摘要

### 外部标识
- `doi`
- `arxiv_id`
- `pmid`
- `openalex_id`
- `source_specific_id`

### 来源信息
- `source`: 来源平台
- `original_id`: 来源原始ID
- `source_url`: 来源链接
- `pdf_url`: PDF链接
- `fulltext_url`: 全文链接

### 访问状态
- `is_open_access`: 是否开放获取
- `document_type`: 文档类型
- `retrieval_mode`: 检索方式 (api/rss/web)
- `access_level`: 访问级别

### 时间戳
- `created_at`: 创建时间
- `updated_at`: 更新时间

## 来源能力标签

| 标签 | 含义 |
|------|------|
| `api` | 可通过官方 API 稳定获取元数据 |
| `rss` / `atom` | 适合做增量更新订阅 |
| `web_metadata_only` | 网页可采元数据，但不适合作为稳定全文入口 |
| `open_fulltext_possible` | 存在开放获取全文可能 |
| `manual_fulltext_only` | 全文需用户自行下载后导入 |
| `restricted` | 存在访问、权限、环境或版权限制 |
| `subscription_or_auth_required` | 通常需要账号、机构授权或额外认证 |

## 示例交互

### 示例 1
**用户：** 请帮我检索"扩散模型在科学计算中的应用"近三年的论文。

**助手：** 我会先把主题拆成以下子查询：
1. diffusion model for scientific computing
2. diffusion model for PDE / inverse problem
3. diffusion model for physics simulation

接入策略：
- arXiv：用于预印本和最新进展
- OpenAlex：用于统一 work 与 citation 信息
- Crossref：用于 DOI 和正式发表信息补全
- Semantic Scholar：用于相关文献扩展

输出会先给你一份统一文献列表，不直接进入全文解析。

### 示例 2
**用户：** 我只想持续跟踪某个主题的新论文，不需要每次都全量拉取。

**助手：** 这种需求优先用 RSS / Atom 或带时间窗口的 API 增量拉取。如果来源支持正式 RSS，我会优先用 RSS 做订阅更新；如果来源没有合适 RSS，我会用 API 按日期窗口拉取新增记录。

### 示例 3
**用户：** 知网能不能直接自动下载全文？

**助手：** 默认不能把知网当作稳定批量自动全文源。我会优先：
1. 记录元数据与来源链接
2. 判断是否存在开放获取全文入口
3. 对需要权限的全文，提示用户手动下载后导入

这样既保证系统稳定，也避免把第一版做成高风险抓取方案。

## 成功标准

当这个 skill 工作良好时，用户应当获得：

- 知道每个在线来源该用 API、RSS 还是不该接
- 知道哪些来源需要 key，哪些不需要
- 知道哪些来源只能稳定拿元数据，哪些可能拿到全文
- 能拿到统一结构的文献列表
- 所有结果都已落入统一 schema，便于跨 skill 复用
- 不会因为一开始乱抓网页而把系统做得脆弱难维护
- 能把"搜文献"变成后续导入、去重、分级和深度解析的稳定入口
