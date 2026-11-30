---
url: /ko/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

임시 설정(현재 shell 세션에서만 유효하며 파일에 기록되지 않음)


::: info `--cur`는 현재 터미널 세션의 AI 도구만 일시적으로 전환합니다.
저장된 기본값을 변경하지 않고 --cfg를 재정의합니다.

예제: `x agent --cur set zero_harness=codex` 실행 후 `x agent request "test"` — 기본값을 변경하지 않고 codex 사용
:::


## 예시

예제: kimi-cli로 일시 전환 (현재 터미널만)

```sh
x agent --cur set zero_harness=kimi-cli
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | 임시 구성 값 설정 |


### x agent --cur set

임시 구성 값 설정


- **사용법**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | 임시 기본 AI 도구 |


### x agent --cur set zero_harness=

임시 기본 AI 도구


- **사용법**:

```sh
x agent --cur set zero_harness=
```