# AGENTS.md — AI 知识库

## 项目概述

每天自动抓取 GitHub Trending 中的 AI 相关仓库，用 Agent 分析其解决的问题与可复用框架，产出结构化 JSON 知识条目，并持续跟踪同一仓库的版本变化。

## 技术栈

> 待定，项目启动后填写。示例：Python 3.12 / requests / httpx / pytest

## 项目结构

> 待定，项目启动后填写。示例：
> ```
> src/
>   fetcher.py       # GitHub Trending 抓取 + 过滤
>   analyzer.py      # Agent 分析逻辑
>   storage.py       # JSON 条目读写 + 去重 + 版本管理
>   schema.py        # 数据模型定义
> data/              # JSON 知识条目存放
> specs/             # 产品文档
> tests/
> ```

## 核心工作流

```
GitHub Trending API
  → 抓取 Top 20
    → 按 topics 过滤 (ai / agent / llm)
      → Agent 分析 (解决问题 + 可复用框架)
        → 生成 JSON 条目
          → 去重 & 版本管理
            → 写入 data/ 目录
```

## 数据模型

详见 `specs/project-vision.md` 中的 Schema 定义，关键约束：

- `type` 必须为枚举值：`framework | tool | agent | llm | mcp`
- `desc` ≤ 200 字
- `source.topics` 必须含 `ai`/`agent`/`llm` 之一
- 相同 `source.repoName` 不创建新条目，走 `version` 递增 + `changes` 追加
- 时间字段统一用 ISO 8601 UTC

## 边界约束

- **只抓 GitHub Trending**，不碰其他数据源
- **只分析 README/文档**，不 clone、不执行、不静态分析代码
- **只产出 JSON**，不做 UI / 前端
- **不生成代码**，不给实现方案
- **不做跨仓库关联**，每个条目独立
- **不处理非 AI 仓库**，直接跳过

## 编码约定

> 待定，项目启动后填写。示例：
> - Python 代码用 Ruff 格式化
> - 类型注解必须完整
> - 公开函数必须有 docstring
> - 单测覆盖率 ≥ 80%

## 测试 & 验证

> 待定，项目启动后填写。示例：
> ```
> pytest                   # 运行全部测试
> ruff check .             # 代码检查
> ```

验收标准（来自 spec）：

| # | 验收项 |
|---|--------|
| 1 | 任意一天运行，产出 JSON 条目数 ≤ 20 |
| 2 | 任一产出条目的 `source.topics` 含 `ai`/`agent`/`llm` 之一 |
| 3 | 同一 repo 第二次运行后 `version` 递增、`changes` 追加、`updateTime` 更新 |
