---
url: /ko/mod/buse.md
---
# x buse

browser-use는 AI를 통해 자연어로 브라우저를 제어할 수 있게 해 주며, 복잡한 코드를 작성하지 않고도 사용자의 지시를 자동으로 브라우저 동작으로 변환합니다.

프로젝트 출처: https://github.com/browser-use/browser-use


::: tip 최소한 하나의 유효한 AI 모델 API 키(예: OpenAI, Gemini, Grok, DeepSeek)가 필요하며, 사용하기 전에 키를 설정해야 합니다. 예를 들어:
- 설정 명령 사용:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- 또는 환경 변수 설정:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## 예시

자연어 명령으로 브라우저를 제어할 수 있는 대화형 터미널 UI를 실행합니다

```sh
x buse
```

대화형 프롬프트로 buse 모듈 설정 초기화

```sh
x buse --init
```

대화형 모드로 들어가지 않고 단일 작업을 바로 실행

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

GPT 모델 사용 지정

```sh
x buse --model gpt-5-mini
```

## 사용법

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--model` |  | 사용할 모델 (예: gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | 브라우저 창 너비 |
| `--window-height` |  | 브라우저 창 높이 |
| `--user-data-dir` |  | Chrome 사용자 데이터 디렉터리 경로 |
| `--profile-directory` |  | 사용자 데이터 디렉터리에서 사용할 프로파일 지정 |
| `--cdp-url` |  | CDP URL로 기존 Chrome 인스턴스에 연결 |
| `--prompt`, `-p` |  | prompt 매개변수로 단일 작업 실행 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--debug` | 자세한 시작 로그 활성화 |
| `--headless` | 헤드리스 모드로 브라우저 실행 |
| `--mcp` | MCP 서버로 실행 (stdin/stdout으로 JSON RPC 노출) |
| `--version` | browser-use 버전 표시 |
| `--install` | browser-use, Chromium 브라우저 및 필요한 모든 시스템 종속성을 설치합니다. |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x buse init](/ko/mod/buse/init.md) | 대화형 프롬프트로 buse 모듈 설정 초기화 |
| [x buse cfg](/ko/mod/buse/cfg.md) | buse 모듈의 설정 파일 및 기본 설정 관리 |
| [x buse cur](/ko/mod/buse/cur.md) | 현재 buse 세션의 기본값 관리 |
