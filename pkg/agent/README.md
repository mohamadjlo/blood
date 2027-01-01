# agent

Pure-Blood, zero-unsafe, effect-driven AI agent runtime layered on `pkg/mcp` (`caps: []`).

Built around Blood's `service` / `provide` model so multi-step agent loops, tool policies, and token/step budgets can be tested deterministically without network I/O.

## Core components

- **`service Model`**: swappable LLM completion contract (`complete(request) -> Response fails { Error }`).
- **`service ToolExecutor`**: swappable MCP tool execution contract returning `mcp.Tool.Result`.
- **`Policy`**: enforces declared-tool checks, allow/deny lists, step/tool/token budgets, and blocks destructive tools (`mcp.Tool.Annotations.destructive_hint`) unless explicitly enabled.
- **`run(config, user_prompt)`**: executes the Observe -> Think -> Policy Check -> Act loop and returns a structured `RunResult` with full `TraceEvent` history.
