---
url: /ko/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

영구 설정(파일에 기록되며 shell 세션 간에 유효)


::: info 주요 설정 옵션:
- zero_harness: 기본 AI 도구(내부에서 "harness"라고도 함)



Claude 제품군: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

기타: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## 예시

예제: Claude를 기본 도구로 설정

```sh
x agent --cfg zero_harness=claude
```

예제: 현재 설정 보기

```sh
x agent --cfg cat
```

예제: 모든 설정 초기화

```sh
x agent --cfg clear
```

## 사용법

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `zero_harness=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | 모든 설정을 지우고 기본값으로 복원합니다 |
| [x agent --cfg cat](#x-agent-cfg-cat) | 현재 저장된 설정 값을 표시합니다 |


### x agent --cfg clear

모든 설정을 지우고 기본값으로 복원합니다


- **사용법**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

현재 저장된 설정 값을 표시합니다


- **사용법**:

```sh
x agent --cfg cat
```