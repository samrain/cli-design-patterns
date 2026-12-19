# CLI Design Patterns

一套可复用、可迭代的「命令行工具（CLI）设计模式」与「开工/交付检查清单」。

分两份入口：

- 人类协作者看本文件（`README.md`）；
- AI 编码 Agent 看 `AGENTS.md`（机器版入口）。

## 定位

这套模式回答三个问题：

1. **开工前**：这个 CLI 值得做成长期工具，还是一次性脚本？外部依赖摸清了吗？
2. **写的时候**：怎么组织代码，让「会变的」和「不该变的」隔开？不可逆动作怎么收得住？
3. **跑错的时候**：能不能知道、能不能收住、能不能说清楚发生了什么？

> 一句话：CLI 的价值不在于「能跑通」，而在于**跑错时你能知道、能收住、能说清楚**。

## 目录

| 文件 | 给谁 | 内容 |
|---|---|---|
| `AGENTS.md` | AI Agent | 跨 Agent 统一入口，写 CLI 前先读 |
| `patterns/principles.md` | 人 + Agent | 语言无关的核心设计原则（每条带来源） |
| `patterns/checklist.md` | 人 + Agent | 分级检查清单：必守底线 / 强烈建议 / 按场景可选 |
| `appendix/go.md` | 人 + Agent | Go 语言特例（结构体注入、单二进制、依赖升级） |
| `CHANGELOG.md` | 人 | 迭代历史 |

## 怎么用

### 让 Agent 用

- **WPS Comate**：通过同名薄壳 Skill 自动加载（Skill 只指向本仓库，内容以这里为唯一事实源）。
- **Claude Code / Codex / WorkBuddy / Cursor 等**：仓库根目录的 `AGENTS.md` 会被这些工具自动读取，无需额外配置。

### 人直接看

从 `patterns/principles.md` 开始；写新 CLI 前过一遍 `patterns/checklist.md`。

## 迭代

每次一个 CLI 项目做完，说一句「复盘」，Agent 会把这次的新教训提炼成模式候选，你确认后合并进本仓库并更新 `CHANGELOG.md`。

原则：**只增不减，但每条可被新证据修正或推翻**——每条模式都带来源，可追溯、可被推翻。

## 语言覆盖

- 核心原则：语言无关。
- 语言附录：当前只有 Go（`appendix/go.md`）。Python / TypeScript 等按需补充。
