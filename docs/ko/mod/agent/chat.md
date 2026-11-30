---
url: /ko/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

세션 재사용과 workspace 바인딩을 지원하는 대화형 AI 대화를 시작합니다


::: tip chat은 대화형 모드로, AI 도구의 기본 인터페이스를 실행합니다
여러 차례의 소통, 단계적 정리, 실시간 탐색이 필요한 시나리오에 적합합니다
:::

::: tip
--workspace는 작업 디렉터리를 바인딩하며, AI는 해당 디렉터리에서 실행되어 AGENTS.md를 읽습니다

--reference-workspace는 외부 workspace를 읽기 전용 컨텍스트로 참조합니다
:::


## 예시

예제: 대화형 AI 채팅 시작

```sh
x agent chat
```

예제: workspace에서 채팅 시작

```sh
x agent chat --workspace ./myproject
```

예제: 사고 모드를 비활성화하여 토큰 절약

```sh
x agent chat --no-thinking
```

## 사용법

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 선택적 초기 프롬프트 내용, 대화형 인터페이스 진입 전에 전송됩니다 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--harness` |  | AI 도구 지정(기본 설정 재정의) |
| `-f`, `--file` |  | 초기 프롬프트에 파일 첨부(여러 번 사용 가능) |
| `--workspace` |  | 작업 디렉터리 바인딩; AI가 해당 디렉터리에서 실행되며 컨텍스트를 읽습니다 |
| `--reference-workspace` |  | 외부 workspace를 읽기 전용 컨텍스트로 참조합니다 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--pipe` | stdin/파이프에서 내용을 읽어 초기 프롬프트에 추가합니다 |
| `--no-thinking` | AI 사고 과정을 생략하고 결과를 바로 출력합니다(토큰 절약) |
