# Claude Code 사용설명서

Claude Code를 쓰다 보면 "이거 매번 같은 말 반복해야 하나?" 싶을 때가 있다.
`.claude` 폴더는 그걸 해결해준다. 한 번 설정해두면 Claude Code가 알아서 프로젝트 맥락을 이해하고, 일관된 스타일로 코드를 작성해준다.

## .claude 폴더 구조

```
.claude/
├── CLAUDE.md                 # 모든 설정의 시작점
├── settings.local.json       # 권한 설정
├── agents/                   # "너는 OO 전문가야" 역할 부여
├── rules/                    # "이 프로젝트에서는 이렇게 해" 규칙
└── skills/                   # "이 작업은 이 절차대로 해" 자동화
```

---

## CLAUDE.md - 모든 설정의 시작점

Claude Code는 대화를 시작할 때 이 파일을 **가장 먼저** 읽는다.
쉽게 말해 "이 프로젝트의 목차"다.

```markdown
## rules
- 기본규칙은 ./rules/constraints.md 참조
- 모델참조는 ./rules/model.md 참조
...
```

이렇게 적어두면 Claude Code가 관련 작업을 할 때 해당 파일을 자동으로 찾아서 참고한다.
rules, agents, skills 파일을 아무리 많이 만들어도 여기서 연결하지 않으면 Claude Code는 모른다.

---

## agents - 역할 부여하기

**"너는 OO 전문가야"** 라고 Claude Code에 역할을 입혀주는 곳이다.

예를 들어 이 프로젝트의 `agent-specialist.md`는 이런 내용이다:

> - Strands Agents SDK 전문가로서 설계/구현 지원
> - 코드 작성 시 반드시 토큰 사용량 로깅
> - 공식 문서를 먼저 검색한 후 코드 작성

이렇게 적어두면 Claude Code가 Strands 관련 작업을 할 때 이 페르소나를 기반으로 답변한다.
전문 영역이 늘어나면 `agents/` 폴더에 새 파일을 추가하면 된다.

---

## rules - 프로젝트 규칙 정의

**"이 프로젝트에서는 이렇게 코드를 짜"** 라는 규칙을 적는 곳이다.
Claude Code는 코드를 생성하거나 수정할 때 이 규칙들을 따른다.

| 파일 | 한 줄 요약 |
|------|----------|
| `constraints.md` | Python + Strands SDK 사용, 기본 제약 조건 |
| `model.md` | 어떤 LLM 모델을 쓸지, API 키는 뭔지 |
| `python.md` | 폴더 구조, 빌드 방법, 테스트 코드 형태 |
| `streaming.md` | 채팅 서비스의 SSE 스트리밍 패턴 |
| `mcp.md` | MCP 서버 연동 방법 |
| `error-handling.md` | 에러를 어떻게 처리할지 (MaxTokens 등) |
| `logging.md` | 뭘 로깅하고 뭘 로깅하지 않을지 |
| `conversation.md` | 대화가 길어질 때 토큰 관리 방법 |
| `architecture.md` | 캐싱, MCP 풀, 멀티워커 같은 운영 설정 |
| `multi-agent.md` | 여러 Agent를 조합하는 패턴 (Graph 등) |
| `session.md` | 세션을 S3에 저장하는 방법 |

핵심은 **규칙을 코드가 아닌 자연어로 작성**한다는 것이다.
"폴더 구조는 이렇게 해", "에러는 이렇게 처리해" 같은 식으로 적으면 Claude Code가 그대로 따라준다.

---

## skills - 반복 작업 자동화

**"이 작업은 이 절차대로 진행해"** 라는 가이드를 적는 곳이다.
대화 중 `/skill-name` 형태로 호출하면 해당 스킬의 절차에 따라 동작한다.

| 파일 | 어떤 상황에서 쓰나 |
|------|-----------------|
| `agent-concurrency.md` | 서버에서 Agent 동시성 문제가 생길 때 → 패턴 제안 |
| `multi-agent.md` | 여러 Agent를 조합할 때 → Agents as Tools / Graph 패턴 안내 |

rules와의 차이점:
- **rules**: 항상 적용되는 규칙 (예: "Python 쓸 때는 venv 사용")
- **skills**: 특정 상황에서 호출하는 가이드 (예: "동시성 처리 어떻게 할까?")

---

## settings.local.json - 권한 설정

Claude Code가 외부 리소스에 접근할 때 매번 허락을 구하면 번거롭다.
자주 쓰는 도메인이나 도구를 여기서 미리 허용해둘 수 있다.

```json
{
  "permissions": {
    "allow": [
      "WebFetch(domain:strandsagents.com)"
    ]
  }
}
```

위 설정은 "strandsagents.com 문서는 물어보지 말고 바로 읽어"라는 뜻이다.

---

## 실제로 적용하려면

### 새 규칙 추가하고 싶을 때
1. `rules/` 폴더에 `.md` 파일 만들기 (예: `rules/testing.md`)
2. 자연어로 규칙 작성 (예: "테스트는 pytest로 작성하고, fixture는 conftest.py에 모아둔다")
3. `CLAUDE.md`에 참조 추가 (예: `- 테스트규칙은 ./rules/testing.md 참조`)

### 새 역할(Agent) 추가하고 싶을 때
1. `agents/` 폴더에 `.md` 파일 만들기 (예: `agents/db-specialist.md`)
2. 역할, 전문 영역, 참고 문서 URL 작성
3. `CLAUDE.md`에 참조 추가

### 개인 전역 설정
`~/.claude/CLAUDE.md`에 작성하면 **모든 프로젝트**에 적용된다.
예를 들어 "항상 한국어로 답변해" 같은 개인 선호를 여기에 적어두면 된다.
