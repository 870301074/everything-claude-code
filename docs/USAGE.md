# Everything Claude Code - Usage Instructions

A comprehensive guide to installing, configuring, and using Everything Claude Code.

---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Agents](#agents)
- [Commands](#commands)
- [Skills](#skills)
- [Rules](#rules)
- [Hooks](#hooks)
- [MCP Configurations](#mcp-configurations)
- [Package Manager Setup](#package-manager-setup)
- [Advanced Usage](#advanced-usage)

---

## Installation

### Method 1: Plugin Install (Recommended)

```bash
# Step 1: Add the marketplace
/plugin marketplace add affaan-m/everything-claude-code

# Step 2: Install the plugin
/plugin install everything-claude-code@everything-claude-code
```

### Method 2: Manual Clone

```bash
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code
```

### Install Rules (Required for Both Methods)

Claude Code plugins cannot distribute rules automatically. Install them manually:

```bash
# Install rules for your language(s)
./install.sh typescript          # TypeScript/JavaScript
./install.sh python              # Python
./install.sh golang              # Go

# Multiple languages at once
./install.sh typescript python golang

# Target Cursor IDE instead of Claude Code
./install.sh --target cursor typescript
```

Rules are installed to `~/.claude/rules/` (or `.cursor/rules/` for Cursor).

---

## Quick Start

After installation, start using commands immediately:

```bash
# Plan a feature before implementing
/plan "Add user authentication with OAuth"

# Write code with TDD
/tdd

# Review your changes
/code-review

# Fix build errors
/build-fix

# List all available plugin commands
/plugin list everything-claude-code@everything-claude-code
```

---

## Agents

Agents are specialized subprocesses that Claude Code delegates tasks to. They run autonomously with specific tools and expertise. **You don't invoke agents directly** — Claude Code automatically uses them when appropriate, or commands/skills trigger them.

| Agent | Purpose | Model |
|-------|---------|-------|
| **planner** | Feature implementation planning | Opus |
| **architect** | System design and scalability decisions | Opus |
| **tdd-guide** | Test-driven development enforcement (80%+ coverage) | Sonnet |
| **code-reviewer** | Code quality, security, and maintainability review | Sonnet |
| **python-reviewer** | Python-specific review (PEP 8, type hints, idioms) | Sonnet |
| **go-reviewer** | Go-specific review (concurrency, error handling) | Sonnet |
| **security-reviewer** | OWASP Top 10, secrets detection, vulnerability scanning | Sonnet |
| **build-error-resolver** | TypeScript/build error fixes with minimal diffs | Sonnet |
| **go-build-resolver** | Go build, vet, and linter error resolution | Sonnet |
| **e2e-runner** | Playwright E2E testing with artifact management | Sonnet |
| **refactor-cleaner** | Dead code cleanup using knip/depcheck/ts-prune | Sonnet |
| **database-reviewer** | PostgreSQL/Supabase query optimization and schema review | Sonnet |
| **doc-updater** | Documentation and codemap generation | Haiku |

---

## Commands

Commands are invoked with `/command-name` in Claude Code. Here is the full list organized by category:

### Planning & Architecture

| Command | Description |
|---------|-------------|
| `/plan` | Create a step-by-step implementation plan. Waits for user confirmation. |
| `/orchestrate` | Multi-agent sequential workflow for complex tasks (feature/bugfix/refactor) |

### Code Review & Quality

| Command | Description |
|---------|-------------|
| `/code-review` | Comprehensive security and quality review of uncommitted changes |
| `/python-review` | Python-focused review (PEP 8, type hints, security) |
| `/go-review` | Go-focused review (idiomatic patterns, concurrency) |
| `/refactor-clean` | Dead code cleanup and consolidation |

### Testing

| Command | Description |
|---------|-------------|
| `/tdd` | Enforce TDD workflow — write tests first, then implement |
| `/e2e` | Generate and run E2E tests with Playwright |
| `/test-coverage` | Analyze and improve test coverage |
| `/go-test` | Go TDD workflow with table-driven tests |

### Build & Fix

| Command | Description |
|---------|-------------|
| `/build-fix` | Incrementally fix build and TypeScript errors |
| `/go-build` | Fix Go build errors and go vet warnings |

### Database

| Command | Description |
|---------|-------------|
| `/db-create` | Create new database table with migration and schema |

### Verification & Learning

| Command | Description |
|---------|-------------|
| `/verify` | Run comprehensive verification system |
| `/checkpoint` | Create or verify workflow checkpoints |
| `/eval` | Manage eval-driven development |
| `/learn` | Extract reusable patterns from the current session |
| `/learn-eval` | Extract patterns with quality gate and save location decision |
| `/skill-create` | Generate skills from git history analysis |

### Instinct Management

| Command | Description |
|---------|-------------|
| `/instinct-status` | Show all learned instincts with confidence levels |
| `/instinct-import` | Import instincts from teammates or external sources |
| `/instinct-export` | Export your instincts for sharing |
| `/evolve` | Cluster related instincts into skills/commands/agents |

### Multi-Agent Orchestration

| Command | Description |
|---------|-------------|
| `/pm2` | Process manager for multi-agent orchestration |
| `/multi-plan` | Multi-model collaborative planning |
| `/multi-execute` | Multi-model collaborative execution |
| `/multi-backend` | Backend-focused multi-service development |
| `/multi-frontend` | Frontend-focused multi-service development |
| `/multi-workflow` | Complex multi-service workflow management |

### Documentation & Configuration

| Command | Description |
|---------|-------------|
| `/update-docs` | Update project documentation from codebase |
| `/update-codemaps` | Generate architectural maps |
| `/setup-pm` | Configure preferred package manager |
| `/sessions` | Session history management |

---

## Skills

Skills are knowledge modules that Claude Code references automatically when relevant. They cover languages, frameworks, patterns, and workflows. You don't need to invoke them — they activate based on context.

### Language-Specific

- **coding-standards** — TypeScript/JavaScript best practices
- **java-coding-standards** — Java/Spring Boot conventions
- **cpp-coding-standards** — C++ Core Guidelines
- **python-patterns** — Pythonic idioms, PEP 8, type hints
- **golang-patterns** — Idiomatic Go patterns

### Framework-Specific

- **frontend-patterns** — React, Next.js, state management
- **backend-patterns** — Node.js, Express, API routes
- **django-patterns / django-security / django-tdd / django-verification** — Django ecosystem
- **springboot-patterns / springboot-security / springboot-tdd / springboot-verification** — Spring Boot ecosystem
- **jpa-patterns** — JPA/Hibernate ORM patterns

### Testing

- **tdd-workflow** — TDD principles and 80%+ coverage enforcement
- **e2e-testing** — Playwright patterns and Page Object Model
- **python-testing** — pytest, fixtures, mocking
- **golang-testing** — Table-driven tests, benchmarks, fuzzing
- **cpp-testing** — GoogleTest/CTest, coverage, sanitizers

### Database & Infrastructure

- **postgres-patterns** — PostgreSQL optimization and indexing
- **database-migrations** — Migration best practices across ORMs
- **clickhouse-io** — ClickHouse analytics and query optimization
- **docker-patterns** — Container security, networking, volumes
- **deployment-patterns** — CI/CD, health checks, rollbacks

### Architecture & Design

- **api-design** — REST API design, versioning, rate limiting
- **security-review** — Security checklist and secrets management
- **security-scan** — AgentShield configuration scanning
- **content-hash-cache-pattern** — SHA-256 caching with auto-invalidation
- **cost-aware-llm-pipeline** — LLM cost optimization and model routing

### Advanced Workflows

- **continuous-learning / continuous-learning-v2** — Extract and evolve patterns automatically
- **iterative-retrieval** — Progressive context refinement for subagents
- **strategic-compact** — Manual context compaction guidance
- **verification-loop** — Comprehensive verification system
- **eval-harness** — Formal evaluation framework
- **search-first** — Research-before-coding workflow
- **regex-vs-llm-structured-text** — Decision framework for parsing approaches

### Mobile / Swift

- **swift-actor-persistence** — Thread-safe data persistence with actors
- **swift-protocol-di-testing** — Protocol-based dependency injection

### Other

- **nutrient-document-processing** — PDF/DOCX/XLSX processing and OCR
- **configure-ecc** — Interactive installer for Everything Claude Code
- **project-guidelines-example** — Template for project-specific skills
- **skill-stocktake** — Audit skills and commands for quality

---

## Rules

Rules are always-on guidelines that Claude Code follows during every interaction. They are organized by scope:

### Common Rules (Language-Agnostic)

Installed automatically with any language. Located in `rules/common/`:

- **coding-style.md** — Immutability, file organization, error handling
- **git-workflow.md** — Commit format, PR process, feature flow
- **testing.md** — 80% minimum coverage, TDD methodology
- **performance.md** — Model selection (Haiku/Sonnet/Opus), context management
- **patterns.md** — Repository pattern, API response format, skeleton projects
- **hooks.md** — Hook types, auto-accept permissions, TodoWrite usage
- **security.md** — Secret management, mandatory security checks
- **agents.md** — Agent usage and delegation guidelines

### Language-Specific Rules

Choose based on your tech stack:

- **typescript/** — TypeScript/JavaScript coding style, testing, patterns, hooks, security
- **python/** — Python coding style, testing, patterns, hooks, security
- **golang/** — Go coding style, testing, patterns, hooks, security

---

## Hooks

Hooks are automations that trigger on specific Claude Code events. They are configured in `hooks/hooks.json`.

### Pre-Tool Hooks (Before Execution)

| Hook | Trigger | Behavior |
|------|---------|----------|
| Dev server in tmux | `npm run dev` | Blocks execution outside tmux to ensure log access |
| Long-running reminder | npm install, yarn, docker, pytest, etc. | Suggests using tmux for long commands |
| Git push reminder | `git push` | Reminds to review changes before pushing |
| Markdown blocker | Creating .md files | Prevents unnecessary documentation file creation |
| Suggest compaction | Periodic | Suggests context compaction at logical intervals |

### Session Hooks

| Hook | Trigger | Behavior |
|------|---------|----------|
| Session start | New session begins | Loads previous context and detects package manager |
| Pre-compact | Before compaction | Saves context state |

### Post-Tool Hooks

| Hook | Trigger | Behavior |
|------|---------|----------|
| PR logging | PR created | Logs PR URL and provides review command |
| Build notification | Build completes | Notifies when async build analysis finishes |

### Customizing Hooks

Edit `hooks/hooks.json` to add, modify, or remove hooks. Each hook has:
- **matcher** — Condition to trigger (e.g., `tool == "Bash" && tool_input.command matches "npm run dev"`)
- **hooks** — Array of actions (command to run or notification to show)

---

## MCP Configurations

Pre-configured MCP (Model Context Protocol) server integrations in `mcp-configs/mcp-servers.json`:

- **GitHub** — PR/issue management, repository operations
- **Firecrawl** — Web scraping and crawling
- **Supabase** — Database operations
- **Anthropic** — Claude API integration

Copy the configurations you need into your project's `.claude/mcp-servers.json`.

---

## Package Manager Setup

The plugin auto-detects your package manager with this priority:

1. `CLAUDE_PACKAGE_MANAGER` environment variable
2. `.claude/package-manager.json` (project-level)
3. `package.json` `packageManager` field
4. Lock file detection (package-lock.json, yarn.lock, pnpm-lock.yaml, bun.lockb)
5. `~/.claude/package-manager.json` (global)
6. First available package manager

### Manual Configuration

```bash
# Environment variable
export CLAUDE_PACKAGE_MANAGER=pnpm

# Global config
node scripts/setup-package-manager.js --global pnpm

# Project config
node scripts/setup-package-manager.js --project bun

# Detect current setting
node scripts/setup-package-manager.js --detect

# Or use the command
/setup-pm
```

---

## Advanced Usage

### Continuous Learning

Extract patterns from your coding sessions and evolve them over time:

```bash
# After a productive session, extract patterns
/learn

# With quality evaluation
/learn-eval

# Check what you've learned
/instinct-status

# Share instincts with teammates
/instinct-export
/instinct-import

# Evolve instincts into reusable skills
/evolve
```

### Multi-Agent Orchestration

For complex tasks, use multi-agent commands to coordinate multiple Claude instances:

```bash
# Plan with multiple models
/multi-plan "Redesign the authentication system"

# Execute with orchestrated agents
/multi-execute

# Backend-specific orchestration
/multi-backend "Add caching layer to API endpoints"

# Frontend-specific orchestration
/multi-frontend "Implement dashboard with real-time updates"
```

### Contexts

Use context files in `contexts/` to switch Claude's behavior mode:

- **dev.md** — Development mode (focused on implementation)
- **review.md** — Code review mode (focused on quality)
- **research.md** — Research/exploration mode (focused on discovery)

### Example Configurations

Real-world `CLAUDE.md` templates are provided in `examples/`:

- **CLAUDE.md** — Generic project template
- **user-CLAUDE.md** — User-level configuration
- **saas-nextjs-CLAUDE.md** — SaaS with Next.js + Supabase + Stripe
- **go-microservice-CLAUDE.md** — Go microservice with gRPC + PostgreSQL
- **django-api-CLAUDE.md** — Django REST API with DRF + Celery
- **rust-api-CLAUDE.md** — Rust API with Axum + SQLx + PostgreSQL

### Running Tests

```bash
# Run all tests
node tests/run-all.js

# Run individual test files
node tests/lib/utils.test.js
node tests/lib/package-manager.test.js
node tests/hooks/hooks.test.js
```

---

## Translations

Documentation is available in multiple languages:

- [English](../README.md)
- [简体中文](../README.zh-CN.md)
- [繁體中文](zh-TW/README.md)
- [日本語](ja-JP/README.md)
