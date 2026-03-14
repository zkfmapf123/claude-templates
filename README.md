# Claude Code 사용설명서

Claude Code를 쓰다 보면 "이거 매번 같은 말 반복해야 하나?" 싶을 때가 있다.
`.claude` 폴더는 그걸 해결해준다. 한 번 설정해두면 Claude Code가 알아서 프로젝트 맥락을 이해하고, 일관된 스타일로 코드를 작성해준다.

## .claude 폴더 구조

```
.claude/
├── CLAUDE.md                 # 모든 설정의 시작점
├── .mcp.json                 # Claude Code용 MCP 서버 설정
├── settings.local.json       # 권한 설정
├── hooks/                    # "이 시점에 이 스크립트 실행해" 자동화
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
- 코딩스타일은 ./rules/style.md 참조
...
```

이렇게 적어두면 Claude Code가 관련 작업을 할 때 해당 파일을 자동으로 찾아서 참고한다.
rules, agents, skills 파일을 아무리 많이 만들어도 여기서 연결하지 않으면 Claude Code는 모른다.

---

## agents - 역할 부여하기

**"너는 OO 전문가야"** 라고 Claude Code에 역할을 입혀주는 곳이다.

예를 들어 `agents/backend-specialist.md`에 이런 내용을 적을 수 있다:

> - 백엔드 아키텍처 전문가로서 설계/구현 지원
> - RESTful API 설계 원칙을 항상 준수
> - 공식 문서를 먼저 검색한 후 코드 작성

이렇게 적어두면 Claude Code가 해당 영역 작업을 할 때 이 페르소나를 기반으로 답변한다.
전문 영역이 늘어나면 `agents/` 폴더에 새 파일을 추가하면 된다.

---

## rules - 프로젝트 규칙 정의

**"이 프로젝트에서는 이렇게 코드를 짜"** 라는 규칙을 적는 곳이다.
Claude Code는 코드를 생성하거나 수정할 때 이 규칙들을 따른다.

예시:

| 파일 | 한 줄 요약 |
|------|----------|
| `constraints.md` | 사용 언어, 프레임워크 등 기본 제약 조건 |
| `style.md` | 코딩 스타일, 네이밍 컨벤션 |
| `testing.md` | 테스트 코드 작성 방법, 폴더 구조 |
| `error-handling.md` | 에러 처리 패턴 |

핵심은 **규칙을 코드가 아닌 자연어로 작성**한다는 것이다.
"폴더 구조는 이렇게 해", "에러는 이렇게 처리해" 같은 식으로 적으면 Claude Code가 그대로 따라준다.

---

## skills - 반복 작업 자동화

**"이 작업은 이 절차대로 진행해"** 라는 가이드를 적는 곳이다.
대화 중 `/skill-name` 형태로 호출하면 해당 스킬의 절차에 따라 동작한다.

예시:

| 파일 | 어떤 상황에서 쓰나 |
|------|-----------------|
| `deploy.md` | 배포 절차를 순서대로 진행할 때 |
| `code-review.md` | PR 리뷰를 체크리스트 기반으로 할 때 |

rules와의 차이점:
- **rules**: 항상 적용되는 규칙 (예: "Python 쓸 때는 venv 사용")
- **skills**: 특정 상황에서 호출하는 가이드 (예: "/deploy 로 배포 시작")

---

## .mcp.json - MCP 서버 설정

**"Claude Code가 대화 중에 이 도구들을 쓸 수 있어"** 라고 알려주는 곳이다.
`.claude/.mcp.json`에 MCP 서버를 등록하면, Claude Code가 해당 도구를 직접 사용할 수 있다.

```json
{
  "mcpServers": {
    "my-server": {
      "command": "uvx",
      "args": ["my-mcp-server@latest"],
      "env": {
        "API_KEY": "your-api-key"
      }
    }
  }
}
```

이렇게 등록하면 Claude Code가 대화 중 해당 MCP 서버의 도구를 호출할 수 있다.

---

## settings.local.json - 권한 설정

Claude Code가 외부 리소스에 접근할 때 매번 허락을 구하면 번거롭다.
자주 쓰는 도메인이나 도구를 여기서 미리 허용해둘 수 있다.

```json
{
  "permissions": {
    "allow": [
      "WebFetch(domain:docs.example.com)"
    ]
  }
}
```

위 설정은 "docs.example.com 문서는 물어보지 말고 바로 읽어"라는 뜻이다.

---

## hooks - 이벤트 기반 자동화

**"Claude Code가 OO할 때 이 스크립트를 실행해"** 라는 자동화를 거는 곳이다.
도구 실행 전후, 응답 완료 시점 등에 셸 스크립트를 자동 실행할 수 있다.

### 주요 이벤트

| 이벤트 | 언제 실행되나 | 차단 가능 |
|--------|-------------|----------|
| `PreToolUse` | 도구 실행 **전** | O (exit 2로 차단) |
| `PostToolUse` | 도구 실행 **후** | O (다음 실행 거부) |
| `Stop` | Claude 응답 완료 시 | O |
| `Notification` | Claude가 사용자 주의를 요청할 때 | X |
| `UserPromptSubmit` | 사용자가 프롬프트를 제출할 때 | O |
| `SessionStart` | 세션 시작/재개 시 | X |

### 설정 방법

`settings.local.json` (또는 `settings.json`)에 추가한다:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/protect-files.sh"
          }
        ]
      }
    ]
  }
}
```

- **matcher**: 대상 도구를 정규식으로 지정 (예: `Edit|Write`, `Bash`, `*`)
- **type**: `command` (셸 스크립트), `prompt` (LLM 판단), `agent` (서브에이전트)

### 스크립트 작성법

hook 스크립트는 **stdin으로 JSON**을 받고, **exit code**로 결과를 알린다.

```bash
#!/bin/bash
# .claude/hooks/protect-files.sh
# 보호된 파일 수정 차단

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

PROTECTED=(".env" "package-lock.json")

for pattern in "${PROTECTED[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "차단: $FILE_PATH 는 보호된 파일입니다" >&2
    exit 2
  fi
done
exit 0
```

### exit code 규칙

| exit code | 의미 |
|-----------|------|
| `0` | 통과 (정상 진행) |
| `2` | 차단 (stderr 메시지가 Claude에게 피드백) |
| 그 외 | 무시 (경고만 로깅, 진행은 계속) |

### 실전 예시

**1. 파일 저장 후 자동 포맷팅 (PostToolUse)**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

**2. macOS 알림 (Notification)**

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code에서 확인이 필요합니다\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

**3. 응답 완료 시 검증 (Stop)**

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "모든 작업이 완료되었는지 확인해. 미완료 시 {\"decision\": \"block\", \"reason\": \"남은 작업 설명\"} 으로 응답해."
          }
        ]
      }
    ]
  }
}
```

### 디버깅

- `/hooks` 명령으로 현재 등록된 hooks 확인
- `Ctrl+O` (verbose 모드)로 hook 실행 로그 확인

---

## 만약, supervisor.md 를 두어 여러 Agents들을 동작하게 하려면?

- 이때 agents/*.md 파일은 필수적으로 필요
- frontmatter가 핵심 요소로 적용되어야 함

```sh
---
name: supervisor
description: 한 줄 설명 — 이게 에이전트 선택 기준이 됨
tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Agent    # ← 이게 있어야 다른 에이전트를 호출할 수 있음
model: opus   # supervisor는 판단력이 중요하므로 opus 권장
---
```

- <b>tools:Agents supervisoer 에만 필수</b>, 이게 없으면 하위에이전트들 호출 불가

```sh
  |- .claude/agents/
    |- fe.md
    |- be.md
    |- supervisor.md ## .claude/agents/supervisor.md 파일 참조
```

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
