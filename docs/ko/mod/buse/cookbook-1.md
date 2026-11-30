---
url: /ko/mod/buse/cookbook-1.md
---

# 자연어로 브라우저 제어하기

`x buse` 는 [browser-use](https://github.com/browser-use/browser-use) 프로젝트를 강화한 모듈입니다. AI 와 명령줄을 결합해 **자연어 명령 한 줄로 브라우저를 움직여 작업을 끝낼 수 있게** 해 줍니다. 웹 페이지 열기, 콘텐츠 검색, 스크린샷 찍기, 폼 입력, 버튼 탐색과 클릭까지 모두 포함됩니다.

::: tip
처음 쓰실 때는 `x buse --init` 를 실행해 기본 모델과 옵션을 설정하는 것을 권합니다
:::

## 사전 준비

`x buse` 를 쓰기 전에 아래 기본 요건을 충족하는지 확인하세요.

::::ul
:::li `browser-use` 와 의존성 설치
Python, playwright 의 Chrome 브라우저 등이 필요합니다. `browser-use` 가 로컬에 없으면 `x buse` 가 자동으로 설치해 줍니다.
:::

:::li AI 모델 API Key 준비
사용 가능한 AI 모델 API Key 가 하나 이상 있어야 합니다(OpenAI, Gemini, Grok, DeepSeek 등).
:::
::::

## 기본 사용법

### 인터랙티브 콘솔 실행

```bash
x buse
```

인터랙티브 TUI 화면으로 들어가 자연어 명령을 입력해 브라우저를 바로 제어할 수 있습니다. 예를 들면 "OpenAI 공식 사이트를 열고 스크린샷을 찍어줘" 같은 명령입니다. 명령은 AI 모델이 해석하고, Chrome 이 CDP 로 구동되어 클릭과 스크린샷 같은 동작을 수행합니다.

### `--init` 으로 설정 초기화

처음 쓰실 때는 다음을 실행하는 것을 권합니다:

```bash
x buse --init
```

이 명령이 기본 모델과 헤드리스 모드 사용 여부, MCP 모드 사용 여부를 설정하도록 안내해 줍니다. 설정이 끝나면 x-cmd 의 설정 시스템에 저장되어 다음부터 그대로 쓰입니다.

### 지정한 AI 모델로 작업 실행

```bash
x buse --model gpt-4o
```

모델을 명시하지 않으면 시스템이 설정에서 모델 구성을 읽고, 없으면 `gemini-2.0-flash` 를 기본값으로 사용합니다.

`--model` 로 다른 모델 이름도 넘길 수 있습니다(해당 API key 를 설정해 두었다면):

::::ul
:::li `gpt-4o`
OpenAI 모델
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Google 모델
:::

:::li `deepseek-coder`
DeepSeek 모델
:::
::::

## 단일 작업을 바로 실행하기 (프롬프트 모드)

인터랙티브 화면을 거치지 않고 명령줄에 작업 명령을 직접 적어도 됩니다.

```bash
x buse -p "'Python 데코레이터 사용법'을 검색하고 결과 첫 페이지를 스크린샷으로 저장"
```

이렇게 하면 자동으로 다음이 진행됩니다.

::::ol
:::li 브라우저 실행
:::

:::li 검색 수행
:::

:::li 검색 결과를 찾아 스크린샷 찍기
:::

:::li 파일을 로컬 디렉터리에 저장
:::
::::

## 고급 기능

### 헤드리스 모드로 브라우저 실행

브라우저를 헤드리스 모드로 사용합니다:

```bash
x buse --headless
```

::: tip
헤드리스 모드는 자동화 작업, CI 환경, 서버 스크립트 실행에 적합합니다
:::

### 시스템 연동을 위한 MCP 모드

MCP(Machine Command Protocol) 모드는 표준 입출력(stdin/stdout)으로 JSON-RPC 인터페이스를 노출합니다.

이렇게 하면 `x buse` 를 더 큰 시스템에 끼워 넣을 수 있습니다. 예를 들면:

::::ul
:::li 백엔드 서비스와의 연동
:::

:::li 웹 관리 패널 접근
:::

:::li VS Code 플러그인이나 GUI 프런트엔드에 내장
:::
::::

MCP 모드 실행:

```bash
x buse --mcp
```

stdin 으로 표준 JSON-RPC 요청을 보낼 수 있습니다. 예를 들면:

```json
{
  "method": "run",
  "params": {
    "prompt": "GitHub 를 열고 스크린샷을 찍으세요"
  }
}
```

### 브라우저 파라미터 사용자 지정

브라우저 창 크기, 사용자 프로필 디렉터리 같은 옵션을 직접 지정할 수 있습니다:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

이미 돌고 있는 Chrome 에 연결할 수도 있습니다(디버그 포트를 켜 두어야 합니다):

```bash
x buse --cdp-url http://localhost:9222
```

## 셸 스크립트와 결합해 자동화하기

`x buse -p` 형식을 쓰면 bash 스크립트에 간단히 끼워 넣을 수 있습니다:

```bash
#!/bin/bash

keyword="$1"

x buse -p "$keyword 을 검색하고 첫 번째 결과를 스크린샷으로 저장"
```

`screenshot.sh` 로 저장한 뒤 실행합니다:

```bash
chmod +x screenshot.sh
./screenshot.sh "리눅스 명령어 치트시트"
```

## 설정 관리와 모델 API Key

모델별로 API key 를 따로 설정할 수 있습니다:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

현재 설정 보기:

```bash
x buse --cur
```

기본 모델 바꾸기:

```bash
x buse --cfg set model=gpt-4o
```

## 자주 묻는 질문과 문제 해결

::::ul
:::li API Key 를 물어보나요?
`OPENAI_API_KEY` 환경 변수를 설정했는지, 또는 `x xxx --cfg set apikey` 로 키를 설정했는지 확인하세요.
:::

:::li 스크린샷이나 클릭이 안 되나요?
페이지가 완전히 로드되지 않았거나 CDP 호출이 실패했을 수 있습니다. 헤드리스가 아닌 모드로 실행해 상황을 확인해 보세요.

```bash
x buse --headless
```
:::
::::
