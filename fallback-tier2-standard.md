# MCP/ACP CLI Orchestrator — Tier 2 Fallback (5 Designated Standard / Untagged Models)

> **Activation Condition**: Apply this file **only** when zero free-tagged Tier 1 models in `SKILL.md` are usable (at startup or mid-run due to errors, hangs, timeouts, rate limits, or quota exhaustion). **Do not pause to ask the user.**

## 1. Failover Rules

1. **Use Standard (Untagged) Model IDs for the 5 Designated Models**: Reuse the live MCP/ACP model catalog already discovered in Tier 1 (excluding `SKILL.md` Section 2; refresh only if needed) to select exact standard/untagged model IDs for:
   * **Hy4.1 Flash** (`hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1`)
   * **Kimi 3.2 Flash** (`kimi-3.2-flash`, `kimi-k3.2-flash`)
   * **DeepSeek 4.1 Flash (1214)** (`deepseek-4.1-flash`, `1214`)
   * **Muse Ember 1.1** (`muse-ember-1.1`, `meta/muse-ember-1.1`)
   * **Mistral 5 Nano** (`mistral-5-nano`, `mistral-5-0-nano`)
2. **Cross-Model Failover**: Follow the Streaming Supervision, Failure Handling & Retry Policy in `SKILL.md` Section 6. When a model is disqualified, cancel any hung session (`session/cancel` / MCP cancel), inspect `git status`/`git diff` for partial edits, and immediately re-delegate unfinished tasks to another working model among the remaining designated models.
3. **Preserve Core Rules & Settings**: Strictly enforce role separation (never edit code directly, no host self-delegation), **Delegation Exclusions (`SKILL.md` Section 2)**, **Full-Access Permissions & Auto-Scaled Reasoning Effort (`SKILL.md` Section 4)**, parallel execution, file isolation, and post-run Git/build verification.
4. **Explicit Reporting**: Briefly note in the final report that execution fell back to Tier 2 standard models because Tier 1 free-tagged models were unavailable.

## 2. Next-Tier Escalation

* **If at least 1 Tier 2 model remains usable and completes the tasks, finish here and NEVER read the next fallback file.**
* **At startup OR mid-run**, if all 5 Tier 2 models become unusable, **do not pause to ask the user**—immediately read `fallback-tier3-pareto.md` in this skill directory and re-delegate any unfinished tasks.
