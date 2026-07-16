# Dify RAG 系统完整流程分析

> 文档覆盖范围：从 HTTP 接口请求到最终 LLM Context 生成的完整链路，包含索引（写入）和检索（查询）两条主流程。

---

## 目录

1. [系统整体架构](#系统整体架构)
2. [索引流程（文档写入）](#索引流程文档写入)
   - [索引接口与出入参](#索引接口与出入参)
   - [索引完整流程图](#索引完整流程图)
   - [三种索引结构对比](#三种索引结构对比)
3. [检索流程（查询）](#检索流程查询)
   - [检索接口与出入参](#检索接口与出入参)
   - [检索完整流程图](#检索完整流程图)
   - [检索方法路由决策](#检索方法路由决策)
   - [多数据集并行检索](#多数据集并行检索)
4. [核心组件详解](#核心组件详解)
5. [端到端时序图](#端到端时序图)
6. [关键数据模型](#关键数据模型)
7. [配置项速查](#配置项速查)

---

## 系统整体架构

RAG 系统包含两大主流程：

| 流程 | 触发方式 | 核心目标 |
|------|----------|---------|
| **索引流程** | 用户上传/导入文档 | 文档 → 切片 → 向量化 → 写入存储 |
| **检索流程** | 用户提问 / Workflow 节点执行 | 查询 → 召回 → 重排序 → 返回 Context |

---

## 索引流程（文档写入）

### 索引接口与出入参

#### 1. 创建文档并触发索引

```
POST /console/api/datasets/{dataset_id}/documents
```

**Request Body（`KnowledgeConfig`）：**

```jsonc
{
  // 数据来源
  "data_source": {
    "info_list": {
      "data_source_type": "upload_file",   // "upload_file" | "notion_import" | "website_crawl"
      "file_info_list": {
        "file_ids": ["<upload_file_id>"]    // 已上传文件的 ID 列表
      },
      // notion_import 时填写：
      "notion_info_list": [{
        "credential_id": "<notion_credential_id>",
        "workspace_id": "<workspace_id>",
        "pages": [{ "page_id": "...", "page_name": "...", "type": "..." }]
      }],
      // website_crawl 时填写：
      "website_info_list": {
        "provider": "firecrawl",   // "firecrawl" | "jina" | "watercrawl"
        "job_id": "<crawl_job_id>",
        "urls": ["https://..."],
        "only_main_content": true
      }
    }
  },

  // 索引技术
  "indexing_technique": "high_quality",   // "high_quality" | "economy"

  // 切片结构
  "doc_form": "text_model",              // "text_model"(paragraph) | "qa_model" | "hierarchical_model"(parent_child)
  "doc_language": "Chinese",             // 文档语言，影响摘要生成

  // 分块规则
  "process_rule": {
    "mode": "automatic",                  // "automatic" | "custom" | "hierarchical"
    "rules": {                            // mode=custom 时填写
      "pre_processing_rules": [
        { "id": "remove_extra_spaces", "enabled": true },
        { "id": "remove_urls_emails",  "enabled": false }
      ],
      "segmentation": {
        "separator": "\n",
        "max_tokens": 500,
        "chunk_overlap": 50
      }
    }
  },

  // Embedding 模型（high_quality 必填）
  "embedding_model": "text-embedding-3-small",
  "embedding_model_provider": "openai",

  // 检索模型配置（可选，保存到 dataset.retrieval_model）
  "retrieval_model": {
    "search_method": "semantic_search",   // "semantic_search" | "full_text_search" | "hybrid_search" | "keyword_search"
    "reranking_enable": false,
    "reranking_model": {
      "reranking_provider_name": "cohere",
      "reranking_model_name": "rerank-english-v3.0"
    },
    "reranking_mode": "reranking_model",  // "reranking_model" | "weighted_score"
    "top_k": 4,
    "score_threshold_enabled": false,
    "score_threshold": 0.5,
    "weights": {
      "vector_setting": {
        "vector_weight": 0.7,
        "embedding_provider_name": "openai",
        "embedding_model_name": "text-embedding-3-small"
      },
      "keyword_setting": { "keyword_weight": 0.3 }
    }
  },

  // 摘要索引（可选）
  "summary_index_setting": {
    "enable": true,
    "model_name": "gpt-4o-mini",
    "model_provider_name": "openai"
  },

  // 是否多模态（支持图片检索）
  "is_multimodal": false,

  // 覆盖已有文档（re-index）
  "original_document_id": null,
  "duplicate": true
}
```

**Response：**

```jsonc
{
  "dataset": {
    "id": "<dataset_id>",
    "name": "My Knowledge Base",
    "indexing_technique": "high_quality",
    "embedding_model": "text-embedding-3-small",
    "embedding_model_provider": "openai"
  },
  "documents": [
    {
      "id": "<document_id>",
      "name": "my_file.pdf",
      "indexing_status": "waiting",    // "waiting" | "parsing" | "cleaning" | "splitting" | "indexing" | "completed" | "error"
      "display_status": "queuing",
      "data_source_type": "upload_file",
      "doc_form": "text_model",
      "word_count": 0,
      "hit_count": 0,
      "created_at": 1718000000,
      "need_summary": false,
      "summary_index_status": null
    }
  ],
  "batch": "<batch_id>"                // 用于批量查询进度
}
```

---

#### 2. 查询索引进度

```
GET /console/api/datasets/{dataset_id}/documents/{document_id}/indexing-status
```

**Response：**

```jsonc
{
  "id": "<document_id>",
  "indexing_status": "indexing",       // 当前阶段
  "processing_started_at": 1718000001,
  "parsing_completed_at": 1718000002,
  "cleaning_completed_at": 1718000003,
  "splitting_completed_at": 1718000004,
  "completed_at": null,
  "completed_segments": 12,
  "total_segments": 20,
  "error": null
}
```

---

### 索引完整流程图

```mermaid
flowchart TD
    A([POST /datasets/{id}/documents]) --> B[DocumentService.save_document_with_dataset_id]
    B --> C{data_source_type}
    C -->|upload_file| D1[UploadFile → ExtractSetting]
    C -->|notion_import| D2[Notion API → ExtractSetting]
    C -->|website_crawl| D3[Firecrawl/Jina/WaterCrawl → ExtractSetting]

    D1 & D2 & D3 --> E[DB: Document.indexing_status = waiting]
    E --> F[Celery Task 异步投递]
    F --> G[IndexingRunner.run]

    G --> H[ExtractProcessor.extract]
    H --> I{文件类型分发}
    I -->|PDF| I1[PdfExtractor]
    I -->|Word/Doc| I2[WordExtractor / UnstructuredWordExtractor]
    I -->|Markdown| I3[MarkdownExtractor / UnstructuredMarkdownExtractor]
    I -->|HTML| I4[HtmlExtractor]
    I -->|Excel/CSV| I5[ExcelExtractor / CSVExtractor]
    I -->|PPT/PPTX| I6[UnstructuredPPTExtractor]
    I -->|EPUB/EML/MSG/XML| I7[Unstructured 系列]
    I -->|纯文本| I8[TextExtractor]
    I1 & I2 & I3 & I4 & I5 & I6 & I7 & I8 --> J[list of Document 原始文本块]

    J --> K[CleanProcessor.clean\n去噪/去特殊字符/压缩空白]
    K --> L[IndexProcessorFactory.init_index_processor]

    L --> M{doc_form / chunk_structure}
    M -->|paragraph_index\ntext_model| N1[ParagraphIndexProcessor.transform\nSplitter 按 token+分隔符切片]
    M -->|qa_index\nqa_model| N2[QAIndexProcessor.transform\nLLM 生成 Question-Answer 对]
    M -->|parent_child_index\nhierarchical_model| N3[ParentChildIndexProcessor.transform\n父块大切片 + 子块小切片]

    N1 & N2 & N3 --> O[list of Document chunks]
    O --> P[DatasetDocumentStore.add_documents\nDB: 写 DocumentSegment 记录]

    P --> Q{indexing_technique}
    Q -->|HIGH_QUALITY| R1[Vector.create\nEmbedding 向量化 → 写向量库]
    Q -->|ECONOMY| R2[Keyword.add_texts\nJieba 分词 → 写关键词表]
    Q -->|HIGH_QUALITY + is_multimodal| R3[Vector.create_multimodal\n图像 Embedding → 写图像向量]

    R1 & R2 & R3 --> S[DB: DocumentSegment.status = completed]

    S --> T{summary_index_setting.enable?}
    T -->|Yes| U[ParagraphIndexProcessor.generate_summary\n并发 ThreadPoolExecutor]
    U --> V[LLM.invoke: 生成 Segment 摘要]
    V --> W[SummaryIndexService\n写 DocumentSegmentSummary to DB\n写摘要向量 to VDB\nis_summary=True, original_chunk_id=segment.id]
    T -->|No| X
    W --> X[DB: Document.indexing_status = completed]
    X --> Y([索引完成，可供检索])
```

---

### 三种索引结构对比

| 特性 | Paragraph Index (`text_model`) | QA Index (`qa_model`) | Parent-Child Index (`hierarchical_model`) |
|------|-------------------------------|----------------------|------------------------------------------|
| 切片方式 | 固定 token / 分隔符 | LLM 生成问答对 | 父块（大）+ 子块（小）双层 |
| 向量化单元 | Segment 全文 | Question 文本 | Child Chunk 文本 |
| 召回返回 | Segment | Segment（含 answer） | Parent Segment（子块命中 → 返回父块） |
| 适用场景 | 通用文档 | FAQ / 问答类内容 | 长文精准召回 |
| Summary 支持 | ✅ | ❌ | ✅ |

---

## 检索流程（查询）

### 检索接口与出入参

#### 1. Hit Testing（调试测试）

```
POST /console/api/datasets/{dataset_id}/hit-testing
POST /service-api/v1/datasets/{dataset_id}/hit-testing
```

**Request Body（`HitTestingPayload`）：**

```jsonc
{
  "query": "什么是 RAG？",                 // 检索文本，max_length=250

  // 可选：图片检索（multimodal dataset）
  "attachment_ids": ["<upload_file_id>"],

  // 可选：覆盖数据集默认检索配置
  "retrieval_model": {
    "search_method": "hybrid_search",      // "semantic_search" | "full_text_search" | "hybrid_search" | "keyword_search"
    "reranking_enable": true,
    "reranking_model": {
      "reranking_provider_name": "cohere",
      "reranking_model_name": "rerank-english-v3.0"
    },
    "reranking_mode": "reranking_model",   // "reranking_model" | "weighted_score"
    "top_k": 5,
    "score_threshold_enabled": true,
    "score_threshold": 0.3,
    "weights": null,
    // 可选：元数据过滤条件
    "metadata_filtering_conditions": {
      "logical_operator": "and",           // "and" | "or"
      "conditions": [
        {
          "name": "author",
          "comparison_operator": "contains",  // 见下方运算符说明
          "value": "张三"
        }
      ]
    }
  },

  // 可选：外部知识库检索参数
  "external_retrieval_model": {
    "top_k": 5,
    "score_threshold": 0.5,
    "score_threshold_enabled": true
  }
}
```

**元数据过滤运算符：**

| 运算符 | 说明 | 适用类型 |
|--------|------|---------|
| `contains` / `not contains` | 包含/不包含子串 | string |
| `start with` / `end with` | 前缀/后缀匹配 | string |
| `is` / `is not` | 精确匹配 | string, number |
| `empty` / `not empty` | 空值判断 | all |
| `before` / `after` (`<` / `>`) | 数值/时间比较 | number |
| `≤` / `≥` | 数值比较 | number |
| `in` / `not in` | 集合包含 | string（逗号分隔） |

**Response：**

```jsonc
{
  "query": { "content": "什么是 RAG？" },
  "records": [
    {
      "segment": {
        "id": "<segment_id>",
        "position": 3,
        "document_id": "<document_id>",
        "content": "RAG（Retrieval-Augmented Generation）是一种...",
        "sign_content": "RAG...",   // 签名内容（附件安全 URL）
        "answer": null,             // QA 模式下才有值
        "word_count": 120,
        "tokens": 95,
        "keywords": ["RAG", "检索", "生成"],
        "index_node_id": "<uuid>",
        "index_node_hash": "<hash>",
        "hit_count": 42,
        "enabled": true,
        "status": "completed",
        "created_at": 1718000000,
        "document": {
          "id": "<document_id>",
          "data_source_type": "upload_file",
          "name": "rag_introduction.pdf",
          "doc_type": null,
          "doc_metadata": {}
        }
      },
      // Parent-Child 模式下的子块列表
      "child_chunks": [
        {
          "id": "<child_chunk_id>",
          "content": "RAG 的核心思路是...",
          "position": 1,
          "score": 0.92
        }
      ],
      "score": 0.87,              // 综合得分
      "tsne_position": null,
      // 图片附件（multimodal）
      "files": [
        {
          "id": "<upload_file_id>",
          "name": "diagram.png",
          "size": 45678,
          "extension": ".png",
          "mime_type": "image/png",
          "source_url": "https://..."
        }
      ],
      // Summary Index 模式下的摘要内容
      "summary": "本段介绍了 RAG 的基本概念及其在 LLM 中的应用..."
    }
  ]
}
```

---

#### 2. Workflow 知识检索节点（内部调用）

由 Workflow 引擎触发，不直接暴露 HTTP 接口，通过 `KnowledgeRetrievalNode._run()` 调用 `DatasetRetrieval.knowledge_retrieval()`。

**节点配置（`KnowledgeRetrievalNodeData`）：**

```jsonc
{
  "dataset_ids": ["<dataset_id_1>", "<dataset_id_2>"],
  "query_variable_selector": ["sys", "query"],   // 从变量池取文本查询
  "query_attachment_selector": ["node_id", "files"],  // 可选：图片附件
  "retrieval_mode": "multiple",                  // "single" | "multiple"
  "single_retrieval_config": {
    "model": {
      "provider": "openai",
      "name": "gpt-4o-mini",
      "mode": "chat",
      "completion_params": {}
    }
  },
  "multiple_retrieval_config": {
    "top_k": 4,
    "score_threshold": 0.5,
    "reranking_mode": "reranking_model",
    "reranking_model": {
      "provider": "cohere",
      "model": "rerank-english-v3.0"
    },
    "reranking_enable": true,
    "weights": null
  },
  "metadata_filtering_mode": "disabled",         // "disabled" | "manual" | "automatic"
  "metadata_model_config": null,                 // automatic 模式时的 LLM 配置
  "metadata_filtering_conditions": null
}
```

**节点输出（写入变量池）：**

```jsonc
{
  "result": [
    {
      "metadata": {
        "source": "knowledge",
        "dataset_id": "<dataset_id>",
        "dataset_name": "My KB",
        "document_id": "<document_id>",
        "document_name": "my_doc.pdf",
        "data_source_type": "upload_file",
        "segment_id": "<segment_id>",
        "retriever_from": "workflow",
        "score": 0.87,
        "position": 1,
        "segment_hit_count": 42,
        "segment_word_count": 120,
        "segment_position": 3,
        "segment_index_node_hash": "<hash>",
        "doc_metadata": {}
      },
      "title": "my_doc.pdf",
      "content": "RAG（Retrieval-Augmented Generation）是一种..."
    }
  ]
}
```

---

#### 3. Chat App 内嵌检索（内部调用）

由 `ChatAppRunner` 调用 `DatasetRetrieval.retrieve()`，将检索结果拼接为 Context 注入 Prompt。

**调用链：**

```
POST /service-api/v1/chat-messages
  └─ ChatAppRunner.run()
       └─ DatasetRetrieval.retrieve(
            dataset_ids, query, model_config,
            retrieve_config={
              retrieve_strategy: "single" | "multiple",
              top_k, score_threshold,
              rerank_mode, reranking_model, weights,
              metadata_filtering_mode, metadata_filtering_conditions
            }
          )
       → returns: (context_str, context_files)
       → context_str 注入 Prompt，context_files 供多模态使用
```

---

### 检索完整流程图

```mermaid
flowchart TD
    A([检索请求入口]) --> B{调用来源}
    B -->|Hit Testing API| C1[HitTestingService.retrieve]
    B -->|Chat App| C2[DatasetRetrieval.retrieve]
    B -->|Workflow Node| C3[DatasetRetrieval.knowledge_retrieval]

    C1 & C2 & C3 --> D[_check_knowledge_rate_limit\nRedis 滑动窗口计数 60s]
    D -->|超限| E([RateLimitExceededError])
    D -->|正常| F[_get_available_datasets\n过滤有效 Dataset\n索引完成文档数 > 0 或 external]

    F --> G{metadata_filtering_mode}
    G -->|disabled| H1[跳过元数据过滤]
    G -->|manual| H2[按配置条件过滤 document_ids\nJSONB 字段匹配]
    G -->|automatic| H3[_automatic_metadata_filter_func\nLLM 解析 query 生成过滤条件\n再执行 JSONB 过滤]
    H1 & H2 & H3 --> I[metadata_filter_document_ids\ndict dataset_id → list document_id]

    I --> J{retrieval_mode / retrieve_strategy}
    J -->|SINGLE| K[单数据集路由]
    J -->|MULTIPLE| L[多数据集并行]

    K --> K1{planning_strategy\n取决于模型是否支持 Function Call}
    K1 -->|REACT_ROUTER| K2[ReactMultiDatasetRouter.invoke\nLLM ReAct 推理：从 dataset 描述中选最合适的]
    K1 -->|ROUTER| K3[FunctionCallMultiDatasetRouter.invoke\nFunction Call 方式选 dataset]
    K2 & K3 --> K4[确定 dataset_id]
    K4 --> M

    L --> L1[每个 Dataset 并发启动线程\n_multiple_retrieve_thread]
    L1 --> M

    M[RetrievalService.retrieve] --> N{dataset.provider}
    N -->|external| O[ExternalDatasetService.fetch_external_knowledge_retrieval\n调用外部 API]
    N -->|dify| P{indexing_technique}

    P -->|ECONOMY| Q1[RetrievalMethod.KEYWORD_SEARCH\n强制关键词检索]
    P -->|HIGH_QUALITY| Q2[读取 dataset.retrieval_model.search_method]

    Q2 --> R{search_method}
    R -->|keyword_search| S1[keyword_search\nJieba 关键词匹配]
    R -->|semantic_search| S2[embedding_search\n向量相似度检索\nsimilarity_score_threshold]
    R -->|full_text_search| S3[full_text_index_search\n全文倒排索引]
    R -->|hybrid_search| S4[S2 + S3 并发执行\n_deduplicate_documents 去重]

    Q1 --> T
    S1 & S2 & S3 & S4 --> T[all_documents_item]
    O --> T

    T --> U{需要 DataPostProcessor?}
    U -->|HYBRID_SEARCH\n或多数据集 reranking_enable=true| V[DataPostProcessor.invoke]
    V --> W{reranking_mode}
    W -->|reranking_model| X1[RerankModelRunner\n调用 Rerank 模型 API\n如 Cohere / BGE-Reranker]
    W -->|weighted_score| X2[WeightRerankRunner\nvector_score × vector_weight\n+ keyword_score × keyword_weight]
    X1 & X2 --> Y[score_threshold 过滤 + Top-K 截断]
    U -->|ECONOMY 单数据集| Z1[calculate_keyword_score\nTF-IDF 余弦相似度]
    U -->|HIGH_QUALITY 单数据集\n无 rerank| Z2[calculate_vector_score\n按阈值过滤 + Top-K]

    Y & Z1 & Z2 --> AA[format_retrieval_documents]
    AA --> AB{doc_form}
    AB -->|PARAGRAPH_INDEX| AC[index_node_id → DocumentSegment]
    AB -->|PARENT_CHILD_INDEX| AD[index_node_id → ChildChunk\n→ ChildChunk.segment_id → Parent Segment]
    AB -->|summary 命中\nis_summary=True| AE[original_chunk_id → Segment\n+ DocumentSegmentSummary.summary_content]
    AB -->|IMAGE / multimodal| AF[attachment_id → SegmentAttachmentBinding → Segment]

    AC & AD & AE & AF --> AG[RetrievalSegments 列表\n含 score / child_chunks / files / summary]
    AG --> AH[按 score 降序排列，设置 position 序号]
    AH --> AI[异步: _on_retrieval_end\n批量更新 DocumentSegment.hit_count\n发送 Trace 任务]
    AH --> AJ[同步: _on_query\n写 DatasetQuery 查询日志]
    AH --> AK([返回给调用方])
```

---

### 检索方法路由决策

```mermaid
flowchart TD
    A[dataset.indexing_technique] --> B{索引类型}
    B -->|ECONOMY| C[强制 KEYWORD_SEARCH\nJieba 关键词匹配]
    B -->|HIGH_QUALITY| D[读取 dataset.retrieval_model.search_method]
    D --> E{search_method}
    E -->|semantic_search| F[向量相似度检索\nEmbedding → VDB similarity]
    E -->|full_text_search| G[全文倒排索引\nVDB full-text search]
    E -->|hybrid_search| H[向量 + 全文并发\n结果去重后 Rerank]
    E -->|keyword_search| I[关键词匹配\nJieba 分词]

    H --> J{reranking_mode}
    J -->|reranking_model| K[Rerank 模型重排序\n调用外部 Rerank API]
    J -->|weighted_score| L[加权融合\nvector_weight + keyword_weight]
```

---

### 多数据集并行检索

```mermaid
flowchart TD
    A[multiple_retrieve] --> B{所有 Dataset 索引类型一致?}
    B -->|不一致 且 无 Rerank Model| C([ValueError: 需配置 Rerank 模型])
    B -->|一致 或 有 Rerank| D[weighted_score 模式时\n校验 embedding_model 一致性]
    D --> E[启动线程 cancel_event + thread_exceptions\n快速失败机制]
    E --> F[query_thread: _multiple_retrieve_thread\n按 query 检索]
    E -->|attachment_ids 存在| G[每个 attachment_id 单独线程\n按图像检索]

    F & G --> H[_multiple_retrieve_thread]
    H --> I[对每个 dataset 起子线程 _retriever]
    I --> J[RetrievalService.retrieve]
    J --> K[all_documents_item 合并]

    K --> L{dataset_count > 1\n且 reranking_enable}
    L -->|Yes| M[DataPostProcessor.invoke\n跨数据集统一 Rerank]
    L -->|No 且 ECONOMY| N[calculate_keyword_score\nTF-IDF 余弦相似度]
    L -->|No 且 HIGH_QUALITY| O[calculate_vector_score\n按阈值过滤 + Top-K]

    M & N & O --> P[all_documents.extend]
    P --> Q[deduplicate by doc_id\n保留最高 score 的副本]
    Q --> R([返回合并结果])
```

---

## 核心组件详解

### 存储层组件

```mermaid
flowchart LR
    A[向量数据库 VDB] -->|vector_factory.py| B{Vector}
    B --> B1[search_by_vector\n语义检索]
    B --> B2[search_by_full_text\n全文检索]
    B --> B3[search_by_file\n图像检索]
    B --> B4[create / delete_by_ids\n写入 / 删除]

    C[关键词存储] -->|keyword_factory.py| D{Keyword}
    D --> D1[search\nJieba 关键词匹配]
    D --> D2[add_texts / delete_by_ids]

    E[PostgreSQL] --> F[DocumentSegment\n分段内容 + 元数据]
    E --> G[ChildChunk\n子块（Parent-Child 模式）]
    E --> H[DocumentSegmentSummary\n摘要内容]
    E --> I[SegmentAttachmentBinding\n图片附件绑定]
    E --> J[DatasetQuery\n检索查询日志]
```

### Embedding 与向量检索

```mermaid
flowchart TD
    A[查询文本] --> B[CachedEmbedding\ncore/rag/embedding/cached_embedding.py]
    B --> C{Redis 缓存命中?}
    C -->|Yes| D[返回缓存向量]
    C -->|No| E[调用 Embedding 模型 API]
    E --> F[写入 Redis 缓存]
    F & D --> G[query_vector float list]
    G --> H[VDB.search_by_vector\nsimilarity_score_threshold 过滤]
    H --> I[list of Document with score metadata]
```

### 数据后处理（Rerank）

```mermaid
flowchart TD
    A[DataPostProcessor.invoke\nquery + documents + score_threshold + top_n] --> B{reranking_mode}
    B -->|reranking_model| C[RerankModelRunner.run\ncore/rag/rerank/rerank_model.py]
    C --> D[调用第三方 Rerank API\n如 Cohere / BGE-Reranker / Jina]
    D --> E[返回 relevance_score 重新打分]
    B -->|weighted_score| F[WeightRerankRunner.run\ncore/rag/rerank/weight_rerank.py]
    F --> G[vector_score × vector_weight]
    F --> H[keyword_score × keyword_weight\nJieba TF-IDF 计算]
    G & H --> I[加权求和 → 综合 score]
    E & I --> J[score < score_threshold → 过滤]
    J --> K[取 Top-N 条]
    K --> L{reorder_enabled?}
    L -->|Yes| M[ReorderRunner\n多样性重排]
    L -->|No| N([返回 list of Document])
    M --> N
```

### Summary 增强检索原理

```mermaid
flowchart LR
    subgraph 索引阶段
        A[原始 Segment\ncontent=完整文本] --> B[LLM.generate_summary\ngpt-4o-mini 等]
        B --> C[DocumentSegmentSummary\nDB: chunk_id + summary_content]
        B --> D[VDB 写摘要向量\nis_summary=True\noriginal_chunk_id=segment.id\ndoc_id=summary向量ID]
    end

    subgraph 检索阶段
        E[用户 Query] --> F[VDB 向量检索]
        F --> G{命中文档的 is_summary?}
        G -->|True| H[取 original_chunk_id\n→ 查 DocumentSegment]
        H --> I[返回原始 Segment 全文]
        H --> J[附带摘要: summary_content]
        G -->|False| K[直接返回 Segment 全文]
    end
```

---

## 端到端时序图

### 索引端到端（文档上传 → 可检索）

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant API as Flask API
    participant Celery as Celery Worker
    participant Extract as ExtractProcessor
    participant Split as Splitter / Cleaner
    participant VDB as 向量数据库
    participant DB as PostgreSQL
    participant LLM as LLM (摘要生成)

    Client->>API: POST /datasets/{id}/documents\n{data_source, indexing_technique, process_rule, ...}
    API->>DB: INSERT Document (indexing_status=waiting)
    API->>Celery: 投递 index_document_async 任务
    API-->>Client: 200 {dataset, documents[{id, indexing_status:"waiting"}], batch}

    Celery->>DB: UPDATE indexing_status=parsing
    Celery->>Extract: ExtractProcessor.extract(ExtractSetting)
    Extract-->>Celery: list[Document] 原始文本块

    Celery->>DB: UPDATE indexing_status=cleaning
    Celery->>Split: CleanProcessor.clean(text, process_rule)
    Split-->>Celery: 清洗后文本

    Celery->>DB: UPDATE indexing_status=splitting
    Celery->>Split: Splitter.split_documents(documents)
    Split-->>Celery: list[Document] 切片结果

    Celery->>DB: UPDATE indexing_status=indexing
    Celery->>DB: DatasetDocumentStore.add_documents\n批量写 DocumentSegment

    alt HIGH_QUALITY
        Celery->>VDB: Vector.create(documents)\nEmbedding → 写向量
        VDB-->>Celery: 成功
        opt is_multimodal
            Celery->>VDB: Vector.create_multimodal(image_docs)
        end
    else ECONOMY
        Celery->>DB: Keyword.add_texts(documents)\nJieba → 写关键词表
    end

    Celery->>DB: UPDATE DocumentSegment.status=completed

    opt summary_index_setting.enable=true
        loop 每个 Segment (ThreadPoolExecutor 并发)
            Celery->>LLM: generate_summary(segment.content)
            LLM-->>Celery: summary_text
            Celery->>VDB: 写摘要向量\nis_summary=True
            Celery->>DB: INSERT DocumentSegmentSummary
        end
    end

    Celery->>DB: UPDATE Document.indexing_status=completed\nDocument.word_count, indexing_latency, completed_at
```

---

### 检索端到端（用户提问 → 返回 Context）

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant API as Flask API
    participant HitSvc as HitTestingService
    participant DR as DatasetRetrieval
    participant RS as RetrievalService
    participant VDB as 向量数据库
    participant KW as 关键词引擎 (Jieba)
    participant Rerank as Rerank 模型
    participant DB as PostgreSQL
    participant LLM as LLM (路由 / 元数据过滤)

    Client->>API: POST /datasets/{id}/hit-testing\n{query, retrieval_model}
    API->>HitSvc: HitTestingService.retrieve(dataset, query, retrieval_model)

    HitSvc->>DB: 检查 rate_limit (Redis ZADD/ZCARD)

    opt metadata_filtering_conditions 不为空
        HitSvc->>DR: get_metadata_filter_condition(manual模式)
        DR->>DB: SELECT Document WHERE doc_metadata JSONB 条件过滤
        DB-->>DR: metadata_filter_document_ids
    end

    HitSvc->>RS: RetrievalService.retrieve(\n  method=hybrid_search,\n  dataset_id, query, top_k=5,\n  score_threshold=0.3\n)

    par HYBRID_SEARCH 并发检索
        RS->>VDB: embedding_search(query)\n向量相似度检索 → list[Document]
        VDB-->>RS: [{doc_id, score, ...}]
    and
        RS->>KW: full_text_index_search(query)\n全文倒排索引 → list[Document]
        KW-->>RS: [{doc_id, score, ...}]
    end

    RS->>RS: _deduplicate_documents\n按 doc_id 去重保留最高 score

    RS->>Rerank: DataPostProcessor.invoke(\n  query, documents, score_threshold, top_n\n)
    Rerank-->>RS: list[Document] reranked & filtered

    RS-->>HitSvc: all_documents (list[Document])

    HitSvc->>RS: format_retrieval_documents(documents)
    RS->>DB: 批量 SELECT DocumentSegment WHERE index_node_id IN (...)
    RS->>DB: 批量 SELECT ChildChunk WHERE index_node_id IN (...)
    RS->>DB: SELECT DocumentSegmentSummary WHERE chunk_id IN (...)
    DB-->>RS: segments, child_chunks, summaries

    RS-->>HitSvc: list[RetrievalSegments] sorted by score

    HitSvc->>DB: INSERT DatasetQuery (query_log)
    HitSvc-->>API: {query:{content}, records:[{segment, child_chunks, score, files, summary}]}
    API-->>Client: HTTP 200 JSON
```

---

## 关键数据模型

```mermaid
erDiagram
    Dataset ||--o{ Document : contains
    Document ||--o{ DocumentSegment : splits_into
    DocumentSegment ||--o{ ChildChunk : has_children
    DocumentSegment ||--o| DocumentSegmentSummary : summarized_by
    DocumentSegment ||--o{ SegmentAttachmentBinding : has_attachments
    SegmentAttachmentBinding }o--|| UploadFile : references
    Dataset ||--o{ DatasetQuery : logs

    Dataset {
        uuid id
        string name
        string indexing_technique   "high_quality | economy"
        string embedding_model
        string embedding_model_provider
        json retrieval_model        "search_method, top_k, reranking..."
        string provider             "dify | external"
        json summary_index_setting  "enable, model_name, model_provider"
        bool is_multimodal
    }

    Document {
        uuid id
        string indexing_status      "waiting|parsing|cleaning|splitting|indexing|completed|error"
        string doc_form             "text_model|qa_model|hierarchical_model"
        json doc_metadata           "用户自定义元数据，支持过滤"
        int word_count
        bool need_summary
        string doc_language
    }

    DocumentSegment {
        uuid id
        string index_node_id        "向量库检索的 key"
        string index_node_hash
        string content              "段落全文"
        string answer               "QA 模式的回答"
        int position
        int hit_count
        int word_count
        string status               "waiting|completed|error"
        bool enabled
    }

    ChildChunk {
        uuid id
        uuid segment_id             "关联父 Segment"
        string index_node_id        "向量库检索的 key"
        string content
        int position
    }

    DocumentSegmentSummary {
        uuid id
        uuid chunk_id               "关联 DocumentSegment.id"
        string summary_content      "LLM 生成的摘要"
        string status               "waiting|completed|error"
        bool enabled
    }

    DatasetQuery {
        uuid id
        uuid dataset_id
        string content              "JSON: [{content_type, content}]"
        string source               "hit_testing | app"
        uuid source_app_id
        string created_by_role      "account | end_user"
    }
```

---

## 配置项速查

| 配置项 | 所在位置 | 可选值 | 说明 |
|--------|---------|--------|------|
| `indexing_technique` | Dataset | `high_quality` / `economy` | 向量索引 vs 关键词索引 |
| `doc_form` | Dataset / Document | `text_model` / `qa_model` / `hierarchical_model` | 切片结构类型 |
| `search_method` | retrieval_model | `semantic_search` / `full_text_search` / `hybrid_search` / `keyword_search` | 检索方式 |
| `reranking_enable` | retrieval_model | `true` / `false` | 是否启用重排序 |
| `reranking_mode` | retrieval_model | `reranking_model` / `weighted_score` | 重排序模式 |
| `top_k` | retrieval_model | 整数，默认 `4` | 召回条数 |
| `score_threshold_enabled` | retrieval_model | `true` / `false` | 是否启用分数阈值过滤 |
| `score_threshold` | retrieval_model | 0.0 ~ 1.0 | 最低分数阈值 |
| `metadata_filtering_mode` | retrieve_config | `disabled` / `manual` / `automatic` | 元数据过滤模式 |
| `summary_index_setting.enable` | Dataset | `true` / `false` | 是否为 Segment 生成 LLM 摘要并索引 |
| `is_multimodal` | Dataset | `true` / `false` | 是否支持图片检索 |
| `RETRIEVAL_SERVICE_EXECUTORS` | dify_config (env) | 整数，默认参见配置 | 检索并发线程数 |
