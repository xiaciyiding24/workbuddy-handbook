# 离线运行问题处理：依赖、权限与模型加载

> **用途**：处理「无网络环境下完整运行」时最常见的三类阻塞——依赖装不上、权限被拒、模型加载失败，并给出诊断顺序与兜底方案。
> **前置**：先按 `13` §3.1 六项闭环清单确认准备工作，再按本文件逐项排查。

---

## 1. 诊断总顺序

```text
① 闭环清单缺项？→ 回到 13 §3.1 补齐（模型/权重/索引/依赖）
② Python 依赖能 import？→ §2
③ 本地服务能监听端口？→ §3
④ 模型能加载与推理？→ §4
⑤ 索引能加载与召回？→ §5
⑥ 检索质量不达标？→ 转 17 §2
⑦ 仍失败 → 收集日志按 16 §4 的最小用例复现
```

排查原则：**一次只改一个变量**，改完立即重跑最小用例；不要同时换模型、换端口、重建索引，否则无法定位根因。

## 2. 依赖问题

### 2.1 离线安装 Python 依赖

无网络时不能 `pip install <pkg>` 在线拉取，须预先准备 wheel：

```bash
# 联网机器上，按目标环境（Python 版本 / Windows 架构）下载 wheel
pip download faiss-cpu numpy rank_bm25 requests sentence-transformers \
    -d ./wheels --platform win_amd64 --python-version 3.11 --only-binary=:all:

# 把 wheels 目录整体拷贝到离线机器，再离线安装
pip install --no-index --find-links=./wheels faiss-cpu numpy rank_bm25 requests sentence-transformers
```

- **版本对齐**：下载 wheel 时的 `--python-version` 与 `--platform` 必须与离线机器一致（32/64 位、CPython 版本）。
- **依赖树要全**：`sentence-transformers` 依赖 `torch`、`transformers`、`huggingface-hub`；`pip download` 默认会递归下载，确认 wheels 目录包含全部 `.whl`。
- **更省事的办法**：在联网机器用 `conda create --offline` 或 `venv` 打包整个环境目录，离线机器直接解压使用。
- **无 pip 可用**：用便携版 Python（如 WinPython）连同 site-packages 一起拷贝。

### 2.2 常见 import 报错

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `ModuleNotFoundError: faiss` | 未装或架构不匹配 | 确认 wheel 是 `win_amd64` / 对应平台，重装 |
| `ImportError: DLL load failed`（Windows） | 缺 VC++ 运行库 | 联网机器下载 `vc_redist.x64.exe` 离线安装 |
| `torch` 与 CUDA 版本冲突 | 装了 GPU 版但无显卡 | 离线下载 CPU 版 torch wheel（`--index-url` 对应 CPU 源）重装 |
| `huggingface_hub` 尝试联网 | 未设 `local_files_only=True` | 在 `SentenceTransformer(...)` 加该参数；确认模型路径存在 |

### 2.3 完全无 Python 的兜底

若离线机器无法部署 Python，可退化为「纯 llama.cpp 服务 + 手工检索」：

- 用 `llama-server` 提供生成接口（`14` §3.2）。
- 检索退化为按 `SKILL.md` §5.1 意图路由表人工打开对应 `references/*.md`，把相关段落粘进提示词。
- 此路径不满足「完整 RAG」，但能保证「无网络可问答」，作为最后兜底。

## 3. 权限问题

### 3.1 端口与防火墙

- 服务只绑 `127.0.0.1`，不绑 `0.0.0.0`。若误绑外网地址，立即改回。
- Windows Defender 防火墙首次可能拦截本地服务：在「允许应用通过防火墙」中放行 `ollama.exe` / `llama-server.exe` 的**专用网络**；不要开放公用网络。
- 端口被占用：改服务端口（如 Ollama 用 `OLLAMA_HOST=127.0.0.1:11435`），并同步改 `offline_rag.py` 的 `LLM_BASE`。
- 低于 1024 的端口可能需要管理员权限；保持默认端口（11434/8080）即可，无需提权。

### 3.2 文件读写权限

| 位置 | 需要的权限 | 常见错误 | 处理 |
| --- | --- | --- | --- |
| `kb/index/`、`kb/chunks/` | 建库时写、运行时读 | `PermissionError` | 确认当前用户对 Skill 目录有写权限；不要放在 `C:\Program Files` 等受限目录 |
| `kb/models/` | 读 | 模型加载失败 | 确认权重文件未设为只读隐藏 |
| 技能目录整体 | 读 | 解析不到事实源 | 若从压缩包解压，检查是否完整解压（含 `references/`） |

- 建议把 Skill 放在用户目录（如 `D:\claude 开发\skill of me\` 或 `%USERPROFILE%` 下），避免系统目录的 UAC 虚拟化写入问题。
- 只读介质（光盘、只读共享）无法建索引；必须先复制到可写磁盘完成 `build_kb.py`。

### 3.3 企业隔离环境

- 有些单位禁止任何监听端口，此时用 llama.cpp 的进程内调用或 Unix Socket（Windows 用命名管道）替代 HTTP，见 `14` §2。
- 禁止 `pip`/`conda` 时，走 §2.1 的 wheel 离线安装或 §2.3 兜底。
- 不要为了绕过限制而提权或关闭安全软件；按单位流程申请白名单。

## 4. 模型加载问题

### 4.1 模型未就绪

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `/api/tags` 返回空或模型名不对 | 断网前未 `ollama pull` | 联网阶段预拉取：`ollama pull qwen2.5:7b-instruct`；确认 `ollama list` 有该模型 |
| 加载时报「model not found」 | `LLM_MODEL` 名与本地不一致 | 用 `ollama list` 输出的名字原样填写，注意大小写与 tag |
| llama.cpp 打不开 GGUF | 路径错或文件不完整 | 核对 `-m` 路径；重新下载 GGUF 并校验大小 |
| 嵌入模型加载失败 | 未下载到 `kb/models/` | 联网下载 `bge-small-zh-v1.5` 到该目录；确认 `local_files_only=True` |

### 4.2 资源不足

- **内存不足 / 进程被杀**：换更小模型（3B Q4）或量化等级更低的 GGUF（Q4 → Q3）；关闭其他占内存程序。
- **显存不足（vLLM/GPU）**：降低 `--dtype`（half → bfloat16 视显卡）、减小 `--max-model-len`、换小模型。
- **ctx 超限**：把 `--ctx-size` 调到 8192，减少 `TOP_K_FINAL`，或截断分块文本。

### 4.3 服务未启动 / 超时

```bash
# 检查服务是否在监听
curl -s http://127.0.0.1:11434/api/tags     # Ollama
# Windows 下查端口
netstat -ano | findstr :11434
```

- 服务未启动：前台运行 `ollama serve` 观察日志；确认退出后不要再发请求。
- 请求超时：`offline_rag.py` 中 `timeout=120`；CPU 推理慢属正常，可调到 `300`。若一直超时，检查是否模型过大或机器负载过高。
- 首次加载慢：模型权重首次装载需数十秒，属正常；加载后常驻，后续请求会快很多。

### 4.4 输出异常

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `finish_reason == "length"` | `max_tokens` 太小或上下文过长 | 调大 `max_tokens` 到 1024；减少 `TOP_K_FINAL` |
| 答案乱码 / 中文不通顺 | 模型中文能力弱 | 换中文模型（Qwen、ChatGLM 系列） |
| 答案重复啰嗦 | 温度/重复惩罚不当 | 加 `repeat_penalty=1.1`，保持 `temperature=0.1` |
| 答案编造手册外内容 | system 约束不足或阈值过低 | 转 `17` §2.2、§2.3 |
| 【来源】缺失 | 后处理未生效 | 检查 `postprocess()` 是否被调用；确认 `meta.json` 存在 |

## 5. 索引问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `faiss.index` 读取失败 | 文件缺失/损坏或维度不符 | 重新运行 `build_kb.py`；确认 `embedding_dim` 与模型一致 |
| 索引过期警告 | 事实源被修改 | 重新 `build_kb.py`；不要在过期索引上评估准确性 |
| 检索结果为空 | `SIM_THRESHOLD` 过高或 BM25 未命中 | 降到 `0.25` 试；确认 `bm25.pkl` 已加载 |
| 精确术语（错误码/端口）召回不到 | BM25 未生效 | 确认 `bm25.pkl` 存在；中文按字符切分是否有效 |

## 6. 最小复现与反馈

排查无果时，用 `16` §4 的三条命令做最小复现，并收集以下信息：

- 操作系统与架构（Windows 11 x64 / Ubuntu 22.04 等）、Python 版本。
- 本地模型服务名称、版本、模型名、量化等级、端口。
- `kb/manifest.json` 内容（隐去敏感路径）。
- 报错原文（完整 traceback）、发生环节（建库 / 检索 / 生成）。
- 已尝试的排查步骤与结果。

反馈前检查日志与配置中是否包含个人信息或内部路径，必要时脱敏（沿用手册对反馈材料的要求）。
