# 配置与使用

[返回主页](../README.md) · [架构说明](architecture.md)

## 模型连接

模型列表由 [config/config.json](../config/config.json) 的 `models` 定义。界面中的模型名称必须与模型服务提供的名称一致。

### Ollama

`SMARTCHAT_API_ENDPOINT` 以 `/api/chat` 结尾，例如 `http://localhost:11434/api/chat`。当前工厂通过端点中是否包含 `ollama`，或端口是否为 `11434`、`1314` 来识别 Ollama；使用其他端口时需要注意该判断逻辑。

在模型服务端准备与配置一致的模型，例如：

```powershell
ollama pull qwen2.5:3b
```

模型名仅作为仓库配置示例，具体可用模型以所用服务为准。

### OpenAI 兼容接口

在 `.env` 中设置接口基础地址和 API Key，例如：

```dotenv
SMARTCHAT_API_ENDPOINT=https://api.openai.com/v1
SMARTCHAT_OPENAI_API_KEY=你的APIKey
```

同时修改 `config/config.json` 中的 `models`，使界面选项对应服务支持的模型。代码也接受 `OPENAI_API_KEY`；同时设置时优先使用 `SMARTCHAT_OPENAI_API_KEY`。请使用独立的配置环境，避免与 Ollama 连接设置混用。

相关实现：[smart_chat/llms/factory.py](../smart_chat/llms/factory.py)。

## 环境变量

| 变量 | 用途 |
| --- | --- |
| `CHAINLIT_AUTH_SECRET` | Chainlit 身份验证所需的签名密钥 |
| `SMARTCHAT_USER`、`SMARTCHAT_PASSWORD` | 登录账号与密码 |
| `SMARTCHAT_API_ENDPOINT` | 聊天模型接口地址，覆盖 JSON 配置 |
| `SMARTCHAT_API_TIMEOUT` | 模型请求超时，单位秒 |
| `SMARTCHAT_OPENAI_API_KEY` | OpenAI 兼容接口的 API Key |
| `SMARTCHAT_EMBEDDING_MODEL_NAME` | 嵌入模型名称，默认配置使用 `BAAI/bge-small-zh` |
| `SMARTCHAT_EMBEDDING_MODEL_PATH` | 已下载的本地嵌入模型目录 |
| `SMARTCHAT_CHROMA_DIR` | 向量库目录，默认 `data/chroma_db` |
| `SMARTCHAT_SEARCH_TIMEOUT` | 搜索请求超时，单位秒 |
| `POPPLER_PATH` | Windows 上 Poppler 可执行文件目录 |
| `HF_ENDPOINT` | Hugging Face 模型下载端点 |

服务从项目根目录启动，并读取 `.env`。具体覆盖规则见 [smart_chat/core/config.py](../smart_chat/core/config.py)。

## 文档与图片

可处理 PDF、DOCX、TXT、Markdown、CSV 和图片。文本型 PDF 可使用 PyPDF2 提取文本；扫描版 PDF 的渲染需要 Poppler 和 pdf2image。图片识别还需要可访问的视觉模型服务。

视觉模型使用 `config/config.json` 的 `document_processing.vision_model` 与 `document_processing.api_endpoint`，例如：

```json
{
  "document_processing": {
    "vision_model": "granite3.2-vision:latest",
    "api_endpoint": "http://localhost:11434/api/generate"
  }
}
```

该配置应合并到现有 JSON 中。这里的视觉调用使用 Ollama `/api/generate` 格式，不会自动跟随聊天接口切换。旧式 `.doc` 文件建议先转换为 `.docx`。

启用「上传文件写入知识库」后，解析文本会被切分并写入向量库；未启用时，文档文本用于当前会话的上下文。较长文档和扫描页的处理耗时取决于文件大小、模型及设备。

## 界面设置

| 设置 | 行为 |
| --- | --- |
| 模型、Temperature | 选择模型并调整生成参数 |
| 启用智能体 | 使用 ReAct Agent 调用已注册工具 |
| 显示思维链（CoT） | 控制 Agent 执行步骤在 Chainlit 中的显示 |
| 上传文件写入知识库 | 控制是否将文档文本持久化到向量库 |
| 清空知识库、清空历史记录 | 清除对应本地数据，使用时按界面提示确认 |

「显示思维链」是当前界面的设置名称，展示的是 Agent 执行过程中可见的步骤，不代表模型内部推理的完整记录。

## 两类知识来源

- 文档向量库：保存上传文档的文本片段，由 `document_retriever` 检索。
- 网站链接配置：[config/knowledge_base.json](../config/knowledge_base.json) 保存分类、关键词和链接，由 `query_knowledge_base` 匹配，再通过 `fetch_webpage` 获取正文。

网站链接配置不等同于已经下载或验证过的知识内容；搜索与网页抓取需要网络，结果取决于网站响应。

## 本地数据

| 路径 | 内容 |
| --- | --- |
| `data/chat_history.db` | SQLite 会话历史 |
| `data/chroma_db/` | 默认向量数据库目录 |
| `public/uploads/` | 持久化附件 |
| `temp/` | 文档处理临时文件 |

上述运行数据及 `.env` 默认由 Git 忽略。聊天模型、视觉模型及网页工具使用的外部服务取决于实际配置。

## 常见问题

**无法登录或提示缺少认证密钥**：确认 `.env` 中的账号、密码与 `CHAINLIT_AUTH_SECRET` 已填写，并从项目根目录启动。密钥可使用 `chainlit create-secret` 生成，说明见 [Chainlit 身份验证文档](https://docs.chainlit.io/authentication/overview)。

**模型连接失败**：检查服务是否启动、模型是否已准备，以及接口端口。仓库旧配置中的 `1314` 是自定义端口，Ollama 常见本地端口为 `11434`。

**向量库初始化较慢或失败**：首次会话会预热向量库，可能需要下载嵌入模型。检查模型下载网络，或通过 `SMARTCHAT_EMBEDDING_MODEL_PATH` 指向本地模型目录。

**扫描版 PDF 或图片识别失败**：检查 Poppler、视觉模型名称及 `document_processing.api_endpoint`。纯文本模型不能替代视觉服务。

**依赖安装失败**：在独立虚拟环境中安装 [requirements.txt](../requirements.txt)。其中包含固定版本和版本范围，实际安装结果受 Python 与依赖解析影响；排查时保留安装错误信息。
