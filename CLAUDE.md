# CLAUDE.md - AI Novel Generator 项目指南

## 项目概述

AI Novel Generator 是一款基于大语言模型的多功能长篇小说自动生成工具。通过多阶段流水线（设定生成 → 目录蓝图 → 章节草稿 → 定稿润色），结合向量语义检索实现长程上下文一致性，支持 10+ LLM 提供商和 6 种 Embedding 后端。

- **入口文件**: `main.py` — 启动 CustomTkinter GUI 桌面应用
- **Python 版本**: 3.9+（推荐 3.10-3.12）
- **UI 框架**: CustomTkinter 5.2.2（现代深色主题 Tkinter）
- **主要语言**: 中文（代码注释、提示词、UI 均为中文）

## 技术栈

| 组件 | 技术 |
|------|------|
| GUI | CustomTkinter 5.2.2 |
| LLM 集成 | LangChain 0.3.27 + OpenAI SDK |
| 向量数据库 | ChromaDB 1.0.20 |
| Embedding | LangChain、Sentence Transformers 5.1.0 |
| NLP | NLTK 3.9.1 |
| ML | Transformers 4.56.1、PyTorch 2.8.0 |
| 配置管理 | JSON（config.json） |
| 打包工具 | PyInstaller（main.spec） |

## 项目结构

```
AI_NovelGenerator/
├── main.py                        # 入口文件，启动 GUI
├── config.example.json            # 配置文件模板
├── config.json                    # 运行时用户配置（.gitignore 中）
├── requirements.txt               # Python 依赖
├── main.spec                      # PyInstaller 打包配置
│
├── novel_generator/               # 核心小说生成模块
│   ├── __init__.py                # 模块导出
│   ├── architecture.py            # Step1: 小说设定生成（世界观/角色/剧情架构）
│   ├── blueprint.py               # Step2: 章节目录蓝图生成（分块生成支持）
│   ├── chapter.py                 # Step3: 章节草稿生成（大纲+正文）
│   ├── finalization.py            # Step4: 定稿处理（摘要/角色状态/向量库更新）
│   ├── knowledge.py               # 知识库导入与管理
│   ├── vectorstore_utils.py       # ChromaDB 向量数据库操作
│   └── common.py                  # 通用工具（重试机制/清洗/日志）
│
├── ui/                            # GUI 界面模块
│   ├── __init__.py                # 导出 NovelGeneratorGUI
│   ├── main_window.py             # 主窗口容器（1350x840）
│   ├── generation_handlers.py     # 生成流程处理器（所有 Step 按钮逻辑）
│   ├── config_tab.py              # LLM/Embedding 配置界面
│   ├── role_library.py            # 角色库管理（最大模块，1549行）
│   ├── main_tab.py                # 主操作标签页
│   ├── novel_params_tab.py        # 小说参数设置
│   ├── chapters_tab.py            # 章节管理
│   ├── setting_tab.py             # 小说设定展示/编辑
│   ├── directory_tab.py           # 章节目录展示/编辑
│   ├── character_tab.py           # 角色状态展示/编辑
│   ├── summary_tab.py             # 全局摘要展示/编辑
│   ├── other_settings.py          # 其他设置（Embedding/知识库/WebDAV/代理）
│   ├── context_menu.py            # 右键菜单
│   └── helpers.py                 # GUI 辅助函数
│
├── llm_adapters.py                # LLM 适配器（10+ 提供商）
├── embedding_adapters.py          # Embedding 适配器（6 种后端）
├── config_manager.py              # 配置加载/保存/连接测试
├── prompt_definitions.py          # 所有 AI 提示词模板（核心文件）
├── consistency_checker.py         # 剧情一致性审校
├── chapter_directory_parser.py    # 章节目录解析器
├── utils.py                       # 文件 I/O 工具函数
└── tooltips.py                    # UI 悬浮提示定义
```

## 核心架构

### 小说生成流水线

生成流程严格按四步执行，每步有对应的输出文件：

1. **Step1 设定生成** (`architecture.py`) → `Novel_architecture.txt`, `character_state.txt`
   - 核心种子 → 角色动态 → 世界观构建 → 三幕式剧情架构
   - 支持断点续生成（`partial_architecture.json`）

2. **Step2 目录生成** (`blueprint.py`) → `Novel_directory.txt`
   - 为所有章节生成标题和元数据
   - 大章节数自动分块生成

3. **Step3 章节草稿** (`chapter.py`) → `outline_X.txt`, `chapter_X.txt`
   - 读取前 N 章上下文 + 向量语义检索
   - 生成章节大纲和完整正文

4. **Step4 章节定稿** (`finalization.py`) → 更新 `global_summary.txt`, `character_state.txt`, 向量库
   - 更新全局摘要与角色状态
   - 将章节内容写入向量库供后续检索
   - 可选：章节扩写润色

### LLM 适配器模式

`llm_adapters.py` 采用适配器模式，所有适配器继承 `BaseLLMAdapter`，实现统一的 `invoke(prompt) -> str` 接口：

- `DeepSeekAdapter` — DeepSeek / OpenAI 兼容接口（通过 LangChain ChatOpenAI）
- `GeminiAdapter` — Google Gemini（原生 SDK）
- `AzureOpenAIAdapter` — Azure OpenAI
- `AzureAIInferenceAdapter` — Azure AI Inference
- `OllamaAdapter` — 本地 Ollama
- `MLStudioAdapter` — LM Studio 本地
- `SiliconFlowAdapter` — SiliconFlow
- `VolcanoEngineAdapter` — 火山引擎
- `GrokAdapter` — xAI Grok
- `OpenAIAdapter` — OpenAI 原生

`embedding_adapters.py` 类似，继承 `BaseEmbeddingAdapter`，实现 `embed_documents()` 和 `embed_query()`。

### 配置系统

配置通过 `config.json` 管理（`config_manager.py` 负责读写），支持：

- **多 LLM 配置**: 可同时配置多个 LLM，不同生成阶段可选用不同模型
  - `choose_configs` 字段分配：`architecture_llm`、`chapter_outline_llm`、`prompt_draft_llm`、`final_chapter_llm`、`consistency_review_llm`
- **多 Embedding 配置**: 多种 Embedding 后端可选
- **代理设置**: HTTP 代理支持
- **WebDAV**: 云端备份集成

### 向量检索

- 使用 ChromaDB 存储章节嵌入向量
- `vectorstore_utils.py` 管理向量库的初始化、更新和查询
- 通过语义相似度搜索维护长篇小说的上下文一致性
- 知识库功能允许导入外部文档作为创作参考

## 常用命令

```bash
# 安装依赖
pip install -r requirements.txt

# 启动应用
python main.py

# PyInstaller 打包
pip install pyinstaller
pyinstaller main.spec
```

## 开发规范

### 代码风格

- 源文件使用 UTF-8 编码（`# -*- coding: utf-8 -*-`）
- 项目未配置 linter/formatter（无 pyproject.toml、black、flake8 等）
- 日志使用 Python `logging` 模块，输出到 `app.log`
- 异常处理使用 `try-except` 配合 `traceback`

### 线程模型

- 所有长时间运行的生成操作在 **daemon 线程** 中执行，避免 GUI 冻结
- UI 更新通过 CustomTkinter 的 `after()` 方法保证线程安全
- 按钮状态管理：生成进行中禁用按钮，完成后恢复

### 重试机制

`common.py` 中的 `call_with_retry()` 和 `invoke_with_cleaning()` 提供通用重试：
- 默认最大重试 3 次，间隔 2 秒
- 自动清理 LLM 返回中的 markdown 标记和 `<think>` 标签

### 提示词管理

- 所有提示词模板集中在 `prompt_definitions.py`（650+ 行）
- 使用 Python `str.format()` 模板变量
- 涵盖雪花写作法、角色弧线理论、悬念三要素模型、伏笔管理等写作方法论

## 生成输出目录结构

用户指定的 `filepath` 下会生成：

```
filepath/
├── Novel_architecture.txt     # 小说设定（世界观/角色/剧情）
├── Novel_directory.txt        # 章节目录蓝图
├── character_state.txt        # 角色状态追踪（持续更新）
├── global_summary.txt         # 全局剧情摘要（持续更新）
├── plot_arcs.txt              # 剧情弧线/伏笔追踪
├── partial_architecture.json  # 断点续生成状态
├── chapters/
│   ├── outline_1.txt          # 第1章大纲
│   ├── chapter_1.txt          # 第1章正文
│   └── ...
└── vectorstore/               # ChromaDB 向量数据库
```

## 重要注意事项

- **config.json 包含 API 密钥**，已在 `.gitignore` 中排除，切勿提交
- `config.example.json` 是配置模板，API 密钥字段为空
- 生成操作依赖外部 LLM API，需要有效的 API 密钥和网络连接
- 切换 Embedding 模型后建议清空 `vectorstore` 目录
- 本地 Ollama 使用前需先启动服务（`ollama serve`）
- `base_url` 末尾加 `#` 可跳过自动补全 `/v1` 的逻辑
- 角色库（`role_library.py`）是最大的单一 UI 模块（1549 行），修改时注意复杂度
- `prompt_definitions.py` 是核心提示词文件，修改会直接影响生成质量
