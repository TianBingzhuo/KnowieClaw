# SCHEMA.md — 科研文献综述工作流统一数据结构规范

## 文档定位

本文件定义整个科研文献综述工作流系统的统一数据结构规范。  
所有 skills 必须共享本 schema，不允许各自定义私有主格式。

本 schema 的目标是：
- 统一文献对象标识
- 统一来源接入格式
- 统一本地资产映射
- 统一解析与分析结果
- 统一多文献比较结果
- 统一研究记忆与持续更新结果
- 为数据库、JSON、Markdown 导出和向量索引提供共同依据

---

## 总体设计原则

### 1. 统一主键
系统中每篇文献必须拥有唯一内部主键：`paper_id`

所有外部来源标识都作为附属字段保存，不可替代 `paper_id`。

### 2. 分层对象模型
系统对象按功能分为六层：
1. 文献主对象层
2. 来源与资产层
3. 去重与分级层
4. 深度解析层
5. 多文献组织层
6. 研究记忆与更新层

### 3. Markdown 不是主存储
Markdown 仅用于阅读卡片导出、周报导出、提纲导出、人类可读展示。系统主存储应基于结构化 schema。

### 4. 原始数据不得丢失
所有合并、归一化、解析、分类结果都不得覆盖或删除原始来源记录和原始文件资产映射。

### 5. 状态可追踪
所有关键处理阶段都应通过状态字段反映，避免系统反复重复处理。

---

## 核心枚举

### 来源类型 `source`
`crossref | openalex | semanticscholar | pubmed | pubmed_rss | arxiv | arxiv_rss | cnki | local_pdf | local_docx | local_markdown | bibtex | ris | manual_entry | unknown`

### 接入方式 `retrieval_mode`
`api | rss | atom | web_metadata_only | manual_import | system_generated | unknown`

### 访问级别 `access_level`
`open_access | metadata_only | manual_fulltext_required | restricted | subscription_required | unknown`

### 文献类型 `document_type`
`review | method | application | experiment | theory | tutorial | thesis | course_material | note | dataset_paper | benchmark_paper | other | unknown`

### 阅读优先级 `reading_priority`
`must_read | should_read | skim_only | defer | unknown`

### 相关度等级 `relevance_level`
`core | supporting | peripheral | unrelated | unknown`

### 复现风险 `reproducibility_risk`
`low | medium | high | unknown`

### 去重关系类型 `dedup_relation_type`
`exact_duplicate | likely_duplicate | version_related | related_but_distinct | needs_manual_review`

### 处理状态 `pipeline_status`
`discovered | normalized | deduplicated | metadata_stored | asset_imported | parsed | classified | analyzed | compared | summarized | archived`

---

## 核心主对象层

### Paper — 统一文献主对象

```json
{
  "paper_id": "uuid",
  "title": "string | null",
  "title_normalized": "string | null",
  "authors": [{"name": "", "orcid": "", "affiliation": ""}],
  "author_names_text": "string | null",
  "year": "integer | null",
  "publication_date": "string | null",
  "abstract": "string | null",
  "abstract_language": "string | null",
  "doi": "string | null",
  "arxiv_id": "string | null",
  "pmid": "string | null",
  "openalex_id": "string | null",
  "primary_source": "string",
  "primary_source_url": "string | null",
  "preferred_pdf_url": "string | null",
  "preferred_fulltext_url": "string | null",
  "is_open_access": "boolean | null",
  "access_level": "string",
  "document_type": "string",
  "pipeline_status": "string",
  "parse_status": "string | null",
  "analysis_status": "string | null",
  "created_at": "string",
  "updated_at": "string"
}
```

### Author — 作者对象
```json
{
  "author_id": "string | null",
  "name": "string",
  "orcid": "string | null",
  "affiliation": "string | null",
  "sequence": "integer | null"
}
```

---

## 来源与资产层

### SourceRecord — 来源记录
```json
{
  "source_record_id": "uuid",
  "paper_id": "uuid",
  "source": "string",
  "retrieval_mode": "string",
  "original_id": "string | null",
  "source_url": "string | null",
  "raw_payload": "object | null",
  "source_confidence": "number | null",
  "access_level": "string",
  "created_at": "string",
  "updated_at": "string"
}
```

### DocumentAsset — 本地文件资产
```json
{
  "asset_id": "uuid",
  "paper_id": "uuid | null",
  "file_path": "string | null",
  "file_name": "string | null",
  "file_type": "pdf | docx | md | txt | html | bib | ris | xml | unknown",
  "file_hash": "string | null",
  "file_size": "integer | null",
  "mime_type": "string | null",
  "imported_at": "string | null",
  "asset_status": "available | missing | corrupted | pending_parse | parsed | unreadable",
  "created_at": "string",
  "updated_at": "string"
}
```

---

## 去重与分级层

### ClassificationRecord — 初步分级
```json
{
  "classification_id": "uuid",
  "paper_id": "uuid",
  "topic_id": "uuid | null",
  "relevance_score": "number | null",
  "relevance_level": "core | supporting | peripheral | unrelated | unknown",
  "reading_priority": "must_read | should_read | skim_only | defer | unknown",
  "document_type_guess": "string",
  "is_review_likely": "boolean | null",
  "should_deep_parse": "boolean",
  "classification_confidence": "number | null",
  "classification_reason": "string | null",
  "created_at": "string",
  "updated_at": "string"
}
```

---

## 深度解析层

### ParsedSection — 正文章节
```json
{
  "section_id": "uuid",
  "paper_id": "uuid",
  "section_type": "title | abstract | introduction | related_work | method | experiment | result | discussion | conclusion | appendix | figure_caption | table_caption | reference | unknown",
  "section_title": "string | null",
  "section_order": "integer | null",
  "section_text": "string",
  "page_range": "string | null",
  "parse_confidence": "number | null",
  "created_at": "string"
}
```

### PaperInsight — 深度抽取结果
```json
{
  "insight_id": "uuid",
  "paper_id": "uuid",
  "research_problem": "string | null",
  "motivation": "string | null",
  "method_summary": "string | null",
  "core_mechanism": "string | null",
  "key_assumptions": ["string"],
  "datasets_or_experiments": ["string"],
  "metrics": ["string"],
  "baselines": ["string"],
  "main_results": "string | null",
  "claimed_contributions": ["string"],
  "validated_contributions": ["string"],
  "limitations": ["string"],
  "future_work": ["string"],
  "reproducibility_risk": "low | medium | high | unknown",
  "insight_confidence": "number | null",
  "created_at": "string",
  "updated_at": "string"
}
```

### ReadingCard — 阅读卡片
```json
{
  "reading_card_id": "uuid",
  "paper_id": "uuid",
  "one_line_positioning": "string | null",
  "problem_statement": "string | null",
  "method_overview": "string | null",
  "experiment_summary": "string | null",
  "strengths": ["string"],
  "weaknesses": ["string"],
  "topic_relevance": "string | null",
  "recommended_action": ["精读 | 略读 | 只查方法 | 只查实验 | 适合复现 | 纳入综述 | 暂缓处理"],
  "worth_deep_reading": "boolean | null",
  "worth_reproduction": "boolean | null",
  "card_confidence": "number | null",
  "generated_at": "string"
}
```

---

## 多文献组织层

### Topic — 研究主题
```json
{
  "topic_id": "uuid",
  "topic_name": "string",
  "topic_description": "string | null",
  "keywords": ["string"],
  "created_at": "string",
  "updated_at": "string"
}
```

### MethodCluster — 方法分类簇
```json
{
  "cluster_id": "uuid",
  "topic_id": "uuid",
  "cluster_name": "string",
  "cluster_definition": "string | null",
  "member_paper_ids": ["uuid"],
  "cluster_confidence": "number | null",
  "created_at": "string"
}
```

### ComparisonTable — 多文献对比表
```json
{
  "comparison_table_id": "uuid",
  "topic_id": "uuid",
  "paper_ids": ["uuid"],
  "comparison_axes": ["string"],
  "table_payload": "object",
  "comparability_note": "string | null",
  "generated_at": "string"
}
```

### ResearchOutline — 综述提纲
```json
{
  "outline_id": "uuid",
  "topic_id": "uuid",
  "outline_type": "mini_review | research_background | group_meeting | method_comparison | survey_outline",
  "title": "string",
  "outline_structure": "object",
  "supporting_paper_ids": ["uuid"],
  "outline_confidence": "number | null",
  "generated_at": "string"
}
```

### GapInsight — 研究空白
```json
{
  "gap_insight_id": "uuid",
  "topic_id": "uuid",
  "gap_type": "open_problem | evaluation_gap | reproducibility_gap | application_gap | theory_gap | data_gap | controversy",
  "gap_statement": "string",
  "supporting_paper_ids": ["uuid"],
  "confidence": "number | null",
  "created_at": "string"
}
```

---

## 研究记忆与更新层

### ResearchMemoryEntry — 研究记忆条目
```json
{
  "memory_entry_id": "uuid",
  "topic_id": "uuid | null",
  "entry_type": "topic_focus | core_method_cluster | key_paper | open_question | reading_decision | reproduction_plan | comparison_result | outline_gap | weekly_insight | user_preference",
  "related_paper_ids": ["uuid"],
  "entry_content": "string",
  "importance_level": "high | medium | low",
  "source_of_memory": "user_confirmed | system_inferred | derived_from_workflow",
  "created_at": "string"
}
```

### WeeklyReport — 周报
```json
{
  "weekly_report_id": "uuid",
  "topic_id": "uuid",
  "report_period_start": "string",
  "report_period_end": "string",
  "new_papers": ["uuid"],
  "papers_read": ["uuid"],
  "new_insights": ["string"],
  "priority_actions": ["string"],
  "report_markdown": "string | null",
  "generated_at": "string"
}
```

---

## 所有 Skills 共享此 Schema

| Skill | 主要对象 |
|-------|----------|
| literature-retrieval | Paper, SourceRecord |
| literature-import | Paper, DocumentAsset, ClassificationRecord |
| paper-deep-parse | ParsedSection, PaperInsight, ReadingCard |
| literature-compare | MethodCluster, ComparisonTable, ResearchOutline, GapInsight |
| tianjin-daye | 审核所有对象 |

---

_本 Schema 是所有 Skills 的数据契约基础_
