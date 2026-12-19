<p align="center">
  <img src="docs/assets/cover.png" alt="SmartChat：聊天、文档与检索" width="100%">
</p>

<h1 align="center">SmartChat</h1>

<p align="center">基于 Chainlit 的聊天与文档问答应用。</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/UI-Chainlit-5468FF?style=flat-square" alt="Chainlit">
  <img src="https://img.shields.io/badge/RAG-ChromaDB-677569?style=flat-square" alt="ChromaDB">
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="docs/usage.md">配置与使用</a> ·
  <a href="docs/architecture.md">架构说明</a>
</p>

SmartChat 使用 LangChain 连接模型和工具，支持上传文档后提问、向量检索与会话历史保存。模型可使用 Ollama 服务或 OpenAI 兼容接口。

## 功能

| 模块 | 能力 |
| --- | --- |
| 聊天 | 模型选择、生成参数设置、流式回复 |
| 文档问答 | PDF、DOCX、文本及图片处理，支持当前会话上下文与持久化检索 |
| RAG | 文本分块、嵌入模型与 ChromaDB 向量存储 |
| Agent | ReAct 工具调用，包含搜索、时间、计算、Python 与文档检索 |
| 网页工具 | 按关键词匹配预设网站链接并抓取正文 |
| 会话 | 登录、SQLite 历史记录及本地附件持久化 |

## 工作方式

```mermaid
flowchart LR
    accTitle: SmartChat 工作方式
    accDescr: 浏览器界面调用模型或 Agent，上传文档进入解析与向量检索流程。
    ui["Chainlit 界面"] <--> app["模型 / Agent"]
    app <--> model["模型服务"]
    app <--> tools["工具与检索"]
    upload["上传文档"] --> index["解析与向量库"]
    index <--> tools
```

详细模块关系见 [架构说明](docs/architecture.md)。

## 快速开始

需要 Python 3.10+，建议使用独立的 Python 3.11 环境。模型服务单独运行；文件识别与向量检索还需要相应模型及依赖。

以下命令使用 Windows PowerShell，后续启动命令均从项目根目录执行。

### 1. 安装

```powershell
git clone https://github.com/Elaine-one/SmartChat.git
cd SmartChat
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

### 2. 配置登录与模型

生成认证密钥，将输出的值填入 `.env`：

```powershell
.\.venv\Scripts\chainlit.exe create-secret
```

编辑 `.env`，设置自己的账号、密码和模型接口。以下为本地 Ollama 连接示例：

```dotenv
CHAINLIT_AUTH_SECRET=填入上一步生成的密钥
SMARTCHAT_USER=你的登录账号
SMARTCHAT_PASSWORD=你的登录密码
SMARTCHAT_API_ENDPOINT=http://localhost:11434/api/chat
SMARTCHAT_EMBEDDING_MODEL_NAME=BAAI/bge-small-zh
SMARTCHAT_CHROMA_DIR=./data/chroma_db
```

启动 Ollama 服务，并准备与 `config/config.json` 中模型列表一致的模型，例如：

```powershell
ollama pull qwen2.5:3b
```

仓库原配置使用自定义端口 `1314`；连接常见本地 Ollama 服务时按实际地址改为 `11434`。OpenAI 兼容接口、视觉模型及本地嵌入模型的配置见 [配置与使用](docs/usage.md)。

### 3. 启动

```powershell
.\.venv\Scripts\chainlit.exe run app.py
```

打开 <http://localhost:8000>，使用 `.env` 中的账号登录。开发时可增加 `-w` 开启文件变更重载。

首次会话会预热向量库，未缓存的嵌入模型可能需要下载。PDF 扫描页和图片识别需额外准备 Poppler、视觉模型及其服务地址。

## 使用

1. 在设置面板中选择已准备好的模型，并调整 Temperature 等选项。
2. 直接发送消息；启用 Agent 后，可由模型选择工具完成任务。
3. 上传文档后提问。需要跨会话检索时，启用「上传文件写入知识库」。
4. 通过历史记录恢复会话，或在设置中管理向量库和历史数据。

## 界面预览

[![SmartChat 实际运行的模型与文档设置面板](docs/assets/interface.jpg)](docs/assets/interface.jpg)

使用独立演示账号启动应用后截取的设置面板，展示模型选择、文档索引、生成参数与 Agent 开关。点击截图可查看原图。

## 文档

| 文档 | 内容 |
| --- | --- |
| [配置与使用](docs/usage.md) | 模型连接、环境变量、文档处理、数据位置与常见问题 |
| [架构说明](docs/architecture.md) | 模块关系、文档问答流程、目录结构与扩展入口 |
| [环境变量示例](.env.example) | 登录、模型服务与向量库配置 |
| [JSON 配置示例](config/config.example.json) | 模型列表及应用配置结构 |
