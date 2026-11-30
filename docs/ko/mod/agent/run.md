---
url: /ko/mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[바로 가기 별칭] `x agent job run`과 동일하며, 미리 정의한 agent 설정으로 작업을 실행합니다


::: tip
단축 별칭: `x agent run`은 `x agent job run`의 단축 형태이며 완전히 동일
:::

::: tip run과 exec의 차이:
- run: agent.md 설정 파일 필요, 표준화된 재사용 가능한 워크플로우에 적합


- exec: 요구사항을 직접 설명, 일회성·탐색적 작업에 적합



run은 exec의 모든 매개변수를 지원 (--harness, --max-iterations 등)
:::

::: tip agent.md 파일 형식 예제:
```

# Role

You are a senior frontend developer.


# Rules

- Use TypeScript

- Follow React best practices

```



지원되는 파일: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip 자주 쓰는 매개변수 조합:
--yolo: 위험한 작업 자동 승인 (예: 파일 삭제)



--skill: 추가 스킬 로드, 예: `x agent run --skill python --skill docker ./agent.md "deploy"`



--goal: 설정 파일의 작업 목표 재정의



--prompt: 시스템 프롬프트 추가
:::


## 예시

예제: agent.md 설정으로 표준화 작업 실행

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

예제: yolo 모드 자동 배포 (위험 작업 확인 생략)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

예제: job-id 지정 + 스킬 로드, 나중에 상태 추적 용이

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

예제: 반복 횟수 제한 + 디버그 모드로 문제를 빠르게 찾기

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

예제: 특정 harness + 연속 세션으로 긴 작업 유지

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## 사용법

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | agent 설정 파일 또는 디렉터리 경로 |
| `#n` | 추가 인수/설명 텍스트 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--skill` |  | 추가 스킬 로드 (여러 번 사용 가능) |
| `--job-dir` |  | 작업 기록 디렉터리의 상위 경로 |
| `--job-id` |  | 작업 ID (기본적으로 타임스탬프로 자동 생성, 예: 260527_193035) |
| `--goal` |  | 작업 목표 설명 재정의 |
| `--prompt` |  | 시스템 프롬프트 추가 |
| `--exp` |  | 과거의 경험과 교훈을 주입 (AI 의사 결정에 영향) |
| `--harness` |  | AI 도구 인터페이스 지정 |
| `--max-iterations` |  | 최대 반복 횟수 (무한 루프 방지, 기본값 100) |
| `--inrow` |  | 연속으로 진전이 없을 때 중단하는 임계값 (기본값 2) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--continuous` | 연속 세션 모드 (모든 반복이 하나의 세션을 공유하며 전체 컨텍스트 유지) |
| `--debug` | 디버그 로그를 출력하여 각 반복의 내부 요청 확인 |
