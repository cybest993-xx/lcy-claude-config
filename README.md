# LCY Claude Code Config

一套完整的 Claude Code 配置体系，包含 Agent 编排、TDD、安全审查、代码规范等规则。

## 特性

- **Agent 编排** - 多智能体并行任务执行
- **TDD 工作流** - 测试驱动开发，80%+ 覆盖率
- **安全审查** - 提交前安全检查清单
- **代码规范** - 不可变性、文件组织、错误处理
- **性能优化** - 模型选择策略、上下文管理
- **Git 工作流** - 规范化提交、PR 流程

## 安装

### 方式一：通过 Claude Code 插件市场

```bash
claude plugins install lcy-claude-config
```

### 方式二：手动安装

1. 克隆仓库到本地：

```bash
git clone https://github.com/YOUR_USERNAME/lcy-claude-config.git
```

2. 将 `rules/` 目录复制到 `~/.claude/rules/`：

```bash
cp -r lcy-claude-config/rules/* ~/.claude/rules/
```

3. 将 `skills/` 目录复制到 `~/.claude/skills/`：

```bash
cp -r lcy-claude-config/skills/* ~/.claude/skills/
```

## 依赖插件

本配置依赖以下插件，请确保已安装：

| 插件 | 用途 | 安装命令 |
|------|------|----------|
| everything-claude-code | 增强功能集 | `claude plugins install everything-claude-code` |
| context7 | 文档查询 | `claude plugins install context7` |
| mgrep | 混合搜索 | `claude plugins install mgrep` |

可选插件：

| 插件 | 用途 |
|------|------|
| frontend-design | 前端设计 |
| typescript-lsp | TypeScript 语言支持 |

## 配置

### MCP 服务器

参考 `mcp-servers.json` 模板配置你的 MCP 服务器。

1. 复制模板到 `~/.claude/mcp.json`
2. 替换所有 `YOUR_*` 占位符为实际值

### Settings

参考 `settings-template.json` 配置你的 `~/.claude/settings.json`。

需要配置的环境变量：
- `ANTHROPIC_AUTH_TOKEN` - Anthropic API Token
- `ANTHROPIC_BASE_URL` - API 基础 URL（可选，用于代理）

## 规则说明

| 规则文件 | 说明 |
|----------|------|
| `agents.md` | Agent 编排和并行任务执行 |
| `coding-style.md` | 不可变性、文件组织、错误处理 |
| `git-workflow.md` | 提交格式、PR 流程、TDD 工作流 |
| `hooks.md` | PreToolUse/PostToolUse 钩子配置 |
| `patterns.md` | API 响应格式、仓库模式、骨架项目 |
| `performance.md` | 模型选择策略、上下文窗口管理 |
| `security.md` | 安全检查清单、密钥管理 |
| `testing.md` | 80% 覆盖率要求、TDD 流程 |

## Skills

### openclaw-patterns

从 OpenClaw 项目提取的架构模式，适用于构建：
- 多通道消息集成系统
- 本地优先的 AI 助手
- 多智能体协调系统
- 安全隔离的 AI 应用

## 使用示例

### Agent 编排

复杂任务自动使用 planner agent：

```
用户：实现用户认证功能
Claude：[自动调用 planner agent 创建实施计划]
```

### TDD 工作流

新功能开发自动使用 tdd-guide agent：

```
用户：添加邮箱验证功能
Claude：[自动调用 tdd-guide agent，先写测试再实现]
```

### 安全审查

提交前自动运行安全检查：

```
用户：提交这些更改
Claude：[运行安全检查清单，确认无硬编码密钥]
```

## 许可证

MIT

## 作者

LCY
