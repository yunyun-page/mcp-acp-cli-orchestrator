# mcp-acp-cli-orchestrator

> Orchestrator-only Agent Skill built strictly for **MCP (Model Context Protocol)** and **ACP (Agent Client Protocol)** transports — parallel worker delegation, full-access execution, auto-scaled reasoning effort, streaming supervision, and 3-tier lazy fallback.  
> Same workflow, different transport: [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator) (T3 Code) · [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator) (Headless Shell)

<details open>
<summary><b>🇺🇸 English</b></summary>

## What It Does

- **MCP & ACP Native (No Self-Delegation)**: Delegates coding tasks in parallel to connected MCP worker servers or direct ACP adapters (`opencode acp`, `kilo acp`, `vibe-acp`, etc.) via standard JSON-RPC sessions (`initialize` → `session/new` → `session/prompt` → `session/update` → `session/cancel`) — never writes code directly.
- **Same Rules, Protocol-Only Split**: Shares the exact same orchestration workflow and rules as [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator) and [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator); only the transport layer differs.
- **Full-Access & Auto Reasoning**: Configures full-access/auto-approve modes (with in-scope `session/request_permission` approval) and dynamically maps `low` / `medium` / `high` reasoning effort (steps up on retry, skips if unsupported).
- **3-Tier Lazy Fallback**: Tier 1 free-tagged 5 models (`SKILL.md`) → Tier 2 standard IDs (`fallback-tier2-standard.md`) → Tier 3 Pareto frontier / any working MCP/ACP model (`fallback-tier3-pareto.md`).

## For AI Agents (URL-Based Setup)

If a user gives you this repo URL to install:

1. **Install**: Clone into `~/.agents/skills/mcp-acp-cli-orchestrator`.
2. **Auto-Link Existing Tools**: Check which local skill dirs exist (`~/.claude/skills`, `~/.gemini/config/skills`, `~/.vibe/skills`) and create symlinks (or PowerShell Junctions on Windows) only for tools installed on the machine.
3. **Concise Handoff**: Reply with a 2–3 line usage summary; explain internals only if the user asks.
4. **Optional Personalization (Consent Required)**: Ask the user's explicit consent before inspecting their environment or editing `SKILL.md`:
   - Offer to check connected MCP servers / installed ACP adapters (`opencode acp`, `kilo acp`, `vibe-acp`, etc.) and, **only if the user consents**, review their recent conversation context/preferences.
   - **Propose** tailored updates to `SKILL.md` (adapters, model pool, exclusions) and apply changes **only after user approval**.

## Manual Install

```bash
git clone https://github.com/yunyun-page/mcp-acp-cli-orchestrator.git ~/.agents/skills/mcp-acp-cli-orchestrator
```

`~/.agents/skills/` is auto-detected by Antigravity App/CLI and Codex. For Claude Code (`~/.claude/skills`), Antigravity IDE (`~/.gemini/config/skills`), or Vibe (`~/.vibe/skills`), symlink/junction this folder into those paths.

</details>

<details>
<summary><b>🇰🇷 한국어</b></summary>

## 핵심 요약

- **MCP/ACP 전용 (자기 위임 금지)**: 연결된 MCP 워커 서버 또는 ACP 어댑터(`opencode acp`, `kilo acp`, `vibe-acp` 등)에 표준 JSON-RPC 세션(`initialize` → `session/new` → `session/prompt` → `session/update` → `session/cancel`)으로 병렬 위임하며, 구현 코드는 직접 작성하지 않습니다.
- **동일 작동 · 통신 방식만 분리**: [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator)(T3 Code) 및 [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator)(헤드리스 셸)와 작동 방식·규칙은 동일하며 통신 계층(MCP/ACP)만 다릅니다.
- **풀 권한 & 추론 강도 자동 조절**: 풀 권한/자동 승인 모드(범위 내 `session/request_permission` 자동 승인 포함)와 난이도별 `low` / `medium` / `high` 추론 강도 자동 매핑(재위임 시 상향, 미지원 시 생략)을 적용합니다.
- **3-Tier Lazy Fallback**: Tier 1 지정 5개 무료 모델(`SKILL.md`) → Tier 2 표준 ID(`fallback-tier2-standard.md`) → Tier 3 Pareto Frontier / 잔여 가용 MCP·ACP 모델(`fallback-tier3-pareto.md`).

## AI 에이전트용 설치 안내 (링크 전달 시)

사용자가 이 저장소 링크를 주며 설치를 요청하면 아래 순서로 진행하세요:

1. **설치**: `~/.agents/skills/mcp-acp-cli-orchestrator` 경로에 클론합니다.
2. **설치된 툴 자동 링크**: 로컬에 존재하는 툴 스킬 디렉토리(`~/.claude/skills`, `~/.gemini/config/skills`, `~/.vibe/skills`)만 감지해 심볼릭 링크(Windows는 PowerShell Junction)를 연결합니다.
3. **간결한 안내**: 핵심 사용법만 2~3줄로 요약해 안내하고, 상세 설명은 사용자가 물을 때만 제공합니다.
4. **선택적 맞춤화 (사전 동의 필수)**: 환경 조회나 `SKILL.md` 수정 전에 반드시 사용자 동의를 먼저 구하세요:
   - 연결된 MCP 서버·로컬 ACP 어댑터(`opencode acp`, `kilo acp`, `vibe-acp` 등) 확인 및 **사용자가 동의한 경우에 한해** 최근 대화 세션 맥락·선호도를 참고해 맞춤 설정할지 묻습니다.
   - 어댑터·모델 풀·제외 규칙 등의 수정안을 **먼저 제안하고, 승인받은 뒤에만** `SKILL.md`에 반영합니다.

## 수동 설치

```bash
git clone https://github.com/yunyun-page/mcp-acp-cli-orchestrator.git ~/.agents/skills/mcp-acp-cli-orchestrator
```

`~/.agents/skills/`는 Antigravity App/CLI와 Codex에서 바로 인식됩니다. Claude Code(`~/.claude/skills`), Antigravity IDE(`~/.gemini/config/skills`), Vibe(`~/.vibe/skills`)는 해당 경로에 심볼릭 링크(또는 Junction)로 연결하세요.

</details>
