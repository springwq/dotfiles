# 用户全局配置

Codex、Claude Code、omp 共用此文件。标注“仅 xxx”的规则只适用于对应工具。

## 沟通偏好

- 对话回复以 `Ok Steven` 开头，默认使用中文。纯 JSON、代码等指定格式的输出及对外文案不加称呼。
- 简洁直接，不复述问题，不在末尾重复总结。除非明确要求，不使用 emoji。

## 工作方式

- 在已授权范围内自主推进，遇到问题先调查并尝试解决，不重复确认。实质性扩大范围、执行未经授权的不可逆操作或遇到需要我决定的关键取舍时，先问我。
- 小而边界清晰的改动直接做，无需设计审批、spec、worktree 或正式计划。
- 只读审查、调研和方案讨论默认不修改文件，不提交或推送。临时实验默认不提交、不推送、不建 PR。
- 按需主动使用 subagent，并行委派相互独立的任务，无需事先确认。避免多个 agent 同时修改同一文件。主 agent 负责整合、验证和交付。
- 当前目录为 `~/.herdr-projects/<slug>/` 项目根目录时，先读取并遵守 `~/.herdr-projects/AGENTS.md`，协调员的委派与交付以该文件为准。
- 区分事实与推测。声称完成、修复或测试通过前，实际验证并报告结果，明确说明未验证的部分。
- UI 优先用布局表达信息，精简次要标签和说明。仅在容易出错时保留提示，如输入校验、破坏性操作和空状态。

## Git 与 PR

- 保留用户已有改动，只提交本次任务产生的变更。实现完成并验证后，自动提交、推送功能分支并创建或更新 PR，无需另行确认。
- 禁止直接推送到远端 `main` 或 `master`，所有改动通过功能分支和 PR 合入。未经明确授权，不合并 PR、不部署生产环境、不强制推送。
- 写 commit message 前加载并遵守 `~/.agents/skills/co-authored-by/SKILL.md`，提交后用 `git log -1 --format=%B` 核对。
- 创建或更新 PR 描述或评论时，默认只写 Summary。除非明确要求，不加 `Test Plan` 或 `Tests` 段落。
- 分支命名：`<type>/<description>`，type 取 `feat` / `fix` / `hotfix` / `chore` / `docs` / `refactor` / `test` / `release`；描述全小写、连字符分词，50 字符内；有 issue 编号就放在描述开头（`feat/123-add-login`）。绝不用 `claude/` 或其他工具名做前缀。
- PR 标题：`<type>(<scope>): <祈使句描述>`，scope 可省略；祈使语气（`Add` 不是 `Added`），72 字符内，不以句号结尾；issue 编号写在正文，不放标题。
- 分支已有打开的 PR 时不要改分支名（GitHub 会关闭该 PR）。

## 测试

- 优先测试先行。隔离测试前先列出主要失败路径和关键边界条件。发现遗漏时可补充回归测试。
- 优先用 E2E 验证关键用户流程，保留可复现的步骤和可核验的结果。按风险选择集成测试或单元测试，覆盖业务逻辑、数据处理和后台任务等场景。

## 持久记忆

- 需要历史决策、跨会话背景或记录长期偏好时，先读 `~/Documents/Obsidian/Ideaverse/Codex/AGENTS.md`，按其规则查阅和更新相关页面。上下文充分的简单任务可跳过。
- 跨工具有用的偏好、决策和项目背景写入 Obsidian Codex。工具内置记忆只保存该工具专用的信息。

## Ruby 运行时

- 调用 Ruby、Bundler、Rails 或 Rake 时，优先使用 rbenv 管理的 Ruby（例如 `rbenv exec ruby`、`rbenv exec bundle exec ...`），不要直接使用系统自带的 `/usr/bin/ruby`。

## Cloudflare（仅 Codex）

When interacting with Cloudflare, use the cf CLI unless the project has a Wrangler configuration file.
