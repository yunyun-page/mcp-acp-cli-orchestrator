# MCP/ACP CLI Orchestrator — Tier 3 Fallback (Pareto Frontier → Any Working MCP/ACP Model)

> **Trigger**: Read **only** when all 5 designated models fail across both Tier 1 and Tier 2 (startup or mid-run). **Do not pause to ask the user.**

1. **Autonomous Ranking** (from Tier 1 MCP/ACP catalog, obeying `SKILL.md` Section 1 exclusions; refresh only if needed):
   * **Primary — Pareto Frontier**: Rank models near the top-left high-efficiency frontier of [Artificial Analysis — Intelligence Index vs. Cost per Task](https://artificialanalysis.ai/models?cost=intelligence-vs-cost-per-task) (cross-check via web lookup if available), favoring strong free or cost-efficient coding/agentic tiers (`Flash`, `Nano`, `Mini`) over dominated/expensive flagships.
   * **Catch-All**: If no Pareto candidates remain or all fail, cascade to **any remaining responsive non-excluded MCP/ACP worker model**.
2. **Execute & Report**: Follow all `SKILL.md` rules (role separation, no host self-delegation, permissions/reasoning, guardrails, streaming supervision, failover, verification) and note the selected Tier 3 transport (MCP/ACP), server/adapter, model(s), reasoning level(s), and rationale in the final report.
3. **Final Halt**: Stop and report MCP/ACP worker/model status **only** when 0 responsive non-excluded models remain.
