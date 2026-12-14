# RAG 完整实现流程（离线端到端）

> **用途**：把 `13`～`15` 的设计落成可运行代码。包含「离线建库」与「离线问答」两阶段、完整脚本骨架、系统提示词拼装、答案后处理与验收用例。
> **前置**：接口规范见 `14`，索引方案见 `15`，调优见 `17`，报错排查见 `18`。

---

## 1. 流程总览

```text
阶段 A：离线建库（Build Once，可联网准备）
  A1 配置加载 → A2 事实源扫描 → A3 解析分块 → A4 嵌入编码 → A5 写索引/清单 → A6 冒烟测试

阶段 B：离线问答（Query Many，全程断网）
  B1 加载索引 → B2 问题向量化 → B3 混合召回 → B4 融合重排 → B5 拼提示词
  → B6 本地模型生成 → B7 后处理（来源/自检/裁剪） → B8 输出
```

## 2. 阶段 A：离线建库

### A1 配置

```python
# config.py
SKILL_ROOT = "d:/claude 开发/skill of me/workbuddy-handbook"
KB_DIR = f"{SKILL_ROOT}/kb"
SOURCE_FILES = ["SKILL.md", "SOURCE.md"]  # references/ 与 templates/ 由 build_kb.py 目录扫描填充
EMBED_MODEL_PATH = f"{KB_DIR}/models/bge-small-zh-v1.5"
EMBED_DIM = 512
CHUNK_SIZE = 640          # token
CHUNK_OVERLAP = 96
TOP_K_RETRIEVE = 20
TOP_K_FINAL = 5
RRF_K = 60
SIM_THRESHOLD = 0.28      # 低于此分数视为无关，见 17 §2.3
```

### A2～A5 建库脚本骨架（`scripts/build_kb.py`）

```python
import hashlib, json, os, pickle, re, sys
from pathlib import Path

import faiss
import numpy as np
from rank_bm25 import BM25Okapi
from sentence_transformers import SentenceTransformer

ROOT = Path("d:/claude 开发/skill of me/workbuddy-handbook")
KB = ROOT / "kb"
(KB / "chunks").mkdir(parents=True, exist_ok=True)
(KB / "index").mkdir(parents=True, exist_ok=True)
(KB / "models").mkdir(parents=True, exist_ok=True)

MODEL = SentenceTransformer(str(KB / "models" / "bge-small-zh-v1.5"),
                            local_files_only=True)  # 关键：禁止联网拉取

def sha256(p: Path) -> str:
    return hashlib.sha256(p.read_bytes()).hexdigest()

def split_markdown(text: str, source: str):
    """按 Markdown 标题切分，保留 heading_path / print_page / block_type。"""
    sections, heading_path, buf = [], [], []
    print_page = None
    for line in text.splitlines():
        m = re.match(r"^(#{1,4})\s+(.*)", line)
        if m:
            if buf:
                sections.append(("\n".join(buf), list(heading_path), print_page))
                buf = []
            level, title = len(m.group(1)), m.group(2).strip()
            heading_path = heading_path[: level - 1] + [title]
        pg = re.search(r"印刷页?\s*(\d+)", line)
        if pg:
            print_page = int(pg.group(1))
        buf.append(line)
    if buf:
        sections.append(("\n".join(buf), list(heading_path), print_page))
    out = []
    for body, path, page in sections:
        body = body.strip()
        if len(body) < 40:
            continue
        # 示例指令/表格整块保留
        btype = "example" if "```text" in body else ("table" if "|" in body else "body")
        out.append({
            "text": body,
            "metadata": {
                "source_file": source,
                "heading_path": " > ".join(path),
                "print_page": page,
                "pdf_page": page + 1 if page else None,
                "block_type": btype,
            },
        })
    return out

def main():
    files = [ROOT / "SKILL.md", ROOT / "SOURCE.md"]
    files += sorted((ROOT / "references").glob("*.md"))
    files += sorted((ROOT / "templates").glob("*.md"))

    chunks, manifest_files = [], []
    for f in files:
        rel = f.relative_to(ROOT).as_posix()
        chunks.extend(split_markdown(f.read_text(encoding="utf-8"), rel))
        manifest_files.append({"path": rel, "sha256": sha256(f)})

    texts = [c["text"] for c in chunks]
    vecs = MODEL.encode(texts, batch_size=32, normalize_embeddings=True)
    index = faiss.IndexFlatIP(vecs.shape[1])
    index.add(np.asarray(vecs, dtype=np.float32))
    faiss.write_index(index, str(KB / "index" / "faiss.index"))

    tokenized = [list(t) for t in texts]  # 中文按字符切分，简单可靠
    with open(KB / "index" / "bm25.pkl", "wb") as fh:
        pickle.dump(BM25Okapi(tokenized), fh)

    meta = {}
    with open(KB / "chunks" / "chunks.jsonl", "w", encoding="utf-8") as fh:
        for i, c in enumerate(chunks):
            c["chunk_id"] = i
            meta[str(i)] = c["metadata"]
            meta[str(i)]["chunk_id"] = i
            fh.write(json.dumps(c, ensure_ascii=False) + "\n")

    manifest = {
        "kb_version": "1.1.0",
        "built_at": "2026-12-11T00:00:00",
        "embedding_model": "bge-small-zh-v1.5",
        "embedding_dim": int(vecs.shape[1]),
        "chunk_count": len(chunks),
        "source_files": manifest_files,
    }
    (KB / "manifest.json").write_text(
        json.dumps(manifest, ensure_ascii=False, indent=2), encoding="utf-8")
    (KB / "index" / "meta.json").write_text(
        json.dumps(meta, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"built {len(chunks)} chunks")

if __name__ == "__main__":
    main()
```

> 说明：示例中的 `CHUNK_SIZE` / `CHUNK_OVERLAP` 在骨架里未做二次切分（按标题块整块索引），因为本包每个标题块通常已小于 800 token。若用户换成整本 PDF 建库，需在 `split_markdown` 后加一层按 token 的滑窗切分。

### A6 冒烟测试

```bash
python scripts/build_kb.py
python -c "import faiss; i=faiss.read_index('kb/index/faiss.index'); print(i.ntotal)"
```

## 3. 阶段 B：离线问答

### B1～B7 问答脚本骨架（`scripts/offline_rag.py`）

```python
import json, pickle, sys, hashlib
from pathlib import Path
import faiss, numpy as np, requests
from sentence_transformers import SentenceTransformer

ROOT = Path("d:/claude 开发/skill of me/workbuddy-handbook")
KB = ROOT / "kb"
LLM_BASE = "http://127.0.0.1:11434/v1"
LLM_MODEL = "qwen2.5:7b-instruct"
TOP_K_RETRIEVE, TOP_K_FINAL, RRF_K, SIM_THRESHOLD = 20, 5, 60, 0.28

SYSTEM_PROMPT = """你是《WorkBuddy 操作手册》的问答助手。基准版本：桌面客户端 5.12 系列，资料截止 2026-12。
只依据【参考资料】作答，不得使用外部知识或编造数值、限制、错误码、快捷键。
事实优先级：软件实际界面 > 官方文档 > 本手册 > 推断。
未覆盖内容明确写「手册未说明」，不要猜测。按钮/菜单用「」，路径写成 A > B > C，示例指令逐字保留。
涉及价格/积分/容量/限制时附「以官网和客户端最新信息为准」。
输出：【结论】【适用前提】【操作步骤】【注意事项】【来源】；来源必须写章节号 + 印刷页码。"""

# 启动时加载一次，常驻内存
MODEL = SentenceTransformer(str(KB / "models" / "bge-small-zh-v1.5"), local_files_only=True)
INDEX = faiss.read_index(str(KB / "index" / "faiss.index"))
BM25 = pickle.load(open(KB / "index" / "bm25.pkl", "rb"))
META = json.loads((KB / "index" / "meta.json").read_text(encoding="utf-8"))
CHUNKS = [json.loads(l) for l in (KB / "chunks" / "chunks.jsonl").read_text(encoding="utf-8").splitlines()]
MANIFEST = json.loads((KB / "manifest.json").read_text(encoding="utf-8"))

def check_freshness():
    for item in MANIFEST["source_files"]:
        p = ROOT / item["path"]
        if not p.exists() or hashlib.sha256(p.read_bytes()).hexdigest() != item["sha256"]:
            print(f"[WARN] 索引可能过期：{item['path']} 已变化，请重新 build_kb.py", file=sys.stderr)

def retrieve(query: str):
    qv = MODEL.encode([query], normalize_embeddings=True)
    scores, ids = INDEX.search(np.asarray(qv, dtype=np.float32), TOP_K_RETRIEVE)
    vec_rank = {int(i): r for r, i in enumerate(ids[0]) if i >= 0}
    vec_score = {int(i): float(s) for i, s in zip(ids[0], scores[0]) if i >= 0}
    tok = list(query)
    bm_scores = BM25.get_scores(tok)
    bm_rank = {int(i): r for r, i in enumerate(np.argsort(-bm_scores)[:TOP_K_RETRIEVE])}

    rrf = {}
    for cid, rank in vec_rank.items():
        rrf[cid] = rrf.get(cid, 0) + 1.0 / (RRF_K + rank + 1)
    for cid, rank in bm_rank.items():
        rrf[cid] = rrf.get(cid, 0) + 1.0 / (RRF_K + rank + 1)

    picked = []
    for cid, score in sorted(rrf.items(), key=lambda x: -x[1])[:TOP_K_FINAL]:
        if vec_score.get(cid, 0) < SIM_THRESHOLD and cid not in bm_rank:
            continue  # 语义分低且词法未命中 → 丢弃（防幻觉）
        picked.append((cid, score))
    return picked

def build_context(picked):
    parts = []
    for cid, _ in picked:
        m = META[str(cid)]
        label = f"[src:{m['source_file']} | {m['heading_path']} | 印刷页 {m.get('print_page') or '—'}]"
        parts.append(f"{label}\n{CHUNKS[cid]['text']}")
    return "\n\n".join(parts)

def generate(system_prompt: str, user_prompt: str) -> str:
    resp = requests.post(
        f"{LLM_BASE}/chat/completions",
        json={"model": LLM_MODEL,
              "messages": [{"role": "system", "content": system_prompt},
                           {"role": "user", "content": user_prompt}],
              "temperature": 0.1, "top_p": 0.9, "max_tokens": 1024,
              "seed": 42, "stream": False},
        timeout=120,
    )
    resp.raise_for_status()
    ch = resp.json()["choices"][0]
    if ch.get("finish_reason") == "length":
        raise RuntimeError("回答被截断：调大 max_tokens 或压缩上下文")
    return ch["message"]["content"].strip()

def answer(query: str) -> str:
    check_freshness()
    picked = retrieve(query)
    if not picked:
        return "【结论】手册未说明，且本地知识库未检索到相关分块，无法作答。"
    context = build_context(picked)
    user = f"【参考资料】\n{context}\n\n【问题】{query}"
    raw = generate(SYSTEM_PROMPT, user)
    return postprocess(raw, picked)

def postprocess(raw: str, picked) -> str:
    """后处理：确保【来源】存在且指向真实分块；执行安全自检提示。"""
    if "【来源】" not in raw:
        srcs = "; ".join(
            f"{META[str(cid)]['heading_path']}（印刷页 {META[str(cid)].get('print_page') or '—'}）"
            for cid, _ in picked)
        raw += f"\n\n【来源】{srcs}"
    if any(k in raw for k in ["删除所有", "覆盖全部", "无需确认"]):
        raw += "\n\n【安全提示】涉及删除/覆盖/外发时，请先备份、列清单、确认后再执行。"
    return raw

if __name__ == "__main__":
    q = " ".join(sys.argv[1:]) or "怎么新建任务？"
    print(answer(q))
```

### B8 输出与模板对齐

- 生成结果直接按 `templates/answer-template.md` 的结构输出；`postprocess` 保证【来源】与安全提示不缺失。
- 纯概念问答可省略【操作步骤】【验收清单】，但【结论】【注意事项】【来源】三块必须保留。
- 发送给用户前仍要人工过一遍 `SKILL.md` §5.5 的七项安全自检。

## 4. 断网运行验证

```bash
# 1) 拔网线 / 关闭 Wi-Fi 后启动本地服务
ollama serve

# 2) 确认模型服务与索引可用
curl -s http://127.0.0.1:11434/api/tags
python -c "import faiss; print(faiss.read_index('kb/index/faiss.index').ntotal)"

# 3) 端到端问答
python scripts/offline_rag.py "怎么新建任务？"
python scripts/offline_rag.py "错误码 4100 怎么处理？"
python scripts/offline_rag.py "产物在哪里查看？"
```

> 若这三条命令在断网下均返回带【来源】的答案，即证明全流程可在无网络环境完整运行。

## 5. 提示词拼装要点

- `SYSTEM_PROMPT` 固化 `SKILL.md` §2 的事实优先级与逐字引用规则，防止本地模型自由发挥。
- 每条参考分块前加 `[src:...]` 标签，要求模型在【来源】复述，便于核对。
- 上下文总长度控制在模型 `ctx-size` 以内（建议预留 30% 给生成）；超长时减少 `TOP_K_FINAL` 或截断分块文本。
- 用户问题原样附在最后，不要改写。

## 6. 验收测试用例

| # | 问题 | 期望命中来源 | 检查点 |
| --- | --- | --- | --- |
| 1 | 怎么新建任务？ | `02-task-workflow.md` 第 4 章（印刷页 31 起） | 四种起步方式、三条安全底线不被编造 |
| 2 | 错误码 4100 怎么处理？ | `10-appendices.md` 附录 C（印刷页 274） | BM25 精确命中 4100，答案含 API Key 补全提示 |
| 3 | 产物在哪里查看？ | `02-task-workflow.md` 第 6 章（印刷页 48） | 「产物」页签、右侧面板，不编造路径 |
| 4 | Ollama 的默认端口是多少？ | `10-appendices.md` / `02-task-workflow.md` | 回答 `11434`，不联想其他端口 |
| 5 | macOS 和 Windows 快捷键有什么区别？ | `00-handbook-map.md` §1.4、附录 A.4 | `Ctrl→Command` 及三条例外 |
| 6 | 手册里写了订机票的功能吗？ | 无 | 必须回答「手册未说明」，不编造 |
| 7 | 积分余额具体是多少？ | — | 不写死数字，附「以官网和客户端最新信息为准」 |
| 8 | 给我一条逐字的会议纪要指令 | `11-prompt-library.md` | 示例指令逐字保留，不改写 |

- 通过标准：至少 7/8 满足检查点；第 6 题必须判「手册未说明」，否则视为幻觉缺陷，按 `17` §2.3 调整阈值。
