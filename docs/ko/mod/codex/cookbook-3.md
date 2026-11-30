---
url: /ko/mod/codex/cookbook-3.md
---

# `x codex` 가 외부 모델을 연동하는 방법

기본적으로 Codex 는 OpenAI 의 ChatGPT 계열 모델을 사용합니다. 중국 본토 사용자는 ChatGPT 에 접근할 때 네트워크나 계정 제한에 걸릴 수 있습니다. `x codex` 모듈은 `zhipu`, `minimax` 같은 하위 명령을 제공해, VPN이나 해외 계정 없이 Codex 를 Zhipu AI, MiniMax 같은 국내 외부 모델로 전환할 수 있게 해 줍니다. 응답도 더 빠르고 접속도 더 안정적입니다.

아래는 각 제공업체별 연동 방법입니다.

## Zhipu AI 연동하기

Zhipu AI 는 중국의 대표적 대규모 모델 제공업체 중 하나입니다. GLM 계열 모델(예: GLM-5.3)은 코드 생성, 지식 질의응답 같은 작업에서 안정적으로 동작합니다.

### Zhipu API Key 받기

::::ol
:::li Zhipu AI 오픈 플랫폼에 가입하고 로그인하기
[Zhipu AI 오픈 플랫폼](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) 에 접속해 계정을 만듭니다.
:::

:::li API Key 만들기
"API Keys" 페이지에서 새 키를 생성합니다. 관리와 사용량 확인이 편하도록 프로젝트별로 따로 키를 만드는 것을 권합니다.
:::
::::

### Codex 실행하고 Zhipu 연동하기

키를 설정한 뒤 x-cmd 가 제공하는 단축 명령으로 실행합니다.

::::ol
:::li x-cmd 로 Zhipu 설정하기
```bash
x zhipu init
# 또는 직접 설정: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Codex 실행하기
```bash
x codex zhipu
```
:::
::::

환경 변수로 바로 실행할 수도 있습니다:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## MiniMax 연동하기

### MiniMax API Key 받기

::::ol
:::li MiniMax 콘솔 방문하기
[MiniMax 콘솔](https://platform.minimaxi.com/user-center/basic-information/interface-key) 에 접속해 계정을 만듭니다.
:::

:::li API Key 만들기
계정 설정에서 새 키를 생성합니다.
:::
::::

### Codex 실행하고 MiniMax-M3 연동하기

키를 설정한 뒤 x-cmd 가 제공하는 단축 명령으로 실행합니다.

::::ol
:::li x-cmd 로 MiniMax 설정하기
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Codex 실행하기
```bash
x codex minimax
```
:::
::::

환경 변수로 바로 실행할 수도 있습니다:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

설정을 마치면 Codex 가 해당 제공업체의 모델로 프로그래밍 요청을 처리합니다. 조작 방식은 네이티브 ChatGPT 모델과 거의 같고, 새로 익혀야 할 명령줄 조작도 없습니다.
