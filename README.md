# write-commit-messages

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

一个用于起草、审查和创建 Git 提交信息的 Agent Skill，采用精简的 Conventional Commits 前缀规范（9 种类型），支持中英文提交描述。

## 特性

- **9 种前缀类型**：`feat`、`fix`、`docs`、`test`、`refactor`、`ci`、`perf`、`chore`、`init`
- **语言优先级**：用户明确要求 → 跟随当前仓库近期提交的主要语言 → 按操作系统语言回退（中文系统回退中文，其他回退英文）
- **目的优先的主题行**：写改动目的与效果而非罗列文件名或空泛动词（不写“更新 README”这类标题）；冒号后一个空格、大小写规范、末尾不加中英文句号，并附带自检正则
- **结构与细节约束**：scope 遵循仓库习惯、`!` 与 `BREAKING CHANGE:` 说明、body 要点列表
- **提交时路径提醒**：正常起草、审查或创建提交时，若发现改动或提交信息中的本机绝对路径、本地配置文件、嵌套参考仓库或意外 gitlink，简洁提醒一次；不阻断提交，是否调整由用户决定
- **统一本机配置**：用户询问时，推荐在工作区内用一个被 git 忽略、与工具无关的数据配置文件（如 `local-paths.json`），或通过项目已有统一机制管理构建、测试、工具和参考仓库路径；各工具直接读取共享值，避免重复配置，显式单次命令行参数可覆盖本地默认值；环境变量尊重用户偏好
- **参考与依赖基线**：只读参考源码优先使用工作区外已有 checkout，文档记录远端、分支、完整基准哈希、配置键名和占位示例，精确对照时直接读取固定提交；构建依赖通过项目已有机制固定并校验版本
- **尊重上游约定**：第三方或上游仓库已有强约定时，优先跟随本地风格或先确认
- **默认干净署名**：不自动添加 `Co-authored-by` 等 AI 署名，除非用户明确要求

## 安装

把本仓库克隆或复制到对应工具的 skills 目录下，并保持文件夹名为 `write-commit-messages`（仓库根目录即 `SKILL.md` 所在目录）：

```bash
# 通用共享目录（Kimi Code 等支持 .agents/skills 的工具）
git clone https://github.com/Tan2237/write-commit-messages.git ~/.agents/skills/write-commit-messages

# Codex
git clone https://github.com/Tan2237/write-commit-messages.git ~/.codex/skills/write-commit-messages

# Claude Code
git clone https://github.com/Tan2237/write-commit-messages.git ~/.claude/skills/write-commit-messages
```

安装后重启对应客户端（或让会话刷新 skill 列表）即可生效。日常直接说“帮我提交”“写个提交信息”，或用 `$write-commit-messages`（Codex）显式调用。

## 目录结构

```text
SKILL.md              # 规则主体与 frontmatter
agents/openai.yaml    # Codex UI 元数据（其他客户端可忽略）
LICENSE               # MITNC-1.0 License
```

## 自定义

所有规则集中在 `SKILL.md`：

- 想改默认语言行为：编辑 `Description Language` 一节。
- 想保留 AI 署名或调整前缀集合：编辑 `Body, Footers, and Multi-line Commits` 或 `Prefix Rules`（同步更新文末自检正则）。
- 与完整版 Conventional Commits 的差异：未收录 `build`、`style`、`revert`；构建配置与常规依赖整理归入 `chore:`，修复构建错误归入 `fix:`。

## License

采用 [MITNC-1.0](LICENSE)（`LicenseRef-MITNC-1.0`，即 MIT + NO CLAUDE License）。对所有人保留 MIT 式宽松授权，但明确排除 Anthropic, PBC 及其关联方、爬虫和相关训练/评估管线的使用权。该许可证属于 source-available，不属于 OSI 定义的开源协议。完整条款见 `LICENSE`。
