---
url: /ko/mod/slash.md
---
# x slash

여러 에이전트 도구 디렉터리의 명령과 스킬을 자동으로 스캔하고 셸에서 바로 실행할 수 있는 /command로 등록합니다.

스캔 대상 디렉터리: .claude, .agents, .codex, .config/opencode, .openclaw

commands/*.md 와 skills/*/SKILL.md 두 형식을 모두 지원합니다.

x agent request 를 통해 실행되며 특정 에이전트 플랫폼에 제한되지 않습니다.

## 예시

컴파일된 slash command를 불러오기

```sh
x slash init
```

등록된 모든 slash command를 나열하기

```sh
x slash ls
```

review 명령의 등록 설정 표시하기

```sh
x slash get review
```

review 명령 활성화하기

```sh
x slash enable review
```

review 명령 비활성화하기

```sh
x slash disable review
```

설정을 확인하고 자동으로 복원하기

```sh
x slash check
```

x slash run 를 통해 slash command 실행하기

```sh
x slash run review "Check the changes in this PR"
```

예시: 현재 코드 변경 사항 검토하기

```sh
/review "Check the changes in this PR"
```

예시: 복잡한 코드를 단순화하고 리팩터링하기

```sh
/simplify "This logic is too complex"
```

예시: 보안 감사 수행하기

```sh
/security-review "Audit the authentication module"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x slash init](/ko/mod/slash/init.md) | 셸 시작 시 컴파일된 slash command를 불러오기 |
| [x slash ls](/ko/mod/slash/ls.md) | 등록된 모든 slash command를 나열하기 |
| [x slash compile](/ko/mod/slash/compile.md) | 셸 함수 코드를 컴파일하기 |
| [x slash cat](/ko/mod/slash/cat.md) | 현재 설정 파일 내용 보기 |
| [x slash check](/ko/mod/slash/check.md) | 설정을 확인하고 자동으로 복원하기 |
| [x slash get](/ko/mod/slash/get.md) | 지정한 slash command의 설정을 가져오기 |
| [x slash enable](/ko/mod/slash/enable.md) | 지정한 slash command를 활성화하기 |
| [x slash disable](/ko/mod/slash/disable.md) | 지정한 slash command를 비활성화하기 |
| [x slash run](/ko/mod/slash/run.md) | x agent request 를 통해 지정한 slash command 실행하기 |
