---
url: /ko/mod/skill.md
---
# x skill

에이전트 스킬을 관리해 LLM의 작업 실행 능력을 향상시킵니다.



Skill은 특정 작업에서 LLM의 능력을 확장하는 재사용 가능한 기능입니다.

이 모듈을 사용하면 다양한 AI 에이전트를 위한 skill을 찾아보고 추가, 제거, 관리할 수 있습니다.


::: tip 빠른 시작:
1. 'x skill lr' 실행으로 사용 가능한 모든 skill 확인
2. 'x skill ls' 실행으로 현재 프로젝트에서 활성화된 skill 확인
3. 'x skill suggest' 실행으로 프로젝트에 맞는 AI 추천 skill 받기
:::

::: tip Skill 소스 접두사:
- clawhub/*        — Clawhub 플랫폼
- x-mod/*          — x-cmd 내장 모듈
- &lt;author&gt;/&lt;name&gt;  — awesome 목록, 자동 캐시(예: anthropics/pptx)
- GitHub URL       — 저장소에서 직접 설치
:::

::: tip x-mod/* 는 x-cmd 내장 모듈을 의미합니다.
문서는 'x &lt;mod&gt; --help' 로 확인하세요.

세션 간에 유지하려면 AGENTS.md 에 메모해 두세요.
:::

::: tip 에이전트 skill 디렉터리(--agent 지정 시):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     기타  → .agents/skills/

--agent 를 지정하지 않으면 .agents/skills/ 와 .claude/skills/ 양쪽에 설치됩니다.

전역 범위: ~/.&lt;agent&gt;/skills/

--skill-dir 로 재정의할 수 있습니다.
:::


## 예시

예시: 사용 가능한 모든 skill 목록 표시

```sh
x skill lr
```

예시: 현재 프로젝트에서 활성화된 skill 목록 표시

```sh
x skill ls
```

예시: AI 추천 skill 자동 적용

```sh
x skill suggest --auto
```

예시: pptx skill 추가

```sh
x skill add anthropics/pptx
```

예시: claude-code 에이전트에만 pptx skill 추가

```sh
x skill add anthropics/pptx --agent claude
```

예시: GitHub 저장소에서 여러 skill 추가

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

예시: 현재 프로젝트에서 skill-creator skill 제거

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x skill ls-remote](/ko/mod/skill/ls-remote.md) | 원격 저장소에서 사용 가능한 모든 skill 목록 표시 |
| [x skill ls](/ko/mod/skill/ls.md) | 현재 프로젝트에서 활성화된 skill 목록 표시 |
| [x skill info](/ko/mod/skill/info.md) | 지정된 skill의 인덱스 정보 표시 |
| [x skill cat](/ko/mod/skill/cat.md) | 지정된 skill의 전체 내용 표시 |
| [x skill which](/ko/mod/skill/which.md) | 지정된 skill의 파일 경로 표시 |
| [x skill update](/ko/mod/skill/update.md) | skill 데이터 인덱스 업데이트 |
| [x skill suggest](/ko/mod/skill/suggest.md) | 프로젝트 컨텍스트에 맞는 skill 추천 |
| [x skill dir](/ko/mod/skill/dir.md) | 지정된 skill 디렉터리를 요약하고 목록 표시 |
| [x skill add](/ko/mod/skill/add.md) | 현재 프로젝트에 skill 추가(기본적으로 .agents/skills/와 .claude/skills/ 양쪽에 설치) |
| [x skill rm](/ko/mod/skill/rm.md) | 현재 프로젝트에서 skill 제거 |
