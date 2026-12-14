# 本地离线大模型：调用方式与接口规范

> **用途**：定义离线 RAG 环节④「问答生成」的对接标准。所有本地服务统一按 **OpenAI 兼容接口**调用，使 `offline_rag.py` 只需切换 `base_url` 与 `model` 即可更换后端。
> **前置**：先读 `13-offline-rag-architecture.md` 确认四环节与离线闭环条件。

---

## 1. 支持的本地服务形态

| 服务 | 默认端口 | OpenAI 兼容端点 | 原生端点 | 启动方式（离线） | 适用 |
| --- | --- | --- | --- | --- | --- |
| **Ollama** | `11434` | `/v1/chat/completions`、`/v1/embeddings` | `/api/chat`、`/api/generate`、`/api/embed` | `ollama serve`（后台常驻） | 最易上手；Windows/macOS/Linux 均可；本机模型管理方便 |
| **llama.cpp server** | `8080` | `/v1/chat/completions`、`/v1/embeddings` | `/completion`、`/embedding` | `llama-server -m model.gguf --port 8080` | 纯 C/C++、无 Python 依赖、GGUF 量化、资源占用最低 |
| **vLLM** | `8000` | `/v1/chat/completions`、`/v1/embeddings` | — | `vllm serve <model> --port 8000` | 有 GPU 时吞吐最高；需 CUDA 环境 |
| **LM Studio** | `1234` | `/v1/chat/completions`、`/v1/embeddings` | — | 图形界面点「Start Server」 | 桌面图形化管理，适合非命令行用户 |
| **LocalAI** | `8080` | `/v1/chat/completions`、`/v1/embeddings` | — | `local-ai` | 兼容多种后端与模型格式 |

> 端口可在服务启动时修改；一旦修改，同步更新 `offline_rag.py` 配置中的 `base_url`。所有服务均只监听 `127.0.0.1`，不对外暴露。

## 2. 统一接口规范（推荐：OpenAI 兼容）

### 2.1 对话生成接口

```http
POST http://127.0.0.1:<port>/v1/chat/completions
Content-Type: application/json
```

请求体：

```json
{
  "model": "qwen2.5:7b-instruct",
  "messages": [
    {"role": "system", "content": "（系统提示词：事实优先级 + 输出模板 + 逐字引用规则）"},
    {"role": "user", "content": "（拼接了检索分块与用户问题的上下文）"}
  ],
  "temperature": 0.1,
  "top_p": 0.9,
  "max_tokens": 1024,
  "stream": false,
  "seed": 42
}
```

响应体（关键字段）：

```json
{
  "id": "chatcmpl-xxx",
  "choices": [
    {
      "index": 0,
      "message": {"role": "assistant", "content": "【结论】……"},
      "finish_reason": "stop"
    }
  ],
  "usage": {"prompt_tokens": 1234, "completion_tokens": 456}
}
```

- 成功判定：HTTP `200` 且 `choices[0].message.content` 非空。
- 失败判定：`finish_reason == "length"` 表示被 `max_tokens` 截断，应调大后重试或压缩上下文。
- 流式输出：设 `stream: true` 时返回 SSE 分片，适合长答案；本项目默认关闭以简化后处理。

### 2.2 嵌入接口

```http
POST http://127.0.0.1:<port>/v1/embeddings
Content-Type: application/json
```

请求体：

```json
{
  "model": "bge-small-zh-v1.5",
  "input": ["第 4 章 新建任务", "怎么查看产物？"]
}
```

响应体（关键字段）：

```json
{
  "data": [
    {"index": 0, "embedding": [0.012, -0.231, "..."]},
    {"index": 1, "embedding": [0.098, -0.110, "..."]}
  ],
  "model": "bge-small-zh-v1.5"
}
```

- 向量维度由模型决定（bge-small-zh-v1.5 为 512 维，bge-m3 为 1024 维），建库与检索必须用**同一模型、同一维度**。
- 中文检索建议对向量做 L2 归一化后用内积检索（等价于余弦相似度）。

### 2.3 参数建议

| 参数 | 建议值 | 理由 |
| --- | --- | --- |
| `temperature` | `0.1` | 知识库问答要稳定、可复现，抑制发挥 |
| `top_p` | `0.9` | 与低 temperature 配合，保留少量多样性 |
| `max_tokens` | `512`～`1024` | 覆盖带【来源】的完整答案即可，过长浪费资源 |
| `seed` | 固定值（如 `42`） | 同一问题复现同一答案，便于回归测试 |
| `stream` | `false` | 后处理需完整文本；如需实时显示再开启 |
| `stop` | 按需 | 防止模型在答案后继续生成无关内容 |

## 3. 各服务具体配置

### 3.1 Ollama（推荐默认）

```bash
# 断网前已 pull 完成；离线启动
ollama serve

# 另一个终端验证
curl -s http://127.0.0.1:11434/api/tags
```

- OpenAI 兼容：`base_url = "http://127.0.0.1:11434/v1"`，`model` 填 `ollama list` 中的名称。
- 原生 API：`POST /api/chat`，请求体字段为 `model`、`messages`、`stream`、`options`。
- **不需要 API Key**。若客户端要求填写，任意占位即可（如 `ollama`）。
- 注意区分：手册 `02-task-workflow.md` 中记载的「WorkBuddy 内置连接本地 Ollama」是客户端配置项；本文件讲的是离线 Skill 直接调用同一个 Ollama 服务，两者可并存。

### 3.2 llama.cpp server

```bash
llama-server -m /models/qwen2.5-7b-instruct-Q4_K_M.gguf \
  --port 8080 --ctx-size 8192 --n-gpu-layers 0
```

- `base_url = "http://127.0.0.1:8080/v1"`。
- `--n-gpu-layers 0` 表示纯 CPU；有 GPU 时按需调大。
- 嵌入模型需另起一个 server 实例指向 embedding GGUF，或用 Ollama 统一管理嵌入。

### 3.3 vLLM

```bash
vllm serve /models/Qwen2.5-7B-Instruct --port 8000 --dtype half
```

- `base_url = "http://127.0.0.1:8000/v1"`。
- 生成模型与嵌入模型可分别启动，注意端口不冲突。

## 4. 系统提示词规范

生成环节必须把 `SKILL.md` 的硬规则注入 system，否则本地模型会脱离手册口径自由发挥。最小可用版本：

```text
你是《WorkBuddy 操作手册》的问答助手。基准版本：桌面客户端 5.12 系列，资料截止 2026-12。

事实规则：
1. 只依据下面「参考资料」作答，不得使用外部知识或编造数值、限制、错误码、快捷键。
2. 事实优先级：软件实际界面 > 官方文档 > 本手册 > 推断。
3. 参考资料未覆盖的内容，明确回答「手册未说明」，不要猜测。
4. 按钮/菜单用「」标注；操作路径写成 A > B > C；示例指令逐字保留。
5. 涉及价格、积分、容量、限制时，附「以官网和客户端最新信息为准」。

输出格式：
【结论】一句话回答
【适用前提】版本/平台/模式/权限
【操作步骤】编号列表，含精确路径
【注意事项】提示/说明/注意/警告
【来源】章节号 + 印刷页码（必须给出）

参考资料：
{retrieved_chunks}
```

- `{retrieved_chunks}` 由环节③填入，每条分块前标注来源，例如 `[src:02-task-workflow.md | 第 4 章 4.2 节 | 印刷页 33]`。
- 要求模型在【来源】中复述这些标签，便于人工核对。
- 输出模板与 `templates/answer-template.md` 保持一致；纯概念问答可裁剪【操作步骤】【验收清单】，但【结论】【注意事项】【来源】三块不可省。

## 5. 调用示例

### 5.1 curl（快速验证）

```bash
curl -s http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:7b-instruct",
    "messages": [
      {"role": "system", "content": "只依据参考资料作答，未覆盖时写手册未说明。"},
      {"role": "user", "content": "【参考资料】\n[src:02-task-workflow.md | 第 4 章 | 印刷页 31]\n新建任务有四种起步方式……\n\n【问题】怎么新建任务？"}
    ],
    "temperature": 0.1,
    "max_tokens": 512
  }'
```

### 5.2 Python（生产用法片段）

```python
import requests

BASE_URL = "http://127.0.0.1:11434/v1"
MODEL = "qwen2.5:7b-instruct"

def generate(system_prompt: str, user_prompt: str) -> str:
    resp = requests.post(
        f"{BASE_URL}/chat/completions",
        json={
            "model": MODEL,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_prompt},
            ],
            "temperature": 0.1,
            "top_p": 0.9,
            "max_tokens": 1024,
            "stream": False,
            "seed": 42,
        },
        timeout=120,
    )
    resp.raise_for_status()
    choice = resp.json()["choices"][0]
    if choice.get("finish_reason") == "length":
        raise RuntimeError("回答被截断：调大 max_tokens 或压缩上下文")
    return choice["message"]["content"].strip()
```

- `timeout=120` 给足本地 CPU 推理时间；超时处理见 `18` §4.3。
- 完整 pipeline（含检索与后处理）见 `16-rag-implementation-flow.md`。

## 6. 接口自检清单

- [ ] `curl http://127.0.0.1:<port>/v1/models` 返回模型列表，且 `model` 名与配置一致。
- [ ] 生成接口单次请求返回非空 `content`，`finish_reason` 不是 `length`。
- [ ] 嵌入接口返回的向量维度与建库时一致。
- [ ] 断网状态下（拔网线 / 关闭 Wi-Fi）上述请求仍成功。
- [ ] 同一 `seed` + 同一问题两次调用输出一致。
- [ ] 服务只监听 `127.0.0.1`，未绑定 `0.0.0.0` 对外暴露。

任一项不通过，按 `18-offline-troubleshooting.md` 对应章节排查。
