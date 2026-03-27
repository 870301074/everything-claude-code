# Everything Claude Code - 使用说明

一份完整的安装、配置和使用 Everything Claude Code 的指南。

---

## 目录

- [安装](#安装)
- [快速开始](#快速开始)
- [智能体 (Agents)](#智能体-agents)
- [命令 (Commands)](#命令-commands)
- [技能 (Skills)](#技能-skills)
- [规则 (Rules)](#规则-rules)
- [钩子 (Hooks)](#钩子-hooks)
- [MCP 配置](#mcp-配置)
- [包管理器设置](#包管理器设置)
- [高级用法](#高级用法)

---

## 安装

### 方式一：插件安装（推荐）

```bash
# 第一步：添加市场源
/plugin marketplace add affaan-m/everything-claude-code

# 第二步：安装插件
/plugin install everything-claude-code@everything-claude-code
```

### 方式二：手动克隆

```bash
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code
```

### 安装规则（两种方式都需要）

Claude Code 插件无法自动分发规则，需要手动安装：

```bash
# 根据你的语言安装规则
./install.sh typescript          # TypeScript/JavaScript
./install.sh python              # Python
./install.sh golang              # Go

# 同时安装多种语言
./install.sh typescript python golang

# 针对 Cursor IDE
./install.sh --target cursor typescript
```

规则会安装到 `~/.claude/rules/`（Cursor 则安装到 `.cursor/rules/`）。

---

## 快速开始

安装完成后，即可开始使用命令：

```bash
# 在实现前先规划功能
/plan "添加 OAuth 用户认证"

# 使用 TDD 方式编写代码
/tdd

# 审查你的代码变更
/code-review

# 修复构建错误
/build-fix

# 查看所有可用的插件命令
/plugin list everything-claude-code@everything-claude-code
```

---

## 智能体 (Agents)

智能体是 Claude Code 委派任务的专业子进程，自动运行并具备特定工具和专业知识。**你不需要直接调用智能体** — Claude Code 会在合适的时候自动使用它们，或者通过命令/技能触发。

| 智能体 | 用途 | 模型 |
|--------|------|------|
| **planner** | 功能实现规划 | Opus |
| **architect** | 系统设计和可扩展性决策 | Opus |
| **tdd-guide** | 测试驱动开发，确保 80%+ 覆盖率 | Sonnet |
| **code-reviewer** | 代码质量、安全性和可维护性审查 | Sonnet |
| **python-reviewer** | Python 专项审查（PEP 8、类型提示、惯用写法） | Sonnet |
| **go-reviewer** | Go 专项审查（并发、错误处理） | Sonnet |
| **security-reviewer** | OWASP Top 10、密钥检测、漏洞扫描 | Sonnet |
| **build-error-resolver** | TypeScript/构建错误修复（最小改动） | Sonnet |
| **go-build-resolver** | Go 构建、vet 和 lint 错误修复 | Sonnet |
| **e2e-runner** | Playwright 端到端测试和产物管理 | Sonnet |
| **refactor-cleaner** | 死代码清理（使用 knip/depcheck/ts-prune） | Sonnet |
| **database-reviewer** | PostgreSQL/Supabase 查询优化和 Schema 审查 | Sonnet |
| **doc-updater** | 文档和代码地图生成 | Haiku |

---

## 命令 (Commands)

在 Claude Code 中使用 `/命令名` 调用。按类别分组如下：

### 规划与架构

| 命令 | 说明 |
|------|------|
| `/plan` | 创建逐步实现计划，等待用户确认后执行 |
| `/orchestrate` | 多智能体顺序工作流，用于复杂任务（新功能/修复/重构） |

### 代码审查与质量

| 命令 | 说明 |
|------|------|
| `/code-review` | 全面的安全性和质量审查（针对未提交的变更） |
| `/python-review` | Python 专项审查（PEP 8、类型提示、安全） |
| `/go-review` | Go 专项审查（惯用模式、并发） |
| `/refactor-clean` | 死代码清理和合并 |

### 测试

| 命令 | 说明 |
|------|------|
| `/tdd` | 强制 TDD 工作流 — 先写测试，再实现 |
| `/e2e` | 使用 Playwright 生成和运行端到端测试 |
| `/test-coverage` | 分析和提升测试覆盖率 |
| `/go-test` | Go TDD 工作流，使用表驱动测试 |

### 构建与修复

| 命令 | 说明 |
|------|------|
| `/build-fix` | 逐步修复构建和 TypeScript 错误 |
| `/go-build` | 修复 Go 构建错误和 go vet 警告 |

### 数据库

| 命令 | 说明 |
|------|------|
| `/db-create` | 创建新数据库表（含迁移和 Schema） |

### 验证与学习

| 命令 | 说明 |
|------|------|
| `/verify` | 运行全面验证系统 |
| `/checkpoint` | 创建或验证工作流检查点 |
| `/eval` | 管理评估驱动的开发流程 |
| `/learn` | 从当前会话中提取可复用的模式 |
| `/learn-eval` | 提取模式，附带质量评估和保存位置决策 |
| `/skill-create` | 从 git 历史中分析并生成技能 |

### 本能管理 (Instinct)

| 命令 | 说明 |
|------|------|
| `/instinct-status` | 显示所有已学习的本能及其置信度 |
| `/instinct-import` | 从团队成员或外部来源导入本能 |
| `/instinct-export` | 导出你的本能供分享 |
| `/evolve` | 将相关本能聚合为技能/命令/智能体 |

### 多智能体编排

| 命令 | 说明 |
|------|------|
| `/pm2` | 多智能体编排的进程管理器 |
| `/multi-plan` | 多模型协同规划 |
| `/multi-execute` | 多模型协同执行 |
| `/multi-backend` | 后端多服务开发工作流 |
| `/multi-frontend` | 前端多服务开发工作流 |
| `/multi-workflow` | 复杂多服务工作流管理 |

### 文档与配置

| 命令 | 说明 |
|------|------|
| `/update-docs` | 从代码库更新项目文档 |
| `/update-codemaps` | 生成架构地图 |
| `/setup-pm` | 配置首选包管理器 |
| `/sessions` | 会话历史管理 |

---

## 技能 (Skills)

技能是 Claude Code 在相关场景下自动引用的知识模块。涵盖语言、框架、模式和工作流。**你不需要手动调用** — 它们会根据上下文自动激活。

### 语言相关

- **coding-standards** — TypeScript/JavaScript 最佳实践
- **java-coding-standards** — Java/Spring Boot 约定
- **cpp-coding-standards** — C++ Core Guidelines
- **python-patterns** — Python 惯用写法、PEP 8、类型提示
- **golang-patterns** — 地道的 Go 模式

### 框架相关

- **frontend-patterns** — React、Next.js、状态管理
- **backend-patterns** — Node.js、Express、API 路由
- **django-patterns / django-security / django-tdd / django-verification** — Django 生态
- **springboot-patterns / springboot-security / springboot-tdd / springboot-verification** — Spring Boot 生态
- **jpa-patterns** — JPA/Hibernate ORM 模式

### 测试

- **tdd-workflow** — TDD 原则和 80%+ 覆盖率要求
- **e2e-testing** — Playwright 模式和 Page Object Model
- **python-testing** — pytest、fixtures、mocking
- **golang-testing** — 表驱动测试、基准测试、模糊测试
- **cpp-testing** — GoogleTest/CTest、覆盖率、sanitizers

### 数据库与基础设施

- **postgres-patterns** — PostgreSQL 优化和索引
- **database-migrations** — 跨 ORM 的迁移最佳实践
- **clickhouse-io** — ClickHouse 分析和查询优化
- **docker-patterns** — 容器安全、网络、卷
- **deployment-patterns** — CI/CD、健康检查、回滚

### 架构与设计

- **api-design** — REST API 设计、版本控制、限流
- **security-review** — 安全检查清单和密钥管理
- **security-scan** — AgentShield 配置扫描
- **content-hash-cache-pattern** — SHA-256 缓存与自动失效
- **cost-aware-llm-pipeline** — LLM 成本优化和模型路由

### 高级工作流

- **continuous-learning / continuous-learning-v2** — 自动提取和演化模式
- **iterative-retrieval** — 子智能体的渐进式上下文精炼
- **strategic-compact** — 手动上下文压缩指导
- **verification-loop** — 全面验证系统
- **eval-harness** — 正式评估框架
- **search-first** — 先研究后编码的工作流
- **regex-vs-llm-structured-text** — 正则 vs LLM 文本解析决策框架

### 移动端 / Swift

- **swift-actor-persistence** — 使用 Actor 的线程安全数据持久化
- **swift-protocol-di-testing** — 基于协议的依赖注入

### 其他

- **nutrient-document-processing** — PDF/DOCX/XLSX 处理和 OCR
- **configure-ecc** — Everything Claude Code 交互式安装器
- **project-guidelines-example** — 项目特定技能模板
- **skill-stocktake** — 技能和命令质量审计

---

## 规则 (Rules)

规则是 Claude Code 在每次交互中始终遵循的准则。按范围组织：

### 通用规则（语言无关）

安装任何语言时自动包含。位于 `rules/common/`：

| 文件 | 说明 |
|------|------|
| **coding-style.md** | 不可变性、文件组织、错误处理 |
| **git-workflow.md** | 提交格式、PR 流程、功能开发流程 |
| **testing.md** | 最低 80% 覆盖率、TDD 方法论 |
| **performance.md** | 模型选择（Haiku/Sonnet/Opus）、上下文管理 |
| **patterns.md** | 仓库模式、API 响应格式、骨架项目 |
| **hooks.md** | 钩子类型、自动授权权限、TodoWrite 用法 |
| **security.md** | 密钥管理、强制安全检查 |
| **agents.md** | 智能体使用和委派准则 |

### 语言专属规则

根据你的技术栈选择：

- **typescript/** — TypeScript/JavaScript 编码风格、测试、模式、钩子、安全
- **python/** — Python 编码风格、测试、模式、钩子、安全
- **golang/** — Go 编码风格、测试、模式、钩子、安全

---

## 钩子 (Hooks)

钩子是在特定 Claude Code 事件上触发的自动化操作。配置在 `hooks/hooks.json` 中。

### 工具执行前钩子 (PreToolUse)

| 钩子 | 触发条件 | 行为 |
|------|----------|------|
| 开发服务器 tmux 检查 | `npm run dev` | 在 tmux 外执行时阻止，确保日志可访问 |
| 长时间命令提醒 | npm install、yarn、docker、pytest 等 | 建议使用 tmux 运行长命令 |
| Git push 提醒 | `git push` | 推送前提醒审查变更 |
| Markdown 阻止器 | 创建 .md 文件 | 阻止创建不必要的文档文件 |
| 压缩建议 | 定期触发 | 在逻辑间隔建议进行上下文压缩 |

### 会话钩子

| 钩子 | 触发条件 | 行为 |
|------|----------|------|
| 会话开始 | 新会话启动 | 加载之前的上下文，检测包管理器 |
| 压缩前 | 上下文压缩前 | 保存上下文状态 |

### 工具执行后钩子 (PostToolUse)

| 钩子 | 触发条件 | 行为 |
|------|----------|------|
| PR 日志记录 | PR 被创建 | 记录 PR URL 并提供审查命令 |
| 构建完成通知 | 构建完成 | 异步构建分析完成时通知 |

### 自定义钩子

编辑 `hooks/hooks.json` 来添加、修改或删除钩子。每个钩子包含：
- **matcher** — 触发条件（如 `tool == "Bash" && tool_input.command matches "npm run dev"`）
- **hooks** — 动作数组（要执行的命令或要显示的通知）

---

## MCP 配置

预配置的 MCP（模型上下文协议）服务器集成，位于 `mcp-configs/mcp-servers.json`：

- **GitHub** — PR/Issue 管理、仓库操作
- **Firecrawl** — 网页抓取和爬取
- **Supabase** — 数据库操作
- **Anthropic** — Claude API 集成

将你需要的配置复制到项目的 `.claude/mcp-servers.json` 中。

---

## 包管理器设置

插件按以下优先级自动检测你的包管理器：

1. `CLAUDE_PACKAGE_MANAGER` 环境变量
2. `.claude/package-manager.json`（项目级）
3. `package.json` 中的 `packageManager` 字段
4. 锁文件检测（package-lock.json、yarn.lock、pnpm-lock.yaml、bun.lockb）
5. `~/.claude/package-manager.json`（全局）
6. 系统中第一个可用的包管理器

### 手动配置

```bash
# 环境变量
export CLAUDE_PACKAGE_MANAGER=pnpm

# 全局配置
node scripts/setup-package-manager.js --global pnpm

# 项目配置
node scripts/setup-package-manager.js --project bun

# 检测当前设置
node scripts/setup-package-manager.js --detect

# 或使用命令
/setup-pm
```

---

## 高级用法

### 持续学习

从编码会话中提取模式并持续演化：

```bash
# 在高效的会话结束后，提取模式
/learn

# 带质量评估
/learn-eval

# 查看已学到的内容
/instinct-status

# 与团队成员分享本能
/instinct-export
/instinct-import

# 将本能演化为可复用的技能
/evolve
```

### 多智能体编排

对于复杂任务，使用多智能体命令协调多个 Claude 实例：

```bash
# 多模型协同规划
/multi-plan "重新设计认证系统"

# 编排执行
/multi-execute

# 后端专项编排
/multi-backend "为 API 端点添加缓存层"

# 前端专项编排
/multi-frontend "实现带实时更新的仪表盘"
```

### 上下文模式

使用 `contexts/` 目录中的上下文文件切换 Claude 的行为模式：

- **dev.md** — 开发模式（专注于实现）
- **review.md** — 审查模式（专注于质量）
- **research.md** — 研究/探索模式（专注于发现）

### 示例配置

`examples/` 目录提供了真实世界的 `CLAUDE.md` 模板：

- **CLAUDE.md** — 通用项目模板
- **user-CLAUDE.md** — 用户级配置
- **saas-nextjs-CLAUDE.md** — SaaS 项目（Next.js + Supabase + Stripe）
- **go-microservice-CLAUDE.md** — Go 微服务（gRPC + PostgreSQL）
- **django-api-CLAUDE.md** — Django REST API（DRF + Celery）
- **rust-api-CLAUDE.md** — Rust API（Axum + SQLx + PostgreSQL）

### 运行测试

```bash
# 运行所有测试
node tests/run-all.js

# 运行单个测试文件
node tests/lib/utils.test.js
node tests/lib/package-manager.test.js
node tests/hooks/hooks.test.js
```

---

## 翻译

文档提供多种语言版本：

- [English](../../README.md)
- [简体中文](../../README.zh-CN.md)
- [繁體中文](../zh-TW/README.md)
- [日本語](../ja-JP/README.md)
