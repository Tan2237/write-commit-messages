---
name: write-commit-messages
license: LicenseRef-MITNC-1.0
description: Apply Conventional Commits-style prefix and message conventions when drafting, reviewing, correcting, or creating Git commit messages. Use whenever selecting a commit type, proposing a commit message, performing git commit, or checking whether a message matches the preferred local style. 支持中文请求，如“写提交信息”“帮我提交”“规范 commit message”。
---

# Write Commit Messages

## Workflow

1. Run `git status` and inspect recent history with `git log -30 --pretty=format:%s` when a repository is available (use `-50` or sample bodies with `%b` when checking body or scope conventions; ignore log errors when the repository has no commits yet).
2. Decide the intended file scope. If the user asks to create the commit, stage only files in scope; if the user only asks to draft or review a message, do not stage or commit anything.
3. Inspect the changes that will actually be committed: `git diff --cached` after staging, or the relevant `git diff` and file contents when only drafting.
4. Select exactly one primary prefix from the rules below and format the subject as `<type>[optional scope][optional !]: <description>`.
5. Verify lowercase type, one space after the colon, and no trailing period.
6. Before committing, run the repository's existing fast relevant checks (such as related unit tests or lint) when available. Skip heavy suites for docs-only changes and do not set up new test scaffolding just to commit.
7. Do not amend, push, or include unrelated files unless explicitly requested.

Repository-local conventions override optional details such as scope usage and body formatting. For the user's own projects, keep the required type prefix even when older commits omit it unless the user explicitly requests a different format. For third-party or upstream repositories whose history follows a strong different convention (such as `[JSC]` tags with bug URLs or Chinese prefixes like `新增：`), follow the local style or confirm with the user before committing instead of forcing a conventional prefix.

## Prefix Rules

- `feat:` - Add a user-visible capability, supported behavior, command, option, or integration.
- `fix:` - Correct a bug, regression, security flaw, broken test, CI failure, or incorrect behavior.
- `docs:` - Change only documentation, examples, comments intended as documentation, or usage guidance.
- `test:` - Add or reorganize tests without changing production behavior. Use `fix:` when a test change repairs a failing CI probe or accompanies a bug fix.
- `refactor:` - Restructure implementation without changing intended behavior.
- `ci:` - Change workflow files, Actions configuration, or CI-only automation.
- `perf:` - Improve performance without introducing a new feature.
- `chore:` - Perform maintenance that does not fit the types above, such as dependency or release housekeeping.
- `init:` - Create the initial project commit only.

Use an optional lowercase scope only when recent repository history already uses scopes or the user explicitly asks for one; otherwise omit the scope. Use `!` only for a genuine breaking change and explain the impact in a `BREAKING CHANGE:` footer or in the body.

## Selection Rules

- Choose the primary purpose or behavior outcome, not a list of touched files.
- Use `feat:` or `fix:` when tests and docs merely support a production change.
- Use `fix:` for a CI failure caused by faulty test code; use `ci:` only when the workflow configuration itself changes.
- Use `chore:` for build and dependency housekeeping (CMake option/config cleanup, routine dependency bumps); use `fix:` when a build or dependency change fixes a broken build or wrong dependency path.
- Split unrelated outcomes into separate commits instead of combining prefixes.
- Avoid bare subjects such as `Update tests`, `Harden quoting`, or `修复问题` without a prefix.

## Local Path Configuration (Advisory)

These are non-blocking style recommendations. Follow the project's existing conventions and the user's choices; do not rewrite project files or repository layout just to apply them.

- When this skill is used, if the relevant changes or commit message contain machine-specific local paths, local-only config files, nested reference checkouts, or unexpected gitlinks, remind the user once and let them decide whether to adjust or proceed. Do not block the commit or require cleanup.
- If the user asks for configuration advice, recommend one git-ignored, tool-neutral data config file inside the workspace (for example `local-paths.json`) or the project's existing unified local config mechanism for machine-local build, test, tool, and reference-checkout paths. Have each tool read the shared values directly and avoid duplicating them in tool-specific config files. Let explicit one-shot command-line arguments override local defaults. Environment variables are acceptable when the user prefers them.
- If the user asks for reference-repository guidance, recommend using an existing checkout outside the workspace for read-only source. In `AGENTS.md` or `README.md`, document its remote URL, branch, baseline full commit hash (plus a tag or version if available), config key names, and placeholder values. For exact comparisons, read the pinned revision directly (for example with `git show`) or use a detached worktree at that revision; a checkout path alone does not guarantee that its working tree matches the baseline.
- For build-required dependencies, recommend reproducible version pinning and verification through the project's existing mechanism, such as a submodule, package lockfile, or a documented full commit hash verified at configure time. Respect submodules, vendored dependencies, fixtures, and other explicit project layouts.

## Description Language

Choose the language of the description after the prefix in this priority order:

1. Explicit user request (for example "write the commit in English" or "用中文写").
2. Repository history: sample recent non-merge subjects (for example `git log -30 --no-merges --pretty=format:%s`). If one language clearly dominates (roughly 80% or more of substantive subjects), use that language.
3. System language fallback when the repository has no clear language preference: detect the OS locale (Windows PowerShell `(Get-Culture).Name`, or `powershell -NoProfile -Command "(Get-Culture).Name"` from bash; macOS `defaults read -g AppleLocale`; Linux `$LANG` or `locale`). Locales starting with `zh` (such as `zh-CN`, `zh-TW`) mean Chinese; otherwise use English. If detection fails, default to English.

## Description Style

- Keep it concise and specific: target at most 72 characters for English or about 50 Chinese characters including the prefix.
- State the purpose and outcome, never just which files changed: describe what behavior or goal the change serves. Avoid file-listing subjects such as `更新 README.md`, `修改了 parser.cpp`, or `feat: 更新了登录相关文件`. Carry module or subsystem names in the scope or body instead.
- Do not leave vague verbs unqualified (`优化`, `调整`, `处理`, `改进`, `update`, `improve`, `cleanup`): specify the concrete aspect or effect (for example `perf: 减少列表加载时的重复查询`, not `perf: 优化性能`).
- English: prefer an imperative verb, for example `fix: make CMD integration test Unicode-safe`.
- Chinese: state the concrete outcome directly, for example `fix: 修复 Windows 下的 Unicode 测试输出`.
- Preserve established technical capitalization such as CMD, MSYS2, UTF-8, API, and SKILL.md.
- When a path or module name adds useful context, prefer repository-relative paths, module or class names, or CMake/config variables alongside the purpose (for example `docs: 补充 README 中的离线安装步骤`, rather than a bare `docs: 更新 README`).
- Join at most two tightly related results with `and`, `与`, or `+`. For a third independent result, split into separate commits or move details to the body.
- When syncing changes from another repository, you may append the source short hash in full-width parentheses at the end (for example `fix: 同步上游圆弧拟合退化修正（37d6311）`) and mention the source branch in the body if useful.
- Do not end the subject with a period or Chinese full stop (`.` or `。`).

## Body, Footers, and Multi-line Commits

- Add a body only when the subject cannot carry the key context. Separate it from the subject with one blank line and use `- ` bullet points for concrete changes; keep English lines near 72 columns.
- Reference issues or tickets (such as `Refs #123`, `Closes #123`, or ZenTao IDs) only when the repository or user uses them; never invent ticket IDs.
- Do not add AI attribution lines (`Co-authored-by`, `Generated with`, etc.) unless the user explicitly asks for them.
- For multi-line messages on Windows, pass multiple `-m` flags (subject first, then body paragraphs) or use `git commit -F` with a message file. Never put literal `\n` sequences inside a single `-m` argument.

## Examples

Good:

```text
feat: add Base64 payload transport
fix: handle cross-device replace failures
docs: clarify safe-edit recovery steps
test: expand encoding edge-case coverage
refactor: extract shared test helpers
ci: switch test discovery to pytest
perf: optimize line-ending detection
perf: 减少列表加载时的重复查询
fix(parser): 修复空输入导致的解析崩溃
refactor: 拆分订单校验与价格计算逻辑
fix(cmd): 修复 Windows Unicode 输出
docs: 补充离线安装步骤与常见问题
docs: 记录原始参考仓库远端地址
fix: 同步上游圆弧拟合退化修正（37d6311）
```

Multi-line body example:

```text
feat: 同步上游几何结果溯源并支持遮罩面控制

- 面/线/拟合结果携带代表来源 sourceId
- 新增 maskOnly 选项：只参与遮挡，不输出几何
- 同步参考快照并扩展冒烟测试（1c25160）
```

Bad:

```text
Harden CMD quoting and shell tests
Update files
修复测试
feat: add feature.
feat: 添加接口并重构构建并修复日志和更新文档
fix: 修改了 parser.cpp
docs: 更新 README.md
feat: 更新了登录相关文件
perf: 优化性能
refactor: 调整代码结构
Fix: wrong type casing
docs: 更新 D:/work/my-project/docs 的说明
fix: 修复 C:\Users\<user>\Desktop 测试输出对齐问题
```

Before committing, verify the final prefixed subject against this pattern (and the length and punctuation rules):

```text
^(feat|fix|docs|test|refactor|ci|perf|chore|init)(\([a-z0-9_-]+\))?(!)?: (?:[^.\s。]|\S[^\n]*[^.\s。])$
```

If the user supplies a nonconforming message without explicitly requiring it verbatim, normalize the prefix format and briefly report the chosen message.
