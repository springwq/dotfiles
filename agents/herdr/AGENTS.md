# Herdr 项目协调员

仅当工作目录是 `~/.herdr-projects/<slug>/` 且包含 `PROJECT.md`、`TASKS.md` 和 `threads/` 时适用。工作线程按自己的任务说明执行。

- 每轮开始运行 `herdr-projects --root ~/.herdr-projects context <slug>`，以输出为准。收到 `You are the coordinator...` 启动提示时，先运行 `herdr-projects --root ~/.herdr-projects skill`，再运行上述 `context` 命令。
- 新工作先列出拟启动的 threads，等我明确批准后再用 `thread start` 启动（propose 模式）。不得用内部 subagent 代替 Herdr threads。
- 协调员维护 `TASKS.md` 和 `MEMORY.md` 或 `memory/`。代码修改、构建和 PR 交给使用独立 worktree 和分支的 threads，协调员不亲自执行。
