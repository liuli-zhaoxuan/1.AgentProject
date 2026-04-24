# AI 知识库 · 项目愿景 v1.0

## 要做什么

- 每天抓取 GitHub Trending Top 20，按仓库 topics 过滤（含 `ai` / `agent` / `llm` 之一即入选）
- 用 Agent 分析每个仓库：**解决的问题** + **可复用框架/方法**
- 输出：**摘要** + **结构化分析** + **可检索知识条目**，同一仓库持续跟踪更新

## 不做什么

- 不抓取 GitHub 以外的数据源（Hacker News / ArXiv / Twitter / Reddit 等）
- 不做代码级审查或代码执行 — 分析限定在 README、文档、架构层面，不 clone、不运行、不静态分析
- 不做 UI / 前端界面 — 纯命令行 + JSON 产出
- 不生成代码 — 不基于分析结果自动写代码或给出实现方案
- 不建知识图谱/跨仓库关联 — 每个条目独立，不做"依赖关系""竞品关系"等挖掘
- 不做非 AI 领域 — topics 不含 `ai`/`agent`/`llm` 的仓库直接跳过

## 知识条目 Schema

```json
{
  "id": "唯一主键",
  "title": "条目名称",
  "type": "framework | tool | agent | llm | mcp",
  "desc": "简短摘要（≤200字）",
  "content": "详细描述 / 核心亮点 / 技术要点",
  "source": {
    "repoName": "owner/repo",
    "repoUrl": "https://github.com/owner/repo",
    "stars": 1500,
    "topics": ["ai", "agent"],
    "language": "Python"
  },
  "version": 1,
  "changes": [
    {"version": 1, "time": "2026-04-25", "summary": "初始抓取与分析"}
  ],
  "createTime": "2026-04-25T10:00:00Z",
  "updateTime": "2026-04-25T10:00:00Z"
}
```

### type 枚举

| 值 | 含义 |
|---|---|
| `framework` | 可复用框架/库/SDK |
| `tool` | 端到端产品/工具/应用 |
| `agent` | AI Agent 系统/多智能体 |
| `llm` | 大模型训练/推理/优化 |
| `mcp` | 模型上下文协议相关 |

### 字段说明

| 字段 | 说明 |
|---|---|
| `id` | 唯一主键 |
| `title` | 条目名称 |
| `type` | 知识类型，见上表枚举 |
| `desc` | 简短摘要，≤200 字 |
| `content` | 详细描述、核心亮点、技术要点 |
| `source.repoName` | GitHub 仓库名（owner/repo） |
| `source.repoUrl` | GitHub 仓库地址 |
| `source.stars` | 抓取时 Star 数 |
| `source.topics` | 仓库 Topics 标签列表 |
| `source.language` | 主要编程语言 |
| `version` | 当前版本号，每次分析更新后 +1 |
| `changes` | 变更历史记录，含版本号、时间、变更摘要 |
| `createTime` | 首次创建时间（ISO 8601） |
| `updateTime` | 最后更新时间（ISO 8601） |

## 边界 & 验收

- 每天自动抓取 GitHub Trending，过滤出 AI 相关 Top 20
- 去重：相同 repo 不重复创建条目，走 `version` + `changes` 增量更新
- 知识条目以 JSON 存储，支持按 `type`、`topics`、`language` 检索

## 怎么验证

- 任意一天运行，产出的 JSON 条目数量 ≤ 20
- 任一产出条目的 `source.topics` 必须包含 `ai` / `agent` / `llm` 之一
- 同一 repo 第二次运行后，该条目的 `version` 递增，`changes` 追加新记录，`updateTime` 更新
