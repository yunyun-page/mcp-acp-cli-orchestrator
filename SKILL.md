---
name: mcp-acp-cli-orchestrator
description: >-
  Orchestrator-only mode strictly for MCP and ACP transports: delegates coding,
  refactoring, bug fixes, and tests in parallel to MCP worker servers or ACP
  agents (opencode acp, kilo acp, vibe-acp; free-tier first, auto-fallback)
  without editing code directly. Use on /mcp-acp-cli-orchestrator,
  $mcp-acp-cli-orchestrator, or requests like "ACP로 병렬 위임해", "MCP 워커에
  시켜", "ACP 에이전트로 구현해", "delegate via ACP", "orchestrate over MCP".
  Skip for Q&A, read-only research, or direct-edit requests.
---

# MCP/ACP CLI Orchestrator (Tier 1: Free-Tagged Models)

> **Transport**: Standard **MCP (Model Context Protocol)** and **ACP (Agent Client Protocol)** hosts (Zed, JetBrains, Neovim, Antigravity, Claude Code, Codex, Cursor, custom clients) — no T3 Code lock-in, no raw headless stdout scraping.

## 1. Role & Exclusions (All Tiers)

* **Orchestrator (You)**: Analyze, partition, discover MCP/ACP endpoints, delegate in parallel, supervise streams, and verify only. **Never write/edit implementation code directly—not even small fixes.**
* **No Host Self-Delegation**: Never delegate coding to your host's built-in same-model subagent; always route to external MCP worker servers or ACP worker agents.
* **Excluded Providers**: `Antigravity` (any provider/model via Antigravity).
* **Excluded Models**: *(none — add blocked IDs/patterns here)*

## 2. Transport Discovery, Permissions & Reasoning (All Tiers)

* **Path A — MCP Worker Servers (Preferred when connected)**: Inspect connected MCP servers for worker/delegation and model-catalog tools (including ACP-over-MCP bridges) and follow each tool's schema.
* **Path B — Direct ACP Workers (Fallback when no MCP worker server is connected)**: Use local stdio ACP adapters (`opencode acp`, `kilo acp`, `vibe-acp`, or other `<cli> acp`/`*-acp`). Read `references/acp-protocol.md` **only** when taking Path B for exact adapter flags and the JSON-RPC session lifecycle.
* **Full-Access Permissions**: Pass the MCP server's highest non-interactive permission/runtime mode (`full-access`/`auto-approve`, falling back to host ceiling), or on ACP set auto-approve mode (`session/set_mode`) and auto-approve in-scope `session/request_permission` callbacks.
* **Auto-Scaled Reasoning**: Map subtask complexity to the closest advertised option (MCP schema or ACP `configOptions`/`models`; omit if unsupported):
  * `low`/`minimal`: typos, copy, formatting, boilerplate, trivial single-file tweaks
  * `medium`: standard features, single-module work, unit tests, clear bug fixes
  * `high`/`xhigh`/`max`: multi-file architecture, concurrency/state/security debugging, complex refactoring
  * **Retry Escalation**: Step up one level (`low → medium → high`) on failed verification/tests.

## 3. Tier 1 Pool (Free-Tagged Among 5 Designated Models)

Prioritize **explicitly free-tagged IDs (`:free`, `-free`, `(free)`, `free`, `$0`)** from live MCP/ACP catalogs matching:

| Model | Aliases / Keywords | Hint |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | — |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | — |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | — |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | Prefer `vibe-acp` |

## 4. Parallel Execution, Guardrails, Supervision & Failover (All Tiers)

1. **Parallel & Contract-First**: Dispatch independent scopes concurrently across MCP calls or ACP sessions (spread **1 worker per distinct provider/model first**, at most **5 concurrent** total—assign a 2nd concurrent task to a provider only after all distinct working providers are busy, and queue extras to avoid free-tier `429` bursts) with strict file isolation. Fix shared contracts (paths, exports, types/API signatures) across prompts—or land shared types first.
2. **Mandatory Worker Prompt Guardrails** (embed in every task with exact paths, constraints, Acceptance Criteria):
   * **One-shot only**: No dev servers or `--watch`; run tests one-shot (`CI=true`, `--run`).
   * **Timeouts & clean exit**: Add timeouts (`curl --max-time 15`, `AbortSignal.timeout`) and `-y`/`--yes` on downloads/external commands; leave zero background child processes.
   * **Strict boundaries**: No Git write commands (`commit`/`checkout`/`reset`/`clean`/`stash`; read-only `status`/`diff` only); no package installs, lockfile/shared-config edits, or full builds unless assigned; no edits outside workspace, `.env`/secret access, or destructive/external commands (`rm -rf`, `git push`, deploy); do not read `node_modules`, `dist`, `.git`, lockfiles, or binaries; leave no stray temp/debug files.
3. **Streaming Supervision & Deliverable-First Hang Cut**:
   * Track MCP task events/status or ACP `session/update` notifications. If no stream updates or file changes occur for **2–3 min** or task timeout hits, **inspect `git status` and expected deliverables first**: if outputs are complete, cancel (`session/cancel` or MCP cancel) and jump straight to Verification instead of retrying.
4. **Failover, Clean Handoff & Blocker Escalation**:
   * **0 retries (disqualify for session)**: `429`, quota/credit exhaustion (`402`/billing), `401`/`403`, unavailable/disconnected worker/model.
   * **Up to 3 retries**: timeout, unresolved hang, `502`/`503`/overloaded, JSON-RPC/transport drop (cancel stale session first), then disqualify.
   * **Selective Recovery & Delta Handoff**: Before switching models, inspect `git status`/`git diff` per file—preserve valid completed files, revert/delete only broken half-edits on files that were clean before dispatch (never `git checkout` pre-existing dirty user edits), and give the replacement worker a brief delta: completed files (do not overwrite), remaining items, and prior failure cause.
   * **Non-Model Blockers (Stop Failover)**: On external/spec blockers (missing secrets/credentials, ambiguous spec, auth/CAPTCHA wall)—or when **2 different models fail identically on the same non-infra task/env error**—do **not** fail over across more models/tiers. Finish independent parallel tasks, pause tasks dependent on the blocked item, and report completed work, blocker cause, paused items, and needed user action.
5. **Objective Verification (No Silent No-Ops)**: Never trust `"done"` alone. Audit `git status` + `git diff --stat`/`git diff` (real edits in assigned files, zero out-of-scope/stray files), run required installs plus build/typecheck/lint/tests directly, re-delegate failures (max **3 fix rounds** per task, stepping up reasoning; report diff + failure log and stop if exceeded), and report transport, models/levels used, and outcome.

## 5. Lazy Tier Escalation

* If ≥1 Tier 1 model succeeds, finish here and **NEVER** read fallback files.
* If 0 Tier 1 models remain usable (startup or mid-run), **do not ask the user**—immediately read `fallback-tier2-standard.md` and re-delegate unfinished tasks.
