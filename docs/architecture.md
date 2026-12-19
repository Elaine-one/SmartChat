# 架构说明

[返回主页](../README.md) · [配置与使用](usage.md)

## 模块关系

```mermaid
flowchart TB
    accTitle: SmartChat 模块关系
    accDescr: Chainlit 界面通过应用入口调用模型或 Agent，文档处理连接向量库，数据层保存会话与附件。
    user["浏览器"] <--> app["Chainlit 界面<br/>app.py"]
    app <--> agent["ReAct Agent<br/>agents/executor.py"]
    app <--> llm["模型工厂<br/>llms/factory.py"]
    agent <--> llm
    agent <--> tools["工具与检索<br/>tools/"]
    app --> processor["文档处理<br/>document_loaders/"]
    processor <--> vector["ChromaDB<br/>vectorstores/"]
    tools <--> vector
    app <--> history["SQLite 与附件<br/>core/data_layer.py"]
    llm <--> api["Ollama / OpenAI 兼容接口"]
```

图中模块路径均相对于 `smart_chat/`，`app.py` 位于项目根目录。未启用 Agent 时，应用直接调用模型；启用时由 Agent 组织工具调用。

## 文档问答流程

1. `app.py` 接收附件，将文件交给 `DocumentProcessor`。
2. 处理器提取文本；需要视觉识别时调用配置的视觉模型。
3. 启用持久化选项时，文本分块后写入 ChromaDB。
4. 当前会话可使用提取的文本作为上下文；Agent 可通过检索工具查询向量库。
5. 模型或 Agent 的输出由 Chainlit 发送到界面。

嵌入模型与聊天模型分别配置，使用同一个模型服务地址不代表两者具有相同能力。

## 项目结构

```text
SmartChat/
├── app.py                      # 应用入口、认证、设置与消息处理
├── chainlit.md                 # Chainlit 欢迎页
├── config/
│   ├── config.json             # 应用配置
│   ├── config.example.json     # 配置示例
│   └── knowledge_base.json     # 分类网站链接
├── smart_chat/
│   ├── agents/                 # Agent 构建
│   ├── core/                   # 配置、日志、会话与附件存储
│   ├── document_loaders/       # 文档解析与索引
│   ├── llms/                   # 模型适配
│   ├── prompts/                # ReAct 提示模板
│   ├── tools/                  # 搜索、时间、计算、Python 与检索
│   └── vectorstores/           # ChromaDB 与嵌入模型
├── public/custom.css           # 界面样式
├── docs/                       # 使用与架构说明
├── .env.example                # 环境变量示例
└── requirements.txt            # Python 依赖
```

## 扩展

添加工具时，在 [smart_chat/tools/factory.py](../smart_chat/tools/factory.py) 中定义工具工厂方法，并将返回的工具加入 `get_all_tools()`。工具名称与描述用于模型选择，参数格式需与处理函数一致。

修改默认模型列表时，编辑 [config/config.json](../config/config.json) 的 `models`；切换服务地址时同时检查模型名称及视觉模型设置。

网站链接条目的格式可参照现有 [config/knowledge_base.json](../config/knowledge_base.json)。文档向量检索的实现见 [smart_chat/tools/retriever.py](../smart_chat/tools/retriever.py)。
