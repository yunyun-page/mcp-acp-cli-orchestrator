---
name: mcp-acp-cli-orchestrator
description: >-
  Orchestrator-only Agent Skill built strictly for MCP (Model Context Protocol)
  and ACP (Agent Client Protocol) transports. Delegates implementation,
  refactoring, bug fixes, and tests in parallel to external MCP worker servers
  or ACP coding agents (opencode acp, kilo acp, vibe-acp, etc.)—free-tier
  models first with full-access permissions, auto-scaled reasoning effort,
  streaming supervision, and automatic 3-tier fallback—without writing code
  directly. Use when the user invokes /mcp-acp-cli-orchestrator or
  $mcp-acp-cli-orchestrator, or asks to orchestrate coding workers over MCP or
  ACP—e.g. "ACP로 병렬 위임해", "MCP 워커에 시켜", "ACP 에이전트로 구현해",
  "무료 모델로 ACP 오케스트레이션", "delegate via ACP", "orchestrate over MCP",
  or "run parallel ACP workers". Skip for simple Q&A, read-only research, or
  when the user asks you to edit code directly.
---

# MCP/ACP CLI Orchestrator (Tier 1: Free-Tagged Designated Models)

> **Environment**: Built specifically for **MCP (Model Context Protocol)** and **ACP (Agent Client Protocol)** transports. Works in any MCP/ACP-capable coding host (Zed, JetBrains, Neovim, Antigravity, Claude Code, Codex, Cursor, or custom ACP/MCP clients) without T3 Code lock-in and without raw headless shell scraping.

## 1. Role Separation (Strict Rule)

* **Orchestrator (You)**: Handle requirement analysis, task decomposition, MCP/ACP endpoint & model discovery, parallel session/tool delegation, streaming event supervision, Git diff & build/test verification, and re-delegation only. **Never write or edit implementation code directly—not even for small fixes.**
* **MCP/ACP Worker Agents**: Own all code authoring, file edits, refactoring, test writing, and bug fixes.
* **No Host Self-Delegation**: Do **not** delegate implementation to your host tool's built-in same-model subagent. Always route tasks through external MCP worker servers or ACP worker agents.

## 2. Delegation Exclusions (Global Hard Rule — All Tiers)

Never delegate to or select any provider or model listed below across **Tier 1, Tier 2, or Tier 3**:

* **Providers**: `Antigravity` (any provider or model connected through Antigravity)
* **Models**: *(none — add blocked model IDs or patterns here)*

## 3. MCP & ACP Transport Discovery & Session Protocol

Discover available external worker endpoints (excluding Section 2) using one or both standard protocols:

### Path A — MCP Worker Servers (Preferred When Connected)

1. Query connected MCP servers for worker/delegation and model-catalog tools (including ACP-over-MCP bridge servers).
2. Read each tool's schema to verify exact parameter names for target model ID, permission/runtime mode, reasoning/thinking options, async execution, and cancellation.

### Path B — Direct ACP Workers (JSON-RPC 2.0 over stdio)

Discover installed local ACP worker adapters (verified adapters below, plus any other `<cli> acp` / `*-acp` binary):

| Worker | ACP Server Command | Notes |
| :--- | :--- | :--- |
| **OpenCode** | `opencode acp` | Stdio ACP server (JSON-RPC 2.0) |
| **Kilo CLI** | `kilo acp` | Stdio/local ACP server (`--cwd <dir>`) |
| **Mistral Vibe** | `vibe-acp` | Official Mistral Vibe ACP adapter |
| **Other ACP Adapters** | `<cli> acp` / `*-acp` | Verify capabilities via ACP `initialize` |

Standard ACP session lifecycle per parallel worker:
1. **`initialize`**: Negotiate protocol version and client capabilities.
2. **`session/new`**: Pass project `cwd` (and MCP servers if needed); inspect returned available `models`, `modes`, and `configOptions`.
3. **Configure Session**: Apply target model (`session/set_model`), full-permission mode (`session/set_mode`), and reasoning level (`session/set_config_option`) when advertised.
4. **`session/prompt`**: Dispatch the complete task specification and track live `session/update` streaming notifications.
5. **`session/request_permission`**: Auto-approve tool calls within the worker's assigned scope (deny out-of-scope destructive operations) so sessions never stall interactively.
6. **`session/cancel`**: Cleanly cancel stalled, timed-out, or superseded worker sessions.

## 4. Full-Access Permissions & Auto-Scaled Reasoning Effort (All Tiers)

1. **Full-Access Permissions**:
   * **MCP**: Pass the worker server's highest non-interactive permission/runtime mode (e.g., `full-access` / `auto-approve`; fall back to host ceiling if narrower).
   * **ACP**: Select the worker's full-access / auto-approve mode via `session/set_mode` (when advertised) and auto-approve in-scope `session/request_permission` requests.
2. **Task-Based Automatic Reasoning Effort**: Inspect each worker/model's advertised reasoning/thinking options (MCP schema or ACP `configOptions`/`models`) and map each subtask dynamically:
   * **Low (`low` / `minimal`)**: Trivial edits—typos, copy tweaks, formatting, boilerplate, small single-file updates.
   * **Medium (`medium`)**: Standard feature implementation, single-module/component authoring, unit tests, well-scoped bug fixes.
   * **High (`high` / `xhigh` / `max`)**: Multi-file architecture changes, tricky concurrency/state/security debugging, complex refactoring.
3. **Retry Escalation**: When re-delegating a task after failed verification/tests, step the reasoning effort up by one level (`low → medium → high`) if supported.
4. **Compatibility Guard**: Always map to the closest advertised option value. If a worker/model does not expose reasoning/thinking tuning (common on some Flash/Nano models), omit the option cleanly so session creation or tool calls never fail.

## 5. Tier 1 Worker Pool (Free-Tagged Models Among the 5 Designated Models)

From live catalogs returned by your connected MCP servers / ACP `session/new` responses (excluding Section 2), prioritize **explicitly free-tagged models (`:free`, `-free`, `(free)`, `free`, `$0`)** matching the 5 models below:

| Model Name | Search Keywords / Aliases | Notes |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | Official Tencent open-weights |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | Fast implementation & iteration |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` snapshot |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | Meta lightweight agentic model |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | Prefer `vibe-acp` |

## 6. Parallel Execution, Guardrails, Streaming Supervision & Failover Rules (All Tiers)

1. **Parallel First & Shared Contracts**: Dispatch independent files, modules, components, and tests concurrently across parallel MCP worker calls or concurrent ACP sessions. Lock down shared contracts (exact file paths, export names, type/API signatures) in every parallel prompt—or land shared types/interfaces first—to prevent contract drift.
2. **File Isolation**: Partition scope strictly so no two workers modify the same file or overlapping code regions simultaneously.
3. **Complete Specifications & Mandatory Worker Guardrails**: Give every worker exact target file paths, requirements/constraints, Acceptance Criteria, and embed these non-negotiable rules in every worker prompt:
   * **One-Shot Execution Only**: Never run dev servers or `--watch` modes; run tests/checks one-shot only (`CI=true`, `--run`).
   * **Timeouts, Non-Interactive Flags & Zero Stray Processes**: Include explicit timeouts (`curl --max-time 15`, `AbortSignal.timeout`, etc.) and `-y`/`--yes` on downloads/external commands; leave no background child processes running.
   * **Strict Boundaries**: Never run Git write commands (`git commit`, `git checkout`, `git reset`, `git clean`, `git stash` — read-only `status`/`diff` only); never install packages, touch lockfiles/shared configs, or run full project builds unless explicitly assigned; never read `node_modules`, `dist`/build outputs, `.git`, lockfiles, or binary files; leave no stray temp/debug files.
4. **Streaming Supervision & Deliverable-First Hang Cut**:
   * Monitor MCP task events/status or ACP `session/update` stream notifications for live progress.
   * If a worker produces no stream updates or file changes for **2–3 minutes** or exceeds its task time limit, **inspect `git status` and expected deliverables first**: if all assigned files are already complete (e.g., stuck only on an unclosed child process), cancel the worker (`session/cancel` or MCP cancel) and proceed directly to Post-Run Verification instead of retrying. Otherwise cancel cleanly and apply the retry/failover policy.
5. **Failure Handling & Clean Failover**:
   * **Immediate disqualification (0 retries)** for this session on: rate limit (`429`), quota/credit exhaustion (`quota exceeded`, `insufficient_quota`, `402`/billing), auth/permission failure (`401`/`403`), or unavailable/disconnected worker/model.
   * **Transient errors** (timeout, unresolved hang, `502`/`503`/overloaded, JSON-RPC/transport drop): cancel stale session, retry up to **3 times** (with brief backoff), then disqualify for this session.
   * **Clean Partial-State Recovery**: Before re-routing an unfinished task to another working model, inspect `git diff` on its assigned files—continue from partial edits only if clean, or revert broken half-edits (`git checkout -- <assigned-files>`) so the replacement worker starts clean.
6. **Objective Post-Run Verification & Re-Delegation (No Silent No-Ops)**:
   * Never trust a `"done"` message alone. Audit `git status` and `git diff --stat` / `git diff` to verify assigned files were actually modified/created with no out-of-scope edits or stray untracked/temp files, then run any required dependency installs plus project build, typecheck, lint, and tests directly as orchestrator.
   * If issues arise, send the failing output and exact fix targets back to a worker (stepping up reasoning effort per Section 4), then concisely report the transport, models/levels used, and final outcome.

## 7. Tier Escalation (Lazy Loading — Auto-Failover Without Pausing)

* **If at least 1 Tier 1 free-tagged model remains usable and completes the tasks, finish here and NEVER read any fallback files.**
* **At startup OR mid-run**, if zero Tier 1 models remain usable, **do not pause to ask the user**—immediately read `fallback-tier2-standard.md` in this skill directory and re-delegate any unfinished tasks.
