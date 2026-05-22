# 🤖 bbot — AI Agent Registry

나만의 AI 서브에이전트 설정을 중앙에서 관리하고, 어떤 프로젝트에서든 복사-붙여넣기 없이 한 줄의 명령어로 동기화하여 사용할 수 있는 **선언적 에이전트 레지스트리**입니다.

---

## 📂 저장소 구조

```
bbot/
├── README.md
└── agents/
    ├── db_security_auditor.json      # DB 및 보안 전문 에이전트
    ├── frontend_ux_polisher.json     # 프론트엔드 UI/UX 및 PWA 에이전트
    └── qa_scenario_tester.json       # QA 및 API 시나리오 검증 에이전트
```

## ⚡ 사용 방법

### 1. 프로젝트에 동기화 스크립트 추가

프로젝트 루트의 `scripts/sync-agents.js`를 복사하거나, 아래 명령어로 GitHub에서 직접 에이전트 설정을 동기화합니다.

### 2. 동기화 실행

```bash
# GitHub 원격 저장소에서 가져오기
node scripts/sync-agents.js --username=lodimSign

# 로컬 bbot-template 폴더에서 복사 (오프라인/초기 설정)
node scripts/sync-agents.js
```

### 3. AI 파트너에게 부트스트랩 요청

동기화 완료 후, AI 파트너(Antigravity 등)에게 다음과 같이 말하면 에이전트가 즉시 등록됩니다:

> "docs/agents/ 폴더의 JSON 파일들 읽고 서브에이전트 전부 정의해 줘"

---

## 📋 에이전트 JSON 포맷

```json
{
  "name": "에이전트_이름",
  "description": "에이전트 설명",
  "enable_write_tools": true,
  "enable_subagent_tools": false,
  "enable_mcp_tools": false,
  "system_prompt": "시스템 프롬프트 전문..."
}
```

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `name` | string | 에이전트 고유 식별자 |
| `description` | string | 에이전트 역할 설명 |
| `enable_write_tools` | boolean | 파일 쓰기 및 명령어 실행 권한 |
| `enable_subagent_tools` | boolean | 하위 서브에이전트 생성 권한 |
| `enable_mcp_tools` | boolean | MCP 도구 호출 권한 |
| `system_prompt` | string | 에이전트에게 주입될 시스템 프롬프트 전문 |

---

## 🆕 새 에이전트 추가하기

1. `agents/` 폴더에 `에이전트명.json` 파일을 생성합니다.
2. 위의 JSON 포맷에 맞추어 작성합니다.
3. 대상 프로젝트의 `scripts/sync-agents.js` 내 `AGENT_NAMES` 배열에 에이전트명을 추가합니다.
4. `node scripts/sync-agents.js --username=유저명`을 실행하면 새 에이전트가 자동으로 동기화됩니다.

---

## 📜 라이선스

MIT License
