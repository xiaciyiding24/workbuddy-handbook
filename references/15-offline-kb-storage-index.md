# 离线知识库：存储与索引方案

> **用途**：定义离线 RAG 环节①②的落地方式——把本 Skill 的事实源（`SKILL.md`、`references/`、`templates/`、`SOURCE.md`）变成可断网检索的本地索引。
> **前置**：先读 `13-offline-rag-architecture.md` §4 的目录约定；嵌入接口规范见 `14-local-model-interface.md` §2.2。

---

## 1. 设计目标

- **纯本地**：索引、元数据、嵌入权重全部落在磁盘，运行时零网络请求。
- **可校验**：`manifest.json` 记录文件哈希与块数，能检测事实源变更与索引过期。
- **可重建**：删除 `kb/index/` 后可由 `build_kb.py` 从事实源完整重建，结果一致。
- **可溯源**：每个分块携带来源文件、章节号、印刷页码，回答时可直接引用。
- **低资源**：默认配置在 8 GB 内存的 CPU 机器上可完成建库与检索。

## 2. 目录结构

```text
kb/
├── manifest.json               # 索引清单（版本、哈希、块数、构建时间、模型名）
├── chunks/
│   └── chunks.jsonl            # 一行一个分块：text + metadata
├── index/
│   ├── faiss.index             # 向量索引（L2 归一化 + 内积）
│   ├── bm25.pkl                # BM25 词法索引
│   └── meta.json               # chunk_id → 来源/章节/页码映射
└── models/
    └── bge-small-zh-v1.5/      # 本地嵌入模型权重（预先下载）
```

`manifest.json` 示例：

```json
{
  "kb_version": "1.1.0",
  "built_at": "2026-12-11T00:00:00",
  "embedding_model": "bge-small-zh-v1.5",
  "embedding_dim": 512,
  "chunk_count": 1842,
  "source_files": [
    {"path": "SKILL.md", "sha256": "..."},
    {"path": "references/02-task-workflow.md", "sha256": "..."}
  ]
}
```

> 检索启动时先比对 `source_files` 的哈希：若有变化，提示「索引可能过期，请重新运行 `build_kb.py`」，不要用旧索引回答新问题。

## 3. 环节①：文档解析

### 3.1 Markdown 事实源（主要路径）

本包的 `references/*.md` 是结构化 Markdown，按标题层级切分即可，无需 OCR。

- 用 `markdown-it-py` 或正则识别 `#`～`####` 标题，建立章节树。
- 每个段落归属其最近的上级标题，形成 `章节路径`，如 `第 4 章 > 4.2 新建任务的四种方式`。
- 提取行内出现的印刷页码标记（如「印刷页 31」「印刷 33」）写入元数据。
- 灰底示例指令（`text` 代码块）整块保留，不拆解、不改写，作为独立分块类型 `example`。

解析后每条「干净文本段」的结构：

```json
{
  "text": "新建任务有四种起步方式：……",
  "metadata": {
    "source_file": "references/02-task-workflow.md",
    "heading_path": "第 4 章 > 4.2 节",
    "print_page": 31,
    "pdf_page": 32,
    "block_type": "body",
    "heading_level": 2
  }
}
```

### 3.2 PDF 原件（可选路径）

若用户手上有手册 PDF 原件需要解析：

- 离线工具：`pymupdf`（`fitz`）或 `pdfplumber`，均支持纯本地文本提取。
- 按页提取文本，页码直接来自 PDF，印刷页码 = PDF 页码 − 1。
- 截图中的文字未被 OCR（`00-handbook-map.md` §8.3 已说明），遇到按钮位置问题仍按「以实际界面为准」处理，不要从图片编造细节。
- 低文本页（封面、过渡页）跳过或标记为 `low_info`，避免污染索引。

## 4. 环节②：分块策略

| 项目 | 默认值 | 说明 |
| --- | --- | --- |
| 块大小 | 500～800 token | 中文约 300～500 字；太小说理不完整，太大稀释相关性 |
| 重叠 | 80～120 token | 防止答案跨块被切断 |
| 切分边界 | 优先标题/段落 | 不跨一级标题切块；表格与示例指令整块保留 |
| 最小块 | 100 token | 过短块并入相邻块 |
| 块类型 | `body` / `example` / `table` / `appendix` | 用于检索加权与提示词拼装 |

- **逐字示例指令**：`references/11-prompt-library.md` 中的灰底指令必须整块索引，禁止切分或改写（`SKILL.md` §2 硬规则）。
- **表格**：Markdown 表格整块保留为 `table`，检索时表格块权重可略降（数值易过时）。
- **元数据随块存储**：每个分块的 `metadata` 原样写入 `chunks.jsonl` 与 `meta.json`，保证回答能标【来源】。

## 5. 嵌入模型与向量化

### 5.1 模型选择

| 模型 | 维度 | 特点 | 适用 |
| --- | --- | --- | --- |
| `bge-small-zh-v1.5` | 512 | 体积小（~100 MB）、速度快、中文效果好 | 默认推荐，CPU 友好 |
| `bge-m3` | 1024 | 多语言、长文本、精度更高 | 内存/算力充足时 |
| `all-MiniLM-L6-v2` | 384 | 英文为主、极快 | 仅英文内容 |

- 模型权重离线下载到 `kb/models/`，运行时用本地路径加载（如 `sentence-transformers` 的 `local_files_only=True`）。
- **建库与检索必须同一模型**；换模型需重建索引并更新 `manifest.json` 的 `embedding_model` / `embedding_dim`。

### 5.2 向量化要点

- 对每个分块的 `text` 生成向量，做 L2 归一化。
- FAISS 用 `IndexFlatIP`（内积）计算余弦相似度；数据量很小（本包约几千块），精确检索足够快，无需近似索引。
- 批量编码（`encode(texts, batch_size=32)`）避免逐条调用开销。

## 6. 索引方案

### 6.1 向量索引（语义召回）

- 首选 `faiss-cpu`，纯 CPU、无 GPU 依赖，离线 wheel 易获取（见 `18` §2.1）。
- 索引类型：`faiss.IndexFlatIP(dim)` → `faiss.write_index(index, "kb/index/faiss.index")`。
- 加载：`index = faiss.read_index("kb/index/faiss.index")`，常驻内存，避免每次提问重读。

### 6.2 词法索引（BM25 召回）

- 用 `rank_bm25` 建 `BM25Okapi`，对分块文本按中文字符/词切分后建索引。
- 持久化到 `kb/index/bm25.pkl`（`pickle.dump`）。
- 作用：补足向量检索对**精确术语**（错误码 `4100`、端口 `11434`、按钮名「产物」）的召回短板。

### 6.3 混合检索

- 分别取向量 Top-20 与 BM25 Top-20。
- 用倒数排名融合（RRF）合并：`score = Σ 1/(k + rank_i)`，`k` 取 60。
- 融合后取 Top-5 送入生成环节；低于阈值的候选丢弃（见 `17` §2.3 置信度阈值）。

### 6.4 备选：Chroma

若希望元数据过滤更方便，可用 `chromadb` 的本地持久化模式：

```python
import chromadb
client = chromadb.PersistentClient(path="kb/chroma")
```

- 同样纯本地、无需服务进程；但依赖更重（含 SQLite、ONNX 运行时），资源受限时优先 FAISS + BM25。

## 7. 元数据与来源定位

`kb/index/meta.json` 的结构：

```json
{
  "0": {
    "source_file": "references/10-appendices.md",
    "heading_path": "附录 C > C.1 常见错误码",
    "print_page": 274,
    "pdf_page": 275,
    "block_type": "table",
    "chunk_id": 0
  }
}
```

- 检索返回 `chunk_id` → 查 `meta.json` → 得到「第 X 章 X.X 节（印刷页 N）」填入答案【来源】。
- 页码换算：`pdf_page = print_page + 1`；末页无印刷页码时只写「PDF 页 289」。
- 同一问题跨多个来源时，列出全部命中的章节与页码，不合并成模糊描述。

## 8. 索引构建与更新流程

```text
1. 扫描事实源 → 计算 sha256 → 与 manifest 比对
2. 变化文件 → 重新解析 → 生成分块
3. 分块 → 本地嵌入模型编码 → 写入 faiss.index
4. 分块 → BM25 建索引 → 写入 bm25.pkl
5. 写 chunks.jsonl / meta.json / manifest.json
6. 冒烟测试：用 10 个标准问题验证召回（见 §9）
```

- **增量更新**：只重建变化文件的分块，其余复用；简单起见，本包默认全量重建（数据量小，几十秒内完成）。
- **幂等性**：同一事实源重复构建应得到相同块数与相同召回结果。

## 9. 验收清单

- [ ] `manifest.json` 的 `chunk_count` 与 `chunks.jsonl` 行数一致。
- [ ] 随机抽 5 个分块，`meta.json` 中来源文件、章节、印刷页码齐全且正确。
- [ ] `faiss.index` 可重新加载，维度与 `embedding_dim` 一致。
- [ ] 10 个标准问题（见 `16` §6 测试用例）的 Top-5 召回至少 8 个命中正确章节。
- [ ] 错误码 `4100`、端口 `11434`、按钮名「产物」等精确术语能被 BM25 召回。
- [ ] 断网状态下加载索引并检索成功。
- [ ] 事实源变更后 `manifest.json` 哈希校验能检出过期。
