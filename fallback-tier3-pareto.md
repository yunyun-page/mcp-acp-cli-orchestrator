# MCP/ACP CLI Orchestrator — Tier 3 Fallback (Autonomous Pareto Frontier → Any Working MCP/ACP Model)

> **Activation Condition**: Apply this file **only** when all 5 designated models are unusable across both `SKILL.md` (Tier 1) and `fallback-tier2-standard.md` (Tier 2), at startup or mid-run. **Do not pause to ask the user**; autonomously select substitute models from connected MCP/ACP workers below and continue execution.

## 1. Autonomous Model Selection & Chain Failover

Among live models advertised by connected MCP worker servers or ACP adapters already discovered in Tier 1 (refresh only if needed, strictly obeying **Delegation Exclusions in `SKILL.md` Section 2**), rank and cascade automatically in this order:

1. **Pareto-Frontier Ranking (Primary)**:
   * Reference metric: [Artificial Analysis — Intelligence Index vs. Cost per Task](https://artificialanalysis.ai/models?cost=intelligence-vs-cost-per-task)
   * On the **Cost per Task (X-axis)** vs. **Intelligence Index (Y-axis)** chart, autonomously rank available models sitting on or near the **Pareto frontier in the top-left high-efficiency quadrant (Most attractive quadrant)**—naturally favoring strong free-tagged or cost-efficient coding/agentic tiers (`Flash`, `Nano`, `Mini`, etc.) over dominated or overly expensive flagship models.
   * If web lookup is available in the environment, cross-check the latest Pareto frontier at the URL above.
2. **Any Remaining Working MCP/ACP Model (Catch-All)**:
   * If no available model matches the Pareto criteria—or all Pareto-ranked candidates fail—immediately fall back to **any remaining responsive non-excluded MCP/ACP worker model** so execution continues without stalling.
3. **Chain Failover**:
   * Follow the Streaming Supervision, Failure Handling & Retry Policy in `SKILL.md` Section 6. Whenever a selected Tier 3 model is disqualified, cancel any hung session (`session/cancel` / MCP cancel), inspect `git status`/`git diff`, and immediately cascade unfinished tasks to the next highest-ranked candidate.

## 2. Execution & Final Halt Condition

* Proceed immediately under `SKILL.md` rules (role separation, no host self-delegation, full-access permissions & auto-scaled reasoning effort per Section 4, parallel file isolation, streaming supervision, and post-run Git/build verification) and briefly include the **Tier 3 selected transport (MCP/ACP), adapter/server, model name(s), reasoning effort level(s), and selection rationale** in the final report.
* **Final Halt**: Stop and report current MCP/ACP worker and model status to the user **only** when zero responsive non-excluded models remain after exhausting all available candidates.
