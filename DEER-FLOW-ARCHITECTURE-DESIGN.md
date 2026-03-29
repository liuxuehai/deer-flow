# 🦌 DeerFlow 超代 Agent Harness - 完整架构设计文档

> **DeerFlow (Deep Exploration and Efficient Research Flow)** 是一个开源的超级 Agent 框架，整合了子 Agent、持久化记忆、沙箱执行和可扩展的技能系统，为 AI Agents 提供完整的执行环境。

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 系统架构总览](#2-系统架构总览)
- [3. 核心组件详解](#3-核心组件详解)
- [4. 数据流与交互流程](#4-数据流与交互流程)
- [5. 技术栈与依赖](#5-技术栈与依赖)
- [6. 沙箱与隔离机制](#6-沙箱与隔离机制)
- [7. 记忆系统架构](#7-记忆系统架构)
- [8. 技能系统设计](#8-技能系统设计)
- [9. 部署架构](#9-部署架构)
- [10. 安全设计](#10-安全设计)
- [11. 性能优化策略](#11-性能优化策略)
- [12. 扩展指南](#12-扩展指南)

---

## 1. 项目概述

### 1.1 产品定位

DeerFlow 是一个**超代 Agent Harness（超级代 harness）**，而非简单的 Agent 框架。它为核心问题提供了完整的运行时环境，使 AI Agents 能够：

- 🧠 **多代协作**：主代可动态创建子代，并行处理任务
- 💾 **持久化记忆**：跨会话保留用户上下文和知识
- 💻 **沙箱执行**：在隔离环境中执行代码、运行 bash 命令、操作文件系统
- 🔧 **技能扩展**：通过技能模块加载自定义能力
- 📡 **多通道集成**：支持 Telegram、Slack、飞书等 IM 渠道接收任务

### 1.2 设计哲学

> "From Deep Research to Super Agent Harness"  
> DeerFlow 从深度学习研究框架演变为完整的 Agent 运行时，为 Agent 提供实际完成工作的基础架构。

### 1.3 核心价值主张

| 特性 | 传统 Agent | DeerFlow |
|------|-----------|----------|
| 执行环境 | 仅工具调用 | 完整沙箱 + 文件系统 + 代码编译 |
| 上下文管理 | 会话限定 | 持久化记忆 + 自动总结 |
| 多代协作 | 单线程 | 并行子代 + 结果综合 |
| 可扩展性 | 硬编码 | 插件式技能 + MCP 服务器 |
| 隔离性 | 无 | Docker/本地双模式 |

---

## 2. 系统架构总览

### 2.1 高层架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         Nginx (Port 2026)                        │
│              统一反向代理 + 静态资源服务 + 认证网关               │
└──────────────┬───────────────────────┬──────────────────────────┘
               │                        │
         ┌─────▼─────┐           ┌─────▼─────┐
         │ LangGraph │           │ Gateway   │
         │ Server    │           │ API       │
         │ (Port 2024)│          │ (Port 8001)│
         │           │           │           │
         │ Main Agent│           │ Models    │
         │ ┌────────┐│           │ MCP       │
         │ │Midware ││           │ Skills    │
         │ │ Chain  ││           │ Memory    │
         │ │  Tools ││           │          │
         │ │Sub-Agents│          │ Uploads  │
         │ └────────┘│           │ Artifacts │
         └───────────┘           └───────────┘
```

### 2.2 请求路由矩阵

| 请求路径 | 处理方式 | 响应内容 |
|---------|---------|---------|
| `/api/langgraph/*` | LangGraph Server | 对话流、消息、SSE |
| `/api/models` | Gateway | 模型列表 |
| `/api/mcp/*` | Gateway | MCP 服务器配置 |
| `/api/skills/*` | Gateway | 技能管理 |
| `/api/memory/*` | Gateway | 记忆系统 |
| `/api/threads/*/uploads` | Gateway | 文件上传/列表 |
| `/api/threads/*/{id}/artifacts/*` | Gateway | 生成产物 |
| `/` (非 API) | Nginx | Next.js 前端 |

---

## 3. 核心组件详解

### 3.1 Lead Agent（主代）系统

**位置**：`backend/src/agents/lead_agent/`

**核心职责**：
- 任务规划与分解
- 子代创建与调度
- 工具选择与执行
- 多代协作协调

**系统提示注入**：
```python
system_prompt = """
You are DeerFlow's lead agent. You can:
- Use tools: bash, search, browse, file operations
- Create sub-agents for parallel task execution
- Call skills for domain-specific workflows
- Access memory for cross-session context
- View/edit images for vision tasks
"""
```

**动态工具加载**：
```python
tools = [
    *ToolGroup.sandbox.tools,  # 沙箱工具
    *ToolGroup.builtins.tools,  # 内置工具
    *ToolGroup.community.tools,  # 社区工具
    *ToolGroup.mcp.tools,  # MCP 工具
    *ToolGroup.skills.tools,  # 技能工具
    *ToolGroup.user.tools,  # 用户自定义工具
]
```

### 3.2 Middleware Chain（中间件链）

**位置**：`backend/src/agents/middlewares/`

共 9 个中间件，按固定顺序执行：

| 序号 | 中间件 | 职责 | 触发条件 |
|-----|-------|-----|---------|
| 1 | **ThreadDataMiddleware** | 为每个会话创建隔离目录（workspace/uploads/outputs） | 每次对话 |
| 2 | **UploadsMiddleware** | 将新上传文件注入上下文 | 文件上传后 |
| 3 | **SandboxMiddleware** | 获取沙箱执行环境 | 代码执行需求 |
| 4 | **SummarizationMiddleware** | 当接近 token 限制时总结上下文 | 可选配置 |
| 5 | **TodoListMiddleware** | 追踪多步骤任务（Plan 模式） | 可选配置 |
| 6 | **TitleMiddleware** | 生成对话标题 | 首次交互后 |
| 7 | **MemoryMiddleware** | 将对话加入异步记忆提取队列 | 每次对话 |
| 8 | **ViewImageMiddleware** | 为视觉模型注入图像数据 | 图像存在时 |
| 9 | **ClarificationMiddleware** | 拦截澄清请求中断执行 | 用户提问时 |

**中间件链执行示例**：
```python
@agent.middleware
async def process_request(agent_state, request):
    # 1. 创建会话目录
    thread_data = await ThreadDataMiddleware.create(thread_id)
    state = agent_state.copy()
    state["thread_data"] = thread_data
    
    # 2. 如果有新文件上传
    if files := await check_new_uploads(thread_id):
        state["messages"] = inject_file_context(state["messages"], files)
    
    # 3. 根据当前需求激活沙箱
    if needs_sandbox(state):
        sandbox = await get_or_create_sandbox(thread_id)
        state["sandbox"] = sandbox
    
    # ... 后续中间件继续处理
    return state
```

### 3.3 Sub-Agent（子代）系统

**位置**：`backend/src/subagents/`

**架构设计**：

```
┌─────────────────────────────────────────────────────────┐
│                  Sub-Agent Executor                      │
│              (多任务并发执行引擎)                        │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │ General Agent│    │  Bash Agent  │                   │
│  │ (全能型)     │    │ (命令行专家)  │                   │
│  └──────┬───────┘    └──────┬───────┘                   │
│         │                   │                            │
│         ▼                   ▼                            │
│  ┌──────────────────────────────────────┐               │
│  │    Task Deque (Max 3 concurrent)    │               │
│  │              每轮最多 3 个             │               │
│  └──────────────────────────────────────┘               │
│                            │                             │
│                 Execute concurrently                     │
│                            │                             │
│  Status tracking → Poll until complete → Return result  │
└─────────────────────────────────────────────────────────┘
```

**子代创建流程**：

```
Step 1: User 使用 task() 工具
         │
         ▼
Step 2: Executor 在后台线程启动子代 (超时：15 分钟)
         │
         ├───────> Poll for status (每 1-2 秒)
         │
         ▼
Step 3: 检查完成
         │
         ├─→ 完成 → 返回结构化结果
         │
         └─→ 未完成 → 继续轮询
         │
         ▼
Step 4: Lead Agent 综合多个子代结果
```

**子代配置**：

```python
subagent_config = {
    "max_concurrent": 3,
    "timeout_ms": 15 * 60 * 1000,  # 15 分钟
    "poll_interval_ms": 1000,  # 每秒轮询
    "agents": {
        "general-purpose": {
            "type": "conversational",
            "tools": ["search", "browse", "code", "files"]
        },
        "bash": {
            "type": "command-specialist",
            "tools": ["bash", "ls", "read_file"]
        }
    }
}
```

### 3.4 Sandbox（沙箱）系统

**位置**：`backend/src/sandbox/`

**支持的执行模式**：

| 模式 | 实现 | 路径映射 | 适用场景 |
|-----|------|---------|---------|
| **Local Execution** | Python 本地环境 | 直接使用宿主机文件或权限 | 开发/测试 |
| **Docker Execution** | Docker 容器 | 容器内 `/mnt/user-data` | 生产/隔离 |
| **Kubernetes** | Provisioner + K8s Pod | 动态创建 Pods | 大规模部署 |

**容器内文件系统**：
```
/mnt/user-data/
├── uploads/          ← 用户上传文件
├── workspace/        ← 代工作目录
└── outputs/          ← 生成产物

/mnt/skills/custom   ← 用户自定义技能
└── your-skill/
    └── SKILL.md

/mnt/skills/public   ← 内置技能
├── research/
├── report-generation/
├── slide-creation/
└── web-page/
```

**虚拟路径到物理路径映射**：
```python
PATH_MAPPING = {
    "/mnt/user-data/workspace": f"/workspace/{thread_id}",
    "/mnt/user-data/uploads": f"/uploads/{thread_id}",
    "/mnt/user-data/outputs": f"/outputs/{thread_id}",
    "/mnt/skills": "/skills",
}
```

### 3.5 Memory（记忆）系统

**位置**：`backend/src/agents/memory/`

**记忆数据结构**：

```typescript
interface MemoryData {
  user_context: {
    work: ContextItem[]   // 工作相关
    personal: ContextItem[]  // 个人相关
    top_of_mind: ContextItem[]  // 当前关注
  }
  history: HistoryItem[]  // 历史事实
  facts: {
    statement: string
    confidence: number    // 置信度 0-1
    source_thread_ids: string[]
  }[]
}
```

**记忆提取流程**：

```
┌─────────────────────────────────────────┐
│  Conversation Completed                 │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│ 1. MemoryExtractor 分析对话              │
│    • 识别新的用户偏好                    │
│    • 提取事实性知识                     │
│    • 计算置信度                         │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│ 2. 去重过滤（避免重复存储）              │
│    • 检查事实是否已存在                  │
│    • 合并相似偏好                       │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│ 3. 异步批量更新                          │
│    • 防抖延迟（可配置）                  │
│    • mtime 缓存无效化                   │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│ 4. 注入 System Prompt                   │
│    • 最新记忆作为上下文注入              │
└─────────────────────────────────────────┘
```

### 3.6 Gateway API（网关）

**位置**：`backend/src/gateway/`

**FastAPI 应用架构**：

```python
# src/gateway/app.py
app = FastAPI(
    title="DeerFlow Gateway",
    docs_url="/docs",
    version="2.0"
)

# 路由分组
app.include_router(
    models_router, prefix="/api/models", tags=["Models"]
)
app.include_router(
    mcp_router, prefix="/api/mcp", tags=["MCP"]
)
app.include_router(
    skills_router, prefix="/api/skills", tags=["Skills"]
)
app.include_router(
    memory_router, prefix="/api/memory", tags=["Memory"]
)
app.include_router(
    uploads_router, prefix="/api/threads/{thread_id}/uploads", tags=["Uploads"]
)
app.include_router(
    artifacts_router, prefix="/api/threads/{thread_id}/artifacts", tags=["Artifacts"]
)
```

**网关核心功能**：
- 模型管理（增删改查）
- MCP 服务器注册与配置
- 技能安装与启用
- 记忆数据存储与检索
- 文件上传与转换（PDF→Markdown 等）
- 产物生成与分发
- 会话清理（删除 Thread 后清理本地数据）

---

## 4. 数据流与交互流程

### 4.1 用户交互完整流程

```
┌──────────────────────────────────────────────────────────────┐
│                      用户发起请求                              │
│              "Write a Python script to analyze data"          │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  1. Nginx 请求分发                                            │
│     • /api/langgraph/* → LangGraph Server                    │
│     • /api/* → Gateway                                        │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  2. LangGraph Server 初始化 Session                          │
│     • 创建 LangGraph Thread                                   │
│     • 调用 Lead Agent 初始化                                   │
│     • 启动 Middleware Chain                                  │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  3. 工具决策阶段                                              │
│     • 选择：search/browse/code/files/...                     │
│     • 检查是否需要沙箱                                        │
│     • 检查是否需要子代                                         │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ├───────┐
                     │       │ 需要沙箱
                     ▼       │
         ┌───────────────┐   │
         │ Sandbox       │   │
         │ Middleware    │◄──┤
         │ Creates      │   │
         │ Environment   │   │
         └───────┬───────┘   │
                 │           │
                 ▼           │
         ┌───────────────┐   │
         │ Execute Code  │◄──┤
         │ Files Ops     │   │
         └───────┬───────┘   │
                 │           │
                 ▼           │
         ┌───────────────┐   │
         │ Search/Fetch  │◄──┤
         │ Web Tools     │   │
         └───────┬───────┘   │
                 │           │
                 ▼           │
         ┌───────────────┐   │
         │ Sub-Agents    │◄──┤   需要多代协作
         │ Creation      │   │
         └───────┬───────┘   │
                 │           │
                 ▼           │
         ┌───────────────┐   │
         │ Wait & Poll   │◄──┤   等待子代完成
         └───────┬───────┘   │
                 │           │
                 ▼           │
         ┌───────────────┐   │
         │ Collect Results│  │
         │ Synthesize    │   │
         └───────┬───────┘   │
                 │           │
                 ▼           │
┌──────────────────────────────────────────────────────────────┐
│  4. 记忆更新（如果有）                                        │
│     • MemoryMiddleware 提取新记忆                              │
│     • 异步批量更新                                            │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  5. 流式响应返回                                               │
│     • SSE streaming: values, messages-tuple, end            │
│     • Think block: thinking, completed, error                │
│     • Tool use: calls, tool_response                         │
└──────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  6. 用户收到响应，继续交互                                     │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 文件上传处理流程

```
┌──────────────────────────────────────────────────────────────┐
│                      用户上传文件                              │
│              Client: /api/threads/{id}/uploads              │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  1. Gateway 接收文件                                          │
│     • Validate file path (拒绝目录路径)                      │
│     • Check file size/type                                   │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  2. 文件转换（如果需要）                                       │
│     • markitdown 转换 PDF/PPT/PNG/Excel → Markdown           │
│     • 保留原始文件                                            │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  3. 沙箱路径创建                                              │
│     • /mnt/user-data/uploads/{thread_id}/{filename}         │
│     • 更新文件系统索引                                         │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  4. 返回文件列表给前端                                        │
│     • [{"name": "data.pdf", "size": 1234, "mimetype": ...}] │
└──────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  5. ThreedDataMiddleware 注入文件内容到 System Prompt        │
│     • 自动添加文件引用                                        │
└──────────────────────────────────────────────────────────────┘
```

### 4.3 子代执行状态机

```
States:
- "pending"      → 任务已提交，等待执行
- "running"      → 子代正在执行
- "completed"    → 执行完成，结果可用
- "failed"       → 执行失败，错误信息在 message 字段

Transitions:
pending → running: 子代开始执行
running → completed: 正常完成
running → failed: 执行出错
pending → failed: 超时（默认 15 分钟）
```

---

## 5. 技术栈与依赖

### 5.1 后端技术栈

| 技术 | 版本 | 用途 |
|-----|------|-----|
| **LangGraph** | 1.0.6+ | Agent 框架、多代编排 |
| **LangChain** | 1.2.3+ | LLM 抽象、工具系统 |
| **FastAPI** | 0.115.0+ | Gateway REST API |
| **langchain-mcp-adapters** | 最新版 | MCP 协议支持 |
| **agent-sandbox** | 最新版 | 沙隔离执行 |
| **markitdown** | 最新版 | 多格式文档转换 |
| **tavily-python** | 最新版 | 网络搜索 |
| **firecrawl-py** | 最新版 | 网页爬取 |
| **uv** | 最新版 | Python 包管理 |

### 5.2 前端技术栈

| 技术 | 版本 | 用途 |
|-----|------|-----|
| **Next.js** | 16 | 框架、App Router |
| **React** | 19 | UI 组件 |
| **Tailwind CSS** | 4 | 样式 |
| **Shadcn UI** | 最新版 | UI 组件库 |
| **MagicUI** | 最新版 | 魔 UI 组件 |
| **React Bits** | 最新版 | 组件库 |
| **@langchain/langgraph-sdk** | 1.5.3 | Agent 编排、流式响应 |
| **@tanstack/react-query** | 5.90.17 | 服务器状态管理 |

### 5.3 基础设施依赖

| 组件 | 版本 | 用途 |
|-----|------|-----|
| **Nginx** | 最新版 | 反向代理、静态资源 |
| **Docker** | 最新版 | 沙隔离执行 |
| **Python** | 3.12+ | 后端运行环境 |
| **Node.js** | 22+ | 前端运行环境 |

### 5.4 核心依赖详解

**LangGraph 配置**：
```json
{
  "graph": {
    "recursionLimit": 100,
    "interruptBefore": ["agent", "tools"],
    "interruptAfter": ["model"]
  }
}
```

**Sandbox Docker 镜像**：
```dockerfile
FROM python:3.12-slim
RUN apt-get update && apt-get install -y \
    docker.io \
    curl \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /workspace
COPY requirements.txt .
RUN pip install -r requirements.txt
```

---

## 6. 沙箱与隔离机制

### 6.1 隔离级别设计

| 隔离维度 | 实现方式 | 安全级别 |
|---------|---------|---------|
| **进程隔离** | Docker 容器 | ✓ 完全隔离 |
| **文件系统** | 线程私有路径 + 只读宿主 | ✓ 完全隔离 |
| **网络访问** | egress-only + 白名单 | ✓ 部分隔离 |
| **资源限制** | Docker cgroups | ✓ 防 DoS |
| **权限控制** | 非 root 运行 | ✓ 最小权限 |

### 6.2 文件虚拟路径映射

```python
# backend/src/sandbox/virtual.py
VIRTUAL_PATH_MAPPING = {
    # 用户数据目录
    "/mnt/user-data/workspace": lambda tid: f"/workspace/{tid}",
    "/mnt/user-data/uploads": lambda tid: f"/uploads/{tid}",
    "/mnt/user-data/outputs": lambda tid: f"/outputs/{tid}",
    
    # 技能目录
    "/mnt/skills/custom": "/skills/custom",
    "/mnt/skills/public": "/skills/public",
    
    # 只读数据
    "/mnt/data": "/data",  # 只读，如知识库
    "/mnt/models": "/models",  # 只读，如工具
}

def resolve_path(virtual_path: str, thread_id: str) -> str:
    """
    将虚拟路径解析为物理路径
    
    Args:
        virtual_path: 用户看到的虚拟路径 
        thread_id: 当前线程 ID
    
    Returns:
        容器内的物理路径
    """
    # 处理包含 {thread_id} 的路径模板
    template_match = next(
        (path for path in VIRTUAL_PATH_MAPPING.values() 
         if isinstance(path, str) and path.endswith("/{thread_id}")),
        None
    )
    
    if callable(template_match):
        return template_match(thread_id)
    
    return virtual_path
```

### 6.3 沙箱生命周期管理

```python
# backend/src/sandbox/middleware.py
class SandboxMiddleware(BaseMiddleware):
    """沙箱生命周期管理中间件"""
    
    async def invoke(self, state: State, action) -> str:
        """
        沙箱执行入口
        
        Args:
            state: 当前代理状态（包含 thread_id）
            action: 用户请求的操作（bash/read_file/write_file 等）
        
        Returns:
            操作结果
        """
        thread_id = state["messages"][0]["metadata"]["thread_id"]
        sandbox = self.sandbox_manager.get_or_create(thread_id)
        
        try:
            # 执行用户请求的操作
            if action == "bash":
                result = await sandbox.execute_command(state["messages"][-1]["content"])
            elif action == "read_file":
                result = await sandbox.read_file(state["messages"][-1]["path"])
            elif action == "write_file":
                result = await sandbox.write_file(state["messages"][-1]["content"], 
                                                    state["messages"][-1]["path"])
            else:
                raise ValueError(f"Unknown action: {action}")
            
            return result
        
        except Exception as e:
            # 记录错误并清理
            await sandbox.cleanup()
            raise
        finally:
            # 执行完成/失败后都需清理
            await sandbox.cleanup()
```

---

## 7. 记忆系统架构

### 7.1 记忆持久化设计

```python
# backend/src/agents/memory/storage.py
class MemoryStorage:
    """记忆持久化存储"""
    
    def __init__(self, config: dict):
        self.storage_path = config.get("storage_path", ".deerflow/memory.json")
        self.facts_file = f"{self.storage_path}/facts.json"
        self.context_file = f"{self.storage_path}/context.json"
    
    async def save(self, memory_data: MemoryData) -> None:
        """
        保存记忆数据
        
        Features:
        • 去重过滤（避免重复存储）
        • 防抖批量更新
        • mtime 无效化缓存
        """
        # 去重
        memory_data = await self.dedup(memory_data)
        
        # 原子写入
        old_stat = os.stat(self.storage_path)
        with open(self.storage_path, 'w') as f:
            f.write(json.dumps(memory_data, ensure_ascii=False, indent=2))
            f.flush()
            os.fsync(f.fileno())  # 确保写入磁盘
        
        # 更新 mtime 以无效化缓存
        os.utime(self.storage_path, None)
```

### 7.2 记忆提取器

```python
# backend/src/agents/memory/extraction.py
class MemoryExtractor:
    """记忆提取器"""
    
    LLM_PROMPT = """
    分析这段对话，提取：
    1. 用户的工作环境和偏好
    2. 用户的个人喜好（非技术相关）
    3. 重要的事实性知识
    
    输出 JSON 格式：
    {
      "user_context": {
        "work": [...],
        "personal": [...],
        "top_of_mind": [...]
      },
      "facts": [
        {
          "statement": "...",
          "confidence": 0.95,
          "source": [thread-id-1, thread-id-2]
        }
      ]
    }
    """
    
    async def extract(self, conversation: str, thread_ids: list[str]) -> MemoryData:
        """从对话中提取记忆"""
        # TODO: 调用 LLM 进行分析
        pass
```

---

## 8. 技能系统设计

### 8.1 技能文件格式

```markdown
# Design: Image Generation

Version: 2.0
Author: @username
Category: creativity
Compatible-with-deerflow-2: true

## Problem Statement
帮助用户生成图像，无需 API 密钥。

## Constraints
- 需要图像生成模型
- 最大分辨率 1024x1024
- 免费额度有限

## Implementation
### Approach A: Stable Diffusion via API
[implementation details]
```

### 8.2 技能加载机制

```python
# backend/src/skills/loader.py
class SkillLoader:
    """技能加载器"""
    
    def __init__(self, public_path: str, custom_path: str):
        self.public_path = public_path  # deer-flow/skills/public
        self.custom_path = custom_path  # deer-flow/skills/custom
    
    async def discover_skills(self) -> list[str]:
        """递归发现所有嵌套 SKILL.md 文件"""
        skills = []
        
        for directory in [self.public_path, self.custom_path]:
            # 递归遍历 subdirectory
            for skill_dir in self._recursive_scan(directory):
                skill_file = Path(skill_dir) / "SKILL.md"
                if skill_file.exists():
                    skill = await self.load_skill(skill_file)
                    skills.append({
                        "path": skill_dir,
                        "name": skill.metadata.get("name", Path(skill_dir).stem),
                        "enabled": skill.metadata.get("enabled", True)
                    })
        
        return skills
    
    def _recursive_scan(self, directory: str) -> list[str]:
        """递归扫描目录（只扫描包含 SKILL.md 的目录）"""
        skills = []
        for item in Path(directory).iterdir():
            if item.is_dir() and (item / "SKILL.md").exists():
                skills.append(item)
            elif item.is_dir():
                skills.extend(self._recursive_scan(str(item)))
        return skills
```

### 8.3 技能路由表

```python
# backend/src/skills/routing.py
SKILL_ROUTING = {
    "web-search": ["tavily", "duckduckgo", "google"],
    "report-generation": ["langchain"],
    "image-generation": ["stable-diffusion"],
}
```

---

## 9. 部署架构

### 9.1 开发环境部署

```bash
# Terminal 1: LangGraph Server
make dev  # Port 2024

# Terminal 2: Gateway API
make gateway  # Port 8001

# Terminal 3: Frontend
cd frontend && pnpm dev  # Port 3000

# Terminal 4: Nginx
make nginx  # Port 80/443 → 反向代理
```

### 9.2 生产环境 Docker 部署

```yaml
# docker-compose.yaml
version: '3.8'

services:
  nginx:
    image: nginx:latest
    ports:
      - "2026:2026"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
      - ./frontend:/frontend:ro
    depends_on:
      - langgraph
      - gateway
    networks:
      - deerflow

  langgraph:
    build:
      context: ./docker
      dockerfile: Dockerfile
    volumes:
      - ./backend:/app:ro
    environment:
      - LANGSMITH_TRACING=true
    networks:
      - deerflow

  gateway:
    image: ${DEER_FLOW_IMAGE:-bytedance/deer-flow}:${DEER_FLOW_VERSION:-latest}
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    networks:
      - deerflow

networks:
  deerflow:
    driver: bridge
```

### 9.3 安全加固配置

```bash
# /etc/nginx/conf.d/deerflow.conf
server {
    listen 2026;
    server_name your-domain.com;
    
    # IP 白名单
    allow 192.168.1.0/24;
    deny all;
    
    # 认证网关
    location /api {
        proxy_pass http://gateway:8001;
        proxy_set_header Authorization $auth_token;
        proxy_set_header Origin "";
    }
    
    # 静态资源
    location / {
        alias /frontend/dist/;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 10. 安全设计

### 10.1 安全威胁模型

| 威胁 | 缓解措施 |
|-----|---------|
| **未授权访问** | Nginx IP 白名单 + 反向代理认证 |
| **命令注入** | Sandbox 工具白名单 + 输出过滤 |
| **文件读取** | 线程隔离文件系统 + 路径归一化 |
| **资源耗尽** | Docker cgroups + 超时控制 |
| **跨站脚本** | Content Security Policy + HTML 转义 |

### 10.2 沙箱安全边界

```
┌─────────────────────────────────────────┐
│           Docker Container               │
│  ┌─────────────────────────────────┐   │
│  │   /mnt/user-data/               │   │
│  │   /workspace/{thread_id}/       │   │
│  │   /uploads/{thread_id}/         │   │
│  │   /outputs/{thread_id}/         │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │   /mnt/skills (只读)             │   │
│  └─────────────────────────────────┘   │
│                                          │
│   NO ACCESS TO:                         │
│   - Host filesystem                     │
│   - Host network (egress filtered)      │
│   - Host processes                      │
└─────────────────────────────────────────┘
```

---

## 11. 性能优化策略

### 11.1 上下文管理优化

1. **自动总结机制**：
   ```python
   # 当接近 token 限制时触发
   if state["messages"] and len(encode(state["messages"])) > 0.95 * ctx_window:
       await SummarizationMiddleware.execute(state)
   ```

2. **记忆按需注入**：
   ```python
   # 仅注入最近 N 条记忆
   recent_facts = memory_data.facts[-100:]
   system_prompt = inject_context(
       base_prompt,
       facts=recent_facts,
       user_context=memory_data.user_context
   )
   ```

### 11.2 并发控制

| 资源 | 限制 | 目的 |
|-----|-----|-----|
| 子代并发数 | 3/轮 | 防资源耗尽 |
| 沙箱执行超时 | 15 分钟 | 防挂起 |
| 文件上传大小 | 10MB | 防滥用 |

### 11.3 缓存机制

```python
# Memory 缓存
CACHE_TTL = 300  # 5 分钟
if not file_modified(path, CACHE_TTL):
    return cache.memory_data
```

---

## 12. 扩展指南

### 12.1 创建新工具

```python
# backend/src/sandbox/tools.py
from deerflow.sandbox import Tool

class CustomTool(Tool):
    name = "custom_tool"
    description = "执行自定义操作"
    
    def __call__(self, state: State, content: str) -> str:
        # 工具逻辑
        return "Result"
```

### 12.2 创建新技能

```bash
# 在 skills/custom 目录创建
mkdir -p skills/my-custom-skill
cd skills/my-custom-skill
echo "# My Custom Skill" > SKILL.md
# 添加实现
```

### 12.3 注册 MCP 服务器

```json
// extensions_config.json
{
  "mcpServers": {
    "custom-server": {
      "enabled": true,
      "command": "npx",
      "args": ["-y", "@example/server"],
      "env": {
        "API_KEY": "$CUSTOM_API_KEY"
      }
    }
  }
}
```

---

## 总结

DeerFlow 是一个**企业级 AI Agent 运行时平台**，具备：

- ✅ **完整的执行环境**：沙箱 + 文件系统 + 代码编译
- ✅ **多代协作架构**：主代 + 子代并行任务
- ✅ **持久化记忆**：跨会话上下文保留
- ✅ **可扩展技能系统**：插件式设计
- ✅ **安全隔离机制**：Docker 容器化
- ✅ **企业级部署**：Kubernetes + 安全加固

该架构设计为 AI Agent 开发团队提供了完整的开发指南和最佳实践。
