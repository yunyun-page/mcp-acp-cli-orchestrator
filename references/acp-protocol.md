# Direct ACP Worker Protocol (Reference)

> Read this reference **only** when taking Path B in `SKILL.md` (no MCP worker server is connected, so you launch local ACP stdio adapters directly).

## 1. Verified Local ACP Adapters

| Worker | ACP Command | Notes |
| :--- | :--- | :--- |
| **OpenCode** | `opencode acp` | Stdio ACP server (JSON-RPC 2.0) |
| **Kilo CLI** | `kilo acp` | Supports `--cwd <dir>` |
| **Mistral Vibe** | `vibe-acp` | Official Mistral Vibe ACP adapter |
| **Other Adapters** | `<cli> acp` / `*-acp` | Probe capabilities via `initialize` |

## 2. Standard ACP JSON-RPC Session Lifecycle

1. **`initialize`**: Negotiate protocol version and client capabilities.
2. **`session/new`**: Pass project `cwd` (and MCP servers if needed); inspect advertised `models`, `modes`, and `configOptions`.
3. **Configure Session**:
   * `session/set_model` → select target worker model ID
   * `session/set_mode` → select full-access / auto-approve mode (when advertised)
   * `session/set_config_option` → set mapped reasoning/thinking level (omit if unsupported)
4. **`session/prompt`**: Dispatch the full task spec (including Section 4 guardrails) and stream `session/update` notifications for live progress.
5. **`session/request_permission`**: Auto-approve tool calls within the worker's assigned file scope; deny out-of-scope destructive operations so sessions never stall interactively.
6. **`session/cancel`**: Cleanly cancel stalled, timed-out, or superseded sessions before verification or failover.
