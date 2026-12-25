# long-generation-timeout-alignment

Align timeouts across every layer for long-running generation, and prefer async jobs with polling.

对齐长耗时生成在每一层的超时预算，并优先采用异步任务加轮询。

## Usage / 使用

Copy `SKILL.md` into your agent's skills directory (or reference it from your agent instructions), then invoke it by name when the task matches its description.

将 `SKILL.md` 放入你的智能体技能目录（或在智能体指令中引用它），任务符合其描述时按名称调用。

## Example / 示例

A generation takes 90s: measure it, set proxy/fetch/backend timeouts above it with margin, or return a job id and poll to a terminal state.

## License

Apache-2.0 — see [LICENSE](LICENSE).

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=long-generation-timeout-alignment).
